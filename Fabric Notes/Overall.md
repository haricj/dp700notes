# DP-700: Implementing Data Engineering Solutions Using Microsoft Fabric
> Microsoft Certified: Fabric Data Engineer Associate

---

# Exam Information

| Item | Details |
|------|---------|
| Exam | DP-700 |
| Certification | Microsoft Certified: Fabric Data Engineer Associate |
| Level | Intermediate |
| Passing Score | 700/1000 |
| Duration | 100 Minutes |
| Skills | SQL, PySpark, KQL, Microsoft Fabric |

---

# Candidate Profile

A Fabric Data Engineer is responsible for:

- Ingesting data
- Transforming data
- Managing analytics solutions
- Securing analytics solutions
- Monitoring analytics solutions
- Optimizing analytics solutions

Works closely with:

- Data Engineers
- Analytics Engineers
- Data Architects
- Data Analysts
- Fabric Administrators

Required skills:

- SQL
- PySpark
- Kusto Query Language (KQL)
- Microsoft Fabric

---

# Exam Weighting

| Skill Area | Weight |
|------------|--------|
| Implement and Manage Analytics Solution | 30–35% |
| Ingest and Transform Data | 30–35% |
| Monitor and Optimize Analytics Solution | 30–35% |

---

# 1. Implement and Manage an Analytics Solution

## Workspace Configuration

Know how to configure:

- Spark Workspace
- Domain Workspace
- OneLake Workspace
- Apache Airflow Workspace

---

## Lifecycle Management (CI/CD)

Topics:

- Git Integration
- Azure DevOps
- GitHub
- Version Control
- Database Projects
- Deployment Pipelines
- REST APIs

Understand:

- Branches
- Commit
- Push
- Pull Request
- Merge
- Deployment

---

## Security & Governance

### Workspace Security

Workspace Roles

- Admin
- Member
- Contributor
- Viewer

---

### Item Permissions

Grant access to:

- Lakehouse
- Warehouse
- Pipeline
- Notebook
- Reports

---

### SQL Security

Implement

- GRANT
- DENY
- REVOKE

---

### Row-Level Security (RLS)

Restrict rows users can see.

Example:

```
Sales Manager A
↓
Only Sales Region A
```

---

### Column-Level Security (CLS)

Restrict sensitive columns.

Example:

```
EmployeeID ✔

Salary ❌
```

---

### Object-Level Security

Restrict access to:

- Tables
- Views
- Stored Procedures

---

### OneLake Security

Control access to

- Tables
- Files
- Folders

Permissions

- Read
- ReadWrite

---

### Dynamic Data Masking (DDM)

Mask Types

| Type | Example |
|------|---------|
| Default | XXXX |
| Email | a****@contoso.com |
| Partial | XXXX-1234 |
| Random | Random Number |

Permissions

```
UNMASK

ALTER ANY MASK
```

---

### Sensitivity Labels

Examples

- Public
- General
- Confidential
- Highly Confidential

---

### Endorsement

Two levels

- Promoted
- Certified

---

### Audit Logs

Track

- Login
- Export
- Sharing
- Permission Changes
- Deletes

---

## Orchestration

Know when to use

| Tool | Use |
|------|-----|
| Dataflow Gen2 | Low-code ETL |
| Pipeline | Workflow orchestration |
| Notebook | Spark processing |

Topics

- Schedule
- Event Trigger
- Parameters
- Dynamic Expressions

---

# 2. Ingest and Transform Data

## Loading Patterns

Understand

### Full Load

```
Delete All
↓

Reload Everything
```

Pros

- Simple

Cons

- Slow

---

### Incremental Load

```
Only New
Only Updated
```

Pros

- Fast

Cons

- More complex

---

## Data Stores

Choose correctly

- Lakehouse
- Warehouse
- Eventhouse

---

## Data Transformation

Choose between

- Dataflow Gen2
- Notebook
- SQL
- KQL

---

## OneLake Shortcuts

Know

- Standard Shortcut
- Query Acceleration Shortcut

---

## Mirroring

Replicate operational databases into Fabric.

---

## Data Pipelines

Use Copy Activity

Supports

- Schedule
- Parameters
- Incremental Copy

---

## SQL

Use

```
COPY INTO

CTAS

INSERT...SELECT
```

---

## Transformations

Know

- Join
- Filter
- Aggregate
- Group By
- Window Functions

---

## Data Cleaning

Handle

- Duplicate Rows
- Missing Values
- Late-arriving Data

---

