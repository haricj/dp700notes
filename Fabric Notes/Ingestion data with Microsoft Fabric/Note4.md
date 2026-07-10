# Work with Real-Time Data in an Eventhouse in Microsoft Fabric

> [!NOTE]
> **Module:** Work with Real-Time Data in an Eventhouse in Microsoft Fabric  
> **Duration:** 1 hr 7 min  
> **Difficulty:** Beginner  
> **Target Roles:** Data Analyst, Data Engineer

---

# Table of Contents

- Overview
- What is an Eventhouse?
- Eventhouse Architecture
- KQL Database
- Data Ingestion
- Database Shortcuts
- OneLake Availability
- Kusto Query Language (KQL)
- KQL Query Optimization
- Materialized Views
- Stored Functions
- Best Practices
- DP-700 Exam Tips
- Summary

---

# Overview

Microsoft Fabric **Eventhouse** is a high-performance analytics service designed for **real-time data ingestion, storage, and analysis**.

An Eventhouse stores one or more **KQL Databases**, which are optimized for:

- Streaming data
- Time-series data
- Log analytics
- IoT telemetry
- Monitoring
- Operational analytics

Unlike relational databases, Eventhouse is optimized for **append-only event data** that continuously arrives from multiple sources.

---

# What is an Eventhouse?

An **Eventhouse** is a container that manages one or more **KQL Databases**.

Each Eventhouse automatically creates:

- Default KQL Database
- Attached KQL Queryset

Within a KQL Database you can create:

- Tables
- Materialized Views
- Stored Functions
- Data Streams
- Shortcuts
- Stored Procedures

---

# Eventhouse Architecture

```mermaid
flowchart LR

A[Streaming Sources]

--> B[Eventhouse]

B --> C[KQL Database]

C --> D[Tables]

C --> E[Materialized Views]

C --> F[Stored Functions]

C --> G[KQL Queryset]

G --> H[Real-Time Dashboard]

G --> I[Power BI]

G --> J[Fabric Activator]
```

---

# Why Eventhouse?

Traditional databases are designed for:

- Insert
- Update
- Delete

Eventhouse is designed for:

- Continuous ingestion
- Append-only events
- Time-series analytics
- Extremely fast queries

Examples:

- IoT sensors
- Application logs
- Clickstream
- Telemetry
- Device monitoring

---

# Time-Series Data

Real-time events have one important characteristic:

> Events are **immutable**.

Once an event occurs:

- It cannot change.
- It always belongs to a specific timestamp.

Example:

```
3:15 PM

Temperature = 32°C
```

This event never changes.

Because of this:

- Data is appended
- Rarely updated
- Rarely deleted

---

# Automatic Partitioning

KQL Databases automatically partition data by **ingestion time**.

Instead of scanning billions of rows:

```
Query Last 30 Minutes

↓

Search Only Recent Partitions
```

Benefits:

- Faster queries
- Lower storage cost
- Better scalability

---

# Data Ingestion

Eventhouse supports many ingestion methods.

## Files

- CSV
- JSON
- Parquet
- Local Files

---

## Cloud Storage

- Azure Storage
- Amazon S3
- OneLake

---

## Streaming Sources

- Fabric Eventstream
- Azure Event Hubs
- Real-Time Hub
- Kafka
- MQTT
- Apache Flink
- Amazon Kinesis
- Google Pub/Sub

---

## Fabric Services

- Data Factory
- Dataflows
- Copy Activity

---

# Database Shortcuts

Database Shortcuts allow querying external KQL Databases **without copying data**.

```
Eventhouse A

↓

Shortcut

↓

Eventhouse B
```

Advantages:

- No duplicate storage
- Faster access
- Easier maintenance

---

# OneLake Availability

Enable OneLake availability to expose KQL data across Fabric.

Supported workloads:

- Lakehouse
- Warehouse
- Power BI
- Notebooks
- Data Engineering

---

# Querying Data

Queries can be written using:

- KQL
- T-SQL

Queries are executed in:

- KQL Queryset

---

# Kusto Query Language (KQL)

KQL uses a **pipeline syntax**.

```
Table

↓

Filter

↓

Project

↓

Summarize
```

Operators are connected using:

```
|
```

---

# KQL is Case Sensitive

Everything is case-sensitive.

Example:

```
TaxiTrips

≠

taxitrips
```

Includes:

- Table names
- Column names
- Operators
- Keywords
- Functions
- String values

---

# Basic KQL Queries

Return all rows

```kusto
TaxiTrips
```

---

Return sample rows

```kusto
TaxiTrips
| take 100
```

---

Filter rows

```kusto
TaxiTrips
| where fare_amount > 20
```

---

Select columns

```kusto
TaxiTrips
| project trip_id, fare_amount
```

---

Aggregate

```kusto
TaxiTrips
| summarize count() by vendor_id
```

---

# KQL Pipeline Example

