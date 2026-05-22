# Resume Builder Wiki — Index

Catalog of every page in the wiki. Update on every ingest.

> **Status: 8 of 8 raw sources ingested.** Bootstrap complete (2026-05-22). `summary-headline` remains `needs-review` (McDonald vs Cody shape; guide2 corroborates optional/none default). TIH ingest skipped section-order/summary per Jainam preference.

---

## Compiled Output

| Page | Purpose |
|------|---------|
| [`rules-extracted.md`](./rules-extracted.md) | The distilled rulebook the tailoring agent reads on every JD pass. Regenerated whenever any concept page changes. **Status: draft (8-source).** |

## Sources (`sources/`)

One summary page per raw source in `../Reference_Materials/`. Populate via `ingest`.

| Slug | Raw source | Status |
|------|-----------|--------|
| [`igotanoffer-mle-guide`](./sources/igotanoffer-mle-guide.md) | `resume_guide.md` | stable |
| [`ai-resume-survival-guide-2025`](./sources/ai-resume-survival-guide-2025.md) | `resume_guide3.md` | stable |
| [`resume-as-product-meta-ats`](./sources/resume-as-product-meta-ats.md) | `swe_resume.md` | stable |
| [`ds-keywords-2026`](./sources/ds-keywords-2026.md) | `resume_guide4.md` | stable |
| [`tih-ats-guide`](./sources/tih-ats-guide.md) | `techinterviewhandbookguide.md` | stable |
| [`power-packed-sheets`](./sources/power-packed-sheets.md) | `Resume Power Packed Resource.xlsx` | stable |
| [`action-verbs-pdf`](./sources/action-verbs-pdf.md) | `ActionVerbsList.pdf` | stable |
| [`condensed-template`](./sources/condensed-template.md) | `resume_guide2.md` | stable |

## Concepts (`concepts/`)

Cross-source synthesis. One page per topic. Populate as concepts emerge during ingest.

| Slug | Topic | Sources backing it | Status |
|------|-------|--------------------|--------|
| [`xyz-bullet-format`](./concepts/xyz-bullet-format.md) | Lazlo Bock XYZ formula + Egor 4-step + bullet structure rules | `resume_guide.md`, `resume_guide3.md`, `swe_resume.md`, `resume_guide2.md` | stable |
| [`action-verbs`](./concepts/action-verbs.md) | Unique openers per page (mandatory), context-first verb pick, xlsx Sheet 1 + PDF taxonomy, tactile vs safe AI-tone | `resume_guide.md`, `resume_guide3.md`, xlsx, `ActionVerbsList.pdf` | stable |
| [`ats-rules`](./concepts/ats-rules.md) | ATS-safe formatting, dual-format channel (LaTeX vs plain), fonts, PDF compile | `resume_guide.md`, `resume_guide3.md`, `swe_resume.md`, `techinterviewhandbookguide.md`, `resume_guide2.md` | stable |
| [`resume-validation-tools`](./concepts/resume-validation-tools.md) | Plain-text paste test, optional ATS scanners, LaTeX validation path | `techinterviewhandbookguide.md` | draft |
| [`keyword-mirroring`](./concepts/keyword-mirroring.md) | Mirroring JD vocabulary, abbreviations, frequency, 25–35 DS keyword budget, placement inference | `resume_guide.md`, `resume_guide3.md`, `swe_resume.md`, `resume_guide4.md`, `techinterviewhandbookguide.md` | stable |
| [`quantification`](./concepts/quantification.md) | Metric rules + financial impact tier + denominator rule | `resume_guide.md`, `resume_guide3.md`, `resume_guide2.md` | stable |
| [`one-page-discipline`](./concepts/one-page-discipline.md) | One-page default, cut order (Activities first), proofreading | `resume_guide.md`, `swe_resume.md`, `techinterviewhandbookguide.md`, `resume_guide2.md` | stable |
| [`section-order`](./concepts/section-order.md) | Section list, recent-grad swap, internship labels, Activities cut | `resume_guide.md`, `swe_resume.md`, `resume_guide2.md` | draft |
| [`summary-headline`](./concepts/summary-headline.md) | Summary optional; forbidden fluff; McDonald vs Cody shape | `resume_guide.md`, `swe_resume.md`, `resume_guide4.md`, `resume_guide2.md` | needs-review |
| [`skills-section-design`](./concepts/skills-section-design.md) | Skills 4–5 lines, assumed-package filter, DS/MLE templates | `resume_guide.md`, `swe_resume.md`, `resume_guide4.md`, `resume_guide2.md` | stable |
| [`common-mistakes`](./concepts/common-mistakes.md) | The 9-category taxonomy of weak AI resume bullets + rewrite patterns | `resume_guide3.md`, `swe_resume.md` | draft |
| [`sounding-human-anti-ai-detection`](./concepts/sounding-human-anti-ai-detection.md) | GPTZero mechanics (perplexity/burstiness), safe→tactile verb swaps, rhythm variation | `resume_guide3.md`, `swe_resume.md` | draft |
| [`ai-bullet-criteria`](./concepts/ai-bullet-criteria.md) | The 5-point AI-bullet audit (model+version, AI action, value, outcome, judgment) | `resume_guide3.md` | draft |
| [`using-ai-to-write-resume`](./concepts/using-ai-to-write-resume.md) | Meta-workflow for using LLMs to draft bullets without overpolishing/overclaiming | `resume_guide3.md` | draft |
| [`multi-audience-framing`](./concepts/multi-audience-framing.md) | Four readers + channel pick (PDF vs plain) + apply hygiene | `swe_resume.md`, `techinterviewhandbookguide.md`, `resume_guide2.md` | draft |
| [`projects-section`](./concepts/projects-section.md) | Projects lever; no-experience substitute; GitHub bar | `swe_resume.md`, `resume_guide2.md` | draft |

