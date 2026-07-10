# Use Eventstream in Microsoft Fabric

> **Module Duration:** 57 Minutes  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Overview

**Eventstream** is a Real-Time Intelligence (RTI) component in Microsoft Fabric that enables you to **ingest**, **transform**, and **route** streaming data without writing code.

It acts as a real-time pipeline that continuously processes events from multiple sources and sends them to one or more destinations.

---

# Learning Objectives

After completing this module, you should be able to:

- Explain Eventstream components.
- Configure Eventstream sources.
- Configure Eventstream destinations.
- Transform streaming data.
- Route data to multiple destinations.

---

# What is Eventstream?

Eventstream is a visual pipeline that captures streaming events, optionally transforms them, and routes them to one or more destinations.

Everything is built using a **drag-and-drop canvas**.

No infrastructure or coding is required.

```text
Streaming Source
        │
        ▼
 Eventstream
        │
Transform (Optional)
        │
        ▼
 Destination
```

---

# Why Use Eventstream?

Benefits include:

- No-code streaming pipelines
- Real-time ingestion
- Multiple source connectors
- Built-in transformations
- Multiple destinations
- Low-latency processing
- Visual drag-and-drop interface

---

# Eventstream Architecture

```text
Source
     │
     ▼
Transformation
     │
     ▼
Destination
```

The three main components are:

- Sources
- Transformations
- Destinations

---

# Eventstream Canvas

The Eventstream Canvas is the graphical designer used to build streaming pipelines.

You simply drag components onto the canvas and connect them.

```text
Source
    │
    ▼
Filter
    │
    ▼
Aggregate
    │
    ▼
Eventhouse
```

The canvas also displays event flow in real time.

---

# Eventstream Components

## 1. Sources

Sources are where streaming data originates.

Supported source categories include:

### Microsoft Sources

Examples:

- Azure Event Hubs
- Azure IoT Hub
- Azure Service Bus
- Change Data Capture (CDC)

---

### Azure Events

Examples:

- Azure Blob Storage Events

---

### Fabric Events

Examples:

- Workspace changes
- OneLake changes
- Fabric Job Events

---

### External Sources

Examples:

- Apache Kafka
- Google Cloud Pub/Sub
- MQTT

---

# Configure Eventstream Sources

After creating an Eventstream:

1. Open the Eventstream Canvas.
2. Select **Add Source**.
3. Choose an existing source from the **Real-Time Hub** or create a new source.
4. Configure the connection.

```text
Eventstream

↓

Add Source

↓

Configure Connection

↓

Streaming Begins
```

---

# Eventstream Destinations

Destinations define where processed events are sent.

Multiple destinations can be configured simultaneously.

---

## Eventhouse

Stores streaming data in a **KQL Database**.

Benefits:

- Fast ingestion
- KQL queries
- Time-series analytics

```text
Eventstream

↓

Eventhouse

↓

KQL Database
```

---

## Lakehouse

Stores streaming data as **Delta Lake Tables**.

Benefits:

- Historical analytics
- Delta format
- Integration with Fabric Lakehouse

---

## Derived Stream

A Derived Stream creates another stream based on filtered or transformed events.

Used for **content-based routing**.

Example:

```text
Sensor Stream

↓

Temperature > 80

↓

High Temperature Stream
```

---

## Fabric Activator

Sends streaming events directly to **Activator**.

Activator evaluates rules and triggers automated actions.

Examples:

- Send Email
- Power Automate
- Execute Notebook
- Trigger Pipeline

---

## Custom Endpoint

Routes streaming data to an external application or API.

Useful when integrating Fabric with third-party systems.

---

# Multiple Destinations

One Eventstream can route data to multiple destinations simultaneously.

```text
Streaming Data
       │
       ▼
 Eventstream
       │
 ├──────────────┐
 ▼              ▼
Lakehouse   Eventhouse
       │
       ▼
Activator
```

Each destination receives the appropriate data without interfering with other destinations.

---

# Content-Based Routing

Derived Streams enable routing based on event content.

Example:

```text
IoT Sensor Data
        │
Temperature > 80
        │
        ▼
Activator

Temperature ≤ 80
        │
        ▼
Eventhouse
```

---

# Eventstream Transformations

Transformations modify streaming data before it reaches destinations.

Benefits include:

- Improve data quality
- Standardize data
- Enrich data
- Aggregate metrics
- Route specific events

---

# Common Transformation Scenarios

- Remove invalid events
- Filter premium customers
- Calculate averages
- Join multiple streams
- Rename fields
- Convert data types
- Summarize streaming data

---

# Available Transformations

## Filter

Keeps only events matching specified conditions.

Example:

```text
Temperature > 80

↓

Keep Event
```

Use Cases:

- Error events
- Premium customers
- High temperatures

---

## Manage Fields

Modify incoming fields.

Supports:

- Add columns
- Remove columns
- Rename columns
- Change data types
- Create calculated fields

Example:

```text
Temp

↓

Temperature_Celsius
```

---

## Aggregate

Calculates running statistics.

Supported calculations:

- Sum
- Average
- Minimum
- Maximum

Example:

```text
Sales Stream

↓

Average Sales
```

---

## Group By

Groups events within time windows.

Examples:

- Hourly Sales
- Daily Orders
- Minute-by-minute Traffic

Supports:

- Tumbling Windows
- Sliding Windows

---

### Tumbling Window

Fixed time intervals.

Example:

```text
9:00–10:00

10:00–11:00

11:00–12:00
```

---

### Sliding Window

Overlapping intervals.

Example:

```text
9:00–10:00

9:30–10:30

10:00–11:00
```

---

## Union

Combines multiple streams into one.

Matching fields are merged.

Non-matching fields are ignored.

```text
Orders Stream

+

Returns Stream

↓

Combined Stream
```

---

## Join

Joins two streams based on matching keys.

Example:

```text
Orders

+

Customers

↓

Order Details
```

---

## Expand

Expands arrays into multiple rows.

Example:

```text
Order

Items:

A,B,C

↓

Row A

Row B

Row C
```

---

# Example Transformation Workflow

Equipment Monitoring

```text
Sensor Data
        │
        ▼
Filter Errors
        │
        ▼
Manage Fields
        │
        ▼
Group By Hour
        │
 ├───────────────┐
 ▼               ▼
Lakehouse    Activator
```

Process:

1. Remove invalid sensor data.
2. Add calculated priority.
3. Calculate hourly average.
4. Store history in Lakehouse.
5. Trigger alerts using Activator.

---

# End-to-End Eventstream Architecture

```text
Streaming Source
        │
        ▼
Eventstream
        │
        ▼
Filter
        │
        ▼
Manage Fields
        │
        ▼
Aggregate
        │
        ▼
Group By
        │
 ├─────────────┬─────────────┐
 ▼             ▼             ▼
Lakehouse  Eventhouse   Activator
```

---

# Best Practices

- Use Eventstreams for real-time ingestion.
- Filter invalid events early.
- Remove unnecessary fields before storage.
- Use Derived Streams for content-based routing.
- Store long-term data in Lakehouses.
- Store streaming analytics data in Eventhouses.
- Use Activator for automated actions.
- Route to multiple destinations when needed.
- Design reusable transformation pipelines.

---

# DP-700 Exam Tips

- **Eventstream** is a no-code streaming pipeline.
- Built using a drag-and-drop canvas.
- Three core components:
  - Source
  - Transformation
  - Destination
- Sources include Azure Event Hub, Kafka, MQTT, CDC, and Fabric Events.
- Destinations include Eventhouse, Lakehouse, Derived Stream, Activator, and Custom Endpoint.
- Multiple destinations can receive the same stream simultaneously.
- **Derived Streams** support content-based routing.
- **Filter** removes unwanted events.
- **Manage Fields** modifies columns.
- **Aggregate** calculates running metrics.
- **Group By** summarizes events over time windows.
- **Union** combines streams.
- **Join** merges streams using matching keys.
- **Expand** converts array values into separate rows.

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Eventstream | Real-time ingestion, transformation, and routing |
| Eventstream Canvas | Drag-and-drop streaming pipeline designer |
| Source | Origin of streaming events |
| Transformation | Modify streaming data |
| Destination | Where processed data is stored or routed |
| Eventhouse | KQL-based streaming storage |
| Lakehouse | Delta storage for historical analytics |
| Derived Stream | Content-based routing |
| Activator | Automated event responses |
| Custom Endpoint | External system integration |
| Filter | Remove unwanted events |
| Manage Fields | Add, remove, rename, or convert fields |
| Aggregate | Calculate running metrics |
| Group By | Aggregate events by time window |
| Union | Combine multiple streams |
| Join | Merge two streams |
| Expand | Convert arrays into rows |

---

# Module Summary

In this module, you learned how to:

- Understand the purpose of Eventstream.
- Build real-time streaming pipelines using the Eventstream Canvas.
- Configure multiple streaming data sources.
- Route streaming data to one or more destinations.
- Transform streaming events using built-in no-code transformations.
- Use Derived Streams for content-based routing.
- Store streaming data in Eventhouses and Lakehouses.
- Trigger automated actions with Activator.
- Build complete real-time event processing solutions in Microsoft Fabric.