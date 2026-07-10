# Orchestrate Processes and Data Movement with Microsoft Fabric

> **Module Duration:** 1 Hour 22 Minutes  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Overview

Microsoft Fabric includes **Data Factory** capabilities that enable you to create **Data Pipelines** for orchestrating data movement, ingestion, and transformation.

A pipeline automates ETL (Extract, Transform, Load) processes by connecting multiple activities into a workflow.

If you have experience with **Azure Data Factory (ADF)**, Microsoft Fabric Pipelines use the same architecture and concepts.

---

# Learning Objectives

After completing this module, you should be able to:

- Describe pipeline capabilities.
- Understand pipeline activities.
- Use the **Copy Data** activity.
- Create reusable pipelines using **Parameters**.
- Use **Pipeline Templates**.
- Validate, run, schedule, and monitor pipelines.

---

# What is a Pipeline?

A **Pipeline** is an automated workflow that performs a sequence of data processing activities.

Typical tasks include:

- Copying data
- Transforming data
- Running Spark notebooks
- Executing SQL stored procedures
- Deleting existing files
- Scheduling ETL jobs

A pipeline orchestrates these activities from start to finish.

```text
Source
   ↓
Copy Data
   ↓
Transform
   ↓
Load
   ↓
Reporting
```

---

# ETL Process

Pipelines are commonly used for ETL.

## Extract

Read data from one or more sources.

↓

## Transform

Clean, merge, filter, or enrich data.

↓

## Load

Store data into a destination such as:

- Lakehouse
- Warehouse
- SQL Database

---

# Pipeline Canvas

Microsoft Fabric provides a graphical drag-and-drop interface for building pipelines.

No extensive coding is required.

Example:

```text
Start
   ↓
Delete Existing Data
   ↓
Copy Data
   ↓
Notebook
   ↓
Finish
```

---

# Core Pipeline Concepts

## Activities

Activities are the executable tasks inside a pipeline.

Activities are connected together to form a workflow.

The result of one activity determines what happens next.

Possible outcomes:

- Success
- Failure
- Completion

---

## Types of Activities

### 1. Data Transformation Activities

These activities move or process data.

Examples:

- Copy Data
- Dataflow Gen2
- Notebook
- Stored Procedure
- Delete Data

Destination examples include:

- Lakehouse
- Warehouse
- SQL Database
- OneLake

---

### 2. Control Flow Activities

These activities control pipeline execution.

Examples:

- If Condition
- Switch
- ForEach
- Until
- Wait
- Variables
- Parameters

Control Flow enables:

- Branching
- Looping
- Conditional execution
- Dynamic processing

---

# Pipeline Flow Example

```text
Copy Data
      │
Success
      ↓
Notebook

Failure
      ↓
Send Notification
```

---

# Parameters

Parameters make pipelines reusable.

Instead of hardcoding values, parameters allow values to be supplied during execution.

Example

Instead of:

```text
Folder = Sales2026
```

Use:

```text
Folder = @PipelineParameter
```

Run 1

```text
Sales_January
```

Run 2

```text
Sales_February
```

Same pipeline.

Different input.

## Benefits

- Reusable
- Flexible
- Dynamic
- Easy maintenance

---

# Pipeline Runs

Every execution creates a **Pipeline Run**.

Each run includes:

- Unique Run ID
- Start Time
- End Time
- Duration
- Status
- Parameters Used

Pipelines can be executed:

- Manually
- On a schedule

---

# Copy Data Activity

The **Copy Data** activity is the most commonly used pipeline activity.

Its purpose is to copy data from a supported source directly to a supported destination.

No transformations are performed.

Example:

```text
SQL Database
      ↓
Copy Data
      ↓
Lakehouse
```

---

# Copy Data Wizard

When adding a Copy Data activity, Fabric launches a graphical wizard.

The wizard helps configure:

- Source
- Destination
- Authentication
- File format
- Column mapping

Supported sources include:

- SQL Server
- Azure SQL
- Lakehouse
- Warehouse
- SQL Database
- CSV
- Excel
- OneLake
- Cloud Storage

---

# Copy Data Settings

After creating the activity, you can configure:

- Source
- Destination
- Mapping
- Retry policy
- Timeout
- Logging
- Performance settings

---

# When to Use Copy Data

Use Copy Data when:

- No transformation is required.
- Importing raw data.
- Copying files directly.
- Fast ingestion is needed.

Example:

```text
CSV File
      ↓
Copy Data
      ↓
Lakehouse Files
```

---

# When NOT to Use Copy Data

If you need to:

- Merge datasets
- Remove duplicates
- Filter records
- Add calculated columns
- Transform data

Use **Dataflow Gen2** instead.

Dataflow Gen2 uses **Power Query** for transformations.

---

# ETL Example

```text
Delete Existing File
        ↓
Copy New File
        ↓
Notebook
        ↓
Delta Table
```

