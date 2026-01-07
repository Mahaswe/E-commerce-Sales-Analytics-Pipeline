# E-Commerce Sales Analytics Pipeline

## Overview
This project implements an end-to-end **Data Engineering pipeline** for analyzing e-commerce sales data using **Databricks, PySpark, Delta Lake, and AWS S3**.

The pipeline follows the **Medallion Architecture (Bronze → Silver → Gold)** to transform raw transactional data into clean, analytics-ready datasets and business KPIs.

---

## Architecture
- **Bronze Layer**: Raw data ingestion from source files
- **Silver Layer**: Data cleaning, de-duplication, and standardization
- **Gold Layer**: Aggregations, KPIs, and fact–dimension modeling

---

## Project Structure
E-Commerce-Sales-Analytics-Pipeline/
│
│
├── notebooks/
│ ├── 01_setup_catalog_and_schemas.ipynb
│ ├── 02_bronze_ingestion.ipynb
│ ├── 03_silver_transformations.ipynb
│ └── 04_gold_aggregations.ipynb
│
├── outputs/
│
├── final_documentation/
│ └── E-Commerce Analytics Pipeline.pdf
│
└── README.md
