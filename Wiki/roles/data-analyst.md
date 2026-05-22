---
type: role
sources: [Resume Power Packed Resource.xlsx]
last_updated: 2026-05-22
status: draft
aliases: [Data Analyst, DA, Senior Data Analyst, Business Data Analyst, Analytics Analyst, BI Analyst, Reporting Analyst]
---

# Data Analyst — Tailoring Playbook

Playbook for JDs titled Data Analyst, BI Analyst, or analytics-heavy roles emphasizing SQL, dashboards, and stakeholder reporting over ML model development. Keyword row from xlsx Sheet 2 (`Resume Power Packed Resource.xlsx`). For **ML framework / modeling** JDs mislabeled "Analyst", load [`data-scientist.md`](./data-scientist.md) or [`ml-engineer.md`](./ml-engineer.md) instead.

## ATS baseline row (xlsx Sheet 2)

Verbatim from Position Title **Data Analyst**:

`SQL, Excel, Tableau, Power BI, Python, R, Google Analytics, Looker, Snowflake, BigQuery, SPSS, SAS, Google Data Studio, Alteryx, Redshift`

**In master / supported** (verify per tailoring): SQL, Python, R, Tableau, Power BI (if evidenced), Databricks/Snowflake-adjacent (Snowflake in master), Azure/cloud analytics context.

**GAP** (common in row, not in master unless added): Excel (advanced), Google Analytics, Looker, SPSS, SAS, Google Data Studio, Alteryx, Redshift, BigQuery — flag in diff; do not inject.

## Keyword bank

Only list terms below when Jainam's master supports them. Intersect xlsx row ∩ JD ∩ master.

**Core (analytics JD)**
- SQL (always)
- Python, R
- Tableau, Power BI, Plotly (Plotly in master)
- Pandas, NumPy
- Statistical Analysis, Hypothesis Testing, A/B Testing (from DS overlap when JD asks)
- Databricks (in master — surface for warehouse/analytics JDs)
- Snowflake (in master)
- Apache Airflow (pipelines / reporting automation)

**Usually GAP for Jainam unless evidence added**
- Excel (pivot tables, Power Query, VBA)
- Google Analytics, Looker, Google Data Studio
- SPSS, SAS, Alteryx
- BigQuery, Redshift (unless project evidence)

**Demote on pure analyst JD**
- PyTorch, TensorFlow, HuggingFace, RAG, LLM — unless JD explicitly asks for ML (then route to DS/GenAI playbooks)

(per `power-packed-sheets.md` Data Analyst row; cross-check `Resume_update/JainamRajput_Resume.tex`)

## Bullet promotion rules

1. **Always surface**: SQL + quantified business/KPI outcomes (engagement, conversion, revenue, time saved, report adoption).
2. **Dashboard / BI JD**: Tableau, Power BI, Plotly bullets with user/stakeholder metrics; demote deep-learning training bullets.
3. **Warehouse / modern stack JD**: Snowflake, Databricks, Airflow, ETL/pipeline bullets — borrow data-engineering phrasing from Impact sheet contexts without inventing Redshift/BigQuery.
4. **Experimentation JD**: A/B testing, hypothesis testing, causal language — surface if master supports.
5. **Demote**: LLM/RAG/agent bullets unless JD mentions AI analytics or GenAI tooling.
6. **Drop**: weakest non-analytics project when one-page tight.

## Section priorities

- **Skills**: 5-category Jake's layout — `Languages → Data/BI → Cloud/Warehouse → Analytics/Stats → Tools`. Lead with SQL and BI tools JD names first.
- **Projects**: surface analytics/dashboard projects; hide pure ML research project if space tight.
- **Education**: keep stats/quant coursework if JD values statistics; drop on senior analyst JDs.
- **Summary**: default none per [`summary-headline.md`](../concepts/summary-headline.md).

## Common mistakes to avoid

1. **MLE framing on analyst JD** — p99 latency, model serving, distributed training read as wrong profile.
2. **Tool soup without outcomes** — "Used Tableau and SQL" without KPI lift.
3. **Injecting xlsx GAP terms** — Redshift, Looker, Alteryx without master evidence.
4. **Dropping SQL** — always visible in Skills and at least one bullet.

## Rules for the tailoring agent

1. For JDs matching `aliases`, load this page after [`rules-extracted.md`](../rules-extracted.md). Use xlsx Data Analyst row as **baseline ATS checklist** (per [`keyword-mirroring.md`](../concepts/keyword-mirroring.md) Rules 24–25).
2. Apply xlsx intersection rule: keyword in JD ∩ Data Analyst row ∩ master → must appear verbatim in tailored Skills (exact JD casing when JD specifies).
3. Keyword budget: **20–30** collective terms for analyst JDs (lighter than DS 25–35); do not pad with ML frameworks unless JD requires.
4. If JD lists PyTorch/TensorFlow/ML modeling as must-haves, **switch** to [`data-scientist.md`](./data-scientist.md) — do not stay on analyst promotion only.
5. Unsupported top-3 must-haves → **Gaps to discuss with Jainam** in diff.
6. Verbs: pick from [`action-verbs.md`](../concepts/action-verbs.md) sheet where context matches analytics (Analyzed, Visualized, Built dashboards, Reduced reporting time, etc.).
7. XYZ bullets required; use Impact sheet as Y-slot pattern library ([`quantification.md`](../concepts/quantification.md)).
8. Default no Summary block.

## Citations

- (per `Resume Power Packed Resource.xlsx` Sheet 2 — Data Analyst row)
- (per `power-packed-sheets.md` — ingest summary and GAP policy)
- (per `concepts/keyword-mirroring.md` Rules 24–25 — Position Title row intersection)
- (per `concepts/skills-section-design.md` Rule 7 — Excel only when JD warrants advanced scope)
