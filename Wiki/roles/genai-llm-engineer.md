---
type: role
sources: [resume_guide.md, resume_guide3.md, resume_guide4.md]
last_updated: 2026-05-22
status: draft
aliases: [
  AI Engineer,
  Applied AI Engineer,
  GenAI Engineer,
  Generative AI Engineer,
  LLM Engineer,
  LLM Application Engineer,
  AI/ML Engineer,
  Machine Learning Engineer (LLM),
  MLE (GenAI),
  AI Software Engineer,
  AI Platform Engineer,
  Agent Engineer,
  Agentic AI Engineer,
  NLP Engineer,
  RAG Engineer
]
---

# GenAI / LLM Engineer — Tailoring Playbook

Primary playbook when the JD centers on **LLMs, RAG, agents, prompt systems, evals, or production GenAI** — even if the title says "AI Engineer", "LLM Engineer", or "GenAI Engineer". For classic **ML training/serving/infra** without LLM emphasis, use [`ml-engineer.md`](./ml-engineer.md). For **analytics/EDA/statistics-first** DS roles, use [`data-scientist.md`](./data-scientist.md).

> **Jainam fit**: Master already has strong GenAI signal (Deloitte agentic workflows, eval pipeline, LangChain/DSPy/Azure OpenAI, RAG + GPT-3.5, SEC LLM+regex project). This page optimizes promotion and keyword mirroring for the high volume of AI-engineer JDs.

> **xlsx note**: No dedicated GenAI/LLM row in Sheet 2. For MLOps/production terms (Docker, Kubernetes, MLflow, SageMaker, Airflow), apply the **Machine Learning Engineer** row from [`power-packed-sheets.md`](../sources/power-packed-sheets.md) via [`ml-engineer.md`](./ml-engineer.md). LLM/RAG/agent terms come from this page's keyword bank + [`resume_guide4.md`](../sources/ds-keywords-2026.md) overlap.

## Keyword bank

Only list terms Jainam can defend from master or tailored bullets. **GAP** = common in JDs but not yet on master — surface in `diff_first`, never invent.

### Languages & core ML

- Python, SQL (always)
- PyTorch, TensorFlow, scikit-learn, HuggingFace Transformers (master ML line)
- Deep Learning, Machine Learning, NLP (methodology terms when JD uses them)

### LLM models & APIs (use versions from master)

- Azure OpenAI, OpenAI API
- GPT-3.5 (Nimbusnext RAG bullet — upgrade to GPT-4.x in bullet only if Jainam confirms)
- Groq, Groq LLM (SEC project)
- Claude 3.5, Claude 3.7, GPT-4.1, Gemini 2.5 — **GAP** unless Jainam used them; do not swap in for master evidence
- Anthropic API, Cohere, AWS Bedrock — **GAP**
- Llama 3, Llama 4 — **GAP**

### Orchestration & application frameworks

- LangChain (master)
- DSPy (master)
- LlamaIndex — **GAP**
- HuggingFace Transformers, Transformers (master)
- Prompt Engineering, Prompt Tuning (master / JD terms)

### RAG, retrieval & agents

- RAG, Retrieval-Augmented Generation (master)
- Agentic AI, AI Agents, Multi-Agent Systems (master — Deloitte agentic bullets)
- Context Engineering (master intern bullet)
- Vector Database, Embeddings — **GAP** as named tools (Pinecone, Weaviate, Chroma, FAISS) unless Jainam adds evidence
- Semantic Search, Hybrid Search — use only if bullet supports
- Function Calling, Tool Use — **GAP** unless bullet describes it

### Fine-tuning & model adaptation

- LLM Fine-Tuning, Fine-Tuning (master Skills)
- LoRA, QLoRA, PEFT — **GAP** unless project evidence
- RLHF, DPO — **GAP**

### Evals, safety & reliability

- LLM Evaluation, Model Evaluation, Eval Pipeline (master — Deloitte 4-dimension eval)
- LLMOps (master)
- Hallucination Detection, Guardrails — promote if bullet mentions validation/regex/consistency checks
- A/B Testing for ML, Model Monitoring — when JD asks production discipline

### MLOps & production

- Docker (master)
- CI/CD, CI/CD for ML (eval pipeline is CI-integrated — mirror when JD asks)
- Model Deployment, Model Serving — **GAP** as explicit terms unless rewritten from deployment bullets
- Kubernetes — **GAP**
- MLflow, Weights & Biases — **GAP**
- REST APIs, FastAPI, Flask — **GAP**

### Cloud & observability

- Azure, Azure Application Insights (master)
- AWS, AWS SageMaker — AWS in master; SageMaker **GAP**
- GCP Vertex AI — **GAP**
- Databricks, Snowflake, Airflow — in master for data-heavy AI platform JDs

### Domain patterns (mirror JD verbatim when accurate)

- Document Q&A, Chatbot, Copilot, Internal Tools Automation
- Structured Extraction, JSON Output, Regex Validation (SEC hybrid pipeline)
- Token Optimization, Latency Reduction, Cost Reduction (Deloitte agentic metrics)

