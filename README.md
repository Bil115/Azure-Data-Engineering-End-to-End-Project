# Azure Data Engineering End-to-End Project

## Project Overview

This project demonstrates the design and implementation of an end-to-end Azure Data Engineering solution using Azure Data Factory (ADF), Azure Data Lake Storage Gen2 (ADLS Gen2), Azure SQL Database, and Azure DevOps.

The solution ingests data from multiple sources, applies transformations using a Medallion Architecture (Bronze, Silver, and Gold layers), implements incremental loading using watermark files, and incorporates source control and CI/CD practices through Azure DevOps.

## Project Architecture

Data Sources
→ Azure Data Factory
→ Bronze Layer (Raw Data)
→ Silver Layer (Transformed Data)
→ Gold Layer (Business Views)
→ Analytics & Reporting

## Technologies Used

* Azure Data Factory (ADF)
* Azure Data Lake Storage Gen2 (ADLS Gen2)
* Azure SQL Database
* Azure DevOps
* Git Version Control
* ARM Templates
* Parquet Files
* JSON Files

## Data Sources

The project ingests data from multiple sources:

* Azure SQL Database
* On-Premises Source
* API Source

## Bronze Layer

The Bronze Layer stores raw ingested data without business transformations.

Features:

* Raw data storage
* Incremental loading
* Parquet file storage
* Source data preservation

## Silver Layer

The Silver Layer applies cleansing and transformation logic.

Features:

* Data standardization
* Business rule implementation
* Data quality improvements
* Upsert logic

## Gold Layer

The Gold Layer provides business-ready datasets for reporting and analytics.

Examples:

* Top Airlines by Revenue
* Flight Performance Analysis
* Business Reporting Views

## Incremental Loading Strategy

The solution implements incremental loading using a watermark file approach.

Process:

1. Read the previous load timestamp from a JSON file.
2. Load only new records from the source system.
3. Capture the latest timestamp from the current load.
4. Update the watermark JSON file.
5. Use the updated watermark in the next execution.

This approach minimizes data movement and improves pipeline performance.

## Azure DevOps Integration

The project is integrated with Azure DevOps for source control and deployment.

Implemented Features:

* Repository Integration
* Branching Strategy
* Feature Branch Development
* Pull Requests
* Merge Operations
* ARM Template Generation

## Key Learnings

* Azure Data Factory Pipeline Development
* Incremental Data Loading
* Medallion Architecture
* Data Flow Transformations
* Git and Azure DevOps Workflows
* Data Engineering Best Practices

## Future Enhancements

* Databricks Integration
* PySpark Transformations
* Delta Lake Implementation
* Automated CI/CD Pipelines
* Advanced Monitoring and Alerting
