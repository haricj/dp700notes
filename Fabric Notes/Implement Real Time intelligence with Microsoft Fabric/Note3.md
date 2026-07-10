# Work with Real-Time Data in an Eventhouse in Microsoft Fabric

> **Module Duration:** 1 Hour 7 Minutes  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Overview

An **Eventhouse** is a Microsoft Fabric component designed to store and analyze **real-time streaming data**.

It acts as a container that contains one or more **KQL Databases**, which are optimized for high-speed ingestion and time-series analytics.

Eventhouse integrates with:

- Eventstream
- Real-Time Hub
- KQL Queryset
- Real-Time Dashboard
- Activator
- OneLake

---

# Learning Objectives

After completing this module, you should be able to:

- Create an Eventhouse.
- Understand KQL Databases.
- Write efficient KQL queries.
- Optimize KQL performance.
- Create Materialized Views.
- Create Stored Functions.

---

# What is an Eventhouse?

An Eventhouse is a container that stores one or more **KQL Databases**.

It is optimized for:

- Streaming data
- Time-series analytics
- Fast ingestion
- Low-latency queries

```text
Streaming Data
       │
       ▼
 Eventhouse
       │
       ▼
 KQL Database
```

---

# Eventhouse Architecture

```text
Eventstream
      │
      ▼
 Eventhouse
      │
 ├───────────────┐
 ▼               ▼
KQL Database  KQL Queryset
      │
      ▼
Dashboards
Activator
Power BI
```

---

# Why Use Eventhouse?

Benefits include:

- High-speed ingestion
- Time-series optimization
- Automatic partitioning
- OneLake integration
- KQL support
- T-SQL support
- Real-Time Dashboards
- Activator integration

---

# Time-Series Data

Real-time data is usually **time-series data**.

Characteristics:

- Timestamp is important.
- Events are immutable.
- Data is append-only.
- Rarely updated.
- Ideal for analytics.

Example:

```text
10:01 Temperature = 22°C

10:02 Temperature = 23°C

10:03 Temperature = 24°C
```

Each event is permanent.

---

# Automatic Partitioning

KQL Databases automatically organize data by **ingestion time**.

Benefits:

- Faster queries
- Efficient storage
- Quick recent-data access
- Historical analysis

```text
Incoming Events

↓

Partition by Time

↓

Fast Queries
```

---

# Create an Eventhouse

When an Eventhouse is created:

- A default KQL Database is automatically created.
- A KQL Queryset is automatically attached.

You may also create additional KQL Databases.

---

# Objects Inside an Eventhouse

An Eventhouse can contain:

- KQL Databases
- Tables
- Materialized Views
- Stored Functions
- Data Streams
- Database Shortcuts

---

# Data Ingestion

Data can be loaded from:

- Local Files
- Azure Storage
- Amazon S3
- Azure Event Hubs
- Eventstream
- OneLake
- Dataflows
- Data Factory
- Apache Kafka
- MQTT
- Amazon Kinesis
- Google Cloud Pub/Sub

```text
Data Sources

↓

Eventhouse

↓

KQL Database
```

---

# Database Shortcuts

Database Shortcuts connect to:

- Other Eventhouses
- Azure Data Explorer (ADX)

Benefits:

- No data duplication
- Query external databases
- Centralized analytics

---

# OneLake Availability

You can expose KQL Database data to:

- OneLake
- Power BI
- Lakehouse
- Warehouse
- Other Fabric workloads

This enables cross-workload analytics.

---

# Querying Data

KQL Databases support:

- Kusto Query Language (KQL)
- T-SQL (subset)

Queries are managed inside **KQL Querysets**.

---

# KQL Queryset

A KQL Queryset is a workspace for queries.

Features:

- Save queries
- Multiple tabs
- Collaboration
- Visualizations
- Reusable queries

---

# KQL Pipeline Syntax

KQL uses a pipeline syntax.

Each operation passes results to the next step.

```text
Table

↓

Filter

↓

Project

↓

Summarize
```

Operators are connected using:

```kusto
|
```

---

# Basic Query

Return all rows.

```kusto
TaxiTrips
```

---

# Return Sample Rows

```kusto
TaxiTrips
| take 100
```

---

# Filter Data

```kusto
TaxiTrips
| where fare_amount > 20
```

---

# Select Columns

```kusto
TaxiTrips
| project trip_id, pickup_datetime, fare_amount
```

---

# Aggregate Data

```kusto
TaxiTrips
| summarize trip_count = count() by taxi_id
```

---

# Complete Example

```kusto
TaxiTrips
| where fare_amount > 20
| project trip_id, pickup_datetime, fare_amount
| take 10
```

---

# KQL is Case Sensitive

Everything is case-sensitive.

Examples:

Correct

```text
TaxiTrips
```

Incorrect

```text
taxitrips

TAXITRIPS
```

---

# Copilot

Copilot for Real-Time Intelligence can:

- Generate KQL
- Explain queries
- Suggest improvements
- Answer questions

---

# Query Optimization

Good KQL reduces:

- Execution time
- CPU usage
- Memory usage

General rule:

> Process as little data as possible.

---

