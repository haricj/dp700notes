# Use Activator in Microsoft Fabric

> **Module Duration:** ~1 Hour  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Overview

**Activator** is Microsoft Fabric's **event detection engine** within **Real-Time Intelligence (RTI)**.

It continuously monitors streaming data, evaluates rules, and automatically triggers actions when predefined conditions are met.

Instead of manually monitoring dashboards, Activator reacts automatically to events.

---

# Learning Objectives

After completing this module, you should be able to:

- Configure Activator with streaming data.
- Create Business Objects.
- Define Object Properties.
- Create Rules to monitor data.
- Configure automated Actions.

---

# What is Activator?

Activator continuously monitors streaming data and performs actions whenever specific conditions occur.

Example:

```text
Temperature > 70°C

↓

Activator

↓

Send Email
```

---

# Why Use Activator?

Benefits include:

- Automatic monitoring
- Real-time alerts
- Event-driven automation
- Reduced manual work
- Immediate response
- Workflow integration

---

# Activator Architecture

```text
Streaming Data
        │
        ▼
 Eventstream
        │
        ▼
 Activator
        │
        ▼
Evaluate Rules
        │
Condition Met?
        │
       Yes
        │
        ▼
Execute Action
```

---

# Real-World Use Cases

Activator can automate responses for:

- Equipment overheating
- Package delivery delays
- Inventory shortages
- Fraud detection
- Website failures
- Customer account alerts
- Healthcare monitoring
- Supply chain management

---

# Activator Workflow

```text
Streaming Event
        │
        ▼
Business Object
        │
        ▼
Rule Evaluation
        │
Condition Met?
        │
       Yes
        │
        ▼
Action
```

---

# Business Objects

A **Business Object** represents a real-world entity you want to monitor.

Examples:

- Package
- Sensor
- Customer
- Sales Order
- Delivery Vehicle
- Machine

Example:

```text
Package001

Package002

Package003
```

Each object is monitored independently.

---

# Properties

Properties are the attributes of a Business Object.

Example:

Package

Properties:

- Temperature
- City
- Delivery Status
- Hours in Transit

```text
Package001

Temperature = 4°C

City = Kuala Lumpur

Hours = 12
```

---

# Events

Events are incoming records from streaming data.

Each event updates the properties of its Business Object.

Example:

```text
Package001

Temperature = 5°C

↓

New Event

↓

Temperature = 8°C
```

Activator always monitors the latest property values.

---

# Configure Activator

Typical setup:

1. Create Eventstream.
2. Add Activator as a Destination.
3. Create Business Object.
4. Select Object Identifier.
5. Select Properties.
6. Create Rules.
7. Configure Actions.

---

# Creating Business Objects

Example Eventstream fields:

```text
PackageID

Temperature

City

DeliveryState

HoursInTransit
```

Configuration:

| Field | Purpose |
|---------|----------|
| PackageID | Object Identifier |
| Temperature | Property |
| HoursInTransit | Property |
| DeliveryState | Property |

---

# Unique Identifier

Each Business Object requires a unique identifier.

Examples:

- PackageID
- DeviceID
- CustomerID
- OrderID

Activator automatically creates new objects when new identifiers appear.

---

# Alternative Alert Sources

Activator can also create alerts from:

- Real-Time Dashboards
- KQL Querysets
- Fabric Workspace Events
- OneLake Events

The same Activator engine evaluates all alert conditions.

---

# Rules

Rules define:

- What to monitor
- When to trigger
- Which objects to evaluate
- What action to perform

```text
Object

↓

Rule

↓

Condition

↓

Action
```

---

# Rule Components

A rule consists of:

- Monitor
- Condition
- Property Filter
- Action

---

# Monitor

The **Monitor** section specifies which property Activator evaluates.

Example:

```text
Temperature
```

Activator watches this value continuously.

---

# Summarization

Instead of monitoring every single event, Activator can summarize data.

Available options:

- Average
- Minimum
- Maximum
- Count
- Total

Example:

```text
Temperature

↓

Average

↓

10 Minutes
```

---

# Window Size

Defines how much historical data is analyzed.

Example:

```text
Last 10 Minutes
```

---

# Step Size

Defines how frequently Activator recalculates.

Example:

```text
Every 5 Minutes
```

---

# Condition

The **Condition** defines when the rule is triggered.

Examples:

```text
Temperature > 68°F
```

```text
HoursInTransit > 48
```

