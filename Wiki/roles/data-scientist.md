---
type: role
sources: [resume_guide4.md, Resume Power Packed Resource.xlsx, resume_guide2.md]
last_updated: 2026-05-22
status: draft
aliases: [Data Scientist, DS, Senior Data Scientist, Applied Data Scientist, Data Science, Machine Learning Scientist, Analytics Scientist]
---

# Data Scientist — Tailoring Playbook

Playbook for JDs titled Data Scientist, Analytics Scientist, or ML-heavy DS roles. Keyword bank synthesized from ResumeAdapter's 2026 DS keyword guide (per `resume_guide4.md`). For **production MLOps / serving / infra-heavy** JDs that still say "Data Scientist", also load [`ml-engineer.md`](./ml-engineer.md) and borrow its bullet-promotion rules. For **LLM / RAG / agent-heavy** JDs (even with DS title), load [`genai-llm-engineer.md`](./genai-llm-engineer.md) first.

## ATS baseline row (xlsx Sheet 2)

Verbatim **Data Scientist** row from `Resume Power Packed Resource.xlsx`:

`Python, R, SQL, TensorFlow, PyTorch, Scikit-learn, Pandas, NumPy, Jupyter, Spark, Hadoop, Tableau, Matplotlib, Keras, XGBoost`

**Triple-intersection rule**: any term in **JD ∩ this row ∩ master** → must appear verbatim in tailored Skills (JD casing wins; see [`keyword-mirroring.md`](../concepts/keyword-mirroring.md) Rules 24–25).

**In guide4 bank but NOT in xlsx row** (still surface when JD + master support): Transformers, HuggingFace, MLOps, MLflow, LangChain, RAG, LLM Fine-Tuning, Docker, Kubernetes, SageMaker, Vertex AI, NLP methodologies, A/B testing as explicit line item, etc.

**In xlsx row but GAP in master** (flag, do not invent): XGBoost, Hadoop (unless evidence), Keras as standalone if only PyTorch in master.

## Keyword bank

Only keywords below should appear on a DS-tailored resume when Jainam's master supports them. Unsupported-but-common terms are marked **GAP**.

### ML Frameworks & Libraries

- TensorFlow, Keras
- PyTorch, PyTorch Lightning, ONNX
- scikit-learn
- XGBoost, LightGBM — **GAP** (not in master Skills; add only with evidence)
- CatBoost — **GAP**
- Apache Spark MLlib / Spark ML — use **PySpark** (in master)

### Programming & Data Science Tools

- Python, R, SQL (always)
- Pandas, NumPy
- Jupyter Notebook, JupyterLab
- Matplotlib, Seaborn, Plotly — Plotly in master
- Polars — **GAP**
- Scala, Java, Julia, C++ — **GAP**

### ML Methodologies

- Machine Learning, Deep Learning
- Supervised Learning, Unsupervised Learning, Classification, Regression
- Clustering, PCA, Dimensionality Reduction
- Neural Networks, CNN, RNN, LSTM, Transformers
- NLP, Natural Language Processing, Sentiment Analysis, Named Entity Recognition
- BERT, GPT — use specific versions when in master (e.g. GPT-3.5, GPT-4.1 per [`keyword-mirroring.md`](../concepts/keyword-mirroring.md))
- Computer Vision, Image Classification, Object Detection — **GAP** unless project evidence
- Reinforcement Learning — **GAP**
- Time Series Analysis, Forecasting, ARIMA, Prophet — **GAP**
- Recommendation Systems, Collaborative Filtering — **GAP**
- Anomaly Detection — **GAP**

### Data Science & Analytics

- Data Science, Exploratory Data Analysis (EDA), Feature Engineering
- Big Data, Apache Spark, Distributed Computing — **PySpark** in master
- Statistical Analysis, Hypothesis Testing, A/B Testing, Statistical Modeling
- Data Mining, Feature Selection
- Hadoop, Hive — **GAP**

### MLOps & Model Deployment

- MLOps, Model Deployment, Model Serving
- Docker (in master)
- Kubernetes — **GAP** (common in guide; not in master)
- MLflow — **GAP**
- CI/CD for ML, Model Monitoring, Model Drift, A/B Testing for ML
- REST APIs, Flask, FastAPI — **GAP**
- Weights & Biases (W&B), Experiment Tracking — **GAP**
- Kubeflow — **GAP**

