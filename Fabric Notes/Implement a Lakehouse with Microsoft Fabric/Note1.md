# Introduction to End-to-End Analytics using Microsoft Fabric

> [!NOTE]
> **Module:** Introduction to End-to-End Analytics using Microsoft Fabric  
> **Duration:** 22 Minutes  
> **Difficulty:** Beginner  
> **Target Roles:** Business Analyst, Data Analyst, Data Engineer, Data Scientist

---

# Table of Contents

- Overview
- What is Microsoft Fabric?
- End-to-End Analytics
- OneLake
- Workspaces
- Administration & Governance
- Data Teams in Fabric
- Fabric Workloads
- AI in Microsoft Fabric
- Fabric IQ
- Data Agents
- Copilot
- Enabling Microsoft Fabric
- Best Practices
- DP-700 Exam Tips
- Summary

---

# Overview

Microsoft Fabric is an **end-to-end Software-as-a-Service (SaaS) analytics platform** that unifies data integration, engineering, warehousing, data science, real-time analytics, and Power BI into a single environment.

Instead of managing multiple disconnected services, Microsoft Fabric provides:

- One storage layer (**OneLake**)
- One security model
- One governance model
- One user experience

The same governed data can be used for:

- Reporting
- Analytics
- Machine Learning
- Copilot
- AI Agents
- Real-Time Intelligence

---

# End-to-End Analytics

Traditional analytics often requires multiple independent tools.

```text
Source Systems
      ↓
ETL Tool
      ↓
Data Lake
      ↓
Warehouse
      ↓
Analytics
      ↓
BI Reports
```

Microsoft Fabric unifies the entire process.

```mermaid
flowchart LR

A[Data Sources]

--> B[OneLake]

B --> C[Data Factory]

B --> D[Data Engineering]

B --> E[Data Warehouse]

B --> F[Data Science]

B --> G[Real-Time Intelligence]

B --> H[Power BI]

B --> I[Fabric IQ]

B --> J[Copilot]
```

---

# What is Microsoft Fabric?

Microsoft Fabric is a **cloud-native SaaS analytics platform** built around **OneLake**.

Major benefits include:

- Unified analytics platform
- Shared storage
- Open data formats
- Centralized governance
- AI-ready architecture
- No infrastructure management

---

# OneLake

OneLake is the **central storage layer** of Microsoft Fabric.

It stores data once and makes it available across every Fabric workload.

## Characteristics

- Built on Azure Data Lake Storage Gen2
- Single logical data lake
- Shared by all Fabric services
- Eliminates duplicate datasets

Supported formats:

- Delta
- Parquet
- CSV
- JSON

---

# OneLake Architecture

```mermaid
flowchart LR

A[Data Factory]

B[Data Engineering]

C[Warehouse]

D[Power BI]

E[Real-Time Intelligence]

F[Data Science]

G[OneLake]

A --> G
B --> G
C --> G
D --> G
E --> G
F --> G
```

Every Fabric workload reads and writes to the same storage.

---

# OneLake Shortcuts

Shortcuts allow Fabric to reference existing data **without copying it**.

Supported sources:

- OneLake
- Azure Data Lake Storage
- Amazon S3
- Dataverse

Benefits:

- No data duplication
- Single source of truth
- Lower storage cost
- Easier governance

---

# Workspaces

A **Workspace** is the primary collaboration container in Microsoft Fabric.

It stores:

- Lakehouses
- Warehouses
- Pipelines
- Notebooks
- Reports
- Dashboards
- Semantic Models

---

## Workspace Features

- Team collaboration
- Access control
- Compute settings
- Git integration
- Data lineage
- OneDrive integration

---

## Workspace Roles

| Role | Permissions |
|------|-------------|
| Admin | Full control |
| Member | Create and edit items |
| Contributor | Modify existing items |
| Viewer | Read-only access |

---

# Administration & Governance

Microsoft Fabric provides centralized governance through the **Admin Portal**.

Administrators can manage:

- Tenant settings
- Users
- Permissions
- Security groups
- Data gateways
- Capacity
- Monitoring
- APIs

---

# OneLake Catalog

The **OneLake Catalog** helps users discover organizational data.

Capabilities:

- Search datasets
- Browse workspaces
- Filter by item type
- View metadata
- Check refresh status
- Review sensitivity labels

---

# Data Teams in Fabric

Microsoft Fabric brings together multiple data roles.

| Role | Responsibilities |
|------|------------------|
| Data Engineer | Ingest and transform data |
| Analytics Engineer | Curate data models |
| Data Analyst | Create reports and dashboards |
| Data Scientist | Build ML models |
| Citizen Developer | Self-service analytics |

Because everyone works on the same platform, collaboration improves and duplicated work is reduced.

---

# Traditional vs Fabric Workflow

## Traditional

```text
Engineer

↓

Warehouse

↓

Analyst

↓

Power BI

↓

Business
```

---

## Fabric

