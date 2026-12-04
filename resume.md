---
layout: default
title: Resume
permalink: /resume/
---
<div class="container" markdown="1" style="max-width:760px;margin:48px auto 96px;line-height:1.65;">

# Ben Cheng

<p><a href="{{ site.baseurl }}/docs/Ben_Cheng_Resume.pdf" download>Download PDF</a></p>

<p>Seattle, WA | (206) 601-6942 | benson97254@gmail.com | <a href="https://www.linkedin.com/in/bencheng23/">LinkedIn</a> | <a href="https://github.com/arcbxzheng23">GitHub</a></p>

## Work experience

**Data Analyst**, Changing The Present (nonprofit gift marketplace), Seattle, WA (Remote). Sep 2026 to present

- Eliminated manual design work for intern announcements by building a Google Forms-to-Sheets pipeline whose ARRAYFORMULA converts each submission into a personalized Abyssale banner link
- Prevented broken image URLs by hardening formulas against apostrophes, stray spaces, and blank fields; documented test cases and demoed the pipeline to the co-founder

**Graduate Research Assistant, Data Analysis**, UW Sensors, Energy & Automation Lab. Jan 2026 to Jun 2026

- Established a positive relationship between in-game engagement and GPA gains by fitting linear regression across ~10,000 interaction and assignment-completion records in SQL and Python (statsmodels)
- Exposed a 34% task-level drop-off in three assignment stages by tracking completion rate and session duration in Tableau, redirecting client milestone priorities
- Standardized measurement across four engagement and UX research questions through documented methods and metric definitions adopted into the team's 200-page client deliverable

**Data Analyst Extern**, Amazon x Extern, Seattle, WA. Dec 2025 to Mar 2026

- Unified 500+ employee reviews from Glassdoor, Indeed, Reddit, and YouTube into one Python (Pandas) dataset, standardizing five fields and removing 12% duplicates
- Isolated the two issue categories driving the most negative sentiment via sentiment analysis (NLTK), topic extraction, and rating-trend comparison across employee groups

**Data Analyst & Instructor**, CollegeWay (test-prep education firm), Taipei, Taiwan. Sep 2020 to Aug 2025

- Designed the firm's first data infrastructure, consolidating four sources (~5,000 mock-test scores, 100,000+ message logs, enrollment, profiles) into 5 SQL tables
- Cut twice-weekly reporting from two days of manual compilation to ~1 hour by automating ETL from Excel (VBA, pivot tables) into SQL, owning validation

## Academic projects

**CMS Medicare Inpatient Cost Variation Analysis**, Independent Study (IMT 600), UW. Autumn 2026

- Architected a medallion lakehouse pipeline in Databricks (Spark SQL, PySpark, Delta Lake), joining 145,879 CMS Medicare inpatient records ($90.9B in payments) to Hospital General Information (2,899 of 2,906 hospitals matched)
- Cataloged 28 data-quality issues and enforced Delta CHECK constraints, passing 32 automated validation checks reconciled against independent Pandas results to the cent
- Built a case-mix-adjusted hospital payment index against 539 DRG median benchmarks: state levels from 0.84 (AR) to 1.45 (NY); urban premium shrank from 41% to 11% after adjustment

**Late Deliveries and 1-Star Reviews at Olist**, Personal project. 2026

- Analyzed ~100,000 Olist orders in Python (pandas), re-derived every key number in SQL (DuckDB), and published two interactive Tableau dashboards
- Showed 46% of late orders got a 1-star review vs 6.6% of on-time orders (7x), with lateness driven by geography rather than product category
- Recommended fixing Rio de Janeiro first: bringing it to the national average would recover an estimated 250-360 one-star reviews

**Snowflake Data Warehouse: Sales vs Targets**, Business Intelligence Systems (IMT 577), UW. Spring 2026

- Built a Snowflake data warehouse from staging tables to a star schema, doing the warehouse build and fixes end to end
- Found and fixed a wrong date key across ~187K sales rows and an inflated sales-target table; documented the fixes in a data-lineage appendix with verification queries
- Analyzed sales against targets across six stores

## Skills

- **Languages:** Python (Pandas, NumPy, scikit-learn, statsmodels, NLTK), SQL (window functions, CTEs, multi-table joins), PySpark, Excel (VBA, pivot tables)
- **Tools:** Databricks, Delta Lake, Snowflake, Power BI, Tableau, Git/GitHub, ETL/ELT pipelines, star-schema data modeling
- **Methods:** hypothesis testing, regression, k-means clustering, root-cause analysis, cohort and funnel analysis, sentiment and topic analysis (NLP), entity resolution, data cleaning and standardization

## Education

**University of Washington, Seattle**. Master of Science in Information Management (MSIM), GPA: 3.8. Relevant coursework: Business Intelligence Systems, Managing Business Intelligence, AI Foundations, Relational Database Management Systems (Winter 2027), Data Visualization: Design and Development (Winter 2027)

**University of Washington, Seattle**. Bachelor of Arts in Communication, Minor in Business Administration, GPA: 3.75

</div>
