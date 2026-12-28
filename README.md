# Retail Store Sales Analysis (Python & Pandas)

An end-to-end exploratory data analysis (EDA) and data cleaning project in Python (Pandas) analyzing 12,575 retail store transactions across product categories, sales channels, and monthly trends.

## Pandas Techniques & Skills Used
* **Data Quality Auditing:** Automated profiling of data types, null counts/percentages, unique cardinalities, and duplicate transaction checks.
* **Smart Missing Value Imputation:** Domain-driven recovery of missing `price_per_unit`, `quantity`, and `total_spent` values using cross-column math (`total_spent / quantity`) and item-level price mapping (`groupby().mean()` + `.map()`).
* **Time-Series Analysis:** Monthly revenue aggregation using `.dt.to_period('M')`, Month-over-Month (MoM) growth (`.shift()`, `.pct_change()`), cumulative revenue (`.cumsum()`), and 3-month rolling averages (`.rolling(window=3).mean()`).
* **Grouping & Ranking:** Multi-level aggregations (`.agg()`) and Top-N item rankings overall (`.nlargest()`) and within each category (`.groupby().head(3)`).

## Project Workflow
1. **Load & Standardize:** Standardized missing tokens (`UNKNOWN`, `ERROR`, `None`, `N/A`) on load and normalized column names to `snake_case`.
2. **Data Quality Audit:** Audited 12,575 raw rows, identifying 0 duplicate IDs, 0 negative values, and missing values in `item` (9.65%), `price_per_unit` (4.84%), `quantity` (4.80%), `total_spent` (4.80%), and `discount_applied` (33.39%).
3. **Data Cleaning:** Imputed recoverable numeric fields, labeled unrecoverable text/flags as `'Unknown'`, and retained **11,971 clean transactions** for analysis.
4. **Sales & Trend Analysis:** Evaluated overall KPIs, Online vs. In-Store performance, monthly trends, top customers/products, and payment/discount breakdowns.

## Key Findings
* **Overall Revenue:** **$1,552,071.00** across 11,971 valid transactions, with an Average Order Value (AOV) of **$129.65**.
* **Channel Split:** Online sales slightly outperformed In-Store sales (**$791,401** across 6,068 orders vs. **$760,670** across 5,903 orders).
* **Top Categories:** **Butchers** ($208,118) and **Electric household essentials** ($203,813.50) led category revenue.
* **Payment Preferences:** **Cash** was the highest-grossing payment method ($537,710), followed closely by Digital Wallet ($507,279) and Credit Card ($507,082).

## Repository Contents
* `retail_sales_analysis.ipynb` — Complete Jupyter Notebook containing data auditing, cleaning logic, analysis code, and outputs.
