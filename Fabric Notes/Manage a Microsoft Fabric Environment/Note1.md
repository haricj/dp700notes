
# Implement Continuous Integration and Continuous Delivery (CI/CD) in Microsoft Fabric

> **Module:** Implement Continuous Integration and Continuous Delivery (CI/CD) in Microsoft Fabric  
> **Duration:** 46 Minutes  
> **Level:** Beginner  
> **Roles:** Data Analyst, Data Engineer

---

# Module Overview

Microsoft Fabric supports modern DevOps practices through:

- Git Integration
- Deployment Pipelines
- Fabric REST APIs

These features enable teams to:

- Collaborate safely
- Track versions
- Test changes
- Deploy automatically
- Reduce production errors

---

# Learning Objectives

After completing this module, you'll be able to:

- Understand CI/CD concepts
- Integrate Fabric with Git
- Implement Deployment Pipelines
- Automate deployments using Fabric REST APIs

---

# What is CI/CD?

CI/CD stands for:

**Continuous Integration**

+

**Continuous Delivery / Continuous Deployment**

It is a software development practice that enables rapid, reliable, and automated releases.

---

# CI/CD Workflow

```
Developer

↓

Git Branch

↓

Commit Changes

↓

Merge

↓

Build

↓

Automated Testing

↓

Deploy

↓

Production
```

---

# Continuous Integration (CI)

Continuous Integration means developers frequently merge code into a shared repository.

Instead of waiting weeks to merge code:

```
Developer A

+

Developer B

↓

Merge Frequently

↓

Detect Conflicts Early
```

---

# Benefits of Continuous Integration

- Early bug detection
- Fewer merge conflicts
- Faster development
- Better collaboration
- Easier rollback
- Automated validation

---

# Continuous Delivery (CD)

After successful integration:

```
Code

↓

Test Environment

↓

Automated Testing

↓

Ready for Production
```

Deployment still requires approval.

---

# Continuous Deployment

Continuous Deployment goes one step further.

```
Build

↓

Tests Pass

↓

Automatically Deploy

↓

Production
```

No manual deployment step.

---

# CI vs CD

| Feature | Continuous Integration | Continuous Delivery | Continuous Deployment |
|----------|------------------------|---------------------|------------------------|
| Merge Code | Yes | Yes | Yes |
| Automated Tests | Yes | Yes | Yes |
| Deploy to Test | No | Yes | Yes |
| Deploy to Production | Manual | Manual Approval | Automatic |

---

# CI/CD in Microsoft Fabric

Fabric implements CI/CD using three components:

1. Git Integration
2. Deployment Pipelines
3. REST APIs

---

# Fabric CI/CD Architecture

```
Developer

↓

Development Workspace

↓

Git Repository

↓

Deployment Pipeline

↓

Test Workspace

↓

Production Workspace
```

---

# Component 1 — Git Integration

Purpose

Version control

Collaboration

History tracking

Rollback support

---

# Supported Git Providers

Microsoft Fabric supports:

- GitHub
- Azure DevOps

---

# Why Git?

Git allows developers to:

- Track changes
- Work independently
- Merge safely
- Restore previous versions

---

# Git Concepts

| Concept | Description |
|----------|-------------|
| Repository | Stores project files |
| Branch | Independent development line |
| Commit | Save changes |
| Merge | Combine branches |
| Pull Request (PR) | Request to merge changes |

---

# Workspace Git Integration

Git integration occurs at the:

**Workspace Level**

Not individual items.

Entire workspace content is synchronized.

---

# Connect Workspace to Git

Steps

1. Create Git Repository

↓

2. Open Fabric Workspace

↓

3. Workspace Settings

↓

4. Git Integration

↓

5. Connect Repository

↓

6. Select Branch

---

# Synchronization

Fabric synchronizes

```
Workspace

⇅

Git Repository
```

Both remain consistent.

---

# Git Status

Each Fabric item displays:

Git Status

Possible states include:

- Synced
- Modified
- New
- Incoming Changes

---

# Source Control Panel

Used for:

- Commit
- Update
- Synchronize
- Review Changes

---

# Commit Changes

Workspace changes

↓

Commit

↓

Git Branch

---

# Update Workspace

Remote Git changes

↓

Update

↓

Workspace

---

# Why Use Separate Workspaces?

Shared workspaces affect everyone.

Best Practice:

Each developer works in

```
Personal Workspace

↓

Own Branch
```

---

# Branching Strategy

```
Main Branch

│

├── Feature A

├── Feature B

├── Bug Fix

└── Testing
```

---

# Development Workflow

```
Main Branch

↓

Create Feature Branch

↓

Develop

↓

Commit

↓

Push

↓

Pull Request

↓

Merge

↓

Sync Workspace
```

---

# Pull Request (PR)

Purpose

Request approval before merging.

Benefits

- Code Review
- Quality Control
- Team Collaboration

---

# Fabric Branch Workflow

```
Development Workspace

↓

Branch Out

↓

New Workspace

↓

Develop

↓

Commit

↓

Pull Request

↓

Merge

↓

Sync Main Workspace
```

---

# Client Tool Development

Fabric also supports development using:

- Power BI Desktop
- VS Code
- Local Git Repository

Workflow

```
Clone

↓

Develop

↓

Commit

↓

Push

↓

Pull Request

↓

Merge

↓

Sync Fabric
```

---

# Deployment Pipelines

Deployment Pipelines automate movement between environments.

---

# Pipeline Stages

