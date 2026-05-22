---
type: concept
sources: [techinterviewhandbookguide.md]
last_updated: 2026-05-22
status: draft
---

# Resume Validation Tools — Pre-Ship Checks

How to verify a tailored PDF is ATS-readable before submitting, beyond visual proofreading.

## Rules for the tailoring agent

1. **Plain-text paste test (mandatory)** on every final PDF before ship: copy all resume text → paste into a plain text editor. Fix if any of: (a) sections missing vs PDF, (b) characters garbled or replaced with symbols, (c) section order scrambled vs intended layout. (per `techinterviewhandbookguide.md` §Tools "The plain text file test")
2. For **LaTeX / Jake's-Resume** output, the plain-text test is the functional equivalent of TIH's "highlightable Word text" requirement — pair with existing `\input{glyphtounicode}` + `\pdfgentounicode=1` in preamble. (per `techinterviewhandbookguide.md` §Only use Microsoft Word or Google Docs — adapted in [`ats-rules.md`](./ats-rules.md) Disagreements)
3. **Google Docs upload test** remains valid as a second parse check when plain-text results look suspicious. (per `swe_resume.md`; corroborated by TIH plain-text emphasis)
4. **Optional external scanners** (Resume Worded, AI Resume Judge, Targeted Resume, Resume Shortlister): use for JD-match hints and formatting flags only — never auto-apply keyword suggestions that aren't evidence-backed in master. (per `techinterviewhandbookguide.md` §Tools #1–2)
5. Tool scores do **not** override wiki truthfulness or anti-stuffing rules — a high ATS score with invented keywords is a fail. (per `techinterviewhandbookguide.md` §Keyword optimization + [`keyword-mirroring.md`](./keyword-mirroring.md))
6. After any post-validation edit, re-run plain-text test before sending. (derived from [`one-page-discipline.md`](./one-page-discipline.md) re-proofread rule)

## Synthesis

`resume_guide.md` and `swe_resume.md` already require PDF compile + Mac/PC open + Google Docs sanity check. Tech Interview Handbook adds a **zero-cost, offline-first** gate: paste into plain text. This catches LaTeX-specific failures (missing glyphs, broken hyperref labels leaking into text, section commands not mapping to readable headers) that a visual PDF review misses.

External tools are noisy and vendor-specific; treat them as **signal generators** for the tailoring diff ("Gaps to discuss", "consider promoting bullet X"), not as authoritative rewrites.

## Examples

**Plain-text fail (fix before apply):**

```
Jainam Rajput
linkedin.com/in/...   github.com/...
EDUCATION
Massachusetts Institute of Technology  ï¿½ 2025   # garbled dash → fix encoding / glyphtounicode
```

**Plain-text pass (structure preserved):**

```
Jainam Rajput
(555) 555-5555 | jainam@email.com | LinkedIn | GitHub | Boston, MA
EDUCATION
MS Data Science, MIT, 2025
EXPERIENCE
Deloitte | Data Scientist | 2024 - Present
Built XGBoost churn model on 12M rows...
```

## Disagreements

**Word/Docs-only creation** vs LaTeX pipeline: TIH assumes Word/Google Docs; Jainam uses `pdflatex` + Jake's template. **Resolved**: keep LaTeX; mandate plain-text + glyph preamble; never switch to Canva/Photoshop builders per TIH don'ts.

## Citations

- (per `techinterviewhandbookguide.md` §Tools — Resume Worded, AI Resume Judge, Targeted Resume, Resume Shortlister)
- (per `techinterviewhandbookguide.md` §The plain text file test)
- (per `techinterviewhandbookguide.md` §Only use Microsoft Word or Google Docs — highlightable text requirement)