```text
Engineer

↓

OneLake

↓

Analyst

↓

Power BI

↓

AI

↓

Business
```

All workloads share the same governed data.

---

# Fabric Workloads

Microsoft Fabric consists of multiple integrated workloads.

| Workload | Purpose |
|----------|----------|
| Data Factory | Data ingestion & orchestration |
| Data Engineering | Lakehouse & Spark |
| Data Warehouse | Relational analytics |
| Data Science | Machine Learning |
| Real-Time Intelligence | Streaming analytics |
| Databases | Operational databases |
| Industry Solutions | Prebuilt industry solutions |
| IQ (Preview) | Business knowledge layer |
| Power BI | Reports & dashboards |

---

# Enabling Microsoft Fabric

Fabric can be enabled by administrators through the **Power BI Admin Portal**.

Eligible administrator roles include:

- Fabric Administrator
- Global Administrator
- Power Platform Administrator

---

# Creating a Workspace

After Fabric is enabled:

1. Create a workspace.
2. Configure licensing.
3. Connect storage (optional).
4. Configure Git.
5. Configure Spark.
6. Create Fabric items.

---

# AI in Microsoft Fabric

Fabric is designed to support analytics **and** Artificial Intelligence.

Because all data is stored in OneLake, AI services can access governed enterprise data without additional ETL.

AI capabilities include:

- Copilot
- Data Agents
- Fabric IQ

---

# Fabric IQ (Preview)

Fabric IQ provides a **business knowledge layer** over your data.

Instead of working directly with tables and columns, AI understands:

- Business concepts
- Relationships
- Rules
- Ontologies
- Semantic Models

This enables AI to answer questions using business terminology.

---

## Microsoft IQ Workloads

| Workload | Purpose |
|----------|----------|
| Fabric IQ | Business analytics knowledge |
| Foundry IQ | Enterprise knowledge across systems |
| Work IQ | Collaboration knowledge (meetings, chats, documents) |

---

# Data Agents

Fabric Data Agents provide conversational access to organizational data.

Workflow:

```text
User Question

↓

Data Agent

↓

Ontology

↓

Lakehouse / Warehouse

↓

Natural Language Answer
```

Benefits:

- Natural language queries
- Business-aware responses
- Secure access
- Reusable AI assistants

---

# Copilot in Microsoft Fabric

Copilot is available across multiple Fabric workloads.

Capabilities include:

### Data Engineering

- Generate PySpark
- Generate SQL
- Explain code

---

### Data Factory

- Generate transformation logic
- Explain Power Query
- Build pipelines

---

### Real-Time Intelligence

- Generate KQL
- Explain KQL

---

### Power BI

- Generate reports
- Create summaries
- Ask questions in natural language

---

# Why Fabric is AI Ready

Because every workload stores data in OneLake:

```text
OneLake

↓

Governed Data

↓

Semantic Models

↓

Copilot

↓

AI Agents

↓

Business Users
```

No duplicate AI data pipelines are required.

---

# Best Practices

> [!TIP]
> Build your analytics solution around OneLake and reusable semantic models.

Recommended practices:

- Store data once in OneLake.
- Use Shortcuts instead of copying data.
- Organize projects with Workspaces.
- Apply least-privilege workspace permissions.
- Use Git integration for version control.
- Curate semantic models for reporting.
- Keep governance centralized.
- Enable AI only on well-governed data.

---

# DP-700 Exam Tips

> [!IMPORTANT]
> These foundational concepts frequently appear in Microsoft Fabric certification exams.

| Topic | Remember |
|---------|-----------|
| OneLake | Central storage for Fabric |
| Workspace | Collaboration container |
| Shortcut | References external data without copying |
| Data Factory | Data ingestion & orchestration |
| Lakehouse | Open data storage |
| Warehouse | Structured analytics |
| Real-Time Intelligence | Streaming analytics |
| Fabric IQ | Business ontology & semantic layer |
| Copilot | AI assistant across workloads |
| Data Agents | Natural language access to data |

Frequently tested:

- OneLake architecture
- Workspace roles
- Fabric workloads
- OneLake shortcuts
- Fabric governance
- AI capabilities
- Copilot functionality
- Fabric IQ concepts

---

# Summary

Microsoft Fabric is an end-to-end SaaS analytics platform that unifies data engineering, integration, analytics, AI, and business intelligence around a single storage layer: **OneLake**.

Key takeaways:

- OneLake is the shared storage foundation for all Fabric workloads.
- Workspaces provide secure collaboration and resource organization.
- Fabric integrates Data Factory, Lakehouse, Warehouse, Real-Time Intelligence, Data Science, and Power BI into one platform.
- OneLake Shortcuts eliminate unnecessary data duplication.
- Centralized governance simplifies security, monitoring, and compliance.
- Fabric IQ, Data Agents, and Copilot bring AI capabilities directly to governed enterprise data.
- A unified platform reduces complexity, improves collaboration, and accelerates analytics and AI initiatives.