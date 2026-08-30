# CodeAlpha Data Analytics Internship: Web Scraping, EDA & Data Visualization

## Project Overview
This repository contains the complete Python workflow covering 
**Task 1 (Web Scraping)**,
**Task 2 (Exploratory Data Analysis)**, 
and 
**Task 3 (Data Visualization)** 
for the CodeAlpha Data Analytics Internship.

The project extracts live multi-category e-commerce product listings, evaluates data quality, calculates summary metrics, and generates visual distributions across prices, ratings, and categories.

## Repository Files
* `real_ecommerce_products.ipynb`: Jupyter Notebook containing extraction logic, data profiling, summary tables, and visual plots.
* `real_ecommerce_products.csv`: Clean tabular dataset containing 100 extracted commercial items.
* `ecommerce_eda_summary.png`: Exported 3-panel visualization dashboard summarizing price distributions, top categories, and rating correlations.

## Tech Stack
* **Language:** Python
* **Data Extraction:** `requests`, `json`
* **Data Processing & EDA:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`

## Implementation Details

### Task 1: Web Scraping & Ingestion
* Ingested live commercial product data across multiple segments (kitchen accessories, groceries, watches, beauty, fragrances, furniture, home decor).
* Extracted 7 attributes per product: `Title`, `Category`, `Brand`, `Price_USD`, `Discount_Percent`, `Rating`, and `Stock`.
* Exported the structured data into `real_ecommerce_products.csv`.

### Task 2: Exploratory Data Analysis (EDA)
* Audited data health: verified dimensions (100 rows, 7 columns) and confirmed zero missing or null entries.
* Computed statistical metrics:
  * Price: $0.79 to $13,999.99 (Mean: $646.68, Median: $14.99)
  * Star Ratings: 2.53 to 4.99 (Mean: 3.85 / 5.0)
  * Stock Quantities: 2 to 100 units (Mean: 54.40 units)
* Performed category-level aggregations to analyze average selling prices, customer satisfaction scores, and discount margins.

### Task 3: Data Visualization
Built a multi-panel exploratory dashboard using `seaborn` and `matplotlib`:
* **Price Distribution:** Histogram with KDE curve displaying right-skewed pricing concentrated in budget and mid-tier items.
* **Top 5 Product Categories:** Ranked horizontal bar plot comparing listing volumes across major departments.
* **Rating vs. Price:** Multi-class scatter plot mapping customer sentiment against pricing levels.
