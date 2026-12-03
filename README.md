# 🏎️ Formula 1 Lakehouse Data Engineering & Analytics Platform

**An End-to-End Data Engineering, Incremental Processing and Business Intelligence Solution using Azure Databricks**

## 🚀 Project Overview

This project implements a modern Lakehouse-based data engineering and analytics platform built around Formula 1 data.

The solution integrates distributed data processing, Medallion Architecture, incremental batch ingestion, Delta Lake storage, workflow orchestration and SQL-driven business intelligence to transform raw Formula 1 data into structured, analytics-ready datasets.

The platform is organised into three interconnected components:

1. **Lakehouse Data Engineering Pipeline** – End-to-end data ingestion, transformation and dimensional modelling.
2. **Incremental Data Processing Framework** – Batch-aware ingestion, processing state management and automated workflow orchestration.
3. **Interactive Analytics Dashboard** – SQL-powered data exploration and performance analytics using Databricks SQL Dashboards.

## 🏗️ Solution Architecture

![Formula 1 Lakehouse Architecture](architecture/formula1-lakehouse-architecture.png)

The platform follows a Medallion Architecture to progressively transform raw data into business-ready analytical datasets.

**Data Sources → Landing Zone → Bronze → Silver → Gold → Analytics Dashboard**

### Medallion Data Architecture

| Layer | Engineering Implementation |
|---|---|
| Bronze | Raw data ingestion and Delta Lake persistence |
| Silver | Data cleansing, standardisation, transformation and validation |
| Gold | Dimensional modelling, analytical aggregations and business-ready datasets |

## 📌 Project Components

### 01. Lakehouse Data Engineering Pipeline

A scalable data processing pipeline developed using Azure Databricks and PySpark.

**Key Engineering Capabilities:**
- Distributed data ingestion and processing using Apache Spark.
- Multi-layer data transformation through Medallion Architecture.
- Delta Lake-based storage and table management.
- Data cleansing, schema standardisation and validation.
- Relational transformations and multi-table joins.
- Dimensional modelling for analytical workloads.
- Development of driver, constructor and race performance datasets.
- SQL-based analytical transformations and aggregations.

### 02. Incremental Data Ingestion & Batch Orchestration Framework

An incremental processing framework designed to identify, track and process newly available data batches while maintaining processing state.

**Key Engineering Capabilities:**
- Automated identification of unprocessed data batches.
- Metadata-driven batch selection and execution.
- Control-table-based batch lifecycle management.
- Processing status tracking using `in_progress` and `completed` states.
- Batch-specific Delta Lake writes using conditional overwrite and `replaceWhere`.
- MERGE-based updates for batch processing metadata.
- Databricks Jobs-based workflow orchestration.
- Task-value-based parameter passing between workflow tasks.

### 03. Formula 1 Analytics & Business Intelligence Dashboard

### 1. Driver Championship Standings
![Driver Championship Standings](Formula1-Analytics-Dashboard/screenshots/driver-championship-standings.png.png)

### 2. Constructor Championship Standings
![Constructor Championship Standings](Formula1-Analytics-Dashboard/screenshots/constructor-championship-standings.png.png)

### 3. Dominant Drivers of All Time
![Dominant Drivers of All Time](Formula1-Analytics-Dashboard/screenshots/dominant-drivers-all-time.png.png)

### 4. Dominant Teams of All Time
![Dominant Teams of All Time](Formula1-Analytics-Dashboard/screenshots/dominant-teams-all-time.png.png)

An interactive analytical dashboard developed using Databricks SQL to transform curated Gold-layer datasets into meaningful Formula 1 insights.

**Key Capabilities:**
- SQL-driven analytical reporting.
- Interactive data visualisation.
- Driver and constructor performance analysis.
- Race-level and season-level insights.
- Analytical consumption of curated Gold-layer datasets.
- Data-driven exploration of Formula 1 performance metrics.

## ⚙️ Pipeline Orchestration & Execution Evidence

The Formula 1 Lakehouse pipeline is orchestrated using **Azure Databricks Workflows**, enabling structured execution, dependency management, and monitoring of full-refresh and incremental processing workflows.

### 1. Incremental Batch Processing

**Job:** `job_formula1_incremental_batch_operation`

Implements batch-oriented incremental ingestion with controlled processing and batch-specific execution.

**Execution Screenshot:**

![Incremental Batch Operation](execution-evidence/incremental-batch-operation.png)

---

### 2. Lakehouse Full Refresh

**Job:** `job_formula1_lakehouse_full_refresh`

Orchestrates the full-refresh workflow across the configured Lakehouse processing stages.

**Execution Screenshot:**

![Lakehouse Full Refresh](execution-evidence/lakehouse-full-refresh.png)

---

### 3. Lakehouse Incremental Refresh

**Job:** `job_formula1_lakehouse_incremental_refresh`

Executes incremental Lakehouse refresh operations to process newly ingested or updated data.

**Execution Screenshot:**

![Lakehouse Incremental Refresh](execution-evidence/lakehouse-incremental-refresh.png)

---

### Orchestration Capabilities

- Databricks Workflows-based job orchestration
- Multi-task execution and task dependency management
- Batch-oriented incremental processing
- Full-refresh and incremental-refresh strategies
- Job execution monitoring and task-level status tracking

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Cloud Data Platform | Azure Databricks |
| Distributed Processing | Apache Spark, PySpark |
| Programming | Python |
| Querying & Analytics | SQL, Databricks SQL |
| Storage & Table Format | Delta Lake |
| Data Architecture | Medallion Architecture, Dimensional Modelling |
| Pipeline Orchestration | Databricks Workflows / Jobs |
| Version Control | Git, GitHub |
| Business Intelligence | Databricks SQL Dashboards |

## 🔄 End-to-End Data Flow

1. **Ingestion:** Raw Formula 1 datasets are ingested into the landing and Bronze layers.
2. **Transformation:** Data is cleaned, standardised and transformed through the Silver layer.
3. **Data Modelling:** Gold-layer tables are created to support analytical queries and reporting.
4. **Incremental Processing:** New batches are identified and processed using batch metadata and control-table tracking.
5. **Orchestration:** Databricks Jobs coordinate the execution of pipeline tasks.
6. **Analytics:** Curated datasets are consumed through Databricks SQL Dashboards for interactive analysis.

## 🎯 Engineering Concepts Demonstrated

- Lakehouse Architecture
- Medallion Data Architecture
- Distributed Data Processing
- Incremental ETL Processing
- Metadata-Driven Batch Management
- Delta Lake Transactional Operations
- Data Quality and Validation
- Dimensional Data Modelling
- SQL Analytics
- Workflow Orchestration
- Version Control and Collaborative Development

## 📂 Repository Structure

- `Formula1-Project/` – Core Lakehouse data engineering pipeline.
- `Incremental-Load-Processing/` – Incremental ingestion and batch orchestration framework.
- `Formula1-Analytics-Dashboard/` – Databricks SQL analytics dashboard resources.

## 📊 Project Results

Screenshots, analytical outputs and execution evidence will be maintained separately in the repository to demonstrate the pipeline transformations, batch processing lifecycle and dashboard insights.

## 👩‍💻 Author

**Akarshita Kochhar**

Data Engineering | Python | SQL | PySpark | Azure Databricks | Delta Lake | Data Analytics
