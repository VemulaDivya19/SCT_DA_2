# Task 02: Data Cleaning and Preparation

**SkillCraft Technology – Data Analyst Internship**

## Overview
This project demonstrates data cleaning and preprocessing using **Python** and the **Pandas** library on the Superstore Sales dataset.

## Key Steps Performed
1. **Data Loading:** Imported `Sample_-_Superstore.csv` into a Pandas DataFrame (204 rows, 18 columns).
2. **Missing Value Handling:** Identified missing values in `Postal Code` and `Sales`. Imputed missing `Postal Code` entries with `'00000'` and dropped records missing critical `Sales` values.
3. **Duplicate Removal:** Detected and removed 4 exact duplicate records.
4. **Data Type Conversion:** Converted `Order Date` and `Ship Date` from string (`object`) format to `datetime64[ns]`, standardized `Postal Code` as zero-padded strings, and ensured numeric types (`float64`/`int64`) for financial metrics.
5. **Data Export:** Saved the cleaned dataset (198 rows, 18 columns) to `Cleaned_Superstore_Data.csv`.

## Repository Structure
- `Sample_-_Superstore.csv` — Raw input dataset
- `SCT_DA_2.ipynb` — Jupyter Notebook with complete Python cleaning code and execution outputs
- `Cleaned_Superstore_Data.csv` — Final cleaned dataset ready for analysis
- `README.md` — Project documentation
