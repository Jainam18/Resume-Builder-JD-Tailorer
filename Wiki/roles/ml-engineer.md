---
type: role
sources: [resume_guide.md, resume_guide3.md, resume_guide4.md, Resume Power Packed Resource.xlsx, resume_guide2.md]
last_updated: 2026-05-22
status: draft
aliases: [Machine Learning Engineer, MLE, ML Engineer, Sr. ML Engineer, Senior MLE, Staff MLE, SDE - Machine Learning, Software Engineer (Machine Learning), Software Engineer - Machine Learning, Applied Machine Learning Engineer, ML SWE]
---

# ML Engineer — Tailoring Playbook

The default playbook for any JD that primarily asks for production ML work — model training + serving + monitoring, ML systems, ML infra, or applied ML at scale.

> **Role routing**: **GenAI/LLM-heavy JDs** (AI Engineer, LLM Engineer, RAG, agents) → [`genai-llm-engineer.md`](./genai-llm-engineer.md) first. **Analytics DS JDs** → [`data-scientist.md`](./data-scientist.md). **DS title + MLOps body** or **MLE training/serving/infra** → this page (+ `data-scientist.md` keyword bank if needed). **Bullet shape** for all routes: XYZ + Egor 4-step (problem → tech → metric → business value) per [`xyz-bullet-format.md`](../concepts/xyz-bullet-format.md).

## ATS baseline row (xlsx Sheet 2)

Verbatim **Machine Learning Engineer** row from `Resume Power Packed Resource.xlsx`:

`Python, TensorFlow, PyTorch, Scikit-learn, Keras, Docker, Kubernetes, MLflow, Kubeflow, Apache Airflow, Spark, AWS SageMaker, Azure ML, Jupyter, FastAPI`

Apply triple-intersection (JD ∩ row ∩ master) per [`keyword-mirroring.md`](../concepts/keyword-mirroring.md) Rule 24. **GAP in master** unless evidence: Kubernetes, MLflow, Kubeflow, AWS SageMaker, FastAPI, Keras (if only PyTorch used).

## Keyword bank

Only the keywords below should be considered for a Jainam MLE-tailored resume. Anything not on this list either needs to be added to master with evidence first, or surfaced as a **GAP** during tailoring.

**Languages**
- Python (always)
- SQL (always)
- C++ / Java / Go — **GAP** unless Jainam adds evidence; some FAANG MLE roles require systems-language fluency

**ML/DL frameworks**
- PyTorch
- TensorFlow / Keras
- scikit-learn
- XGBoost / LightGBM
- HuggingFace Transformers
- ONNX (model interchange)

**Data & feature engineering**
- Pandas, NumPy
- Spark / PySpark
- Apache Beam — **GAP** unless evidence
- Feature stores (Feast, Tecton) — **GAP** unless evidence
- Pandas, Polars
- Snowflake / BigQuery / Redshift

**MLOps / Serving / Cloud**
- MLflow
- Airflow / Prefect / Dagster
- Docker
- Kubernetes — **GAP** at Jainam's stage unless evidence; very commonly asked
- AWS SageMaker / GCP Vertex AI / Azure ML
- AWS Bedrock / Vertex AI Model Garden (for managed LLM serving)
- Triton / TorchServe / TF Serving — **GAP** unless evidence
- Ray / Ray Serve — **GAP** unless evidence

**GenAI / LLM** — for LLM-first JDs use the expanded bank in [`genai-llm-engineer.md`](./genai-llm-engineer.md). Core MLE overlap: PyTorch, HuggingFace Transformers, fine-tuning, RAG, Docker, cloud ML.

**Statistics / methods (for the ML-research-leaning JDs)**
- A/B testing
- Causal inference
- Bayesian methods
- Distributed training (DDP, FSDP, DeepSpeed) — **GAP** unless evidence

**System design / production**
- Low-latency serving (p95/p99 targets)
- Model monitoring (drift, staleness, performance)
- CI/CD for ML
- Feature pipelines

