# Apple Retail Sales: EDA & Multi-Year Revenue Forecasting

An end-to-end analysis of Apple retail sales data, combining exploratory analysis of sales drivers with two independent long-range revenue forecasting models (Holt-Winters and Polynomial Regression).

## 1. Project Goal

Merge Apple's transactional sales, product, and sales-channel records into a single master dataset, clean and explore it, then forecast future revenue over both a 5-year and a 10-year horizon to support long-term business/strategic planning.

## 2. Data Sources

Three raw Excel files, merged on `sale_id`:

| File | Content |
|---|---|
| `Apple New .xlsx` | Sales channel information |
| `Products and sales.xlsx` | Product-level sales details |
| `Sales only.xlsx` | Core sales transaction records |

Merged dataset: **11,500 rows x 24 columns**, spanning **2022-01-01 to 2024-12-31**.

**Key columns:** `sale_date`, `year`, `quarter`, `month`, `country`, `region`, `city`, `sales_channel`, `payment_method`, `customer_segment`, `customer_age_group`, `previous_device_os`, `customer_rating`, `return_status`, `product_name`, `category`, `storage`, `color`, `unit_price_usd`, `discount_pct`, `units_sold`, `discounted_price_usd`, `revenue_usd`.

## 3. Data Cleaning & Preparation

**Missing values identified:**

| Column | Missing % |
|---|---|
| `previous_device_os` | 70.1% |
| `storage` | 41.8% |
| `customer_rating` | 29.2% |

**Handling:**
- `storage` missing values filled with `'None'` (device has no expandable/variable storage option).
- `customer_rating` missing values imputed with the median rating.
- `previous_device_os` dropped — too sparse (70% missing) to impute reliably.
- `discounted_price_usd` dropped as a noise/redundant column (derivable from `unit_price_usd` and `discount_pct`).
- Columns remaining after cleanup: 22.

**Outlier handling:**
- `revenue_usd` and `units_sold` inspected via boxplots overall and by `customer_segment` / `category`.
- `revenue_usd` log-transformed (`log1p`) to reduce right-skew for modeling stability.

**Encoding:**
- Categorical columns (`sales_channel`, `category`, `customer_segment`, `payment_method`, `region`, `customer_age_group`, `return_status`) label-encoded for downstream use.
- Final cleaned dataset exported as `master_df_clean.csv` (11,500 rows x 23 columns).

## 4. Exploratory Data Analysis

- Correlation heatmaps generated before and after dropping noise columns to check relationships between numeric sales metrics.
- Revenue and units-sold outliers visualized overall and broken down by customer segment and product category to spot skewed or unusual sub-groups.

## 5. Forecasting Models

Both models are built on `revenue_usd` aggregated to **monthly totals**.

### Model A — Holt-Winters Exponential Smoothing (5-year forecast)
- Additive trend + additive seasonality, `seasonal_periods=12` (captures monthly seasonality).
- Forecasts the next 60 months (5 years), then rolled up into quarterly and yearly views.
- **Average predicted yearly revenue (next 5 years): $6,709,302.60**

### Model B — Polynomial Regression, degree 2 (10-year forecast)
- Captures the broader multi-year growth curve using `month_index` as the sole predictor, degree 2 chosen to avoid extreme overfitting.
- Forecasts the next 120 months (10 years), rolled up into quarterly and yearly views.
- **Average predicted yearly revenue (next 10 years): $21,117,892.88**

Both forecasts are visualized against historical monthly revenue (line charts), plus yearly bar charts and quarterly trend/step charts to communicate seasonality and growth trajectory.

## 6. Model Evaluation

Holt-Winters fit evaluated against actual historical monthly revenue:

| Metric | Value |
|---|---|
| MAE | $34,317.60 |
| RMSE | $48,994.67 |
| MAPE | 6.94% |

A MAPE under 7% indicates the model tracks historical revenue closely, supporting reasonable confidence in the short-to-medium-term forecast.

## 7. Outputs

- `master_retail_data.csv` — merged raw dataset (pre-cleaning).
- `master_df_clean.csv` — cleaned, encoded dataset used for modeling.
- Forecast tables: monthly, quarterly, and yearly predicted revenue for both the 5-year (Holt-Winters) and 10-year (Polynomial) horizons.

## 8. Key Takeaways

- Revenue shows a clear upward trend with monthly seasonality, well captured by Holt-Winters over the medium term.
- The polynomial model projects stronger long-term (10-year) average annual revenue, reflecting the accelerating growth curve, but polynomial extrapolation should be treated with more caution the further out it projects.
- Combining a seasonal short/medium-term model with a long-term trend model gives complementary views: Holt-Winters for near-term planning and staffing/inventory, polynomial regression for high-level long-range strategy.

## 9. Tools & Libraries

`pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly.express`, `scikit-learn` (`LabelEncoder`, `PolynomialFeatures`, `LinearRegression`, evaluation metrics), `statsmodels` (`ExponentialSmoothing`). Notebook: `Apple_Sales.ipynb` (Python 3, Google Colab environment).
