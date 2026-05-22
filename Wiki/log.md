# Wiki Log

Append-only chronological log of ingests, lints, and major edits.

Each entry MUST start with `## [YYYY-MM-DD] <op> | <name>` so the log is greppable:

```bash
grep "^## \[" log.md | tail -10
grep "^## \[.*\] ingest" log.md
grep "^## \[.*\] lint" log.md
```

Ops: `init` · `ingest` · `lint` · `refactor` · `compile` · `note`

---

## [2026-05-19] init | Wiki scaffolded

Created the wiki layer per Karpathy's LLM Wiki pattern (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

- Directories: `sources/`, `concepts/`, `roles/` (each with a `README.md` documenting conventions).
- Files: `index.md`, `log.md`, `rules-extracted.md` (all empty scaffolds).
- Schema (`../.cursor/rules/resume-builder.mdc`) updated with: File Layout (3-layer architecture), Wiki Architecture & Workflow section (ingest/tailor/lint ops, page conventions), JD workflow now reads wiki first.
- 8 raw sources sitting in `../Reference_Materials/` are listed in `index.md` as pending ingest. Bootstrap will happen source-by-source in dedicated chats (user preference: avoid one-shot bootstrap cost).

## [2026-05-19] ingest | resume_guide.md

First raw-source ingest. Source is the IGotAnOffer FAANG MLE resume guide (10 contributing coaches incl. ex-Google recruiter, Google senior MLE, Waymo ML SWE, ex-Meta DS/MLE). 489 lines covering 7 golden rules, 7 key MLE skills, 6 real example resumes, section-by-section how-to, and a final checklist.

