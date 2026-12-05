---
layout: post
title: Medicare Inpatient Cost Variation (Databricks Lakehouse)
image: "/posts/cms-pipeline-cover.png"
tags: [Databricks, Spark SQL, Python, Data Engineering]
featured: true
in_progress: true
headline: "Medicare pays hospitals very different amounts for the same inpatient procedure. I'm building a Databricks pipeline on 146K CMS records to show which hospitals and regions are the outliers, and where savings are most likely."
---

How much does the same inpatient procedure cost across hospitals and regions, and where are the biggest outliers and savings opportunities? This project answers that with an end-to-end lakehouse pipeline on CMS Medicare data. *This is an ongoing project (IMT 600 Independent Study, Autumn 2026), and this page will be updated as new layers are completed.*

# 00. Project Overview <a name="overview-main"></a>

### Context <a name="overview-context"></a>

Hospitals can charge and be paid very different amounts for the same diagnosis-related group (DRG). Understanding that variation, and which hospitals and regions sit far from the norm, points to where cost savings are most likely.

### Actions <a name="overview-actions"></a>

- Profiled every column of the raw CMS file in Python before loading anything
- Built a medallion (Bronze, Silver, Gold) pipeline in Databricks using Delta Lake and Spark SQL
- Added validation checks and Delta constraints so every layer reconciles back to the source
- Planned: statistical analysis in Python, an interactive Tableau dashboard, and a written findings report

### Progress <a name="overview-progress"></a>

- Bronze, Silver, and Gold layers complete and validated (all checks passing)
- A second dataset (CMS Hospital General Information) joined in on hospital ID, for ownership and star ratings
- Python analysis done: four hypotheses tested, then a regression showing which gaps remain after Medicare's own payment adjustments
- Tableau dashboard and written findings report in progress

---

# 01. The Data <a name="data"></a>

| | |
|---|---|
| Dataset | CMS *Medicare Inpatient Hospitals, by Provider and Service* |
| Data year | 2024 |
| Grain | One row = one hospital x one MS-DRG |
| Size | 145,879 rows x 15 columns |
| Coverage | Original Medicare Part A (fee-for-service) inpatient claims only |
| Suppression | Hospital x DRG cells with fewer than 11 discharges are suppressed by CMS |

---

# 02. Architecture <a name="architecture"></a>

```
CSV (data.cms.gov)
   │  upload
   ▼
Unity Catalog volume           landing zone
   ▼
bronze_cms_inpatient           raw, all STRING, + lineage columns
   ▼
silver_cms_inpatient           typed, cleaned, markup ratio
   ▼
gold_*                         star schema + variation tables
   ├──► Python analysis
   └──► Tableau dashboard
```

---

# 03. Bronze Layer <a name="bronze"></a>

The Bronze layer lands the file exactly as received, so every later layer can be rebuilt from it.

- **Everything as STRING.** Type inference can silently turn codes like ZIP `01234` into integers and drop the leading zero, so casting is left to Silver, where it is explicit and logged.
- **Malformed lines are kept and flagged** in a `_corrupt_record` column rather than dropped.
- **Full refresh.** Re-running the notebook produces an identical table, and Delta keeps the history of every write.
- **Built-in validation.** Asserts check row count, column count, data types, and zero corrupt records.

---

# 04. Silver Layer <a name="silver"></a>

The Silver layer turns Bronze's raw strings into a typed, analysis-ready table at the same grain, without dropping a single row.

- **No rows removed.** Problem rows are flagged instead, so totals always reconcile to Bronze.
- **Derived measures.** Totals (average x discharges), a `markup_ratio` (charge / total payment) and `medicare_share` (Medicare payment / total payment).
- **Weighted roll-ups only.** Because source values are averages, every aggregate uses `SUM(total) / SUM(discharges)`.
- **Maryland flagged.** Its all-payer waiver keeps charges close to payments (markup of about 1.1 vs 5.2 elsewhere), so it is separated to avoid skewing comparisons.
- **Delta CHECK constraints** enforce the 11-discharge floor, positive amounts, Medicare payment not exceeding total payment, and code formats.

One reusable SQL function keeps the cleaning rule in one place, so every text column is cleaned the same way:

```sql
-- 1. U+0096 (a Windows-1252 en dash decoded wrongly) becomes '-'
-- 2. any other C1 control character is removed
-- 3. runs of whitespace collapse to one space, then trim
CREATE OR REPLACE TEMPORARY FUNCTION clean_text(s STRING)
RETURNS STRING
RETURN trim(
  regexp_replace(
    regexp_replace(
      regexp_replace(s, '\\x{96}', '-'),
      '[\\x{80}-\\x{9F}]', ''),
    '\\s+', ' ')
);
```

---

