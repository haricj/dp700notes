# Use Apache Spark in Microsoft Fabric

> [!NOTE]
> **Module:** Use Apache Spark in Microsoft Fabric  
> **Duration:** 1 hr 20 min  
> **Difficulty:** Intermediate  
> **Target Roles:** Data Analyst, Data Engineer

---

# Table of Contents

- Overview
- What is Apache Spark?
- Spark Architecture
- Spark Pools
- Spark Runtime & Environments
- Spark Configuration
- Spark Notebooks vs Spark Jobs
- Spark DataFrames
- Reading Data
- Transforming DataFrames
- Saving Data
- Partitioning
- Spark SQL
- Spark Catalog
- Delta Tables
- Data Visualization
- Best Practices
- DP-700 Exam Tips
- Summary

---

# Overview

Apache Spark is Microsoft's distributed analytics engine for **large-scale data processing**.

Within Microsoft Fabric, Spark is tightly integrated with:

- OneLake
- Lakehouse
- Delta Lake
- Notebooks
- Spark Jobs
- Data Engineering
- Data Science

Spark enables processing datasets that are far too large for a single computer by distributing work across multiple compute nodes.

---

# What is Apache Spark?

Apache Spark is an **open-source distributed processing framework** designed for:

- Big Data Analytics
- Data Engineering
- Machine Learning
- Data Science
- Streaming
- SQL Analytics

Spark uses **parallel processing** to divide work among multiple machines.

---

# Spark Architecture

```mermaid
flowchart TD

A[Notebook / Spark Job]

--> B[Driver Program]

B --> C[Worker Node 1]

B --> D[Worker Node 2]

B --> E[Worker Node N]

C --> F[OneLake / Lakehouse]
D --> F
E --> F
```

---

# Spark Pool Architecture

A Spark Pool is a cluster of virtual machines.

Components:

| Component | Purpose |
|------------|----------|
| Head Node (Driver) | Coordinates execution |
| Worker Nodes | Execute tasks |
| Executors | Process partitions |
| OneLake | Stores data |

---

# Spark Pools in Microsoft Fabric

Fabric automatically provides a **Starter Pool**.

Advantages:

- No manual cluster setup
- Quick startup
- Optimized for most workloads

You may also create **Custom Spark Pools**.

---

## Spark Pool Settings

| Setting | Purpose |
|----------|----------|
| Node Family | Memory or Compute optimized |
| Autoscale | Automatically adds/removes nodes |
| Dynamic Allocation | Automatically manages executors |
| Default Pool | Default cluster for workspace |

---

# Spark Runtime

A Spark Runtime defines:

- Spark version
- Delta Lake version
- Python version
- Scala version
- Java version

Different runtimes support different workloads.

---

# Environments

An Environment defines everything required to execute Spark code.

Includes:

- Runtime
- Python libraries
- Spark configuration
- Resource files
- Spark Pool

Benefits:

- Consistency
- Reproducibility
- Easier collaboration

---

## Custom Environment Features

You can configure:

- Runtime Version
- Built-in Libraries
- PyPI Packages
- Custom Packages
- Spark Pool
- Spark Properties
- Resource Files

---

# Native Execution Engine

The Native Execution Engine accelerates Spark workloads on:

- Delta
- Parquet

Enable using:

```python
%%configure

{
  "conf":{
      "spark.native.enabled":"true",
      "spark.shuffle.manager":"org.apache.spark.shuffle.sort.ColumnarShuffleManager"
  }
}
```

Benefits:

- Faster execution
- Lower resource usage
- Better query performance

---

# High Concurrency Mode

Normally:

```
Notebook A

↓

Spark Session A
```

With High Concurrency:

```
Notebook A

Notebook B

Notebook C

↓

Shared Spark Session
```

Benefits:

- Better resource utilization
- Faster startup
- Lower compute costs

---

# MLflow Logging

Microsoft Fabric automatically logs Machine Learning experiments using MLflow.

Benefits:

- Experiment tracking
- Model versioning
- Metrics logging

---

# Spark Notebooks vs Spark Jobs

| Feature | Notebook | Spark Job |
|----------|----------|-----------|
| Interactive | Yes | No |
| Development | Yes | Limited |
| Scheduled | Limited | Yes |
| Automation | No | Yes |
| Collaboration | Excellent | Moderate |
| Best For | Exploration | Production |

---

# Notebook Structure

A notebook contains cells.

Cells may contain:

- Markdown
- Python
- PySpark
- Scala
- SQL
- Spark SQL

---

# Spark Magics

| Magic | Language |
|---------|----------|
| %%pyspark | PySpark |
| %%spark | Scala |
| %%sql | Spark SQL |

---

# Spark DataFrames

A Spark DataFrame is Spark's primary structure for structured data.

Similar to:

- Pandas DataFrame

But designed for:

- Distributed processing
- Large datasets
- Parallel execution

---

# Loading Data

## Infer Schema

```python
df = spark.read.load(
    "Files/data/products.csv",
    format="csv",
    header=True
)
```

Spark automatically determines data types.

---

## Explicit Schema

