---
type: concept
sources: [resume_guide.md, resume_guide3.md, swe_resume.md, techinterviewhandbookguide.md, resume_guide2.md]
last_updated: 2026-05-22
status: stable
---

# ATS Rules

How to keep the resume parseable by Applicant Tracking Systems (ATS) without sacrificing visual quality.

## Rules for the tailoring agent

1. NO design features: no images, no icons, no photos, no colored backgrounds, no shaded boxes, no graphical separators. Pictures and column layouts can prevent the ATS from correctly scanning the resume. (per `resume_guide.md` §1 Tip #3, Candace quote: "Design features like pictures, columns, photos, etc. can prevent ATS from correctly scanning your resume")
2. NO multi-column body layouts. Single column only. (per `resume_guide.md` §1 Tip #3, §5.2; reinforced by `.cursor/rules/resume-builder.mdc` Hard Constraint #2)
3. NO photo of the candidate. Beyond ATS issues, it violates anti-discrimination employment law in most jurisdictions. (per `resume_guide.md` §1 Tip #3 AND §5.2 — stated twice in the source)
4. NO content in PDF headers or footers — ATS often skips those zones entirely. (per `.cursor/rules/resume-builder.mdc` Hard Constraint #2 — schema-level; `resume_guide.md` is silent but compatible)
5. Compile to PDF, not Word, unless the JD explicitly asks for `.doc`/`.docx`. Verify the PDF opens correctly on BOTH Mac and PC before sending. (per `resume_guide.md` §5.5: "save your resume as a PDF file unless the job description says otherwise, and checking it opens properly on a Mac or PC")
6. The Skills section is the primary ATS keyword carrier — populate it with exact-cased tools and tech the JD names AND that Jainam can credibly support. (per `resume_guide.md` §1 Tip #7, Candace quote: "A 'Skills' section can help recruiters quickly see if you fit their requirements, and is also a great way to get keywords into your resume")
7. Mention tech stack in detail inside bullets (not just in the Skills section). Detailed stack lists in Experience/Projects pass automated screens AND signal depth to humans. (per `resume_guide.md` §2.6 Yu-Sheng quote: "Try your best to mention the relevant tech stack in detail. This doesn't just showcase your technical depth but also increases the chance of passing automated resume screens")
8. Use **standard section titles** ("Experience", "Education", "Skills") — creative titles like "My Journey" instead of "Professional Experience" risk parse failure. (per `swe_resume.md` "Machines (ATS)")
9. Avoid ATS-hostile elements beyond images/columns: **tables, text boxes, icons** in body content break text extraction. (per `swe_resume.md` "Machines (ATS)")
10. Modern ATS uses **semantic matching** — accomplishments must be substantively relevant to the role, not keyword-stuffed. Mirroring JD language truthfully still matters; stuffing does not. (per `swe_resume.md` "Machines (ATS)")
11. **Sanity-check parseability**: upload PDF to Google Docs (or equivalent) — if formatting breaks, ATS may misread too. (per `swe_resume.md` Part 3 "Formatting for Both Machines and Humans")
12. **NEVER use ATS tricks**: white-text keyword stuffing, hidden text, or similar — recruiters and ATS engineers flag and reject these. (per `swe_resume.md` Part 4 "ATS tricks")
13. **Two-column body layouts are forbidden** for all Jake's-Resume `.tex` output despite McDonald suggesting them for space — ATS parse risk + schema Hard Constraint #2 win. (per `swe_resume.md` internal tension; resolved in Disagreements)
14. **Font safety**: use only ATS-safe, standard typefaces. TIH whitelist for Word workflows: **Arial, Calibri, Garamond**. For LaTeX/Jake's output: default **Computer Modern / Latin Modern** via `pdflatex` — do **not** add `fontspec`, system fonts, or decorative typefaces; exotic fonts can map glyphs to unreadable special characters. (per `techinterviewhandbookguide.md` §Only use standard fonts)
15. **Minimum 10pt body text** — never ship below 10pt to squeeze content; sub-10pt fails human skim after ATS. (per `techinterviewhandbookguide.md` §Only use standard fonts; reinforced by `.cursor/rules/resume-builder.mdc` HC#1)
16. **Never build or export from** Photoshop, graphic-design tools, or flashy online resume builders — text is not reliably extractable. Jainam pipeline stays LaTeX → PDF only. (per `techinterviewhandbookguide.md` §Only use Microsoft Word or Google Docs — Don'ts)
17. **No symbols or icons in section titles** (e.g. decorative bullets/emojis in `\section{}` text). Plain words only: `Experience`, `Education`, `Skills`, `Projects`. (per `techinterviewhandbookguide.md` §Add sections with standard headings — caution callout)
18. **Highlightable text requirement**: ATS needs selectable/copyable body text. Word/Docs achieve this natively; LaTeX achieves it via `pdflatex` PDF + `\input{glyphtounicode}` + `\pdfgentounicode=1` + mandatory **plain-text paste test** (see [`resume-validation-tools.md`](./resume-validation-tools.md)). (per `techinterviewhandbookguide.md` §Only use Microsoft Word or Google Docs)
19. **No content in document header/footer zones** — contact and sections live in body. Prefer **0.5in** margins on all sides for space (schema allows down to 0.4in only after content cuts). TIH explicitly says reduce margins instead of Word header/footer. (per `techinterviewhandbookguide.md` §Only use Microsoft Word or Google Docs — Do's; compatible with Jake's `geometry` defaults)
20. **Application channel (dual delivery)**: Default artifact remains **Jake's LaTeX → PDF** with `glyphtounicode` + plain-text paste test. For **blind ATS portals** (LinkedIn Quick Apply, Indeed job forms, other flows where a human may never open the attachment), also prepare content in an **ATS-safer plain export** — e.g. paste into Google Docs / Word using standard fonts (Arial, Calibri, Georgia, Times New Roman) — same facts, no new layout tricks. Do **not** abandon LaTeX as the primary pipeline because guide2 warns about LaTeX ATS risk. (per `resume_guide2.md` §The Resume at a glance)
21. **LaTeX ATS caveat**: Some ATS parsers struggle with LaTeX-generated PDFs even with `glyphtounicode`. Treat paste-test failure or garbled extraction as a signal to use the plain export for that application channel — not as a mandate to switch master to Google Docs. (per `resume_guide2.md` §The Resume at a glance; Academia.SE link in source)

## Synthesis

ATS systems are dumb in predictable ways: they parse text top-to-bottom, single-column, and treat anything in a header/footer/image as invisible. Every "creative" formatting choice is a coin flip on whether your resume even reaches a human. The source is unambiguous: keep it boring.

The trade-off the source flags (`resume_guide.md` §5.2) is that "some people add a second objective: to demonstrate strong design skills." It immediately answers itself: "However, some recruiters might even be put off by a 'creative' or unique design and, in a worst-case scenario, it could prevent your resume from being properly processed." For Jainam (DS/ML target, not product design), the answer is unambiguously: don't.

This concept locks in a specific LaTeX choice: stay on Jake Gutierrez's "Jake's Resume" template (single column, `pdflatex`-compatible, `\input{glyphtounicode}` + `\pdfgentounicode=1` in the preamble). Those preamble lines are *the* ATS-parseability switch for LaTeX PDFs — without them, Unicode glyphs may not map back to text characters and the ATS sees gibberish.

**ATS is not the only automated filter.** `resume_guide3.md` §9 surfaces a second filter increasingly run on resumes in 2025+: **AI-detection tools** like GPTZero, which flag resumes that look LLM-written. ATS-passable but AI-flagged resumes still get silently dropped. The countermeasures (verb variety, sentence-rhythm variation, tactile-verb preference) live in their own concept page because they target *writing style* rather than *document structure*. See [`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md) for the full mechanics. The rule order is: ATS-safe (this page) → XYZ-structured ([`xyz-bullet-format.md`](./xyz-bullet-format.md)) → human-voiced ([`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md)).

`techinterviewhandbookguide.md` is the strongest **font + extractability** corroborator: it explains *why* glyph mapping fails (non-standard fonts → special characters) and mandates the **plain-text paste test** as the cheapest validation gate. Jainam's LaTeX path is explicitly allowed when paired with `glyphtounicode` and that test — not a mandate to switch to Word.

Adjacent concepts:
- [`keyword-mirroring.md`](./keyword-mirroring.md) — what to put in the Skills section that the ATS will index.
- [`skills-section-design.md`](./skills-section-design.md) — how to render the Skills section so it stays ATS-safe.
- [`one-page-discipline.md`](./one-page-discipline.md) — PDF compile + Mac/PC check belong to the same "final pass".
- [`resume-validation-tools.md`](./resume-validation-tools.md) — plain-text paste test + optional external ATS scanners.
- [`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md) — the *second* automated filter (AI detection) that runs after ATS. Different problem, different fix.

## Examples

**ATS-safe Skills line (LaTeX, Jake's-Resume style):**

```latex
\begin{itemize}[leftmargin=0.15in, label={}]
  \small{\item{
    \textbf{Languages}{: Python, SQL, R} \\
    \textbf{ML/DL}{: PyTorch, TensorFlow, Transformers, HuggingFace} \\
    \textbf{MLOps/Cloud}{: MLflow, Airflow, Docker, AWS SageMaker} \\
    \textbf{Tools}{: Git, Spark, Snowflake}
  }}
\end{itemize}
```

Single column, plain text, exact casing preserved. ATS-parseable.

**ATS-hostile patterns to NEVER ship:**
- A two-column layout where Skills/Education sit in a sidebar.
- Skill icons (e.g., language logos) instead of text labels.
- Contact info inside `\fancyhdr` page header.
- A "skills bar chart" showing proficiency 1–5.

## Disagreements

**Within `swe_resume.md`**: Part 1 ATS section warns against multi-column/tables; Part 3 suggests two-column sidebar for space. **Resolved for Jainam pipeline**: single column only (Rules 2, 13).

**Across sources**: `swe_resume.md` adds semantic-matching, standard section titles, Google Docs parse test, and explicit anti-trick rule — all compatible with `resume_guide.md` Tip #3. No contradiction with `resume_guide3.md` AI-detection gate.

**`techinterviewhandbookguide.md` vs LaTeX pipeline**: Source says create in Word/Google Docs only. **Resolved for Jainam**: keep Jake's-Resume + `pdflatex`; satisfy "highlightable text" via `glyphtounicode` + plain-text paste test ([`resume-validation-tools.md`](./resume-validation-tools.md)). Still forbid Photoshop/Canva-style builders.

**Intentionally not ingested from TIH** (user decision): professional summary block and TIH section-order table — no changes to [`summary-headline.md`](./summary-headline.md) or [`section-order.md`](./section-order.md).

Five-source corroboration on core ATS mechanics + font/extractability rules. `resume_guide2.md` adds **channel-specific delivery** (LaTeX PDF vs plain Doc) without contradicting TIH/LaTeX highlightable-text path.

## Citations

- (per `resume_guide.md` §1 Tip #3 "Avoid using design features")
- (per `resume_guide.md` §5.2 "Choose a design")
- (per `resume_guide.md` §5.5 "Proofreading and feedback")
- (per `resume_guide.md` §1 Tip #7 "Use a skills section to include keywords for your role")
- (per `resume_guide.md` §2.6 Yu-Sheng on tech-stack detail passing screens)
- (per `resume_guide3.md` §9 — introduces the AI-detection filter as a second automated gate that runs after ATS; full mechanics in `sounding-human-anti-ai-detection.md`)
- (per `swe_resume.md` "Machines (ATS)" — parse elements, semantic matching, standard titles)
- (per `swe_resume.md` Part 3 — Google Docs upload test, simple PDF)
- (per `swe_resume.md` Part 4 — forbid ATS white-text tricks)
- (per `techinterviewhandbookguide.md` §Only use standard fonts — Arial/Calibri/Garamond, 10pt minimum, exotic font glyph risk)
- (per `techinterviewhandbookguide.md` §Only use Microsoft Word or Google Docs — highlightable text, PDF submit, 0.5in margins, no header/footer, no graphic builders)
- (per `techinterviewhandbookguide.md` §Add sections with standard headings — no symbols in headers)
- (per `resume_guide2.md` §The Resume at a glance — LaTeX PDF vs Google Doc by application channel; ATS parse risk for LaTeX)
- (per `resume_guide2.md` §General Principles — no graphics/icons, simple formatting, standard Doc fonts when using plain export)
