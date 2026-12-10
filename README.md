# Python Data Warehouse Project (Medallion Architecture)

An end-to-end data warehouse and data transformation pipeline built in **Python** using **pandas**, structured around a **Medallion Architecture (Bronze, Silver, Gold)** to transform raw CRM, ERP, and sales datasets into analytics-ready dimension and fact tables.

---

## Architecture Overview

- **Bronze Layer (Raw Ingestion):** Loads raw source CSV files (`CRM`, `ERP`, product and category datasets) without altering source semantics, preserving a clean starting point for traceability.
- **Silver Layer (Data Cleaning & Standardization):** Handles missing values, trims whitespace, standardizes keys and categorical codes (such as country mappings and category IDs), parses dates, and resolves data inconsistencies.
- **Gold Layer (Dimensional Modeling / Star Schema):** Joins and shapes cleaned datasets into analytical dimension (`dim_*`) and fact (`fact_*`) tables ready for BI reporting (such as Power BI) analysis.

---

## Project Structure
```text
python-data-warehouse-project/
├── data/
│   ├── bronze/          # Raw CSV source files
│   ├── silver/          # Cleaned and standardized datasets
│   └── gold/            # Final dimension and fact tables (Star Schema)
├── scripts/
│   ├── bronze/          # Ingestion scripts
│   ├── silver/          # Cleaning and standardization scripts
│   └── gold/            # Modeling and join scripts
├── README.md
└── requirements.txt
