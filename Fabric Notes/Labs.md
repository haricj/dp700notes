# DP-700 Labs Notes
> Microsoft Fabric Data Engineer Associate (15 Hands-on Labs)

---

# 1. Create a Microsoft Fabric Lakehouse

**Duration:** 30 Minutes

**Link:** [Click Here](https://microsoftlearning.github.io/mslearn-fabric/#DP-700)

## Objective

Create a Fabric Lakehouse and understand how OneLake stores data.

## Learn

- Create Lakehouse
- Upload CSV files
- Import data
- Create Delta Tables
- Explore Files vs Tables
- Query using SQL Endpoint

## Key Concepts

```
OneLake

├── Files
└── Tables (Delta)
```

### Files

- Raw data
- CSV
- JSON
- Parquet

### Tables

- Managed Delta Tables
- ACID Transactions
- SQL Query Support

## Skills

- Lakehouse creation
- File upload
- Delta conversion
- SQL Endpoint

---

# 2. Analyze Data with Apache Spark

**Duration:** 45 Minutes

## Objective

Analyze lakehouse data using Spark notebooks.

## Learn

- Create Notebook
- Read CSV
- Read Delta Table
- Analyze Data
- Display Results

## PySpark Functions

```python
spark.read.csv()

spark.read.format("delta")

display(df)

df.show()

df.printSchema()

df.describe()
```

## Skills

- Spark Notebook
- DataFrame
- Schema
- Analysis
- Filtering

---

# 3. Use Delta Tables in Apache Spark

**Duration:** 45 Minutes

## Objective

Work with Delta Lake tables.

## Learn

- Create Delta Tables
- Read Delta
- Update
- Delete
- Merge
- Time Travel
- SQL Query

## Features

- ACID
- Versioning
- Time Travel
- Schema Enforcement
- Streaming

## Commands

```python
.write.format("delta")

.read.format("delta")
```

SQL

```sql
CREATE TABLE

MERGE

UPDATE

DELETE
```

---

# 4. Create Medallion Architecture

**Duration:** 45 Minutes

## Objective

Implement Bronze → Silver → Gold architecture.

## Architecture

```
Raw

↓

Bronze

↓

Silver

↓

Gold
```

## Bronze

- Raw Data
- No transformation

## Silver

- Clean data
- Remove duplicates
- Standardize

## Gold

- Business-ready
- Aggregated
- Star Schema

## Star Schema

```
Fact Sales

↓

Dimension Customer

Dimension Product

Dimension Date
```

## Skills

- Delta Lake
- PySpark
- ETL
- Star Schema

---

# 5. Ingest Data using Pipeline

**Duration:** 45 Minutes

## Learn

Create ETL workflow.

Pipeline Activities

- Copy Data
- Notebook
- Stored Procedure

## Flow

```
Source

↓

Copy Activity

↓

Lakehouse

↓

Notebook

↓

Delta Table
```

## Skills

- Pipeline
- Copy Activity
- Notebook Integration
- Scheduling

---

# 6. Create Dataflow Gen2

**Duration:** 30 Minutes

## Learn

- Import CSV
- Power Query
- Transform Data
- Load Lakehouse
- Schedule
- Pipeline Integration

## Transformations

- Rename
- Filter
- Merge
- Split
- Change Type

## Skills

- Power Query
- Dataflow Gen2
- ETL

---

# 7. Analyze Data Warehouse

**Duration:** 30 Minutes

## Learn

- Create Warehouse
- Create Tables
- SQL Query
- Star Schema
- Visual Query Designer

## SQL

```sql
SELECT

JOIN

GROUP BY

SUM()

COUNT()
```

## Skills

- Warehouse
- SQL
- Fact Table
- Dimension Table

---

# 8. Load Data into Warehouse using T-SQL

**Duration:** 30 Minutes

## Learn

- COPY INTO
- INSERT...SELECT
- CTAS
- Stored Procedure
- Cross Database Query

## SQL

```sql
COPY INTO

INSERT...SELECT

CREATE TABLE AS SELECT
```

## Skills

- Warehouse Loading
- ETL
- SQL

---

# 9. Query Data Warehouse

**Duration:** 30 Minutes

## Learn

- Join Tables
- Aggregate
- Views
- Data Validation

## SQL Topics

- JOIN
- GROUP BY
- HAVING
- VIEW
- ORDER BY

## Skills

- Analytics
- Reporting
- SQL

---

# 10. Monitor Data Warehouse

**Duration:** 30 Minutes

## Learn

Monitor

- Connections
- Sessions
- Queries
- Performance

## DMVs

```sql
sys.dm_exec_connections

sys.dm_exec_sessions

sys.dm_exec_requests
```

## Query Insights

```sql
queryinsights.exec_requests_history

queryinsights.long_running_queries

queryinsights.frequently_run_queries
```

## Skills

- Monitoring
- Performance
- Troubleshooting

---

# 11. Secure Data Warehouse

**Duration:** 45 Minutes

## Learn

### Dynamic Data Masking

Types

- Default
- Email
- Partial
- Random

---

### Row-Level Security

Restrict rows

---

### Column-Level Security

Restrict columns

---

### SQL Permissions

```sql
GRANT

DENY

REVOKE
```

## Skills

- Warehouse Security
- SQL Security
- DDM
- RLS
- CLS

---

# 12. Get Started with Real-Time Intelligence

**Duration:** 30 Minutes

## Learn

- Eventstream
- Eventhouse
- KQL
- Dashboard
- Activator

## Flow

```
Streaming Data

↓

Eventstream

↓

Eventhouse

↓

KQL

↓

Dashboard

↓

Activator
```

## Skills

- KQL
- Eventhouse
- Dashboard
- Alerts

---

# 13. Ingest Real-Time Data using Eventstream

**Duration:** 30 Minutes

## Learn

- Create Eventstream
- Eventhouse
- Aggregations
- Query KQL

## Components

```
Source

↓

Eventstream

↓

Eventhouse

↓

KQL
```

## Skills

- Streaming
- Eventstream
- Eventhouse

---

# 14. Secure Data Access

**Duration:** 45 Minutes

## Learn

### Workspace Roles

- Admin
- Member
- Contributor
- Viewer

---

### Item Permissions

- Lakehouse
- Warehouse
- Reports

---

### OneLake Security

Permissions

- Read
- ReadWrite

Constraints

- Row Filter
- Column Filter

## Skills

- Security
- Governance
- OneLake

---

# 15. Deployment Pipelines (CI/CD)

**Duration:** 20 Minutes

## Learn

Create

```
Development

↓

Test

↓

Production
```

## Topics

- Deployment Pipeline
- Stage Promotion
- CI/CD
- Git Integration

## Skills

- Deployment
- Automation
- CI/CD

---

# Lab Skills Summary

| Lab | Main Skills |
|------|-------------|
| 1 | Lakehouse, OneLake |
| 2 | Spark, PySpark |
| 3 | Delta Lake |
| 4 | Medallion Architecture |
| 5 | Data Pipeline |
| 6 | Dataflow Gen2 |
| 7 | Warehouse Analytics |
| 8 | T-SQL Loading |
| 9 | SQL Querying |
| 10 | Monitoring |
| 11 | Warehouse Security |
| 12 | Real-Time Intelligence |
| 13 | Eventstream |
| 14 | OneLake Security |
| 15 | Deployment Pipeline |

---

# Technologies Covered

## Storage

- OneLake
- Lakehouse
- Warehouse
- Eventhouse

---

## Processing

- Spark
- PySpark
- SQL
- KQL

---

## ETL

- Pipeline
- Dataflow Gen2
- Notebook

---

## Security

- Workspace Roles
- Item Permissions
- OneLake Security
- RLS
- CLS
- DDM

---

## Monitoring

- Monitoring Hub
- Query Insights
- DMVs
- Capacity Metrics

---

## DevOps

- Git
- Deployment Pipeline
- CI/CD

---

# DP-700 Lab Checklist

- [ ] Lakehouse
- [ ] Apache Spark
- [ ] Delta Lake
- [ ] Medallion Architecture
- [ ] Data Pipeline
- [ ] Dataflow Gen2
- [ ] Warehouse
- [ ] Warehouse Loading
- [ ] SQL Query
- [ ] Monitoring
- [ ] Warehouse Security
- [ ] Real-Time Intelligence
- [ ] Eventstream
- [ ] OneLake Security
- [ ] Deployment Pipeline

---

# Overall Learning Flow

```
Create Lakehouse
        │
        ▼
Apache Spark
        │
        ▼
Delta Lake
        │
        ▼
Medallion Architecture
        │
        ▼
Pipeline / Dataflow
        │
        ▼
Warehouse
        │
        ▼
Query Warehouse
        │
        ▼
Monitor
        │
        ▼
Secure
        │
        ▼
Real-Time Intelligence
        │
        ▼
Eventstream
        │
        ▼
CI/CD Deployment Pipeline
```