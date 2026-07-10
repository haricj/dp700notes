
# Administer a Microsoft Fabric Environment

> **Module:** Administer a Microsoft Fabric Environment  
> **Duration:** 33 Minutes  
> **Level:** Intermediate  
> **Roles:** Administrator, Database Administrator

---

# Module Overview

Microsoft Fabric administration focuses on configuring, managing, securing, and governing the entire Fabric environment.

Fabric administrators manage:

- Tenant settings
- Capacities
- Domains
- Licensing
- Monitoring
- Governance
- Security

The objective is to ensure Fabric operates efficiently, securely, and cost-effectively across the organization.

---

# Learning Objectives

After completing this module, you'll be able to:

- Understand the Fabric administration hierarchy
- Configure tenant settings
- Delegate administrative responsibilities
- Manage Fabric licensing
- Manage workspace capacities
- Monitor platform health
- Apply governance controls

---

# What is Fabric Administration?

Fabric Administration includes:

- Platform configuration
- User management
- Capacity management
- Governance
- Security
- Monitoring
- Compliance

---

# Example Scenario

A company purchases:

```
F64 Capacity
```

Departments:

- Finance
- Marketing
- Risk
- IT
- Executive

Each department requires:

- Different security
- Different governance
- Different workspaces

Fabric Admin configures everything centrally.

---

# Microsoft Fabric Hierarchy

Fabric uses a **five-level hierarchy**.

```
Tenant

↓

Capacity

↓

Domain

↓

Workspace

↓

Items
```

---

# Level 1 — Tenant

Top-level Fabric environment.

Represents:

Entire organization

Example:

```
Contoso Tenant
```

Fabric Admin controls:

- Tenant settings
- Security
- Governance
- Capacities
- Domains

---

# Level 2 — Capacity

Capacity provides:

- Compute
- Storage
- Processing resources

Example:

```
F64

F128

F256
```

All Fabric workloads consume capacity.

---

# Capacity Responsibilities

Capacity powers:

- Lakehouses
- Warehouses
- Pipelines
- Notebooks
- Reports
- Power BI

If capacity is exhausted:

Workloads become throttled.

---

# Level 3 — Domain

Domains organize workspaces by business area.

Example

```
Finance

Marketing

Risk

HR
```

Domains provide governance boundaries.

Domains **do not** provide security boundaries.

---

# Level 4 — Workspace

Workspace is the collaboration area.

Contains:

- Reports
- Pipelines
- Lakehouses
- Warehouses
- Notebooks

Workspace Admins manage users.

---

# Level 5 — Items

Fabric Items include:

- Lakehouse
- Warehouse
- Notebook
- Pipeline
- Semantic Model
- Report

Workspace Admins manage these items.

---

# Complete Hierarchy

```
Tenant

↓

Capacity

↓

Finance Domain

↓

Finance Workspace

↓

Lakehouse

Notebook

Pipeline

Report
```

---

# Four Administrator Roles

Fabric delegates administration across four roles.

| Role | Scope |
|--------|-------|
| Fabric Admin | Entire Tenant |
| Capacity Admin | Capacity |
| Domain Admin | Domain |
| Workspace Admin | Workspace |

---

# Fabric Admin

Highest level administrator.

Responsibilities:

- Tenant Settings
- Capacities
- Domains
- Security
- Governance
- Admin assignment

---

# Capacity Admin

Responsible for:

One Capacity

Example:

```
F64
```

Can:

- Monitor capacity
- Assign workspaces
- Manage performance

---

# Domain Admin

Responsible for:

One Domain

Example:

Finance

Responsibilities:

- Domain governance
- Workspace management
- Domain policies

---

# Workspace Admin

Responsible for:

One Workspace

Can:

- Add users
- Remove users
- Assign workspace roles
- Manage Fabric items

---

# Administrator Delegation

Good practice

```
Fabric Admin

↓

Capacity Admin

↓

Domain Admin

↓

Workspace Admin
```

Avoid centralizing all administration.

---

# Fabric Admin Portal

Primary administration interface.

Contains:

- Tenant Settings
- Capacity Settings
- Domains
- Users
- Audit Logs
- Monitoring

---

# Supporting Administration Tools

Besides Fabric Portal:

- Microsoft 365 Admin Center
- Microsoft Entra ID
- PowerShell
- REST APIs

