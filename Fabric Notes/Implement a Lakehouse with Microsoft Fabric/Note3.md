# Use Apache Spark in Microsoft Fabric

> [!NOTE]
> **Module:** Use Apache Spark in Microsoft Fabric  
> **Duration:** 1 hr 20 min  
> **Difficulty:** Intermediate  
> **Roles:** Data Analyst • Data Engineer

---

# Learning Objectives

After completing this module, you should be able to:

- Configure Spark pools in Microsoft Fabric
- Understand Spark runtimes and environments
- Choose between Spark notebooks and Spark jobs
- Read, transform, and save data using Spark DataFrames
- Query Delta tables using Spark SQL
- Visualize data in Spark notebooks

---

# What is Apache Spark?

Apache Spark is an **open-source distributed computing framework** designed for processing massive datasets in parallel.

Spark is commonly used for:

- Big Data Processing
- Data Engineering
- Machine Learning
- Streaming Analytics
- Data Science

Microsoft Fabric integrates Spark directly with **OneLake** and **Lakehouses**.

---

# Spark Architecture

```text
               Driver (Head Node)
                      │
      ┌───────────────┼───────────────┐
      │               │               │
 Worker Node     Worker Node     Worker Node
 (Executor)       (Executor)      (Executor)
      │               │               │
      └───────────────┼───────────────┘
                      │
                  OneLake
```

## Components

| Component | Purpose |
|-----------|---------|
| Driver | Coordinates execution |
| Worker Node | Executes distributed tasks |
| Executor | Performs computations |
| Spark Pool | Collection of Driver + Workers |

---

# Spark Pools

Microsoft Fabric provides:

## Starter Pool

Automatically available in every workspace.

Advantages

- Fast startup
- No configuration
- Ideal for development

---

## Custom Spark Pool

Configure your own cluster.

Settings include:

| Setting | Description |
|----------|-------------|
| Node Family | Memory or Compute optimized |
| Autoscale | Automatically add/remove nodes |
| Dynamic Allocation | Allocate executors automatically |
| Default Pool | Workspace default Spark pool |

---

# Spark Runtime

Runtime defines:

- Spark Version
- Python Version
- Scala Version
- Delta Lake Version
- Java Version

---

# Fabric Environments

Environments package everything needed for execution.

They include:

- Runtime
- Installed Libraries
- Spark Pool
- Spark Configuration
- Resource Files

Benefits

- Consistent execution
- Reproducibility
- Easier collaboration

---

# Additional Spark Features

## Native Execution Engine

Optimized engine for:

- Delta
- Parquet

Enable:

```python
%%configure

{
 "conf":{
   "spark.native.enabled":"true",
   "spark.shuffle.manager":"org.apache.spark.shuffle.sort.ColumnarShuffleManager"
 }
}
```

Benefits

- Faster execution
- Better performance
- Lower compute cost

---

## High Concurrency Mode

Multiple notebooks share one Spark session.

Benefits

- Faster startup
- Better resource utilization
- Lower costs

---

## MLflow Logging

Fabric automatically tracks:

- Experiments
- Models
- Metrics

Useful for Machine Learning workloads.

---

# Spark Notebook vs Spark Job

| Notebook | Spark Job |
|------------|-----------|
| Interactive | Scheduled |
| Development | Production |
| Exploration | Automation |
| Markdown support | Script only |
| Manual execution | Scheduled execution |

---

# Notebook Structure

Notebook cells can contain:

- Markdown
- PySpark
- Scala
- SQL
- Spark SQL

---

# Notebook Magics

| Magic | Language |
|---------|----------|
| %%pyspark | PySpark |
| %%spark | Scala |
| %%sql | Spark SQL |

---

# Spark DataFrames

Spark DataFrames are the primary API for structured data.

Advantages:

- Distributed
- Fault tolerant
- Optimized
- SQL compatible

---

# Reading Data

## Infer Schema

```python
df = spark.read.load(
    "Files/data/products.csv",
    format="csv",
    header=True
)
```

Spark automatically detects data types.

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