### Cloud Platforms & ML Services

- AWS, AWS SageMaker — AWS in master; SageMaker **GAP** unless added
- Azure, Azure Machine Learning, Azure OpenAI (in master)
- GCP, Vertex AI — **GAP**
- Databricks (in master)
- Snowflake (in master)
- Snowpark — **GAP**

### Databases & Data Pipelines

- SQL, PostgreSQL — SQL in master
- MySQL, MongoDB, Redis, DynamoDB — **GAP**
- BigQuery, Redshift, Data Lake, Delta Lake — **GAP**
- ETL, Data Pipelines, Apache Airflow, Prefect — **Airflow** in master
- Data Warehousing

### Model Evaluation & Metrics

- Model Evaluation, Cross-Validation, Hyperparameter Tuning
- Accuracy, Precision, Recall, F1-Score, ROC-AUC, RMSE, MAE, R², Confusion Matrix
- Grid Search, Random Search, AutoML — **GAP**

### GenAI / LLM (modern DS JDs)

- RAG, LLM Fine-Tuning, Prompt Engineering, LangChain, Agentic AI, LLMOps (in master)
- Vector DB, Pinecone, Weaviate, Chroma, FAISS — **GAP** unless evidence
- HuggingFace Transformers — **Transformers** in master; use full name for ATS

(per `resume_guide4.md` keyword tables §ML Frameworks through §Model Evaluation; xlsx DS baseline row above; master cross-check `Resume_update/JainamRajput_Resume.tex` Technical Skills)

## Bullet promotion rules

When a JD matches this role, surface bullets in this priority order (assuming evidence in master):

**Egor 4-step / XYZ** (per [`xyz-bullet-format.md`](../concepts/xyz-bullet-format.md) Rules 14–15): each bullet = problem modeled → named algorithms/stack → metric improved → **business/financial value**. Prefer revenue/ROI/campaign $ in Y when master has it.

1. **Always surface**: bullets with **quantified model or business outcomes** + named Python stack + at least one ML framework (PyTorch, TensorFlow, scikit-learn).
2. **Analytics / experimentation JD**: EDA, dashboards (Tableau, Power BI), A/B testing, SQL-heavy analysis, stakeholder metrics, engagement/KPI lifts.
3. **Applied / production DS JD**: RAG, LLM pipelines, deployment (Docker, cloud), automation ROI, pipeline latency or throughput — borrow [`ml-engineer.md`](./ml-engineer.md) Rules 1–2 for end-to-end ML.
4. **Research / methods JD**: NLP, deep learning architecture names, fine-tuning, novel methods, competition ranks, publications.
5. **MLOps-emphasis JD** (even under DS title): model deployment, monitoring, CI/CD for ML, serving scale — use MLE playbook promotion; demote pure dashboard bullets.
6. **Demote**: bullets with only "data analysis" or tool lists without metrics; Excel-only framing unless JD is analyst-tier.
7. **Drop unless space permits**: non-ML projects (e.g. pure BI dashboard) when JD is framework-heavy; weakest experience bullet per one-page discipline.

## Section priorities

- **Skills**: use the **8-category DS template** from [`skills-section-design.md`](../concepts/skills-section-design.md) §Rules-14 when JD is DS-titled; keep block to **4–5 lines** (guide2). Apply **assumed-package filter**: omit NumPy/Pandas/Matplotlib unless JD or xlsx triple-intersection requires them; prefer Git, AWS, Databricks, Airflow. Reorder by JD frequency.
- **Application channel**: mass-apply DS JDs (LinkedIn Quick Apply) → note plain Doc export in `diff_first` per [`ats-rules.md`](../concepts/ats-rules.md) Rules 20–21.
- **Projects**: primary lever for framework keywords (TensorFlow, PyTorch, NLP, RAG). Surface LLM/ML projects first; demote Tableau-only analytics project on ML-heavy JDs.
- **Education**: keep relevant coursework if JD mentions statistics/ML courses and Jainam is recent grad; drop on senior DS JDs.
- **Awards**: keep NASA / competition wins when JD values research or innovation signal.
- **Summary**: default **none** — see [`summary-headline.md`](../concepts/summary-headline.md). If user approves summary in `diff_first`, guide4 pattern: one line naming Machine Learning, Deep Learning, MLOps + Python, TensorFlow, PyTorch.

