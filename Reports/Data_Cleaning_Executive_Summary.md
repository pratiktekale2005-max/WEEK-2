# Task 1: Data Cleaning Executive Summary

**Source Notebook:** `Task_1/Data_Cleaning.ipynb`  
**Raw Input:** `datasets/raw/Online Retail.xlsx`  
**Cleaned Output:** `datasets/processed/Online_Retail_Cleaned.csv`  
**Original Outputs:** `Reports/Data_Cleaning_Report.txt`, `Reports/Data_Quality_Metrics.csv`

---

## 1. Executive Overview

The raw UCI Online Retail dataset (`541,909` transaction rows across `8` columns, spanning `2010-12-01` to `2011-12-09`) was audited and cleaned without discarding valid commercial or return activity. Exact duplicate rows (`5,268`) were removed, missing product descriptions (`1,454`) were imputed as `"Unknown"`, missing customer identifiers were preserved (`135,037` rows after deduplication), column names and data types were standardized, and statistical outliers were quantified via the Interquartile Range (IQR) method and intentionally retained for downstream analysis.

---

## 2. Before-and-After Data Quality Metrics

From `Reports/Data_Quality_Metrics.csv` and `Task_1/Data_Cleaning.ipynb`:

| Metric | Before Cleaning | After Cleaning | Net Change |
|---|---:|---:|---:|
| **Total Records** | `541,909` | `536,641` | `-5,268` exact duplicate rows removed |
| **Total Columns** | `8` | `8` | `0` |
| **Duplicate Records** | `5,268` | `0` | `-5,268` (`100%` duplicates removed) |
| **Total Missing Values** | `136,534` | `135,037` | `-1,497` (`1,454` imputed + `43` null-ID duplicates dropped) |

---

## 3. Missing-Value Analysis & Handling Decisions

Initial inspection (Cell 5 of `Data_Cleaning.ipynb`) identified missing values in only two columns:

| Column | Raw Missing Count | Raw Missing % | Post-Cleaning Missing Count | Handling Decision |
|---|---:|---:|---:|---|
| `invoiceno` | `0` | `0.00%` | `0` | No action required |
| `stockcode` | `0` | `0.00%` | `0` | No action required |
| `description` | `1,454` | `0.27%` | `0` | Imputed with `"Unknown"` to preserve transaction lines without losing revenue data |
| `quantity` | `0` | `0.00%` | `0` | No action required |
| `invoicedate` | `0` | `0.00%` | `0` | No action required |
| `unitprice` | `0` | `0.00%` | `0` | No action required |
| `customerid` | `135,080` | `24.93%` | `135,037` | **Retained as null (`Int64` / `NaN`)** — dropping ~25% of rows would remove valid guest/unregistered checkout revenue (`132,186` valid sales rows lack a `CustomerID` in Task 2) |
| `country` | `0` | `0.00%` | `0` | No action required |

---

## 4. Duplicate Detection & Removal

- **Detection:** `df.duplicated().sum()` identified `5,268` exact full-row duplicates in the raw `541,909`-row dataset.
- **Action:** `drop_duplicates()` reduced the dataset to **`536,641` unique rows** (`0` duplicates remaining, verified in `Online_Retail_Cleaned.csv`).
- **Side Effect on Missing Values:** `43` of the removed duplicate rows also had missing `CustomerID` values, explaining why `CustomerID` nulls dropped from `135,080` to `135,037`.

---

## 5. Column Standardization & Data Type Corrections

### Column Name Standardization
All 8 column names were stripped, lowercased, and cleaned via regex (`[^a-zA-Z0-9]+` → `_`). Because the original headers were CamelCase without separators, the standardized columns in `Online_Retail_Cleaned.csv` are:
`invoiceno`, `stockcode`, `description`, `quantity`, `invoicedate`, `unitprice`, `customerid`, `country`.

### Data Types Applied in Notebook (Cell 22) vs. CSV Reload Behavior

| Column | Notebook Target Dtype (Cell 22) | Dtype Upon Reloading CSV (`pd.read_csv`) | Notes |
|---|---|---|---|
| `invoiceno` | `string` (trimmed) | `str` / `object` | Contains alphanumeric `C`-prefixed cancellations |
| `stockcode` | `string` (trimmed) | `str` / `object` | Contains alphanumeric codes and service codes |
| `description` | `string` (trimmed) | `str` / `object` | Missing values filled with `"Unknown"` |
| `quantity` | `Int64` | `int64` | Nullable integer in notebook; no nulls present |
| `invoicedate` | `datetime64[us]` | `str` (parsed in Tasks 2 & 3 via `pd.to_datetime`) | Standard CSV format stores timestamps as strings |
| `unitprice` | `float64` | `float64` | Unit price in GBP (£) |
| `customerid` | `Int64` | `float64` | CSV does not persist Pandas nullable `Int64` when `NaN` values exist |
| `country` | `string` (trimmed) | `str` / `object` | `38` distinct countries across valid sales |

---

## 6. IQR Outlier Analysis & Retention Decisions

Outlier bounds were computed in Cell 23 using `Q1 - 1.5 * IQR` and `Q3 + 1.5 * IQR`:

| Column | Q1 | Q3 | IQR | Lower Limit | Upper Limit | IQR Outliers | Negative Records |
|---|---:|---:|---:|---:|---:|---:|---:|
| `quantity` | `1.00` | `10.00` | `9.00` | `-12.50` | `23.50` | `58,501` | `10,587` |
| `unitprice` | `1.25` | `4.13` | `2.88` | `-3.07` | `8.45` | `39,450` | `2` |

### Why Outliers & Negative Values Were Retained
1. **Wholesale / Bulk Orders:** The UCI Online Retail business sells heavily to wholesale buyers; quantities above `23` (up to `80,995`) represent real bulk transactions rather than sensor/entry errors.
2. **Returns & Cancellations:** Negative `quantity` records (`10,587` rows, largely aligned with `C`-prefixed invoices) are legitimate order reversals required to reconcile gross vs. net revenue in Task 2.
3. **Accounting Adjustments:** The `2` negative `unitprice` rows represent bad-debt/accounting adjustments. Preserving them in the cleaned master file allows Task 2 and Task 3 to filter `quantity > 0`, `unitprice > 0`, and `~is_cancelled` explicitly for modeling while keeping full auditability.

---

## 7. Supplementary Categorical & Domain Observations

Inspection of `Online_Retail_Cleaned.csv` highlights several categorical patterns worth noting for downstream interpretation:
- **Non-Product `stockcode` Entries:** The cleaned dataset retains non-merchandise accounting/shipping codes, including `POST` (`1,256` rows), `DOT` (`710` rows), `M` (`566` rows), `D` (`77` rows), `BANK CHARGES` (`37` rows), `AMAZONFEE` (`34` rows), and `CRUK` (`16` rows).
- **Unspecified Country:** `442` rows (all `442` within valid sales) have `country == "Unspecified"`.
- **Zero-Price Lines:** `1,174` rows have `unitprice == 0.0` (verified in Task 2 Cell 3, all with `quantity > 0`), reflecting free replacements, giveaways, or inventory write-offs.
