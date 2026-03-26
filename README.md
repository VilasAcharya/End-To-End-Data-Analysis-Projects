# 🛒 Customer Shopping Behaviour — Data Analysis Project

> *From raw data to boardroom-ready insights — a full analytics pipeline built in Python & Power BI.*

---

## 📌 Project Overview

This end-to-end data analysis project dives deep into **customer purchasing patterns** to uncover trends, segment buyers, and empower data-backed business decisions. The project follows the complete analytics pipeline — from messy raw data all the way to an interactive Power BI dashboard ready for stakeholder presentation.

---

## 🎯 Objectives

- Analyse customer purchasing patterns across demographics and seasons
- Identify top-performing product categories and peak purchase periods
- Segment customers by spend behaviour and purchase frequency
- Highlight revenue concentration patterns across age groups and gender
- Deliver an interactive dashboard for business stakeholders

---

## 🗂️ Project Structure

```
customer-shopping-behaviour/
│
├── data/
│   ├── raw/                    # Original unprocessed dataset
│   └── processed/              # Cleaned & transformed data
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb  # Data wrangling with Pandas & NumPy
│   ├── 02_eda.ipynb            # Exploratory Data Analysis
│   └── 03_segmentation.ipynb  # Customer segmentation analysis
│
├── visuals/
│   └── plots/                  # Matplotlib & Seaborn charts
│
├── dashboard/
│   └── shopping_behaviour.pbix # Power BI dashboard file
│
├── requirements.txt
└── README.md
```

---

## 🔧 Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python** | Core analysis language |
| **Pandas** | Data cleaning & transformation |
| **NumPy** | Numerical computations |
| **Matplotlib** | Static visualisations |
| **Seaborn** | Statistical plots & heatmaps |
| **Power BI** | Interactive business dashboard |

---

## 📊 Key Insights Uncovered

### 🏆 Top Product Categories
- Identified the highest revenue-generating categories by volume and average transaction value
- Pinpointed underperforming segments with growth potential

### 📅 Peak Purchase Periods
- Mapped seasonal trends to reveal high-traffic shopping windows
- Detected day-of-week and time-of-day purchasing patterns

### 👥 Customer Segmentation
- Segmented buyers by **spend behaviour** (low / mid / high value)
- Grouped customers by **purchase frequency** to identify loyal vs. one-time buyers

### 💰 Revenue Concentration
- Revealed Pareto-style patterns: a small % of customers drive the majority of revenue
- Demographic breakdowns by **age group**, **gender**, and **season**

---

## 📈 Power BI Dashboard Features

The interactive dashboard brings all insights to life with:

- ✅ **Dynamic Filters** — slice data by category, age group, gender, and season
- ✅ **Drill-throughs** — navigate from summary KPIs to granular transaction data
- ✅ **KPI Cards** — at-a-glance metrics for total revenue, average order value, and customer count
- ✅ **Trend Charts** — time-series visuals for purchase volume and revenue over time
- ✅ **Segment Heatmaps** — visualise spend concentration across demographics

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.8+
- Power BI Desktop (for dashboard)

### 1. Clone the Repository

```bash
git clone https://github.com/VilasAcharya/customer-shopping-behaviour.git
cd customer-shopping-behaviour
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebooks

```bash
jupyter notebook notebooks/
```

Open and run the notebooks in order:
1. `01_data_cleaning.ipynb`
2. `02_eda.ipynb`
3. `03_segmentation.ipynb`

### 4. Open the Dashboard

Open `dashboard/shopping_behaviour.pbix` in **Power BI Desktop** to explore the interactive visuals.

---

## 📦 Requirements

```
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
jupyter>=1.0.0
openpyxl>=3.0.0
```

---

## 💡 Skills Demonstrated

- ✔️ Data cleaning & preprocessing (handling nulls, outliers, type casting)
- ✔️ Exploratory Data Analysis (EDA) with statistical summaries
- ✔️ Customer segmentation using behavioural metrics
- ✔️ Data visualisation for storytelling
- ✔️ Business intelligence dashboard design (Power BI)
- ✔️ Translating analytical findings into business recommendations

---

## 🔗 Connect

**Vilas Acharya**
📂 GitHub: [github.com/VilasAcharya](https://github.com/VilasAcharya)

---

> *"Without data, you're just another person with an opinion." — W. Edwards Deming*

---

#DataAnalytics #PowerBI #Python #CustomerAnalysis #EDA #DataVisualization #Analytics #BusinessIntelligence
