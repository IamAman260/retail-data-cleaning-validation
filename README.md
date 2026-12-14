# Retail Data Cleaning & Structural Validation

A Python/Pandas project that profiles and cleans a retail orders dataset while preserving the original source and documenting every cleaning decision.

## Dataset
- Source file supplied for this project: `orders.csv` (renamed to `orders_raw.csv` in the project package).
- Raw size: **9,994 rows × 16 columns**.
- The original raw dataset is retained unchanged for comparison.

## Files
- `orders_raw.csv` — unchanged source data.
- `orders_clean.csv` — cleaned output.
- `data_profile.csv` — raw column types, missing counts, and distinct-value counts.
- `cleaning_log.csv` — issue, applied rule, and number of rows affected.
- `retail_data_cleaning.ipynb` — reproducible cleaning and validation notebook.

## Cleaning decisions
- One missing `Ship Mode` value and four placeholder values (`Not Available` / `unknown`) are standardized to `Unknown`. Rows are retained.
- Exact duplicate rows: **0** found; no rows removed.
- `Order Date` is parsed and stored as `YYYY-MM-DD`.
- Text whitespace is trimmed where applicable; `Product Id` identifiers are preserved.
- Numeric checks validate non-negative prices, positive quantities, and discount percentages from 0 to 100.

## Validation results
- Final row count: **9,994** (unchanged).
- Exact duplicate rows remaining: **0**.
- Missing values remaining: **0**.
- Date parsing and numeric range checks pass.

## Run locally
Install dependencies:
```bash
pip install pandas jupyter
```
Keep all CSV files and the notebook in the same folder, then run:
```bash
jupyter notebook retail_data_cleaning.ipynb
```