---

# Condition Types

Supported conditions include:

### Threshold

```text
Temperature > 68°F
```

---

### Change Detection

Detects significant increases or decreases.

Example:

```text
Temperature Increased
```

---

### Range Monitoring

Detect when values enter or leave a range.

Example:

```text
Temperature

2°C–8°C
```

---

### Missing Data

Detects when no new events arrive.

Example:

```text
No Data

30 Minutes
```

Useful for sensor failures.

---

# Occurrence Behavior

Rules can trigger:

## Every Time

Action executes whenever the condition becomes true.

```text
Condition

↓

Alert

↓

Alert

↓

Alert
```

---

## Persistent Condition

Trigger only if the condition remains true for a specified period.

Example:

```text
Temperature > 68°F

15 Minutes

↓

Alert
```

---

# Property Filter

Filters determine which Business Objects are evaluated.

Examples:

Only monitor:

```text
ColdChainType = Medicine
```

```text
City = Seattle
```

```text
Temperature > 68°F
```

Up to three filters can be combined.

---

# Actions

Actions define what Activator does when a rule is triggered.

```text
Rule

↓

Condition True

↓

Execute Action
```

---

# Email Action

Sends detailed email notifications.

Best for:

- Reports
- Management
- Non-urgent alerts

Example:

```text
Temperature Alert

↓

Email
```

---

# Microsoft Teams Action

Sends Teams notifications.

Best for:

- Immediate collaboration
- Operations teams
- Incident response

---

# Power Automate Action

Triggers Power Automate workflows.

Examples:

- Create Ticket
- Update CRM
- Send SMS
- Update SharePoint
- Start Approval Process

---

# Fabric Item Action

Runs Fabric workloads automatically.

Supported items include:

- Data Pipelines
- Notebooks

Example:

```text
Temperature Alert

↓

Run Notebook
```

---

# Complete Activator Workflow

```text
Streaming Event
        │
        ▼
Eventstream
        │
        ▼
Activator
        │
        ▼
Business Object
        │
        ▼
Rule Evaluation
        │
Condition Met?
        │
       Yes
        │
 ┌──────┼───────────┬────────────┐
 ▼      ▼           ▼            ▼
Email Teams Power Automate Notebook
```

---

# Best Practices

- Use meaningful Business Objects.
- Choose a stable unique identifier.
- Monitor only important properties.
- Use summarization to reduce noisy alerts.
- Configure appropriate window sizes.
- Use filters to minimize false positives.
- Trigger Teams for urgent issues.
- Use Email for informational alerts.
- Use Power Automate for business workflows.
- Use Fabric Item Actions for additional analytics.

---

# DP-700 Exam Tips

- **Activator** is Fabric's event detection engine.
- Activator monitors streaming data continuously.
- Business Objects represent real-world entities.
- Properties are monitored attributes of Business Objects.
- Events update Business Object properties.
- Rules consist of:
  - Monitor
  - Condition
  - Property Filter
  - Action
- Summarization options include Average, Minimum, Maximum, Count, and Total.
- **Window Size** determines historical data analyzed.
- **Step Size** determines evaluation frequency.
- Condition types include Threshold, Change Detection, Range Monitoring, and Missing Data.
- Actions include:
  - Email
  - Microsoft Teams
  - Power Automate
  - Fabric Item (Pipeline/Notebook)

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Activator | Event detection and automation engine |
| Business Object | Real-world entity being monitored |
| Property | Attribute of a Business Object |
| Event | Incoming streaming record |
| Rule | Defines monitoring conditions |
| Monitor | Property being evaluated |
| Condition | Trigger criteria |
| Property Filter | Limits monitored objects |
| Window Size | Historical evaluation period |
| Step Size | Rule evaluation frequency |
| Email Action | Send email notifications |
| Teams Action | Send Teams alerts |
| Power Automate | Execute workflows |
| Fabric Item | Run Pipelines or Notebooks |

---

# Module Summary

In this module, you learned how to:

- Understand Microsoft Fabric Activator.
- Configure Activator using Eventstreams.
- Create Business Objects and Properties.
- Monitor streaming data with Rules.
- Configure summarization, window size, and step size.
- Filter monitored Business Objects.
- Trigger automated actions using Email, Microsoft Teams, Power Automate, and Fabric Pipelines or Notebooks.
- Build event-driven automation solutions using Microsoft Fabric Real-Time Intelligence.