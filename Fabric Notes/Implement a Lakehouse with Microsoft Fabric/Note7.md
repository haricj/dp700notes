# Organize a Fabric Lakehouse Using Medallion Architecture Design

> **Module Duration:** 1 Hour 11 Minutes  
> **Level:** Intermediate  
> **Roles:** Data Analyst, Data Engineer

---

# Overview

The **Medallion Architecture** is an industry-standard data architecture that organizes data into progressive layers within a Microsoft Fabric Lakehouse.

The objective is to transform **raw data** into **business-ready data** while maintaining data quality, governance, and scalability.

The architecture consists of three layers:

- Bronze (Raw Data)
- Silver (Clean & Integrated Data)
- Gold (Business-Ready Data)

```text
Source Systems
      │
      ▼
 Bronze
      │
      ▼
 Silver
      │
      ▼
 Gold
      │
      ▼
 Reports / Power BI / SQL / Data Science
```

---

# Learning Objectives

After completing this module, you should be able to:

- Explain the Medallion Architecture.
- Understand the purpose of Bronze, Silver, and Gold layers.
- Design a Medallion Lakehouse in Microsoft Fabric.
- Query Gold layer data.
- Build reports using Power BI.
- Secure and govern Medallion Lakehouses.

---

# Why Use Medallion Architecture?

Organizations receive data from many different sources:

- Sales Transactions
- CRM Systems
- ERP Systems
- Clickstream Logs
- IoT Devices
- CSV Files

Without organization:

- Duplicate data
- Inconsistent reports
- Difficult maintenance
- Low data quality

Medallion Architecture solves these problems by organizing data into logical layers.

Benefits include:

- Improved data quality
- Better governance
- Easier maintenance
- Reliable analytics
- Reusable datasets

---

# Medallion Architecture

```text
Raw Data
    │
    ▼
Bronze
(Raw Storage)
    │
    ▼
Silver
(Clean &Integrated)
    │
    ▼
Gold
(Business Ready)
```

Each layer has:

- A different purpose
- Different users
- Different transformations

---

# Bronze Layer

The Bronze layer is the **raw landing zone**.

Data is stored exactly as received.

No transformations are applied.

Supported data:

- Structured
- Semi-Structured
- Unstructured

Examples:

- CSV
- JSON
- XML
- Log Files
- Database Exports

Purpose:

- Preserve original data
- Enable reprocessing
- Maintain source of truth

```text
SQL
CSV
JSON
Logs
    │
    ▼
 Bronze
(Raw Data)
```

## Characteristics

- Original format
- Immutable
- No cleansing
- Historical archive

---

# Silver Layer

The Silver layer contains cleaned and integrated data.

Typical transformations include:

- Remove null values
- Remove duplicates
- Join datasets
- Standardize formats
- Convert data types
- Apply business rules

Result:

Reliable datasets for:

- Analysts
- Data Scientists
- Gold Layer

```text
Bronze
    │
Cleaning
Joining
Filtering
Deduplication
    │
    ▼
Silver
```

---

# Gold Layer

The Gold layer contains business-ready data.

Usually modeled as a **Star Schema**.

Contains:

- Fact Tables
- Dimension Tables

Consumers include:

- Business Users
- Power BI
- Executives
- Data Scientists

```text
Silver
     │
Business Model
     │
     ▼
Gold
```

Example:

```text
FactSales

DimCustomer

DimDate

DimProduct
```

---

# Bronze vs Silver vs Gold

| Layer | Purpose | Users |
|---------|----------|---------|
| Bronze | Raw data | Data Engineers |
| Silver | Clean and integrated data | Analysts & Data Scientists |
| Gold | Business-ready model | Business Users & Power BI |

---

# Adapting the Architecture

The Medallion Architecture is flexible.

Possible additions include:

- Landing Zone before Bronze
- Department-specific Gold Layers
- Multiple Gold Layers
- Additional transformation layers

The important principle:

Each layer should have:

- Clear purpose
- Clear audience

---

# Planning a Medallion Architecture

Three major design decisions:

1. Lakehouse structure
2. Transformation tools
3. Data serving strategy

---

# Lakehouse Structure Options

## Option 1 — Single Lakehouse

Uses schemas.

Example:

```text
Lakehouse

├── bronze
├── silver
└── gold
```

Best for:

- Small teams
- Simpler projects

Advantages

- Easier management
- Less overhead

---

## Option 2 — Separate Lakehouses

```text
Bronze Lakehouse

Silver Lakehouse

Gold Lakehouse
```

Advantages

- Better isolation
- Separate permissions

Suitable for:

- Medium/Large organizations

---

## Option 3 — Separate Workspaces

Each layer has its own Fabric Workspace.

Advantages

- Strong security
- Regulatory compliance
- Separate capacities

Tradeoff

- More administration

---

# Using Schemas

Fabric enables schemas by default.

Recommended schemas:

```text
bronze

silver

gold
```

Benefits

- Organized tables
- Easier navigation
- Layer-based permissions

---

# Loading Data into Bronze

If data already exists in cloud storage:

Use **OneLake Shortcuts**.

Supported sources:

- OneLake
- Azure Data Lake Storage Gen2
- Amazon S3
- Google Cloud Storage

Advantages

- No copying
- Always synchronized
- Faster ingestion

Otherwise use:

- Pipelines
- Dataflow Gen2
- Notebooks

---

# Building the Silver Layer

Three transformation options:

## 1. Dataflow Gen2

Low-code

Suitable for:

- Filtering
- Renaming columns
- Data type changes

---

## 2. Notebook

Uses:

- Python
- SQL

Suitable for:

- Complex logic
- Large datasets
- API calls
- Machine Learning

