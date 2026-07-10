
# Monitor Activities in Microsoft Fabric

> **Module:** Monitor Activities in Microsoft Fabric  
> **Duration:** 1 Hour 1 Minute  
> **Level:** Beginner  
> **Roles:** Data Engineer, Data Analyst

---

# Module Overview

Monitoring is essential for ensuring Microsoft Fabric workloads remain healthy, reliable, and performant.

Microsoft Fabric provides two major monitoring capabilities:

- Monitoring Hub
- Activator (via Real-Time Hub)

These tools help identify failures, investigate issues, notify users, and even automate responses.

---

# Learning Objectives

After completing this module, you'll be able to:

- Understand Microsoft Fabric monitoring concepts
- Use the Monitoring Hub
- Analyze activity history
- Configure monitoring baselines
- Use Activator to automate responses
- Understand Fabric Job Events

---

# Why Monitoring Matters

Without monitoring:

❌ Failed pipelines go unnoticed

❌ Reports contain stale data

❌ Data engineers discover issues too late

❌ Capacity is wasted

❌ Troubleshooting becomes difficult

Monitoring provides visibility into your entire Fabric environment.

---

# Typical Data Engineering Workflow

```
Data Source

↓

Dataflow Gen2

↓

Lakehouse

↓

Notebook

↓

Warehouse

↓

Semantic Model

↓

Power BI Report
```

If any component fails, downstream systems are affected.

---

# Example Scenario

A Dataflow Gen2 loads product data every morning.

```
Source Schema Changes

↓

Dataflow Fails

↓

Notebook Never Receives Data

↓

Warehouse Missing Data

↓

Power BI Report Incorrect

↓

Business Decisions Affected
```

Monitoring detects this immediately.

---

# What Can Be Monitored?

Microsoft Fabric can monitor:

- Data Pipelines
- Dataflow Gen2
- Spark Jobs
- Spark Notebooks
- Semantic Model Refreshes
- Eventstreams

---

# Data Pipelines

Monitor:

- Pipeline Status
- Activity Status
- Execution Duration
- Failures
- Dependencies

Remember:

A pipeline may succeed even if an optional activity fails.

Always inspect individual activities.

---

# Dataflow Gen2

Monitor:

- Start Time
- End Time
- Duration
- Table Load Errors
- Source Errors
- Type Conversion Errors

---

# Semantic Model Refresh

Monitor:

- Refresh Status
- Retry Count
- Duration
- Source Connectivity

Multiple retries may indicate future failures.

---

# Spark Jobs & Notebooks

Monitor:

- Spark Application
- Job Status
- Execution Time
- Resource Usage
- Spark Logs

Long execution may indicate:

- Data skew
- Poor transformations
- Large datasets

---

# Eventstreams

Unlike batch jobs:

Eventstreams run continuously.

Monitor:

- Throughput
- Latency
- Error Rate
- Streaming Health

---

# Establish a Monitoring Baseline

Before detecting problems, understand normal behavior.

---

# Baseline Best Practices

Monitor consistently:

- Duration
- Success Rate
- Failure Rate
- Capacity Usage

---

# Define Normal Behavior

Example

```
Pipeline A

Normally

4 minutes

↓

Today

18 minutes

↓

Investigate
```

---

# Configure Notifications

Don't rely on manual monitoring.

Configure alerts for:

- Failures
- Delays
- Critical jobs

---

# Investigate Anomalies

Examples:

- Longer duration
- Increased retries
- Unexpected failures
- Capacity spikes

Even successful runs can indicate problems.

---

# Review Baselines

As data grows:

Normal execution time changes.

Review monitoring baselines periodically.

---

# Microsoft Fabric Monitoring Hub

Monitoring Hub is a centralized dashboard.

Instead of checking every item individually:

```
Pipeline

Notebook

Dataflow

Semantic Model

↓

Monitoring Hub
```

---

# Open Monitoring Hub

Fabric Portal

↓

Left Navigation

↓

Monitor

