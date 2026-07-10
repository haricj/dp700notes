
# Query a Data Warehouse in Microsoft Fabric

> **Module:** Query a Data Warehouse in Microsoft Fabric  
> **Duration:** 1 Hour 7 Minutes  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Module Overview

After data has been loaded into a Fabric Warehouse, the next step is querying it for reporting and analytics.

Microsoft Fabric provides **three ways** to query a warehouse:

1. SQL Query Editor
2. Visual Query Editor
3. External Client Tools (SSMS, Azure Data Studio, ODBC)

---

# Learning Objectives

After completing this module you should be able to:

- Write T-SQL queries using the SQL Query Editor.
- Build queries visually without writing SQL.
- Connect external SQL tools to Fabric.
- Use joins, aggregates, ranking functions, and approximate counting.
- Use Copilot to generate and explain SQL.

---

# Data Warehouse Architecture

Most Fabric warehouses follow a **Star Schema**.

```
            DimCustomer

                 |

DimDate — FactSales — DimProduct

                 |

             DimStore

                 |

            DimCurrency
```

Fact Table

- Stores measurable values
- Sales
- Quantity
- Revenue
- Profit

Dimension Tables

- Customer
- Product
- Date
- Store
- Geography

---

# Query Flow

```
Warehouse

↓

SQL Query

↓

Join Fact + Dimensions

↓

Aggregate

↓

Result

↓

Power BI
```

---

# Basic T-SQL Query

Retrieve all rows.

```sql
SELECT *
FROM dbo.FactSales;
```

---

# Selecting Columns

```sql
SELECT
    CustomerKey,
    SalesAmount
FROM dbo.FactSales;
```

---

# Aggregate Data

Calculate totals.

```sql
SELECT
    SUM(SalesAmount)
FROM dbo.FactSales;
```

Common Aggregates

- SUM()
- AVG()
- MIN()
- MAX()
- COUNT()

---

# Aggregate by Dimension

Typical warehouse query:

```sql
Fact

↓

Join

↓

Dimension

↓

Group

↓

Total
```

Example

```sql
SELECT
    CalendarYear,
    SUM(SalesAmount)
FROM FactSales
GROUP BY CalendarYear;
```

---

# Joining Fact and Dimension Tables

Example

```sql
SELECT
    d.CalendarYear,
    SUM(f.SalesAmount)
FROM FactSales f
JOIN DimDate d
ON f.OrderDateKey = d.DateKey
GROUP BY d.CalendarYear;
```

Purpose

Analyze sales by year.

---

# Multiple Dimension Joins

Example

```sql
FactSales

↓

DimDate

↓

DimCustomer
```

Query

```sql
SELECT
    d.CalendarYear,
    c.City,
    SUM(f.SalesAmount)
FROM FactSales f
JOIN DimDate d
ON f.OrderDateKey=d.DateKey
JOIN DimCustomer c
ON f.CustomerKey=c.CustomerKey
GROUP BY
d.CalendarYear,
c.City;
```

Used for

- Sales by City
- Sales by Region
- Sales by Customer

---

# Snowflake Schema Queries

Snowflake schemas require additional joins.

```
FactSales

↓

DimProduct

↓

DimCategory
```

Query

```sql
FactSales

JOIN Product

JOIN Category
```

Reason

Category information isn't stored in Product directly.

---

# Window Functions

Window functions perform calculations without collapsing rows.

Common Functions

- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- NTILE()

---

# ROW_NUMBER()

Returns sequential numbers.

```
1

2

3

4
```

No duplicate numbering.

---

# RANK()

Equal values receive same rank.

Example

Scores

```
100

95

95

90
```

Ranks

```
1

2

2

4
```

Notice the skipped number.

---

# DENSE_RANK()

No gaps.

Scores

```
100

95

95

90
```

Ranks

```
1

2

2

3
```

---

# ROW_NUMBER vs RANK vs DENSE_RANK

| Function | Duplicate Values | Gaps |
|------------|-----------------|------|
| ROW_NUMBER | No | No |
| RANK | Yes | Yes |
| DENSE_RANK | Yes | No |

---

# NTILE()

Splits rows into groups.

Example

```sql
NTILE(4)
```

Returns

- Quartile 1
- Quartile 2
- Quartile 3
- Quartile 4

Useful for

- Customer segmentation
- Sales quartiles
- Top performers

---

# COUNT()

Exact record count.

```sql
COUNT(*)
```

or

```sql
COUNT(DISTINCT OrderNumber)
```

Most accurate

Slowest on massive datasets.

---

# APPROX_COUNT_DISTINCT()

Approximate distinct count.

```sql
APPROX_COUNT_DISTINCT(OrderNumber)
```

Characteristics

- Much faster
- Up to 2% error
- Uses HyperLogLog algorithm

Best for

- Data exploration
- Large datasets
- Quick estimates

---

# COUNT vs APPROX_COUNT_DISTINCT

| COUNT | APPROX_COUNT_DISTINCT |
|---------|----------------------|
| Exact | Approximate |
| Slower | Faster |
| More resources | Less resources |
| Reports | Data exploration |

---

# SQL Query Editor

Fabric includes a built-in SQL editor.

Capabilities

- Write T-SQL
- Execute scripts
- Create tables
- Create views
- Stored procedures
- Security management

---

# Creating a SQL Query

Options

- Home → New SQL Query
- My Queries → New SQL Query

Fabric automatically saves queries.

---

# Running Queries

```
Write SQL

↓

Run

↓

Results
```

Maximum preview

**10,000 rows**

---

# Result Options

After execution you can:

- Open in Excel
- Explore Data
- Visualize Results
- Copy Results
- Save as View
- Save as Table

