# Ingest Data with Dataflows Gen2 in Microsoft Fabric

> **Module Duration:** 1 Hour  
> **Difficulty:** Intermediate  
> **Role:** Data Analyst | Data Engineer  
> **Module:** Microsoft Fabric – Data Factory

---

# Learning Objectives

After completing this module, you should be able to:

- Explain what Dataflows Gen2 are.
- Create Dataflows Gen2 to ingest and transform data.
- Load transformed data into Fabric destinations.
- Integrate Dataflows Gen2 into Data Pipelines.
- Understand when to use ETL vs ELT in Microsoft Fabric.

---

# Prerequisites

- Basic understanding of Microsoft Fabric
- Basic knowledge of data preparation concepts
- Familiarity with Power Query is beneficial

---

# What are Dataflows Gen2?

Dataflows Gen2 are Microsoft's **cloud-based ETL (Extract, Transform, Load)** solution built on **Power Query Online**.

They allow users to:

- Connect to multiple data sources
- Clean and transform data visually
- Load transformed data into Fabric destinations
- Reuse transformation logic
- Provide curated datasets for reporting

Instead of writing code, users perform transformations through a **low-code visual interface**.

---

# Why Use Dataflows Gen2?

## Business Scenario

Imagine a global retail company with multiple stores.

Data exists in:

- Excel files
- SQL Databases
- SharePoint
- Salesforce
- Flat files

Business wants:

- One consistent semantic model
- Clean data
- Standardized dimensions
- Reusable datasets

Without Dataflows:

- Manual extraction
- Manual cleaning
- Repeated transformations
- High maintenance
- Greater chance of errors

With Dataflows:

- Connect once
- Transform once
- Reuse many times
- Refresh automatically

---

# Dataflow Architecture

```text
          Multiple Data Sources
                  │
    ┌─────────────┼─────────────┐
    │             │             │
 SQL Server     Excel      SharePoint
    │             │             │
    └─────────────┼─────────────┘
                  │
          Dataflow Gen2
      (Power Query Online)
                  │
      Data Cleansing & Transformation
                  │
      ┌───────────┼────────────┐
      │           │            │
 Lakehouse   Warehouse   SQL Database
      │
      ▼
 Semantic Model
      │
      ▼
 Power BI Reports
```

---

# ETL Process

Traditional Dataflow follows ETL:

```text
Extract
    ↓
Transform
    ↓
Load
```

Example:

```text
SQL Database
      ↓
Filter Columns
      ↓
Remove Duplicates
      ↓
Merge Tables
      ↓
Lakehouse
```

---

# ELT Process

Microsoft Fabric also supports ELT.

```text
Extract
      ↓
Load into Lakehouse
      ↓
Transform using Dataflow
```

Example:

```text
Pipeline
      ↓
Load Raw Data
      ↓
Lakehouse
      ↓
Dataflow Gen2
      ↓
Clean Data
      ↓
Semantic Model
```

---

# When Should You Use Each?

## ETL

Use when:

- Source data needs heavy cleaning
- Data should be standardized before storage
- Multiple reports consume the same data

---

## ELT

Use when:

- Raw data must be preserved
- Lakehouse is the central storage
- Large-scale analytics are performed later

---

# Reusable ETL Logic

One major advantage:

Create transformations once.

Instead of every report repeating:

- Rename columns
- Remove duplicates
- Convert data types
- Create calculated columns

they are done once inside the Dataflow.

Result:

```text
Source
   ↓
Dataflow
   ↓
Many Reports
```

instead of

```text
Source
 ↓
Report A

Source
 ↓
Report B

Source
 ↓
Report C
```

---

# Horizontal Partitioning

A single global Dataflow can feed multiple specialized Dataflows.

Example

```text
Sales Dataflow
       │
 ┌─────┼─────┐
 │     │     │
Finance HR Marketing
```

Each department only consumes the data they need.

---

# Data Refresh Options

Dataflows can run:

- Manually
- Scheduled Refresh
- Triggered by Pipeline

This eliminates repetitive manual execution.

---

# Discoverable Dataflows

Dataflows can be published so Power BI developers can connect directly.

Benefits:

- Less duplicated ETL work
- Faster report development
- Better consistency

---

# Benefits

## 1. Reusable Transformations

Transform once.

Reuse everywhere.

---

## 2. Better Performance

Extract data only once.

Useful when source systems are slow.

---

## 3. Self-Service Analytics

Analysts consume prepared data without touching source systems.

---

## 4. Data Consistency

Everyone uses identical transformations.

No conflicting calculations.

---

## 5. Simplified Data Integration

Supports numerous connectors.

Examples:

- SQL Server
- Oracle
- Excel
- CSV
- SharePoint
- Salesforce
- Spark
- Fabric Lakehouse

---

## 6. Low-Code Development

Uses drag-and-drop Power Query interface.

No advanced programming required.

---

# Limitations

- Not a replacement for a Data Warehouse
- No Row-Level Security (RLS)
- Requires Microsoft Fabric Capacity Workspace

---

# Power Query Online Interface

The Dataflow editor contains five main areas.

---

## 1. Ribbon

Used for:

