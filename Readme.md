# Retail Data Engineering Capstone Project
### End-to-End Metadata-Driven Spark Pipeline on Databricks

This project demonstrates a complete end-to-end data engineering pipeline on Databricks, implementing industry-standard practices including:

Metadata-driven ingestion (scalable, reusable ingestion framework)
Data cleansing & transformation using PySpark
Bronze → Silver architecture
Business KPI computation & analytics
Well-documented notebooks with comments

The pipeline ingests 3 retail datasets—Customer, Sales, and Product data—performs transformations, and produces business insights such as regional revenue, customer lifetime value, and monthly sales trends.

## Project Structure
/
│── metadata_config.json
│── 01_ingestion.ipynb
│── 02_transformation.ipynb
│── 03_kpi_analysis.ipynb
│── README.md
└── Capsone_folder/

## Datasets
  customer.csv	 
  accounts.json
  branches.json	
  transactions.csv

All datasets are ingested dynamically using metadata.

## Pipeline Architecture
  ### Bronze layer (Data ingestion)
    Metadata-driven ingestion using JSON config
    Supports multiple formats (CSV, JSON)
    Captures corrupt/bad records
    Minimal transformations → “raw but readable”
  ### Silver layer (Joined + Cleaned data)
    Duplicate removal
    Null handling
    Date standardization
    Joins across Customers, Sales, Products
    Derived fields (transaction_month)
  ### Analytics layer ( KPIs & Outputs)
    Revenue analysis
    Product sales ranking
    Customer value analytics
    Monthly trends