```python
from pyspark.sql.types import *

schema = StructType([
    StructField("ProductID", IntegerType()),
    StructField("ProductName", StringType()),
    StructField("Category", StringType()),
    StructField("ListPrice", FloatType())
])
```

Advantages:

- Faster
- More reliable
- Better performance

---

# Common DataFrame Operations

## Select Columns

```python
df.select("ProductID","ListPrice")
```

---

## Filter Rows

```python
df.where(df["Category"]=="Mountain Bikes")
```

---

## Multiple Filters

```python
df.where(
(df["Category"]=="Mountain Bikes") |
(df["Category"]=="Road Bikes")
)
```

---

## Group By

```python
df.groupBy("Category").count()
```

---

## Method Chaining

```python
df.select(...)
  .where(...)
  .groupBy(...)
```

A common Spark programming pattern.

---

# Saving Data

Save as Parquet:

```python
df.write.mode("overwrite").parquet(
"Files/products"
)
```

---

## Why Parquet?

Advantages:

- Columnar storage
- Compressed
- Faster queries
- Better performance
- Industry standard

---

# Partitioning

Instead of one huge file:

```
Products

↓

Parquet
```

Use partitions:

```
Products

↓

Category=Mountain Bikes

Category=Road Bikes

Category=Accessories
```

Benefits:

- Faster filtering
- Less disk I/O
- Better parallel processing

---

## Partition Example

```python
df.write.partitionBy("Category") \
.mode("overwrite") \
.parquet("Files/products")
```

---

# Reading Partitioned Data

```python
spark.read.parquet(
"Files/products/Category=Road Bikes"
)
```

Spark only reads the required partition.

---

# Spark SQL

Spark SQL enables SQL queries against DataFrames and tables.

---

## Temporary View

```python
df.createOrReplaceTempView("products")
```

Session-only object.

Automatically removed after session ends.

---

# Managed Table

```python
df.write.format("delta") \
.saveAsTable("products")
```

Characteristics:

- Stored in Lakehouse Tables
- Managed by Spark Catalog
- Deletes underlying data if dropped

---

# External Table

Metadata stored in Spark Catalog.

Actual data remains elsewhere.

Deleting the table:

✅ Metadata removed

❌ Data remains

---

# Delta Lake

Microsoft recommends **Delta Tables**.

Advantages:

- ACID Transactions
- Time Travel
- Versioning
- Streaming
- High Performance

---

# Spark SQL Example

Using API:

```python
spark.sql("""
SELECT *
FROM products
""")
```

---

Using SQL Cell

```sql
%%sql

SELECT Category,
COUNT(*)

FROM products

GROUP BY Category
```

---

# Spark Catalog

Stores metadata for:

- Tables
- Views
- Databases

Acts similarly to a database catalog.

---

# Data Visualization

Fabric notebooks include:

- Tables
- Charts
- Graphs

Quick visualizations require no coding.

---

# Python Visualization

Convert Spark DataFrame:

```python
data = spark.sql(...).toPandas()
```

Create chart:

```python
import matplotlib.pyplot as plt
```

Typical workflow:

```
Spark DataFrame

↓

Pandas DataFrame

↓

Matplotlib

↓

Chart
```

---

# Supported Libraries

Popular visualization libraries:

- Matplotlib
- Seaborn
- Plotly
- Altair

---

# Best Practices

> [!TIP]
>
> Always use DataFrames instead of RDDs unless absolutely necessary.

Recommended:

- Use Delta instead of CSV.
- Specify schemas explicitly.
- Partition large datasets.
- Use Notebooks for exploration.
- Use Spark Jobs for automation.
- Use Parquet for intermediate storage.
- Convert to Pandas only for small datasets.
- Enable Native Execution Engine when appropriate.

---

# DP-700 Exam Tips

> [!IMPORTANT]

Know these concepts thoroughly.

| Topic | Remember |
|---------|-----------|
| Spark Pool | Compute cluster |
| Driver | Coordinates execution |
| Worker | Executes tasks |
| DataFrame | Primary data structure |
| Notebook | Interactive development |
| Spark Job | Automated execution |
| Delta Table | Recommended table format |
| Partitioning | Improves performance |
| Temp View | Session only |
| Managed Table | Deletes data when dropped |
| External Table | Metadata only |
| Parquet | Preferred analytics file format |

Frequently tested:

- Notebook vs Spark Job
- DataFrame vs RDD
- Delta vs Parquet
- Spark Pool architecture
- Partitioning
- Spark SQL
- Temporary Views
- Managed vs External Tables
- Native Execution Engine

---

# Summary

Apache Spark is Microsoft Fabric's distributed compute engine for large-scale analytics.

Key takeaways:

- Spark distributes workloads across multiple worker nodes.
- DataFrames are the primary API for structured data.
- Use Spark SQL alongside DataFrames for querying.
- Delta Lake is the preferred storage format.
- Partitioning improves performance by reducing disk I/O.
- Spark Notebooks are ideal for interactive analysis.
- Spark Jobs are designed for production and scheduled workloads.
- Native Execution Engine and High Concurrency improve performance and resource utilization.