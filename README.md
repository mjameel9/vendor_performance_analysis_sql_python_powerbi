<h1 align="center">Vendor Performance Analysis - Inventory and Sales</h1>

*Analyzing vendor efficiency and profitability using SQL, Python, and Power BI to support strategic inventory management decisions and promotional activities.*

<hr style="height:2px; border:none; color:#333; background-color:#333;">

## 📌 Table of Contents
- [Overview](#overview)
- [Business Problem](#business-problem)
- [Datasets](#datasets)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Research Questions & Key Findings](#research-questions--key-findings)
- [Dashboard](#dashboard)
- [Final Recommendations](#final-recommendations)

<hr style="height:2px; border:none; color:#333; background-color:#333;">

## Overview
The objective of this project is to assess vendor performance and inventory dynamics, providing strategic insights for informed purchasing, pricing, and inventory optimization. A complete data pipeline is built using SQL for the ETL process, Python for analysis and hypothesis testing, and Power BI for visualization.
<hr style="height:2px; border:none; color:#333; background-color:#333;">

## Business Problem
Effective inventory and sales management is critical for the growth and profitability of a vendor's business. This project aims to:

- Identify underperforming brands that need pricing or promotional adjustments.
- Determine vendor contributions to sales and profits.
- Investigate inventory turnover inefficiency.
- Statistically validate differences in vendor profitability.
<hr style="height:2px; border:none; color:#333; background-color:#333;">

## Datasets
- Multiple CSV files located in the /data/ folder (sales, vendors, inventory) of size around 2 GB.
- Vendor Summary table created from ingested data and used for analysis in Python.
<hr style="height:2px; border:none; color:#333; background-color:#333;">

## Tools & Technologies
- SQL (Common Table Expressions, Joins, Filtering)
- Python (Pandas, NumPy, Matplotlib, Seaborn, Scipy)
- Power BI (DAX, Interactive Visualizations)
- GitHub
<hr style="height:2px; border:none; color:#333; background-color:#333;">

## Project Structure
```text
vendor_performance_analysis_sql_python_powerbi/
│
├── README.md
├── .gitignore
│
├── analysis_notebooks/                  # Jupyter notebooks
|   ├── exploratory_data_analysis.ipynb
|   ├── vendor_performance_analysis.ipynb
│
├── scripts/                    # Python scripts for ingestion and processing of data
|   ├── ingestion_db.py
|   └── get_vendor_summary.py
│
├── dashboards_powerbi/                  # Power BI dashboard file
|   ├── dashboard_vendor_performance_analysis.pbix
|   └── dashboard_vendor_performance_analysis.pdf
```
<hr style="height:2px">

## Data Cleaning & Preparation

- Corrected data types, handled outliers, and merged lookup tables.
- Created vendor summary tables with vendor-level metrics.
- Removed transactions with:
  * Gross Profit ≤ 0
  * Profit Margin ≤ 0
  * Sales Quantity = 0
<hr style="height:2px">

## Exploratory Data Analysis (EDA)
#### Negative or Zero Values Detected:
  - Gross Profit: Min -52,002.78 (loss-making sales)
  - Profit Margin: Min -∞ (sales at zero or below cost)
  - Unsold Inventory: Indicating slow-moving stock
#### Outliers Identified:
  - High Freight Costs (up to 257K)
  - Large Purchase/Actual Prices
#### Correlation Analysis:
  - Weak between Purchase Price & Profit
  - Strong between Purchase Qty & Sales Qty (0.999)
  - Negative between Profit Margin & Sales Price (-0.179)
<hr "height:2px">

## Research Questions & Key Findings
1. **Brands for Promotions:** 198 brands with low sales but high profit margins.
2. **Top Vendors:** Top 10 vendors contribute to 65.69% of total purchases → risk of over-reliance.
3. **Bulk Purchasing Impact:** 72% of cost savings per unit in large orders
4. **Inventory Turnover:** $2.71M worth of unsold inventory
5. **Vendor Profitability:**
   - Vendors with High Sales - 31.17%
   - Vendors with Low Sales - 41.55%
6. **Hypothesis Testing:**  Statistically significant difference in profit margins → distinct vendor strategies
<hr "height:2px">

## Dashboard
- The Power BI Dashboard shows:
  * Vendor-wise Sales and Margins for Top-performing vendors
  * Inventory Turnover
  * Bulk Purchase Savings
  * Performance Heatmaps
<img width="1352" height="762" alt="Screenshot 2025-12-30 083743" src="https://github.com/user-attachments/assets/208a7f65-cc39-44c0-a350-3c4e8a94ab5e" />
<hr "height:2px">

## Final Recommendations
- Diversify vendor base to reduce risk of over-reliance.
- Optimize bulk order strategies to reduce costs.
- Reprice slow-moving, high-margin brands.
- Clear unsold inventory strategically.
- Optimize marketing campaigns for underperforming brands.
<hr "height:2px>

## Author & Contact
#### Mohammed Jameel
🔗 [Portfolio](https://github.com/mjameel9?tab=repositories)