---

# Tenant Settings

Tenant settings control:

Platform-wide Fabric behavior.

Examples:

- Export
- Sharing
- Certification
- Fabric Item Creation

---

# Tenant Setting States

Each setting can be:

- Disabled
- Enabled for Everyone
- Enabled for Security Groups
- Enabled Except Security Groups

---

# Important

Tenant Settings are:

Governance controls

NOT

Security controls.

Turning off Export:

Hides UI buttons

Does NOT prevent SQL queries.

---

# Example

Disable

```
Export to Excel
```

for

Finance users

while allowing Marketing.

---

# Fabric Item Creation

Main setting:

```
Users can create Fabric items
```

Without this:

Users cannot create:

- Lakehouses
- Warehouses
- Pipelines
- Notebooks

---

# Certification

Certification determines:

Who can certify trusted content.

Best practice:

Allow only

```
Data Stewards
```

to certify reports and semantic models.

---

# Domains

Domains organize governance.

Examples:

```
Finance

Risk

Marketing
```

---

# Important

Domains

DO NOT

change security.

They organize governance only.

Access is still controlled by:

- Workspace Roles
- Item Permissions

---

# Domain Assignment

Two methods

By Workspace Name

or

By Workspace Admin

Workspace Admin assignment scales better.

---

# Domain Admin Capabilities

Can:

- Manage workspaces
- Override delegated settings
- Assign contributors
- Apply governance

---

# Delegated Tenant Settings

Some tenant settings can be delegated.

Example

Fabric Admin

↓

Delegates Certification

↓

Finance Domain Admin

↓

Manages Finance Certifications

---

# Default Sensitivity Labels

Example

Finance

↓

Default

Confidential

Marketing

↓

Default

Public

---

# Capacity Assignment

Every production workspace should be assigned to:

Dedicated Capacity

Avoid using:

Shared Capacity

for production workloads.

---

# Development Best Practice

Separate

Production

and

Development

capacities.

Reason:

Testing should not consume production compute.

---

# Fabric Licensing

Fabric licensing has two parts.

```
Capacity License

+

User License
```

---

# Capacity License

Examples

- F2
- F8
- F64
- F128

Provides:

Shared compute resources.

---

# User Licenses

Three major licenses.

| License | Purpose |
|----------|----------|
| Free | Basic Fabric |
| Power BI Pro | Report creation |
| Premium Per User | Premium Power BI |

---

# Fabric Free

Allows:

Create

- Lakehouse
- Notebook
- Pipeline
- Warehouse

Requires:

Workspace on F Capacity.

Cannot create:

Power BI workspace reports.

---

# Power BI Pro

Required for:

- Create Reports
- Publish Reports
- Share Reports

---

# Premium Per User (PPU)

Provides:

Premium Power BI capabilities.

Does NOT provide:

Fabric Capacity.

---

# F64 Threshold

Very important exam topic.

If capacity is:

```
F64 or larger
```

Users with

Free License

can view Power BI reports.

---

# Smaller Capacities

Below F64

Users require:

Power BI Pro

to view reports.

---

# License Recommendations

| User | License |
|--------|---------|
| Fabric Developer | Free |
| Report Creator | Pro |
| Executive Viewer | Free (F64+) |

---

# License Assignment

Performed in:

Microsoft 365 Admin Center

NOT

Fabric Admin Portal.

---

# Best Practice

Assign licenses using:

Microsoft Entra Security Groups.

Avoid assigning individually.

---

# Content Distribution

Two methods.

Workspace Access

or

Workspace Apps

---

# Workspace Apps

Recommended for:

Large audiences.

Advantages:

- Read-only
- Production content
- Hide workspace

---

# Workspace Roles

Recommended for:

Developers

Contributors

Editors

---

# Sharing Best Practice

Consumers

↓

Workspace App

Creators

↓

Workspace Access

---

# External Sharing

Controlled by:

Tenant Settings

↓

Export & Sharing

Can restrict:

- External users
- Security groups

---

# Monitoring Hub

Central operational dashboard.

Shows:

- Running jobs
- Failed jobs
- Successful jobs

Retention:

30 Days

---

# Monitoring Filters

Can filter by:

- Status
- Workspace
- User
- Item Type
- Time

---

# Monitoring Use Case

Finance reports fail.

Filter:

