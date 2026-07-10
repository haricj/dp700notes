
# Secure Data Access in Microsoft Fabric

> **Module:** Secure Data Access in Microsoft Fabric  
> **Duration:** 1 Hour 10 Minutes  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Module Overview

Microsoft Fabric uses a **layered security model** to control who can access data and what actions they can perform.

Instead of one permission controlling everything, Fabric evaluates access across multiple security layers.

This allows organizations to follow the **Principle of Least Privilege**, ensuring users receive only the minimum permissions required to perform their work.

---

# Learning Objectives

After completing this module, you'll be able to:

- Understand Microsoft Fabric's security model
- Configure Workspace Roles
- Configure Item Permissions
- Apply SQL granular permissions
- Configure OneLake Security Roles
- Implement least-privilege access

---

# Why Data Security Matters

Example:

A healthcare company stores:

- Patient Records
- Insurance Claims
- Clinical Trials
- Financial Data

Different employees require different access levels.

Examples:

| Role | Required Access |
|--------|----------------|
| Data Engineer | Build pipelines |
| Analyst | Query datasets |
| Report Consumer | View reports only |
| Administrator | Manage Fabric |

Fabric provides multiple security layers to achieve this.

---

# Fabric Security Model

Fabric evaluates access in **three stages**.

```
User

↓

Microsoft Entra ID Authentication

↓

Fabric Access

↓

Data Security
```

Only after passing all three stages is access granted.

---

# Stage 1 — Microsoft Entra ID Authentication

Checks:

- User identity
- Organization membership
- Authentication

If authentication fails:

❌ No Fabric access

---

# Stage 2 — Fabric Access

Checks:

- User can access Microsoft Fabric
- Workspace availability
- Licensing

---

# Stage 3 — Data Security

Determines:

- Which data can be accessed
- Which actions are allowed

This is where most permissions are configured.

---

# Four Data Security Layers

```
Workspace Roles

↓

Item Permissions

↓

Compute (Granular) Permissions

↓

OneLake Security
```

Each layer becomes more specific.

---

# Security Hierarchy

```
Workspace

↓

Item

↓

Database/Table

↓

Folder/File

↓

Row

↓

Column
```

---

# Principle of Least Privilege

Always provide the **minimum permissions** required.

Example:

Instead of:

Contributor

Use:

Read permission

if the user only needs to query data.

---

# Workspace Roles

Workspace roles apply to **every item** inside the workspace.

Use when users collaborate across multiple Fabric assets.

---

# Four Workspace Roles

| Role | Permissions |
|--------|-------------|
| Admin | Full control |
| Member | Create, modify, share |
| Contributor | Create and modify |
| Viewer | View only |

---

# Workspace Role Comparison

### Admin

Can:

- Create
- Delete
- Modify
- Share
- Manage permissions
- Manage workspace

---

### Member

Can:

- Create
- Modify
- Share

Cannot:

- Manage workspace settings

---

### Contributor

Can:

- Create
- Modify
- Read

Cannot:

- Share
- Manage permissions

---

### Viewer

Can:

- View workspace items

Cannot:

- Modify items
- Access OneLake data automatically

---

# Important Note

Viewer role **does NOT automatically grant data access**.

A Viewer can see:

```
Lakehouse

Warehouse

Notebook
```

But cannot access OneLake data unless additional permissions are granted.

---

# Example Scenario

New Data Engineer joins.

Requirements:

- Build pipelines
- Create items
- Read lakehouse data

Best role:

✅ Contributor

---

# Assign Workspace Roles

Steps

```
Workspace

↓

Manage Access

↓

Add User

↓

Choose Role

↓

Save
```

---

# When Workspace Roles Are Too Broad

Suppose the engineer later only needs:

- Read one Lakehouse

Contributor is excessive.

Use **Item Permissions** instead.

---

# Item Permissions

Item permissions apply to **one Fabric item only**.

Examples:

- One Lakehouse
- One Warehouse
- One Notebook
- One Pipeline

---

# Benefits

Instead of giving access to:

Entire Workspace

↓

Grant access to:

One Item

---

# Example

Instead of:

Contributor

Grant:

```
Lakehouse

↓

Read
```

---

# Configure Item Permissions

```
Workspace

↓

...

↓

Manage Permissions
```

---

# Lakehouse Permissions

Every shared Lakehouse automatically grants:

### Read

Allows:

- View metadata
- View reports

Does NOT allow:

- SQL queries
- OneLake data access

---

# Additional Lakehouse Permissions

### Read all SQL endpoint data

Allows:

- Query SQL Analytics Endpoint
- Read all SQL tables

---

### Read all Apache Spark and subscribe to events

Allows:

- Spark
- OneLake APIs
- Lakehouse files

Automatically adds user to:

```
DefaultReader
```

---

### Build reports

Allows:

Create Power BI reports using:

Default Semantic Model

---

# Item Permission Summary

| Permission | Purpose |
|------------|----------|
| Read | Metadata |
| Read SQL | SQL queries |
| Read Spark | Spark + OneLake |
| Build Reports | Power BI |

---

# Problem

Item permissions still expose:

ALL DATA

inside that item.

Need more granular security.

---

# Granular Permissions

Fabric supports two approaches.

```
SQL Analytics Endpoint

↓

T-SQL Permissions

OR

OneLake Security Roles
```

---

# SQL Granular Permissions

Used when users access data via:

- SQL Analytics Endpoint
- T-SQL

---

# SQL Security Commands

Three Data Control Language commands:

```
GRANT

DENY

REVOKE
```

---

# GRANT

Give permission.

Example

```sql
GRANT SELECT ON dbo.Patient TO Analyst;
```

---

# DENY

Explicitly block access.