# Optimization 1 — Filter Early

Always filter first.

Example:

```kusto
TaxiTrips
| where pickup_datetime > ago(30m)
| summarize avgFare = avg(fare_amount)
```

Benefits:

- Uses indexes
- Scans fewer rows

---

# Optimization 2 — Order Filters

Apply filters from most selective to least selective.

Good example:

```kusto
TaxiTrips
| where pickup_datetime > ago(1d)
| where vendor_id == "VTS"
| where fare_amount > 0
```

---

# Optimization 3 — Reduce Columns Early

Only retrieve required columns.

```kusto
TaxiTrips
| project trip_id, fare_amount
| where pickup_datetime > ago(1d)
```

Benefits:

- Less memory
- Faster processing

---

# Optimization 4 — Optimize Aggregations

Limit results during exploration.

```kusto
TaxiTrips
| summarize trips=count() by vendor_id
| limit 1000
```

---

# Optimization 5 — Optimize Joins

Always place the smaller table first.

Good:

```kusto
VendorInfo
| join kind=inner TaxiTrips on vendor_id
```

Avoid:

```kusto
TaxiTrips
| join kind=inner VendorInfo on vendor_id
```

---

# Materialized Views

Materialized Views store **precomputed aggregations**.

Instead of recalculating every query:

Fabric stores the summarized results.

Benefits:

- Faster dashboards
- Less computation
- Better performance

---

# How Materialized Views Work

A Materialized View contains:

## Materialized Part

Previously calculated results.

---

## Delta

New incoming data.

At query time:

```text
Materialized Data

+

New Delta

↓

Latest Result
```

Background processes merge Delta into the Materialized Part automatically.

---

# Create Materialized View

```kusto
.create materialized-view TripsByVendor
on table TaxiTrips
{
TaxiTrips
| summarize
    trips=count(),
    avg_fare=avg(fare_amount),
    total_revenue=sum(fare_amount)
by vendor_id,
pickup_date=format_datetime(pickup_datetime,"yyyy-MM-dd")
}
```

---

# Query Materialized View

```kusto
TripsByVendor
| where pickup_date >= ago(7d)
| sort by total_revenue desc
```

---

# Stored Functions

Stored Functions save reusable KQL queries.

Benefits:

- Reuse logic
- Reduce duplicate code
- Standardize calculations

---

# Create Function

```kusto
.create-or-alter function
trips_by_min_passenger_count(num_passengers:long)
{
TaxiTrips
| where passenger_count >= num_passengers
| project trip_id,pickup_datetime
}
```

---

# Execute Function

```kusto
trips_by_min_passenger_count(3)
| take 10
```

---

# Eventhouse Workflow

```text
Streaming Source
        │
        ▼
Eventstream
        │
        ▼
Eventhouse
        │
        ▼
KQL Database
        │
        ▼
KQL Queryset
        │
 ├────────────┐
 ▼            ▼
Dashboard  Activator
```

---

# Best Practices

- Use Eventhouses for streaming data.
- Store immutable events.
- Filter early in KQL queries.
- Select only required columns.
- Use Materialized Views for dashboards.
- Create Stored Functions for reusable logic.
- Use Copilot to generate KQL.
- Enable OneLake availability for cross-workload access.
- Query external databases using Database Shortcuts.

---

# DP-700 Exam Tips

- **Eventhouse** contains one or more KQL Databases.
- Every Eventhouse automatically creates:
  - KQL Database
  - KQL Queryset
- KQL Databases are optimized for time-series data.
- Data is automatically partitioned by ingestion time.
- Eventhouse supports:
  - KQL
  - T-SQL (subset)
- **KQL Queryset** manages reusable queries.
- **Database Shortcuts** access external KQL databases without copying data.
- **Materialized Views** store precomputed aggregations.
- Materialized Views combine:
  - Materialized Part
  - Delta
- **Stored Functions** encapsulate reusable KQL logic.
- Optimize KQL by:
  - Filtering early
  - Selecting only needed columns
  - Limiting results
  - Joining smaller tables first

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Eventhouse | Container for KQL Databases |
| KQL Database | Optimized storage for streaming data |
| Time-Series Data | Timestamp-based immutable events |
| Automatic Partitioning | Organizes data by ingestion time |
| KQL Queryset | Workspace for KQL and T-SQL queries |
| Database Shortcut | Query external KQL databases |
| OneLake Availability | Share KQL data across Fabric |
| KQL | Query language for Eventhouse |
| Materialized View | Precomputed aggregations |
| Stored Function | Reusable KQL query logic |
| Copilot | AI-assisted KQL generation |
| Update Policy | Automatic data transformation after ingestion |

---

# Module Summary

In this module, you learned how to:

- Understand Eventhouse architecture.
- Store streaming data in KQL Databases.
- Query real-time data using KQL and T-SQL.
- Optimize KQL queries for performance.
- Build reusable KQL Querysets.
- Create Materialized Views for high-performance analytics.
- Create Stored Functions for reusable business logic.
- Integrate Eventhouses with OneLake, Dashboards, Power BI, and Activator.
- Analyze real-time streaming data efficiently in Microsoft Fabric.