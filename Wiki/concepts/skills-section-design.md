---
type: concept
sources: [resume_guide.md, swe_resume.md, resume_guide4.md, Resume Power Packed Resource.xlsx, resume_guide2.md]
last_updated: 2026-05-22
status: stable
---

# Skills Section Design

How to structure and populate the Skills / Technical Skills section.

## Rules for the tailoring agent

1. Render Skills as a single `itemize` block with one `\item` per category, NOT one item per skill. Jake's-Resume macro pattern (see Examples). This is both compact AND ATS-parseable. (per `.cursor/rules/resume-builder.mdc` "Jake's-Resume Conventions" — schema-level; reinforced by `resume_guide.md` §5.4.5 "If you need to save vertical space, list skills in sentences rather than bullets")
2. Category order is dictated by the JD's priority signal. Default ordering for an MLE/DS resume when no JD-specific signal exists:
   1. Languages
   2. ML / DL
   3. Data (databases, ETL, query)
   4. MLOps / Cloud
   5. Tools (git, IDEs, OS-specific)
   (per `.cursor/rules/resume-builder.mdc` "DS/ML Tailoring Heuristics — Skills line ordering"; consistent with `resume_guide.md` §2.6 multi-library emphasis)
3. Within each category, order items by JD priority (most-named first). Items not named in the JD trail. (per `resume_guide.md` §5.1 "match specific verbs and phrases")
4. Drop categories that are irrelevant to the JD entirely. A Data Engineer JD does not need to see Streamlit; an Applied Scientist JD does not need to see Tableau. (per `.cursor/rules/resume-builder.mdc` "DS/ML Tailoring Heuristics")
5. Every listed skill MUST have credible evidence elsewhere on the resume (Experience or Projects bullet). If a skill appears only in the Skills section with no anchor, drop it. (per `.cursor/rules/resume-builder.mdc` Hard Constraint #3 truthfulness; `resume_guide.md` §1 Tip #7 silently assumes this)
6. Exact casing required: `PyTorch` (not `pytorch` or `Pytorch`), `TensorFlow`, `HuggingFace`, `scikit-learn`, `SageMaker`, `Vertex AI`, `MLflow`, `Airflow`, `Snowflake`, `BigQuery`, `Kubernetes`, `Docker`. (per `.cursor/rules/resume-builder.mdc` "Mirror JD vocabulary exactly")
7. NEVER list basic tools that signal nothing: "Microsoft Word", "Google Docs", "Microsoft PowerPoint", "Microsoft Excel" (unless the JD is for a data-analyst role where advanced Excel is genuinely a signal — and then say "Excel (pivot tables, VBA, Power Query)"). (per `resume_guide.md` §5.4.5 DON'T list)
8. Include multiple ML libraries when Jainam can credibly support them — not just one. Multi-library breadth signals adaptability. If Jainam only uses TensorFlow in master, consider spending a day on a small PyTorch project so PyTorch can join the Skills section truthfully. (per `resume_guide.md` §2.6 Thang quote: "If you only used TensorFlow consider adding PyTorch... Take a day or two to learn about how to use those libraries then add them to your resume after")
9. Include new GenAI / LLM stack items when the JD asks for them AND evidence exists: LLM fine-tuning, RAG, vector DB, prompt engineering, LangChain, LlamaIndex, HuggingFace Transformers, OpenAI/Anthropic APIs. Lots of 2025+ roles screen for these explicitly. (per `resume_guide.md` §2.7 Thang quote: "a lot of roles right now are looking for new generative AI tech in your stack")
10. Skills section is **"skill soup"** for ATS keyword search — humans skim it less, but machines index it heavily. Keep it truthful and JD-ordered. (per `swe_resume.md` "The Skills Section")
11. List only skills you can **discuss in depth** in an interview — interviewers probe long skill lists. (per `swe_resume.md` "Keep it limited to what you actually know")
12. Never list **trivial baseline skills** that 99% of applicants share (e.g. `HTML` for a senior SWE role, bare `Excel` without advanced scope). Extends Rule 7. (per `swe_resume.md` HTML example)
13. Reorder skills within categories so **JD-critical tools appear first** when tailoring. (per `swe_resume.md` "Match the skills")
14. For **Data Scientist** JDs, use the **8-category DS template** (when space allows — merge lines if one-page tight):
    1. ML Frameworks
    2. Programming
    3. Data Science Tools
    4. ML Methodologies
    5. MLOps & Deployment
    6. Cloud Platforms
    7. Databases
    8. Statistics
    Drop empty categories; merge MLOps into Cloud if JD is analytics-only. (per `resume_guide4.md` §Strong Example Skills block)
15. The **25–35 keyword budget** (per [`keyword-mirroring.md`](./keyword-mirroring.md) Rule-16) spans Skills **and** bullets — Skills carries ~40–60% of ATS terms; bullets must carry the rest with evidence. (per `resume_guide4.md` FAQ)
16. When JD names a methodology family (NLP, Computer Vision, Time Series, MLOps), add a **methodology sub-line** under ML Methodologies or MLOps — not buried only in bullets. (per `resume_guide4.md` §Strong Example)
17. For non-DS JDs, load the matching **xlsx Sheet 2 Position Title row** as a secondary keyword checklist after the role playbook — e.g. MLE row includes `MLflow`, `Kubeflow`, `AWS SageMaker`, `FastAPI`, `Kubernetes`; Data Analyst row includes `Power BI`, `Looker`, `Snowflake`. Intersect row ∩ JD ∩ master per [`keyword-mirroring.md`](./keyword-mirroring.md) Rule 24. (per `Resume Power Packed Resource.xlsx` Sheet 2; `power-packed-sheets.md`)
18. **Skills vertical budget**: keep the rendered Skills block to **4–5 lines** (category lines in Jake's `\item` pattern). If over budget after JD keyword intersection, drop lowest-priority categories or items — never shrink font to fit more Skills. (per `resume_guide2.md` §Technical Skills)
19. **Assumed-DS-package filter** (DS-titled JDs): do **not** list baseline packages every DS applicant is assumed to know — NumPy, Pandas, Matplotlib — **unless** the JD names them verbatim OR they are required by **JD ∩ xlsx DS row ∩ master** triple-intersection. Prefer line space for differentiators: Git, AWS, Argo, Bash, Databricks, Airflow, MLflow (when evidenced). Stack still appears in Experience/Projects bullets. (per `resume_guide2.md` §Technical Skills)
20. **Proficiency language**: for **programming languages only**, may use "proficient in" / "familiar with" when setting honest expectations. **Tools and frameworks** in Skills: use **bare exact-cased terms** for ATS (e.g. `PyTorch`, not "proficient in PyTorch") unless the skill should be dropped entirely. (per `resume_guide2.md` §Technical Skills)
21. **Forbid skill ratings**: no star scales ("Python 4/5"), no bare "advanced" / "expert" without context. If depth is weak, downgrade to "familiar with" for languages or **omit** the tool. Proficient ≈ comfortable with easy LeetCode in that language. (per `resume_guide2.md` §Technical Skills)
22. **Don't list suspicious breadth**: avoid long language laundry lists (e.g. Python, SQL, C++, Rust, Assembly together) — looks like buzzword stuffing; keep languages to those Jainam can defend in interview. (per `resume_guide2.md` §Technical Skills)

## Synthesis

The Skills section is the densest keyword carrier on the resume (see [`keyword-mirroring.md`](./keyword-mirroring.md) and [`ats-rules.md`](./ats-rules.md)). It exists to do three jobs in one block:

1. **ATS pass-through**: the section is where most keyword-matching scoring happens.
2. **Recruiter skim**: a human eye lands here for ~2 seconds to confirm Jainam has the named tools.
3. **Truthfulness anchor**: every listed skill must be reachable from a real bullet — otherwise interviews uncover the lie.

The schema's Jake's-Resume macro pattern collapses all three into a few lines of LaTeX:

```latex
\begin{itemize}[leftmargin=0.15in, label={}]
  \small{\item{
    \textbf{Languages}{: Python, SQL, R} \\
    \textbf{ML/DL}{: PyTorch, TensorFlow, scikit-learn, Transformers, HuggingFace} \\
    \textbf{Data}{: Spark, Pandas, BigQuery, Snowflake} \\
    \textbf{MLOps/Cloud}{: MLflow, Airflow, Docker, AWS SageMaker, GCP Vertex AI} \\
    \textbf{Tools}{: Git, JIRA, Linux}
  }}
\end{itemize}
```

5 lines, 25+ keywords, fully ATS-parseable, fully human-skimmable. This is the format. Don't deviate.

The "no Google Docs" rule from `resume_guide.md` §5.4.5 generalizes: don't list anything that 99% of applicants can list. The point of Skills is differentiation, not coverage of every tool you've ever opened.

The multi-library rule (Thang quote, §2.6) deserves emphasis — it's a low-cost way to broaden Jainam's optionality. Two days learning the basics of a second framework can unlock entire JD categories.

Adjacent concepts:
- [`keyword-mirroring.md`](./keyword-mirroring.md) — which keywords land here per JD.
- [`ats-rules.md`](./ats-rules.md) — Skills section as primary ATS lever.
- [`section-order.md`](./section-order.md) — where Skills sits in the section order (typically position 5 in Jake's-Resume).

## Examples

**For a "Senior Data Scientist" JD emphasizing experimentation + causal inference + cloud:**

> \textbf{Languages}: Python, SQL, R \\
> \textbf{ML/Stats}: scikit-learn, XGBoost, A/B testing, causal inference (CausalImpact, DoWhy), Bayesian methods \\
> \textbf{Data}: Pandas, Spark, BigQuery, dbt \\
> \textbf{MLOps/Cloud}: GCP Vertex AI, Airflow, MLflow, Docker

Notice: Python first (named in JD), R kept (DS-specific), no PyTorch/TensorFlow (not the focus of THIS JD even if in master), no Streamlit (not relevant).

**For an "Applied ML Engineer (LLMs)" JD emphasizing fine-tuning + RAG + production serving:**

> \textbf{Languages}: Python, SQL \\
> \textbf{ML/DL}: PyTorch, HuggingFace Transformers, LLM fine-tuning, RAG, LangChain \\
> \textbf{MLOps/Cloud}: Docker, Kubernetes, AWS SageMaker, Bedrock, vector DBs (Pinecone, Weaviate) \\
> \textbf{Tools}: Git, Linux

Notice: ML/DL category renamed in spirit (LLM-heavy), R dropped (not relevant), Spark/BigQuery dropped (not the focus), MLOps gets richer.

**For a Data Scientist JD (8-category template, condensed to Jake's one `\item`):**

```latex
\textbf{ML Frameworks}{: TensorFlow, PyTorch, scikit-learn, XGBoost} \\
\textbf{Programming}{: Python, R, SQL} \\
\textbf{Data Science Tools}{: Pandas, NumPy, Jupyter Notebook, Matplotlib, Plotly} \\
\textbf{ML Methodologies}{: Machine Learning, Deep Learning, NLP, Feature Engineering} \\
\textbf{MLOps \& Deployment}{: MLOps, Docker, Model Deployment, MLflow} \\
\textbf{Cloud}{: AWS SageMaker, Azure ML, Databricks, Snowflake} \\
\textbf{Databases}{: SQL, PostgreSQL, Apache Airflow} \\
\textbf{Statistics}{: A/B Testing, Hypothesis Testing, Statistical Modeling}
```

Merge or drop lines to fit one page; only list terms Jainam can defend in interview.

## Disagreements

**Category count**: Jake's default uses 5 categories (Languages → ML/DL → Data → MLOps/Cloud → Tools); guide4 uses 8 for DS. **Resolved**: use 8-category DS template for DS-titled JDs; use 5-category MLE default for MLE-titled JDs; merge lines when space is tight — never switch to tables or multi-column Skills.

**Marketing stats** in guide4 (97% ATS, 75% rejection) are not compiled into rules — Skills design is unaffected.

**`resume_guide2.md` vs `resume_guide4.md` / xlsx (Pandas, NumPy, Matplotlib)**:

| Source | Position |
|--------|----------|
| guide2 | Omit assumed DS packages from Skills |
| guide4 / xlsx DS row | Include Pandas, NumPy in 8-category template / baseline row |

**Wiki resolution**: **JD ∩ xlsx ∩ master** and keyword-mirroring Rules 24–25 win over guide2's blanket omit. Apply guide2 as a **trim pass** when Skills exceeds 4–5 lines and JD does not name the package — free space for differentiators. Never drop a JD-required term to satisfy guide2.

## Citations

- (per `resume_guide.md` §1 Tip #7 "Use a skills section to include keywords for your role")
- (per `resume_guide.md` §5.4.5 "Additional Skills & Interests section")
- (per `resume_guide.md` §2.6 — Thang on multi-library breadth, Yu-Sheng on tech-stack detail)
- (per `resume_guide.md` §2.7 — Thang on new GenAI tech in the stack)
- (per `.cursor/rules/resume-builder.mdc` "Jake's-Resume Conventions to Use" — Skills block macro)
- (per `resume_guide4.md` §Strong Example — 8-category DS Skills block)
- (per `resume_guide4.md` §Weak Example — Python/Excel-only Skills failure)
- (per `resume_guide4.md` FAQ — keyword count vs Skills density)
- (per `Resume Power Packed Resource.xlsx` Sheet 2 — Position Title keyword rows)
- (per `power-packed-sheets.md` — DS/MLE/Data Analyst baseline rows)
- (per `resume_guide2.md` §Technical Skills — 4–5 line cap, assumed-package filter, proficient/familiar with, no star ratings, avoid language laundry lists)
