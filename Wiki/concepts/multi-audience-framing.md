---
type: concept
sources: [swe_resume.md, techinterviewhandbookguide.md, resume_guide2.md]
last_updated: 2026-05-22
status: draft
---

# Multi-Audience Framing — Four Resume Readers

The resume is a product with four sequential audiences, each reading deeper and needing different signals.

## Rules for the tailoring agent

1. Every tailored resume MUST pass all four audience gates in order: **ATS parse** → **recruiter 5–7s skim** → **interviewer defensibility** → **hiring-manager alignment**. A failure at any gate stops the pipeline even if later gates would pass. (per `swe_resume.md` Part 1)
2. **ATS (machines)**: Clean single-column parseable text; standard section titles; keywords + technologies indexed; accomplishments substantively relevant to role (semantic matching, not keyword stuffing alone). (per `swe_resume.md` "Machines (ATS)")
3. **Recruiters (5–7 seconds)**: Min qualifications visible immediately (years, degree, similar titles); one exciting signal above the fold (brand-name employer, JD-relevant project, role-matching tech); one page; no hunting for basics. (per `swe_resume.md` "Recruiters")
4. **Interviewers**: Accomplishment bullets that match team work + technical detail to defend under scrutiny + leadership/initiative signals + no unexplained red flags (short stints, gaps without context). (per `swe_resume.md` "Interviewers")
5. **Hiring managers**: Evidence past work resembles what they're hiring for; measurable impact at appropriate scope; ownership/growth signals (self-direction, driving work to completion); clear visual hierarchy so HM finds what matters in a finalist stack. (per `swe_resume.md` "Hiring Managers")
6. "Above the fold" on a one-page resume = top of page + top of each section. Put JD-critical content there, not at the bottom of Experience. (per `swe_resume.md` Part 3 "Most important stuff at the top")
7. Make **recognizable brand names** and flagship projects visually scannable — recruiters read only the first part of each section. (per `swe_resume.md` "Making Your Experience Scannable")
8. **Employer application forms** may be parsed instead of the PDF — fill Work Experience / Education fields on company portals with the same care as the resume; recruiters may never open the attachment. (per `techinterviewhandbookguide.md` §Do not take job application forms lightly)
9. **Do not apply to many unrelated roles at the same company** — ATS shows recruiters all applications; scattered titles (e.g. SWE + Data Scientist) signal lack of focus or self-awareness. (per `techinterviewhandbookguide.md` §Do not apply to many jobs at the same company)
10. **Pick delivery channel before the four gates**: **Human-forward** (referral, known recruiter/HM, email to hiring team) → ship **LaTeX PDF** (default). **Machine-only funnel** (LinkedIn Quick Apply, Indeed forms, no human guarantee) → same content via **ATS-safer plain export** (standard-font Doc/Word paste) in addition to or instead of PDF attachment per portal limits. See [`ats-rules.md`](./ats-rules.md) Rules 20–21. (per `resume_guide2.md` §The Resume at a glance)

## Synthesis

`resume_guide.md` implicitly assumes a recruiter-centric 10-second skim (Cody's quote). `swe_resume.md` makes the funnel explicit: software scores you first, a human sourcer spends 5–7 seconds, engineers read for interview ammo, and the HM does the deepest pass on finalists only.

This explains why the wiki has separate concept pages for different gates:
- [`ats-rules.md`](./ats-rules.md) + [`skills-section-design.md`](./skills-section-design.md) → machine gate
- [`summary-headline.md`](./summary-headline.md) + [`section-order.md`](./section-order.md) → recruiter gate (min quals + exciting signal)
- [`xyz-bullet-format.md`](./xyz-bullet-format.md) + [`quantification.md`](./quantification.md) → interviewer gate (defensible, quantified accomplishments)
- [`keyword-mirroring.md`](./keyword-mirroring.md) → HM gate (mirror core hiring problem language)

`resume_guide3.md`'s AI-detection filter is a **fifth** automated gate that runs after ATS — see [`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md). McDonald doesn't name GPTZero, but his anti-AI-summary warning targets the same recruiter fatigue.

For Jainam (early-career DS/ML), the recruiter gate is the hardest: without a household-name employer, the "one exciting signal" must come from a quantified project bullet or a distinctive technical specialty stated plainly — not from a buzzword summary.

## Examples

**Recruiter-passing top of page (no brand names, strong project signal):**

> Name + contact with location/remote preference → Education (MS Data Science, 2025) → first Project bullet: "Built PyTorch churn model on 2.1M rows, lifting campaign ROI 14% in 5-week A/B test" → Skills line leads with JD tools.

A recruiter scanning 5 seconds sees: recent relevant degree, quantified ML outcome, named stack.

**Recruiter-failing top of page:**

> Generic summary: "Results-driven data scientist passionate about leveraging AI to drive insights." → Experience starts with "Worked on various analytics tasks."

Fails recruiter gate (vague summary) and likely AI-detection gate. HM never sees it.

## Disagreements

None with other sources on the four-audience model itself — `resume_guide.md` and `resume_guide3.md` don't contradict it; they just don't name all four explicitly. `techinterviewhandbookguide.md` corroborates recruiter/ATS time pressure and adds **application-form** + **multi-apply** hygiene (Rules 8–9) without changing the four-reader funnel.

**LaTeX PDF vs plain Doc (`resume_guide2.md` vs schema)**: guide2 recommends Google Doc for blind applies; wiki keeps LaTeX as default artifact. **Resolved**: channel rule (Rule 10) — format follows funnel, not a single global choice.

## Citations

- (per `swe_resume.md` Part 1 intro — "resume is a product", four personas)
- (per `swe_resume.md` "Machines (ATS)" — parsing, scoring, semantic relevance)
- (per `swe_resume.md` "Recruiters" — 5–7 second skim, min quals + exciting signal)
- (per `swe_resume.md` "Interviewers" — conversation starters, technical detail, red flags)
- (per `swe_resume.md` "Hiring Managers" — alignment, impact, ownership, hierarchy)
- (per `swe_resume.md` Part 3 — "above the fold", scannable brand names)
- (per `techinterviewhandbookguide.md` §Do not take job application forms lightly)
- (per `techinterviewhandbookguide.md` §Do not apply to many jobs at the same company)
- (per `resume_guide2.md` §The Resume at a glance — PDF for human readers, Doc/plain for blind ATS portals)
