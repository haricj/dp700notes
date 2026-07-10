# Get Started with Real-Time Intelligence in Microsoft Fabric

> **Module Duration:** 1 Hour 13 Minutes  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Overview

**Real-Time Intelligence (RTI)** in Microsoft Fabric enables organizations to ingest, process, analyze, visualize, and respond to **streaming data** as events happen.

Unlike traditional batch processing, RTI processes **data in motion**, allowing organizations to make decisions within seconds.

---

# Learning Objectives

After completing this module, you should be able to:

- Explain real-time analytics.
- Understand events and streams.
- Identify Real-Time Intelligence components.
- Ingest streaming data.
- Transform streaming data.
- Store and query data using KQL databases.
- Build Real-Time Dashboards.
- Automate responses using Activator.

---

# What is Real-Time Analytics?

Real-time analytics is the process of:

- Collecting
- Processing
- Analyzing
- Acting

on data **within seconds or minutes** after it is generated.

Unlike traditional analytics that analyzes historical data, Real-Time Intelligence continuously processes incoming events.

```text
Event Happens
      │
      ▼
Process
      │
      ▼
Analyze
      │
      ▼
Visualize
      │
      ▼
Take Action
```

---

# Batch Processing vs Real-Time Analytics

| Batch Processing | Real-Time Analytics |
|------------------|--------------------|
| Historical data | Live streaming data |
| Scheduled jobs | Continuous processing |
| Hours or days later | Seconds to minutes |
| Static reports | Live dashboards |
| Manual response | Automated response |

---

# Events

An **Event** represents something that happened at a specific point in time.

Examples:

- Customer purchase
- Website click
- GPS location update
- Temperature sensor reading
- Stock price update
- Delivery status

Think of an event as a digital log entry.

---

# Streams

A **Stream** is a continuous sequence of events ordered by time.

Example:

```text
Temperature Sensor

25°C

26°C

27°C

29°C

30°C

31°C
```

Each reading is an event.

Together they form a stream.

---

# Events vs Streams

| Event | Stream |
|---------|---------|
| Single occurrence | Collection of events |
| Timestamped record | Continuous flow |
| One purchase | Thousands of purchases |
| One sensor reading | Sensor history |

---

# Components of Real-Time Analytics

A complete real-time solution includes:

1. Data Ingestion
2. Stream Processing
3. Low-Latency Storage
4. Visualization
5. Automated Actions

```text
Streaming Data
       │
       ▼
Ingestion
       │
       ▼
Processing
       │
       ▼
Storage
       │
       ▼
Dashboard
       │
       ▼
Alerts & Automation
```

---

# Benefits of Real-Time Analytics

Organizations can:

- Detect problems immediately
- Improve customer experience
- Optimize operations
- Prevent failures
- Respond automatically
- Monitor business continuously

---

# Real-Time Intelligence Components

Microsoft Fabric provides several integrated components.

```text
Streaming Sources
        │
        ▼
Real-Time Hub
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
        ▼
Real-Time Dashboard
        │
        ▼
Activator
```

---

# Real-Time Hub

The **Real-Time Hub** is the central catalog for streaming data.

It allows you to:

- Discover streaming sources
- Connect data sources
- Subscribe to events
- Monitor streaming data

Think of it as:

> **Streaming Data Catalog**

---

# Real-Time Hub Categories

## Data Sources

Examples:

- Database CDC
- APIs
- External systems

---

## Azure Sources

Examples:

- Azure Event Hub
- Azure IoT Hub
- Azure Service Bus
- Azure Data Explorer

---

## Fabric Events

Examples:

- Workspace changes
- OneLake changes
- Job status

---

## Azure Events

Examples:

- Azure Blob Storage
- Storage events

---

# Eventstreams

Eventstreams are responsible for:

- Receiving streaming data
- Processing data
- Routing data

Think of Eventstream like a pipeline.

```text
Source
     │
     ▼
Transform
     │
     ▼
Destination
```

---

# Eventstream Components

## Source

Where data originates.

Examples:

- Azure Event Hub
- Kafka
- IoT Hub
- CDC
- MQTT
- Google Pub/Sub

---

## Transformations

Modify data while it flows.

Supported transformations include:

- Filter
- SQL
- Aggregate
- Group By
- Join
- Expand
- Manage Fields

Example:

```text
Incoming Events

↓

Filter

↓

Aggregate

↓

Destination
```

---

## Destination

Stores processed data.

Supported destinations:

- Eventhouse
- Lakehouse
- Derived Stream
- Activator
- Custom Endpoint

---

# Direct Data Ingestion

Instead of Eventstreams, data can be loaded directly into a **KQL Database**.

Supported sources include:

- Local Files
- Azure Storage
- Amazon S3
- OneLake
- Azure Event Hub

---

# Eventstream vs Direct Ingestion

| Eventstream | Direct Ingestion |
|-------------|------------------|
| Transform before storage | Transform after storage |
| Streaming pipeline | Direct loading |
| Supports routing | Direct database load |

---

# Update Policies

When directly ingesting data into KQL Database:

Data is stored first.

Then transformed using **Update Policies**.

```text
Incoming Data

↓

KQL Table

↓

Update Policy

↓

Transformed Table
```

Update Policies execute automatically whenever new data arrives.

---

# Eventhouse

An **Eventhouse** stores streaming data.

Inside an Eventhouse you can create:

- KQL Databases
- KQL Querysets

```text
Eventhouse

├── KQL Database
└── KQL Queryset
```

---

# KQL Database

A KQL Database is optimized for:

- Streaming data
- Time-series data
- High-speed ingestion
- Fast queries