(per `resume_guide.md` §2.7 GenAI; `resume_guide3.md` §5 Engineer; `resume_guide4.md` NLP/MLOps tables; master `JainamRajput_Resume.tex`)

## Master bullets — promotion map

Use these identifiers when reordering in `diff_first`:

| Priority | Master source | Why for GenAI JDs |
|----------|---------------|-------------------|
| P0 | Deloitte DS — agentic workflow (35% latency, 42% token cost, parallel execution) | Agents + production optimization |
| P0 | Deloitte DS — CI-integrated eval pipeline (4 dimensions) | LLM evals — rare differentiator |
| P1 | Deloitte intern — accuracy 0.19→0.57, LangChain/DSPy/Azure OpenAI | Prompt systems + measurable lift |
| P1 | Nimbusnext — RAG chatbot, GPT-3.5, LangChain, 40% hours saved | Classic RAG production story |
| P1 | Project — SEC Earnings Fact-Checker (hybrid LLM+regex, Groq) | Structured output + domain RAG |
| P2 | Deloitte intern — context engineering / agent pipeline | Supporting agent narrative |
| P2 | Deloitte DS — Application Insights telemetry | Production observability |
| P3 | NASA award — Generative AI analytics | Innovation signal; demote on pure eng JDs |
| Demote | Nimbusnext — chart generation only | Weak GenAI signal |
| Demote | Restaurant Tableau/Power BI project | Analytics, not LLM — drop first on one-page squeeze |

## Bullet promotion rules

1. **Always surface first**: agentic/LLM production bullets with **latency, cost, accuracy, or eval metrics** (P0–P1 above).
2. **RAG-heavy JD**: lead with Nimbusnext RAG + SEC hybrid pipeline; add retrieval/chunking language only if truthful.
3. **Evals / quality JD**: lead with Deloitte 4-dimension eval pipeline; mirror JD terms (`LLM evaluation`, `offline eval`, `human-in-the-loop`).
4. **Agent / copilot JD**: lead with Deloitte parallel agentic workflow + context-engineering intern bullet; use **Agentic AI** in Skills.
5. **Prompt engineering JD**: lead with DSPy/LangChain/Azure OpenAI accuracy lift; name **Prompt Engineering**, **DSPy** verbatim.
6. **Fine-tuning JD**: surface master **LLM Fine-Tuning** in Skills only if Jainam has evidence — else **GAP** for LoRA/PEFT.
7. **Platform / MLOps JD**: add Docker, Azure, Application Insights, CI-integrated eval; borrow deployment promotion from [`ml-engineer.md`](./ml-engineer.md).
8. **Demote**: pure BI/dashboard bullets; generic "used AI" without model name or metric.
9. **Drop unless space**: non-AI coursework bullets; weakest non-LLM experience line.

Every LLM-touching bullet: **XYZ** + [`ai-bullet-criteria.md`](../concepts/ai-bullet-criteria.md) (≥4/5) + **system-level checklist** below.

## Skills section template (GenAI JD)

Use Jake's single `\item`, **6-line GenAI-first** order (merge if one-page tight):

```latex
\textbf{Languages}{: Python, SQL} \\
\textbf{LLM / GenAI}{: Azure OpenAI, RAG, Agentic AI, LLM Fine-Tuning, Prompt Engineering, LLMOps} \\
\textbf{Frameworks}{: LangChain, DSPy, HuggingFace Transformers, PyTorch} \\
\textbf{MLOps \& Production}{: Docker, CI/CD, Azure Application Insights} \\
\textbf{Cloud \& Data}{: Azure, AWS, Databricks, Airflow, Snowflake} \\
\textbf{Methods}{: NLP, Deep Learning, Model Evaluation, A/B Testing}
```

Drop Cloud/Data lines on pure application-engineer JDs. Add **GAP** terms only after Jainam confirms (e.g. Pinecone, Kubernetes).

(per [`skills-section-design.md`](../concepts/skills-section-design.md) — GenAI variant; DS 8-category template not default here)

## Gold-standard bullet patterns

Adapt with Jainam's real numbers. Each pattern targets **5/5** on the AI-bullet audit.

- **Agentic workflow + cost/latency**: parallelized agent graph, quantified p95 or wall-clock and token spend.
- **Eval pipeline**: multi-metric offline eval, CI gate, dimension names (accuracy, consistency, etc.).
- **Prompt optimization system**: baseline→after metric, named stack (DSPy, LangChain, Azure OpenAI).
- **Production RAG**: retrieval stack, automation ROI, GPT-3.5 or confirmed version.
- **Hybrid LLM + deterministic guardrails**: regex/schema validation, error-rate reduction (SEC-style).
- **Model comparison / routing**: only if Jainam has evidence — else GAP.

Full exemplar set (from `resume_guide3.md` §5): see **Appendix** at bottom of this page (moved from `ml-engineer.md`).

## System-level thinking checklist

Hit **≥2** per LLM bullet on production-leaning JDs:

