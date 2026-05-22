---
type: compiled-rulebook
sources: [resume_guide.md, resume_guide3.md, swe_resume.md, resume_guide4.md, techinterviewhandbookguide.md, Resume Power Packed Resource.xlsx, ActionVerbsList.pdf, resume_guide2.md]
last_updated: 2026-05-22
status: draft
---

# Rules Extracted — Compiled Tailoring Rulebook

The **single distilled rulebook** the tailoring agent consults during every JD pass. Regenerated whenever any rule-bearing concept page changes.

> **Status: draft (8-source).** All 8 raw sources ingested. Summary default unchanged (no summary in `.tex`). Rulebook stays `draft` until summary policy is permanent or Jainam confirms.

---

## Multi-Audience (Four Readers)

Build every tailored resume to pass four gates in sequence: ATS → recruiter skim → interviewer defensibility → hiring-manager alignment. (per `concepts/multi-audience-framing.md`)

1. **ATS**: parseable single-column text; standard section titles; keywords + tech in Skills and bullets; substantive role relevance (semantic ATS, not stuffing). (per `concepts/multi-audience-framing.md` §Rules-2, `concepts/ats-rules.md`)
2. **Recruiters (5–7s)**: min quals visible immediately; one exciting signal above the fold; one page. (per `concepts/multi-audience-framing.md` §Rules-3)
3. **Interviewers**: JD-relevant accomplishments with technical detail; leadership signals; no unexplained red flags. (per `concepts/multi-audience-framing.md` §Rules-4)
4. **Hiring managers**: alignment with team needs; measurable impact at scope; ownership/growth; scannable hierarchy. (per `concepts/multi-audience-framing.md` §Rules-5)
5. Put JD-critical content at top of page and top of each section — "above the fold." (per `concepts/multi-audience-framing.md` §Rules-6)
6. Surface recognizable brand names and flagship work where they exist. (per `concepts/multi-audience-framing.md` §Rules-7)
7. Treat **employer portal forms** (Work Experience / Education fields) with same accuracy as the PDF — resume may never be opened. (per `concepts/multi-audience-framing.md` §Rules-8)
8. Do **not** apply to many unrelated roles at the same company — ATS shows all applications to recruiters. (per `concepts/multi-audience-framing.md` §Rules-9)
9. **Channel pick**: human-forward (referral, known recruiter/HM) → LaTeX PDF; machine-only funnel (LinkedIn Quick Apply, Indeed forms) → also use ATS-safer plain export (standard-font Doc/Word), same content. (per `concepts/multi-audience-framing.md` §Rules-10, `concepts/ats-rules.md` §Rules-20-21)

## Bullet Writing

