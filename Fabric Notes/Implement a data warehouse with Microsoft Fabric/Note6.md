
# Monitor a Microsoft Fabric Data Warehouse

> **Module:** Monitor a Microsoft Fabric Data Warehouse  
> **Duration:** 52 Minutes  
> **Level:** Intermediate  
> **Roles:** Data Analyst, Database Administrator

---

# Module Overview

Monitoring is essential for keeping a Microsoft Fabric Data Warehouse healthy, performant, and cost-effective.

Monitoring helps you:

- Track Capacity Unit (CU) consumption
- Identify expensive queries
- Detect long-running sessions
- Troubleshoot performance issues
- Optimize warehouse costs
- Monitor user activity

---

# Learning Objectives

After completing this module, you'll be able to:

- Monitor Capacity Unit (CU) usage
- Use Microsoft Fabric Capacity Metrics App
- Monitor live warehouse activity using Dynamic Management Views (DMVs)
- Analyze historical queries using Query Insights
- Detect performance bottlenecks

---

# Why Monitor a Warehouse?

A warehouse is a business-critical system.

Without monitoring you cannot:

- Understand resource usage
- Detect slow queries
- Identify heavy users
- Control costs
- Improve performance

---

# Monitoring Architecture

```
Users

      ↓

Warehouse

      ↓

Queries

      ↓

Monitoring Tools

      ↓

• Capacity Metrics

• DMVs

• Query Insights
```

---

# Three Monitoring Components

Microsoft Fabric provides three major monitoring tools.

| Tool | Purpose |
|--------|----------|
| Capacity Metrics App | Monitor Capacity Units (CU) |
| Dynamic Management Views (DMVs) | Monitor live activity |
| Query Insights | Analyze historical queries |

---

# Capacity Units (CU)

Fabric licensing is based on

**Capacity Units (CU)**

Every operation consumes CUs.

Examples

- SQL Queries
- INSERT
- UPDATE
- DELETE
- COPY
- OneLake Reads
- OneLake Writes

Higher workload

↓

Higher CU usage

↓

Higher cost

---

# Capacity Monitoring

Monitor

- CU Consumption
- Warehouse Workload
- Resource Utilization
- Throttling

Goal

Optimize performance while minimizing cost.

---

# Microsoft Fabric Capacity Metrics App

Primary tool for monitoring capacity usage.

Provides

- CU utilization
- Capacity trends
- Workload distribution
- Resource consumption

---

# Capacity Metrics Workflow

```
Warehouse Activity

↓

Consumes CU

↓

Capacity Metrics App

↓

Reports Usage

↓

Optimize Capacity
```

---

# Capacity Metrics Shows

- Capacity usage
- Peak usage
- Historical trends
- Resource utilization
- Throttling events

---

# Throttling

Occurs when workload exceeds available capacity.

```
Requested Work

>

Available CU
```

Result

- Slower queries
- Delays
- Performance degradation

---

# Why Monitor CU?

Benefits

- Reduce costs
- Right-size capacity
- Identify expensive workloads
- Plan future capacity

---

# Dynamic Management Views (DMVs)

DMVs monitor **current live activity**.

Unlike Query Insights

↓

DMVs show **right now**.

---

# Main DMVs

Fabric provides three primary DMVs.

---

## sys.dm_exec_connections

Shows

Current database connections.

Includes

- Client IP
- Connection details
- Session mapping

---

## sys.dm_exec_sessions

Shows

Authenticated user sessions.

Includes

- Login
- Session ID
- User information

---

## sys.dm_exec_requests

Shows

Currently running SQL requests.

Includes

- SQL command
- Start time
- Execution duration
- Status

---

# DMV Relationship

```
Connections

      ↓

Sessions

      ↓

Requests
```

Connections

↓

Who connected

Sessions

↓

Authenticated users

Requests

↓

Current SQL execution

---

# Common DMV Query

```sql
SELECT
sessions.session_id,
sessions.login_name,
requests.command
```

Purpose

Identify active users.

---

# Monitoring Running Queries

Common filter

```sql
WHERE status='running'
```

Returns

Only active queries.

---

# Long Running Queries

Sort by

```sql
total_elapsed_time
```

Example

```sql
ORDER BY total_elapsed_time DESC
```

Helps identify

- Slow queries
- Blocking operations
- Expensive workloads

---

# Information Available

DMVs return

- Session ID
- Login Name
- Client IP
- SQL Command
- Start Time
- Execution Time

---

# Typical Use Cases

- Who is connected?
- What query is running?
- Which query is slow?
- Which user is consuming resources?

---

# Query Insights

DMVs show current activity.

Query Insights shows

Historical activity.

---

# Query Insights Architecture

```
Executed Query

↓

History Stored

↓

Query Insights Views

↓

Performance Analysis
```

---

# Query Insights Views

Fabric provides three main views.

| View | Purpose |
|--------|----------|
| exec_requests_history | Query history |
| long_running_queries | Slow queries |
| frequently_run_queries | Most executed queries |