---

## 3. Materialized Lake Views

SQL-based transformations.

Example:

```sql
CREATE MATERIALIZED LAKE VIEW silver.sales
AS
SELECT
    order_id,
    customer_id,
    UPPER(TRIM(region)) AS region,
    CAST(order_date AS DATE) AS order_date,
    unit_price * quantity AS total_amount
FROM bronze.sales
WHERE order_id IS NOT NULL;
```

---

# Materialized Lake View vs SQL View

| SQL View | Materialized Lake View |
|-----------|------------------------|
| Executes query every time | Stores query results |
| Slower | Faster |
| No stored data | Physical Delta table |
| Always recalculates | Incrementally updates |

Fabric automatically updates only changed rows using Delta Lake transaction logs.

---

# Building the Gold Layer

Gold is optimized for analytics.

Typical model:

```text
FactSales

DimCustomer

DimDate

DimProduct
```

Different Gold models can exist for different teams.

Example:

Finance Gold

Sales Gold

Marketing Gold

Data Science Gold

---

# Data Movement Through Layers

```text
Source Systems
       │
       ▼
 Bronze
       │
Pipeline
Notebook
Dataflow
Materialized View
       │
       ▼
 Silver
       │
Pipeline
Notebook
Materialized View
       │
       ▼
 Gold
```

---

# Query Gold Layer

Users access Gold using:

## SQL Analytics Endpoint

Supports:

- T-SQL
- Views
- Functions
- SQL Security

Characteristics

- Read-only
- Queries Delta Tables directly

---

# Power BI Semantic Model

Power BI reports should connect to:

Gold Layer

↓

Semantic Model

↓

Power BI Reports

Benefits

- Business-friendly model
- Relationships
- Measures
- Reusable dataset

---

# Direct Lake Mode

Semantic Models use **Direct Lake**.

Instead of importing data:

Power BI reads directly from Delta files.

Advantages

- No refresh
- Current data
- High performance

```text
Power BI

↓

Direct Lake

↓

Gold Layer

↓

Delta Files
```

---

# Secure the Medallion Architecture

Different users require different access.

Example:

| User | Access |
|-------|---------|
| Data Engineer | Bronze + Silver |
| Analyst | Silver + Gold |
| Business User | Gold Only |

---

# Workspace Permissions

Workspace Roles:

- Admin
- Member
- Contributor
- Viewer

Controls access to Fabric items.

---

# Item Permissions

Allows sharing individual items.

Example:

Share only:

- One Lakehouse

Without sharing:

- Entire Workspace

---

# OneLake Data Access Roles

Provides table-level security.

Example:

```text
Gold Tables

Accessible

Bronze Tables

Hidden
```

Benefits

- Fine-grained permissions
- No extra workspace required

---

# Separate Workspaces

Best for:

- Compliance
- Security
- Regulatory requirements

Each workspace has:

- Separate permissions
- Separate capacity
- Separate ownership

---

# Git Integration

Fabric integrates with Git repositories.

Version controls:

- Pipelines
- Notebooks
- Lakehouse Definitions

Benefits

- Version history
- Rollback
- Branching
- Pull Requests

---

# Deployment Pipelines

Deployment Pipelines promote solutions across environments.

Typical flow:

```text
Development

↓

Test

↓

Production
```

Benefits

- Controlled deployments
- Environment comparison
- Reduced production risk

---

# Best Practices

- Keep Bronze data untouched.
- Clean data only in Silver.
- Build business models in Gold.
- Use schemas to organize layers.
- Use OneLake Shortcuts when possible.
- Use Dataflow Gen2 for simple transformations.
- Use Notebooks for complex transformations.
- Secure access using OneLake roles.
- Store Fabric projects in Git.
- Use Deployment Pipelines for production releases.

---

# DP-700 Exam Tips

- **Bronze** = Raw source data.
- **Silver** = Cleaned and integrated data.
- **Gold** = Business-ready analytics data.
- Bronze should never be modified.
- Silver performs cleansing and integration.
- Gold is commonly modeled as a **Star Schema**.
- OneLake Shortcuts avoid copying cloud data.
- **Materialized Lake Views** store transformation results and update incrementally.
- **SQL Analytics Endpoint** provides read-only T-SQL access.
- **Power BI Semantic Models** connect to Gold using **Direct Lake**.
- **OneLake Roles** provide table-level security.
- Git Integration enables version control.
- Deployment Pipelines support Dev → Test → Production deployments.

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Bronze | Raw source data |
| Silver | Clean and integrated data |
| Gold | Business-ready analytics |
| OneLake Shortcut | Access cloud data without copying |
| Dataflow Gen2 | Low-code transformations |
| Notebook | Python/SQL transformations |
| Materialized Lake View | Persistent SQL transformation |
| SQL Analytics Endpoint | Read-only SQL queries |
| Semantic Model | Business layer for Power BI |
| Direct Lake | Reads Delta files directly |
| OneLake Roles | Table-level security |
| Git Integration | Version control |
| Deployment Pipeline | Promote Dev → Test → Production |

---

# Module Summary

In this module, you learned how to:

- Understand the Medallion Architecture.
- Organize Fabric Lakehouses using Bronze, Silver, and Gold layers.
- Design scalable lakehouse structures.
- Transform data using Dataflow Gen2, Notebooks, and Materialized Lake Views.
- Build analytics-ready Gold layer models.
- Query data using the SQL Analytics Endpoint.
- Create Power BI Semantic Models with Direct Lake.
- Secure data using OneLake Roles and Workspace permissions.
- Manage Fabric projects with Git Integration.
- Deploy solutions safely using Deployment Pipelines.