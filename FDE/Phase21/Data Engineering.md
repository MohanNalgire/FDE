# Data Engineering & Business Analytics

> [← FDE Index](../README.md) | [↑ Syllabus: Phase 21](../syllabus/Phase21.md)

Data engineering turns raw client data into trustworthy, queryable datasets; business analytics turns those datasets into decisions. FDEs need both because "insight and business value" is a delivery outcome, not a separate team's job.

## Data Engineering
- Warehouse vs. lake vs. lakehouse; managed warehouse options; cost/latency trade-offs.
- Dimensional modeling: star/snowflake, fact vs. dimension, grain, conformed dimensions, SCDs, date/value-date dimensions.
- ELT: extract from APIs/files/databases, incremental and full-refresh models, dbt models/refs/tests/docs/lineage.
- Orchestration with Airflow: scheduling, retries, idempotency, backfills.
- Data quality: freshness, completeness, uniqueness, referential integrity; data contracts and audit.

## Business Analytics
- Trend, variance, cohort, segment, and exception analysis; window functions and OLAP rollups.
- KPI definition: owner, grain, source of truth; avoid vanity metrics.
- BI delivery: executive vs. operational dashboards, drill-downs, filters, access control, scheduled reports.
- Storytelling: results → evidence → caveats → prioritized recommendations → ROI estimate.

## FDE Application
- Make every number traceable through lineage; clients trust reproducible metrics.
- Ship dashboards with a definitions sheet and a refresh/runbook.
- Use analysis in discovery and demos: show the client their own data back to them with actionable insight.
- Feed findings into the automation/optimization backlog and the productization RFC.

## Related
- [Syllabus: Phase 21](../syllabus/Phase21.md)
- [Syllabus: Phase 2 - Database Engineering](../syllabus/Phase2.md)
- [Syllabus: Phase 17 - Client Execution](../syllabus/Phase17.md)
- [DataOps](../Phase8/DataOps.md)

---

> [← FDE Index](../README.md) | [↑ Syllabus: Phase 21](../syllabus/Phase21.md)