---

# Open in Excel

Creates

- Live connection

Not

- Static export

Supports refresh.

---

# Explore Data

Interactive exploration.

Useful for

- Quick summaries
- Data profiling
- Trend discovery

---

# Visualize Results

Creates Power BI visuals directly.

Supports

- Charts
- Graphs

Does **NOT** support:

```
ORDER BY
```

---

# Save as View

Stores query.

```
SELECT

↓

View
```

Advantages

- Reusable
- Business-friendly
- Simplifies reporting

---

# Save as Table

Stores query output as a new table.

Useful for

- Snapshot tables
- Intermediate results
- Data marts

---

# Copilot in SQL Editor

Capabilities

- Generate SQL
- Explain SQL
- Fix errors
- Complete code

Examples

```
Explain Query

↓

Natural language explanation
```

```
Fix Query

↓

Correct SQL
```

---

# Visual Query Editor

No-code SQL builder.

Designed for

- Analysts
- Business users
- Beginners

---

# Workflow

```
Drag Tables

↓

Join

↓

Filters

↓

Run
```

No SQL required.

---

# Merge Queries

Visual equivalent of SQL JOIN.

Choose

- Left table
- Right table
- Join column
- Join type

Fabric generates SQL automatically.

---

# Generated SQL

Visual Query Editor automatically creates SQL.

Options

- View SQL
- Edit SQL

Useful for learning SQL.

---

# Visual Query Editor Features

Supports

- Joins
- Filters
- Sort
- Group
- Save as Table
- Save as View
- Export to Excel
- Charts

---

# External Client Tools

Fabric supports

- SQL Server Management Studio (SSMS)
- Azure Data Studio
- ODBC
- OLE DB

---

# Connecting SSMS

Steps

1. Copy SQL Connection String
2. Open SSMS
3. Paste Server Name
4. Enter Warehouse Name
5. Microsoft Entra Authentication
6. Connect

---

# Authentication

Supported

✅ Microsoft Entra ID

Not Supported

❌ SQL Login

---

# Connection Requirements

Requires

- SQL Connection String
- Warehouse Name
- Microsoft Entra Authentication

---

# Third-Party Tools

Supported through

- ODBC
- OLE DB

Examples

- DBeaver
- Tableau
- Excel
- Python

---

# Firewall Requirement

Port required

```
TCP 1433
```

Must be open.

---

# SQL Editor vs Visual Editor

| SQL Query Editor | Visual Query Editor |
|-----------------|--------------------|
| Write T-SQL | Drag & Drop |
| Advanced | Beginner Friendly |
| Maximum flexibility | No coding |
| Stored Procedures | No |
| Views | Yes |
| Tables | Yes |

---

# SQL Editor vs SSMS

| SQL Editor | SSMS |
|------------|------|
| Browser | Desktop |
| Built into Fabric | External Tool |
| No installation | Install required |
| Copilot | No Copilot |
| Automatic connection | Manual connection |

---

# Best Practices

- Design warehouses using Star Schema.
- Join Fact tables to Dimensions.
- Use aggregate functions for reporting.
- Use window functions for rankings.
- Use APPROX_COUNT_DISTINCT on very large datasets.
- Save reusable queries as Views.
- Use Visual Query Editor for quick development.
- Use SQL Editor for advanced transformations.
- Use SSMS for administration and complex SQL.

---

# DP-700 Exam Tips

- Fact tables store measurements.
- Dimension tables provide descriptive context.
- Star Schema is the recommended warehouse model.
- Snowflake Schema requires additional joins.
- SQL Query Editor supports full T-SQL.
- Visual Query Editor is drag-and-drop.
- Fabric automatically generates SQL in the Visual Editor.
- SQL Query Editor limits previews to **10,000 rows**.
- Save reusable logic as **Views**.
- Save query results as **Tables**.
- Copilot can explain, generate, and fix SQL.
- **ROW_NUMBER** has no duplicate values.
- **RANK** skips numbers after ties.
- **DENSE_RANK** does not skip numbers.
- **NTILE** divides data into groups.
- **APPROX_COUNT_DISTINCT** is faster but approximate.
- SSMS uses **Microsoft Entra ID Authentication**.
- SQL Authentication is **not supported**.
- External tools connect using the Fabric SQL connection string.
- TCP Port **1433** must be open.

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| SQL Query Editor | Write T-SQL |
| Visual Query Editor | No-code SQL |
| Fact Table | Measures |
| Dimension Table | Descriptive data |
| JOIN | Combine tables |
| SUM | Total values |
| COUNT | Exact count |
| APPROX_COUNT_DISTINCT | Fast estimate |
| ROW_NUMBER | Sequential numbering |
| RANK | Ranking with gaps |
| DENSE_RANK | Ranking without gaps |
| NTILE | Percentile grouping |
| View | Saved query |
| Table | Saved data |
| Copilot | Generate and explain SQL |
| SSMS | External SQL tool |
| Microsoft Entra ID | Authentication |
| TCP 1433 | Required network port |

---

# Module Summary

In this module, you learned how to:

- Query Fabric warehouses using T-SQL.
- Join Fact and Dimension tables in Star and Snowflake schemas.
- Aggregate data with GROUP BY and aggregate functions.
- Use ranking functions such as ROW_NUMBER, RANK, DENSE_RANK, and NTILE.
- Speed up exploratory analysis with APPROX_COUNT_DISTINCT.
- Build queries using both the SQL Query Editor and the Visual Query Editor.
- Use Copilot to generate, explain, and fix SQL queries.
- Save reusable queries as Views or Tables.
- Connect external tools such as SQL Server Management Studio using Microsoft Entra ID authentication.
