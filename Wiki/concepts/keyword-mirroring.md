---
type: concept
sources: [resume_guide.md, resume_guide3.md, swe_resume.md, resume_guide4.md, techinterviewhandbookguide.md, Resume Power Packed Resource.xlsx]
last_updated: 2026-05-22
status: stable
---

# Keyword Mirroring

How to surface JD vocabulary in the resume without keyword-stuffing.

## Rules for the tailoring agent

1. Before any tailoring edit, read the JD end-to-end and extract: must-have skills, nice-to-haves, named tools/frameworks, recurring verbs, and seniority signals. Mirror these tokens — with **exact casing** — into the tailored resume only where Jainam's master content can credibly support them. (per `resume_guide.md` §5.1: "Take note of the language used in the job description so you can, where appropriate, match specific verbs and phrases")
2. Match JD verbs in the Experience section verb openers when factually accurate. If JD says "design distributed systems", a bullet describing the same work should open with "Designed", not "Built" or "Created". (per `resume_guide.md` §5.4.2 DO list: "Study the language of the job description and where appropriate, match it")
3. Surface JD-named tools/libraries in the Skills section IF AND ONLY IF Jainam has credible evidence of using them. Never inject a keyword unsupported by master. (per `resume_guide.md` §1 Tip #7 AND §6 checklist; reinforced by `.cursor/rules/resume-builder.mdc` Hard Constraint #3 on truthfulness)
4. Surface JD-named tools in Experience/Project bullet Z-clauses where they were actually used. Don't relegate tool names exclusively to the Skills section — bullets carry more weight with humans. (per `resume_guide.md` §2.6 Yu-Sheng: "Try your best to mention the relevant tech stack in detail")
5. Do NOT keyword-stuff. The skills section is for "necessary skills, tools, and technologies" — not a token dump. Listed verbatim: "You don't want to jam your resume full of keywords". (per `resume_guide.md` §1 Tip #7)
6. Do NOT include lots of buzzwords just for the sake of it inside bullets. A bullet that names 7 tools to game ATS reads as noise to humans. (per `resume_guide.md` §5.4.2 DON'T list: "Include lots of buzzwords just for the sake of it")
7. Research company values and weave them in subtly (e.g., a "build social value" volunteer line under Interests for Meta). Don't fake values; reorder/promote existing content. (per `resume_guide.md` §5.1: "Research the company. For example, imagine you're targeting a machine learning engineer role at Meta. Meta has 6 core values, so you'd want to make sure that your resume transmits these values too")
8. Casing matters: `PyTorch` not `pytorch`, `TensorFlow` not `tensorflow`, `SageMaker` not `sagemaker`. The ATS may match case-insensitively but the recruiter scanning skim-mode will not. (per `.cursor/rules/resume-builder.mdc` Hard Constraint — schema-level; compatible with `resume_guide.md` §1 Tip #7)
9. **For AI/GenAI/LLM tools, name the specific model version, not just the family.** `GPT-4.1` not `GPT-4` not `GPT`. `Claude 3.5` or `Claude 3.7` not `Claude`. `Gemini 2.5` not `Gemini`. `Llama 4` not `Llama`. Model version is now a credibility signal that recruiters and hiring managers pattern-match — "used GPT" reads in 2025+ the way "used the internet" read in 2010. (per `resume_guide3.md` §4-§8 — every "strong bullet" example names a specific version; §5 thesis: "In 2023, it was enough to say you'd built something with GPT. In 2024, the bar is higher.")
10. **Same model-version rule applies to LLM tooling**: `LangChain` (preferred over `langchain`), `LlamaIndex`, `Pinecone`, `Weaviate`, `Chroma`, `FAISS`, `HuggingFace Transformers`, `OpenAI API`, `Anthropic API`, `Bedrock`, `Vertex AI Model Garden`. Exact casing per [`skills-section-design.md`](./skills-section-design.md) §Rules-6. (per `resume_guide3.md` — tool-name examples used consistently throughout)
11. **Weight repeated JD terms**: if a concept appears 3× in the JD it outranks a one-off mention. Allocate bullet rewrites and Skills ordering accordingly. (per `swe_resume.md` "Tailoring" step 1)
12. **Separate must-haves from nice-to-haves / filler**: focus tailoring energy on top-of-JD requirements; ignore filler like "strong communication skills" unless Jainam has a concrete bullet to support it. (per `swe_resume.md` steps 2–4)
13. **Identify the core hiring problem** and mirror that language: "own the data pipeline" → reliability/ownership signals; "scale to 10× users" → performance/system-design signals. (per `swe_resume.md` step 3)
14. **Maintain role-type resume variants** (e.g. front-end IC vs tech-lead vs AI-project highlight) rather than tailoring every application — but still mirror each target JD's top terms within the chosen variant. (per `swe_resume.md` "Tailoring Your Resume")
15. **LLM JD triage trick** (optional): ask an LLM for top 10 JD concepts + gap analysis vs master — use output as tailoring checklist, not as auto-written bullets. (per `swe_resume.md` "A quick trick")
16. **DS/MLE keyword budget**: aim for **25–35 highly relevant keywords** that match the specific JD — counted **collectively** across Skills, Experience bullets, and Projects, not crammed into Skills alone. (per `resume_guide4.md` TL;DR + FAQ)
17. **Pair general + specific terms** in the same bullet when both are accurate: e.g. "machine learning models" + "Python" + "TensorFlow" — not generic "ML work" without framework names. (per `resume_guide4.md` §Integration strategy step 3)
18. **Integrate keywords in three surfaces**: Experience bullets (primary), Skills (dense carrier), Projects (framework proof). Do not rely on Skills-only mirroring for DS JDs. (per `resume_guide4.md` §Integration strategy step 2)
19. **DS weak-pattern filter**: reject rewrites that mirror the guide's weak example — no "worked with data", "used Python for analysis", Skills line of only Python/Statistics/Excel without ML frameworks when JD is Data Scientist. (per `resume_guide4.md` §Weak Example)
20. **Spell out abbreviation full forms** when the JD uses them — e.g. include `Amazon Web Services` where JD says AWS (exact phrasing can mirror JD: "AWS (Amazon Web Services)" if space-tight). Do not rely on acronym alone if JD spells the long form. (per `techinterviewhandbookguide.md` §Include keywords from job descriptions)
21. **Optimize keyword frequency by JD importance** — terms repeated across the JD get more bullet/skill surface than one-off mentions; still truthful and evidence-backed. (per `techinterviewhandbookguide.md` §Optimize keyword frequency and placement; corroborates `swe_resume.md` repeated-term weighting)
22. **Role-type variant workflow**: collate 3–5 similar JDs for one target role → paste into `.txt` → run a free word/phrase frequency tool (e.g. Online-Utility.org Text Analyzer) → prioritize terms Jainam supports in Skills + bullets. Use output as tailoring checklist, not auto-written content. (per `techinterviewhandbookguide.md` §Expert tip under keyword frequency)
23. **ATS placement inference caution**: some ATS estimate years of experience with a skill from how often and where it appears — do not repeat a keyword in misleading contexts (e.g. implying 5 years of SEM from a 3-month internship bullet). (per `techinterviewhandbookguide.md` §info callout under keyword optimization)
24. **Position Title row intersection (xlsx Sheet 2)**: pick the row whose `Position Title` best matches the JD (Data Scientist, Machine Learning Engineer, Data Analyst, DevOps Engineer, etc.). Any keyword present in **JD ∩ that row ∩ master** MUST appear **verbatim** in the tailored Skills section (exact JD casing when the JD specifies it). (per `Resume Power Packed Resource.xlsx` Sheet 2; `power-packed-sheets.md`)
25. **xlsx row vs guide4 bank**: for Data Scientist JDs, `resume_guide4.md` keyword bank is the **primary** allowlist (25–35 budget); the xlsx **Data Scientist row** is the **minimum ATS intersection baseline** (15 terms: Python, R, SQL, TensorFlow, PyTorch, Scikit-learn, Pandas, NumPy, Jupyter, Spark, Hadoop, Tableau, Matplotlib, Keras, XGBoost). Terms in guide4 but not in the xlsx row (Transformers, MLOps, HuggingFace, etc.) still surface when JD + master support them. (per `power-packed-sheets.md` Disagreements)

## Synthesis

The goal is **truthful keyword density**: the right words, in the right places, supported by real evidence. Two failure modes bracket this:

1. **Under-mirroring**: Jainam used PyTorch on a project but the resume says "deep learning framework" — the ATS misses it and the recruiter doesn't pattern-match.
2. **Over-mirroring** (stuffing): every JD keyword sprayed across the Skills section regardless of evidence — the resume passes ATS but collapses under interview scrutiny.

The source's posture is squarely in the middle: match the JD's language **where appropriate**, anchor every keyword to evidence elsewhere on the resume. The Skills section is the densest keyword carrier; bullets carry the second-densest density but with the bonus of evidence-in-context.

This concept is tightly coupled with:
- [`skills-section-design.md`](./skills-section-design.md) — how to render the keyword bank without making it look like a token dump.
- [`ats-rules.md`](./ats-rules.md) — Skills section as primary ATS lever.
- [`xyz-bullet-format.md`](./xyz-bullet-format.md) — JD keywords live in the Z clause's stack list.
- [`ai-bullet-criteria.md`](./ai-bullet-criteria.md) — model+version naming is Criterion 1 of the 5-point AI-bullet audit.

`resume_guide3.md` adds the **model-version specificity** rule, which is novel and important. In `resume_guide.md`'s era (early 2025), "GPT-4" was specific enough. By late 2025, the version matters: GPT-4.1, Claude 3.5 vs 3.7, Gemini 2.5 vs 1.5 all have meaningfully different capabilities, and recruiters reading 50 AI-mentioning resumes a day pattern-match on the version as a freshness/judgment signal. This is also defense against [`common-mistakes.md`](./common-mistakes.md) Cat 2 (Tool-Dumper) — naming a version, in context, with what the AI did, reframes a tool list into a system description.

`resume_guide4.md` adds a **quantitative density target** (25–35 terms) and the **general+specific pairing** habit — especially important for Data Scientist JDs where candidates with analytics backgrounds under-list frameworks. Load [`../roles/data-scientist.md`](../roles/data-scientist.md) for the canonical DS keyword allowlist.

Sheet 2 (`Resume Power Packed Resource.xlsx`) implements the **triple intersection** rule (Rule 24): JD keyword + matching Position Title row + master evidence → mandatory verbatim Skills entry. Load the matching role playbook for row text: [`data-scientist.md`](../roles/data-scientist.md) (DS row), [`ml-engineer.md`](../roles/ml-engineer.md) (MLE row), [`data-analyst.md`](../roles/data-analyst.md) (Data Analyst row). GenAI JDs with no dedicated row: use **Machine Learning Engineer** row for MLOps terms + [`genai-llm-engineer.md`](../roles/genai-llm-engineer.md) for LLM terms.

## Examples

**Good keyword mirror (factually supported):**

> JD says: "Experience with PyTorch, distributed training, and HuggingFace Transformers for fine-tuning large language models."
>
> Master bullet evidence exists for: PyTorch fine-tuning of a BERT-base on 200K examples.
>
> Tailored bullet: **Fine-tuned BERT-base on 200K labeled examples in PyTorch + HuggingFace Transformers**, lifting downstream classification F1 from 0.79 to 0.86.
>
> Tailored Skills: `ML/DL: PyTorch, HuggingFace Transformers, distributed training, fine-tuning`.

**Bad keyword mirror (stuffing, unsupported):**

> JD says: "Kubernetes, Kafka, Ray, Triton, ONNX, MLflow, Vertex AI, Bedrock."
>
> Master evidence: only MLflow.
>
> WRONG: Skills line lists all 8 tools.
> RIGHT: Skills line lists MLflow. The 7 others appear in the tailoring diff under "Gaps to discuss with Jainam".

## Disagreements

**Keyword count (25–35)**: `resume_guide4.md` gives a numeric target; earlier sources say "don't stuff" without a number. **No conflict** — 25–35 applies only to JD-matched, evidence-backed terms across the whole resume, not to dumping the full 60+ term bank from the guide.

**Summary/objective with keywords**: `resume_guide4.md` suggests mentioning ML expertise in Summary/Objective (§Integration step 2). Wiki default remains **no summary** per [`summary-headline.md`](./summary-headline.md). If a summary is user-approved, guide4's one-line ML-stack pattern is allowed.

**xlsx DS row vs guide4**: xlsx DS row omits Transformers, MLOps, HuggingFace, LangChain, etc. **Resolved**: guide4 primary; xlsx row = floor for DS-titled JDs (Rule 25).

**Scikit-learn casing**: xlsx uses `Scikit-learn`; guide4/master often use `scikit-learn`. **Resolved**: mirror **JD casing** (Rule 8).

`techinterviewhandbookguide.md` adds **abbreviation spelling**, **frequency-by-importance**, the **3–5 JD frequency-tool** workflow, and the **placement/duration inference** warning — all compatible with existing anti-stuffing and 25–35 budget rules.

All other claims: six-source corroboration on truthful mirroring + anti-stuffing. Status remains `stable`.

## Citations

- (per `resume_guide.md` §1 Tip #7 "Use a skills section to include keywords")
- (per `resume_guide.md` §5.1 "Study the target company and job descriptions")
- (per `resume_guide.md` §5.4.2 DO/DON'T lists on matching JD language and avoiding buzzword stuffing)
- (per `resume_guide.md` §2.6 Yu-Sheng on tech-stack detail in bullets)
- (per `resume_guide3.md` §5 thesis on rising bar: "In 2023, it was enough to say you'd built something with GPT. In 2024, the bar is higher.")
- (per `resume_guide3.md` §4-§8 — model-version naming used throughout every "strong bullet" example)
- (per `resume_guide4.md` TL;DR + FAQ — 25–35 keyword target)
- (per `resume_guide4.md` §Keyword Integration Strategy — natural integration, general+specific, impact with keywords)
- (per `resume_guide4.md` §Weak Example — analyst-style under-mirroring failure modes)
- (per `techinterviewhandbookguide.md` §Keyword optimization — spell-out abbreviations, frequency, anti-stuffing, 3–5 JD analyzer workflow)
- (per `techinterviewhandbookguide.md` §ATS placement inference callout)
- (per `Resume Power Packed Resource.xlsx` Sheet 2 — ATS Tech Stack Keywords, 85 Position Title rows)
- (per `power-packed-sheets.md` — row inventory, DS/MLE/Data Analyst baseline rows, guide4 superset policy)