**Likely future concept pages** (predicted from skimming remaining raw sources — confirm during next ingests):
- `recruiter-skim-pattern` (likely cross-source; partially absorbed in `multi-audience-framing`)
- `cover-letter` (TIH has a full chapter — source page only unless Jainam requests)

**Claims absorbed inline** (no dedicated page yet — promote when corroborated):
- Personal info DOs/DON'Ts → in `section-order.md`
- Education section DOs/DON'Ts → in `section-order.md`
- Awards & Leadership labeling → in `section-order.md`
- Proofreading discipline → in `one-page-discipline.md`
- Location/remote disclosure → in `section-order.md`
- Per-role playbooks for PM / Designer / Ops / Generalist (`resume_guide3.md` §4, §6, §7, §8) → noted in `sources/ai-resume-survival-guide-2025.md`. Promote to `roles/` only if Jainam pivots away from DS/ML.

## Roles (`roles/`)

Role-specific tailoring playbooks. One page per target role.

| Slug | Role | Sources backing it | Status |
|------|------|--------------------|--------|
| [`ml-engineer`](./roles/ml-engineer.md) | Machine Learning Engineer — training, serving, ML systems (non-LLM-primary) | `resume_guide.md`, `resume_guide3.md`, `resume_guide4.md`, `resume_guide2.md` | draft |
| [`genai-llm-engineer`](./roles/genai-llm-engineer.md) | AI / GenAI / LLM / Agent / RAG Engineer — evals, agents, prompt systems | `resume_guide.md`, `resume_guide3.md`, `resume_guide4.md` | draft |
| [`data-scientist`](./roles/data-scientist.md) | Data Scientist — guide4 bank + guide2 Skills/bullet discipline | `resume_guide4.md`, xlsx, `resume_guide2.md` | draft |
| [`data-analyst`](./roles/data-analyst.md) | Data Analyst / BI — xlsx row, analytics-first promotion | xlsx | draft |

**Likely future role pages**:
- `data-engineer` — no xlsx Position Title row; DE contexts in `power-packed-sheets.md` inline
- `applied-ai-research` — driver: `resume_guide.md` §2.1/§2.6 research framing + future ingests

---

## Log

See [`log.md`](./log.md) for chronological ingests, lints, and major edits.