1. Every Experience and Projects bullet MUST follow the XYZ pattern: `Accomplished [X] as measured by [Y] by doing [Z]`. (per `concepts/xyz-bullet-format.md` §Rules-1)
2. Lead with impact (X), not with task. McDonald: *"Delivered [business value] using [technology/approach]"* — compatible rendering. (per `concepts/xyz-bullet-format.md` §Rules-2, §Rules-11)
3. Z must name the programming language and ML libraries used. Generic verbs without stack signal fail ATS keyword screens. (per `concepts/xyz-bullet-format.md` §Rules-3)
4. If Y (metric) is unknown, ASK Jainam — never invent. (per `concepts/xyz-bullet-format.md` §Rules-4)
5. Bullets describing responsibilities ("Responsible for...", "Worked on...", "Helped with...") are forbidden. (per `concepts/xyz-bullet-format.md` §Rules-5)
6. Tense: present for current-role ongoing duties; past for past roles AND completed achievements within the current role. (per `concepts/xyz-bullet-format.md` §Rules-6)
7. Frame ML work as **problem solved**, not **tool used**. (per `concepts/xyz-bullet-format.md` §Rules-7)
8. Within each role, order bullets by **JD relevance / impact**, not chronology — best bullet first. (per `concepts/xyz-bullet-format.md` §Rules-8)
9. Bullets must be **interview-defensible** (specific enough to discuss under scrutiny). (per `concepts/xyz-bullet-format.md` §Rules-9)
10. **Embed technologies in accomplishment bullets**, not only in Skills. (per `concepts/xyz-bullet-format.md` §Rules-10)
11. Every bullet opens with a strong action verb. No first-person pronouns. (per `concepts/action-verbs.md` §Rules-1)
12. Choose verbs that map to one of the 7 MLE recruiter-scanned skills (Leadership, Communication, Data analysis, Facilitation, System design, End-to-end ML, GenAI). (per `concepts/action-verbs.md` §Rules-3)
13. **Unique openers (mandatory):** Each Experience, Projects, and Awards bullet on the one-page resume opens with a **different** action verb — zero duplicate openers (scan before ship; coursework lines exempt). (per `concepts/action-verbs.md` §Rules-4)
14. **Context-first verb pick:** Opener must match the bullet's **primary action** (xlsx Context column), then enforce uniqueness — not a random synonym for variety. (per `concepts/action-verbs.md` §Rules-12)
15. Opening verb MUST exist in xlsx Sheet 1 (Action Verbs) with matching Context column; dedupe duplicate sheet rows. (per `concepts/action-verbs.md` §Rules-5-6)
16. Avoid "safe AI-tone" verbs as defaults even when on the sheet; prefer tactile verbs. See `## Voice & Anti-AI-Detection`. (per `concepts/action-verbs.md` §Rules-7-8)
17. Use xlsx Sheet 4 (Impact Examples) as XYZ phrasing reference; Sheet 3 for density check — never copy verbatim. (per `concepts/xyz-bullet-format.md` §Rules-12-13)
18. Tech/DS/ML bullets: xlsx Sheet 1 + Context column remain canonical; `ActionVerbsList.pdf` does not override. (per `concepts/action-verbs.md` §Rules-9)
19. Soft-skill-heavy JDs: map bullets to PDF skill-set boxes (Communication, Leadership, Research, Management, etc.); still forbid weak openers and duplicate openers. (per `concepts/action-verbs.md` §Rules-10-11)
20. **Egor 4-step pass** on Experience/Projects: problem modeled → tech/algorithms → metric improved → business/financial value. Maps to XYZ; use both. Explicit model names; no vague "ML model." (per `concepts/xyz-bullet-format.md` §Rules-14-15)

## AI-Specific Bullet Criteria

Any bullet that touches AI, GenAI, LLM, automation, or agent work MUST satisfy at least 3 of these 5 criteria (4-5 strongly preferred). (per `concepts/ai-bullet-criteria.md`)

1. Name the model/tool with version. (per `concepts/ai-bullet-criteria.md` §Rules-2)
2. Describe what the AI actually did. (per `concepts/ai-bullet-criteria.md` §Rules-3)
3. Ground the task in product/business/user value. (per `concepts/ai-bullet-criteria.md` §Rules-4)
4. Include a measurable or observable outcome. (per `concepts/ai-bullet-criteria.md` §Rules-5)
5. Show judgment, constraint, or iteration. (per `concepts/ai-bullet-criteria.md` §Rules-6)

## Common Mistakes Filter

Before shipping, run AI-touching bullets through the 9-category taxonomy (`concepts/common-mistakes.md` §Rules-1–10) AND all bullets through McDonald general filters: buzzwords, zero-impact activities, wall of text, irrelevant filler, ATS tricks (§Rules-13–14).

## ATS & Formatting

