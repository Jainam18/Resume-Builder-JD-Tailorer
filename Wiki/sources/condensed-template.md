---
type: source
sources: [resume_guide2.md]
last_updated: 2026-05-22
status: stable
---

# Egor Howell DS/ML Resume Template — Source Summary

> **Raw source**: `../../Reference_Materials/resume_guide2.md`
> **Author / origin**: Egor Howell — Towards Data Science article; practitioner + career coach (100+ DS/ML resumes reviewed).
> **Date published / accessed**: Published 2025-10-20; ingested 2026-05-22.
> **URL**: https://towardsdatascience.com/this-resume-landed-me-100k-data-science-ml-offers/

## TL;DR

- Practitioner walkthrough of a resume that landed multiple $100K+ DS/ML offers — section-by-section, not FAANG-recruiter formal like `resume_guide.md`.
- **Dual-format strategy**: LaTeX PDF when a human will read it; Google Doc (standard fonts) for blind ATS paths (LinkedIn Quick Apply, Indeed forms).
- **Skills discipline**: 4–5 lines max; list differentiators (Git, AWS, Databricks), not assumed DS packages (NumPy, Pandas, Matplotlib).
- **Experience bullet framework** (4 steps): problem modeled → tech/algorithms → metrics improved → business/financial value.
- **Summary optional** — skip if resume is self-explanatory; never use "passionate / hardworking / determined"; factual 2-sentence pattern when tailoring for ATS.

## Unique contributions

What this source adds that others don't (or state less explicitly):

1. **Application-channel pick** — same content, two delivery formats by funnel type (human-forward vs machine-only). Only source that recommends maintaining a parallel Google Doc for high-ATS-risk applies while keeping LaTeX for recruiter/HM paths.
2. **Assumed-DS-package filter** — for DS roles, omit NumPy/Pandas/Matplotlib from Skills (recruiter assumes them); surface Git, AWS, Argo, Bash, Databricks instead. Conflicts with `resume_guide4.md` 8-category template — resolved in [`skills-section-design.md`](../concepts/skills-section-design.md).
3. **Skills line budget** — hard 4–5 line cap (not just "don't list Word").
4. **Proficiency qualifiers** — "proficient" / "familiar with" for languages; LeetCode-easy bar; forbid star ratings and bare "advanced".
5. **Financial impact as ideal metric** — "profit is profit"; companies care about financial benefit over model family.
6. **Named 4-step bullet checklist** — parallel to XYZ but framed as analysis → stack → metric → business value (not attributed to Lazlo Bock).
7. **Activities / extracurricular as first cut** — optional personality section; cut before other sections when space tight.
8. **Course certs generally skip** — unless AWS practitioner-tier or spare space.
9. **Internship vs full-time** labeling and **no sub-bullets** in Experience.

**Mostly redundant with**: `resume_guide.md`, `swe_resume.md`, `techinterviewhandbookguide.md`, xlsx Impact Examples (XYZ structure).

**Template note**: Article uses Timmy Chan's DS LaTeX template (CC BY 4.0). Jainam pipeline uses **Jake's Resume** — lineage only, not a format switch.

## Key claims (with section anchors)

- **§ATS / dual format**: LaTeX PDF can struggle with ATS; Google Doc safer for portals with no human guarantee; PDF fine when recruiter/HM will read. (§The Resume at a glance)
- **§General Principles**: No spelling/grammar errors; 1 page unless 10+ years; consistent fonts; no fancy formatting/graphics/icons; avoid bias fields; bullets not block text; Google Doc fonts Times New Roman / Calibri / Georgia; LaTeX for PDF; tailor every section to JD.
- **§Header**: Name; optional job title; phone, email; city + country; working LinkedIn/GitHub/Kaggle/Medium links.
- **§Summary Statement**: Optional; skip if redundant; good for company/role tailoring and ATS; ban passionate/hardworking/determined; 2-sentence factual who + domain example.
- **§Technical Skills**: 4–5 lines max; high on resume for recruiter scan; don't list too many languages (buzzword suspicion); proficient/familiar with for coding; no star ratings; omit assumed DS packages; list Git, AWS, Argo, Bash, Databricks.
- **§Experience/Projects**: Numbers and figures always; financial impact ideal; technical step + model name + metric + business tie; be explicit on tech for ATS; paid work only (research OK); reverse chronological; label internships vs full-time; no sub-bullets; no experience → Projects with same framing.
- **§Education**: No experience → Education before Work then Projects; 4+ years → simple block; master's in STEM often required; GPA if impressive only; hackathons/projects/awards; skip module lists; skip course certs unless AWS practitioner or space.
- **§Activities / Extracurricular**: Optional; first to cut; personality OK (YouTube, blog) in rare cases.

## Direct quotes worth reusing

- *"That's the baseline of anyone a company wants to hire."* — on passionate/hardworking/determined summary fluff.
- *"Whether you use a neural network or linear regression, it doesn't matter. Profit is profit."* — business framing for ML bullets.
- *"If you feel comfortable answering easy Leetcode problems in that language, then you are proficient."* — proficiency bar for languages.
- *"I assume you are familiar with NumPy, Pandas, and Matplotlib; there is no need to explicitly state this."* — DS skills filter (for DS JDs without explicit JD mention).

## Links into the wiki

- **Updated concepts**: [`../concepts/ats-rules.md`](../concepts/ats-rules.md) · [`../concepts/multi-audience-framing.md`](../concepts/multi-audience-framing.md) · [`../concepts/skills-section-design.md`](../concepts/skills-section-design.md) · [`../concepts/xyz-bullet-format.md`](../concepts/xyz-bullet-format.md) · [`../concepts/quantification.md`](../concepts/quantification.md) · [`../concepts/summary-headline.md`](../concepts/summary-headline.md) · [`../concepts/one-page-discipline.md`](../concepts/one-page-discipline.md) · [`../concepts/section-order.md`](../concepts/section-order.md) · [`../concepts/projects-section.md`](../concepts/projects-section.md)
- **Updated roles**: [`../roles/data-scientist.md`](../roles/data-scientist.md) · [`../roles/ml-engineer.md`](../roles/ml-engineer.md) (cross-link only)
- **Touched in `index.md`**: yes — 8 of 8 raw sources ingested.
- **Compiled into**: [`../rules-extracted.md`](../rules-extracted.md) — 8-source regeneration.

## Claims absorbed inline (no dedicated concept page)

- Timmy Chan template / Overleaf reference — informational in source only; Jake's-Resume remains schema template.
- Marketing ATS stats (99% Fortune 500, 75% fail ATS) — not compiled to rules; cite here only.
- Embedded iframe / coaching CTA — ignored.

## Disagreements (source-level index)

| Topic | guide2 | Wiki resolution |
|-------|--------|-----------------|
| LaTeX vs ATS | LaTeX risky; use Doc for blind apply | Keep LaTeX default; add channel rule for blind portals |
| Pandas/NumPy in Skills | Omit assumed packages | JD ∩ xlsx ∩ master wins; guide2 trim when not in JD |
| Multi-page | 10+ years OK | Jainam: 1 page non-negotiable |
| Summary | Optional, ATS-useful | Default none; guide2 pattern on `diff_first` approval |
