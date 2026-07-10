# Get Started with Data Warehouses in Microsoft Fabric

> **Module Duration:** 1 Hour 16 Minutes  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Overview

A **Microsoft Fabric Data Warehouse** is a fully managed, cloud-native analytical database designed for enterprise reporting and business intelligence.

Unlike traditional SQL databases, a Fabric Warehouse is:

- Built on **OneLake**
- Stores data in **Delta format**
- Supports **full transactional T-SQL**
- Provides **ACID compliance**
- Integrates with **Power BI**, **Lakehouse**, **Data Factory**, and **Copilot**

It is ideal for structured analytical workloads and dimensional modeling.

---

# Learning Objectives

After completing this module, you should be able to:

- Understand data warehouse fundamentals.
- Explain dimensional modeling.
- Create warehouse tables.
- Load data into a warehouse.
- Query data using T-SQL.
- Use the Visual Query Editor.
- Create views and stored procedures.
- Model warehouse data for reporting.
- Secure and monitor Fabric warehouses.

---

# What is a Data Warehouse?

A **Data Warehouse** is a centralized repository optimized for analytics rather than operational transactions.

It consolidates data from multiple source systems into a structured model for reporting and business intelligence.

---

# Data Warehouse Architecture

```text
Operational Systems
      │
      ▼
Data Ingestion
      │
      ▼
Fabric Warehouse
      │
      ▼
Data Transformation
      │
      ▼
Power BI / Reports / AI
```

---

# Typical Data Warehouse Process

1. Data Ingestion
2. Data Storage
3. Data Transformation
4. Reporting
5. Business Analytics

---

# Dimensional Modeling

Fabric Warehouses typically use **Dimensional Modeling**.

Two primary table types exist:

- Fact Tables
- Dimension Tables

---

# Fact Tables

Fact tables store measurable business events.

Examples:

- Sales Amount
- Revenue
- Quantity Sold
- Profit
- Discount

Characteristics

- Large number of rows
- Numeric measures
- Foreign keys to dimensions

Example

```text
FactSales

SalesKey
CustomerKey
ProductKey
DateKey
SalesAmount
Quantity
```

---

# Dimension Tables

Dimension tables provide descriptive information.

Examples:

- Customer
- Product
- Date
- Store
- Region

Example

```text
DimCustomer

CustomerKey
CustomerID
CustomerName
City
Region
Country
```

---

# Surrogate Key vs Alternate Key

## Surrogate Key

Generated inside warehouse.

Example

```text
CustomerKey = 101
```

Benefits

- Fast joins
- Stable
- Warehouse-specific

---

## Alternate Key

Business identifier from source system.

Example

```text
CustomerID = CUST00015
```

Benefits

- Traceability
- Source reference

---

# Special Dimension Types

## Time Dimension

Contains:

- Year
- Quarter
- Month
- Week
- Day

Enables:

- Year-over-Year
- Month-to-Date
- Quarterly Analysis

---

## Slowly Changing Dimensions (SCD)

Tracks historical changes.

Example

Customer moves:

```text
Old Address

↓

New Address

↓

Historical analysis preserved
```

Common examples:

- Customer Address
- Product Price
- Employee Department

---

# Star Schema

Most recommended warehouse design.

```text
          DimDate

             │

DimCustomer ─ FactSales ─ DimProduct

             │

         DimStore
```

Advantages

- Fast queries
- Simple joins
- Easy reporting
- Power BI friendly

---

# Snowflake Schema

Normalized version of Star Schema.

```text
FactSales

↓

DimProduct

↓

DimCategory

↓

DimSupplier
```

Advantages

- Less duplication
- Better normalization

Disadvantages

- More joins
- Slightly slower queries

---

# Fabric Warehouse

A Fabric Warehouse is a fully managed relational database.

Supports

- CREATE
- INSERT
- UPDATE
- DELETE
- MERGE
- Views
- Stored Procedures

All data is stored in **Delta format** on **OneLake**.

---

# Warehouse Features

- Full T-SQL Support
- Automatic Scaling
- No infrastructure management
- OneLake integration
- Cross-database queries
- Copilot assistance
- Familiar SQL tools

---

# Full T-SQL Support

Supports:

## DDL

```sql
CREATE TABLE

ALTER TABLE

DROP TABLE
```

---

## DML

```sql
INSERT

UPDATE

DELETE

MERGE
```

Supports full **ACID transactions**.

---

# ACID Properties