- Connect data
- Transform data
- Manage parameters
- Configure destinations

Common transformations include:

- Filter
- Sort
- Pivot
- Unpivot
- Merge
- Append
- Split Columns
- Replace Values
- Remove Duplicates
- Rename Columns
- Top N
- Bottom N
- Ranking

---

## 2. Queries Pane

Displays every query (table).

Useful actions:

- Duplicate query
- Reference query
- Disable loading
- Organize star schema tables

---

## 3. Diagram View

Visual representation of relationships.

Example:

```text
Orders
   │
Duplicate
   │
Products
```

Shows transformation flow between queries.

---

## 4. Data Preview

Displays sample data only.

Allows:

- Drag columns
- Filter values
- Preview transformations
- Verify outputs

---

## 5. Query Settings

Contains:

- Applied Steps
- Data Destination
- Source settings

Each transformation becomes an applied step.

Example:

```text
Source
↓

Changed Type
↓

Filtered Rows
↓

Removed Columns
↓

Renamed Columns
↓

Merged Queries
```

Most steps can be edited using the gear icon.

---

# Advanced Editor

Every Power Query transformation generates **M Code**.

Example:

```m
let
    Source = Sql.Database("Server","Database"),
    Filtered = Table.SelectRows(Source, each [Sales] > 100)
in
    Filtered
```

This allows advanced customization.

---

# Data Destinations

Dataflows can load into:

- Lakehouse
- Warehouse
- SQL Database
- Azure SQL Database
- Azure Data Explorer
- Azure Synapse Analytics

---

# Dataflows + Pipelines

Dataflows perform transformation.

Pipelines perform orchestration.

Think of it like:

```text
Dataflow
      =
Prepare the food

Pipeline
      =
Manage the entire restaurant
```

---

# Common Pipeline Activities

A Pipeline can execute:

- Copy Data
- Run Dataflow
- Notebook
- Get Metadata
- Execute SQL Script
- Execute Stored Procedure

---

# Pipeline Workflow Example

```text
Copy Data
      ↓
Run Dataflow
      ↓
Notebook
      ↓
Stored Procedure
      ↓
Notification
```

Everything runs automatically in sequence.

---

# Scheduling

Instead of manually running Dataflows,

Pipelines support:

- Daily refresh
- Hourly refresh
- Event triggers
- Scheduled execution

Example:

```text
Every Night

Copy Data
      ↓
Run Dataflow
      ↓
Refresh Lakehouse
      ↓
Power BI Dashboard Updated
```

---

# Best Practices

- Create reusable Dataflows.
- Keep transformations inside Dataflows.
- Use Pipelines for orchestration.
- Land cleansed data in Lakehouse whenever possible.
- Publish Dataflows for analyst reuse.
- Name queries clearly.
- Remove unnecessary columns early.
- Disable loading for helper queries.
- Schedule refreshes instead of manual execution.

---

# Dataflow vs Pipeline

| Feature | Dataflow Gen2 | Pipeline |
|----------|---------------|----------|
| Data Ingestion | ✅ | ✅ |
| Data Transformation | ✅ | Limited |
| Visual Power Query | ✅ | ❌ |
| Workflow Orchestration | ❌ | ✅ |
| Scheduling | Limited | ✅ |
| Execute Notebook | ❌ | ✅ |
| Execute SQL Script | ❌ | ✅ |
| Copy Activity | ❌ | ✅ |

---

# Dataflow vs Notebook

| Dataflow | Notebook |
|-----------|----------|
| Low-code | Code-based |
| Power Query | Spark/Python/SQL |
| Easy for Analysts | Better for Engineers |
| GUI Transformations | Advanced Transformations |
| Best for ETL | Best for Complex Logic |

---

# Key Exam Tips (DP-700)

Remember:

- **Dataflow Gen2 = Visual ETL using Power Query Online**
- **Pipeline = Workflow Orchestration**
- **Lakehouse = Common destination**
- **Transformations are stored as M Code**
- **Dataflows are reusable**
- **Dataflows can feed Power BI Semantic Models**
- **Pipelines automate Dataflow execution**
- **Supports both ETL and ELT architectures**
- **Row-Level Security is NOT supported**
- **Requires Fabric Capacity Workspace**

---

# Quick Revision

**Dataflow Gen2**

- Visual ETL
- Power Query Online
- Reusable transformations
- Multiple connectors
- Low-code

**Pipeline**

- Orchestration
- Scheduling
- Automation
- Executes Dataflows
- Runs notebooks and scripts

**Typical Flow**

```text
Data Source
      ↓
Dataflow Gen2
      ↓
Lakehouse
      ↓
Pipeline
      ↓
Notebook / SQL Script
      ↓
Power BI Semantic Model
      ↓
Reports
```

---

# Summary

Dataflows Gen2 provide a powerful, reusable, low-code ETL solution in Microsoft Fabric. Built on Power Query Online, they simplify data ingestion, cleansing, and transformation from multiple sources into Fabric destinations such as Lakehouses, Warehouses, and SQL Databases. When combined with Pipelines, Dataflows enable automated, enterprise-scale data workflows, making them a core component of modern Microsoft Fabric data engineering.