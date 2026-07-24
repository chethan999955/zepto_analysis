# Zepto E-Commerce Inventory Analysis (SQL)

## Overview
This project analyzes a real-world-style inventory dataset (~3,700 SKUs across 14 product categories) modeled on Zepto, a quick-commerce grocery platform. Using PostgreSQL, the project covers the full workflow of a data analysis task: setting up the schema, exploring and cleaning raw data, and writing business-focused SQL queries to extract actionable insights around pricing, discounting, stock availability, and inventory weight.

## Dataset
- **Source file:** `zepto_v2.csv`
- **Size:** ~3,732 product records, 9 columns
- **Columns:** Category, name, mrp, discountPercent, availableQuantity, discountedSellingPrice, weightInGms, outOfStock, quantity
- **Categories:** 14, including Fruits & Vegetables, Dairy Bread & Batter, Beverages, Munchies, Personal Care, Home & Cleaning, and more

## Tools Used
- PostgreSQL
- SQL (DDL, DML, aggregate functions, CASE statements, filtering, sorting)

## Project Workflow

### 1. Database & Table Setup
Created a `zepto` table with appropriate data types and a `sku_id` primary key to store product-level data.

### 2. Data Exploration
- Checked row counts and sampled records
- Checked for `NULL` values across all key columns
- Listed distinct product categories
- Compared in-stock vs out-of-stock product counts
- Identified duplicate product names (multiple SKUs per product)

### 3. Data Cleaning
- Removed invalid rows where `mrp` or `discountedSellingPrice` was 0
- Converted `mrp` and `discountedSellingPrice` from paise to rupees for readability and consistency

### 4. Business Analysis (Key Questions Answered)
1. **Best-value products** — Top 10 products ranked by discount percentage
2. **High-MRP out-of-stock products** — Premium products (MRP > ₹300) currently unavailable, useful for restocking priority
3. **Estimated revenue per category** — Revenue potential calculated as `discountedSellingPrice × availableQuantity`, grouped by category
4. **Low-discount premium products** — Products with MRP > ₹500 but less than 10% discount
5. **Top 5 categories by average discount** — Categories offering the steepest average discounts
6. **Price-per-gram analysis** — Best value-for-money products (weight ≥ 100g) ranked by price per gram
7. **Weight-based product segmentation** — Products classified into Low (<1000g), Medium (1000–5000g), and Bulk (>5000g) categories
8. **Total inventory weight per category** — Aggregate stock weight per category, useful for logistics and warehousing

## Key Skills Demonstrated
- Relational database design (DDL)
- Data quality checks and data cleaning using SQL
- Unit conversion and data transformation
- Aggregate functions (`SUM`, `AVG`, `COUNT`) with `GROUP BY`
- Conditional logic using `CASE WHEN`
- Business-oriented query writing translating raw data into actionable insights (pricing strategy, restocking, inventory logistics)

## Files in This Repository
- `zepto_project.sql` — Full SQL script: schema creation, data cleaning, and analysis queries
- `zepto_v2.csv` — Raw dataset used for the analysis

## How to Run
1. Create a PostgreSQL database
2. Import `zepto_v2.csv` into a staging table (or directly into `zepto` after adjusting column order/types)
3. Run `zepto_project.sql` sequentially to recreate the schema, clean the data, and execute the analysis queries
