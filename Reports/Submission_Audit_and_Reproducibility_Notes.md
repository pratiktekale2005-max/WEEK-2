# Submission Audit & Reproducibility Notes

This document records the exact audit findings across all existing notebooks, datasets, CSVs, charts, and PDFs in `Weintern_Week 2/`, separating **verified accurate deliverables** from **reproducibility/documentation issues** that remain in the untouched original files.

---

## 1. Verified Deliverables (Confirmed Accurate & Consistent)

The following files were inspected and cross-checked with exact numerical consistency:

| Deliverable | Verification Result |
|---|---|
| `datasets/raw/Online Retail.xlsx` | Present (`541,909` rows × `8` columns). |
| `datasets/processed/Online_Retail_Cleaned.csv` | Present (`536,641` rows × `8` columns, `0` duplicates, `135,037` nulls solely in `customerid`). |
| `Reports/Data_Quality_Metrics.csv` & `Reports/Data_Cleaning_Report.txt` | Metrics (`541,909 → 536,641`, `5,268 → 0` duplicates, `136,534 → 135,037` nulls, `10,587` negative qty, `2` negative price) match `Task_1` outputs and the cleaned CSV. |
| `Reports/01`–`06_*.png` (6 Task 2 charts) | All 6 PNG files exist, are readable, and match `Task_2` outputs. |
| `Reports/EDA_Report.pdf` | Valid **7-page PDF** (Page 1 summary + Pages 2–7 for charts `01`–`06`). All numbers on Page 1 match `Task_2` notebook outputs exactly. |
| `Reports/Model_Performance_Comparison.csv` & `Reports/Sales_Prediction_Results.csv` | Recomputing `MAE`, `RMSE`, and `R²` from the `69` rows of `Sales_Prediction_Results.csv` matches `Model_Performance_Comparison.csv` and Page 2 of `Sales_Prediction_Report.pdf` identically. |
| `Reports/Feature_Importance.png` | Matches `Task_3` Cell 7 baseline Random Forest feature importances (`lag_7 = 0.2440`, `dayofweek = 0.2328`, etc.). |
| `Reports/Sales_Prediction_Report.pdf` | Valid **4-page PDF** matching `Task_3` tuning parameters, CV MAE (`8,795.58`), metrics table, 4-series prediction plot, and baseline RF feature importance plot. |

---

## 2. Known Execution-Order & "Run All" Issues (Original Notebooks Untouched)

Because the original notebooks were preserved without modification, running **Restart & Run All** on them as-is will encounter the following issues:

### A. `Task_1/Data_Cleaning.ipynb`
1. **Hard Crash at Cell 17 (`exec=21`):**
   - Cell 17 defines `required_columns = ["invoice_no", "stock_code", ..., "customer_id"]` (with underscores), while the column standardization step produces `['invoiceno', 'stockcode', ..., 'customerid']` (no underscores).
   - Cell 17 currently contains a saved `ValueError: Missing columns: ['invoice_no', 'stock_code', 'invoice_date', 'unit_price', 'customer_id']`, which halts top-to-bottom execution.
2. **Redundant / Out-of-Order Cells:**
   - Cleaning logic is split across Cells 9–13 and repeated in Cells 20–22, with diagnostic checks in Cells 14–19.
   - Cell 21 (`exec=26`) printed `BEFORE CLEANING: Total rows: 536641` (instead of `541909`) because `df_clean` had already been deduplicated in memory prior to that execution (`exec=25` is missing).

### B. `Task_2/Exploratory_Data_Analysis.ipynb`
1. **Hard Crash at Cell 9 (`exec=13`):**
   - Cell 9 references `top_products.head(1)` **before** Cell 10 (`exec=12`) defines `top_products`. A fresh top-to-bottom run raises `NameError: name 'top_products' is not defined`.
