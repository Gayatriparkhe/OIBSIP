# Task 2: Customer Segmentation Analysis (RFM + K-Means Clustering)

**Internship Track:** Data Analytics — Level 1 (OIBSIP)  
**Folder:** `DataAnalytics-L1-CustomerSegmentation`

---

## Project Objective
Apply **RFM (Recency, Frequency, Monetary)** behavioural feature engineering and **K-Means Clustering** on the **UCI Online Retail** dataset (`541,909` transaction rows across `4,338` unique customers) to discover actionable customer segments and formulate tailored marketing strategies.

---

## Tech Stack
- **Python 3.13**
- **pandas** & **NumPy** — transaction cleaning, RFM aggregation, log transformation
- **scikit-learn** — `StandardScaler`, `KMeans`, and Silhouette Score evaluation
- **Matplotlib** & **Seaborn** — Elbow curve, Silhouette plot, 2D cluster scatter plots, and segment distribution charts
- **Jupyter Notebook** — complete end-to-end segmentation workflow

---

## Key Highlights & Cluster Profiles (`K = 4`)
Using `log1p` transformation + `StandardScaler` normalisation and selecting **K = 4** via the Elbow Method:

| Segment | Customers | Mean Recency (Days) | Mean Frequency | Mean Monetary (£) | Strategy Focus |
|---|---|---|---|---|---|
| **Champions (High-Value VIPs)** | 709 | 12.1 | 13.79 | £8,112.93 | VIP loyalty, early access, referrals |
| **At-Risk Regulars** | 1,173 | 70.1 | 4.11 | £1,804.82 | Automated win-back & restock reminders |
| **Loyal / Active Shoppers** | 839 | 18.2 | 2.14 | £543.06 | Cross-sell bundles & tier upgrades |
| **Hibernating / Low-Value** | 1,617 | 182.6 | 1.32 | £347.85 | Low-cost seasonal clearance / prune |

---

## Project Structure
```text
DataAnalytics-L1-CustomerSegmentation/
├── Customer_Segmentation_RFM.ipynb  # Executed Jupyter Notebook with all outputs & charts
├── README.md                        # Project documentation
├── requirements.txt                 # Python dependencies
├── data/
│   └── online_retail.csv.gz         # UCI Online Retail dataset (541,909 rows, gzipped)
└── outputs/
    ├── rfm_customer_segments.csv            # Customer-level RFM & assigned cluster table
    ├── 01_elbow_and_silhouette.png          # Elbow Method & Silhouette Score plots
    ├── 02_cluster_scatter_plots.png         # R vs M, F vs M, and R vs F scatter plots
    └── 03_customer_count_and_revenue_share.png  # Segment headcount & revenue share bars
```

---

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook Customer_Segmentation_RFM.ipynb
```
