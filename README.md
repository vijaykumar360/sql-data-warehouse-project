# Data Warehouse and Analytics Project
Welcome to the **Data Warehouse and Analytics Project** repository!

This Project demonstrates a comprehensive data warehousing and analytics solution, from building a data warehouse to generating actionable insights. Designed as a portfolio project that highlights industry best practices in data engineering and analytics.

---
## 📖 Project Overview

This project involves:

1. **Data architecture:** Designing a Modern Data Warehouse Using Medallion Architecture **Bronze**, **Silver**, **Gold** layers.
2. **ETL pipelines:** Extracting, transforming, and loading data from source systems into the warehouse.
3. **Data Modeling:** Developing fact and dimension tables optimized for analytical queries.
4. **Analytics & Reporting:** Creating SQL based reports and dashboards for actionable insights.
---
## 🛠️ Important Links & Tools

- **[SQL Server](https://www.microsoft.com/en-in/sql-server/sql-server-downloads) & [SSMS](https://learn.microsoft.com/en-us/ssms/install/install):** to build the data warehouse, develop ETL pipelines, and model the Medallion architecture (Bronze, Silver, and Gold layers).
- **[draw.io](https://www.drawio.com/):** to draw the architecture and the data model.
- **[Notion project steps](https://app.notion.com/p/Data-Warehouse-Project-43803bc59d618097b0d6da76fa8121ef):** every phase and task of the project.

---
## 🚀 Project Requirements

## Building the Data Warehouse (Data Engineering)

### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues prior to analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historization of data is not required.
- **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams.

---

## BI: Analytics & Reporting (Data Analysis)

### Objective
Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights empower stakeholders with key business metrics, enabling strategic decision-making.

---
## 🏗️ Data Architecture

The data architecture for this project follows Medallion Architecture **Bronze**, **Silver**, and **Gold** layers:
![Data Architecture](docs/data_architecture.png)

1. **Bronze Layer**: Stores raw data as-is from the source systems. Data is ingested from CSV Files into SQL Server Database.
2. **Silver Layer**: This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.
3. **Gold Layer**: Houses business-ready data modeled into a star schema required for reporting and analytics.

---
## 📂 Repository Structure

```text
data-warehouse-project/
│
├── datasets/                           # Raw datasets used for the project (ERP and CRM data)
│
├── docs/                               # Project documentation and architecture details
│   ├── ETL.png                         # Diagram showing all different techniques and methods of ETL
│   ├── data_architecture.png           # High-level Medallion architecture diagram (Bronze, Silver, Gold layers)
│   ├── data_catalog.md                 # Catalog of datasets, including field descriptions and metadata
│   ├── data_flow.png                   # Data lineage diagram illustrating data movement from sources to Gold layer
│   ├── data_integration.png            # Entity-relationship diagram showing how CRM and ERP source tables are related
│   ├── data_model.png                  # Star schema data model diagram for gold layer
│   └── naming_conventions.md           # Consistent naming guidelines for tables, columns, and files
│
├── scripts/                            # SQL scripts for ETL and transformations
│   ├── bronze/                         # Scripts for extracting and loading raw data
│   ├── silver/                         # Scripts for cleaning and transforming data
│   └── gold/                           # Scripts for creating analytical models
│
├── tests/                              # Test scripts and quality files
│
├── README.md                           # Project overview and instructions
├── LICENSE                             # License information for the repository
├── .gitignore                          # Files and directories to be ignored by Git
└── requirements.txt                    # Dependencies and requirements for the project
```