## Streaming Data

Know

- Eventstreams
- Eventhouse
- Spark Structured Streaming
- KQL

---

## Window Functions

Examples

- Tumbling Window
- Sliding Window
- Session Window

---

# 3. Monitor and Optimize Analytics Solution

## Monitoring

Monitor

- Pipelines
- Dataflows
- Notebooks
- Semantic Models
- Warehouses

---

## Monitoring Hub

Shows

- Success
- Failure
- Duration
- History

Supports

- Filters
- Historical Runs

---

## Activator

Can

- Send Email
- Send Teams Notification
- Trigger Pipeline
- Trigger Notebook

---

## Troubleshooting

Know how to fix

- Pipeline Errors
- Dataflow Errors
- Notebook Errors
- Eventstream Errors
- Eventhouse Errors
- SQL Errors
- Shortcut Errors

---

## Capacity Monitoring

Use

Fabric Capacity Metrics App

Monitor

- Capacity Units (CU)
- Throttling
- Capacity Health

---

## Query Monitoring

Use

Dynamic Management Views

```
sys.dm_exec_connections

sys.dm_exec_sessions

sys.dm_exec_requests
```

Query Insights

```
queryinsights.exec_requests_history

queryinsights.long_running_queries

queryinsights.frequently_run_queries
```

---

## Performance Optimization

### Lakehouse

- OPTIMIZE
- Delta Tables
- Partitioning

---

### Warehouse

Optimize

- SQL
- CTAS
- COPY INTO
- Query Performance

---

### Spark

Improve

- Cache
- Partitioning
- Shuffle

---

### Eventhouse

Improve

- Throughput
- Latency

---

### Pipelines

Reduce

- Runtime
- Bottlenecks

---

# SQL Skills

Must Know

```
SELECT

JOIN

GROUP BY

HAVING

CTE

Window Functions

Views

Stored Procedures
```

---

# PySpark Skills

Must Know

- DataFrames
- Delta Tables
- Transformations
- Aggregations
- Streaming

---

# KQL Skills

Must Know

- where
- summarize
- project
- extend
- join
- make-series

---

# Microsoft Learn Learning Paths

Complete all

- Ingest Data with Microsoft Fabric
- Implement Lakehouse
- Implement Real-Time Intelligence
- Implement Data Warehouse
- Manage Fabric Environment

Approximate Study Time

```
≈ 28 Hours
```

---

# High Priority Topics ⭐⭐⭐⭐⭐

- Lakehouse
- Data Warehouse
- Eventhouse
- Eventstreams
- OneLake
- Delta Lake
- Data Pipelines
- Dataflow Gen2
- Notebook
- Spark
- SQL
- KQL
- Git Integration
- Deployment Pipelines
- CI/CD
- Monitoring Hub
- Activator
- Capacity Metrics
- RLS
- CLS
- Dynamic Data Masking
- OneLake Security
- Fabric Administration

---

# Recommended Study Order

1. Ingest Data
2. Lakehouse
3. Real-Time Intelligence
4. Data Warehouse
5. Fabric Administration
6. Practice Assessment
7. Exam Sandbox
8. Review Weak Areas
9. Take DP-700

---

# Exam Tips

✅ Practice SQL daily

✅ Practice PySpark notebooks

✅ Practice KQL queries

✅ Understand when to choose

- Pipeline vs Notebook
- Lakehouse vs Warehouse
- Dataflow vs Notebook
- Eventhouse vs Lakehouse

✅ Review security

- RLS
- CLS
- DDM
- OneLake Security

✅ Learn monitoring tools

- Monitoring Hub
- Activator
- Capacity Metrics
- Query Insights

---

# Exam Facts

Passing Score

```
700 / 1000
```

Duration

```
100 Minutes
```

Renewal

```
Free Annual Renewal
```

Languages

- English
- Japanese
- Chinese
- German
- French
- Spanish
- Portuguese (Brazil)

---

# Success Checklist

- [ ] SQL
- [ ] PySpark
- [ ] KQL
- [ ] Lakehouse
- [ ] Warehouse
- [ ] Eventhouse
- [ ] Eventstream
- [ ] Dataflow Gen2
- [ ] Pipeline
- [ ] Notebook
- [ ] Git
- [ ] Deployment Pipeline
- [ ] Monitoring Hub
- [ ] Capacity Metrics
- [ ] RLS
- [ ] CLS
- [ ] DDM
- [ ] OneLake Security
- [ ] Practice Assessment
- [ ] Exam Sandbox