```kusto
TaxiTrips
| where fare_amount > 20
| project trip_id, pickup_datetime, fare_amount
| take 10
```

Execution:

```
TaxiTrips

↓

Filter

↓

Select Columns

↓

Return First 10 Rows
```

---

# KQL Query Optimization

## 1. Filter Early

Always reduce data first.

Good:

```kusto
TaxiTrips
| where pickup_datetime > ago(1d)
```

---

## 2. Time Filters First

Because Eventhouse partitions data by time.

Example:

```kusto
| where pickup_datetime > ago(30m)
```

Uses partition pruning.

---

## 3. Reduce Columns

Avoid:

```kusto
TaxiTrips
```

Better:

```kusto
TaxiTrips

| project trip_id, fare_amount
```

---

## 4. Order Filters

Most selective filter first.

Example:

```kusto
| where pickup_datetime > ago(1d)

| where vendor_id=="VTS"

| where fare_amount>0
```

---

## 5. Optimize Aggregations

Aggregation is expensive.

Limit results during exploration.

```kusto
| summarize count()

| limit 1000
```

---

## 6. Optimize Joins

Always place the **smaller table first**.

Good

```kusto
VendorInfo

| join TaxiTrips
```

Avoid

```kusto
TaxiTrips

| join VendorInfo
```

---

# KQL Queryset

A KQL Queryset provides:

- Saved Queries
- Multiple Tabs
- Collaboration
- Visualizations
- T-SQL Support

You can render:

- Tables
- Charts
- Graphs

---

# Copilot for Real-Time Intelligence

Copilot can generate KQL automatically.

Workflow:

```
Ask Question

↓

Copilot

↓

Generate KQL

↓

Execute Query
```

---

# Materialized Views

Materialized Views store **precomputed aggregations**.

Instead of recalculating:

```
Millions of Rows

↓

Aggregation

↓

Dashboard
```

Use:

```
Precomputed Results

↓

Instant Dashboard
```

---

# Materialized View Architecture

```mermaid
flowchart LR

A[Incoming Events]

--> B[Delta]

B --> C[Background Update]

C --> D[Materialized View]

D --> E[Fast Queries]
```

---

# Materialized View Example

```kusto
.create materialized-view TripsByVendor

on table TaxiTrips

{

TaxiTrips

| summarize

count(),

avg(fare_amount)

by vendor_id

}
```

---

# Query Materialized View

```kusto
TripsByVendor

| sort by total_revenue desc
```

Behaves like a normal table.

---

# Stored Functions

Stored Functions encapsulate reusable KQL logic.

Benefits:

- Reuse code
- Standardize business logic
- Easier maintenance
- Parameter support

---

# Stored Function Example

```kusto
.create-or-alter function

trips_by_min_passenger_count

(num_passengers:long)

{

TaxiTrips

| where passenger_count >= num_passengers

}
```

---

Calling Function

```kusto
trips_by_min_passenger_count(3)

| take 10
```

---

# Materialized Views vs Stored Functions

| Feature | Materialized View | Stored Function |
|----------|------------------|-----------------|
| Stores Data | Yes | No |
| Reusable Logic | Limited | Yes |
| Precomputed | Yes | No |
| Faster Queries | Yes | Depends |
| Parameters | No | Yes |
| Best For | Dashboards | Reusable Queries |

---

# Best Practices

> [!TIP]

Recommended practices:

- Filter by time first.
- Project only required columns.
- Use `take` while exploring.
- Use Materialized Views for dashboards.
- Use Stored Functions for reusable logic.
- Keep KQL queries simple.
- Place small tables first during joins.
- Enable OneLake availability when integrating with other Fabric workloads.

---

# DP-700 Exam Tips

> [!IMPORTANT]

Know these concepts well.

| Topic | Remember |
|---------|-----------|
| Eventhouse | Container for KQL Databases |
| KQL Database | Real-time analytics database |
| Queryset | Workspace for KQL queries |
| KQL | Pipeline-based query language |
| Materialized View | Precomputed aggregation |
| Stored Function | Reusable query logic |
| Database Shortcut | Query external KQL DB without copying |
| OneLake Availability | Makes KQL data accessible across Fabric |

Frequently tested:

- Eventhouse architecture
- KQL syntax
- Query optimization
- Materialized Views
- Stored Functions
- Time-based partitioning
- Real-time ingestion
- OneLake integration

---

# Summary

Microsoft Fabric Eventhouse provides a scalable platform for real-time analytics.

Key takeaways:

- Eventhouse stores one or more KQL Databases.
- KQL Databases are optimized for append-only, time-series data.
- Data is automatically partitioned by ingestion time for fast queries.
- KQL uses a pipeline syntax with operators connected by `|`.
- Query performance improves by filtering early, reducing columns, and optimizing joins.
- Materialized Views provide fast, precomputed aggregations for dashboards.
- Stored Functions encapsulate reusable query logic with optional parameters.
- OneLake availability enables seamless integration with other Microsoft Fabric workloads.
```