# 05. Gold Layer: Star Schema and Benchmarks <a name="gold"></a>

The Gold layer is a star schema (hospital and DRG dimensions around one fact table of 145,879 hospital x DRG rows), plus benchmark tables that answer one question: how far is each hospital's payment from the typical payment for the same DRG?

Two of the tables, written in Spark SQL:

```sql
-- One row per DRG: the median payment across hospitals (Maryland excluded).
-- is_thin_drg: fewer than 30 hospitals, so the median is less stable.
CREATE OR REPLACE TABLE workspace.cms.gold_drg_benchmark AS
SELECT
  drg_cd,
  COUNT(*)                                AS n_hospitals,
  median(avg_total_payment)               AS median_payment,
  percentile(avg_total_payment, 0.25)     AS q1_payment,
  percentile(avg_total_payment, 0.75)     AS q3_payment,
  COUNT(*) < 30                           AS is_thin_drg
FROM workspace.cms.gold_fact_inpatient f
JOIN workspace.cms.gold_dim_hospital h ON f.ccn = h.ccn
WHERE h.is_maryland = false
GROUP BY drg_cd;
```

```sql
-- One row per hospital x DRG: payment vs the DRG median.
-- payment_ratio of 1.25 means 25% above typical.
-- Outlier = above Q3 + 3 x IQR within the DRG, non-thin DRGs only.
CREATE OR REPLACE TABLE workspace.cms.gold_hospital_drg_deviation AS
SELECT
  ccn,
  f.drg_cd,
  avg_total_payment,
  median_payment,
  avg_total_payment / median_payment AS payment_ratio,
  b.q1_payment,
  b.q3_payment,
  b.is_thin_drg,
  avg_total_payment > (b.q3_payment + 3 * (b.q3_payment - b.q1_payment))
    AND NOT b.is_thin_drg AS is_payment_outlier
FROM workspace.cms.gold_fact_inpatient f
JOIN workspace.cms.gold_drg_benchmark b ON f.drg_cd = b.drg_cd;
```

Later Gold tables roll the same index up by state, region, and rural vs urban status, with a hospital-level payment index that is weighted by what each hospital actually bills.

---

# 06. Python Analysis <a name="python"></a>

The Python notebook scores 2,493 hospitals on a single payment index (a hospital's payment relative to what its mix of DRGs would predict) and tests four hypotheses. Every interval below comes from bootstrap resamples.

![How the payment index is spread across 2,493 hospitals](/img/posts/cms-fig-index-spread.png)

The typical hospital is paid just under the typical price (median index 0.988). A few hospitals far above it pull the mean up to 1.064.

| Hypothesis | Result |
|---|---|
| Cost varies more by hospital than by region | Supported: 39% of the variation is between states, 61% is between hospitals in the same state |
| Higher-cost hospitals do not have higher quality ratings | Supported: star-rating groups barely differ (Spearman rho -0.08) |
| For-profit hospitals have higher markups | Supported: median markup 6.6x for-profit vs 4.0x non-profit and 3.3x government, yet for-profit hospitals have the lowest payment index (0.94) |
| Rural and urban hospitals differ in cost | Mixed: no clear gap for the typical hospital (medians 0.99 vs 0.98), but the average urban hospital is paid 5.7% more |

![Which factors move with the payment index](/img/posts/cms-fig-factors.png)

The wage index tracks payment most closely (Spearman 0.60), then teaching (0.43) and disproportionate-share status (0.42). Markup runs slightly the other way (-0.15).

---

# 07. What Is Left After Medicare's Adjustments <a name="regression"></a>

Medicare already adjusts payments for local wages, teaching, and low-income patient share. So the useful question is which gaps survive once those are accounted for. A regression of log payment index on rating, ownership, urban/rural, and region explains 27% of the variation. Adding the three adjustments lifts that to 69%.

![Before to after: which gaps are left](/img/posts/cms-fig-after-adjustments.png)

- Region and star-rating gaps largely disappear.
- Government (+11.7% to +5.4%) and for-profit (-5.4% to -3.4%) gaps shrink but remain.
- Rural flips from -0.9% to +8.5%.
- Re-weighting by discharges (R-squared 0.81) keeps the factor and for-profit results, and roughly halves the government and rural premiums.

![Hospitals paid more than predicted after adjustments](/img/posts/cms-medicare-cover.png)

27 hospitals are paid more than 49% above their predicted index. Of the 51 outliers found earlier by state and region roll-ups, 28 are explained by the adjustments.

---

# 08. Next <a name="roadmap"></a>

- Tableau dashboard for a non-technical viewer
- A short written report with one recommendation
- Final walkthrough with the supervisor

Code, notebooks, and data quality logs are on [GitHub](https://github.com/arcbxzheng23/cms-medicare-cost-variation).
