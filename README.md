# FMCG Sales Data Cleaning (Python)

Cleaned a 3-year FMCG sales dataset using `pandas` and `numpy`.

## Summary of Run
- Raw rows: 1,100,050
- Duplicates removed: 50
- Final dataset: 1,100,000 rows x 33 columns
- Remaining nulls: 0 across all columns

## Cleaning Steps
- Removed exact duplicate rows before imputation
- Imputed missing `temperature` (mean), `units_sold` (median, cast to `int`), `net_sales` (median), and `discount_pct` (`0.0`)
- Parsed `date` with `errors="coerce"` and exported to `fmcg_cleaned_data.csv`
- ## Validation Screenshot
![FMCG Python Data Cleaning Validation](screenshots/fmcg_python_data_cleaning.jpg) 