Standard stages

```
Development

↓

Test

↓

Production
```

---

# Why Deployment Pipelines?

Instead of manually copying content

Fabric automates deployment.

---

# Benefits

- Consistent deployments
- Reduced errors
- Faster releases
- Environment separation
- Easier testing

---

# Deployment Pipeline Architecture

```
Development

↓

Deploy

↓

Test

↓

Deploy

↓

Production
```

---

# Create Deployment Pipeline

Steps

1. Workspaces

↓

2. Deployment Pipelines

↓

3. New Pipeline

↓

4. Name Pipeline

↓

5. Create Stages

↓

6. Assign Workspaces

---

# Assign Workspace

Each stage connects to one workspace.

Example

Development

↓

Dev Workspace

Test

↓

QA Workspace

Production

↓

Production Workspace

---

# Deploy Content

Select

Deploy

Fabric copies

Entire workspace

↓

Next stage

---

# Deployment Example

Before

```
Development

✓ Data Pipeline

Test

Empty
```

After Deploy

```
Development

✓ Data Pipeline

↓

Deploy

↓

Test

✓ Data Pipeline
```

---

# Deployment with Git

Recommended Architecture

```
Git

↓

Development Workspace

↓

Deployment Pipeline

↓

Test

↓

Production
```

Only

Development Workspace

Connects to Git.

---

# Why Only Development Uses Git?

Prevents:

- Synchronization conflicts
- Version inconsistencies
- Accidental overwrites

---

# Recommended Workflow

```
Developer

↓

Development Workspace

↓

Git Commit

↓

Pull Request

↓

Merge

↓

Deployment Pipeline

↓

Test

↓

Production
```

---

# Deployment Status

Pipeline displays synchronization status.

Example

```
✓ Development

✓ Test

✓ Production
```

Meaning

All environments match.

---

# Fabric REST APIs

Fabric provides REST APIs for automation.

REST

=

Representational State Transfer

Application Programming Interface

---

# REST API Benefits

- Automation
- Repeatability
- Integration
- Reduced manual work
- CI/CD orchestration

---

# CI/CD REST APIs

Available for:

Git

Deployment Pipelines

---

# Git REST APIs

Can automate:

- Commit
- Update
- Sync
- Git Status

---

# Deployment REST APIs

Can automate

- List Pipeline Items
- Deploy Content
- Pipeline Management

---

# Example Automation

```
Developer Commits

↓

REST API

↓

Deploy to Test

↓

Run Tests

↓

Deploy Production
```

---

# Git Status API

Returns

- Incoming changes
- Outgoing changes
- Synchronization state

Useful for automation.

---

# Deployment API

Can automatically

Deploy Stage Content

Between

Development

↓

Test

↓

Production

---

# CI/CD Automation Workflow

```
Developer

↓

Commit

↓

Git

↓

REST API

↓

Deploy

↓

Test

↓

Production
```

---

# Best Practices

✅ Develop in isolated workspaces

✅ Use feature branches

✅ Commit frequently

✅ Create Pull Requests

✅ Review code before merging

✅ Connect only Development workspace to Git

✅ Use Deployment Pipelines for promotion

✅ Automate deployments using REST APIs

---

# Common Workflow

```
Feature Branch

↓

Development Workspace

↓

Commit

↓

Push

↓

Pull Request

↓

Merge Main

↓

Sync Workspace

↓

Deployment Pipeline

↓

Test

↓

Production
```

---

# CI/CD Components Summary

| Component | Purpose |
|------------|----------|
| Git | Version Control |
| Branch | Isolated Development |
| Commit | Save Changes |
| Pull Request | Merge Review |
| Deployment Pipeline | Promote Content |
| REST API | Automation |

---

# Git vs Deployment Pipeline

| Git | Deployment Pipeline |
|------|---------------------|
| Version Control | Environment Promotion |
| Branching | Deploy Workspaces |
| Commit History | Release Process |
| Collaboration | Testing & Production |

---

# DP-700 Exam Tips

- CI = Continuous Integration
- CD = Continuous Delivery / Continuous Deployment
- Fabric supports **GitHub** and **Azure DevOps**.
- Git integration occurs at the **Workspace** level.
- Develop in **feature branches**, not the main branch.
- Use **Pull Requests (PRs)** before merging into the main branch.
- Fabric Deployment Pipelines commonly use three stages:
  - Development
  - Test
  - Production
- Recommended approach:
  - Connect **only the Development workspace** to Git.
- Deployment Pipelines move content between environments.
- Fabric REST APIs automate:
  - Git commits
  - Git updates
  - Git status
  - Deployment Pipeline operations

---

# Quick Revision

| Topic | Key Point |
|--------|-----------|
| CI | Merge frequently |
| CD | Deploy after testing |
| Git | Version control |
| Branch | Isolated development |
| Commit | Save changes |
| PR | Merge approval |
| Deployment Pipeline | Promote content |
| Development Workspace | Connected to Git |
| Test Workspace | Validation |
| Production Workspace | Live environment |
| REST API | Automation |

---

# Module Summary

In this module, you learned how Microsoft Fabric implements CI/CD using Git integration, Deployment Pipelines, and Fabric REST APIs. You explored how Git enables version control and collaborative development through branches and pull requests, how Deployment Pipelines promote content safely from Development to Test and Production workspaces, and how REST APIs automate deployment and synchronization tasks. Together, these capabilities provide a structured, reliable, and automated lifecycle for managing Microsoft Fabric solutions.
