import pandas as pd
import numpy as np
import warnings
warnings.filterwarnings('ignore')

# ─────────────────────────────────────────────
# 1. LOAD DATA
# ─────────────────────────────────────────────
df = pd.read_csv('data/raw/shopping_behaviour.csv')

print("=" * 50)
print("CUSTOMER SHOPPING BEHAVIOUR — DATA CLEANING")
print("=" * 50)
print(f"\n📦 Raw dataset shape: {df.shape}")
print(f"\n🔍 Column overview:\n{df.dtypes}")
print(f"\n❓ Missing values:\n{df.isnull().sum()}")
print(f"\n📊 Basic stats:\n{df.describe()}")

# ─────────────────────────────────────────────
# 2. DROP DUPLICATES
# ─────────────────────────────────────────────
before = len(df)
df.drop_duplicates(inplace=True)
print(f"\n🗑️  Duplicates removed: {before - len(df)}")

# ─────────────────────────────────────────────
# 3. HANDLE MISSING VALUES
# ─────────────────────────────────────────────
# Numeric columns → fill with median
num_cols = df.select_dtypes(include=[np.number]).columns
for col in num_cols:
    if df[col].isnull().sum() > 0:
        df[col].fillna(df[col].median(), inplace=True)
        print(f"   ✅ {col}: filled with median ({df[col].median():.2f})")

# Categorical columns → fill with mode
cat_cols = df.select_dtypes(include=['object']).columns
for col in cat_cols:
    if df[col].isnull().sum() > 0:
        df[col].fillna(df[col].mode()[0], inplace=True)
        print(f"   ✅ {col}: filled with mode ({df[col].mode()[0]})")

# ─────────────────────────────────────────────
# 4. STANDARDISE COLUMN NAMES
# ─────────────────────────────────────────────
df.columns = (
    df.columns
    .str.strip()
    .str.lower()
    .str.replace(' ', '_')
    .str.replace(r'[^a-z0-9_]', '', regex=True)
)
print(f"\n📝 Cleaned columns: {list(df.columns)}")

# ─────────────────────────────────────────────
# 5. FIX DATA TYPES
# ─────────────────────────────────────────────
# Standardise common column names (adjust to match your dataset)
rename_map = {}
for col in df.columns:
    if 'age' in col:       rename_map[col] = 'age'
    if 'gender' in col:    rename_map[col] = 'gender'
    if 'amount' in col or 'purchase' in col: rename_map[col] = 'purchase_amount'
    if 'category' in col:  rename_map[col] = 'category'
    if 'season' in col:    rename_map[col] = 'season'
    if 'review' in col:    rename_map[col] = 'review_rating'

df.rename(columns=rename_map, inplace=True)

# Convert types
if 'age' in df.columns:
    df['age'] = pd.to_numeric(df['age'], errors='coerce').astype('Int64')

if 'purchase_amount' in df.columns:
    df['purchase_amount'] = pd.to_numeric(df['purchase_amount'], errors='coerce')

if 'gender' in df.columns:
    df['gender'] = df['gender'].str.strip().str.title()

if 'season' in df.columns:
    df['season'] = df['season'].str.strip().str.title()

if 'category' in df.columns:
    df['category'] = df['category'].str.strip().str.title()

# ─────────────────────────────────────────────
# 6. REMOVE OUTLIERS (IQR method on purchase_amount)
# ─────────────────────────────────────────────
if 'purchase_amount' in df.columns:
    Q1 = df['purchase_amount'].quantile(0.25)
    Q3 = df['purchase_amount'].quantile(0.75)
    IQR = Q3 - Q1
    lower = Q1 - 1.5 * IQR
    upper = Q3 + 1.5 * IQR
    before = len(df)
    df = df[(df['purchase_amount'] >= lower) & (df['purchase_amount'] <= upper)]
    print(f"\n📉 Outliers removed (purchase_amount): {before - len(df)} rows")
    print(f"   Valid range: ${lower:.2f} – ${upper:.2f}")

# ─────────────────────────────────────────────
# 7. FEATURE ENGINEERING
# ─────────────────────────────────────────────
if 'age' in df.columns:
    bins = [0, 18, 25, 35, 50, 65, 100]
    labels = ['<18', '18-25', '26-35', '36-50', '51-65', '65+']
    df['age_group'] = pd.cut(df['age'], bins=bins, labels=labels, right=False)
    print("\n🏷️  Age groups created")

if 'purchase_amount' in df.columns:
    df['spend_tier'] = pd.qcut(
        df['purchase_amount'],
        q=3,
        labels=['Low Spender', 'Mid Spender', 'High Spender']
    )
    print("🏷️  Spend tiers created (Low / Mid / High)")

# ─────────────────────────────────────────────
# 8. SAVE CLEANED DATA
# ─────────────────────────────────────────────
import os
os.makedirs('data/processed', exist_ok=True)
df.to_csv('data/processed/shopping_clean.csv', index=False)

print(f"\n✅ Cleaned dataset saved → data/processed/shopping_clean.csv")
print(f"   Final shape: {df.shape}")
print("\n" + "=" * 50)