| Property | Meaning |
|-----------|----------|
| Atomicity | All or nothing |
| Consistency | Valid data |
| Isolation | Transactions don't interfere |
| Durability | Changes persist |

---

# Warehouse vs SQL Analytics Endpoint

| Capability | Warehouse | SQL Analytics Endpoint |
|------------|-----------|------------------------|
| Read Data | Yes | Yes |
| Insert Data | Yes | No |
| Update Data | Yes | No |
| Delete Data | Yes | No |
| MERGE | Yes | No |
| CREATE TABLE | Yes | No |
| Views | Yes | Yes |
| Stored Procedures | Yes | Yes |
| Data Source | Warehouse Tables | Lakehouse Delta Tables |

---

# When to Use Each

## Warehouse

Use when you need:

- Data loading
- Data updates
- ETL
- MERGE
- Transactions

---

## SQL Analytics Endpoint

Use when:

- Read-only access
- Query Lakehouse tables
- Reporting

---

# Data Ingestion Methods

Fabric Warehouse supports multiple ingestion options.

---

## COPY INTO

Bulk loading files.

Supports:

- CSV
- Parquet

Example

```sql
COPY INTO dbo.Region
FROM 'Region.csv'
```

Best for

- Large imports

---

## OPENROWSET

Reads files without importing.

Useful for:

- Exploration
- Ad-hoc analysis

---

## Data Factory Pipelines

Automated ETL workflows.

Supports

- Scheduling
- Monitoring
- Incremental loads

---

## Dataflows Gen2

Low-code ETL.

Suitable for

- Business users
- Simple transformations

---

## Cross Database Query

Query Lakehouse directly.

No data duplication.

Example

```text
Warehouse

↓

Lakehouse

↓

One Query
```

---

# Creating Tables

Example

```sql
CREATE TABLE dbo.DimCustomer
(
    CustomerKey INT,
    CustomerAltKey NVARCHAR(10),
    CustomerName NVARCHAR(100),
    Region NVARCHAR(50)
);
```

---

# Data Types

Common choices

| Type | Usage |
|------|-------|
| INT | Keys |
| BIGINT | Large keys |
| NVARCHAR | Text |
| DECIMAL | Money |
| DATE | Dates |
| DATETIME | Timestamp |

---

# Staging Tables

Best practice:

```text
Source

↓

Staging Table

↓

Transformation

↓

Fact Table

↓

Dimension Tables
```

Advantages

- Preserve raw data
- Easier debugging
- Better ETL

---

# Loading Fact Tables

Typical process

```text
Stage Sales

↓

Lookup Customer

↓

Lookup Product

↓

Lookup Date

↓

Insert FactSales
```

---

# Table Clones

Fabric supports **Zero-Copy Table Clones**.

Example

```sql
CREATE TABLE EmployeeClone

AS CLONE OF Employee;
```

Benefits

- No duplicated storage
- Fast creation
- Testing
- Recovery
- Historical snapshots

---

# Querying Data

Two methods available.

---

## SQL Query Editor

Features

- IntelliSense
- Syntax Highlighting
- Validation
- Copilot
- Code Completion

---

## Visual Query Editor

Low-code query builder.

Supports

- Drag & Drop
- Filters
- Transformations
- Joins
- Calculated Columns

Ideal for users without SQL expertise.

---

# Copilot for Data Warehouse

Can:

- Generate SQL
- Explain SQL
- Complete SQL
- Fix SQL
- Convert natural language into queries

Example

```text
"Show sales by region"

↓

Generated SQL
```

---

# Views

Views are reusable saved queries.

Example

```sql
CREATE VIEW vw_SalesByRegion
```

Benefits

- Simplify reporting
- Hide complexity
- Standardize business logic

---

# Stored Procedures

Stored Procedures contain reusable SQL logic.

Typical use

- ETL
- Data loading
- Business rules

---

# Data Modeling

Before reporting:

- Hide staging tables
- Rename technical columns
- Add descriptions
- Define relationships

This improves:

- Power BI
- Copilot
- Fabric IQ
- Data Agents

---

# Relationships

Relationships connect Fact and Dimension tables.

Example

```text
FactSales.CustomerKey

↓

DimCustomer.CustomerKey
```

---

# Cardinality

Most warehouse relationships are

```text
Many

↓

One
```

Fact → Dimension

---

# Cross Filter Direction

Recommended

```text
Dimension

↓

Fact
```

Single Direction

Benefits

- Predictable filtering
- Better performance

---

# Measures

Measures contain reusable DAX calculations.

Example

```DAX
Total Sales =
SUM(FactSales[SalesAmount])
```

