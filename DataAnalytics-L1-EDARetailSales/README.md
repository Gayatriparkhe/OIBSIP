# Task 1: Exploratory Data Analysis (EDA) on Retail Sales Data

**Internship Track:** Data Analytics — Level 1 (OIBSIP)  
**Folder:** `DataAnalytics-L1-EDARetailSales`

---

## Project Objective
Perform a thorough Exploratory Data Analysis (EDA) on a 3,600-transaction retail sales dataset (`2023-01-01` to `2024-12-31`) to uncover seasonal sales trends, customer demographic behaviour, product & category profitability, and actionable business recommendations.

---

## Tech Stack
- **Python 3.13**
- **pandas** & **NumPy** — data wrangling, aggregation, and descriptive statistics
- **Matplotlib** & **Seaborn** — time-series, demographic, category, correlation, and profitability visualisations
- **Jupyter Notebook** — documented narrative analysis and reproducible execution

---

## Key Highlights & Results
- **Scale:** 3,600 transactions across 4 product categories and 4 regions (`Total Revenue: $583,802.59`, `Total Profit: $193,588.68`, `Overall Margin: 33.16%`).
- **Seasonality & Growth:** Pronounced Q4 (Nov–Dec) revenue surges across both 2023 and 2024, alongside consistent year-over-year growth in 2024.
- **Customer Demographics:** Shoppers aged **26–45** drive the majority of orders and revenue; purchase share is balanced across genders.
- **Non-Obvious Insights:**
  1. Heavy discounts (`21%–35%`) sharply compress profit margins without generating proportionate order-volume lifts.
  2. An Age Group × Category heatmap reveals distinct generational preferences (18–35 skews to Electronics & Fashion; 46+ drives Home & Kitchen and Beauty & Wellness).

---

## Project Structure
```text
DataAnalytics-L1-EDARetailSales/
├── EDA_Retail_Sales.ipynb          # Executed Jupyter Notebook with full outputs & charts
├── README.md                       # Project documentation
├── requirements.txt                # Python dependencies
├── data/
│   └── retail_sales_data.csv       # Retail transaction dataset (3,600 rows x 16 columns)
└── outputs/                        # Exported high-resolution visualisations (8 PNG charts)
    ├── 01_monthly_sales_trend.png
    ├── 02_quarterly_sales_trend.png
    ├── 03_customer_demographics.png
    ├── 04_top10_products.png
    ├── 05_category_revenue_profit.png
    ├── 06_correlation_heatmap.png
    ├── 07_discount_vs_profit_margin.png
    └── 08_age_category_heatmap.png
```

---

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook EDA_Retail_Sales.ipynb
```
