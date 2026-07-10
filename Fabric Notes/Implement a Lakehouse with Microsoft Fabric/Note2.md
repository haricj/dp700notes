# Get Started with Lakehouses in Microsoft Fabric

> [!NOTE]
> **Module:** Get Started with Lakehouses in Microsoft Fabric  
> **Duration:** 58 Minutes  
> **Difficulty:** Beginner  
> **Target Roles:** Data Analyst, Data Engineer, Data Scientist

---

# Table of Contents

- Overview
- What is a Lakehouse?
- Lakehouse Architecture
- Tables vs Files
- Delta Lake
- Security & Governance
- Creating a Lakehouse
- Data Ingestion
- Data Transformation
- OneLake Shortcuts
- Querying Lakehouse Data
- SQL Analytics Endpoint
- Spark Notebooks
- Power BI Integration
- AI Integration
- Best Practices
- DP-700 Exam Tips
- Summary

---

# Overview

A **Lakehouse** combines the flexibility of a **Data Lake** with the performance and reliability of a **Data Warehouse**.

Microsoft Fabric Lakehouses are built on:

- OneLake
- Delta Lake
- Apache Spark
- SQL Analytics Endpoint

This architecture allows organizations to store **structured**, **semi-structured**, and **unstructured** data in one platform while supporting both analytics and AI workloads.

---

# What is a Lakehouse?

A Lakehouse combines:

| Data Lake | Data Warehouse |
|------------|----------------|
| Stores any data format | Structured analytics |
| Highly scalable | Fast SQL queries |
| Low-cost storage | ACID transactions |
| Flexible | Business intelligence |

Instead of maintaining separate systems, a Lakehouse provides both capabilities in one solution.

---

# Lakehouse Architecture

```mermaid
flowchart LR

A[Data Sources]

--> B[Lakehouse]

B --> C[Files]

B --> D[Tables]

C --> E[Spark]

D --> F[SQL Analytics Endpoint]

F --> G[Power BI]

F --> H[Copilot]

F --> I[Fabric IQ]
```

---

# Lakehouse Storage Structure

A Lakehouse contains two main storage areas.

## Tables

Stores **Delta Lake Tables**.

Features:

- Structured data
- SQL support
- ACID transactions
- Schema enforcement
- Power BI connectivity
- Automatic optimization

---

## Files

Stores raw data.

Supports:

- CSV
- JSON
- Parquet
- Images
- Documents
- Any file type

Characteristics:

- No schema enforcement
- Used for staging
- Flexible storage

---

# Tables vs Files

| Feature | Tables | Files |
|----------|--------|-------|
| SQL Query | ✅ | ❌ |
| Schema Enforcement | ✅ | ❌ |
| ACID Transactions | ✅ | ❌ |
| Delta Format | ✅ | ❌ |
| Raw Storage | ❌ | ✅ |
| Power BI | ✅ | Limited |

---

# Delta Lake

Every Lakehouse table is stored as a **Delta Table**.

Delta Lake combines:

```text
Parquet Files

+

Transaction Log
```

---

## Delta Lake Features

### ACID Transactions

Ensures reliable concurrent reads and writes.

---

### Schema Enforcement

Prevents invalid data from entering tables.

---

### Time Travel

Query historical versions of a table.

Useful for:

- Recovery
- Auditing
- Debugging

---

### Efficient Updates

Supports:

- UPDATE
- DELETE
- MERGE

Unlike traditional data lakes.

---

# Security & Governance

Fabric provides multiple security layers.

Workspace Security

↓

Item Permissions

↓

Schema Permissions

↓

Row-Level Security (RLS)

↓

Column-Level Security (CLS)

↓

Sensitivity Labels

---

# AI-Ready Lakehouse

A well-designed Lakehouse supports:

- Copilot
- Fabric IQ
- Data Agents
- Power BI

Best practices:

- Clear table names
- Descriptive columns
- Organized schemas
- Consistent naming conventions

---

# Creating a Lakehouse

When created, Fabric automatically provides:

- Tables folder
- Files folder
- SQL Analytics Endpoint
- Default schema (**dbo**)

Lakehouses are created inside Fabric Workspaces.

---

# Lakehouse Explorer

Used to:

- Upload files
- Create tables
- Browse folders
- Manage schemas
- Reference other lakehouses

---

# SQL Analytics Endpoint

Provides:

- Read-only T-SQL access
- Views
- Functions
- Security
- Power BI connectivity

Cannot modify underlying Delta files.

---

# Schemas

Schemas organize tables into logical business domains.

Examples:

- dbo
- sales
- hr
- finance
- marketing

Benefits:

- Easier navigation
- Better security
- Cross-workspace queries
- Improved AI discoverability

---

# Data Ingestion

Several ingestion options are available.

| Method | Purpose |
|----------|----------|
| Upload | Local files |
| Load to Table | CSV/Parquet → Delta |
| Dataflows Gen2 | Power Query ETL |
| Spark Notebook | Code-based ingestion |
| Data Factory Pipeline | Automated ingestion |

---

# Load to Table

Simple no-code ingestion.

