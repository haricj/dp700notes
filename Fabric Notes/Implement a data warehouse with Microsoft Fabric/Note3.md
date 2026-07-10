# Load Data into a Microsoft Fabric Data Warehouse

> **Module Duration:** 1 Hour 1 Minute  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Overview

A Microsoft Fabric Data Warehouse is only useful when data can be loaded efficiently and consistently from source systems.

Fabric provides multiple methods to ingest data depending on:

- Source system
- Data volume
- Transformation requirements
- Refresh frequency
- Automation needs

This module focuses on three primary loading methods:

- Data Pipelines (Copy Jobs)
- T-SQL
- Dataflow Gen2

It also covers loading strategies such as full loads, incremental loads, staging tables, surrogate keys, and Slowly Changing Dimensions (SCD).

---

# Learning Objectives

After completing this module, you should be able to:

- Choose between Full and Incremental loading.
- Understand warehouse staging.
- Load Dimension and Fact tables.
- Handle Slowly Changing Dimensions (SCD).
- Load data using Copy Jobs.
- Load data using T-SQL.
- Load data using Dataflow Gen2.
- Select the appropriate loading method.

---

# Data Warehouse Loading Process

```text
Source Systems

↓

Choose Load Strategy

↓

Stage Data

↓

Load Dimension Tables

↓

Load Fact Tables

↓

Power BI / Analytics
```

---

# Data Load Strategies

The first decision is:

> **How much data should be loaded?**

Two common strategies exist:

- Full Load
- Incremental Load

---

# Full Load

A **Full Load** replaces all existing warehouse data.

Process

```text
Delete Existing Data

↓

Reload Everything
```

Characteristics

- Simple
- Easy implementation
- Longer execution time
- Uses more resources

Best for

- Initial migration
- Small datasets
- Complete refreshes

---

# Incremental Load

Only loads:

- New records
- Updated records
- Deleted records (if tracked)

```text
Yesterday

↓

Today's Changes

↓

Warehouse Updated
```

Benefits

- Faster
- Less data movement
- Preserves history
- Lower resource usage

Best for

- Daily refresh
- Hourly refresh
- Production systems

---

# Full vs Incremental

| Full Load | Incremental Load |
|------------|-----------------|
| Reload all data | Load only changes |
| Simpler | More complex |
| Slower | Faster |
| Initial load | Daily refresh |
| Replaces data | Preserves history |

---

# Staging Area

Data should not load directly into Fact tables.

Instead:

```text
Source

↓

Staging

↓

Transformation

↓

Warehouse
```

Purpose

- Validate data
- Clean data
- Convert types
- Apply business rules
- Improve performance

---

# Why Use Staging?

Advantages

- Safer loading
- Easier troubleshooting
- Preserve raw data
- Reduce warehouse locking

---

# Business Keys

Business Keys come from source systems.

Examples

- CustomerID
- ProductCode
- EmployeeNumber

Example

```text
CustomerID = CUST00125
```

---

# Surrogate Keys

Warehouse-generated integer keys.

Example

```text
CustomerKey = 512
```

Advantages

- Stable
- Faster joins
- Independent of source systems

---

# Why Both Keys?

Business Key

- Tracks original source

Surrogate Key

- Used inside warehouse

```text
CustomerID

↓

CustomerKey

↓

Fact Table
```

---

# Warehouse Loading Order

Always load:

```text
Dimensions

↓

Facts
```

Reason

Fact tables require Dimension surrogate keys.

---

# Slowly Changing Dimensions (SCD)

Dimensions change over time.

Example

Customer changes address.

Question:

Should history be preserved?

SCD answers this.

---

# SCD Types

| Type | Description |
|------|-------------|
| Type 0 | Never changes |
| Type 1 | Overwrite existing value |
| Type 2 | New row for every change |
| Type 3 | Previous value stored in another column |
| Type 4 | History stored in separate table |
| Type 5 | Type 4 + Type 1 |
| Type 6 | Type 2 + Type 3 |

---

# Type 1 SCD

Old value replaced.

```text
Old Address

↓

New Address
```

History

❌ Lost

Use when

- Correcting mistakes
- History not important

---

# Type 2 SCD

Creates a new record.

```text
Customer

↓

Version 1

↓

Version 2

↓

Version 3
```

History

✅ Preserved

Additional columns usually include

- ValidFrom
- ValidTo
- IsActive

Best for

- Customer Address
- Product Price
- Employee Department

---

# Fact Table Loading

Fact tables use surrogate keys.

Process

```text
Stage Sales

↓

Lookup CustomerKey

↓

Lookup ProductKey

↓

Lookup DateKey

↓

Insert FactSales
```

Never load Fact tables before Dimensions.

---

# Loading Methods in Fabric

Three primary methods:

- Data Pipelines
- T-SQL
- Dataflow Gen2

---

# Method 1 — Data Pipelines

Data Pipelines provide a **low-code** ETL experience.

Components include

- Copy Activity
- Dataflow
- Stored Procedure
- Notebook
- Control Flow

---

# Copy Job

Copy Jobs provide wizard-driven ingestion.

Steps

```text
Source

↓

Destination

↓

Column Mapping

↓

Run
```

Supports

- Full Copy
- Incremental Copy

---

# Copy Job Workflow

1. Create Copy Job
2. Select Source
3. Select Destination
4. Choose Load Mode
5. Configure Mapping
6. Save
7. Run

---

# Scheduling Pipelines

Pipelines support automatic execution.

Schedule options

- Hourly
- Daily
- Weekly

Pipeline Monitoring

- Run History
- Success
- Failure
- Error Logs

---

# Method 2 — T-SQL

Provides maximum flexibility.

Useful when

- Advanced ETL
- Automation
- SQL Developers

---

