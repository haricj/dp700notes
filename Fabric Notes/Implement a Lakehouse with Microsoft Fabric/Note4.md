# Work with Delta Lake Tables in Microsoft Fabric

> [!NOTE]
> **Module:** Work with Delta Lake Tables in Microsoft Fabric  
> **Duration:** 1 hr 8 min  
> **Difficulty:** Intermediate  
> **Roles:** Data Analyst • Data Engineer

---

# Learning Objectives

After completing this module, you should be able to:

- Understand Delta Lake architecture
- Create and manage Delta tables
- Optimize Delta tables
- Query Delta tables with Spark
- Implement time travel
- Use Delta tables with Structured Streaming

---

# What is Delta Lake?

Delta Lake is an **open-source storage layer** built on top of Apache Spark that adds **database-like capabilities** to a Data Lake.

Microsoft Fabric Lakehouse tables are **Delta Tables**.

A Delta Table consists of:

```text
Delta Table

├── Parquet Files
└── _delta_log
```

---

# Delta Table Architecture

```mermaid
flowchart TD

A[Delta Table]

--> B[Parquet Data Files]

A --> C[_delta_log]

C --> D[Transaction History]

C --> E[Time Travel]

C --> F[ACID Transactions]
```

---

# Components

## Parquet Files

Store the actual data.

Advantages:

- Columnar storage
- Compression
- Fast analytics

---

## _delta_log

Stores transaction history.

Contains:

- INSERT
- UPDATE
- DELETE
- MERGE
- Metadata
- Schema Changes

---

# Why Delta Lake?

Delta Lake combines the best of:

| Data Lake | Relational Database |
|------------|---------------------|
| Cheap Storage | ACID Transactions |
| Scalable | Updates |
| Open Format | Deletes |
| Big Data | Schema Enforcement |

---

# Delta Lake Features

## ACID Transactions

Supports:

- Atomicity
- Consistency
- Isolation
- Durability

Ensures safe concurrent reads and writes.

---

## CRUD Operations

Delta supports:

```sql
SELECT

INSERT

UPDATE

DELETE

MERGE
```

Unlike traditional data lakes.

---

## Schema Enforcement

Prevents invalid data from being written.

Improves:

- Data Quality
- Reliability

---

## Time Travel

Access previous table versions.

Useful for:

- Recovery
- Auditing
- Debugging

---

## Batch + Streaming

Delta Tables support:

- Batch Processing
- Streaming Processing

Using the same storage.

---

# Creating Delta Tables

## From a DataFrame

```python
df.write.format("delta") \
.saveAsTable("products")
```

Creates:

- Delta table
- Metadata
- Parquet files
- Transaction log

---

# Managed vs External Tables

## Managed Table

```python
df.write.format("delta") \
.saveAsTable("products")
```

Characteristics

