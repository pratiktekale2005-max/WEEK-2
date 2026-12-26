# Business Insights & Sales Prediction Model Evaluation

**Covered Notebooks:** `Task_2/Exploratory_Data_Analysis.ipynb`, `Task_3/Sales_Prediction.ipynb`  
**Covered Deliverables:** `Reports/EDA_Report.pdf`, `Reports/01`–`06_*.png`, `Reports/Model_Performance_Comparison.csv`, `Reports/Sales_Prediction_Results.csv`, `Reports/Sales_Prediction_Report.pdf`

---

## Part I: Exploratory Data Analysis — Business Findings & Caveats

### 1. Revenue & Transaction Segmentation
Across `536,641` cleaned records (`2010-12-01` to `2011-12-09`):
- **Valid Sales (`524,878` rows):** Generated **`£10,642,110.80`** in gross revenue across `5,572,420` units (`£20.28` average revenue per line item; 99th percentile line revenue is `£183.60`).
- **Returns & Cancellations (`10,589` rows):** Totaled **`-£916,103.85`**, reducing net revenue across the full dataset to **`£9,726,006.95`** (returns offset roughly **`8.61%`** of gross sales).
- **Zero-Price Records (`1,174` rows):** Contributed `£0.00` revenue (`unitprice == 0.0`), representing non-billed adjustments, samples, or write-offs.

### 2. Geographic Concentration
- Sales span **`38` countries** and **`4,338` identified customers** (`132,186` valid sales lines lack a `CustomerID`).
- The **United Kingdom** generates **`£9,001,744.09`** (**`84.59%`** of gross sales), followed distantly by the **Netherlands** (`£285,446.34`), **EIRE** (`£283,140.52`), **Germany** (`£228,678.40`), and **France** (`£209,625.37`).
- **Business Implication:** Revenue is heavily concentrated in a single domestic market, creating geographic dependency risk while leaving clear room for European/international wholesale expansion.

### 3. Seasonality, Weekday Patterns, & Data Caveats
- **Monthly Trend & Q4 Peak:** Monthly revenue climbs sharply from `£757,841.38` (`2011-08`) to `£1,056,435.19` (`2011-09`), `£1,151,263.73` (`2011-10`), and peaks in **`2011-11` at `£1,503,866.78`** (pre-holiday wholesale stocking).
- **Critical `2011-12` Caveat:** The drop to `£637,790.33` in `2011-12` is **not** a seasonal collapse—the dataset ends on **`2011-12-09`**, so December reflects only 9 calendar days of transactions.
- **Weekday Pattern & Saturday Closure:** **Thursday** is the highest-revenue day (`£2,199,292.57`, **`20.67%`** of gross sales), followed closely by Tuesday (`£2,175,700.51`). **Saturday has zero valid sales** (`NaN` in `05_Sales_by_Weekday.png` and `0.00` in daily resampling), reflecting weekend/Saturday operational closure, while Sunday (`£806,790.78`) runs at roughly 37–45% of weekday volume.

### 4. Product Volume vs. Revenue Skew
- By **quantity sold**, `PAPER CRAFT , LITTLE BIRDIE` ranks #1 (`80,995` units), followed by `MEDIUM CERAMIC TOP STORAGE JAR` (`78,033` units).
- By **gross revenue**, however, `DOTCOM POSTAGE` ranks #1 (`£206,248.77`), followed by `REGENCY CAKESTAND 3 TIER` (`£174,156.54`) and `PAPER CRAFT , LITTLE BIRDIE` (`£168,469.60`).
- **Business Implication:** Product-level dashboards should separate shipping/postage codes (`DOTCOM POSTAGE`, `POSTAGE`) from physical SKUs and track both unit volume and revenue to avoid distortion from single bulk orders.

### 5. Strategic Recommendations
1. **Protect UK Core While Diversifying EU Wholesale:** Retain high-frequency UK accounts while targeting growth in top-performing EU markets (Netherlands, Ireland, Germany, France).
2. **Align Fulfillment & Staffing to Mid-Week Peaks:** Concentrate warehouse capacity, picking labor, and B2B promotions around **Tuesday–Thursday**, when order volume peaks, and schedule maintenance on Saturdays.
3. **Close Customer ID Capture Gaps:** `25.18%` of valid sales lines (`132,186 / 524,878`) lack a `CustomerID`, limiting retention, RFM segmentation, and churn modeling.
4. **Monitor High-Value Returns:** Reducing the `8.61%` gross return/cancellation offset (`£916k`) directly improves net margin.

---

## Part II: Sales Prediction — Model Evaluation & Diagnostics

### 1. Modeling Setup (`Task_3/Sales_Prediction.ipynb`)
- **Target:** Daily gross sales revenue (`374` calendar days aggregated from `524,878` valid sales rows).
- **Features (`11` total):** `year`, `month`, `day`, `dayofweek`, `is_weekend`, `lag_1`, `lag_7`, `lag_14`, `lag_30`, `rolling_mean_7`, `rolling_mean_30` (shifted by 1 day to prevent target leakage).
- **Dataset Size After Lag Window:** `344` complete daily rows (`275` training days: `2010-12-31` to `2011-10-01`; `69` test days: `2011-10-02` to `2011-12-09`).

