# Task 3: Systematic Data Cleaning & Quality Engineering

**Internship Track:** Data Analytics — Level 1 (OIBSIP)  
**Folder:** `DataAnalytics-L1-DataCleaning`

---

## Project Objective
Take a deliberately messy customer operations dataset (`messy_retail_customers.csv`) containing missing values, duplicate records, mixed date formats, string-formatted currencies, inconsistent categorical labels, value range anomalies, and statistical outliers — and systematically transform it into an analysis-ready CSV while documenting and justifying every decision.

---

## Tech Stack
- **Python 3.13**
- **pandas** & **NumPy** — deduplication, type casting, regex parsing, and imputation
- **SciPy** — Z-score & IQR outlier diagnostics
- **Matplotlib** & **Seaborn** — missingness, before/after boxplots, and defect summary charts
- **Jupyter Notebook** — full data quality audit and reproducible cleaning pipeline

---

## Cleaning Pipeline Summary (Before vs. After)
| Metric | Before Cleaning | After Cleaning |
|---|---|---|
| **Row Count** | 1,238 | 1,170 |
| **Duplicate Rows** | 38 | 0 |
| **Missing (Null) Cells** | 370 | 0 |
| **Dtype Accuracy** | 4 / 11 (36.4%) | 11 / 11 (100.0%) |

### Key Transformations Applied
1. **Duplicate Removal:** Removed 38 exact duplicate rows.
2. **Standardisation & Dtype Correction:** Parsed currency strings (`$1,249.99`, `USD 320.00`) to `float64`, unified 5 mixed date formats to `datetime64[ns]`, normalised `Gender` (`male`/`M` → `Male`, `f`/`female` → `Female`), and trimmed/title-cased `City` and `Membership_Tier`.
3. **Justified Imputation & Deletion:** Dropped unrecoverable rows missing `Customer_ID`, valid `Signup_Date`, or `Total_Spend`; applied **median** imputation for `Age` and `Items_Purchased`, **mean** imputation for `Satisfaction_Score`, **mode** imputation for `Gender` and `Membership_Tier`, and **forward fill** for `Region`.
4. **Outlier Treatment:** Detected outliers via IQR and Z-score; Winsorised extreme `Total_Spend` values at the IQR upper fence and removed anomalous bot/entry errors in `Items_Purchased`.

---

## Project Structure
```text
DataAnalytics-L1-DataCleaning/
├── Data_Cleaning_Pipeline.ipynb    # Executed Jupyter Notebook with full audit & outputs
├── README.md                       # Project documentation
├── requirements.txt                # Python dependencies
├── data/
│   └── messy_retail_customers.csv  # Raw messy input dataset (1,238 rows x 11 columns)
└── outputs/
    ├── cleaned_retail_customers.csv       # Clean, analysis-ready exported CSV (1,170 rows)
    ├── 01_missing_values_before.png       # Null audit chart
    ├── 02_outliers_before_vs_after.png    # Outlier boxplots before & after treatment
    └── 03_before_vs_after_quality.png     # Summary comparison chart
```

---

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook Data_Cleaning_Pipeline.ipynb
```
