# WeIntern Week 2 – Data Science Internship Submission

**Organization:** WeIntern Pvt Ltd  
**Domain:** Data Science  
**Week:** Week 2 (Tasks 1–3)  
**Dataset:** UCI Online Retail Dataset (`2010-12-01` to `2011-12-09`)  
**Python Environment:** Python `3.11.9` (`.venv`)

> **Submission Note:** This file (`SUBMISSION_README.md`) is a non-destructive supplementary overview added for final submission review because `Readme.md/` in the project root is an empty directory. All original notebooks, datasets, charts, CSVs, and PDFs remain completely unmodified.

---

## 1. Project Overview

This project implements an end-to-end retail analytics workflow across three sequential Jupyter notebooks using the **UCI Online Retail Dataset**:

1. **Task 1 — Data Cleaning (`Task_1/Data_Cleaning.ipynb`):** Audits raw transaction data (`541,909` rows × `8` columns), removes `5,268` exact duplicates, imputes missing product descriptions with `"Unknown"`, preserves `135,037` missing `CustomerID` records, standardizes column names and types, detects outliers using the Interquartile Range (IQR) method, and exports the cleaned dataset and quality metrics.
2. **Task 2 — Exploratory Data Analysis (`Task_2/Exploratory_Data_Analysis.ipynb`):** Loads `Online_Retail_Cleaned.csv` (`536,641` rows), engineers revenue and calendar features, segments valid sales (`524,878`), returns/cancellations (`10,589`), and zero-price entries (`1,174`), generates six visualizations, derives business insights, and compiles a 7-page `EDA_Report.pdf`.
3. **Task 3 — Sales Prediction (`Task_3/Sales_Prediction.ipynb`):** Aggregates valid sales to daily revenue (`374` calendar days), engineers calendar, lag, and shifted rolling-mean features (`344` modeling rows), performs an 80/20 chronological train-test split (`275` train / `69` test), compares **Linear Regression**, **Random Forest**, and **Tuned Random Forest** (`TimeSeriesSplit` + `GridSearchCV`), and exports prediction CSVs, charts, and a 4-page `Sales_Prediction_Report.pdf`.

---

## 2. Dataset Description

- **Raw Source:** `datasets/raw/Online Retail.xlsx` (extracted from `datasets/raw/online+retail.zip`)
- **Processed Output:** `datasets/processed/Online_Retail_Cleaned.csv`
- **Time Span:** `2010-12-01 08:26:00` through `2011-12-09 12:50:00`
- **Columns (after Task 1 standardization):**
  - `invoiceno` — Invoice identifier (`C`-prefixed values indicate cancellations)
  - `stockcode` — Product/service code (includes non-product fees such as `POST`, `DOT`, `M`, `BANK CHARGES`, `D`, `AMAZONFEE`, `CRUK`)
  - `description` — Product description (`"Unknown"` where missing in raw data)
  - `quantity` — Units per transaction line (negative values indicate returns/cancellations)
  - `invoicedate` — Transaction timestamp
  - `unitprice` — Unit price in GBP (£)
  - `customerid` — Customer identifier (nullable; `135,037` rows lack an ID in the cleaned dataset)
  - `country` — Customer country (`38` countries in valid sales, including `"Unspecified"`)

---

## 3. Current Folder Structure

```text
Weintern_Week 2/
├── .venv/                                  # Local Python 3.11.9 virtual environment
├── Readme.md/                              # Existing empty folder (untouched)
├── SUBMISSION_README.md                    # This supplementary project overview
├── requirements.txt                        # Core dependencies verified from notebooks & .venv
├── datasets/
│   ├── raw/
│   │   ├── Online Retail.xlsx              # Raw UCI Online Retail Excel dataset
│   │   └── online+retail.zip               # Original raw ZIP archive
│   └── processed/
│       └── Online_Retail_Cleaned.csv       # Cleaned dataset (536,641 rows x 8 cols)
├── Task_1/
│   └── Data_Cleaning.ipynb                 # Task 1: Data cleaning & quality reporting
├── Task_2/
│   └── Exploratory_Data_Analysis.ipynb     # Task 2: EDA, charts, & PDF generation
├── Task_3/
│   └── Sales_Prediction.ipynb              # Task 3: Daily sales forecasting models
└── Reports/
    ├── Data_Cleaning_Report.txt            # Task 1 text summary
    ├── Data_Quality_Metrics.csv            # Before/after cleaning counts
    ├── Data_Cleaning_Executive_Summary.md  # Supplementary Task 1 executive summary
    ├── 01_Sales_Revenue_Distribution.png   # Task 2: Transaction revenue histogram/KDE
    ├── 02_Top_10_Countries_by_Revenue.png  # Task 2: Top 10 countries bar chart
    ├── 03_Monthly_Sales_Revenue_Trend.png  # Task 2: Monthly revenue trend line
    ├── 04_Top_10_Best_Selling_Products.png # Task 2: Top 10 products by units sold
    ├── 05_Sales_by_Weekday.png             # Task 2: Revenue by day of week
    ├── 06_Correlation_Heatmap.png          # Task 2: Numeric feature correlation matrix
    ├── EDA_Report.pdf                      # Task 2: 7-page compiled EDA report
    ├── Actual_vs_Predicted_Sales.png       # Task 3: Actual vs LR & RF daily sales plot
    ├── Feature_Importance.png              # Task 3: Baseline Random Forest feature importances
    ├── Model_Performance_Comparison.csv    # Task 3: MAE, RMSE, R2 comparison table
    ├── Sales_Prediction_Results.csv        # Task 3: 69 test-set daily predictions
    ├── Sales_Prediction_Report.pdf         # Task 3: 4-page compiled ML report
    ├── Business_Insights_and_Model_Evaluation.md      # Supplementary EDA & ML narrative
    └── Submission_Audit_and_Reproducibility_Notes.md  # Supplementary audit & run-order guide
```