### 2. Model Comparison & Metric Interpretation

Values verified identically across `Model_Performance_Comparison.csv`, `Sales_Prediction_Results.csv`, and `Sales_Prediction_Report.pdf`:

| Model | MAE (£) | RMSE (£) | R² Score | Assessment |
|---|---:|---:|---:|---|
| **Linear Regression** | `22,240.99` | `32,115.13` | `-0.0556` (`-0.06`) | **Underperforms baseline mean** |
| **Random Forest** (`n_estimators=100, max_depth=10`) | `13,744.74` | `24,425.82` | `0.3894` (`0.39`) | Captures weekly non-linearity |
| **Tuned Random Forest** (`n_estimators=200, max_depth=5, min_samples_leaf=2`) | **`13,737.52`** | **`23,970.11`** | **`0.4120`** (`0.41`) | **Best overall generalization** |

- **MAE vs. RMSE Gap:** Across all models, `RMSE` (`£23,970–£32,115`) is much larger than `MAE` (`£13,738–£22,241`), signaling that a small number of extreme high-revenue test days dominate squared error.
- **Why Linear Regression Has Negative R² (`-0.06`):**
  - A negative $R^2$ means the linear model has higher squared error than a flat horizontal line at the test mean.
  - Retail daily sales exhibit sharp **non-linear weekday/weekend drops** (Saturdays = `£0.00`, Sundays ≈ `£12k–£34k`, weekdays ≈ `£40k–£89k`). Linear Regression cannot represent step-changes across days of the week, underpredicting busy weekdays (`~£30k–£44k` vs `£60k–£114k`) and predicting **impossible negative revenue on Saturdays** (e.g., `-£713.53` on `2011-10-15`, `-£1,644.50` on `2011-10-29`, `-£5,715.88` on `2011-11-26`, `-£4,430.57` on `2011-12-03`).
- **Why Tuned Random Forest Outperforms Baseline Random Forest:**
  - Hyperparameter tuning via 3-fold `TimeSeriesSplit` (`CV MAE = £8,795.58`) reduced tree depth (`max_depth: 10 → 5`), increased ensemble size (`n_estimators: 100 → 200`), and enforced `min_samples_leaf=2`.
  - Constraining tree complexity curbed overfitting to Jan–Sep noise, cutting test `RMSE` by `£455.71` (`24,425.82 → 23,970.11`) and raising `R²` from `0.39` to `0.41`.
  - Note that `min_samples_leaf=2` prevents exact `0.00` leaf predictions on Saturdays (`£49.86–£194.04` predicted vs `0.00` actual in `Sales_Prediction_Results.csv`), whereas baseline RF (`min_samples_leaf=1`) predicted `0.00` on 9 of 10 test Saturdays.

### 3. Feature Importance Analysis (`Feature_Importance.png`)
From the baseline Random Forest (`Task_3` Cell 7):
1. **`lag_7` (`0.2440`)** and **`dayofweek` (`0.2328`)** together account for **`47.68%`** of predictive importance, confirming strong **7-day cyclical ordering behavior**.
2. **`is_weekend` (`0.1052`)** adds another `10.52%`, separating Saturday closures and lower Sunday volume from Mon–Fri wholesale activity.
3. **`rolling_mean_30` (`0.0947`)** and **`rolling_mean_7` (`0.0869`)** capture medium- and short-term seasonal momentum heading into Q4.
4. **`year` (`0.0000`)** carries zero importance because `343` of the `344` modeling rows fall in `2011` (only `2010-12-31` is in `2010`).

### 4. Key Model Limitations
1. **Q4 Holiday Extrapolation Ceiling:** Random Forests cannot predict values above the maximum leaf averages observed in the training set (`Jan–Sep 2011`). The 69-day test window (`Oct–Dec 2011`) includes major Q4 surges—most notably `2011-11-14` (`£114,237.40` actual vs `£53,895.44` tuned RF) and `2011-12-09` (`£200,900.98` actual vs `£53,107.37` tuned RF)—which account for the bulk of the `£23,970.11` RMSE and limit `R²` to `0.41`.
2. **Single-Year History (`~11` Months):** Without prior-year Q4 (`Oct–Dec 2010`) training data, no model can learn year-over-year holiday seasonality.
3. **One-Step Horizon Assumption:** Using `lag_1` and `rolling_mean_7` assumes yesterday's realized sales are known, making the current feature set suitable for **next-day forecasting** rather than multi-week recursive forecasting without iterative prediction.
4. **Calendar-Zero Days Included in Training:** Including Saturdays (`£0.00` closed days) alongside active trading days depresses linear fits and adds noise to overall error metrics.
