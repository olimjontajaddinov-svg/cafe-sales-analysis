# cafe-sales-analysis
2023-yil kafe savdo ma'lumotlari (dirty_cafe_sales.csv) auditi, tozalash va Matplotlib vizualizatsiyasi (Pandas, NumPy, Matplotlib).
# Cafe Sales Analytics — Data Audit, Cleaning & Visualization

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numeric%20Ops-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualizations-11557C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

An end-to-end data analysis portfolio project using **Python**, **Pandas**, **NumPy**, and **Matplotlib** to audit, clean, and visualize a 10,000-row cafe transaction dataset (`dirty_cafe_sales.csv`).

---

## Project Overview

Raw retail and cafe POS exports frequently suffer from placeholder tokens (`UNKNOWN`, `ERROR`), missing prices, uncalculated totals, and incomplete categorical records. This project walks through a reproducible three-stage workflow:

1. **Data Quality Audit (`notebooks/01_audit.ipynb`)** — Quantifies missing values (`NaN`) and hidden error tokens (`UNKNOWN`, `ERROR`) across all columns before modification.
2. **Logical Cleaning & Imputation (`notebooks/02_cleaning.ipynb`)** — Standardizes placeholders, parses dates and numeric columns, recovers missing financial values and unique-price items deterministically, and exports `clean_cafe_sales.csv`.
3. **Visual Analysis (`notebooks/03_charts.ipynb`)** — Produces four publication-ready Matplotlib charts comparing data quality before/after cleaning and analyzing revenue by item, month, payment method, and order location.

---

## Repository Structure

```text
cafe-sales-analytics/
├── data/
│   ├── raw/
│   │   └── dirty_cafe_sales.csv      # Original untouched dataset (10,000 rows)
│   └── clean/
│       └── clean_cafe_sales.csv      # Cleaned dataset (9,974 rows)
├── notebooks/
│   ├── 01_audit.ipynb                # Initial data quality inspection & metrics
│   ├── 02_cleaning.ipynb             # Cleaning, logical imputation & export
│   └── 03_charts.ipynb               # Matplotlib visualizations
├── images/
│   ├── quality_before_after.png      # Problematic value rates before vs. after
│   ├── item_revenue.png              # Total revenue by product (Top-3 highlighted)
│   ├── monthly_trend.png             # 2023 monthly revenue trend
│   └── payment_location.png          # Revenue breakdown by payment method & location
├── .gitignore
└── README.md
