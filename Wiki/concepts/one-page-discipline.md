---
type: concept
sources: [resume_guide.md, swe_resume.md, techinterviewhandbookguide.md, resume_guide2.md]
last_updated: 2026-05-22
status: stable
---

# One-Page Discipline

How long the resume should be, what to cut when it overflows, and the final-pass quality bar before sending.

## Rules for the tailoring agent

1. Default target: ONE page. The §6 checklist asks "Is it just one page? If not, do you have the experience to merit 2 or more pages?" — meaning anything beyond one page must be earned by experience depth, not by padding. (per `resume_guide.md` §6 checklist "Layout")
2. For Jainam (early-career DS/ML candidate), one page is non-negotiable. Two-page resumes are for senior candidates whose experience genuinely doesn't fit. (per `resume_guide.md` §6 implication + `.cursor/rules/resume-builder.mdc` Hard Constraint #1 — strict one-page)
3. There must be enough white space to breathe. A page jammed edge-to-edge fails the §6 checklist even if it technically fits. (per `resume_guide.md` §6 "Is there enough white space to breathe?")
4. When overflowing, follow this cut order (do NOT silently shrink fonts/margins beyond allowed ranges first):
   1. Trim filler adjectives ("successfully", "various", "multiple", "several").
   2. Merge two weak bullets into one stronger XYZ bullet.
   3. Drop the weakest bullet in the longest role.
   4. Drop the least JD-relevant project.
   5. Drop "Relevant Coursework" / generic awards / **Activities & Extracurricular** (first optional section to cut per guide2).
   6. Skip **course certificates** unless AWS practitioner-tier or explicit spare space.
   7. ONLY THEN tighten `\itemsep` / `\parsep` within reason; never go below 10pt font or 0.4in margins. (per `.cursor/rules/resume-builder.mdc` Hard Constraint #1 + "One-Page Discipline" cut order — schema-level; `resume_guide.md` §6 is silent on cut order; guide2 Activities-first-cut at step 5)
5. Final-pass quality bar before declaring "done" — all four must pass:
   a. Proofread top-to-bottom.
   b. Proofread again in REVERSE (catches different errors than forward reading).
   c. Compile to PDF and visually confirm it opens correctly on both Mac and PC.
   d. After any tweak post-proofread, re-proofread before sending. (per `resume_guide.md` §5.5 DO list)
6. Get feedback from at least one second pair of eyes before sending. Ideally an experienced tech recruiter; minimum, a friend or partner. (per `resume_guide.md` §5.5 + §6 checklist "Have you received any feedback on your resume and updated it?")
7. **Compress distant/old roles** to a single line (company, title, years) without bullets when space is tight — readers rarely read the bottom of the page. (per `swe_resume.md` Part 3 one-page tips + "Making Your Experience Scannable")
8. Margins may tighten to **0.5in** on all sides as a space tactic — never below schema minimum **0.4in**. (per `swe_resume.md` margins tip; bounded by `.cursor/rules/resume-builder.mdc` HC#1)
9. Expect **3–4 revision cycles** before a resume is submission-ready; treat resume as iterative product. (per `swe_resume.md` Closing Thoughts)
10. Resume is never "done" — iterate after interviews (questions bombed → cut or prep that bullet; positive reactions → consider promoting). (per `swe_resume.md` Closing Thoughts)
11. **Quality over quantity**: a few strongest achievements beat many average bullets — when overflowing, cut weak bullets before shrinking fonts. (per `techinterviewhandbookguide.md` §Less is more — "Highlighting a few of your best achievements is better than including many 'average' achievements")

## Synthesis

One page is a forcing function. It forces the writer to drop weak content, sharpen surviving bullets, and prioritize ruthlessly. A two-page resume is almost always one strong page padded out — recruiters know this and reflexively skip the bottom half.

The source's posture (`resume_guide.md` §6) is permissive — "if you have the experience to merit 2+ pages". But the 6 real example resumes in §3 illustrate the opposite trap: Mark's Apple resume is flagged as "lengthy" at 3½ pages even with extensive professional experience. The advice for early-career candidates is unambiguous: one page.

The cut order above is from `.cursor/rules/resume-builder.mdc` schema (the source itself doesn't ship one), but the underlying principle — content cuts before format hacks — is consistent with the source's "white space to breathe" rule. A resume that fits because the font was shrunk to 9pt and margins to 0.3in fails the readability bar even if it technically reaches one page.

The proofreading discipline (§5.5) is on this page (not its own concept page yet) because it's part of the same "final pass": one-page-fit, PDF compile, Mac/PC parity, reverse-read proof, feedback. They're all the same gate.

`techinterviewhandbookguide.md` corroborates the one-page default and adds explicit **"less is more"** language — prefer dropping average bullets over padding with weak wins.

Adjacent concepts:
- [`section-order.md`](./section-order.md) — what to drop first when overflowing.
- [`ats-rules.md`](./ats-rules.md) — PDF compile + cross-platform check belong here too.
- [`resume-validation-tools.md`](./resume-validation-tools.md) — plain-text test is part of final pass.
- [`xyz-bullet-format.md`](./xyz-bullet-format.md) — XYZ bullets are denser than responsibility bullets, so they buy back vertical space.

## Examples

**Filler-trim pass (step 1 of cut order):**

> BEFORE: Successfully built and deployed multiple machine learning models in production to various downstream services, resulting in significantly improved retention.
>
> AFTER: Built and deployed XGBoost retention model serving 4 downstream services, lifting 30-day retention by 11%.
>
> Lines saved: 1 (in typical 11pt Computer Modern at 0.5in margins).

**Merge weak bullets (step 2):**

> BEFORE (two bullets):
> - Built data pipelines in Airflow.
> - Maintained Airflow DAGs that fed ML training jobs.
>
> AFTER (one bullet):
> - Built and maintained Airflow pipelines feeding 200GB/day into ML training jobs, cutting model-iteration cycle from 5 days to 6 hours.

## Disagreements

**Senior length**: `swe_resume.md` permits multi-page only for CEOs / extreme seniority ("one page unless you're a CEO"). Compatible with `resume_guide.md` §6 "experience to merit 2+ pages" — both agree one page for Jainam. Status promoted to `stable` on 2-source one-page default.

**`resume_guide2.md` multi-page threshold**: guide2 allows 2 pages at **10+ years** experience. **Wiki resolution for Jainam**: unchanged — **one page non-negotiable** (early-career). Document 10+ years as seniority signal only; do not apply to Jainam pipeline.

## Citations

- (per `resume_guide.md` §6 checklist "Layout" section)
- (per `resume_guide.md` §5.5 "Proofreading and feedback")
- (per `resume_guide.md` §3.2 — Mark's Apple resume flagged as "3 1/2 pages long" with implicit critique)
- (per `.cursor/rules/resume-builder.mdc` "One-Page Discipline" — cut-order specifics)
- (per `swe_resume.md` Part 3 — one page, margins to 0.5in, one-line old roles)
- (per `swe_resume.md` Closing Thoughts — 3–4 revisions, iterate as product)
- (per `techinterviewhandbookguide.md` §Less is more — few best achievements over many average ones)
- (per `resume_guide2.md` §General Principles — 1 page unless 10+ years; §Activities/Extracurricular — first section to cut; §Education — skip course certs)