# COPY INTO

Bulk loads files.

Supports

- CSV
- Parquet

Example

```sql
COPY INTO dbo.Sales
FROM 'Sales.csv'
```

---

# COPY INTO Sources

Supports

- Azure Blob Storage
- ADLS Gen2
- OneLake

---

# Authentication

Possible methods

- Shared Access Signature (SAS)
- Storage Key
- Workspace Identity (OneLake)

---

# Rejected Rows

COPY supports

```text
REJECTED_ROW_LOCATION
```

Purpose

Store failed records separately.

Advantages

- Successful rows still load
- Easier troubleshooting

---

# Cross Database Queries

Fabric supports querying multiple assets.

```text
Warehouse

↓

Lakehouse

↓

Warehouse
```

Uses

Three-part naming

```text
Database.Schema.Table
```

---

# CTAS

Create Table As Select

Creates a new table.

```sql
CREATE TABLE SalesSummary

AS

SELECT ...
```

Use when

- New tables
- Transformations
- Data marts

---

# INSERT...SELECT

Loads existing tables.

```sql
INSERT INTO FactSales

SELECT ...
```

Use when

- Existing destination
- Incremental loading

---

# External SQL Tools

Supported

- SQL Server Management Studio (SSMS)
- Azure Data Studio
- Other SQL Clients

---

# Method 3 — Dataflow Gen2

Low-code ETL using Power Query.

Ideal for

- Business Analysts
- Citizen Developers

---

# Dataflow Workflow

```text
Connect

↓

Transform

↓

Destination

↓

Publish
```

---

# Import Sources

Supports

- Databases
- CSV
- Excel
- Cloud Storage
- APIs

---

# Transformations

Power Query supports

- Rename Columns
- Change Types
- Merge
- Split
- Filter
- Sort
- Group
- Calculated Columns

---

# Copilot in Dataflow

Copilot generates Power Query steps.

Example

```text
Multiply Quantity by Price

↓

Create TotalRevenue
```

Benefits

- Faster development
- Less manual coding

---

# Data Destinations

Supports

- Fabric Warehouse
- Lakehouse Tables
- Lakehouse Files
- SQL Database
- KQL Database
- Azure SQL
- ADLS Gen2
- Snowflake
- SharePoint

---

# Warehouse Update Modes

## Append

Adds new rows.

```text
Existing Data

+

New Data
```

Best for

- Sales
- Transactions
- Logs

---

## Replace

Deletes existing rows.

Loads everything again.

```text
Old Data

↓

Replace

↓

New Data
```

Best for

- Product Catalog
- Lookup Tables
- Master Data

---

# Publish Dataflow

After transformations

```text
Publish

↓

Run

↓

Schedule
```

Only published changes become active.

---

# Which Loading Method?

| Scenario | Best Choice |
|-----------|-------------|
| Simple file import | Copy Job |
| Enterprise ETL | Data Pipeline |
| Advanced SQL transformations | T-SQL |
| Power Query transformations | Dataflow Gen2 |
| Citizen Developers | Dataflow Gen2 |
| Automated scheduling | Data Pipeline |
| Bulk CSV loading | COPY INTO |
| Warehouse-to-Warehouse loading | CTAS |
| Existing table updates | INSERT...SELECT |

---

# Best Practices

- Use Full Load only for initial migration.
- Use Incremental Load for production.
- Always load into staging first.
- Load Dimension tables before Fact tables.
- Use Surrogate Keys inside warehouse.
- Use Type 2 SCD when historical tracking is required.
- Use Data Pipelines for scheduled ETL.
- Use COPY INTO for large file imports.
- Use CTAS for new warehouse tables.
- Use Dataflow Gen2 when transformations are visual.

---

# DP-700 Exam Tips

- Initial migration → **Full Load**
- Production refresh → **Incremental Load**
- Stage data before loading warehouse tables.
- Load **Dimensions before Facts**.
- Business Keys come from source systems.
- Surrogate Keys are generated by the warehouse.
- Type 1 SCD overwrites data.
- Type 2 SCD preserves history.
- Copy Jobs are wizard-driven pipeline activities.
- Pipelines support scheduling and monitoring.
- **COPY INTO** loads external files.
- **CTAS** creates new tables from query results.
- **INSERT...SELECT** loads existing tables.
- Dataflow Gen2 uses Power Query.
- Copilot generates Power Query transformations.
- Dataflow destinations include Warehouse, Lakehouse, SQL Database, and KQL Database.
- Warehouse update modes are **Append** and **Replace**.

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Full Load | Reload all data |
| Incremental Load | Load only changes |
| Staging | Temporary ETL area |
| Business Key | Source identifier |
| Surrogate Key | Warehouse identifier |
| Dimension Table | Descriptive data |
| Fact Table | Business measurements |
| Type 1 SCD | Overwrite values |
| Type 2 SCD | Preserve history |
| Copy Job | Wizard-based loading |
| Pipeline | Automated ETL |
| COPY INTO | Bulk file loading |
| CTAS | Create table from query |
| INSERT...SELECT | Load existing table |
| Dataflow Gen2 | Power Query ETL |
| Append | Add rows |
| Replace | Reload table |

---

# Module Summary

In this module, you learned how to:

- Select between Full and Incremental loading strategies.
- Use staging tables to prepare data.
- Manage Business Keys and Surrogate Keys.
- Handle Slowly Changing Dimensions (especially Type 2).
- Load Dimension tables before Fact tables.
- Use Data Pipelines and Copy Jobs for automated ingestion.
- Load external files with the COPY INTO statement.
- Create tables using CTAS and populate existing tables with INSERT...SELECT.
- Transform data visually using Dataflow Gen2 and Copilot.
- Publish and schedule dataflows for automated warehouse refreshes.