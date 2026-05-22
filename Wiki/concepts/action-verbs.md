---
type: concept
sources: [resume_guide.md, resume_guide3.md, Resume Power Packed Resource.xlsx, ActionVerbsList.pdf]
last_updated: 2026-05-22
status: stable
---

# Action Verbs

Every bullet on the resume opens with a verb. This page governs which verbs, in what tense, and why.

## Rules for the tailoring agent

1. Every Experience, Projects, Awards & Leadership bullet MUST begin with a strong action verb. No bullet may begin with "Responsible for", "Worked on", "Helped with", "Was tasked with", "Assisted in", or any first-person pronoun. (per `resume_guide.md` §5.4.2 DO list: "starting each bullet point with an action verb"; DON'T list: "Just put your responsibilities")
2. Verb tense follows position state: present tense for the **current** role's ongoing duties (Lead, Coordinate, Execute), past tense for **all** past roles AND for **completed** achievements within the current role (Led, Coordinated, Executed). (per `resume_guide.md` §5.4.2 DO list)
3. Choose verbs that map to one of the 7 MLE skills the recruiter is scanning for: Leadership, Communication, Data analysis, Facilitation, System design, End-to-end ML, GenAI/LLM. Source names "Executed, Unblocked, Led, Delivered" as examples that signal those skills. (per `resume_guide.md` §5.4.2 "These verbs should relate to the key skills... that companies look for in ML engineer resumes")
4. **Each opening verb is unique on the one-page resume (mandatory).** Every Experience, Projects, and Awards \& Leadership bullet MUST start with a **different** action verb — **zero duplicates** anywhere on the page (e.g. three bullets opening with `Reduced` or `Built` is forbidden). Education coursework lines (`Coursework: …`) are exempt. Before shipping master or tailored `.tex`, scan all accomplishment openers and swap any repeat. (derived from `resume_guide.md` §5.4.2 "Demonstrate a balance of skills"; enforced on Jainam master 2026-05-22)
5. The opening verb MUST exist in **Sheet 1 (Action Verbs)** of `Resume Power Packed Resource.xlsx` AND its **Context for Tech Roles** column MUST match the bullet's domain (ML models → Developed/Trained; data pipelines → Built/Automated; metrics → Analyzed/Reduced; production → Deployed/Shipped). Full inventory: [`power-packed-sheets.md`](../sources/power-packed-sheets.md). (per xlsx Sheet 1; schema `resume-builder.mdc`)
6. **Sheet duplicate verbs** (`Automated`, `Implemented`, `Orchestrated`, `Instrumented`, `Provisioned`, `Validated` each appear twice) — treat as a single verb; pick the context string that best fits the bullet.
7. **Avoid "safe AI-tone" verbs as defaults** even when they appear on the sheet. Do NOT reach first for `leveraged`, `utilized`, `developed`, `enhanced`, `streamlined`, `optimized`, `executed`, `implemented`, `spearheaded`, `architected`. The xlsx includes several of these — they are **allowed when accurate**, not **preferred**. (per `resume_guide3.md` §9 vs xlsx Sheet 1 — see Disagreements)
8. **Prefer tactile verbs** that name a real motion or change: `built`, `rebuilt`, `wrote`, `rewrote`, `cut`, `debugged`, `restructured`, `scrapped`, `retrained`, `migrated`, `refactored`, `swapped`, `merged`, `instrumented`, `forked`, `wired up`, `stood up`, `tore down`, `tuned`, `hardened`. Use sheet verbs like `Shipped`, `Profiled`, `Dockerized`, `Instrumented` when context matches and they are not overused on the page. (per `resume_guide3.md` §9)
9. **Tech/DS/ML bullets stay on xlsx.** For modeling, pipelines, deployment, infra, and stack-heavy bullets, Sheet 1 of `Resume Power Packed Resource.xlsx` remains the **canonical** opener list — verb must exist on the sheet with a matching Context column. `ActionVerbsList.pdf` does **not** override xlsx for these bullets (PDF Technical box is generic: `Built`, `Programmed`, `Utilized`, no `Deployed`/`Dockerized`/`Trained`). (per `action-verbs-pdf.md`; xlsx ingest)
10. **Soft-skill-heavy JDs → PDF category picker.** When the JD stresses communication, cross-functional influence, mentoring, research rigor, program management, or budgeting, pick openers from the matching PDF skill-set box below. Still obey Rules 1, 4, 7–8: no `Helped with`/`Worked on`; do not default to `Helped`, `Assisted`, `Aided`, or `Utilized` when a stronger verb is true. (per `ActionVerbsList.pdf`)
11. **Variety across skill signals.** When multiple bullets on one page signal different skills (e.g. one leadership, one analysis, one deployment), diversify openers across PDF categories **and** xlsx contexts — aligned with the PDF footer variety callout — without breaking Rule 4 (each opener unique on the page). (per `ActionVerbsList.pdf` footer)
12. **Context-first verb pick (mandatory).** Uniqueness alone is insufficient — the opener must describe the bullet's **primary action** (what you actually did), not a generic synonym swapped only to avoid repeats. **Workflow:** (1) identify the main motion (deploy, automate, instrument, accelerate, validate, …); (2) pick an unused verb from xlsx Sheet 1 whose **Context for Tech Roles** column matches; (3) only then dedupe if the first choice collides with another bullet on the page. Do **not** default every impact bullet to `Reduced`/`Improved` when the work was deployment, automation, or observability. (per xlsx Sheet 1 Context column; Jainam master practice 2026-05-22)

## Synthesis

Verbs are the most-scanned tokens on a resume because the eye lands on the left edge of each bullet first. A weak opener ("Responsible for...") signals passivity and gets the rest of the bullet ignored. A strong opener earns the bullet a second read.

The source ties verb choice directly to skill signaling: an "Unblocked" bullet broadcasts facilitation, "Led" broadcasts leadership, "Optimized" broadcasts engineering depth. The implicit rule is **verb diversity = skill diversity**. A resume where every bullet starts with "Built" tells the recruiter you have one move.

This is also a hidden ATS lever — applicant tracking systems index verbs alongside nouns when matching against job descriptions. A JD that says "drive measurable outcomes" matches a bullet that opens with "Drove" much better than one that opens with "Worked on".

`resume_guide3.md` §9 adds a second-order constraint: in 2025+, recruiters increasingly run resumes through AI-detection tools (GPTZero, etc.) that pattern-match on "safe AI verbs" (`leveraged`, `utilized`, `developed`, `enhanced`). A resume that opens 5 of 7 bullets with this set risks being filtered as AI-generated before any human sees it. **The defensive move is to prefer tactile verbs** — verbs that describe a real motion, change, or struggle. This pulls double-duty: the bullets read more credible AND survive the detection filter. See [`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md) for the full mechanics.

This concept is downstream of [`xyz-bullet-format.md`](./xyz-bullet-format.md) — the verb opens the Z clause — and upstream of [`keyword-mirroring.md`](./keyword-mirroring.md) when the JD itself uses specific verbs ("design", "deploy", "scale", "productionize"), and adjacent to [`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md) which governs anti-detection-driven word choice.

## Examples

**Verb-tense rule:**

> Current role (ongoing):
> - **Lead** weekly model-review syncs with 3 cross-functional teams.
>
> Same role, completed achievement:
> - **Led** the migration of recommendation service from TensorFlow 1.x to PyTorch 2.0, cutting training time by 35%.
>
> Past role:
> - **Executed** A/B tests for 4 ranking variants on 10M-user holdouts.

**Weak → Strong verb swaps:**

| Weak | Strong |
|------|--------|
| Was responsible for X | Owned / Led / Drove X |
| Worked on X | Built / Designed / Shipped X |
| Helped with X | Partnered with / Contributed to / Co-developed X |
| Assisted in X | Supported / Enabled X |
| Was involved in X | Drove / Coordinated / Executed X |

**Safe AI-tone verbs (avoid as defaults) → Tactile alternatives** (per `resume_guide3.md` §9):

| Safe AI-tone (avoid) | Tactile alternatives (prefer when accurate) |
|----------------------|----------------------------------------------|
| Leveraged | Used / Repurposed / Adapted / Pulled in |
| Utilized | Used / Picked / Reached for |
| Developed | Built / Wrote / Shipped / Stood up |
| Enhanced | Tightened / Cleaned up / Sped up / Hardened |
| Streamlined | Cut / Compressed / Merged / Collapsed |
| Optimized | Sped up / Cut / Tuned / Rewrote |
| Executed | Ran / Shipped / Pushed / Delivered |
| Implemented | Built / Wrote / Wired up / Stood up |
| Spearheaded | Led / Drove / Owned / Pushed |
| Architected | Designed / Built / Sketched / Drafted |

The point is **break the default reach for the left column**, not blindly substitute. Pick the right-column verb only when it's true. If "Optimized" really is the right word because the bullet is about tuning hyperparameters, keep it — but use it once on the page, not three times.

**Unique + context-fit swaps** (same outcome, different primary action — prefer these over a third `Reduced`):

| Bullet domain | Weak repeat | Better unique opener |
|---------------|-------------|----------------------|
| Latency / workflow redesign | Reduced response time… | **Accelerated** / **Parallelized** / **Optimized** |
| RAG / chatbot shipped to users | Reduced manual hours… | **Deployed** (lead with ship) |
| Report / chart automation | Reduced report time… | **Compressed** / **Automated** / **Implemented** |
| Eval pipeline / QA overhead | Reduced review… | **Removed** / **Validated** / **Established** |
| Telemetry / debugging | Reduced debugging time… | **Instrumented** / **Profiled** |
| Production reliability | Improved reliability… | **Hardened** / **Stabilized** / **Validated** |

## DS/ML verb quick-pick (xlsx Sheet 1)

Use when the bullet domain matches the context column. Not exhaustive — consult the sheet for edge cases.

| Domain | Preferred verbs (from sheet) |
|--------|-------------------------------|
| ML modeling / training | Developed, Trained, Optimized, Validated, Benchmarked, Prototyped |
| Data pipelines / ETL | Built, Automated, Engineered, Integrated, Synthesized |
| Analysis / metrics | Analyzed, Visualized, Reduced, Increased, Identified |
| Production / deploy | Deployed, Shipped, Scaled, Maintained, Hardened |
| Infra / containers | Dockerized, Containerized, Orchestrated, Provisioned |
| Research / eval | Researched, Evaluated, Investigated, Profiled |

## PDF skill-set taxonomy (ActionVerbsList.pdf)

Use **after** Rules 9–11. Full inventories: [`action-verbs-pdf.md`](../sources/action-verbs-pdf.md).

| PDF box | Use when bullet signals… | Example openers (pick one per page) |
|---------|--------------------------|--------------------------------------|
| Communication | Stakeholder updates, docs, presentations, alignment | Authored, Presented, Negotiated, Collaborated, Persuaded |
| Leadership / Mentoring | Team lead, coaching, cross-functional drive | Led, Facilitated, Coached, Motivated — **not** Helped/Assisted/Aided |
| Research | Experiments, literature, hypothesis testing | Investigated, Evaluated, Benchmarked, Experimented, Tested |
| Creative | New product/feature design, greenfield builds | Designed, Created, Conceptualized, Founded, Introduced |
| Management | Program ownership, delivery, org impact | Led, Coordinated, Prioritized, Streamlined, Oversaw |
| Organizational | Process, scheduling, data ops hygiene | Organized, Compiled, Scheduled, Systematized, Verified |
| Financial | Cost, budget, ROI, forecasting | Budgeted, Reduced, Forecasted, Reconciled, Analyzed |
| Technical | Generic build/engineering (non-ML-specific) | Built, Engineered, Programmed — prefer xlsx for DS/ML |

**Overlap reminder**: 52 verbs appear in both PDF and xlsx — safe to use from either source; production/ML verbs (45 xlsx-only) require xlsx.

## Disagreements

**xlsx vs anti-AI-detection**: Sheet 1 includes `Utilized`, `Spearheaded`, `Architected`, `Streamlined`, `Optimized`, `Developed`, `Enhanced`, `Executed`, `Implemented` — same set `resume_guide3.md` §9 warns against as GPT defaults. **Resolution**: sheet is the **allowed** verb inventory for ATS/JD mirroring; tactile verbs (Rules 7–8) remain the **default** when both are true. If JD opens with "architected distributed systems", mirroring with `Architected` is OK once on the page.

**PDF vs xlsx primacy**: PDF lists 247 verbs across soft-skill boxes; xlsx lists 97 with tech contexts. **Resolution**: xlsx wins for tech/DS/ML bullets (Rule 9); PDF supplements soft-skill bullets (Rule 10). PDF Leadership box includes `Helped`/`Assisted`/`Aided` — **never** use as openers; Rule 1 and `resume_guide.md` DON'T list override the PDF inventory.

**PDF vs anti-AI-detection**: PDF Management/Creative/Technical boxes repeat the same "safe" verbs as xlsx. **Resolution unchanged** — allowed when accurate, tactile preferred (Rules 7–8).

## Citations

- (per `resume_guide.md` §5.4.2 "Work experience section" — full DO/DON'T treatment of verbs and tense)
- (per `resume_guide.md` §5.4.2 — "Executed, Unblocked, Led, Delivered" named as good examples)
- (per `resume_guide3.md` §9 "AI Detectors Are Silently Killing Real Candidacies" — safe-verb list, tactile-verb list, and the perplexity/burstiness rationale)
- (per `Resume Power Packed Resource.xlsx` Sheet 1 — Action Verbs, 103 rows with Context for Tech Roles)
- (per `power-packed-sheets.md` — ingest summary, duplicate-verb note, DS/ML verb sample)
- (per `ActionVerbsList.pdf` — 8 skill-set boxes, 247 unique verbs, variety callout; ingest: `action-verbs-pdf.md`)