- **Created**: `sources/igotanoffer-mle-guide.md` (source summary); 9 concept pages (`xyz-bullet-format`, `action-verbs`, `ats-rules`, `keyword-mirroring`, `quantification`, `one-page-discipline`, `section-order`, `summary-headline`, `skills-section-design`); 1 role page (`ml-engineer`).
- **Updated**: `index.md` (populated Sources/Concepts/Roles tables; removed `resume_guide.md` from pending); `rules-extracted.md` (status flipped from `empty` to `draft (single-source)`, all 8 sections populated with traceable rules).
- **Absorbed inline** (no dedicated concept page yet — to be promoted on 2nd source): personal info DOs/DON'Ts, education section DOs/DON'Ts, awards & leadership labeling, proofreading discipline, location/remote disclosure. All flagged in `sources/igotanoffer-mle-guide.md` "Claims absorbed inline" section.
- **Status convention**: all 9 new concept pages marked `status: draft` (single-source); `summary-headline` additionally marked `needs-review` because the source contains an internal disagreement (Cody's non-traditional layout vs. §5.3 default). All flip to `stable` once a 2nd source corroborates.
- **Next recommended ingest**: `resume_guide3.md` (AI resume mistakes + per-role guides) — would create `common-mistakes`, `sounding-human-anti-ai-detection`, multiple role pages, and corroborate most existing concepts.

## [2026-05-19] ingest | resume_guide3.md

Second raw-source ingest. Source is "The AI Resume Survival Guide (for 2025 and Beyond)" by Nate (Nate's Newsletter, Substack), published 2025-12-05. 1,482 lines covering (a) why AI resume claims have collapsed in signal value, (b) 9-category taxonomy of weak AI bullets with 25+ examples, (c) how to use AI productively to draft bullets, (d) per-role playbooks (PM/Eng/Design/Ops/Generalist) with 40+ bullet rewrites + project ideas + 5-point audit checklists, (e) GPTZero / AI-detection mechanics and countermeasures.

- **Created**: `sources/ai-resume-survival-guide-2025.md` (source summary, marked `stable`); 4 concept pages — `common-mistakes` (the 9-category taxonomy), `sounding-human-anti-ai-detection` (perplexity/burstiness mechanics + safe→tactile verb swaps), `ai-bullet-criteria` (the 5-point AI-bullet audit framework), `using-ai-to-write-resume` (meta-workflow for me drafting bullets without overpolishing/overclaiming). All 4 marked `status: draft` (single-source).
- **Updated** (concepts corroborated, status flipped `draft → stable`): `xyz-bullet-format`, `action-verbs` (added safe→tactile verb swap table + Rules 6-7), `quantification`, `keyword-mirroring` (added Rules 9-10 on model-version specificity), `ats-rules` (added cross-link to anti-detection as adjacent automated filter).
- **Updated** (role): `ml-engineer.md` extended with new "GenAI / LLM bullet exemplars" subsection (6 gold-standard bullet patterns from Nate's §5 Engineer rewrites), "System-level thinking checklist" (evals, fallbacks, retries, monitoring, hallucination guardrails — 10 items), 3 new common-mistakes entries (#6-#8), and 2 new Rules-for-agent entries (Rule 5 expanded for GenAI; Rule 6 added for pre-ship common-mistakes/anti-detection filter pass). Aliases extended to include `AI Engineer`, `LLM Engineer`, `GenAI Engineer`. Status remains `draft` — Nate's Engineer section is broader than MLE-specific.
- **Updated** (compiled): `rules-extracted.md` — populated the previously-empty `## Voice & Anti-AI-Detection` section (7 rules); added new `## AI-Specific Bullet Criteria` section (5 rules); added new `## Common Mistakes Filter` section (9 categories); added new `## Using AI to Draft Bullets` section (7 workflow rules for the agent); extended `## Bullet Writing` with Rules 11-12 (safe→tactile verbs); extended `## Keyword Strategy` with Rules 7-8 (model-version specificity + LLM tooling casing); extended `## ATS & Formatting` with Rule 8 (AI-detection as second automated gate). Sources frontmatter updated to `[resume_guide.md, resume_guide3.md]`; status remains `draft (2-source)`.
- **Updated** (index): added 1 source row + 4 concept rows; cleared `common-mistakes` and `sounding-human-anti-ai-detection` from "Likely future concept pages"; updated header from "1 of 8 sources ingested" → "2 of 8"; added status column to Concepts and Roles tables; removed `resume_guide3.md` from pending; updated future-roles section to note `genai-llm-engineer` may be absorbed into `ml-engineer.md` since the latter now covers GenAI/LLM exemplars.
- **Absorbed inline** (no dedicated page yet — flagged in `sources/ai-resume-survival-guide-2025.md`): per-role playbooks for PM (§4), Designer (§6), Ops/BizOps/Chief-of-Staff (§7), and Generalist (§8). These target roles outside Jainam's DS/ML focus; promote to `roles/` only if Jainam pivots. The Generalist project-idea list is cross-referenced from `ai-bullet-criteria.md` "Side projects that signal AI fluency" since those ideas apply to Jainam's side-project portfolio regardless of target role.
- **Concept-page status promotions this ingest**: 5 pages flipped `draft → stable` (`xyz-bullet-format`, `action-verbs`, `quantification`, `keyword-mirroring`, `ats-rules`). 4 new pages added at `status: draft` pending 3rd-source corroboration. `summary-headline` remains `needs-review` (resume_guide3.md silent on summary block). `one-page-discipline`, `section-order`, `skills-section-design` remain `draft` (source silent on these).
- **Next recommended ingest**: `swe_resume.md` ("resume is a product" multi-audience framing) — would likely create `multi-audience-framing` and `projects-section` concept pages, corroborate `xyz-bullet-format` for a 3rd time (further hardening), and potentially surface the first real disagreement on bullet *shape* (STAR vs. XYZ).

## [2026-05-22] ingest | swe_resume.md

Third raw-source ingest. Source is Austen McDonald's "Resume as Product" guest post (ex-Meta Hiring Committee Chair, ATS ingestion team lead) on System Design One newsletter. ~480 lines covering four resume audiences (ATS/recruiter/interviewer/HM), summary writing, impact bullets, projects/GitHub bar, tailoring heuristics, formatting, and common mistakes.

- **Created**: `sources/resume-as-product-meta-ats.md` (stable); 2 concept pages — `multi-audience-framing` (four-reader funnel), `projects-section` (when Projects matter, GitHub bar, pivot reorder). Both `draft` (single-source).
- **Updated** (concepts): `summary-headline` (McDonald vs Cody disagreement documented; Rules 5–6 for propose-on-approval escape hatch); `xyz-bullet-format` (Rules 8–11: best-first ordering, interview-defensible, embed tech; STAR tension closed — compatible with XYZ); `ats-rules` (Rules 8–13: semantic ATS, standard titles, Google Docs test, anti-tricks, two-column rejected); `section-order` (Rules 9–13: McDonald order, pivot reorder, GitHub bar, gap handling); `one-page-discipline` (`draft → stable`; Rules 7–10: one-line old roles, 0.5in margins, iterate as product); `keyword-mirroring` (Rules 11–15: repeated terms, must-haves, core problem, role-type variants); `skills-section-design` (Rules 10–13: skill soup, discussable-only, trivial skills); `common-mistakes` (Rules 13–14: McDonald general mistakes + AI summary); `sounding-human-anti-ai-detection` (Rule 10: AI summary warning).
- **Updated** (compiled): `rules-extracted.md` — new `## Multi-Audience` and `## Projects Section` sections; extended Bullet Writing, ATS, Keyword Strategy, One-Page, Section Structure; sources frontmatter `[resume_guide.md, resume_guide3.md, swe_resume.md]`; status `draft (3-source)`.
- **Updated** (index): 3 of 8 sources; +1 source row, +2 concept rows; removed `swe_resume.md` from pending; cleared `multi-audience-framing` and `projects-section` from future pages list.
- **Disagreements resolved/flagged**: (1) Summary — McDonald always prose vs Cody default none → Jainam pipeline keeps **no summary** default, McDonald path via `diff_first` approval only. (2) Two-column — McDonald suggests sidebar vs ATS warning → **single column only** for `.tex`. (3) STAR vs XYZ — **no conflict** after ingest.
- **Next recommended ingest**: `resume_guide4.md` (Data Scientist 2026 keywords) — would create `data-scientist` role page and corroborate `skills-section-design`; or `techinterviewhandbookguide.md` for fuller ATS corroboration of `ats-rules` + `multi-audience-framing`.

## [2026-05-22] ingest | resume_guide4.md

Fourth raw-source ingest. Source is ResumeAdapter's "Data Scientist Resume Keywords 2026" blog (60+ ML/Python/PyTorch/TensorFlow/MLOps terms in 8 category tables, strong/weak examples, 25–35 keyword integration strategy). Marketing-heavy; keyword taxonomy is the durable value.

- **Created**: `sources/ds-keywords-2026.md` (`stable`); `roles/data-scientist.md` (`draft` — keyword bank with GAP markers vs master, bullet promotion, 8-category Skills template, 8 agent rules).
- **Updated** (concepts): `keyword-mirroring` (+Rules 16–19: 25–35 budget, general+specific pairing, three-surface integration, DS weak-pattern filter; sources + disagreements on summary); `skills-section-design` (`draft → stable`; +Rules 14–16: DS 8-category template, keyword budget split, methodology sub-lines); `summary-headline` (guide4 optional ML-stack summary vs wiki no-summary default — documented, no policy change).
- **Updated** (roles): `ml-engineer.md` (DS overlap callout, Rule 9 for DS-title + MLOps-heavy body, guide4 citation).
- **Updated** (compiled): `rules-extracted.md` — Keyword Strategy rules 12–14; new Data Scientist Role-Specific Overrides block; sources `[…, resume_guide4.md]`; status `draft (4-source)`.
- **Updated** (index): 4 of 8 sources; +1 source, +1 role; removed `resume_guide4.md` from pending; `skills-section-design` → `stable`; `genai-llm-engineer` deferred (absorbed in `ml-engineer.md`).
- **Decisions**: no `genai-llm-engineer` role page (guide4 shares bank across DS/MLE/AI Researcher); marketing ATS stats not compiled to rules; summary default remains none.
- **Next recommended ingest**: `techinterviewhandbookguide.md` (ATS corroboration) or `Resume Power Packed Resource.xlsx` (cross-validate DS keywords with Sheet 2 Position Title row).

## [2026-05-22] note | genai-llm-engineer role page (user request)

Split GenAI/LLM tailoring out of `ml-engineer.md` into dedicated playbook for high-volume AI Engineer JDs.

- **Created**: `roles/genai-llm-engineer.md` (`draft`) — GenAI keyword bank with master GAP markers, P0–P3 promotion map tied to Jainam's Deloitte/Nimbusnext/SEC bullets, 6-line Skills template, system checklist, exemplar appendix, 9 agent rules, 14 title aliases.
- **Updated**: `ml-engineer.md` — removed AI Engineer / LLM Engineer / GenAI Engineer aliases; GenAI sections replaced with cross-links; Rule 5 routes LLM JDs to new page.
- **Updated**: `data-scientist.md`, `ai-bullet-criteria.md`, `rules-extracted.md` (separate GenAI Role-Specific Overrides block), `index.md`.

## [2026-05-22] ingest | techinterviewhandbookguide.md

Fifth raw-source ingest. Tech Interview Handbook FAANG SWE resume guide (Yangshun). Focus: ATS fonts/formatting, validation tools, keyword tips, application hygiene — **skipped** section-order and summary per Jainam (no summary block; Jake's order unchanged).

- **Created**: `sources/tih-ats-guide.md` (`stable`); `concepts/resume-validation-tools.md` (`draft` — plain-text test, optional scanners, LaTeX path).
- **Updated**: `ats-rules` (+Rules 14–19: fonts 10pt+, no graphic builders, no header symbols, highlightable text, margins); `keyword-mirroring` (+Rules 20–23: abbreviations, frequency, 3–5 JD tool, placement inference); `one-page-discipline` (+Rule 11 less-is-more); `multi-audience-framing` (+Rules 8–9 application forms, multi-apply); `rules-extracted.md` (`draft (5-source)`); `index.md` (5/8 sources).
- **Skipped**: `section-order.md`, `summary-headline.md` (personal layout decision).
- **Next recommended ingest**: `Resume Power Packed Resource.xlsx` (action verbs + ATS keyword sheets) or `resume_guide2.md`.

## [2026-05-22] ingest | Resume Power Packed Resource.xlsx

Sixth raw-source ingest. Spreadsheet with four sheets: Action Verbs (103), ATS Tech Stack Keywords (85 position titles), Accomplishment Examples (99), Impact Examples (99 strict XYZ templates).

- **Created**: `sources/power-packed-sheets.md` (`stable`); `roles/data-analyst.md` (`draft`) — xlsx Data Analyst row, analytics promotion, 8 agent rules.
- **Updated** (concepts): `action-verbs` (Rules 5–8: xlsx verb lookup, duplicate dedupe, safe-verb vs sheet disagreement, DS/ML quick-pick table); `xyz-bullet-format` (Rules 12–13: Impact/Accomplishment sheets as templates); `keyword-mirroring` (Rules 24–25: Position Title triple-intersection, guide4 superset); `skills-section-design` (Rule 17: xlsx row secondary checklist); `quantification` (Rule 7: Impact sheet Y-slot patterns).
- **Updated** (roles): `data-scientist.md` (ATS baseline row + guide4/xlsx gap notes); `ml-engineer.md` (MLE baseline row); `genai-llm-engineer.md` (cross-link: no xlsx row, use MLE row for MLOps).
- **Updated** (compiled): `rules-extracted.md` — Bullet Writing 14–16, Keyword Strategy 19–21, Quantification 7, Data Analyst overrides, DS/MLE xlsx baselines; `draft (6-source)`.
- **Updated** (index): 6/8 sources; removed xlsx from pending; cleared `data-analyst` from future roles.
- **Deferred**: `data-engineer.md` (no Sheet 2 row); `accomplishment-structure.md` (folded into xyz-bullet-format).
- **Disagreements documented**: xlsx safe verbs vs resume_guide3 tactile preference; Scikit-learn casing; guide4 superset vs xlsx DS floor.
- **Next recommended ingest**: `resume_guide2.md`.

## [2026-05-22] ingest | ActionVerbsList.pdf

Seventh raw-source ingest. Single-page image PDF: **ACTION VERBS: ORGANIZED BY SKILL SET** — 8 boxes (Communication, Leadership/Mentoring, Research, Creative, Management, Organizational, Financial, Technical), 247 unique verbs, footer variety callout. Transcribed from embedded image (not machine-text PDF).

- **Created**: `sources/action-verbs-pdf.md` (`stable`) — full per-box inventories, xlsx overlap matrix (52 shared / 45 xlsx-only / 195 PDF-only).
- **Updated** (concepts): `action-verbs` (Rules 9–11: xlsx primacy for tech bullets, PDF category picker for soft-skill JDs, variety principle; PDF taxonomy table; Disagreements resolved).
- **Updated** (compiled): `rules-extracted.md` — Bullet Writing rules 17–18; `draft (7-source)`.
- **Updated** (index): 7/8 sources; removed PDF from pending.
- **Disagreements documented**: PDF vs xlsx primacy; PDF Leadership weak verbs vs resume_guide DON'T list; PDF safe verbs vs resume_guide3 (unchanged resolution).
- **Next recommended ingest**: `resume_guide2.md`.

## [2026-05-22] ingest | resume_guide2.md

Eighth and final raw-source ingest. Egor Howell Towards Data Science article (2025-10-20): practitioner DS/ML resume walkthrough with dual-format (LaTeX PDF vs Google Doc), 4-step experience bullets, Skills line discipline, optional summary rules.

- **Created**: `sources/condensed-template.md` (`stable`).
- **Updated** (concepts): `ats-rules` (+Rules 20–21 dual delivery, LaTeX caveat); `multi-audience-framing` (+Rule 10 channel pick); `skills-section-design` (+Rules 18–22: 4–5 lines, assumed-package filter, proficiency language, no star ratings; Disagreements vs guide4/xlsx); `xyz-bullet-format` (+Rules 14–15 Egor 4-step); `quantification` (financial tier in Rule 2); `summary-headline` (+Rules 7–9 forbidden words, guide2 pattern); `one-page-discipline` (Activities/certs in cut order; 10+ years in Disagreements); `section-order` (+Rules 14–20); `projects-section` (+Rule 9 no-experience substitute).
- **Updated** (roles): `data-scientist.md` (+Rules 9, Skills channel, 4-step); `ml-engineer.md` (cross-link + citation).
- **Updated** (compiled): `rules-extracted.md` — `draft (8-source)`; Multi-Audience 9; ATS 18; Bullet 19; Skills 22–24; Section 10–11; DS overrides 8–9.
- **Updated** (index): **8 of 8 sources** — bootstrap complete; removed `resume_guide2.md` from pending.
- **Disagreements resolved**: (1) LaTeX vs ATS → dual-channel, LaTeX default. (2) Pandas/NumPy → JD ∩ xlsx ∩ master wins; guide2 trim when not required. (3) 10+ years multi-page → documented, Jainam 1 page unchanged. (4) Summary optional → corroborates no-summary default.

## [2026-05-22] lint | post-bootstrap health check

First full wiki lint after 8/8 source ingest. Automated checks: orphan pages (none); `rules-extracted.md` provenance refs → concept/role rule blocks (0 broken).

**Findings**
- **Internal contradiction (fixed)**: `section-order.md` Adjacent concepts claimed Awards/Interests were "first cuts" while Rule 18 + `one-page-discipline.md` Rule 4 step 5 designate **Activities/Extracurricular** as the first optional section cut (guide2). Adjacent link text corrected.
- **Stale README**: `roles/README.md` filename examples listed non-existent `data-engineer.md` / `applied-ai-research.md` — marked as planned.
- **Unresolved disagreement (no change)**: `summary-headline.md` remains `needs-review` (McDonald always-prose vs Cody default-none; shape prose vs bullets). Wiki policy: no Summary in default `.tex`; propose only in `diff_first` with approval. `rules-extracted.md` stays `draft` until Jainam confirms permanent summary policy.
- **Schema drift (document only)**: `.cursor/rules/resume-builder.mdc` One-Page cut order step 5 omits Activities; wiki `one-page-discipline` + guide2 include Activities in step 5. Prefer wiki during tailoring.
- **Promotion candidates** (2+ sources, still `draft`): `multi-audience-framing` (3), `section-order` (3), `projects-section` (2), `common-mistakes` (2), `sounding-human-anti-ai-detection` (2), `ml-engineer` (5), `genai-llm-engineer` (3), `data-scientist` (3). Correctly remain `draft`: `ai-bullet-criteria`, `using-ai-to-write-resume`, `resume-validation-tools` (single-source); `data-analyst` (xlsx only).
- **Deferred pages (OK)**: `recruiter-skim-pattern` absorbed in `multi-audience-framing`; `cover-letter` TIH-only; `data-engineer` / `applied-ai-research` per index future list.
- **Master migration note**: `Resume_update/JainamRajput_Resume.tex` may still use draft macros — outside wiki scope; flag at next `tailor` if not yet Jake's-Resume.

## [2026-05-22] wiki | action-verb uniqueness + context-first

- **Updated** `concepts/action-verbs.md`: strengthened Rule 4 (mandatory unique openers across Experience/Projects/Awards; pre-ship scan); added Rule 12 (context-first pick before dedupe); added swap table in Examples.
- **Recompiled** `rules-extracted.md` Bullet Writing rules 13–14 (split uniqueness vs context-fit); renumbered 15–20.
- **Updated** `.cursor/rules/resume-builder.mdc` Hard Constraint #4 to reference wiki Rules 4 and 12.
- **Trigger**: Jainam master had `Reduced` ×3; fixed in `.tex`, rule formalized so tailoring agent enforces going forward.