2. **PDF Generation Order (`Cell 12` vs. `Cell 17`):**
   - Cell 12 (`exec=22`) builds `EDA_Report.pdf` expecting `04_Top_10_Best_Selling_Products.png`, but Cell 17 (`exec=21`) is the cell that creates that PNG. On a clean run without pre-existing PNGs, Page 5 (`04_Top_10_Best_Selling_Products.png`) would be omitted.
3. **Stale Saved Outputs in Cells 13, 14, and 16:**
   - Although `04_Top_10_Best_Selling_Products.png` was subsequently created (Cell 17) and `EDA_Report.pdf` was rebuilt to **7 pages** (Cell 12), Cells 13 (`exec=16`), 14 (`exec=19`), and 16 (`exec=20`) were not re-run afterward and still display `MISSING`, `Actual PDF Pages: 6`, and `Image exists: False`.
4. **Inline Package Install & Structure:**
   - Cell 15 runs `%pip install pypdf` inline; the notebook has `0` markdown cells and an empty Cell 18 (`exec=None`).

### C. `Task_3/Sales_Prediction.ipynb`
1. **Package Install After Import (`Cell 3` vs. `Cell 4`):**
   - Cell 3 (`exec=6`) imports `scikit-learn` (`LinearRegression`, `RandomForestRegressor`), while Cell 4 (`exec=5`) runs `%pip install scikit-learn`. On a fresh environment without `scikit-learn` installed, Cell 3 fails with `ModuleNotFoundError`.
2. **Duplicate PDF Generation Cells (`Cell 11` & `Cell 12`):**
   - Both Cell 11 (`exec=13`) and Cell 12 (`exec=14`) execute identical code writing `../Reports/Sales_Prediction_Report.pdf`.
3. **Minor Code & Formatting Notes:**
   - Cell 1 retains a `Pandas4Warning` for `Series.dt.dayofweek` (deprecated in favor of `day_of_week`).
   - The notebook has `0` markdown cells and an empty trailing Cell 13 (`exec=None`).

---

## 3. Chart vs. PDF & Root Structure Discrepancies

1. **`Actual_vs_Predicted_Sales.png` vs. `Sales_Prediction_Report.pdf` (Page 3):**
   - `Reports/Actual_vs_Predicted_Sales.png` (generated in `Task_3` Cell 6 before hyperparameter tuning) plots **only 3 series**: `Actual Sales`, `Linear Regression`, and `Random Forest`.
   - Page 3 of `Reports/Sales_Prediction_Report.pdf` (generated in Cells 11/12 after tuning) plots **all 4 series**, including `Tuned Random Forest`.
2. **`Feature_Importance.png` Scope:**
   - Both `Reports/Feature_Importance.png` and Page 4 of `Sales_Prediction_Report.pdf` visualize feature importances from the **baseline** `RandomForestRegressor` (`random_forest_model`, `max_depth=10`), not the tuned model (`best_rf_model`, `max_depth=5`).
3. **Root `Readme.md/` Directory:**
   - `Readme.md` in the project root is an **empty folder**, not a Markdown file; `SUBMISSION_README.md` provides the root documentation without altering the folder structure.

---

## 4. Recommended Cleanup (If Approved Later)

To make all three notebooks pass **Restart & Run All** cleanly without changing business logic or outputs:
1. Remove/fix Cell 17 and redundant cells in `Task_1/Data_Cleaning.ipynb` and re-run sequentially.
2. Move Cell 10 and Cell 17 before Cell 9 and Cell 12 in `Task_2/Exploratory_Data_Analysis.ipynb`, remove Cell 15/18, and re-run sequentially.
3. Remove `%pip install scikit-learn` (Cell 4), duplicate Cell 12, and empty Cell 13 in `Task_3/Sales_Prediction.ipynb`, add `Tuned Random Forest` to `Actual_vs_Predicted_Sales.png`, and re-run sequentially.
4. Remove the empty `Readme.md/` folder and rename `SUBMISSION_README.md` to `README.md`.
