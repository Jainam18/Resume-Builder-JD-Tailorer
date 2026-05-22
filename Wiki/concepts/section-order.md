---
type: concept
sources: [resume_guide.md, swe_resume.md, resume_guide2.md]
last_updated: 2026-05-22
status: draft
---

# Section Order

Which sections to include, in what order, and what goes in each.

## Rules for the tailoring agent

1. Default section list for an MLE/DS resume:
   1. Personal information (untitled — name + contact block)
   2. Work experience
   3. Education
   4. Skills / Tools
   5. Interests / Extracurricular (or "Awards & Leadership" — see Rule 5)
   (per `resume_guide.md` §5.3)
2. If Jainam is a recent graduate (no full-time post-grad role, or <2 years experience), Education moves to position 2 (before Work experience). Google explicitly recommends this. (per `resume_guide.md` §5.3 AND §5.4.3: "if you have recently graduated and only have internship experiences instead of relevant work experience, this section should follow the Personal Information section")
3. **Personal information** block (top of page):
   a. DO: bigger font for name (use Jake's-Resume `\Huge\scshape`); include name, email, phone, city; link to LinkedIn (and GitHub if engineering-focused).
   b. DO: state location AND remote/hybrid/relocation preferences explicitly (e.g., "San Francisco | Open to Remote | Hybrid within Bay Area").
   c. DON'T: title this section (no "Contact Information" heading); include street address; include photo/DOB/gender; label fields with "Email:" / "Tel:" prefixes — they're obvious.
   (per `resume_guide.md` §5.4.1 DO/DON'T + Tip #4 on locations)
4. **Education**:
   a. DO: most recent degree first; include degree name, university, dates; list relevant coursework only if recent grad AND the coursework strengthens JD fit; include GPA / standardized test results if competitive; detail awards with their selectivity ("2 awards for 1,000 students").
   b. DON'T: panic about not having a degree (high school grades work); include high school once you have a degree; include thesis/dissertation unless recent grad AND framed simply.
   (per `resume_guide.md` §5.4.3 DO/DON'T)
5. **Awards & Leadership** section (the "Extracurricular" replacement):
   a. Label it "Awards & Leadership" — that's Google's recommended label and signals correctly for tech roles.
   b. Include only if at least 2–3 strong bullets exist. If weak, OMIT entirely — don't pad.
   c. Each award must include selectivity context ("1st out of 22 applicants").
   d. If Jainam graduated >10 years ago, no school/university awards (irrelevant — N/A for Jainam currently but future-proofing).
   e. NEVER include weak filler like "employee of the week".
   (per `resume_guide.md` §5.4.4 DO/DON'T)
6. **Skills / Tools**: see [`skills-section-design.md`](./skills-section-design.md) for full rules. Order categories by JD priority. Drop categories irrelevant to the JD.
7. **Interests** (if no Awards & Leadership content): DO list distinctive interests that signal something (e.g., a Kaggle competition rank, an open-source maintainership, a competitive activity). DON'T include "watching Netflix", "hanging out with friends", or generic skills like "Google Docs" / "MS Word". (per `resume_guide.md` §5.4.5 DON'T list)
8. Tailor order per JD when warranted: a research-heavy JD might surface Education (esp. publications) higher; an applied/production JD keeps Work experience at position 2. Never reorder without a specific JD signal. (per `resume_guide.md` §5.3 "You may want to tweak the order")
9. **McDonald reference order** (when not using Jainam early-career override): Contact → Summary (if approved) → Work → Education → Projects → Skills. Readers expect roughly this flow — don't make them hunt. (per `swe_resume.md` "The Basics")
10. **Career-pivot override**: if applying to AI/LLM roles without paid AI work, move Projects **above** Work experience. (per `swe_resume.md` tailoring + [`projects-section.md`](./projects-section.md) §Rules-4)
11. **GitHub in contact**: only if repos are deployed + well-documented; unimpressive GitHub omits the link. (per `swe_resume.md` Contact + GitHub)
12. **US citizenship** (optional): if applying to US roles and citizenship isn't obvious from education/employers, one short note in contact block. (per `swe_resume.md` Contact)
13. **Gap / layoff presentation**: (a) drop month granularity on roles to hide intra-year gaps; (b) for recent startup failures, one-line context under the stint; (c) do NOT fabricate dates. Delaying end-date on current role is mentioned in source but **do not recommend** in agent rules — truthfulness constraint wins. (per `swe_resume.md` "Handling sticky situations" — partial absorb; date honesty per schema HC#3)
14. **Optional job title in header** (below name): e.g. "Data Scientist" or "ML Engineer" — only when it matches the JD target and doesn't misstate seniority. Omit if redundant with Experience. (per `resume_guide2.md` §Header)
15. **Experience entries**: label **internships** vs **full-time** explicitly in `\resumeSubheading` role line; reverse chronological; **no sub-bullets** — one flat `\resumeItem` list per role. (per `resume_guide2.md` §Experience/Projects)
16. **Paid work only** in Experience; academic **research** roles OK. Unpaid projects belong in Projects, not Experience. (per `resume_guide2.md` §Experience/Projects)
17. **No experience path**: order **Education → Projects → Work experience** (if any internships) — corroborates recent-grad override. (per `resume_guide2.md` §Education)
18. **Activities / Extracurricular**: optional; include only for differentiated signal (curated blog, YouTube, major OSS); **first section to drop** when one page overflows. (per `resume_guide2.md` §Activities/Extracurricular)
19. **Education**: list GPA only if competitive; hackathons/projects/awards OK; **do not** list all course modules; skip generic **course certificates** unless AWS practitioner-tier or spare space. (per `resume_guide2.md` §Education)
20. **Tailor every section** to the JD when time allows — not only Skills and Experience. (per `resume_guide2.md` §General Principles)

## Synthesis

The default order — Personal → Experience → Education → Skills → Awards/Interests — is what `resume_guide.md` §5.3 ships with and what Jake's-Resume template (the schema's chosen LaTeX template) implements out of the box. The Schema's "Section order" line ("Education → Experience → Projects → Technical Skills") in `.cursor/rules/resume-builder.mdc` reflects Jake's-Resume default, which puts Education first — that's actually closer to the "recent grad" override here, because Jake's audience is largely students.

For Jainam, the practical resolution: since he's early-career, Education-first (Jake's-Resume default) is correct. Once he's 3+ years into industry, swap to Experience-first.

The Projects section deserves a callout: `resume_guide.md` §5.3 doesn't list Projects as a default section, but Jake's-Resume includes it and the schema treats it as a "tailoring lever — reorder and rewrite project bullets to match JD". For Jainam's current master, Projects is essential to demonstrating end-to-end ML work (see [`../roles/ml-engineer.md`](../roles/ml-engineer.md) §2.6). Slot Projects between Experience and Skills.

So the effective Jainam-current section order is:

1. Personal information (untitled)
2. Education
3. Work experience
4. Projects
5. Technical Skills
6. Awards & Leadership (only if real content)

The "Interests" section is omitted by default — it's a length-burner with low ROI for technical roles. Promote to a section only if Jainam has a genuinely differentiating interest (Kaggle, OSS, etc.) AND there's space.

Adjacent concepts:
- [`one-page-discipline.md`](./one-page-discipline.md) — Activities/Extracurricular is the first optional section to cut; coursework/generic awards follow in the same overflow step (per guide2 + Rule 18).
- [`skills-section-design.md`](./skills-section-design.md) — how to render section 5.
- [`summary-headline.md`](./summary-headline.md) — the open question of whether to add a "shiny bits" summary at the very top.

## Examples

**Personal info block (Jake's-Resume, with Tip #4 location disclosure):**

```latex
\begin{center}
    \textbf{\Huge \scshape Jainam Rajput} \\ \vspace{1pt}
    \small (XXX) XXX-XXXX $|$ \href{mailto:jainam@...}{\underline{jainam@...}} $|$
    \href{https://linkedin.com/in/...}{\underline{LinkedIn}} $|$
    \href{https://github.com/...}{\underline{GitHub}} $|$
    Boston, MA $|$ Open to Remote / Relocation
\end{center}
```

**What NOT to do:**
- ❌ A "Personal Information" heading above the name.
- ❌ A photo top-right.
- ❌ "Email: jainam@..., Phone: (XXX) XXX-XXXX, LinkedIn: ..." with field labels.

## Disagreements

The source's §5.3 list (Personal → Experience → Education → Skills → Interests) vs. Jake's-Resume default (Education → Experience → Projects → Skills) — **resolved as**: Jake's-Resume order for Jainam given his early-career stage and the schema's mandated template choice.

**`swe_resume.md` vs schema on two-column**: McDonald Part 3 suggests two-column sidebar (contact/skills/education). Schema + [`ats-rules.md`](./ats-rules.md) forbid two-column for `.tex`. **Resolved**: single column only.

**`swe_resume.md` vs `summary-headline.md`**: McDonald puts Summary second in his reference order; Jainam default omits Summary. See [`summary-headline.md`](./summary-headline.md) Disagreements.

## Citations

- (per `resume_guide.md` §5.3 "Choose your sections")
- (per `resume_guide.md` §5.4.1 "Personal information section")
- (per `resume_guide.md` §5.4.3 "Education section")
- (per `resume_guide.md` §5.4.4 "Awards and Leadership section")
- (per `resume_guide.md` §5.4.5 "Additional Skills & Interests section")
- (per `resume_guide.md` §1 Tip #4 on location/remote disclosure)
- (per `.cursor/rules/resume-builder.mdc` "Jake's-Resume Conventions to Use" — section-order line)
- (per `swe_resume.md` "The Basics" — McDonald section order with Summary)
- (per `swe_resume.md` tailoring — reorder sections for pivots)
- (per `swe_resume.md` Contact, GitHub, gap handling)
- (per `resume_guide2.md` §Header — optional job title, working links)
- (per `resume_guide2.md` §Experience/Projects — internship labels, no sub-bullets, paid vs research)
- (per `resume_guide2.md` §Education — GPA, certs, module list, no-experience order)
- (per `resume_guide2.md` §Activities/Extracurricular — optional, first cut)
- (per `resume_guide2.md` §General Principles — tailor all sections)