---

# exec_requests_history

Stores

Completed SQL queries.

Useful for

- Audit
- History
- Recent execution

Example

```sql
SELECT
start_time,
login_name,
command
```

---

# Recent Queries

Example

```sql
WHERE start_time >=
DATEADD(MINUTE,-60,GETUTCDATE())
```

Shows

Last 60 minutes.

---

# long_running_queries

Shows

Slow SQL statements.

Includes

- Median runtime
- Number of executions
- Last execution

Useful for

Performance tuning.

---

# Example Output

Returns

- SQL command
- Median elapsed time
- Number of runs
- Last execution

---

# frequently_run_queries

Shows

Most commonly executed SQL.

Includes

- Successful runs
- Failed runs
- Total executions

Useful for

Finding

- Popular reports
- Frequently used dashboards
- Common workloads

---

# Query Insights Delay

Query Insights is

NOT real-time.

Delay

Up to

**15 minutes**

---

# Query Parameterization

Query Insights groups similar SQL.

Example

These are treated as the same query.

```sql
WHERE OrderDate >
'2023-01-01'
```

and

```sql
WHERE OrderDate >
'2024-01-01'
```

Only parameter values changed.

---

# Monitoring Comparison

| Feature | DMVs | Query Insights |
|----------|------|----------------|
| Live | Yes | No |
| Historical | No | Yes |
| Active Queries | Yes | No |
| Query Trends | No | Yes |
| Performance Analysis | Limited | Excellent |

---

# Typical Monitoring Process

```
Capacity Metrics

↓

High CU Usage?

↓

Check DMVs

↓

Identify Running Queries

↓

Check Query Insights

↓

Optimize SQL
```

---

# Cost Optimization

Monitor

- Expensive queries
- High CU usage
- Repeated workloads

Optimize

- SQL
- Indexing strategy
- Data model
- Capacity size

---

# Performance Troubleshooting

Symptoms

- Slow reports
- Timeout
- Long execution
- High costs

Use

1. Capacity Metrics
2. DMVs
3. Query Insights

---

# Best Practices

✅ Monitor Capacity Units regularly

✅ Watch for throttling

✅ Review long-running queries

✅ Analyze frequently executed SQL

✅ Optimize expensive reports

✅ Monitor warehouse activity

✅ Investigate failed queries

✅ Track historical performance

---

# Monitoring Flow

```
Capacity Metrics

↓

Resource Usage

↓

DMVs

↓

Live Sessions

↓

Query Insights

↓

Historical Trends

↓

Optimization
```

---

# Exam Scenario

User reports

> Dashboard is slow.

Recommended process

```
Capacity Metrics

↓

DMVs

↓

Query Insights

↓

Optimize Query
```

---

# DP-700 Exam Tips

- Fabric licensing uses **Capacity Units (CU)**.
- Every warehouse operation consumes CUs.
- Use the **Microsoft Fabric Capacity Metrics App** to monitor CU usage.
- Throttling occurs when workload exceeds purchased capacity.
- **DMVs monitor live activity**.
- Main DMVs:
  - `sys.dm_exec_connections`
  - `sys.dm_exec_sessions`
  - `sys.dm_exec_requests`
- Use `status='running'` to view active requests.
- Sort by `total_elapsed_time` to identify long-running queries.
- **Query Insights monitors historical activity**.
- Query Insights views:
  - `queryinsights.exec_requests_history`
  - `queryinsights.long_running_queries`
  - `queryinsights.frequently_run_queries`
- Query Insights data can take **up to 15 minutes** to appear.
- Similar SQL statements with different parameter values are automatically grouped together.
- Use **Capacity Metrics** for cost monitoring.
- Use **DMVs** for live troubleshooting.
- Use **Query Insights** for performance tuning.

---

# Quick Revision

| Tool | Purpose |
|------|----------|
| Capacity Metrics App | Monitor Capacity Units |
| CU | Capacity Units |
| Throttling | Capacity exceeded |
| DMVs | Live monitoring |
| exec_connections | Database connections |
| exec_sessions | User sessions |
| exec_requests | Running SQL |
| Query Insights | Historical monitoring |
| exec_requests_history | Query history |
| long_running_queries | Slow queries |
| frequently_run_queries | Popular queries |
| total_elapsed_time | Query duration |
| status='running' | Active queries |
| DATEADD() | Recent history filter |

---

# Module Summary

In this module, you learned how to:

- Monitor Capacity Unit (CU) usage using the Microsoft Fabric Capacity Metrics App.
- Detect capacity bottlenecks and throttling events.
- Monitor live warehouse activity through Dynamic Management Views (DMVs).
- Use `sys.dm_exec_connections`, `sys.dm_exec_sessions`, and `sys.dm_exec_requests` to analyze current sessions and running queries.
- Analyze historical SQL activity using Query Insights views.
- Identify frequently executed and long-running queries to improve warehouse performance and optimize costs.