- Managed by Spark
- Stored in **Tables/**
- Dropping table deletes data

---

## External Table

```python
df.write.format("delta") \
.saveAsTable(
"products",
path="Files/products"
)
```

Characteristics

- Metadata in Catalog
- Data stored elsewhere
- Dropping table keeps files

---

# Delta Table Builder API

Create table programmatically.

```python
from delta.tables import *

DeltaTable.create(spark) \
.tableName("products") \
.addColumn("ProductID","INT") \
.addColumn("ProductName","STRING") \
.execute()
```

---

# Spark SQL

Managed table

```sql
CREATE TABLE products
(
 ProductID INT,
 ProductName STRING
)
USING DELTA;
```

---

External table

```sql
CREATE TABLE products

USING DELTA

LOCATION 'Files/products';
```

---

# Saving Delta Files

Without creating metadata

```python
df.write.format("delta") \
.save("Files/products")
```

Useful for:

- Intermediate storage
- External processing
- Future table creation

---

# Save Modes

Overwrite

```python
.mode("overwrite")
```

Replace existing data.

---

Append

```python
.mode("append")
```

Add new records.

---

# Delta Table Optimization

Large Delta tables often produce many small files.

Known as:

> Small File Problem

This negatively affects query performance.

---

# Optimize Write

Combines small files during writing.

Enabled by default.

Enable

```python
spark.conf.set(
"spark.microsoft.delta.optimizeWrite.enabled",
True
)
```

Benefits

- Fewer files
- Faster queries
- Better storage efficiency

---

# OPTIMIZE Command

Compacts many small Parquet files.

Benefits

- Better compression
- Improved read performance
- Balanced partitions

Run from:

Lakehouse

↓

Maintenance

↓

OPTIMIZE

---

# V-Order

Fabric-specific optimization.

Purpose

Optimize Parquet layout for Fabric engines.

Benefits

- Faster reads
- Better compression
- Lower CPU
- Lower Network I/O

Used by:

- Power BI
- SQL Analytics
- Spark

Enabled by default.

---

# VACUUM

Deletes obsolete Parquet files.

Old files remain because of:

- Time Travel
- Transaction Log

Run

```sql
VACUUM products
RETAIN 168 HOURS;
```

Default retention

```
7 Days
```

---

# DESCRIBE HISTORY

View transaction history.

```sql
DESCRIBE HISTORY products;
```

Shows

- Version
- Timestamp
- Operation
- User
- Parameters

---

# Partitioning

Partitioning organizes data into folders.

Example

```
Category=Accessories

Category=Bikes

Category=Clothing
```

Create partitioned table

```python
df.write.format("delta") \
.partitionBy("Category") \
.saveAsTable("products")
```

---

## When to Partition

Recommended

- Very large tables
- Low-cardinality columns
- Frequently filtered columns

Avoid

- Small tables
- High-cardinality columns
- Many partition levels

---

# Working with Delta Tables

## Insert

```python
spark.sql("""
INSERT INTO products
VALUES(...)
""")
```

---

## Update

```sql
UPDATE products

SET Price=100

WHERE ProductID=1;
```

---

## Delete

```sql
DELETE

FROM products

WHERE ProductID=1;
```

---

# Delta API

Access Delta files directly.

```python
from delta.tables import *

deltaTable = DeltaTable.forPath(
spark,
"Files/products"
)
```

Update example

```python
deltaTable.update(

condition="Category='Accessories'",

set={
"Price":"Price*0.9"
}
)
```

---

# Time Travel

Read previous version

```python
spark.read

.format("delta")

.option("versionAsOf",0)

.load(path)
```

---

Read by timestamp

```python
.option(
"timestampAsOf",
"2025-01-01"
)
```

Useful for

- Auditing
- Recovery
- Debugging

---

# Delta Streaming

Delta Tables support

- Streaming Source
- Streaming Sink

Architecture

```mermaid
flowchart LR

A[IoT / Kafka / Event Hub]

--> B[Structured Streaming]

--> C[Delta Table]

--> D[Power BI]
```

---

# Structured Streaming

Spark uses an **unbounded DataFrame**.

Workflow

```
Read Stream

↓

Transform

↓

Write Stream
```

---

# Read Streaming Data

```python
stream_df = spark.readStream

.format("delta")

.table("orders")
```

Check

```python
stream_df.isStreaming
```

Returns

```
True
```

---

# Transform Stream

```python
transformed_df = stream_df

.filter(...)

.withColumn(...)

.withColumn(...)
```

---

# Streaming Sink

```python
transformed_df

.writeStream

.format("delta")

.option(
"checkpointLocation",
"path"
)

.start(output_path)
```

---

# Checkpoints

Checkpoint stores:

- Progress
- Metadata
- Offsets

Purpose

Recover after failures.

---

# Stop Stream

Always stop streaming.

```python
stream.stop()
```

Prevents unnecessary compute costs.

---

# Best Practices

> [!TIP]

Recommended

- Use Delta instead of Parquet whenever possible.
- Use Managed Tables unless external storage is required.
- Enable Optimize Write.
- Run OPTIMIZE periodically.
- Run VACUUM according to retention policy.
- Partition only very large tables.
- Use Time Travel for auditing.
- Use checkpoints in streaming jobs.
- Monitor file sizes to avoid the small file problem.

---

# DP-700 Exam Tips

> [!IMPORTANT]

Know these concepts.

| Topic | Remember |
|---------|-----------|
| Delta Table | Parquet + Transaction Log |
| ACID | Supported |
| CRUD | Supported |
| Time Travel | versionAsOf / timestampAsOf |
| Managed Table | Deletes data |
| External Table | Keeps data |
| Optimize Write | Reduce small files |
| OPTIMIZE | Compact files |
| VACUUM | Delete obsolete files |
| V-Order | Fabric optimization |
| Structured Streaming | Read & Write Delta |
| Checkpoint | Stream recovery |

Frequently tested:

- Managed vs External Tables
- Delta vs Parquet
- ACID Transactions
- Time Travel
- OPTIMIZE vs Optimize Write
- VACUUM
- V-Order
- Partitioning
- Streaming Source vs Sink
- Checkpoints

---

# Summary

Delta Lake is the storage foundation of Microsoft Fabric Lakehouses.

Key takeaways:

- Delta Tables combine Parquet data files with a transaction log to deliver database-like capabilities on a data lake.
- They support ACID transactions, schema enforcement, CRUD operations, versioning, and time travel.
- Delta Tables can be created from DataFrames, Spark SQL, or the DeltaTable API as either managed or external tables.
- Performance is improved through **Optimize Write**, **OPTIMIZE**, **V-Order**, and **partitioning**, while **VACUUM** removes obsolete files after the retention period.
- Delta Tables integrate seamlessly with Spark Structured Streaming, allowing them to act as both streaming sources and sinks.
- Features such as time travel, transaction history, and checkpointing make Delta Lake a reliable foundation for scalable analytics and real-time processing in Microsoft Fabric.