(per `resume_guide.md` §2.6 Rishabh on end-to-end ML lifecycle, §2.7 Thang on GenAI, §2.5 on system design; Skills-section render rules in [`../concepts/skills-section-design.md`](../concepts/skills-section-design.md))

## Bullet promotion rules

When a JD matches this role, surface bullets in this priority order (assuming evidence exists in master):

1. **Always surface**: any bullet showing end-to-end ML ownership (data → train → deploy → monitor). This is the single most-asked-for signal per Rishabh (§2.6).
2. **Surface if JD emphasizes scale/production**: bullets with quantified latency (p95/p99 ms), throughput (req/s, GB/day), or DAU/MAU served.
3. **Surface if JD emphasizes research**: bullets naming novel methods, ablations, papers, Kaggle competitions, or competitive ranks.
4. **Surface if JD emphasizes leadership**: bullets showing mentorship, cross-functional alignment, or unblocking other engineers (per §2.1 + §2.2).
5. **GenAI/LLM emphasis**: defer to [`genai-llm-engineer.md`](./genai-llm-engineer.md) promotion map — this page only surfaces LLM bullets when JD is mixed MLE+infra without a dedicated AI Engineer title.
6. **Demote**: pure analytics/dashboard bullets (those belong on a Data Scientist or Data Analyst tailoring, not MLE).
7. **Drop unless space permits**: bullets describing tools without outcomes; coursework-style bullets; non-ML side projects.

## Section priorities

