
# Get Started with Copilot in Microsoft Fabric for Data Warehouse

> **Module:** Get Started with Copilot in Microsoft Fabric for Data Warehouse  
> **Duration:** 46 Minutes  
> **Level:** Intermediate  
> **Roles:** Data Analyst, Data Engineer

---

# Module Overview

Copilot in Microsoft Fabric Data Warehouse is an AI assistant that accelerates SQL development by helping users:

- Generate T-SQL
- Complete SQL code
- Explain queries
- Fix SQL errors
- Answer data warehouse questions
- Improve developer productivity

Instead of manually writing every SQL statement, users can describe what they want in natural language.

---

# Learning Objectives

After completing this module, you'll be able to:

- Use Copilot Code Completion
- Use Copilot Chat
- Use Copilot Quick Actions
- Generate SQL using natural language
- Explain and fix SQL automatically
- Write prompts that improve AI accuracy
- Apply Copilot responsibly

---

# What is Copilot?

Copilot is Microsoft's AI assistant integrated into Fabric.

It understands:

- Warehouse schema
- Tables
- Views
- Relationships
- Metadata
- Existing SQL

Then generates intelligent suggestions.

---

# Copilot Workflow

```
Natural Language

        ↓

     Copilot

        ↓

Understands Schema

        ↓

Generates T-SQL

        ↓

Execute Query
```

---

# Copilot Features

Copilot includes four major capabilities:

- Code Completion
- Copilot Chat
- Quick Actions
- AI Prompt Assistance

---

# Copilot Code Completion

As you type SQL, Copilot predicts what comes next.

Example

```sql
SELECT *
FROM
```

Copilot may automatically suggest

```sql
dbo.FactSales
```

No manual typing required.

---

# Inline Suggestions

Suggestions appear as **ghost text**.

Accept

```
Tab
```

Accept next word

```
Ctrl + Right Arrow
```

(macOS)

```
Cmd + Right Arrow
```

---

# Multiple Suggestions

Copilot can generate multiple solutions.

Hover over suggestion

↓

Choose preferred option.

---

# Comment-Based Prompting

Copilot understands SQL comments.

Example

```sql
-- Show monthly sales by region
```

Copilot automatically generates SQL.

This is one of the fastest ways to write queries.

---

# Example

You write

```sql
-- Show total sales by month
```

Copilot generates

```sql
SELECT
Month,
SUM(SalesAmount)
FROM FactSales
GROUP BY Month;
```

---

# Requirements

Before using Copilot

Administrator must enable

- Copilot Tenant Switch

Supported Capacity

- F2+
- P SKU

Not Supported

- Trial SKUs

---

# Copilot Chat

Chat allows natural language conversations with your warehouse.

Example

```
How can I import data into my warehouse?
```

Copilot responds with guidance.

---

# Chat Workflow

```
Question

↓

Copilot

↓

SQL

↓

Execute
```

---

# Natural Language to SQL

Example prompt

```
Get number of trips performed by each medallion.
```

Copilot generates T-SQL automatically.

No SQL knowledge required.

---

# Chat Capabilities

Copilot Chat can

- Generate SQL
- Explain SQL
- Answer warehouse questions
- Fix SQL
- Teach concepts

---

# Chat Commands

Fabric supports slash commands.

---

## /generate-sql

Generates SQL.

Example

```
/generate-sql
Show total sales by customer
```

---

## /question

Ask general questions.

Example

```
/question

What security is supported?
```

---

## /fix

Fix SQL.

Example

```
/fix

Use CTAS instead of ALTER TABLE
```

---

## /explain

Explain current SQL.

Returns

- Summary
- Step-by-step explanation

---

## /help

Displays Copilot help.

---

# Conversation Memory

Copilot remembers previous prompts.

Example

Prompt 1

```
Generate sales query
```

Prompt 2

```
Now filter only 2025
```

No need to repeat previous context.

---

# Copilot Quick Actions

Located beside

```
Run
```

Button.

Available actions

- Explain
- Fix

---

# Explain

Purpose

Understand SQL.

Copilot inserts comments into the SQL.

Example

Before

```sql
SELECT *
FROM Sales;
```

After

```sql
-- Retrieves all sales records

SELECT *
FROM Sales;
```

Also explains

- JOINs
- GROUP BY
- WHERE
- Aggregations

---

# Fix

Purpose

Automatically repair SQL.

Example

```sql
SELECT *
FROM Salez
```

Copilot changes

```sql
Sales
```

using warehouse metadata.

---

# When is Fix Enabled?

Only after SQL produces an error.

Workflow

```
Run Query

↓

Error

↓

Fix Enabled

↓

Copilot Repairs Query
```

---

# How Copilot Understands SQL

Copilot uses

- Warehouse schema
- Current SQL
- Query results
- Metadata
- Relationships
- Existing objects

