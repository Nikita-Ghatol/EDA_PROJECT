# Indian E-Commerce Transaction Analysis | EDA Capstone Project

## Project Overview

This project performs end-to-end Exploratory Data Analysis (EDA) on an Indian e-commerce transactions dataset covering **January 2022 to December 2024**.

The notebook builds a data-processing pipeline using the **Bronze, Silver, and Gold architecture**. It ingests raw transaction data, audits data-quality issues, cleans and transforms the data, creates analytical summary tables, and investigates business questions related to returns, delivery performance, payment methods, regional performance, product categories, customer segments, seasonality, and data anomalies.

The goal is to turn raw e-commerce transaction data into useful business insights and actionable recommendations.

## Project Objectives

- Analyze e-commerce transaction data and identify data-quality issues.
- Clean and transform raw data for reliable analysis.
- Build Bronze, Silver, and Gold data layers.
- Understand return patterns and possible causes of returns.
- Evaluate delivery performance across states and product categories.
- Analyze payment-method trends, including Cash on Delivery (COD).
- Compare revenue and customer performance across regions and categories.
- Explore customer segments, repeat purchases, and customer lifetime value.
- Identify monthly trends, seasonal patterns, and unusual records.
- Develop business recommendations supported by data.

## Technologies Used

- **Python**
- **Apache Spark / PySpark**
- **Spark SQL**
- **Delta Lake**
- **Databricks**
- **Jupyter Notebook**
- **SQL for data analysis**

## Dataset

The project analyzes approximately **2 million e-commerce transaction records** from January 2022 to December 2024.

The notebook works with 30 raw columns containing transaction, product, customer, payment, delivery, return, and rating information.

> **Note:** The raw CSV is not included in this repository by default. Update the input file path in the notebook to point to your dataset before running the project.

## Data Engineering Workflow

The project follows a Medallion Architecture with three layers:

### 1. Bronze Layer – Raw Data

- Ingests the raw CSV file into Spark.
- Preserves the original data without applying cleaning transformations.
- Reads all columns as strings to retain the source values.
- Stores the raw data as a Delta table.

### 2. Silver Layer – Data Cleaning and Transformation

The raw data is cleaned and prepared for analysis.

Key data-quality operations include:

- Removing duplicate transaction IDs.
- Converting columns into appropriate data types.
- Handling invalid discount values using category-level median imputation.
- Recalculating incorrect final prices.
- Identifying delivery dates earlier than transaction dates.
- Recalculating delivery duration.
- Handling missing customer and seller ratings using category medians.
- Replacing missing payment modes and loyalty information with an `Unknown` category.
- Handling negative shipping costs.
- Recalculating GST and refund amounts where required.
- Trimming text values and standardizing state codes.

The notebook also maintains data-quality flags to track important corrections.

### 3. Gold Layer – Business-Level Analysis

Creates aggregated analytical tables for business reporting, including:

- Category summary
- State summary
- Customer and business performance summaries

These tables support the EDA and business analysis.

## Exploratory Data Analysis

The project covers eight major areas:

### 1. Return Analysis

- Return rate by product category.
- Most common return reasons.
- Return rate by state.
- Relationship between seller ratings and returns.
- Time taken by customers to return products.

### 2. Delivery Performance Analysis

- On-time delivery percentage by state.
- Average delivery time by product category.
- Same-state versus cross-state delivery performance.
- Seasonal and monsoon-related delivery patterns.
- Relationship between delivery time and customer ratings.

**On-time delivery definition:** An order delivered within 7 days.

### 3. Payment Mode Analysis

- Distribution of payment methods.
- Payment preferences across states.
- Payment methods by customer segment.
- Payment preferences by device.
- Return rates by payment mode.
- Estimated savings from shifting a portion of COD orders to UPI.

### 4. Regional Performance Analysis

- Revenue by state.
- Average Order Value (AOV) by state.
- Customer distribution across regions.
- Return rates by state.
- Regional revenue concentration and expansion opportunities.

### 5. Product Category Analysis

- Revenue contribution by category.
- Shipping cost comparison.
- Return rates by category.
- Average customer ratings.
- Average Order Value.
- Seasonal category performance.

### 6. Customer Segmentation and Lifetime Value

- AOV by customer segment.
- Return rates across segments.
- Repeat purchase behavior.
- Customer Lifetime Value (CLV) based on three-year customer spending.
- Loyalty program effectiveness.
- Device preferences by customer segment.

### 7. Time Series and Seasonality Analysis

- Monthly revenue trends.
- Seasonal sales peaks, including festive and summer periods.
- Day-of-week sales patterns.
- Year-over-year revenue growth.
- Return seasonality.

### 8. Outlier and Anomaly Analysis

- Unusually high product prices.
- Extremely long delivery times.
- Unusual session durations.
- Zero-GST transactions.
- Negative shipping costs.
- Summary of data-quality corrections.

## Business Recommendations

The notebook develops recommendations using the analytical results:

1. **Payment Optimization:** Evaluate shifting 20% of completed COD orders to UPI to reduce estimated COD handling costs.
2. **Return Reduction:** Investigate electronics returns related to defective products, wrong items, and quality issues. Strengthen seller quality checks.
3. **Seller Performance:** Prioritize coaching or reviewing sellers with ratings below 3 stars because the notebook compares their return rates with higher-rated sellers.
4. **Delivery Improvement:** Identify states below the 90% on-time delivery target and prioritize fulfilment improvements.
5. **Regional Expansion:** Monitor revenue concentration in Maharashtra and Delhi and explore expansion opportunities in states such as Uttar Pradesh, West Bengal, and Madhya Pradesh.

The notebook calculates estimated financial impacts from the transaction data. These estimates are analytical scenarios, not guaranteed savings.

## Project Structure

```text
Indian-Ecommerce-EDA/
│
├── EDA1 Ecommerce Capstone Analysis.ipynb
└── README.md
```

If you add the dataset or exported charts, update this structure accordingly.

## How to Run the Project

1. Clone or download this GitHub repository.
2. Open the notebook in a compatible Databricks environment.
3. Upload or connect the e-commerce transactions CSV dataset.
4. Update the `RAW_PATH` variable in the notebook to the correct dataset location.
5. Ensure that the required Databricks catalog and permissions are available.
6. Run the notebook cells in sequence.
7. Review the data-quality audit, cleaned Silver table, Gold summary tables, EDA results, and recommendations.

The notebook uses Databricks-specific paths and catalog/table operations, so it may require changes to run in a local Jupyter environment.

## Key Learning Outcomes

- Understanding the end-to-end data analytics workflow.
- Working with large datasets using PySpark.
- Performing data cleaning and quality checks.
- Using Spark SQL for analytical queries.
- Understanding Medallion Architecture and Delta Lake.
- Performing business-focused EDA.
- Translating analytical findings into business recommendations.

## Author

**Nikita Ghatol**

Computer Engineering Student | Big Data Analytics

---

*This project was developed as an EDA Capstone Project to practice big data processing, data cleaning, SQL-based analysis, and business decision-making using e-commerce transaction data.*