- **Education**: keep "Relevant coursework" ONLY if it includes ML/DL/distributed-systems courses AND Jainam is <2 years post-grad. Drop on senior MLE JDs.
- **Projects**: critical lever. Surface 2–3 projects max. Each project bullet must include the tech stack inline (Yu-Sheng's rule, §2.6). Hide the weakest project if space tight.
- **Skills order**: `Languages → ML/DL → Data → MLOps/Cloud → Tools`. Promote ML/DL above Languages if JD is very framework-specific (e.g., "PyTorch-first team").
- **Awards & Leadership**: include only if ML-relevant (e.g., Kaggle rank, ML hackathon win, NeurIPS workshop accept). Otherwise omit per §5.4.4.

## Common mistakes to avoid

(MLE-specific. Generic AI/GenAI mistakes — the 9-category taxonomy — now live in [`../concepts/common-mistakes.md`](../concepts/common-mistakes.md). Apply both filters when tailoring an MLE JD with AI keywords.)

1. **Listing only one ML framework.** If Jainam has only TensorFlow on master, the resume looks one-dimensional. Spend a day adding PyTorch competence so both can land truthfully. (per `resume_guide.md` §2.6 Thang)
2. **Framing ML work as tool-listing instead of problem-solving.** A bullet that says "Used PyTorch and HuggingFace" is weaker than "Built an NLP document-retrieval suite that cut average search time from 4 min to 12 sec, using HuggingFace Transformers fine-tuned on 50K labeled queries." Always lead with the problem, then the method. (per `resume_guide.md` §5.1 Yahia; also [`../concepts/common-mistakes.md`](../concepts/common-mistakes.md) Cat 2 Tool-Dumper)
3. **Generic "data scientist" framing for an MLE JD.** MLE recruiters want to see deployment, serving, monitoring, scale. Pure modeling-without-production bullets read as a DS profile and miss the role. (per `resume_guide.md` §2.6 implicit — "Highlight your expertise across the entire ML lifecycle")
4. **GenAI/LLM JD misrouted to MLE.** If JD title is AI Engineer / LLM Engineer / heavy RAG+agents, switch to [`genai-llm-engineer.md`](./genai-llm-engineer.md) — do not apply MLE-only promotion. (per Jainam pipeline decision 2026-05-22)
5. **Vanity metrics without business hook.** "Improved accuracy by 12%" is weaker than "Improved accuracy by 12%, which translated to a 4% lift in conversion." Connect engineering metrics to user/business outcomes when possible. (per `resume_guide.md` §1 Tip #6 Rishabh)

(GenAI-specific mistakes, exemplars, and system checklist → [`genai-llm-engineer.md`](./genai-llm-engineer.md).)

## Rules for the tailoring agent

1. For any JD matching one of the `aliases` above, load this page first (after [`../rules-extracted.md`](../rules-extracted.md)) and treat its keyword bank as the master allowlist for the Skills section.
2. Apply the bullet promotion order above before doing any rewriting. The reorder itself is half the tailoring.
3. Confirm Jainam's master credibly supports each top-3 must-have skill from the JD. For every must-have not supported, add a "Gaps to discuss with Jainam" entry — do NOT silently invent.
4. For senior MLE JDs (`Sr.`, `Staff`, `Principal`, `Lead`), additionally:
   a. Promote leadership / mentorship / system-design bullets to the top of each role.
   b. Drop "Relevant coursework" from Education entirely.
   c. Drop GPA from Education unless it's a competitive-flagship signal AND the role is research-heavy.
   d. Surface awards/publications more prominently.
   (per `resume_guide.md` §2.1 leadership + §2.5 system design + §5.4.3 education DON'T list)
5. **GenAI/LLM-heavy JDs**: load [`genai-llm-engineer.md`](./genai-llm-engineer.md) and follow its rules; do not duplicate GenAI logic here.
6. **Before shipping the tailored `.tex`**: run all bullets through [`../concepts/common-mistakes.md`](../concepts/common-mistakes.md) 9-category filter and [`../concepts/sounding-human-anti-ai-detection.md`](../concepts/sounding-human-anti-ai-detection.md) anti-AI-detection filter. Both run AFTER structural compliance (XYZ + quantification + ATS) is confirmed.
7. For Google MLE specifically (non-LLM-primary): emphasize end-to-end ML ownership and quantified business impact (per Rahul resume insights, §3.1). For Apple: emphasize problem-solving framing of ML in non-ML roles (Mark resume insights, §3.2). For Meta-class senior roles: emphasize leadership + cross-functional + quantified user-facing metrics (Yeshua resume insights, §3.3).
8. For Waymo / autonomous-systems / ML-tooling JDs: emphasize detailed tech stack per project + extracurricular ML signals (published articles, OSS) as Yu-Sheng's resume did (§3.5).
9. If JD title is **Data Scientist** but must-haves are production/MLOps (Kubernetes, model serving, CI/CD for ML), apply this page's promotion rules and [`data-scientist.md`](./data-scientist.md) keyword bank jointly — do not use analytics-only promotion.

## Citations

- (per `resume_guide.md` §2 entire section — 7 key MLE skills)
- (per `resume_guide.md` §3 — insights from 6 real example resumes)
- (per `resume_guide.md` §5.1 — JD-first tailoring workflow + Yahia quote on problem-solving framing)
- (per `resume_guide.md` §5.4.2 — Work experience DOs/DON'Ts, including "include programming language and ML libraries")
- (per `resume_guide.md` §5.4.3 — Education DON'Ts for senior candidates)
- (per `resume_guide.md` §5.4.4 — Awards & Leadership inclusion criteria)
- (per `resume_guide3.md` §5 "What AI Work Looks Like on a Resume — Engineers" — entire section: thesis on rising bar, common engineering mistakes, strong-bullet rewrites, 4 high-signal project ideas, 5-point engineer audit checklist)
- (per `resume_guide3.md` §9 — anti-AI-detection mechanics applied to bullet-level verb choice and rhythm)
- (per `resume_guide4.md` §DS vs Data Scientist — shared keyword bank with DS/MLE/AI Researcher; analytics vs production emphasis differs by role page)
- (per `Resume Power Packed Resource.xlsx` Sheet 2 — Machine Learning Engineer row)
- (per `power-packed-sheets.md` — MLE baseline row and GAP policy)
- (per `resume_guide2.md` §Experience/Projects — 4-step bullet framework; cross-applies to MLE bullets via `xyz-bullet-format.md`)