```
Status = Failed

Location = Finance
```

Quickly locate issue.

---

# Admin Monitoring Workspace

Strategic monitoring.

Contains:

Feature Usage

Adoption Report

Shows:

- User adoption
- Department activity
- Feature usage

---

# Capacity Metrics App

Monitors:

Capacity Units (CU)

Tracks:

- Resource consumption
- Throttling
- Workload usage

---

# Capacity Units

Every Fabric activity consumes:

```
CU
```

Examples

- Refresh
- Query
- Pipeline
- Notebook

---

# Capacity Scaling

Two options.

Scale Up

```
F64

↓

F128
```

More compute.

---

Scale Out

Move workspaces

to another capacity.

---

# Pause Capacity

Useful for:

Development capacities.

Never pause:

Production capacity.

---

# Audit Logs

Audit logs record:

- Login
- Sharing
- Export
- Permission changes
- Item deletion

Useful for:

Compliance

Security

Investigations

---

# Governance

Governance ensures:

Trusted

Secure

Compliant

data.

---

# Endorsement

Two endorsement levels.

Promoted

Certified

---

# Promoted

Can be assigned by:

Workspace Contributors

Signals:

Recommended content.

---

# Certified

Requires:

Authorized certifier.

Highest trust level.

---

# Govern Tab

OneLake Catalog

↓

Govern

Shows:

- Sensitivity labels
- Endorsement coverage
- Governance recommendations

---

# Sensitivity Labels

Examples

- Public
- Confidential
- Highly Confidential

Govern tab reports coverage.

---

# Complete Administration Architecture

```
Tenant

↓

Capacity

↓

Domain

↓

Workspace

↓

Items

↓

Monitoring

↓

Governance

↓

Audit

↓

Compliance
```

---

# Administrator Responsibilities

| Admin | Responsibility |
|---------|---------------|
| Fabric | Entire platform |
| Capacity | Compute |
| Domain | Governance |
| Workspace | Users & Items |

---

# Best Practices

✅ Delegate administration

✅ Separate Dev and Production capacities

✅ Assign workspaces to dedicated capacity

✅ Use Workspace Apps for consumers

✅ Monitor Capacity Units

✅ Review Audit Logs regularly

✅ Certify trusted content

✅ Apply Sensitivity Labels

✅ Use security groups for licensing

---

# DP-700 Exam Tips

- Fabric hierarchy:
  1. Tenant
  2. Capacity
  3. Domain
  4. Workspace
  5. Items
- Four admin roles:
  - Fabric Admin
  - Capacity Admin
  - Domain Admin
  - Workspace Admin
- Tenant settings control **feature availability**, not **data security**.
- Domains organize **governance**, not **security**.
- **F64 or higher** allows **Free users** to view Power BI reports.
- User licenses are assigned in the **Microsoft 365 Admin Center**, not the Fabric portal.
- Production workspaces should use **dedicated capacities**.
- Use **Workspace Apps** for report consumers.
- Use the **Monitoring Hub** for operational monitoring (30-day history).
- Use the **Admin Monitoring Workspace** for adoption and usage analytics.
- The **Capacity Metrics App** monitors Capacity Units (CUs).
- Audit Logs record user activities for compliance.
- **Promoted** items indicate recommended content.
- **Certified** items indicate trusted, officially approved content.

---

# Quick Revision

| Topic | Key Point |
|--------|-----------|
| Tenant | Entire organization |
| Capacity | Compute resources |
| Domain | Governance boundary |
| Workspace | Collaboration |
| Items | Fabric objects |
| F64 | Free Power BI viewing |
| Monitoring Hub | Operational monitoring |
| Admin Monitoring Workspace | Usage analytics |
| Capacity Metrics | Capacity Units |
| Audit Logs | Compliance |
| Workspace Apps | Content distribution |
| Certified | Trusted content |

---

# Module Summary

In this module, you learned how to administer a Microsoft Fabric environment by understanding the platform hierarchy, administrator roles, tenant settings, domains, capacities, licensing, and governance. You explored how Fabric administrators configure tenant-wide settings, delegate responsibilities to Capacity, Domain, and Workspace admins, manage user licensing through Microsoft 365, monitor platform health using the Monitoring Hub and Capacity Metrics App, and enforce governance through audit logs, endorsements, sensitivity labels, and the OneLake Govern experience.
