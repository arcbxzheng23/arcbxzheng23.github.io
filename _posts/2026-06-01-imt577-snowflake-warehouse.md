---
layout: post
title: "Snowflake Data Warehouse: Sales vs Targets"
image: "/posts/imt577-cover.svg"
tags: [Snowflake, SQL, Data Warehousing, Star Schema]
featured: true
headline: "Sales vs target numbers mean nothing until the data is clean. I built a Snowflake star-schema warehouse, fixed a wrong date key on ~187K sales rows and an inflated target table, and used it to compare sales with targets across six stores."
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

The warehouse was built from staging tables into a star schema. Three fact tables sit on top of the dimension tables: actual sales (`Fact_SalesActual`), product sales targets (`Fact_ProductSalesTarget`) and store, reseller and channel sales targets (`Fact_SRCSalesTarget`). Each fact table has foreign keys to its dimensions, and any row that cannot be matched to a dimension lands on an "Unknown" member (-1) instead of being dropped.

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

### Dashboard story

My Tableau story for Stores 5 and 8 (two pages: sales trends and product mix, then targets, bonus allocation and the multi-store-state question).

<iframe seamless frameborder="0" src="https://public.tableau.com/views/IMT577_DW_Ben_Cheng_Dashboard_Story/Stores5and8AnalysisStory?:embed=yes&:showVizHome=no&:display_count=n" width="100%" height="1000" title="Stores 5 and 8 analysis story"></iframe>

### Team recommendations

The group presentation (Aditi Anthapur, Ben Cheng, Selena Pol) looked at Stores 5 and 8 and made these recommendations:

- **Keep both stores open.** Store 5 beat its 2013 target ($76.4M against $72.8M). Store 8 missed it ($30.7M against $40.3M) but is recovering in 2014. 2014 has 10 months of data, so the run-rate was annualized for the comparison with the 12-month targets.
- **Where each store should focus.** Store 5 should expand high-margin categories such as Women's Formal and Jewelry. Store 8, an outlet, should concentrate promotions on its Friday and Saturday peaks.
- **Bonus split.** From a $500,000 pool for 2013 and $400,000 for 2014, shared by each store's Men's and Women's Casual sales: Store 5 gets $325,917 (2013) and $250,997 (2014), Store 8 gets $174,083 and $149,003.
- **Day-of-week pattern.** Sales peak on weekends and Thursday, mostly from Men's and Women's Formal wear. Store 8's sales change little across days.
- **Growth.** Prefer entering new states over adding a second store in a state the chain already serves. Stores that stand alone in their state average $119.8M, against $84.6M for stores that share a state. Differentiate Stores 8 and 21, which share Arkansas, by product mix or format so they stop competing for the same shoppers.

---

# 04. Selected SQL

Excerpts from my fact-load submission (assignment 7.11), trimmed for length. The full SQL, including the staging notes and all 14 access-layer views, is on [GitHub](https://github.com/arcbxzheng23/snowflake-sales-vs-targets-warehouse).

### Loading actual sales into the fact table

Every dimension key is looked up from staging. A missing match becomes the Unknown member (-1), and unit price divides by `NULLIF` so a zero quantity cannot break the load.

```sql
INSERT INTO Fact_SalesActual (
    DimProductID, DimStoreID, DimResellerID, DimCustomerID, DimChannelID,
    DimSaleDateID, DimLocationID, SalesHeaderID, SalesDetailID,
    SaleAmount, SaleQuantity, SaleUnitPrice, SaleExtendedCost, SaleTotalProfit
)
SELECT
    COALESCE(p.DimProductID,   -1),
    COALESCE(s.DimStoreID,     -1),
    COALESCE(r.DimResellerID,  -1),
    COALESCE(cu.DimCustomerID, -1),
    COALESCE(ch.DimChannelID,  -1),
    COALESCE(d.DATE_PKEY,      -1)                                    AS DimSaleDateID,
    COALESCE(s.DimLocationID, cu.DimLocationID, r.DimLocationID, -1),
    sd.SalesHeaderID,
    sd.SalesDetailID,
    COALESCE(sd.SalesAmount, 0),
    COALESCE(sd.SalesQuantity, 0),
    COALESCE(sd.SalesAmount / NULLIF(sd.SalesQuantity, 0), 0),
    COALESCE(sd.SalesQuantity * p.ProductCost, 0),
    COALESCE(sd.SalesAmount - (sd.SalesQuantity * p.ProductCost), 0)
FROM STAGING.STAGING_SALESDETAIL sd
JOIN      STAGING.STAGING_SALESHEADER sh ON sh.SalesHeaderID = sd.SalesHeaderID
LEFT JOIN Dim_Product  p  ON p.ProductID     = sd.ProductID
LEFT JOIN Dim_Store    s  ON s.SourceStoreID = sh.StoreID
LEFT JOIN Dim_Reseller r  ON r.ResellerID    = sh.ResellerID
LEFT JOIN Dim_Customer cu ON cu.CustomerID   = sh.CustomerID
LEFT JOIN Dim_Channel  ch ON ch.ChannelID    = sh.ChannelID
LEFT JOIN Dim_Date     d  ON d.Date          = TO_DATE(sh.Date, 'MM/DD/YY');
```

### Checking how many rows fell back to Unknown

A fact row that lands on -1 means a lookup failed, so this query counts them per dimension after every load.

```sql
SELECT
    SUM(CASE WHEN DimProductID  = -1 THEN 1 ELSE 0 END) AS unknown_product,
    SUM(CASE WHEN DimStoreID    = -1 THEN 1 ELSE 0 END) AS unknown_store,
    SUM(CASE WHEN DimResellerID = -1 THEN 1 ELSE 0 END) AS unknown_reseller,
    SUM(CASE WHEN DimCustomerID = -1 THEN 1 ELSE 0 END) AS unknown_customer,
    SUM(CASE WHEN DimChannelID  = -1 THEN 1 ELSE 0 END) AS unknown_channel,
    SUM(CASE WHEN DimSaleDateID = -1 THEN 1 ELSE 0 END) AS unknown_date,
    SUM(CASE WHEN DimLocationID = -1 THEN 1 ELSE 0 END) AS unknown_location,
    COUNT(*) AS total_rows
FROM Fact_SalesActual;
```

---

# 05. Tools

Snowflake, SQL, star-schema modeling, data lineage documentation.