df = spark.read.load(
    "Files/data/product-data.csv",
    format="csv",
    schema=schema,
    header=False
)
```

### Benefits

- Better performance
- Consistent schema
- Prevents incorrect type inference

---

# Common DataFrame Operations

## Select

```python
df.select("ProductID","ListPrice")
```

---

## Filter

```python
df.where(df["Category"]=="Mountain Bikes")
```

---

## Multiple Conditions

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

---

# Saving Data

Save as Parquet

```python
df.write.mode("overwrite") \
.parquet("Files/product_data")
```

---

# Why Parquet?

Advantages

- Columnar storage
- Compression
- Faster reads
- Industry standard

---

# Partitioning

Improve performance by splitting data.

Example

```python
df.write.partitionBy("Category") \
.mode("overwrite") \
.parquet("Files/bike_data")
```

Folder structure

```text
bike_data/

├── Category=Mountain Bikes/

├── Category=Road Bikes/
```

Benefits

- Faster filtering
- Reduced I/O
- Better parallelism

---

# Reading Partitions

```python
spark.read.parquet(
"Files/bike_data/Category=Road Bikes"
)
```

---

# Spark Catalog

Stores metadata for:

- Databases
- Tables
- Views

---

# Temporary View

```python
df.createOrReplaceTempView("products_view")
```

Characteristics

- Session only
- Deleted after notebook ends

---

# Managed Table

```python
df.write.format("delta") \
.saveAsTable("products")
```

Characteristics

- Managed by Spark
- Data stored in Tables folder
- Dropping table deletes data

---

# External Table

Metadata stored in Spark Catalog.

Actual data remains in external storage.

Dropping table:

- Removes metadata
- Keeps data

---

# Delta Lake

Preferred table format.

Features

- ACID Transactions
- Time Travel
- Versioning
- Streaming
- Schema Enforcement

---

# Spark SQL

Query using Python

```python
spark.sql("""

SELECT ProductID,
       ProductName

FROM products

WHERE Category IN
('Mountain Bikes',
 'Road Bikes')

""")
```

---

Run SQL directly

```sql
%%sql

SELECT Category,
COUNT(*)

FROM products

GROUP BY Category
```

---

# Visualization

## Built-in Notebook Charts

Notebook results can be displayed as:

- Table
- Line Chart
- Bar Chart
- Pie Chart

---

## Matplotlib

Convert Spark DataFrame

```python
data = spark.sql(...).toPandas()
```

Then visualize

```python
import matplotlib.pyplot as plt
```

Workflow

```text
Spark DataFrame

↓

Pandas DataFrame

↓

Matplotlib

↓

Visualization
```

Other libraries

- Matplotlib
- Seaborn
- Plotly

---

# Best Practices

> [!TIP]

Recommended

- Use DataFrames instead of RDDs.
- Prefer Delta over CSV.
- Explicitly define schemas.
- Partition large datasets.
- Use Notebooks for development.
- Use Spark Jobs for production.
- Save analytics data as Parquet or Delta.
- Convert to Pandas only for small datasets.
- Enable Native Execution Engine for large workloads.

---

# DP-700 Exam Tips

> [!IMPORTANT]

Know these concepts.

| Topic | Remember |
|---------|-----------|
| Spark Pool | Compute cluster |
| Driver | Coordinates execution |
| Worker | Executes tasks |
| DataFrame | Primary API |
| Notebook | Interactive development |
| Spark Job | Production execution |
| Delta Table | Recommended storage |
| Parquet | Optimized file format |
| Managed Table | Deletes underlying data |
| External Table | Keeps underlying data |
| Temporary View | Session only |
| Spark SQL | SQL over DataFrames |

Frequently tested:

- Notebook vs Spark Job
- Starter Pool vs Custom Pool
- DataFrame vs RDD
- Managed vs External Tables
- Delta Lake features
- Explicit schema vs inferred schema
- Partitioning
- Spark SQL
- Native Execution Engine
- High Concurrency Mode

---

# Summary

Apache Spark is the distributed compute engine that powers large-scale analytics in Microsoft Fabric.

Key takeaways:

- Spark distributes work across multiple worker nodes using a driver-executor architecture.
- Spark Pools provide scalable compute resources, with Starter Pools for quick development and Custom Pools for specialized workloads.
- Spark DataFrames are the preferred API for structured data processing.
- Explicit schemas improve both performance and data quality.
- Delta Lake is the recommended storage format because it supports ACID transactions, schema enforcement, and time travel.
- Partitioning improves query performance by reducing unnecessary data scans.
- Spark SQL enables SQL-based querying alongside the DataFrame API.
- Spark Notebooks are ideal for interactive development, while Spark Jobs are intended for scheduled and production workloads.
- Microsoft Fabric enhances Spark with features such as Native Execution Engine, High Concurrency Mode, MLflow integration, and seamless OneLake connectivity.