---

# Monitoring Hub Displays

Each activity includes:

- Activity Name
- Status
- Item Type
- Start Time
- End Time
- Duration
- Metadata

---

# Activity Status

Four major statuses

| Status | Meaning |
|----------|----------|
| Succeeded | Completed successfully |
| Failed | Error occurred |
| In Progress | Currently running |
| Cancelled | Stopped before completion |

---

# Status Interpretation

Succeeded

Expected

---

Failed

Investigate immediately.

---

In Progress

Check duration.

May indicate:

- Large workload
- Resource contention
- Stuck execution

---

Cancelled

Determine whether:

- Manual cancellation
- Timeout
- Capacity limitation

---

# View Activity Details

Select

```
(i)

View Details
```

Displays:

- Start Time
- End Time
- Duration
- Error Messages
- Error Codes
- Metadata

---

# Activity Metadata Examples

Depending on workload:

- Rows Processed
- Spark Application ID
- Refresh Attempts
- Pipeline Metadata

---

# Historical Runs

Fabric stores

30 days

of activity history.

---

# Open Historical Runs

```
...

↓

Historical Runs
```

---

# Historical Analysis

Useful questions:

When did failures begin?

Has runtime increased?

Are retries becoming common?

---

# Example

```
Pipeline Duration

Week 1

4 min

Week 2

5 min

Week 3

9 min

Week 4

17 min

↓

Performance Issue
```

---

# Filter Monitoring Hub

Filters include:

Status

- Failed
- Succeeded
- Running

Item Type

- Pipeline
- Notebook
- Dataflow
- Semantic Model

---

# Customize Columns

Additional columns include:

- Submitted By
- Workspace
- Duration
- End Time
- Refresh Type

---

# Refresh Types

Examples

- Scheduled
- Manual
- Pipeline Triggered

---

# Schedule Failure Notifications

Monitoring Hub allows centralized email notifications.

Requirements:

Contributor role or higher.

---

# Configure Notifications

```
Monitoring Hub

↓

Schedule Failures

↓

Configure Notification

↓

Recipients
```

---

# Workspace Monitoring

Monitoring Hub shows recent activity.

Workspace Monitoring stores diagnostic data.

---

# Workspace Monitoring Features

Creates:

Eventhouse Database

Automatically stores:

- Logs
- Metrics
- Diagnostic Events

---

# Benefits

Query logs using:

- SQL
- KQL

Build:

- Custom dashboards
- Long-term trend analysis
- Failure correlation

---

# Workspace Monitoring Characteristics

Retention:

30 Days

Accessible by:

Contributor+

---

# Activator

Monitoring Hub tells you

"What happened"

Activator performs

"What should happen next"

---

# Activator Purpose

Automatically respond to events.

Examples

- Send Email
- Send Teams Message
- Run Pipeline
- Execute Notebook

---

# Activator Architecture

```
Fabric Event

↓

Real-Time Hub

↓

Activator Rule

↓

Action
```

---

# Fabric Job Events

Fabric generates events whenever jobs execute.

Common events

| Event | Description |
|---------|-------------|
| Job Created | Job started |
| Job Failed | Execution failed |
| Job Succeeded | Completed successfully |
| Job Status Changed | Status updated |

---

# Real-Time Hub

Activator receives events through:

Real-Time Hub

---

# Configure Activator

Steps

```
Real-Time

↓

Fabric Events

↓

Job Events

↓

Set Alert

↓

Choose Event

↓

Choose Action
```

---

# Event Types

Example

```
Microsoft.Fabric.JobEvents.ItemJobFailed
```

Triggers whenever an item fails.

---

# Conditions

Activator can respond:

Every matching event

OR

Specific conditions

Example

Only when

Workspace = Production

---

# Activator Actions

Three major actions

- Email
- Teams
- Run Fabric Activity

---

# Email

Sends:

- Failure details
- Monitoring Hub link
- Context

---

# Microsoft Teams

Posts to:

- User
- Chat
- Channel