- [ ] **Evals** — labeled set, multi-metric, CI or regression gate
- [ ] **Fallbacks** — human review, baseline model, no-LLM path on low confidence
- [ ] **Retries / rate limits** — backoff, throttling, queueing
- [ ] **Latency / cost** — ms, tokens/request, $/year saved
- [ ] **Monitoring** — Application Insights, audit logs, drift/hallucination tracking
- [ ] **Guardrails** — regex, schema validation, cherry-pick flags, reference grounding
- [ ] **Scale** — files processed, users, requests, documents indexed
- [ ] **Model judgment** — why Azure OpenAI vs Groq; why hybrid LLM+regex
- [ ] **Iteration** — prompt versions, workflow redesign, eval-driven changes

(per `resume_guide3.md` §5)

## Common mistakes to avoid

(GenAI-specific. Also run [`common-mistakes.md`](../concepts/common-mistakes.md) and [`sounding-human-anti-ai-detection.md`](../concepts/sounding-human-anti-ai-detection.md).)

1. **"Used LLMs" / "AI-powered"** without model version or action — fails audit Criterion 1–2.
2. **LangChain + RAG listed with no outcome** — tutorial clone; add metric + eval or guardrail.
3. **Repeating "Built X using LangChain"** on every bullet — rhythm flag; vary verbs and structure.
4. **Vector DB name-dropping** (Pinecone) without retrieval evidence — GAP or drop.
5. **Ignoring evals** when Jainam has a real eval pipeline — under-selling vs other AI applicants.
6. **Swapping GPT-3.5 → GPT-4** without Jainam confirmation — truthfulness violation.
7. **MLE framing** (distributed training, K8s) on application-focused AI Engineer JD — wrong playbook.

## Rules for the tailoring agent

1. If JD title or top-3 must-haves match `aliases` OR name **LLM, RAG, GenAI, agents, prompt, LangChain, fine-tuning, vector**, load this page **before** `ml-engineer.md`.
2. Apply **master bullets — promotion map** before rewriting; P0 bullets should be first under current role when possible.
3. Run **25–35 keyword budget** (per [`keyword-mirroring.md`](../concepts/keyword-mirroring.md)) with GenAI keyword bank; prioritize JD must-haves in Skills + bullet Z-clauses.
4. **Skills**: use GenAI 6-line template; put **LLM / GenAI** and **Frameworks** lines first; never list Pinecone/Kubernetes/etc. without evidence.
5. **Projects**: SEC Fact-Checker above Tableau analytics project; NASA GenAI award if space and JD values innovation.
6. **Every LLM bullet**: XYZ + AI-bullet audit ≥4/5 + checklist ≥2 items; ask Jainam before adding metrics or model versions not in master.
7. **Title says "ML Engineer" but JD is LLM-heavy**: use this page for promotion/Skills; use `ml-engineer.md` only for infra/training gaps.
8. **Title says "Data Scientist" but JD is LLM-heavy**: use this page first; keep DS keyword bank from [`data-scientist.md`](./data-scientist.md) for analytics terms only.
9. Pre-ship: Common Mistakes → Anti-AI-Detection → one-page cut (demote Tableau project before dropping P0 LLM bullets).

## Appendix — GenAI bullet exemplars (reference rewrites)

From `resume_guide3.md` §5 — structural templates; replace numbers/stacks with Jainam's evidence.

- **Hybrid RAG + routing + fallback**: *"Built hybrid RAG chatbot on Gemini 2.5 + LangChain over 12K docs; routed between vector retrieval and pre-written summaries by query class, reducing hallucinations 40% vs embeddings-only baseline."*
- **Eval framework across models**: *"Built eval framework comparing Gemini 2.5 vs GPT-4.1 on internal Q&A; improved match rate 68%→89% via prompt tuning; selected Gemini for lower edge-case hallucination."*
- **Function-calling agent**: *"Built GPT-4.1 agent with function calling for Slack→webhook tooling; retries, rate limits, failure recovery, audit logs."*
- **Production RAG + chunking**: *"Engineered RAG pipeline with text-embedding-3-small; +31% retrieval accuracy via chunking and deduped vector slices."*
- **Guardrailed extraction**: *"Claude 3.5 + function calling for PDF structured extract; regex validation guardrails; errors 14%→2%."*
- **Prompt-chain debugging**: *"Debugged multi-step Llama RAG pipeline; −22% critical errors via token-level stop-loss filters."*

## Citations

- (per `resume_guide.md` §2.7 — GenAI/LLM in stack for modern roles)
- (per `resume_guide3.md` §5 — rising bar, engineer mistakes, strong bullets, 5-point audit, system-level thinking)
- (per `resume_guide3.md` §9 — anti-detection / verb rhythm)
- (per `resume_guide4.md` — NLP, Transformers, BERT/GPT, MLOps, Model Deployment keywords)
- (per [`ai-bullet-criteria.md`](../concepts/ai-bullet-criteria.md))
- (per master `JainamRajput_Resume.tex` — Deloitte agentic, eval, DSPy, RAG, SEC, Skills block)
