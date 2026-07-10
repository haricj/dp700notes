# Create Real-Time Dashboards with Microsoft Fabric

> **Module Duration:** 1 Hour 13 Minutes  
> **Level:** Beginner  
> **Roles:** Business Analyst, Data Analyst, Data Engineer

---

# Overview

**Real-Time Dashboards** in Microsoft Fabric provide interactive dashboards that automatically refresh as new streaming data arrives.

Unlike traditional reports that display historical snapshots, Real-Time Dashboards continuously display current business conditions.

They are commonly built on **KQL Databases** within an **Eventhouse**.

---

# Learning Objectives

After completing this module, you should be able to:

- Create a Real-Time Dashboard.
- Connect dashboards to KQL Databases.
- Create dashboard tiles.
- Build visualizations from KQL queries.
- Organize dashboards using pages.
- Filter dashboards using parameters.
- Configure auto refresh.
- Optimize dashboards using Base Queries.

---

# What is a Real-Time Dashboard?

A Real-Time Dashboard is an interactive dashboard that visualizes streaming data from a KQL Database.

As new events arrive, dashboard visuals automatically refresh.

```text
Streaming Data
       │
       ▼
KQL Database
       │
       ▼
Real-Time Dashboard
       │
       ▼
Live Visualization
```

---

# Why Use Real-Time Dashboards?

Benefits include:

- Live monitoring
- Automatic refresh
- Interactive exploration
- Low-latency analytics
- Multiple visualizations
- Operational decision making

---

# Dashboard Architecture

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
Real-Time Dashboard
        │
        ▼
Dashboard Tiles
```

---

# Create a Real-Time Dashboard

Requirements:

- Eventhouse
- KQL Database
- Query permissions

Steps:

1. Create Dashboard
2. Connect KQL Database
3. Add Tile
4. Write KQL Query
5. Choose Visualization
6. Publish Dashboard

---

# Dashboard Authorization

When connecting to a data source, choose how dashboard viewers access data.

---

## Pass-through Identity

Each user accesses data using **their own permissions**.

```text
User

↓

Own Security Permissions

↓

KQL Database
```

Best for:

- Secure environments
- Role-based access

---

## Dashboard Editor's Identity

Everyone accesses data using the **dashboard creator's permissions**.

```text
Viewer

↓

Dashboard Owner Permissions

↓

KQL Database
```

Best for:

- Shared operational dashboards
- Simplified access

---

# Dashboard Tiles

A dashboard is made up of one or more **Tiles**.

Each tile displays the result of a KQL query.

```text
Dashboard

├── Tile 1
├── Tile 2
├── Tile 3
└── Text Tile
```

---

# Tile Workflow

```text
KQL Query

↓

Query Result

↓

Visualization

↓

Dashboard Tile
```

---

# Writing a KQL Query

Example:

```kusto
bikes
| where ingestion_time() between (ago(30min) .. now())
| summarize latest_observation = arg_max(ingestion_time(), *) by Neighbourhood
| project Neighbourhood, latest_observation, No_Bikes, No_Empty_Docks
| order by Neighbourhood asc
```

This query:

- Retrieves the latest bike information.
- Uses the last 30 minutes of data.
- Returns one record per neighborhood.

---

# Visualization Types

Initially, query results appear as a **table**.

You can convert them into:

- Table
- Bar Chart
- Column Chart
- Line Chart
- Pie Chart
- Map
- KPI
- Other supported visuals

```text
KQL Query

↓

Table

↓

Bar Chart
```

---

# Multiple Tiles

One dashboard can contain multiple tiles.

Example:

```text
Dashboard

├── Bike Availability
├── Empty Docks
├── Map
├── Daily Usage
└── KPI
```

You can also add:

- Text Tiles
- Titles
- Descriptions

---

# Organize Dashboards

Large dashboards can be divided into multiple pages.

Example:

```text
Dashboard