1. NO design features: images, icons, photos, shaded boxes, graphical separators. (per `concepts/ats-rules.md` §Rules-1)
2. Single column body ONLY — no `multicol`, no two-column sidebar (McDonald two-column suggestion rejected for `.tex`). (per `concepts/ats-rules.md` §Rules-2, §Rules-13)
3. NO candidate photo. (per `concepts/ats-rules.md` §Rules-3)
4. NO content in PDF headers/footers. (per `concepts/ats-rules.md` §Rules-4)
5. Compile to PDF; verify Mac AND PC; Google Docs upload sanity check if parse looks off. (per `concepts/ats-rules.md` §Rules-5, §Rules-11)
6. Standard section titles — no creative replacements ("My Journey"). (per `concepts/ats-rules.md` §Rules-8)
7. No tables/text boxes/icons in body. (per `concepts/ats-rules.md` §Rules-9)
8. Semantic ATS: accomplishments substantively relevant — no keyword stuffing or white-text tricks. (per `concepts/ats-rules.md` §Rules-10, §Rules-12)
9. Skills as single `itemize` block (Jake's pattern). (per `concepts/skills-section-design.md` §Rules-1)
10. Keep `\input{glyphtounicode}` + `\pdfgentounicode=1`. (per `concepts/ats-rules.md` §Synthesis)
11. Pass AI-detection filter after ATS. See `## Voice & Anti-AI-Detection`. (per `concepts/ats-rules.md` §Synthesis)
12. **Fonts**: standard typefaces only — LaTeX: Computer Modern/Latin Modern via `pdflatex`; no `fontspec`/system/decorative fonts. Word-equivalent whitelist: Arial, Calibri, Garamond. Exotic fonts → ATS glyph failures. (per `concepts/ats-rules.md` §Rules-14)
13. **Minimum 10pt** body text — never below 10pt to fit one page. (per `concepts/ats-rules.md` §Rules-15)
14. **Never** create/export from Photoshop, graphic-design tools, or flashy online resume builders. (per `concepts/ats-rules.md` §Rules-16)
15. **No symbols/icons in section titles** — plain standard words only. (per `concepts/ats-rules.md` §Rules-17)
16. **Highlightable text**: LaTeX path = `glyphtounicode` + `\pdfgentounicode=1` + mandatory plain-text paste test. (per `concepts/ats-rules.md` §Rules-18, `concepts/resume-validation-tools.md`)
17. **No header/footer content zones** — body only; 0.5in margins OK (not below 0.4in without content cuts). (per `concepts/ats-rules.md` §Rules-19)
18. **Dual delivery**: LaTeX PDF default; blind ATS portals → plain/Doc export with standard fonts (Arial, Calibri, Georgia, Times New Roman). Do not abandon LaTeX pipeline. (per `concepts/ats-rules.md` §Rules-20-21)

## Pre-Ship Validation

1. **Plain-text paste test** on every final PDF — fix missing text, garbled characters, scrambled sections. (per `concepts/resume-validation-tools.md` §Rules-1)
2. Re-run plain-text test after any post-validation edit. (per `concepts/resume-validation-tools.md` §Rules-6)
3. Optional external scanners (Resume Worded, targeted-JD tools) for hints only — never auto-add unsupported keywords. (per `concepts/resume-validation-tools.md` §Rules-4-5)
4. Google Docs upload as secondary parse check when plain-text looks suspicious. (per `concepts/resume-validation-tools.md` §Rules-3)

## Keyword Strategy

1. Read JD end-to-end; mirror tokens with exact casing only where master supports them. (per `concepts/keyword-mirroring.md` §Rules-1)
2. Match JD verbs in bullet openers when accurate. (per `concepts/keyword-mirroring.md` §Rules-2)
3. JD tools in Skills AND in bullet Z-clauses. (per `concepts/keyword-mirroring.md` §Rules-3-4)
4. Never keyword-stuff or buzzword for its own sake. (per `concepts/keyword-mirroring.md` §Rules-5-6)
5. Research company values subtly. (per `concepts/keyword-mirroring.md` §Rules-7)
6. Exact casing for ML/cloud tools; model versions for LLM families. (per `concepts/keyword-mirroring.md` §Rules-8-10)
7. Weight **repeated** JD terms over one-off mentions. (per `concepts/keyword-mirroring.md` §Rules-11)
8. Focus on must-haves; ignore filler requirements. (per `concepts/keyword-mirroring.md` §Rules-12)
9. Identify **core hiring problem** and mirror that language (ownership vs scale vs reliability). (per `concepts/keyword-mirroring.md` §Rules-13)
10. Prefer **role-type resume variants** for big targets; still mirror top JD terms within the chosen variant. (per `concepts/keyword-mirroring.md` §Rules-14)
11. Skills: truthful, JD-ordered, discussable in interview; drop unanchored skills. (per `concepts/skills-section-design.md` §Rules-5, §Rules-10-13)
12. **25–35 keyword budget** for DS/MLE JDs: JD-matched, evidence-backed terms across Skills + bullets + Projects collectively — not 60+ term dump. (per `concepts/keyword-mirroring.md` §Rules-16)
13. **General + specific pairing** in bullets (e.g. Machine Learning + TensorFlow + Python in one line). (per `concepts/keyword-mirroring.md` §Rules-17)
14. **MLOps/deployment keywords** when JD mentions production — surface if master supports; GAP otherwise. (per `concepts/keyword-mirroring.md` §Rules-18-19, `roles/data-scientist.md`)
15. **Spell out abbreviation full forms** when JD uses them (e.g. Amazon Web Services alongside AWS). (per `concepts/keyword-mirroring.md` §Rules-20)
16. **Frequency by JD importance** — repeated JD terms outrank one-offs; stay truthful. (per `concepts/keyword-mirroring.md` §Rules-21)
17. **3–5 JD frequency-tool workflow** for role-type variants (checklist only, not auto bullets). (per `concepts/keyword-mirroring.md` §Rules-22)
18. **ATS placement inference** — do not repeat keywords in contexts that misstate years of experience. (per `concepts/keyword-mirroring.md` §Rules-23)
19. **Position Title row intersection**: JD ∩ xlsx Sheet 2 row ∩ master → mandatory verbatim Skills entry. (per `concepts/keyword-mirroring.md` §Rules-24)
20. **DS xlsx row is baseline; guide4 is superset** — do not drop guide4-only terms (Transformers, MLOps, etc.) when JD + master support. (per `concepts/keyword-mirroring.md` §Rules-25)
21. **xlsx Sheet 2 secondary checklist** for non-DS roles via matching Position Title row. (per `concepts/skills-section-design.md` §Rules-17)
22. **Skills 4–5 line cap**; guide2 assumed-package filter (omit NumPy/Pandas/Matplotlib on DS JDs unless JD/xlsx intersection requires). (per `concepts/skills-section-design.md` §Rules-18-19)
23. **Languages**: may use proficient/familiar with; **tools**: bare exact-cased terms. No star ratings or bare "advanced." (per `concepts/skills-section-design.md` §Rules-20-21)
24. Avoid suspicious language laundry lists in Skills. (per `concepts/skills-section-design.md` §Rules-22)

## Quantification & Metrics

1. Every outcome bullet MUST include quantified Y where one exists. (per `concepts/quantification.md` §Rules-1)
2. Prefer **financial** (revenue, cost, ROI) > business/user > efficiency > model-quality metrics when evidence exists. (per `concepts/quantification.md` §Rules-2)
3. Anchor metrics with units + context. (per `concepts/quantification.md` §Rules-3)
4. Unknown metric → ASK Jainam. (per `concepts/quantification.md` §Rules-4)
5. Max ~3–4 numbers per bullet before splitting. (per `concepts/quantification.md` §Rules-5)
6. Awards need denominators. (per `concepts/quantification.md` §Rules-6)
7. Use xlsx Sheet 4 Impact Examples as Y-slot pattern library — paraphrase only. (per `concepts/quantification.md` §Rules-7)

## One-Page Discipline

1. ONE page default; Jainam early-career: non-negotiable. (per `concepts/one-page-discipline.md` §Rules-1-2)
2. Enough white space — no wall of text. (per `concepts/one-page-discipline.md` §Rules-3)
3. Cut order: filler → merge bullets → drop weakest experience bullet → drop weakest project → drop coursework/awards/**Activities** → skip course certs → then tighten spacing (never <10pt / <0.4in margins). (per `concepts/one-page-discipline.md` §Rules-4)
4. Compress old roles to one line when needed. (per `concepts/one-page-discipline.md` §Rules-7)
5. Margins may go to 0.5in (not below 0.4in). (per `concepts/one-page-discipline.md` §Rules-8)
6. Final pass: proofread forward + reverse, PDF compile, Mac/PC check. (per `concepts/one-page-discipline.md` §Rules-5)
7. Human feedback + expect 3–4 revisions; iterate post-interview. (per `concepts/one-page-discipline.md` §Rules-6, §Rules-9-10)
8. **Less is more**: few strongest achievements beat many average bullets — cut weak before font hacks. (per `concepts/one-page-discipline.md` §Rules-11)

## Voice & Anti-AI-Detection

1. Never paste LLM drafts verbatim; rewrite in Jainam's voice. (per `concepts/sounding-human-anti-ai-detection.md` §Rules-2)
2. Avoid safe AI verbs; prefer tactile verbs. (per `concepts/sounding-human-anti-ai-detection.md` §Rules-3-4)
3. Vary burstiness and perplexity across bullets. (per `concepts/sounding-human-anti-ai-detection.md` §Rules-5-6)
4. Optional GPTZero pre-flight on high-stakes apps. (per `concepts/sounding-human-anti-ai-detection.md` §Rules-7)
5. Never ship AI-written **summary** prose. (per `concepts/sounding-human-anti-ai-detection.md` §Rules-10)
6. Filter order: ATS → XYZ → human voice. (per `concepts/sounding-human-anti-ai-detection.md` §Rules-9)

## Using AI to Draft Bullets (workflow rules for the agent)

1. Never invent substance or metrics. (per `concepts/using-ai-to-write-resume.md` §Rules-1, §Rules-6)
2. Junior editor, not author. (per `concepts/using-ai-to-write-resume.md` §Rules-2)
3. Avoid overgeneralizing, overpolishing, overclaiming. (per `concepts/using-ai-to-write-resume.md` §Rules-3)
4. Four-step workflow: substance → constrained draft → alternates → reflection. (per `concepts/using-ai-to-write-resume.md` §Rules-4)
5. Acid test: would Jainam recognize this? (per `concepts/using-ai-to-write-resume.md` §Rules-7)

## Projects Section

1. Jainam default: Projects **essential** — early-career proof of work. (per `concepts/projects-section.md` §Rules-3)
2. Experienced + strong paid ML: cap at 1–2 JD-relevant projects. (per `concepts/projects-section.md` §Rules-1)
3. Career pivot / new grad: promote Projects; pivot may move Projects **above** Experience. (per `concepts/projects-section.md` §Rules-2, §Rules-4)
4. GitHub in contact only if deployed + documented repos. (per `concepts/projects-section.md` §Rules-5)
5. No generic project one-liners — specificity + personality. (per `concepts/projects-section.md` §Rules-6)
6. Overflow cut: drop least JD-relevant project before Experience bullets. (per `concepts/projects-section.md` §Rules-8)

## Section Structure

1. Jainam effective order: Personal info → Education → Work experience → Projects → Technical Skills → Awards & Leadership (if real content). (per `concepts/section-order.md` §Synthesis)
2. Recent-grad: Education before Experience (active for Jainam). (per `concepts/section-order.md` §Rules-2)
3. Personal info: name, email, phone, city, LinkedIn, GitHub (if bar met), location/remote; no photo/labels/street address. (per `concepts/section-order.md` §Rules-3, §Rules-11-12)
4. Education / Awards rules unchanged from `section-order.md` §Rules-4-5.
5. Tailor section order on JD signal; pivot → Projects up. (per `concepts/section-order.md` §Rules-8, §Rules-10)
6. **Summary/Headline**: DEFAULT **no** summary block in `.tex`. (per `concepts/summary-headline.md` §Rules-3, §Rules-6)
7. NEVER vague objective or AI buzzword summary; **forbidden words**: passionate, hardworking, determined, motivated (as filler). (per `concepts/summary-headline.md` §Rules-1, §Rules-7)
8. **Propose summary only in `diff_first` with user approval**. If approved: McDonald 2–3 sentences OR Cody 2 XYZ bullets OR guide2 2-sentence factual pattern — user choice. (per `concepts/summary-headline.md` §Rules-5, §Rules-8)
9. If Cody-style summary used: 2 bullets max, XYZ-shaped, never prose paragraph. (per `concepts/summary-headline.md` §Rules-2, §Rules-4)
10. Skip summary when Experience + Projects already convey role/domain. (per `concepts/summary-headline.md` §Rules-9)
11. Optional **job title in header** when JD-aligned. Label internships vs full-time; no sub-bullets in Experience. Activities/Extracurricular first cut when overflowing. (per `concepts/section-order.md` §Rules-14-18)

## Role-Specific Overrides

**ML Engineer / MLE / Sr. MLE / Staff MLE / SDE-ML** (per [`roles/ml-engineer.md`](./roles/ml-engineer.md)) — **not** LLM-primary JDs:
1. MLE keyword-bank Skills; flag JD gaps.
2. MLE bullet promotion order (end-to-end ML → production → research → leadership).
3. Senior MLE: leadership up, coursework/GPA down.
4. If JD is LLM/RAG/agent-heavy → use GenAI overrides below instead.
5. Pre-ship: Common Mistakes + Anti-AI-Detection after XYZ + ATS.

**GenAI / LLM Engineer / AI Engineer / Agent Engineer / RAG Engineer** (per [`roles/genai-llm-engineer.md`](./roles/genai-llm-engineer.md)):
1. Load GenAI playbook first when title or must-haves name LLM, RAG, agents, LangChain, prompt engineering, evals.
2. Promote P0 master bullets: Deloitte agentic (latency/cost), CI eval pipeline, DSPy/LangChain accuracy, RAG/GPT-3.5, SEC hybrid LLM project.
3. GenAI 6-line Skills template; LLM/GenAI + Frameworks categories first.
4. Every LLM bullet: XYZ + AI-bullet audit ≥4/5 + system checklist ≥2 signals.
5. Do not invent model versions (Claude/GPT-4) beyond master; flag vector DB/K8s/Pinecone as GAPs if JD requires.
6. Demote Tableau/analytics project before dropping LLM bullets on one-page squeeze.
7. Pre-ship: Common Mistakes + Anti-AI-Detection after XYZ + ATS.

**Data Scientist / DS / Senior DS / Applied DS / Analytics Scientist** (per [`roles/data-scientist.md`](./roles/data-scientist.md)):
1. Load DS keyword bank; 25–35 collective JD-matched keywords; general+specific in bullets.
2. DS bullet promotion: quantified ML outcomes → analytics/EDA → production/RAG → research methods.
3. DS Skills: 8-category template when space allows; else merge lines — never tables. (per `concepts/skills-section-design.md` §Rules-14-16)
4. DS title + MLOps-heavy JD body → also apply MLE promotion rules (`roles/ml-engineer.md` Rule-9).
5. Default no Summary; guide4/guide2 summary patterns only with user approval in `diff_first`.
6. Flag unsupported guide4 terms (Kubernetes, MLflow, XGBoost, etc.) as GAPs — do not invent.
7. Apply xlsx **Data Scientist baseline row** (15 terms) for triple-intersection Skills check. (per `roles/data-scientist.md` ATS baseline)
8. DS Skills: 4–5 lines; guide2 trim for assumed packages when JD doesn't require; mass-apply → note plain export in `diff_first`. (per `roles/data-scientist.md`, `concepts/skills-section-design.md` §Rules-18-19)
9. Egor 4-step pass on top DS bullets; financial impact when in master. (per `roles/data-scientist.md` Rule-9)

**Data Analyst / DA / BI Analyst** (per [`roles/data-analyst.md`](./roles/data-analyst.md)):
1. Load Data Analyst xlsx row (SQL, Tableau, Power BI, Snowflake, BigQuery, …) as baseline checklist.
2. Promotion: SQL + KPI/dashboard outcomes first; demote LLM/training bullets unless JD requires ML.
3. Keyword budget ~20–30; route to DS/MLE playbook if JD lists PyTorch/TensorFlow as must-haves.
4. Triple-intersection for row terms; flag Excel/Looker/Alteryx/Redshift GAPs honestly.
5. Default no Summary.

**MLE xlsx row** (add to MLE overrides): apply **Machine Learning Engineer** Sheet 2 row for JD ∩ row ∩ master (MLflow, Kubeflow, SageMaker, FastAPI, etc.) — see `roles/ml-engineer.md` ATS baseline.

**GenAI** (no xlsx row): MLE row for MLOps terms + `roles/genai-llm-engineer.md` for LLM terms. (per `roles/genai-llm-engineer.md` xlsx note)

_(Data Engineer role page deferred — no Sheet 2 row; DE contexts in `power-packed-sheets.md` inline.)_

---

## Regeneration Notes

- This file is **compiled output**, not hand-edited. To change a rule, edit the source concept page in `concepts/` and re-compile.
- Provenance: every rule ends with `(per concepts/<page>.md §<section>)` so it's traceable.
- **3-source ingest (2026-05-22)**: added `swe_resume.md` — new `## Multi-Audience` and `## Projects Section` sections; extended Bullet Writing, ATS, Keyword Strategy, One-Page, Section Structure (summary disagreement documented).
- **4-source ingest (2026-05-22)**: added `resume_guide4.md` — `roles/data-scientist.md`; Keyword Strategy rules 12–14; DS Role-Specific Overrides; `skills-section-design` promoted to `stable`.
- **5-source ingest (2026-05-22)**: added `techinterviewhandbookguide.md` — fonts/extractability in ATS; new `## Pre-Ship Validation`; Keyword Strategy rules 15–18; Multi-Audience rules 7–8; One-Page rule 8. Skipped TIH section-order and summary (Jainam preference).
- **2026-05-22 role split**: added `roles/genai-llm-engineer.md` (user request); GenAI content moved from `ml-engineer.md`; MLE overrides no longer cover AI Engineer / LLM Engineer aliases.
- **6-source ingest (2026-05-22)**: added `Resume Power Packed Resource.xlsx` — `sources/power-packed-sheets.md`; `roles/data-analyst.md`; Bullet Writing rules 14–16 (verb sheet + impact templates); Keyword Strategy rules 19–21 (Position Title intersection); Quantification rule 7; DS/MLE xlsx baseline rows; Data Analyst role overrides.
- **7-source ingest (2026-05-22)**: added `ActionVerbsList.pdf` — `sources/action-verbs-pdf.md`; Bullet Writing rules 17–18 (xlsx primacy for tech bullets; PDF skill-set picker for soft-skill JDs).
- **8-source ingest (2026-05-22)**: added `resume_guide2.md` — `sources/condensed-template.md`; Multi-Audience rule 9 (channel pick); ATS rules 18 (dual delivery); Bullet Writing rule 19 (Egor 4-step); Keyword/Skills rules 22–24; Quantification financial tier; One-Page Activities/certs cut; Section Structure rules 10–11; DS overrides 8–9. Disagreements resolved: LaTeX+plain channel (not Doc-only); Pandas/NumPy JD-intersection wins over blanket omit; Jainam stays 1 page (guide2 10+ years documented only).
- **2026-05-22 action-verbs**: strengthened unique-opener rule (Rule 4) + context-first pick (Rule 12); `rules-extracted` Bullet Writing rules 13–14 split; renumbered 15–20.
- **Unresolved**: `summary-headline.md` McDonald (always prose summary) vs Cody (default none) — wiki picks Cody default for Jainam; guide2 corroborates optional/skip; shape (prose vs bullets) still `needs-review`.
- **Promoted to `stable` this ingest**: `one-page-discipline` (2-source one-page rule).
- **New concept pages at `draft`**: `multi-audience-framing`, `projects-section` (guide2 corroborates projects/no-experience; still `draft` until promoted).