---

# Copy Data vs Dataflow Gen2

| Copy Data | Dataflow Gen2 |
|------------|---------------|
| Copies data | Transforms data |
| Fast ingestion | Data cleaning |
| No Power Query | Uses Power Query |
| Raw data | Business-ready data |
| Simple ETL | Complex ETL |

---

# Pipeline Templates

Microsoft Fabric provides prebuilt templates for common scenarios.

Templates reduce development time and follow Microsoft best practices.

To create a template:

```text
New Pipeline
      ↓
Templates
      ↓
Choose Template
      ↓
Customize
```

## Benefits

- Faster development
- Less manual work
- Best practices included
- Easy customization

---

# Validate a Pipeline

Before execution, use **Validate** to ensure the pipeline configuration is correct.

Validation checks:

- Activity configuration
- Connections
- Parameters
- Source settings
- Destination settings
- Pipeline logic

## Benefits

- Detect configuration errors
- Reduce failed executions
- Save troubleshooting time

---

# Run a Pipeline

Pipelines can be executed in two ways.

## Interactive Run

Runs immediately.

Used for:

- Testing
- Debugging
- One-time execution

```text
Pipeline
    ↓
Validate
    ↓
Run Now
```

---

## Scheduled Run

Runs automatically based on a schedule.

Examples:

- Hourly
- Daily
- Weekly
- Monthly

Example:

```text
Every Day
2:00 AM
      ↓
Pipeline Executes
```

---

# Monitor Pipeline Execution

Every execution creates a **Pipeline Run**.

Each run stores:

- Run ID
- Pipeline Name
- Start Time
- End Time
- Duration
- Status
- Activity Results
- Error Messages

---

# View Run History

Run History is available from:

- Pipeline Canvas
- Workspace Pipeline List

Run History allows you to:

- Verify successful execution
- Review failed activities
- Measure execution duration
- Troubleshoot errors
- Audit previous runs

---

# Pipeline Status

| Status | Meaning |
|----------|---------|
| Queued | Waiting to execute |
| Running | Currently executing |
| Succeeded | Completed successfully |
| Failed | Execution failed |
| Cancelled | Pipeline stopped |

---

# Monitoring Workflow

```text
Create Pipeline
        ↓
Validate
        ↓
Run / Schedule
        ↓
Pipeline Executes
        ↓
Run History
        ↓
Review Logs
```

---

# Complete Pipeline Lifecycle

```text
Design Pipeline
        ↓
Configure Activities
        ↓
Validate
        ↓
Run or Schedule
        ↓
Pipeline Execution
        ↓
Monitor Run History
        ↓
Troubleshoot
        ↓
Successful Data Ingestion
```

---

# Best Practices

- Validate pipelines before execution.
- Use parameters instead of hardcoded values.
- Use Copy Data for simple ingestion.
- Use Dataflow Gen2 for transformations.
- Use Notebook activities for Spark processing.
- Use pipeline templates whenever possible.
- Monitor pipeline runs regularly.
- Schedule recurring ETL jobs.

---

# DP-700 Exam Tips

- **Pipeline** = Workflow orchestration.
- **Activity** = Individual task within a pipeline.
- **Copy Data** copies data without transformation.
- **Dataflow Gen2** performs data transformation using Power Query.
- **Notebook Activity** executes Spark code.
- **Control Flow** enables loops, conditions, variables, and branching.
- **Parameters** make pipelines reusable.
- Every execution creates a unique **Pipeline Run**.
- **Validate** checks pipeline configuration before execution.
- Pipelines can run **manually** or on a **schedule**.
- **Run History** stores execution details and error logs.
- **Pipeline Templates** provide prebuilt workflows for common scenarios.

---

# Quick Revision

| Concept | Purpose |
|----------|---------|
| Pipeline | Automates data workflows |
| Activity | Executes a task |
| Data Transformation | Moves or transforms data |
| Control Flow | Controls execution logic |
| Copy Data | Copies data without transformation |
| Dataflow Gen2 | Cleans and transforms data |
| Notebook | Executes Spark code |
| Parameters | Dynamic pipeline inputs |
| Pipeline Run | One execution instance |
| Validate | Checks pipeline configuration |
| Interactive Run | Manual execution |
| Scheduled Run | Automatic execution |
| Run History | View execution details |
| Templates | Prebuilt pipeline workflows |
| Monitoring | Track execution and troubleshoot |

---

# Module Summary

In this module, you learned how to:

- Understand Microsoft Fabric Data Pipelines.
- Build workflows using activities and control flow.
- Use the **Copy Data** activity for data ingestion.
- Create reusable pipelines using parameters.
- Accelerate development with pipeline templates.
- Validate pipelines before execution.
- Run pipelines manually or automatically.
- Monitor execution through Run History.
- Troubleshoot failures using execution logs.
- Automate reliable ETL processes in Microsoft Fabric.