Benefits

- Single source of truth
- Consistent reporting

---

# Semantic Model

Warehouse → Semantic Model → Power BI

Uses:

**Direct Lake Mode**

Benefits

- No import
- No scheduled refresh
- Always current
- Reads directly from OneLake

---

# Security Layers

Fabric Warehouse security has multiple layers.

---

## Workspace Roles

- Admin
- Member
- Contributor
- Viewer

---

## Item Permissions

Permissions include:

- Read
- ReadData
- ReadAll

---

## SQL Security

Supports

### Object Level Security

Restrict access to

- Tables
- Views
- Procedures

---

### Row Level Security (RLS)

Restricts rows.

Example

```text
Manager A

↓

Only Region A Sales
```

---

### Column Level Security (CLS)

Restricts columns.

Example

```text
HR

↓

Salary

Finance

↓

Everything
```

---

### Dynamic Data Masking

Masks sensitive information.

Example

```text
Email

john*****@company.com
```

---

# Monitoring

Fabric provides monitoring tools.

---

## Query Insights

Tracks

- Query history
- Performance
- Resource usage
- Long-running queries

Retention

30 Days

Useful system views

```text
queryinsights.exec_requests_history

queryinsights.long_running_queries

queryinsights.exec_sessions_history
```

---

## Dynamic Management Views (DMVs)

Monitor active sessions.

Example

```sql
SELECT *

FROM sys.dm_exec_requests
```

Useful for:

- Active queries
- Running sessions
- Troubleshooting

---

# Best Practices

- Use Star Schema whenever possible.
- Use surrogate keys in dimensions.
- Load data into staging tables first.
- Use COPY INTO for bulk loading.
- Use Views to standardize reporting.
- Use Stored Procedures for repeatable ETL.
- Build Semantic Models using Direct Lake.
- Apply RLS and CLS for security.
- Monitor query performance regularly.
- Use Query Insights before optimizing queries.

---

# DP-700 Exam Tips

- Fabric Warehouse supports **full transactional T-SQL**.
- Data is stored in **Delta format** on **OneLake**.
- Supports **CREATE, INSERT, UPDATE, DELETE, MERGE**.
- Use **Warehouse** for read/write workloads.
- Use **SQL Analytics Endpoint** for read-only Lakehouse queries.
- **COPY INTO** is the preferred bulk loading command.
- **OPENROWSET** reads external files without importing.
- Star Schema is preferred for analytics.
- Fact tables store measures.
- Dimension tables store descriptive attributes.
- Surrogate Keys improve warehouse consistency.
- Table Clones are **zero-copy**.
- Visual Query Editor provides no-code querying.
- Copilot assists with SQL generation and explanations.
- Views simplify reporting.
- Stored Procedures automate ETL.
- Direct Lake powers Semantic Models.
- Security includes Workspace Roles, RLS, CLS, Dynamic Data Masking.
- Query Insights stores **30 days** of performance history.
- DMVs monitor active sessions.

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Warehouse | Enterprise analytical database |
| OneLake | Shared storage |
| Delta Format | Open storage format |
| Fact Table | Measures |
| Dimension Table | Descriptive data |
| Star Schema | Preferred analytical model |
| Snowflake Schema | Normalized dimensions |
| COPY INTO | Bulk loading |
| OPENROWSET | Query external files |
| Staging Table | Temporary ETL storage |
| Table Clone | Zero-copy table |
| SQL Query Editor | T-SQL development |
| Visual Query Editor | No-code queries |
| View | Saved query |
| Stored Procedure | Reusable SQL |
| Semantic Model | Power BI reporting |
| Direct Lake | No-import reporting |
| RLS | Row security |
| CLS | Column security |
| Dynamic Data Masking | Hide sensitive values |
| Query Insights | Performance monitoring |
| DMVs | Active query monitoring |

---

# Module Summary

In this module, you learned how to:

- Understand enterprise data warehouse concepts.
- Design star and snowflake schemas.
- Create fact and dimension tables.
- Use surrogate and alternate keys.
- Build and manage a Microsoft Fabric Warehouse.
- Load data using COPY INTO, pipelines, and Dataflows.
- Query data with T-SQL and the Visual Query Editor.
- Create reusable views and stored procedures.
- Build semantic models using Direct Lake.
- Secure warehouses using RLS, CLS, and Dynamic Data Masking.
- Monitor warehouse performance with Query Insights and DMVs.
- Integrate Fabric Warehouses seamlessly with OneLake and Power BI.