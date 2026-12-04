---
layout: post
title: "Snowflake Data Warehouse: Sales vs Targets (IMT 577)"
image: "/posts/imt577-cover.svg"
tags: [Snowflake, SQL, Data Warehousing, Star Schema]
featured: true
headline: "Built a Snowflake warehouse from staging to star schema, then found and fixed a wrong date key across ~187K sales rows and an inflated sales-target table."
---

A course project from Business Intelligence Systems (IMT 577, UW Information School, Spring 2026). The goal was to turn raw sales and target data into a Snowflake data warehouse that can answer one question reliably: how do sales compare with targets across stores?

# 00. Project Overview

### Context

Before sales could be compared with targets, the data had to be staged, modeled into a star schema, and checked for errors.

### Actions

- Built the staging layer in Snowflake
- Modeled the staged data into a star schema
- Found a wrong date key affecting about 187K sales rows and fixed it
- Found an inflated sales-target table and fixed it
- Documented every fix in a data-lineage appendix, with verification queries that show the fix worked

### Results

- A star-schema warehouse in Snowflake, built from staging
- Corrected date keys across about 187K sales rows
- A corrected sales-target table
- Sales vs targets analyzed across six stores

---

# 01. Build

The warehouse was built from staging tables into a star schema.

---

# 02. Data Quality Fixes

Two problems would have made any sales vs targets comparison wrong:

| Issue | Scale | Fix |
|---|---|---|
| Wrong date key on sales rows | About 187K rows | Corrected the key, then verified with queries |
| Inflated sales-target table | Target table | Corrected, then verified with queries |

Each fix is written up in a data-lineage appendix: what was wrong, what changed, and the verification query that confirms the result.

---

# 03. Analysis

With the fixes in place, I compared sales against targets across six stores. The team compared members' visualizations at the end of the course to choose the ones used for business recommendations.

---

# 04. Tools

Snowflake, SQL, star-schema modeling, data lineage documentation.