It does NOT simply guess.

---

# Best Practices

Microsoft recommends several practices.

---

## 1. Use Descriptive Names

Good

```
CustomerSales
```

Bad

```
Tbl1
```

Meaningful names improve AI accuracy.

---

## 2. Use Business Language

Instead of

```
Select table 4
```

Use

```
Show yearly customer sales
```

---

## 3. Be Specific

Poor Prompt

```
Sales
```

Better

```
Show total monthly sales for 2025 by region.
```

---

## 4. Mention Filters

Example

```
Only active customers

Only 2025

Only Malaysia
```

Produces better SQL.

---

## 5. Mention Columns

Example

```
Return

CustomerName

SalesAmount

Region
```

instead of

```
Everything
```

---

## 6. Mention Aggregations

Specify

- SUM
- COUNT
- AVG
- MIN
- MAX

Example

```
Return total revenue.
```

---

## 7. Use Comments

Comments guide Copilot.

Example

```sql
-- Calculate yearly revenue by region
```

---

## 8. Maintain Relationships

Warehouse relationships improve

- JOIN generation
- SQL accuracy

Star Schema relationships are especially important.

---

## 9. Keep Schema Clean

Good metadata

↓

Better AI

Use

- Descriptive table names
- Column descriptions
- Foreign keys
- Primary keys

---

## 10. English Prompts

Natural language SQL currently supports

✅ English

Use English for best results.

---

# Prompt Examples

Poor

```
Sales
```

Better

```
Generate SQL that returns
total sales by month
for 2025.
```

---

Poor

```
Customer
```

Better

```
Return top 10 customers by revenue.
```

---

# Copilot Architecture

```
User Prompt

      ↓

Copilot

      ↓

Warehouse Metadata

      ↓

Relationships

      ↓

SQL Generation

      ↓

Execute
```

---

# Copilot Productivity

Without Copilot

```
Think

↓

Write SQL

↓

Debug

↓

Execute
```

With Copilot

```
Describe Goal

↓

Generate SQL

↓

Review

↓

Execute
```

Much faster.

---

# Benefits

- Faster SQL writing
- Less typing
- Easier debugging
- Better learning
- Better documentation
- Easier onboarding
- Higher productivity

---

# Limitations

Copilot is an assistant—not a replacement for SQL knowledge.

Always

- Review generated SQL
- Validate business logic
- Check security
- Verify results

Never execute generated SQL blindly.

---

# Best Practices Summary

✅ Use meaningful table names

✅ Use business-friendly column names

✅ Define relationships

✅ Write prompts in English

✅ Be specific

✅ Mention filters

✅ Mention aggregations

✅ Use comments

✅ Review generated SQL

---

# DP-700 Exam Tips

- Copilot supports **Code Completion**, **Chat**, and **Quick Actions**.
- Supported capacities: **F2 or higher** and **P SKUs**.
- Trial capacities **do not support** Copilot.
- Code suggestions appear as **ghost text**.
- Press **Tab** to accept suggestions.
- SQL comments (`--`) can guide Copilot query generation.
- Copilot Chat converts **natural language into T-SQL**.
- Supported slash commands:
  - `/generate-sql`
  - `/question`
  - `/fix`
  - `/explain`
  - `/help`
- **Explain** adds comments and summaries to SQL.
- **Fix** automatically resolves syntax and logic errors after query execution.
- Copilot uses **warehouse schema, metadata, relationships, and query context**.
- Well-designed schemas produce more accurate AI-generated SQL.
- Use **English prompts** for Natural Language to SQL.
- Always review AI-generated SQL before execution.

---

# Quick Revision

| Feature | Purpose |
|----------|---------|
| Code Completion | Suggest SQL while typing |
| Ghost Text | Inline SQL suggestions |
| Tab | Accept suggestion |
| Ctrl+Right | Accept next word |
| Copilot Chat | Ask questions |
| /generate-sql | Create SQL |
| /question | Ask warehouse questions |
| /fix | Repair SQL |
| /explain | Explain SQL |
| /help | Documentation |
| Explain | Adds SQL comments |
| Fix | Corrects errors |
| Comments (`--`) | Guide Copilot |
| Relationships | Improve JOIN generation |
| English Prompts | Best Natural Language support |
| F2/P SKU | Required for Copilot |

---

# Module Summary

In this module, you learned how to:

- Use Copilot Code Completion to accelerate T-SQL development.
- Generate SQL queries from natural language using Copilot Chat.
- Use slash commands such as `/generate-sql`, `/fix`, and `/explain`.
- Explain and troubleshoot SQL with AI-powered Quick Actions.
- Improve Copilot accuracy through meaningful schema design, descriptive naming, and effective prompting.
- Apply Copilot responsibly by validating AI-generated SQL before using it in production.