Supports:

- CSV
- Parquet

Options:

- Append
- Overwrite

Automatically creates Delta Tables.

---

# Data Transformation

Fabric supports multiple transformation methods.

## Spark Notebooks

Languages:

- PySpark
- Spark SQL
- Scala

Best for:

- Engineers
- Large datasets
- Advanced transformations

---

## Dataflows Gen2

Uses Power Query.

Best for:

- Analysts
- Citizen Developers
- Low-code ETL

---

## Pipelines

Visual orchestration.

Supports:

- Scheduling
- Automation
- Sequential workflows
- Parallel workflows

---

# OneLake Shortcuts

Shortcuts reference external data without copying it.

Supported sources:

- OneLake
- Azure Data Lake Storage Gen2
- Amazon S3
- Other Lakehouses

Benefits:

- No duplicate storage
- Lower cost
- Single source of truth

---

## Schema Shortcuts

Reference an entire schema.

Example:

```text
Lakehouse A

↓

Shortcut

↓

Lakehouse B

↓

Tables appear locally
```

---

# Querying Data

Lakehouse data can be queried using:

- SQL Analytics Endpoint
- Spark Notebooks
- Power BI

---

# SQL Analytics Endpoint

Supports:

- T-SQL
- Views
- Security
- Reporting

Common uses:

- Ad-hoc queries
- Power BI
- Excel
- Azure Data Studio
- Data validation

---

## SQL Views

Views store reusable SQL logic.

Example use cases:

- Business rules
- Complex joins
- Simplified reporting

---

# Spark Notebooks

Provides advanced analytics.

Supports:

- Spark SQL
- PySpark
- Python Libraries
- Machine Learning

Ideal for:

- Exploratory analysis
- Data science
- Complex transformations

---

## Spark SQL vs PySpark

| Spark SQL | PySpark |
|------------|----------|
| SQL syntax | Python |
| Familiar to SQL users | Flexible programming |
| Simple queries | Advanced transformations |
| Analytics | Machine Learning |

---

# Cross-Workspace Queries

Lakehouses support querying tables across workspaces.

Namespace format:

```text
workspace.lakehouse.schema.table
```

Example:

```text
SalesWorkspace.SalesLake.sales.Customers
```

---

# Power BI Integration

Power BI connects using:

## SQL Analytics Endpoint

Direct SQL queries.

---

## Semantic Model

Business model containing:

- Relationships
- Measures
- Business logic

---

## Direct Lake Mode

Default connection mode.

Benefits:

- Reads Delta files directly
- No import required
- No duplicate datasets
- Excellent performance

---

# AI Integration

Well-designed Lakehouses enable:

```text
Lakehouse

↓

Semantic Model

↓

Power BI

↓

Copilot

↓

Business Users
```

AI capabilities include:

- Natural language queries
- Report generation
- Business insights
- Fabric IQ reasoning

---

# Best Practices

> [!TIP]

Recommended practices:

- Store raw data in **Files**.
- Store curated data in **Tables**.
- Use Delta Tables instead of CSV for analytics.
- Organize tables with schemas.
- Use Shortcuts instead of copying data.
- Build reusable SQL Views.
- Prefer Direct Lake for Power BI.
- Use Spark for large transformations.
- Keep naming conventions consistent.

---

# DP-700 Exam Tips

> [!IMPORTANT]

Know these concepts thoroughly.

| Topic | Remember |
|---------|-----------|
| Lakehouse | Combines Data Lake + Warehouse |
| Tables | Structured Delta data |
| Files | Raw storage |
| Delta Lake | ACID + Time Travel |
| SQL Endpoint | Read-only SQL |
| Spark Notebook | Code-based analytics |
| Direct Lake | Power BI reads Delta directly |
| Shortcuts | Reference external data |
| Schemas | Organize business domains |
| Semantic Model | Business layer for Power BI |

Frequently tested:

- Tables vs Files
- Delta Lake features
- SQL Analytics Endpoint
- Data ingestion options
- Spark vs SQL
- OneLake Shortcuts
- Direct Lake mode
- Semantic Models
- Lakehouse architecture

---

# Summary

Microsoft Fabric Lakehouses provide a unified analytics platform that combines the flexibility of a data lake with the performance of a data warehouse.

Key takeaways:

- Lakehouses store both raw files and structured Delta tables in OneLake.
- The **Files** area is used for raw and semi-structured data, while **Tables** contain optimized Delta Lake tables for analytics.
- Delta Lake adds ACID transactions, schema enforcement, time travel, and efficient updates to data lake storage.
- Data can be ingested using uploads, **Load to Table**, Dataflows Gen2, Spark notebooks, or Data Factory pipelines.
- OneLake Shortcuts eliminate unnecessary data duplication by referencing external storage.
- Data can be queried through the **SQL Analytics Endpoint**, Spark notebooks, or consumed in Power BI.
- **Direct Lake** enables Power BI to read Delta tables directly without importing data.
- Well-structured Lakehouse data forms the foundation for reporting, AI experiences, Copilot, Fabric IQ, and Data Agents across Microsoft Fabric.