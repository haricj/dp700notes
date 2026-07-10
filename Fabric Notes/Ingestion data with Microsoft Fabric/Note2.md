# Orchestrate Processes and Data Movement with Microsoft Fabric

> [!NOTE]
> **Module:** Orchestrate Processes and Data Movement with Microsoft Fabric  
> **Duration:** 1 hr 22 min  
> **Difficulty:** Beginner  
> **Target Roles:** Data Analyst, Data Engineer

---

# Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [What is a Pipeline?](#what-is-a-pipeline)
- [Pipeline Architecture](#pipeline-architecture)
- [Core Pipeline Concepts](#core-pipeline-concepts)
- [Pipeline Activities](#pipeline-activities)
- [Pipeline Parameters](#pipeline-parameters)
- [Pipeline Runs](#pipeline-runs)
- [Copy Data Activity](#copy-data-activity)
- [When to Use Copy Data](#when-to-use-copy-data)
- [Pipeline Templates](#pipeline-templates)
- [Run and Monitor Pipelines](#run-and-monitor-pipelines)
- [Pipeline Workflow Example](#pipeline-workflow-example)
- [Dataflow vs Copy Data vs Pipeline](#dataflow-vs-copy-data-vs-pipeline)
- [Best Practices](#best-practices)
- [Exam Tips (DP-700)](#exam-tips-dp-700)
- [Summary](#summary)

---

# Overview

A **Pipeline** in Microsoft Fabric is a workflow orchestration service used to automate **data movement**, **data transformation**, and **processing tasks**.

Pipelines execute activities in a defined sequence and support:

- ETL processes
- ELT processes
- Automation
- Scheduling
- Control flow logic
- Integration with Dataflows, Notebooks, SQL, and Lakehouses

If you've worked with **Azure Data Factory (ADF)**, Microsoft Fabric Pipelines provide a very similar experience and architecture.

---

# Learning Objectives

After completing this module, you should be able to:

- Understand Pipeline capabilities
- Use the Copy Data activity
- Create pipelines from templates
- Schedule pipeline execution
- Monitor pipeline runs

---

# What is a Pipeline?

A pipeline is a collection of connected activities that execute in a specific order.

Each activity performs a task such as:

- Copy data
- Transform data
- Execute SQL
- Run Spark notebooks
- Delete existing data
- Trigger another process

Pipelines automate repetitive workflows with little or no coding.

---

# Pipeline Architecture

```mermaid
flowchart LR

A[Source Systems]
B[Pipeline]
C[Copy Data]
D[Dataflow Gen2]
E[Notebook]
F[Stored Procedure]
G[Lakehouse]
H[Warehouse]
I[SQL Database]
J[Power BI]

A --> B

B --> C
B --> D
B --> E
B --> F

C --> G
D --> G
E --> G
F --> G

G --> H
G --> I

H --> J
I --> J
```

---

# Core Pipeline Concepts

## Activities

Activities are the building blocks of a pipeline.

Each activity performs a specific task.

Activities can execute:

- Sequentially
- Conditionally
- In loops
- In parallel (depending on configuration)

Each activity returns one of the following outcomes:

- Success
- Failure
- Completion

These outcomes determine the next activity.

---

# Pipeline Activities

Microsoft Fabric supports two major categories.

## 1. Data Transformation Activities

These activities move or process data.

Examples:

| Activity | Purpose |
|----------|----------|
| Copy Data | Copy data between systems |
| Dataflow Gen2 | Transform data using Power Query |
| Notebook | Execute Spark notebooks |
| Stored Procedure | Execute SQL procedures |
| Delete Data | Remove existing data |
| Script | Execute SQL scripts |

---

## 2. Control Flow Activities

These activities control execution logic.

Examples:

| Activity | Purpose |
|----------|----------|
| If Condition | Branch execution |
| Switch | Multiple branching |
| ForEach | Loop through items |
| Until | Repeat until condition met |
| Wait | Pause execution |
| Set Variable | Store values |
| Append Variable | Update variable |
| Execute Pipeline | Call another pipeline |

---

# Pipeline Parameters

Parameters make pipelines reusable.

Instead of hardcoding values, you can provide them when the pipeline starts.

Example:

```text
Pipeline

Folder Name = Sales_2026

↓

Copy Data

↓

Save into:

Lakehouse/Sales_2026/
```

Benefits:

- Flexible
- Reusable
- Easier maintenance
- Less duplication

---

# Pipeline Runs

Every execution creates a **Pipeline Run**.

Each run has:

- Run ID
- Start Time
- End Time
- Duration
- Status
- Parameters used

Pipeline runs can be started:

- Manually
- On a schedule
- Through triggers

---

# Copy Data Activity

The **Copy Data Activity** is the most frequently used pipeline activity.

Purpose:

Copy data directly from a source to a destination.

```text
Source

↓

Copy Data

↓

Destination
```

No transformations occur during the copy.

---

## Supported Sources

Examples include:

- SQL Server
- Azure SQL
- Oracle
- CSV
- Excel
- SharePoint
- Lakehouse
- Warehouse
- SQL Database
- Azure Storage

---

## Supported Destinations

Inside OneLake:

- Lakehouse
- Warehouse
- SQL Database

External destinations are also supported.

---

# Copy Data Configuration

The graphical wizard allows you to configure:

1. Source
2. Destination
3. Authentication
4. Mapping
5. Settings

No coding required.

---

# Copy Data Activity Settings

Once created, settings can be modified from the pipeline canvas.

Examples:

- Source
- Destination
- Column Mapping
- Fault Tolerance
- Retry Policy
- Performance Settings

---

# When to Use Copy Data

Use Copy Data when:

- Moving data without changes
- Importing raw files
- Creating staging datasets
- Copying between supported systems

Avoid Copy Data when:

- Data requires cleaning
- Multiple sources need merging
- Business rules must be applied

Instead, use **Dataflow Gen2**.

---

# Example Pipeline

```mermaid
flowchart LR

A[Delete Existing File]

--> B[Copy Data]

--> C[Notebook]

--> D[Lakehouse Table]
```

Workflow:

1. Delete old file
2. Copy latest file
3. Execute Spark notebook
4. Load cleaned data

---

# Pipeline Templates

Fabric provides ready-made pipeline templates.

Templates accelerate development.

Examples include:

- Copy Data
- Data Migration
- Incremental Load
- Lakehouse Ingestion
- SQL Import

Templates can be customized after creation.

---

# Benefits of Templates

- Faster development
- Best practice implementation
- Less manual configuration
- Easier learning

---

# Run and Monitor Pipelines

Before execution:

Use **Validate**

Purpose:

- Check configuration
- Detect missing settings
- Validate dependencies

---

## Running Pipelines

Pipelines can run:

- Interactively
- On a schedule
- Through triggers

---

## Monitoring

Fabric stores execution history.

Run history includes:

| Information | Description |
|-------------|-------------|
| Run ID | Unique execution identifier |
| Status | Success / Failed / Running |
| Duration | Execution time |
| Trigger | Manual or Scheduled |
| Activity Results | Details for every activity |

Useful for:

- Troubleshooting
- Performance monitoring
- Auditing

---

# Pipeline Lifecycle

```mermaid
flowchart LR

A[Design Pipeline]

--> B[Validate]

--> C[Run]

--> D[Monitor]

--> E[Success or Failure]

--> F[Review Run History]
```

---

# Dataflow vs Copy Data vs Pipeline

| Feature | Copy Data | Dataflow Gen2 | Pipeline |
|----------|-----------|---------------|----------|
| Copy Data | Yes | Yes | Yes |
| Transform Data | No | Yes | Via Activities |
| Power Query | No | Yes | Uses Dataflow |
| Scheduling | No | Yes | Yes |
| Automation | Limited | Moderate | Full |
| Workflow Control | No | No | Yes |
| Best Use | Raw data movement | Data preparation | Orchestration |

---

# Best Practices

> [!TIP]
> Keep pipelines focused on orchestration, not heavy transformations.

Recommended practices:

- Validate before every run.
- Use parameters instead of hardcoded values.
- Reuse templates whenever possible.
- Separate ingestion from transformation.
- Use Copy Data for raw ingestion.
- Use Dataflow Gen2 for transformations.
- Monitor pipeline history regularly.
- Use meaningful activity names.

---

# Exam Tips (DP-700)

> [!IMPORTANT]
> These concepts are commonly tested.

### Remember

| Concept | Key Point |
|----------|-----------|
| Pipeline | Orchestrates workflows |
| Activity | Executes a task |
| Copy Data | Copies data without transformations |
| Dataflow Gen2 | Performs transformations |
| Parameters | Increase reusability |
| Run History | Monitors executions |
| Validate | Checks pipeline before execution |
| Templates | Prebuilt pipeline designs |

---

## Frequently Tested

- Copy Data vs Dataflow Gen2
- Pipeline activities
- Control flow
- Parameters
- Scheduling
- Validation
- Run history
- Templates

---

# Summary

Microsoft Fabric Pipelines provide a powerful orchestration engine for automating data workflows.

Key takeaways:

- Pipelines automate ETL and ELT processes.
- Activities define each processing step.
- Copy Data efficiently moves raw data.
- Dataflow Gen2 handles data transformation.
- Parameters improve flexibility and reuse.
- Templates accelerate development.
- Validation ensures configuration correctness.
- Run history supports monitoring and troubleshooting.
- Pipelines integrate seamlessly with Lakehouses, Warehouses, SQL Databases, Notebooks, and Power BI.