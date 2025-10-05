# Azure Databricks Lakehouse: End-to-End Retail Data Warehouse
This project demonstrates a production-grade implementation of a Medallion Architecture (Lakehouse) on Azure Databricks, transforming raw retail data (Orders, Customers, Products) into a curated Star Schema for advanced business intelligence and analytics.

# Project Overview & Goal
The primary goal was to build an automated, scalable, and fully governed ELT pipeline to support reliable reporting on sales and profitability.

Component	        Technical Goal
Data Model	    Implementation of a Star Schema (Fact: Orders; Dimensions: Customers, Products) in the Gold Layer.
Integrity	      Enforcement of Data Quality (Expectations) and guaranteed Exactly Once processing across all stages.
Modernization	  Utilization of advanced Databricks features: Unity Catalog, Delta Live Tables (DLT), and PySpark OOP for code maintainability.

# Architecture & Data Governance
The pipeline follows the industry-standard Medallion Architecture using Delta Lake as the file format across all layers.

Layer	             Purpose	                                                                                                         Key Technology
Bronze (Raw)	   Stores raw, source-aligned Parquet files from ADLS Gen2. Serves as the immutable landing zone.	                   Auto Loader (for ingestion)
Silver (Clean)	 Applies basic cleaning, standardization, and initial data quality checks. Data is deduplicated and enriched.	     PySpark & Delta Tables
Gold (Curated)	 Contains the final Dimensional Model (Star Schema) optimized for fast querying by BI tools (e.g., Power BI)       Delta Live Tables (DLT)
                 and advanced analytics.	             

# Data Governance (Unity Catalog):

Centralized Access: Configured the Unity Catalog to manage permissions and discoverability across all data objects (Catalogs, Schemas, and External Locations).

Secure Access: Ensured secure connection to ADLS Gen2 using Azure Access Connectors instead of deprecated methods (SAS tokens or Service Principals).

# Key Technical Achievements
Data Ingestion & State Management (Bronze Layer)
Idempotent Incremental Loading: Implemented Auto Loader with Spark Structured Streaming to guarantee Exactly Once processing. The pipeline tracks file processing state using a designated Checkpoint Location, ensuring only new data is ingested, even during job failures or restarts.

Dynamic Task Execution: Used a single parameterized ingestion notebook orchestrated via a Databricks Workflows For-Each Loop. This allowed the same code to handle incremental loads for three different tables (Orders, Customers, Products).

Advanced Data Warehousing (Gold Layer)
SCD Type 1 Implementation: Coded manual, production-ready logic for the Customer Dimension using the Delta Lake MERGE INTO statement. This technique efficiently handles Update + Insert (Upsert) logic for managing non-historical customer attribute changes.

SCD Type 2 Automation with DLT: Leveraged the declarative Delta Live Tables (DLT) framework to implement the Product Dimension (SCD Type 2). DLT automatically handles complex history tracking by managing the start_date and end_date columns, requiring minimal code.

Data Quality Enforcement: Defined Expectations within the DLT pipeline to validate critical data constraints (e.g., 'product_id is not null'). Set actions to DROP invalid records, ensuring only clean, conforming data populates the Gold Layer.

Code Quality & Reusability (Silver Layer)
PySpark OOP: Incorporated Python Object-Oriented Programming (OOP), defining Classes to encapsulate and reuse complex PySpark logic, such as Window Functions (dense_rank) and custom aggregation routines.

Catalog-Registered Functions: Created and stored reusable Python and SQL functions directly within the Unity Catalog. This enables any downstream user or notebook to instantly call specialized functions (e.g., calculating discounted price) without defining dependencies.

# Orchestration & Automation
Non-Linear Workflow Design: Designed a multi-stage Databricks Workflow to maximize compute efficiency by running all Silver-layer transformations in parallel.

Granular Dependencies: Enforced precise dependencies, ensuring the Gold Fact Table job only starts after both the SCD Type 1 Dimension and the DLT SCD Type 2 Dimension are successfully completed.

---------------------------
# Repository Structure
The code is organized to align directly with the Medallion Architecture.

/data: Source retail data files (Parquet).

/notebooks: All PySpark/Delta logic, separated by Bronze, Silver, and Gold layers.

/workflows: Exported Databricks Workflow job definition file.




              

                 