```sql
DENY SELECT ON dbo.Patient TO Intern;
```

---

# REVOKE

Remove previously granted permission.

```sql
REVOKE SELECT ON dbo.Patient FROM Analyst;
```

---

# SQL Security Can Also Apply

- Row-Level Security (RLS)
- Column-Level Security (CLS)
- Dynamic Data Masking (DDM)

These were covered in previous modules.

---

# OneLake Security

OneLake Security uses:

Role-Based Access Control (RBAC)

Works consistently across:

- Spark
- SQL
- OneLake APIs

---

# Who Uses OneLake Security?

Used primarily for:

Viewer

or

Read-only Item Permission users.

---

# Important

Workspace roles:

Admin

Member

Contributor

already have:

Full OneLake access.

OneLake Security cannot restrict them.

---

# OneLake Security Components

Each role contains four components.

```
Role

↓

Data

↓

Permission

↓

Members

↓

Constraints
```

---

# Component 1 — Data

Choose:

- Tables
- Folders

Users can access only selected data.

---

# Component 2 — Permission

Two permission levels.

### Read

View data

---

### ReadWrite

View and modify

Only selected tables/folders.

Does NOT grant workspace write permissions.

---

# Component 3 — Members

Assign:

- Users
- Groups

---

# Component 4 — Constraints

Optional filtering.

Examples:

- Row Filters
- Column Filters

---

# Create OneLake Security Role

Steps

```
Lakehouse

↓

Manage OneLake Security

↓

New Role

↓

Choose Permission

↓

Select Tables

↓

Save
```

---

# Example

Role

```
Finance_Read
```

Access

```
Finance Tables Only

Read
```

Members

```
Finance Team
```

---

# DefaultReader Role

Every Lakehouse automatically contains:

```
DefaultReader
```

---

# What Happens?

If you grant:

```
Read all Apache Spark
```

User is automatically added to:

DefaultReader

---

# Why This Matters

DefaultReader provides:

Read access

to

ALL DATA

inside the Lakehouse.

---

# Restricting Access

If creating custom OneLake roles:

Remove user from:

```
DefaultReader
```

Otherwise:

Custom restrictions are ignored.

---

# Example

Without removal:

```
Custom Role

↓

Sales Table Only

+

DefaultReader

↓

All Tables

↓

User still sees everything
```

---

# Security Decision Flow

```
Does user need entire workspace?

↓

Yes

↓

Workspace Role

↓

No

↓

Item Permission

↓

Need only some tables?

↓

Yes

↓

OneLake Security

↓

Need SQL restrictions?

↓

Use T-SQL Permissions
```

---

# Best Practices

✅ Follow least privilege

✅ Use Viewer instead of Contributor whenever possible

✅ Share individual items instead of workspaces

✅ Use OneLake Security for Spark users

✅ Use T-SQL permissions for SQL endpoint users

✅ Remove users from DefaultReader when using custom roles

✅ Grant only required permissions

---

# Security Architecture

```
Microsoft Entra ID

↓

Workspace Role

↓

Item Permission

↓

SQL Permission

↓

OneLake Security

↓

Row / Column Security
```

---

# Workspace vs Item Permissions

| Workspace Role | Item Permission |
|----------------|-----------------|
| Entire workspace | One item |
| Collaboration | Selective sharing |
| Broad access | Limited access |
| Easier administration | Better security |

---

# SQL Security vs OneLake Security

| Feature | SQL | OneLake |
|----------|------|----------|
| SQL Endpoint | ✅ | ❌ |
| Spark | ❌ | ✅ |
| OneLake APIs | ❌ | ✅ |
| Row Security | ✅ | ✅ (constraints) |
| Column Security | ✅ | ✅ (constraints) |

---

# DP-700 Exam Tips

- Fabric evaluates access in **three stages**:
  1. Microsoft Entra ID Authentication
  2. Fabric Access
  3. Data Security
- The four primary data security layers are:
  - Workspace Roles
  - Item Permissions
  - Compute (Granular) Permissions
  - OneLake Security
- **Workspace Roles** apply to **all items** in a workspace.
- **Item Permissions** apply to **one specific Fabric item**.
- **Viewer** users **cannot access OneLake data by default**.
- **Contributor** is appropriate for users who create and modify Fabric items.
- Use **GRANT**, **DENY**, and **REVOKE** for SQL granular permissions.
- **OneLake Security** uses **RBAC** and works across Spark, SQL, and OneLake APIs.
- **Admin**, **Member**, and **Contributor** already have full OneLake access.
- Every new Lakehouse includes a **DefaultReader** role.
- If you create custom OneLake roles, remove users from **DefaultReader** to enforce restrictions.
- Always follow the **Principle of Least Privilege**.

---

# Quick Revision

| Topic | Key Point |
|--------|-----------|
| Authentication | Microsoft Entra ID |
| Workspace Role | Entire workspace |
| Item Permission | Single Fabric item |
| SQL Permission | GRANT / DENY / REVOKE |
| OneLake Security | RBAC |
| DefaultReader | Full lakehouse read access |
| Viewer | No OneLake data by default |
| Contributor | Create and modify items |
| Read SQL | SQL Analytics Endpoint |
| Read Spark | Spark + OneLake |

---

# Module Summary

In this module, you learned how Microsoft Fabric secures data using a layered security model that evaluates Microsoft Entra ID authentication, Fabric access, and data security. You explored how Workspace Roles provide broad access across a workspace, while Item Permissions allow secure sharing of individual Fabric assets. Finally, you learned how T-SQL permissions and OneLake Security Roles provide granular control over tables, folders, rows, and columns, enabling organizations to implement the Principle of Least Privilege across Microsoft Fabric.
