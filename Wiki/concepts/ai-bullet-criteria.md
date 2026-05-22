---
type: concept
sources: [resume_guide3.md]
last_updated: 2026-05-19
status: draft
---

# AI Bullet Criteria — The 5-Point Audit Framework

Sits alongside (not inside) [`xyz-bullet-format.md`](./xyz-bullet-format.md). **XYZ is the generic structural rule for all bullets; this is the content checklist for any bullet that touches AI, GenAI, LLM, automation, or agent work.** In 2025+, this is the dominant case — most of Jainam's bullets will need to pass this audit in addition to XYZ.

## Rules for the tailoring agent

1. Every bullet that touches AI/GenAI/LLM/automation/agent work MUST satisfy the 5 criteria below. A bullet that hits 3-of-5 is acceptable; 4-of-5 is strong; 5-of-5 puts the candidate in roughly the top 1% per Nate's framing. Hitting 0 means the bullet signals nothing and must be rewritten or dropped. (per `resume_guide3.md` §4 PM checklist + §5 Engineer checklist + §7 Ops checklist + §8 Generalist checklist — same 5 questions repeated across all 4 role audits)
2. **Criterion 1 — Name the model/tool with version.** `GPT-4.1`, `Claude 3.5`, `Claude 3.7`, `Gemini 2.5`, `Llama 4`, `LangChain`, `Pinecone`, `HuggingFace Transformers`. Not `LLM`, not `GPT`, not `chatbot`, not `AI`. The model family without the version is the new "I used Excel". (per `resume_guide3.md` §4 PM checklist #1; §5 Engineer checklist #2; §7 Ops checklist #1; §8 Generalist checklist #2)
3. **Criterion 2 — Describe what the AI actually did.** Pick a concrete verb for the AI's role: `summarized`, `classified`, `extracted`, `routed`, `tagged`, `drafted`, `triaged`, `embedded`, `retrieved`, `clustered`, `ranked`, `evaluated`. "Used GPT to improve X" fails this criterion; "Used GPT to summarize support tickets into JSON-shaped CRM notes" passes. (per `resume_guide3.md` §4 #2; §5 #1; §7 #2; §8 #1)
4. **Criterion 3 — Ground the task in product/business/user value.** Why did this matter? Retention, time saved, latency, accuracy, cost, decision support, compliance, throughput. A bullet that names a great AI artifact with no anchor to value is a Cat-2 Tool-Dumper (see [`common-mistakes.md`](./common-mistakes.md)). (per `resume_guide3.md` §4 #3; §5 implicit; §7 #4)
5. **Criterion 4 — Include a measurable or observable outcome.** Quantified > observed > directional. See [`quantification.md`](./quantification.md) for the metric hierarchy. For AI bullets, common measurable axes: accuracy/F1, hallucination rate, latency, hours saved, % manual work reduced, users reached, adoption count. Unknown number → ASK Jainam — never invent. (per `resume_guide3.md` §4 #4; §5 #4; §7 #3; §8 #4)
6. **Criterion 5 — Show judgment, constraint, or iteration.** This is what separates "ran a prompt" from "shipped a system": tradeoffs ("chose Claude over GPT for tone control"), fallbacks ("added human-handoff trigger on low confidence"), iteration ("tuned 4× to reduce missed items"), failure-aware design ("regex-validated function-calling output to catch hallucinations"). This is the criterion most often missed and the hardest to fake. (per `resume_guide3.md` §4 #5; §5 #5; §7 #5; §8 #3)
7. **Audit before write**: After drafting any AI bullet, run it through all 5 criteria. If it scores below 3, rewrite. If a criterion is missing because Jainam doesn't have the info, ASK before shipping the bullet. (per `resume_guide3.md` §4 + §5 + §7 + §8 closers — "Hit 3 out of 5, you're already stronger than most")
8. **Common-Mistakes interaction**: Bullets that fail multiple criteria almost always also map to one of the 9 categories in [`common-mistakes.md`](./common-mistakes.md). Use the criteria to *audit*, the categories to *classify*. If a bullet fails Criteria 1+2, it's likely a Cat-2 Tool-Dumper or Cat-4 Undersold Real Work. If it fails Criterion 5, it's likely a Cat-9 Prompt-as-Product Illusion.

## Synthesis

Nate's framework is the same 5 questions repeated across PM, Engineer, Ops, and Generalist sections (`resume_guide3.md` §4, §5, §7, §8). Each section's checklist phrases them slightly differently for the role's domain, but the underlying schema is identical. That repetition is the evidence this is a *role-independent* AI-bullet rubric, not a role-specific one — which is why this lives in `concepts/` rather than getting duplicated across role pages.

The criteria interlock with the structural rules:

- **Criterion 1 (model+version)** lives in the Z clause of [`xyz-bullet-format.md`](./xyz-bullet-format.md) and reinforces [`keyword-mirroring.md`](./keyword-mirroring.md)'s model-version rule.
- **Criterion 2 (what AI did)** is the verb-and-object of the Z clause.
- **Criterion 3 (product/business value)** is the X (outcome) of XYZ.
- **Criterion 4 (measurable outcome)** is the Y (metric) of XYZ — see [`quantification.md`](./quantification.md).
- **Criterion 5 (judgment)** is the *signal layer* that XYZ alone doesn't enforce. This is the criterion that distinguishes "shipped a system" from "ran a prompt".

The judgment criterion is the most operationally important. Recruiters and hiring managers in 2025+ are flooded with AI-mentioning resumes; the differentiator is no longer *whether* you used AI but *how thoughtfully*. A bullet that names a fallback, a tradeoff, a model comparison, or a failure-mode design choice immediately signals the candidate has shipped real systems and not just toy prototypes.

The schema's primary target is DS/ML/AI engineering, where this becomes especially load-bearing for **GenAI/LLM JDs** — see [`../roles/genai-llm-engineer.md`](../roles/genai-llm-engineer.md) for promotion rules, exemplars, and the system-level checklist. Classic MLE (training/serving/infra) → [`../roles/ml-engineer.md`](../roles/ml-engineer.md).

## Examples

**5-of-5 bullet (strong):**

> "Built GPT-4.1 + LangChain RAG pipeline over 12K internal HR docs to answer Slack-asked policy questions; added hybrid search + human-handoff fallback after 2-week eval showed 18% confident-but-wrong on edge cases; reduced HR-team inbound 35% while keeping P0-policy answers behind manual review."

Checklist: ✅ model+version (GPT-4.1, LangChain), ✅ what AI did (answer policy questions), ✅ grounded value (reduced HR inbound), ✅ measurable outcome (35% reduction, 18% confident-but-wrong baseline), ✅ judgment (hybrid search, human-handoff fallback, kept P0 questions manual).

**3-of-5 bullet (acceptable):**

> "Built GPT-4.1 ticket summarizer that auto-fills CRM notes; reduced manual documentation by 60%."

Checklist: ✅ model+version, ✅ what AI did (summarize), ❌ grounded value (implied not stated), ✅ measurable outcome (60%), ❌ judgment (no tradeoff/fallback/iteration shown). Acceptable but rewritable — add "tuned prompt 3× against analyst-written reference summaries" or "added fallback to original transcript on low confidence" to hit 4-of-5.

**1-of-5 bullet (rewrite or drop):**

> "Used LLMs to improve support workflows."

Checklist: ❌ model+version (`LLMs` is not a model), ❌ what AI did, ❌ grounded value, ❌ measurable outcome, ❌ judgment. This is a Cat-4 Undersold Real Work bullet (see [`common-mistakes.md`](./common-mistakes.md)). Either dig in with Jainam for the specifics and rewrite, or drop.

**Side projects that signal AI fluency** (per `resume_guide3.md` §8 Generalist + role-specific sections — useful when Jainam's master has weak AI-side-project coverage):

- **Multi-Model Comparison memo** — pick a real task (e.g., summarize a 10-page policy doc), run it through GPT-4.1 / Claude 3.5 / Gemini 2.5, document accuracy + tone + error patterns. Hits all 5 criteria naturally.
- **Eval Framework for an LLM Use Case** — pick a use case, build a labeled test set, score 2+ models. Strong on judgment + measurable outcome.
- **Workflow Rebuilder** — take a manual workflow (meeting notes → action items → Notion), automate with LLM + no-code. Strong on grounded value + measurable outcome.
- **Public-Facing AI Tool** — ship a small Replit/Streamlit tool, even with <500 users. The fact of shipping signals judgment and ownership.
- **Applied AI in a Domain** — pick a domain task (legal-doc parsing, finance-report extraction, ML-paper summarization) and ship something narrow. Depth > breadth.

The criteria are domain-agnostic, so these projects work whether Jainam targets MLE, DS, AI engineer, or applied research.

## Disagreements

None yet. `resume_guide3.md` is the sole source. Adjacent concepts ([`xyz-bullet-format.md`](./xyz-bullet-format.md), [`quantification.md`](./quantification.md)) corroborate Criteria 1-4 indirectly; only Criterion 5 (judgment) is new and not yet cross-validated. Revisit after `swe_resume.md` and `resume_guide4.md` are ingested — both likely touch on judgment-signaling.

## Citations

- (per `resume_guide3.md` §4 "PM Resume Audit: 5-Point Checklist")
- (per `resume_guide3.md` §5 "Engineering Resume Audit: 5-Point Checklist")
- (per `resume_guide3.md` §7 "Ops Resume Audit: 5-Point Checklist")
- (per `resume_guide3.md` §8 "Generalist Resume Audit: 5-Point Checklist")
- (per `resume_guide3.md` §10 closer: "your resume isn't just a list of tools. It's a record of how you think.")