## Common mistakes to avoid

(DS-specific. Generic mistakes: [`common-mistakes.md`](../concepts/common-mistakes.md).)

1. **Analyst framing on a DS JD** — "Created reports and dashboards" without ML frameworks reads as Data Analyst, not Data Scientist. (per `resume_guide4.md` §Weak Example)
2. **Missing ML frameworks in Skills and bullets** — Python + Statistics + Excel alone fails ATS for DS roles. (per `resume_guide4.md` §Why it fails)
3. **Vague verbs** — "Worked with data", "Helped improve decisions", "Used Python for analysis". Replace with XYZ + frameworks + metrics. (per `resume_guide4.md` §Weak Example)
4. **Keywords only in Skills, not bullets** — frameworks must appear in Experience/Projects with outcomes. (per `resume_guide4.md` §Integration + [`keyword-mirroring.md`](../concepts/keyword-mirroring.md))
5. **Omitting MLOps on modern DS JDs** — when JD mentions deployment, Docker, monitoring, or MLOps, surface Docker/cloud/RAG production bullets; flag true gaps (Kubernetes, MLflow) honestly.
6. **Stuffing 60+ keywords** — guide lists 60+ terms; tailor **25–35** that match THIS JD and master evidence. (per `resume_guide4.md` FAQ)

## Rules for the tailoring agent

1. For JDs matching `aliases`, load this page after [`rules-extracted.md`](../rules-extracted.md). Use this keyword bank as the allowlist for DS-tailored Skills (intersect with master — never inject unsupported terms).
2. Aim for **25–35 collective keywords** across Skills + Experience + Projects that appear in the JD and are supported by master. Count during `diff_first`; do not pad Skills with GAP terms. (per `resume_guide4.md` TL;DR + FAQ)
3. In every rewritten bullet, pair **general + specific** where accurate: e.g. "machine learning models" + "Python" + "TensorFlow" / "PyTorch" in the same line. (per `resume_guide4.md` §Integration step 3–4)
4. Apply bullet promotion order (§ above) before rewriting. Reorder within roles for JD fit.
5. If JD title is Data Scientist but body reads like MLE (Kubernetes, model serving, p99 latency, Triton), **also** apply [`ml-engineer.md`](./ml-engineer.md) promotion rules and MLE Skills category order.
6. For GenAI/NLP DS JDs: load [`genai-llm-engineer.md`](./genai-llm-engineer.md) for promotion, Skills template, and audit — do not only apply DS analytics promotion.
7. Every top-3 JD must-have unsupported by master → **Gaps to discuss with Jainam** in diff — do not invent.
8. Default **no Summary section**; guide4 or guide2 2-sentence factual pattern only with explicit user approval in `diff_first`. Never passionate/hardworking/determined. (per [`summary-headline.md`](../concepts/summary-headline.md) Disagreements)
9. Run **Egor 4-step** pass on top-3 Experience/Projects bullets before ship; explicit model names (XGBoost, ARIMAX, etc.) + business tie. (per `resume_guide2.md` §Experience/Projects)

## Citations

- (per `resume_guide4.md` TL;DR — 25–35 keywords, top-10 list)
- (per `resume_guide4.md` §ML Frameworks through §Model Evaluation — full keyword tables)
- (per `resume_guide4.md` §Strong Example — bullet + Skills patterns)
- (per `resume_guide4.md` §Weak Example — failure modes)
- (per `resume_guide4.md` §Keyword Integration Strategy — steps 1–5)
- (per `resume_guide4.md` FAQ — MLOps necessity, project/research keywords)
- (per `Resume Power Packed Resource.xlsx` Sheet 2 — Data Scientist row)
- (per `power-packed-sheets.md` — xlsx vs guide4 superset policy)
- (per `resume_guide2.md` §Technical Skills — 4–5 line Skills, assumed-package filter)
- (per `resume_guide2.md` §Experience/Projects — 4-step bullets, financial impact)
- (per `resume_guide2.md` §The Resume at a glance — dual-format channel for mass apply)
