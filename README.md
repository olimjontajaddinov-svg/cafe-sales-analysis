# ☕ Cafe Sales Analytics — Data Audit, Cleaning & Visualization

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numeric%20Ops-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualizations-11557C?style=for-the-badge)
![Rows](https://img.shields.io/badge/Clean%20Rows-9%2C974-0A66C2?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

> **Turn messy POS exports into reliable business insights.** An end-to-end Python data analytics workflow auditing, logically cleaning, and visualizing **10,000 cafe sales transactions** (`dirty_cafe_sales.csv`).

---

## ✨ Project Highlights

* 🔍 **Deep Data Quality Audit:** Uncovers missing values (`NaN`) alongside sneaky text placeholders like `UNKNOWN` and `ERROR` before any data is altered.
* 🛠️ **Smart Logical Imputation:** Recovers missing unit prices, calculates `Total Spent`, and restores unique-price menu items without guessing blindly.
* 📈 **Clear Visual Storytelling:** Compares data health before and after cleaning while highlighting top-earning items, 2023 monthly trends, payment methods, and order locations.

---

## 🔄 Three-Stage Workflow

| Stage | Notebook | What Happens Here |
| :--- | :--- | :--- |
| **1. Audit** 🔎 | `notebooks/01_audit.ipynb` | Inspects dataset shape, duplicates, missing values, and hidden error tokens per column |
| **2. Clean** 🧹 | `notebooks/02_cleaning.ipynb` | Normalizes bad tokens, parses dates/numbers, imputes missing values logically, casts types, and exports `clean_cafe_sales.csv` |
| **3. Visualize** 📊 | `notebooks/03_charts.ipynb` | Generates four crisp Matplotlib charts saved under `images/` |

---

## 🧹 Cleaning Rules & Key Metrics

* **Raw Dataset:** `10,000` rows across `8` columns (`dirty_cafe_sales.csv`)
* **Error Token Cleanup:** Converts `'UNKNOWN'`, `'ERROR'`, and blank strings into proper `NaN` values
* **Logical Restoration Rules:**
  * Fills missing `Price Per Unit` using known `Item` prices
  * Computes `Total Spent = Quantity × Price Per Unit` where possible
  * Maps unique unit prices back to menu items (`$1.0 → Cookie`, `$1.5 → Tea`, `$2.0 → Coffee`, `$5.0 → Salad`)
* **Categorical Handling:** Labels remaining missing `Item`, `Payment Method`, and `Location` values as `'Unknown'` so valid revenue records stay intact
* **Final Output:** **`9,974` clean rows** saved (`26` rows dropped where financial fields could not be recovered)

---

## 📂 Repository Structure

```text
cafe-sales-analytics/
├── 📁 data/
│   ├── 📄 raw/dirty_cafe_sales.csv      # Original untouched dataset (10,000 rows)
│   └── 📄 clean/clean_cafe_sales.csv      # Cleaned dataset (9,974 rows)
├── 📁 notebooks/
│   ├── 📓 01_audit.ipynb                # Data quality audit & summary table
│   ├── 📓 02_cleaning.ipynb             # Logical cleaning, imputation & CSV export
│   └── 📓 03_charts.ipynb               # Matplotlib visual analysis
├── 📁 images/
│   ├── 🖼️ quality_before_after.png      # Problematic values before vs. after cleaning
│   ├── 🖼️ item_revenue.png              # Total revenue by product (Top-3 highlighted)
│   ├── 🖼️ monthly_trend.png             # 2023 monthly sales revenue trend
│   └── 🖼️ payment_location.png          # Revenue by payment method & location
├── 📄 .gitignore
└── 📄 README.md
