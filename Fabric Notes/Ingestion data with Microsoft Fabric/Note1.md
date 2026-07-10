# Ingest Data with Dataflows Gen2 in Microsoft Fabric

> [!NOTE]
> **Module:** Ingest Data with Microsoft Fabric  
> **Workload:** Data Factory  
> **Difficulty:** Intermediate  
> **Target Roles:** Data Analyst, Data Engineer

---

# Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [What is Dataflow Gen2?](#what-is-dataflow-gen2)
- [ETL vs ELT](#etl-vs-elt)
- [Dataflow Gen2 Architecture](#dataflow-gen2-architecture)
- [How Dataflow Gen2 Works](#how-dataflow-gen2-works)
- [Benefits](#benefits)
- [Limitations](#limitations)
- [Power Query Online Interface](#power-query-online-interface)
- [Supported Transformations](#supported-transformations)
- [Data Destinations](#data-destinations)
- [Dataflow + Pipeline Integration](#dataflow--pipeline-integration)
- [Dataflow vs Pipeline](#dataflow-vs-pipeline)
- [Best Practices](#best-practices)
- [Exam Tips (DP-700)](#exam-tips-dp-700)
- [Summary](#summary)

---

# Overview

Data ingestion is the first step in any analytics solution.

Microsoft Fabric provides **Dataflows Gen2**, a cloud-based **low-code ETL solution** that uses **Power Query Online** to:

- Connect to multiple data sources
- Clean and transform data
- Load data into Fabric destinations
- Reuse transformation logic
- Build semantic models for reporting

Instead of manually preparing datasets from different systems, Dataflows Gen2 centralizes data preparation into reusable workflows.

---

# Learning Objectives

After completing this module, you should be able to:

- Understand Dataflows Gen2
- Create data ingestion solutions
- Transform data using Power Query Online
- Load data into Fabric destinations
- Integrate Dataflows into Data Pipelines

---

# What is Dataflow Gen2?

A **Dataflow Gen2** is Microsoft's cloud-based ETL tool inside Microsoft Fabric.

It performs:

| ETL Stage | Purpose |
|------------|----------|
| Extract | Read data from multiple sources |
| Transform | Clean, reshape, filter, merge and enrich data |
| Load | Store transformed data into Fabric destinations |

Unlike traditional coding-based ETL, Dataflows use a **visual Power Query interface**.

---

# ETL vs ELT

## ETL

```text
Source Data
      │
      ▼
 Extract
      │
      ▼
 Transform
      │
      ▼
Load into Lakehouse/Warehouse
```

Used when data should be cleaned **before** storage.

---

## ELT

```text
Source Data
      │
      ▼
 Extract
      │
      ▼
 Load into Lakehouse
      │
      ▼
 Transform
```

Used when storing raw data first before transformation.

---

## Microsoft Fabric Supports Both

### ETL

```text
Data Source
      │
      ▼
Dataflow Gen2
      │
Transform Data
      │
      ▼
Lakehouse
```

---

### ELT

```text
Data Source
      │
      ▼
Pipeline
      │
      ▼
Lakehouse
      │
      ▼
Dataflow Gen2
      │
Transform Data
```

---

# Dataflow Gen2 Architecture

```mermaid
flowchart LR

A[Multiple Data Sources]
B[Dataflow Gen2]
C[Power Query Online]
D[Transformations]
E[Lakehouse]
F[Warehouse]
G[SQL Database]
H[Power BI]

A --> B
B --> C
C --> D
D --> E
D --> F
D --> G

E --> H
F --> H
G --> H
```

---

# How Dataflow Gen2 Works

## Step 1

Connect to data source

Examples:

- SQL Server
- Azure SQL
- Excel
- CSV
- SharePoint
- Salesforce
- Spark
- Lakehouse

↓

## Step 2

Transform data

Examples

- Filter
- Sort
- Merge
- Append
- Pivot
- Unpivot
- Remove duplicates
- Rename columns

↓

## Step 3

Load data

Possible destinations:

- Lakehouse
- Warehouse
- SQL Database

↓

## Step 4

Use transformed data

- Power BI
- Semantic Models
- Pipelines
- Other Dataflows

---

# Why Use Dataflows?

Traditional ETL often requires:

- SQL
- Python
- Spark
- SSIS
- Azure Data Factory

Dataflows Gen2 provides:

- Low-code interface
- Visual transformations
- Reusable logic
- Easier maintenance
- Faster development

---

# Benefits

| Benefit | Explanation |
|-----------|-------------|
| Reusable transformations | Build once, reuse many times |
| Low-code | Little or no programming required |
| Power Query | Familiar interface for Power BI users |
| Self-service analytics | Business users consume curated data |
| Faster refresh | Extract once and reuse |
| Better consistency | Standardized data preparation |
| Easy integration | Works with Fabric ecosystem |
| Supports scheduling | Refresh automatically |

---

# Limitations

| Limitation | Details |
|-------------|----------|
| Not a data warehouse | Only performs ingestion and transformation |
| No Row-Level Security | RLS isn't supported directly |
| Requires Fabric Capacity | Needs Fabric-enabled workspace |

---

# Power Query Online Interface

Microsoft Fabric uses **Power Query Online** to create Dataflows.

---

## 1. Ribbon

Main toolbar used to:

- Connect data
- Manage parameters
- Configure destinations
- Perform transformations

---

## 2. Queries Pane

Displays every query.

Each query eventually becomes a table.

Available actions:

- Duplicate
- Reference
- Rename
- Disable Load

---

## 3. Diagram View

Visual representation of:

- Queries
- Relationships
- Dependencies
- Transformations

Useful for understanding complex workflows.

---

## 4. Data Preview

Shows a sample of data.

Allows:

- Filter
- Sort
- Reorder columns
- Validate transformations

Only preview data—not full dataset.

---

## 5. Query Settings

Contains:

- Applied Steps
- Data Source
- Query Properties
- Data Destination

Every transformation creates another step.

Example:

```
Source
↓

Removed Columns

↓

Changed Type

↓

Filtered Rows

↓

Merged Queries

↓

Renamed Columns
```

Each step can be:

- Edited
- Renamed
- Deleted
- Reordered

---

## Advanced Editor

Developers can inspect the generated **Power Query M code**.

Useful for:

- Advanced logic
- Debugging
- Performance optimization

---

# Common Transformations

| Transformation | Purpose |
|----------------|----------|
| Filter | Remove unwanted rows |
| Sort | Arrange records |
| Pivot | Convert rows into columns |
| Unpivot | Convert columns into rows |
| Merge | Join datasets |
| Append | Combine datasets |
| Replace Values | Clean data |
| Remove Duplicates | Improve data quality |
| Rename Columns | Improve readability |
| Delete Columns | Remove unnecessary fields |
| Top N | Select highest values |
| Bottom N | Select lowest values |
| Conditional Split | Split data using rules |
| Rank | Assign rankings |
| Percentage | Calculate percentages |

---

# Data Destinations

Dataflows can load data into:

| Destination | Purpose |
|--------------|----------|
| Lakehouse | Store Delta tables |
| Warehouse | Analytical warehouse |
| SQL Database | Relational storage |
| Azure SQL | External SQL |
| Azure Synapse | Enterprise analytics |
| Azure Data Explorer | Log & telemetry analytics |

---

# Dataflow + Pipeline Integration

Dataflows perform transformations.

Pipelines orchestrate activities.

Example:

```mermaid
flowchart LR

A[Source System]
B[Dataflow Gen2]
C[Lakehouse]
D[Pipeline]
E[Notebook]
F[Stored Procedure]
G[Power BI]

A --> B
B --> C
C --> D
D --> E
D --> F
C --> G
```

---

# Pipeline Activities

Common activities include:

- Copy Data
- Dataflow
- Notebook
- Execute SQL Script
- Stored Procedure
- Get Metadata
- Wait
- If Condition
- ForEach

---

# Why Combine Dataflow + Pipeline?

Dataflow:

- Extract
- Transform
- Load

Pipeline:

- Schedule execution
- Execute notebooks
- Run scripts
- Trigger downstream jobs
- Automate workflows

---

# Dataflow vs Pipeline

| Feature | Dataflow Gen2 | Pipeline |
|----------|---------------|----------|
| Purpose | Data preparation | Workflow orchestration |
| Interface | Power Query | Visual pipeline designer |
| Transformations | Yes | Limited |
| Scheduling | Via refresh | Built-in |
| Supports notebooks | No | Yes |
| Stored procedures | No | Yes |
| Copy activity | No | Yes |
| Automation | Basic | Advanced |
| Best for | ETL | End-to-end orchestration |

---

# Best Practices

> [!TIP]
> Use Dataflows whenever multiple reports require the same transformed dataset.

### Recommended

- Keep transformations reusable.
- Use meaningful query names.
- Disable load for intermediate queries.
- Load curated data into Lakehouse.
- Use Pipelines for scheduling.
- Keep transformations simple and modular.
- Use Diagram View to understand dependencies.

---

# Exam Tips (DP-700)

> [!IMPORTANT]
> Remember these key concepts for the DP-700 certification exam.

### Know the difference

| Concept | Remember |
|----------|----------|
| Dataflow Gen2 | ETL using Power Query |
| Pipeline | Workflow orchestration |
| Lakehouse | Primary Fabric storage |
| Warehouse | Structured analytics |
| Power Query | Transformation engine |
| M Language | Language behind Power Query |

---

### Frequently Tested

- Difference between ETL and ELT
- When to use Dataflow Gen2
- Data destinations
- Pipeline orchestration
- Query folding
- Applied Steps
- Diagram View
- Data Preview
- Power Query Online

---

# Summary

Dataflows Gen2 simplify data ingestion inside Microsoft Fabric by providing a visual, low-code ETL experience through Power Query Online.

Key takeaways:

- Extract from many data sources
- Transform visually using Power Query
- Load into Lakehouse, Warehouse or SQL Database
- Reuse transformations
- Combine with Pipelines for automation
- Improve consistency across Power BI reports
- Enable scalable enterprise data preparation