---

## 4. Technologies & Dependencies

Verified from notebook imports and the active `.venv` environment (pinned in `requirements.txt`):

- **Python:** `3.11.9`
- **Data Manipulation:** `pandas==3.1.2`, `numpy==2.4.6`, `openpyxl==3.1.5`
- **Visualization & PDF Generation:** `matplotlib==3.11.2`, `seaborn==0.13.2`, `pypdf==7.4.0`
- **Machine Learning:** `scikit-learn==1.9.1`

---

## 5. Key Findings & Model Metrics

### Task 1 — Data Quality Summary
- **Records:** `541,909` raw → `536,641` cleaned (`5,268` exact duplicate rows removed)
- **Missing Values:** `136,534` raw → `135,037` cleaned (`1,454` missing `Description` filled with `"Unknown"`; `43` null `CustomerID` rows removed via duplicate removal; `135,037` null `CustomerID` rows retained)
- **Outliers Flagged (IQR, Retained):** `58,501` in `quantity`, `39,450` in `unitprice`; `10,587` negative `quantity` rows and `2` negative `unitprice` rows preserved

### Task 2 — Exploratory Data Analysis Highlights
- **Valid Sales:** `524,878` transactions generating **`£10,642,110.80`** gross revenue (`5,572,420` units; average line revenue **`£20.28`**)
- **Returns / Cancellations:** `10,589` records totaling **`-£916,103.85`** (net revenue across all records: **`£9,726,006.95`**)
- **Zero-Price Records:** `1,174` records (`£0.00`)
- **Top Market:** United Kingdom with **`£9,001,744.09`** (**`84.59%`** of gross revenue) across `38` countries
- **Peak Period:** `2011-11` (`£1,503,866.78`); **Best Weekday:** Thursday (`£2,199,292.57`, `20.67%` share)
- **Top Product (Quantity):** `PAPER CRAFT , LITTLE BIRDIE` (`80,995` units)

### Task 3 — Sales Prediction Model Comparison (69-Day Test Set: `2011-10-02` to `2011-12-09`)

| Model | MAE (£) | RMSE (£) | R² Score |
|---|---:|---:|---:|
| **Linear Regression** | `22,240.99` | `32,115.13` | `-0.06` (`-0.0556`) |
| **Random Forest** | `13,744.74` | `24,425.82` | `0.39` (`0.3894`) |
| **Tuned Random Forest** | **`13,737.52`** | **`23,970.11`** | **`0.41`** (`0.4120`) |

- **Best Tuned Parameters:** `{'max_depth': 5, 'min_samples_leaf': 2, 'n_estimators': 200}` (3-fold `TimeSeriesSplit` CV MAE: `8,795.58`)
- **Top Predictors (Baseline RF):** `lag_7` (`0.2440`), `dayofweek` (`0.2328`), `is_weekend` (`0.1052`)

---

## 6. Guide for Reviewers

- For **Task 1 cleaning rationale, data dictionary, and categorical anomalies**, see `Reports/Data_Cleaning_Executive_Summary.md`.
- For **Task 2 business takeaways and Task 3 model diagnostics**, see `Reports/Business_Insights_and_Model_Evaluation.md`.
- **Important before running notebooks:** Known cell-ordering and validation issues prevent clean *"Restart & Run All"* execution in the original unmodified notebooks. Review `Reports/Submission_Audit_and_Reproducibility_Notes.md` before executing any `.ipynb` file.
