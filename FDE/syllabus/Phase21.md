# Phase 21: Data Engineering & Business Analytics (Weeks 60–61)

> [← Phase 20](Phase20.md) | [↑ FDE Index](../../README.md) | [Domain note →](../Phase21/Data%20Engineering.md)

> **Optional delivery track.** The JD asks for SQL, data engineering, and analytical techniques that generate insight and business value. Phase 2 covers SQL foundations and Phase 8 covers AI-oriented ingestion; this track covers the analytics engineering and insight-delivery layer for business stakeholders.

## 21.1 Stage 1 · Data Engineering for Enterprise Analytics (Week 60)

> **Prerequisite:** Phase 2 · Stages 1–3; Phase 6 · Stage 4
> **Core technologies:** PostgreSQL, dbt, Apache Airflow, Pandas, Parquet
> **Hands-on deliverable:** Build an ELT pipeline that lands mock payments/ERP extracts into a warehouse, models them as a star schema with dbt, applies tests and documentation, and exposes curated marts for BI.

- **21.1.1** Warehouse vs. lake vs. lakehouse
	- when to use each; managed warehouse options; cost/latency trade-offs
- **21.1.2** Dimensional modeling
	- star and snowflake schemas; fact vs. dimension tables; grain and conformed dimensions
	- slowly changing dimensions; date/value-date dimensions for financial data
- **21.1.3** ELT & transformation engineering
	- extract/load from APIs, files, and databases; incremental and full-refresh models
	- dbt models, refs, tests, documentation, and lineage
	- orchestration with Airflow; scheduling, retries, idempotency, backfills
- **21.1.4** Data quality & governance
	- freshness, completeness, uniqueness, and referential-integrity tests
	- data contracts, lineage, access control, and audit of transformations
- **21.1.5** FDE application
	- clients trust numbers only when lineage is visible; make every metric reproducible
	- keep analytics models versioned and tested like application code

## 21.2 Stage 2 · Business Analytics & Insight Delivery (Week 61)

> **Prerequisite:** Phase 21 · Stage 1; Phase 17 · Stage 1
> **Core technologies:** SQL, Metabase / Power BI / Tableau, Pandas, notebooks
> **Hands-on deliverable:** Deliver a cash-management/payments analytics dashboard that answers a stated business question, includes KPI definitions and data notes, and ends with three prioritized recommendations and an ROI estimate.

- **21.2.1** Analytical techniques
	- trend, variance, cohort, and segment analysis; funnel and exception analysis
	- window functions and OLAP-style rollups; drift/anomaly detection basics
- **21.2.2** KPI definition & metric governance
	- defining business metrics with owners, grain, and source of truth
	- avoiding vanity metrics; connecting metrics to client outcomes (STP rate, break rate, DSO)
- **21.2.3** BI delivery
	- dashboard design for executives vs. operations users
	- drill-downs, filters, access control, and scheduled reports
- **21.2.4** Insight storytelling
	- translating query results into a business narrative with evidence and caveats
	- recommending automation/optimization and quantifying impact; feeding findings into discovery (Phase 17)
- **21.2.5** FDE application
	- analysis is a sales and trust asset: show the client their own data back to them with insight
	- every dashboard ships with a definitions sheet and a refresh/runbook

> **See also:** [Data Engineering note](../Phase21/Data%20Engineering.md)