├── Overview
├── Sales
├── Operations
└── Performance
```

Benefits:

- Easier navigation
- Better organization
- Improved readability

---

# Dashboard Parameters

Parameters allow users to filter dashboard data interactively.

Examples:

- Region
- Date
- Product
- Customer
- City

---

# Parameter Example

Parameter:

```text
_selected_neighbourhoods
```

KQL:

```kusto
bikes
| where ingestion_time() between (ago(30min) .. now())
and (isempty(_selected_neighbourhoods)
or Neighbourhood in (_selected_neighbourhoods))
| summarize latest_observation = arg_max(ingestion_time(), *) by Neighbourhood
```

If no neighborhood is selected:

→ Show all neighborhoods.

If selected:

→ Show only selected neighborhoods.

---

# Parameter Types

Parameters can be based on:

- Text values
- Query results

Multiple parameters can exist within one dashboard.

---

# Auto Refresh

Real-Time Dashboards automatically refresh data.

Editors define:

- Default refresh interval
- Minimum refresh interval

Viewers may adjust the refresh rate within allowed limits.

```text
Streaming Data

↓

Dashboard

↓

Auto Refresh

↓

Latest Information
```

---

# Dashboard Management

Large dashboards often reuse similar KQL queries.

Instead of duplicating queries:

Use **Base Queries**.

---

# Base Queries

A Base Query contains common query logic shared across multiple tiles.

Benefits:

- Reusable
- Easier maintenance
- Faster development
- Consistent logic

---

# Base Query Example

Variable:

```text
_base_bike_data
```

Query:

```kusto
bikes
| where ingestion_time() between (ago(30min) .. now())
| summarize latest_observation = arg_max(ingestion_time(), *) by Neighbourhood
```

---

# Using Base Queries

Other tiles reference the Base Query.

```kusto
_base_bike_data
| project Neighbourhood,
latest_observation,
No_Bikes,
No_Empty_Docks
| order by Neighbourhood asc
```

Instead of repeating the original query, every tile simply references:

```text
_base_bike_data
```

---

# Dashboard Architecture Example

```text
Streaming Data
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
Base Query
        │
 ├──────────────┐
 ▼              ▼
Tile 1      Tile 2
        │
        ▼
Real-Time Dashboard
```

---

# Best Practices

- Connect dashboards directly to KQL Databases.
- Use Pass-through Identity for secure access.
- Use Dashboard Editor's Identity for shared operational dashboards.
- Create multiple pages for large dashboards.
- Use Parameters instead of multiple dashboard copies.
- Configure Auto Refresh appropriately.
- Reuse logic with Base Queries.
- Keep tile queries simple and focused.
- Use appropriate visualization types for each metric.

---

# DP-700 Exam Tips

- **Real-Time Dashboards** visualize streaming data.
- Dashboards connect directly to **KQL Databases**.
- Dashboards consist of one or more **Tiles**.
- Every tile is based on a **KQL Query**.
- Default visualization is a **Table**.
- Visuals can be changed to charts, maps, KPIs, and more.
- **Pass-through Identity** uses each viewer's permissions.
- **Dashboard Editor's Identity** uses the creator's permissions.
- **Pages** organize dashboard content.
- **Parameters** enable interactive filtering.
- Parameter variables begin with an **underscore (_)**.
- **Auto Refresh** keeps dashboards current.
- **Base Queries** eliminate duplicate KQL logic across tiles.

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Real-Time Dashboard | Live dashboard for streaming data |
| Tile | Individual dashboard visualization |
| KQL Query | Retrieves dashboard data |
| Pass-through Identity | Viewer uses own permissions |
| Dashboard Editor's Identity | Viewer uses creator's permissions |
| Page | Organize dashboard content |
| Parameter | Interactive dashboard filter |
| Auto Refresh | Automatic dashboard updates |
| Base Query | Shared KQL logic across tiles |
| KQL Database | Dashboard data source |
| Eventhouse | Container for KQL Databases |

---

# Module Summary

In this module, you learned how to:

- Create Real-Time Dashboards in Microsoft Fabric.
- Connect dashboards to KQL Databases in Eventhouses.
- Build dashboard tiles using KQL queries.
- Convert query results into interactive visualizations.
- Organize dashboards using multiple pages.
- Filter dashboard data with parameters.
- Configure automatic dashboard refresh.
- Optimize dashboard maintenance using Base Queries.
- Build scalable real-time operational dashboards for live business monitoring.