Features:

- Delta storage
- OneLake integration
- Automatic indexing

---

# KQL Queryset

A KQL Queryset is a workspace for queries.

Supports:

- Multiple queries
- Saved queries
- Collaboration
- Reusable query logic

Supports:

- KQL
- T-SQL (subset)

---

# Kusto Query Language (KQL)

KQL is Microsoft's query language for analyzing streaming data.

Used in:

- Microsoft Fabric
- Azure Data Explorer
- Microsoft Sentinel
- Azure Monitor

---

# Basic KQL Example

Return 10 records.

```kusto
stock
| take 10
```

---

# Aggregation Example

Average stock price.

```kusto
stock
| where ["time"] > ago(5m)
| summarize avgPrice = avg(todouble(bidPrice)) by symbol
| project symbol, avgPrice
```

---

# KQL Features

Supports:

- Filter
- Aggregate
- Join
- Summarize
- Project
- Time-series analysis

---

# Management Commands

KQL supports:

## Update Policies

Automatically transform incoming data.

---

## Materialized Views

Store summarized data for faster queries.

---

## Stored Functions

Reusable query logic.

---

# T-SQL Support

KQL databases also support common T-SQL syntax.

Example:

```sql
SELECT TOP 10 *
FROM stock;
```

---

# Copilot

Fabric includes **Copilot for Real-Time Intelligence**.

Copilot can:

- Generate KQL queries
- Explain queries
- Analyze data
- Speed up development

---

# Real-Time Dashboards

Real-Time Dashboards visualize streaming data.

Each dashboard contains one or more tiles.

Each tile is based on a KQL query.

```text
KQL Query

↓

Visualization

↓

Dashboard Tile
```

---

# Dashboard Features

Supports:

- Live updates
- Interactive filtering
- Drill-down
- Multiple visualization types

---

# Power BI Integration

Streaming data can also be visualized using Power BI.

Flow:

```text
KQL Database

↓

Power BI

↓

Interactive Reports
```

---

# Activator

Activator automates responses based on streaming events.

It continuously monitors data.

When a rule is satisfied:

It automatically performs an action.

---

# Activator Concepts

## Event

Something happened.

Example:

Temperature reading.

---

## Object

Business entity.

Examples:

- Sensor
- Customer
- Shipment
- Sales Order

---

## Property

Attributes of the object.

Examples:

- Temperature
- Balance
- Total Amount
- Status

---

## Rule

Condition that triggers an action.

Example:

```text
Temperature > 40°C

↓

Send Email
```

---

# Activator Workflow

```text
Streaming Event
        │
        ▼
Activator Rule
        │
Condition Met?
        │
       Yes
        │
        ▼
Action
```

---

# Activator Actions

Activator can:

- Send email
- Send notifications
- Execute Fabric Pipeline
- Run Notebook
- Trigger Power Automate
- Start workflows

---

# Activator Use Cases

Examples include:

- Notify when package delivery is delayed.
- Alert when freezer temperature is too high.
- Detect fraud immediately.
- Monitor website failures.
- Alert when inventory is low.
- Trigger notebook after dashboard update.
- Notify when customer balance changes.
- Detect machine failures.

---

# End-to-End Architecture

```text
Streaming Source
        │
        ▼
Real-Time Hub
        │
        ▼
Eventstream
        │
        ▼
Transformation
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
        ▼
Real-Time Dashboard
        │
        ▼
Activator
        │
        ▼
Email / Pipeline / Workflow
```

---

# Best Practices

- Use Eventstreams for streaming ingestion.
- Filter unnecessary events early.
- Store streaming data in KQL Databases.
- Use Update Policies for automatic transformations.
- Build reusable KQL queries.
- Use Real-Time Dashboards for live monitoring.
- Configure Activator rules for automated responses.
- Use Power BI for executive reporting.

---

# DP-700 Exam Tips

- **Event** = A single occurrence.
- **Stream** = Continuous sequence of events.
- **Real-Time Hub** = Central catalog for streaming data.
- **Eventstream** ingests, transforms, and routes streaming data.
- **Eventhouse** stores real-time data.
- **KQL Database** is optimized for streaming and time-series data.
- **KQL Queryset** stores reusable KQL or T-SQL queries.
- **Update Policies** automatically transform incoming data after ingestion.
- **Real-Time Dashboards** refresh automatically.
- **Activator** monitors events and triggers automated actions.
- **Copilot** helps generate KQL queries.
- Eventstreams transform data **before storage**; Update Policies transform data **after storage**.

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Event | Single occurrence |
| Stream | Continuous events |
| Real-Time Hub | Discover streaming data |
| Eventstream | Ingest, transform, and route data |
| Eventhouse | Storage for streaming data |
| KQL Database | Time-series optimized database |
| KQL Queryset | Save and manage queries |
| KQL | Query language for streaming analytics |
| Update Policy | Automatic data transformation |
| Materialized View | Precomputed query results |
| Copilot | AI-generated KQL queries |
| Real-Time Dashboard | Live visualization |
| Activator | Automated alerts and workflows |

---

# Module Summary

In this module, you learned how to:

- Understand real-time analytics and streaming data.
- Differentiate between events and streams.
- Use the Real-Time Hub to discover streaming sources.
- Ingest and transform streaming data with Eventstreams.
- Store streaming data in Eventhouses and KQL Databases.
- Query data using KQL and T-SQL.
- Build Real-Time Dashboards for live monitoring.
- Visualize streaming data with Power BI.
- Automate responses using Activator.
- Build complete end-to-end real-time analytics solutions in Microsoft Fabric.