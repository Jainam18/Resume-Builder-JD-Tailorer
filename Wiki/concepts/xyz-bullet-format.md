---
type: concept
sources: [resume_guide.md, resume_guide3.md, swe_resume.md, Resume Power Packed Resource.xlsx, resume_guide2.md]
last_updated: 2026-05-22
status: stable
---

# XYZ Bullet Format

The canonical structure for every experience and project bullet on the resume.

## Rules for the tailoring agent

1. Every Experience and Projects bullet MUST follow the XYZ pattern: `Accomplished [X] as measured by [Y] by doing [Z]`. X = the outcome/impact, Y = the quantified metric or proof, Z = the action/method/stack. (per `resume_guide.md` §5.4.2 "X, Y, Z formula", attributed to ex-Google SVP Lazlo Bock)
2. X (outcome) comes first in the rendered sentence — lead with impact, not with task. (per `resume_guide.md` §5.4.2 "focus on the results of what you did and quantify them")
3. Z (action/method/stack) MUST name the programming language and ML libraries used. Generic verbs without stack signal fail ATS keyword screens. (per `resume_guide.md` §5.4.2 DO list: "Include the programming language and ML libraries you have experience using")
4. If Y (metric) is unknown, ASK Jainam for the number before writing the bullet — never invent it. (per `.cursor/rules/resume-builder.mdc` Hard Constraint #3 — schema-level rule, but enforced here)
5. Bullets describing responsibilities ("Responsible for...", "Worked on...", "Helped with...") are forbidden — they have no X and no Y. Rewrite or drop. (per `resume_guide.md` §5.4.2 DON'T list: "Just put your responsibilities")
6. Tense rule: present tense for the current role's ongoing duties, past tense for past roles AND for completed achievements within the current role. (per `resume_guide.md` §5.4.2 DO list: "Use present tense verbs in your current position (except for completed achievements), and past tense verbs for past positions and completed achievements")
7. Frame ML work as **problem solved**, not **tool used**. Lead the Z clause with the business/user problem, then the method. (per `resume_guide.md` §5.1 Yahia: "highlight the problem you solved using machine learning, e.g. 'built an NLP-based document management suite to help users retrieve semantically relevant documents'")
8. Within each role, order bullets by **relevance and impact**, not chronology — most JD-relevant / highest-signal bullet first. (per `swe_resume.md` "Writing Bullets" — "Lead with your best")
9. Every bullet must be **interview-defensible**: interesting enough to discuss and backed by technical detail an interviewer can probe. (per `swe_resume.md` "Writing Bullets" — "bullets become interview topics")
10. **Embed technologies inside accomplishment bullets**, not only in the Skills section — improves ATS indexing and human depth signal. (per `swe_resume.md` "Writing Bullets" — embed tech in accomplishments)
11. McDonald's render formula *"Delivered [business value] using [technology/approach]"* is a valid XYZ rendering — outcome first, stack in Z. Not a competing STAR format. (per `swe_resume.md` "Writing Bullets")
12. When rewriting weak bullets, use **Sheet 4 (Impact Examples)** as the canonical *"Accomplished [X] as measured by [Y] by doing [Z]"* phrasing reference — paraphrase with Jainam's real metrics; never copy sheet sentences verbatim. (per xlsx Sheet 4; `power-packed-sheets.md`)
13. **Sheet 3 (Accomplishment Examples)** supplies structural density targets: one line = action verb + scope (team/users/data volume) + named stack + quantified outcome. Use as shape check after XYZ rewrite, not as copy source. (per xlsx Sheet 3)
14. **Egor 4-step checklist** (DS/ML experience bullets): every bullet must answer (a) what was analyzed/predicted/modeled, (b) technologies/algorithms/tools used, (c) metrics improved, (d) business value generated — ideally financial. Maps to XYZ: (a)+(d) ≈ X, (c) = Y, (b) = Z. Use as a second pass after XYZ rewrite; explicit model names (ARIMAX, XGBoost) + business tie preferred over vague "improved model." (per `resume_guide2.md` §Experience/Projects)
15. **Be explicit, not vague** on packages and algorithms in bullets — better for ATS and interviews than generic "machine learning model." (per `resume_guide2.md` §Experience/Projects)

## Synthesis

The XYZ format is the highest-leverage rewrite rule in the entire rulebook. Recruiters spend 10 seconds per resume (`resume_guide.md` §1, Cody quote); a bullet that doesn't surface (a) what was achieved, (b) how it was measured, (c) what was done is invisible to them.

The formula was popularized by Lazlo Bock (ex-SVP People Operations at Google) and is cited verbatim by `resume_guide.md` §5.4.2. The full canonical phrasing is *"Accomplished [X] as measured by [Y] by doing [Z]"*.

In practice the three slots reorder in the rendered sentence — the verb usually opens, the metric usually lands mid-bullet, and the stack usually closes. Example rendering:

> **Built** [Z: XGBoost churn model on a 12M-row dataset in Python/Spark], **lifting** [X: retention-campaign ROI] by [Y: 18% over a 6-week A/B test].

All three slots are present. None are inverted.

The format interacts directly with:
- [`action-verbs.md`](./action-verbs.md) — the opening verb of Z.
- [`quantification.md`](./quantification.md) — the metric in Y.
- [`keyword-mirroring.md`](./keyword-mirroring.md) — the stack and method words in Z that match the JD.
- [`one-page-discipline.md`](./one-page-discipline.md) — XYZ bullets are denser than responsibility bullets, so fewer are needed.
- [`ai-bullet-criteria.md`](./ai-bullet-criteria.md) — when a bullet describes AI/GenAI/LLM work, it must satisfy a 5-point content audit in addition to XYZ structure. XYZ governs the shape; the criteria govern the contents.
- [`common-mistakes.md`](./common-mistakes.md) — every weak bullet in the 9-category taxonomy is, structurally, a bullet missing one or more of X, Y, Z.

`resume_guide3.md` corroborates the format implicitly across §4-§8: every "strong rewrite" Nate gives has all three slots present. Example from §5: *"Built GPT-4 chatbot with LangChain + Pinecone to answer 2,000+ internal HR questions via Slack; added hybrid search and fallback-to-human trigger after 2 weeks of evals."* — Z (built GPT-4 chatbot with LangChain + Pinecone), Y (2,000+ internal HR questions, 2-week eval window), X (answers HR questions, with fallback). The XYZ formula isn't named in `resume_guide3.md` but is used in every good example.

## Examples

**Weak → Strong rewrites:**

> BEFORE: Responsible for building customer churn models using Python.
>
> AFTER: Built XGBoost churn model on 12M-row dataset in Python/Spark, lifting retention-campaign ROI by 18% over a 6-week A/B test.

> BEFORE: Worked on improving recommendation system at scale.
>
> AFTER: Productionized a two-tower retrieval model in PyTorch serving 40M DAU at p95 < 80ms, increasing click-through rate by 7% (offline + 4-week online holdout).

> BEFORE: Helped with data pipeline development.
>
> AFTER: Built Airflow pipelines feeding 200GB/day into ML training jobs, cutting model-iteration cycle from 5 days to 6 hours.

The original source's example (*"Decreased server response time by 30% by implementing machine learning implementation"*, `resume_guide.md` §5.4.2) is structurally right but stylistically poor — note the repeated word "implementation". Use the formula, not their exact wording.

**AI/GenAI bullet (5-of-5 on `ai-bullet-criteria.md` AND XYZ-compliant):**

> Built GPT-4.1 + LangChain RAG pipeline over 12K internal HR docs to answer Slack-asked policy questions [Z]; added hybrid search + human-handoff fallback after 2-week eval showed 18% confident-but-wrong on edge cases [Z continued + judgment]; reduced HR-team inbound 35% [Y] while keeping P0-policy answers behind manual review [X].

The XYZ slots are present and the 5 AI-bullet criteria (model+version named, what AI did, grounded value, measurable outcome, judgment signal) are all hit.

**xlsx Impact Examples — DS/ML structural templates** (paraphrase only; numbers from master):

> **ML accuracy** (Context: Machine Learning Engineering / Data Science): Accomplished [X: F1/accuracy lift] as measured by [Y: 0.70 → 0.88] by doing [Z: feature engineering + hyperparameter tuning + ensemble in Python/scikit-learn].

> **ETL reliability** (Context: Data Engineering / ETL Development): Accomplished [X: fewer pipeline failures] as measured by [Y: job success rate 80% → 95%] by doing [Z: Airflow/Spark orchestration + validation].

> **Training speed** (Context: Machine Learning Engineering / AI): Accomplished [X: faster iteration] as measured by [Y: training time 8h → 4h] by doing [Z: distributed training / optimized data loading in PyTorch].

## Disagreements

None on bullet shape. Three-source corroboration: `resume_guide.md` names XYZ (Lazlo Bock); `resume_guide3.md` uses it implicitly in every strong rewrite; `swe_resume.md` states "lead with results, not activities" with the Delivered-[value]-using-[tech] formula — structurally identical (X = value, Y = metric when present, Z = tech/approach). The predicted STAR vs. XYZ tension did **not** materialize.

## Citations

- (per `resume_guide.md` §5.4.2 "Work experience section" — DO/DON'T lists)
- (per `resume_guide.md` §5.1 — Yahia quote on framing ML work as problem-solving)
- (per `resume_guide.md` §1, Tip #5 — Cody quote: "Putting 'Experienced engineer passionate about making great products' doesn't tell me anything")
- (per `resume_guide3.md` §4-§8 — every "strong rewrite" example implicitly follows XYZ; corroborating without naming the formula)
- (per `swe_resume.md` "Writing Bullets" — lead with results, quantify, best-first ordering, embed tech, interview-defensible)
- (per `swe_resume.md` weak vs strong examples — checkout abandonment, DB migration, CI/CD, mentoring)
- (per `Resume Power Packed Resource.xlsx` Sheet 4 — Impact Examples, strict XYZ phrasing)
- (per `Resume Power Packed Resource.xlsx` Sheet 3 — Accomplishment Examples, density/scope patterns)
- (per `power-packed-sheets.md` — sheet inventory and use-as-template-not-copy rule)
- (per `resume_guide2.md` §Experience/Projects — 4-step framework, financial/business tie, explicit tech names)