Ideal for:

Operations Teams

---

# Run Fabric Activity

Can automatically execute:

- Pipeline
- Notebook
- Dataflow
- Spark Job
- Function

---

# Example

Pipeline Fails

↓

Cleanup Notebook

Runs Automatically

---

# Another Example

Pipeline Success

↓

Automatically Refresh

Semantic Model

---

# Activator Best Use Cases

Good:

- Workflow chaining
- Notifications
- Cleanup tasks
- Automation

Bad:

Automatically rerunning broken pipelines repeatedly.

Fix the root cause first.

---

# Schedule Failures vs Activator

| Scenario | Schedule Failures | Activator |
|-----------|------------------|-----------|
| Email notification | ✅ | ✅ |
| Teams notification | ❌ | ✅ |
| Success notification | ❌ | ✅ |
| Run notebook | ❌ | ✅ |
| Trigger pipeline | ❌ | ✅ |
| Central email management | ✅ | ❌ |

---

# When to Use Schedule Failures

Use when you need:

- Simple email alerts
- Central management
- Scheduled workload failures

---

# When to Use Activator

Use when you need:

- Automation
- Teams notifications
- Job chaining
- Cleanup actions
- Event-driven workflows

---

# Monitoring Best Practices

✅ Establish baselines

✅ Monitor critical workloads

✅ Configure notifications

✅ Review historical trends

✅ Investigate slow executions

✅ Analyze retries

✅ Use Activator for automation

✅ Don't ignore successful jobs with abnormal durations

---

# End-to-End Monitoring Architecture

```
Pipeline

↓

Monitoring Hub

↓

Failure

↓

Real-Time Hub

↓

Activator

↓

Teams Alert

↓

Engineer

↓

Fix Issue
```

---

# Automated Recovery Example

```
Pipeline

↓

Fails

↓

Job Failed Event

↓

Activator

↓

Run Cleanup Notebook

↓

Send Teams Alert

↓

Engineer Investigates
```

---

# Important Monitoring Metrics

| Metric | Why It Matters |
|---------|----------------|
| Status | Success or failure |
| Duration | Performance |
| Start Time | Scheduling |
| End Time | Completion |
| Retry Count | Stability |
| Error Code | Troubleshooting |
| Resource Usage | Capacity |
| Throughput | Streaming health |

---

# DP-700 Exam Tips

- Monitoring Hub is the **central monitoring interface** in Microsoft Fabric.
- Monitoring Hub retains **30 days** of historical activity.
- Workspace Monitoring stores diagnostics in an **Eventhouse**.
- Workspace Monitoring logs can be queried using **KQL** and **SQL**.
- Activator listens to **Fabric Job Events** through the **Real-Time Hub**.
- Activator can:
  - Send emails
  - Send Teams messages
  - Run Pipelines
  - Run Notebooks
  - Run Dataflows
- Schedule Failures is designed primarily for **email notifications**.
- Activator is used for **event-driven automation**.
- Establish monitoring baselines before determining abnormal behavior.

---

# Quick Revision

| Topic | Key Point |
|--------|-----------|
| Monitoring Hub | Central monitoring |
| Historical Runs | 30 days |
| Workspace Monitoring | Eventhouse logs |
| Activator | Event automation |
| Real-Time Hub | Receives job events |
| Job Failed | Common trigger |
| Email | Notification |
| Teams | Collaboration |
| Pipeline Trigger | Automation |
| Notebook | Automated remediation |

---

# Module Summary

In this module, you learned how Microsoft Fabric helps monitor and manage operational workloads using the Monitoring Hub, Workspace Monitoring, and Activator. You explored how to monitor pipelines, notebooks, dataflows, semantic model refreshes, and eventstreams, analyze historical execution trends, establish monitoring baselines, and configure notifications. Finally, you learned how Activator leverages Fabric Job Events through the Real-Time Hub to automate notifications and remediation actions, enabling proactive and event-driven operations within Microsoft Fabric.
