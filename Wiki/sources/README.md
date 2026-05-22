# Sources

One summary page per raw source in `../../Reference_Materials/`. The agent owns these pages; they're regenerated whenever the underlying source is re-ingested.

## Filename convention

Short human-readable slug, **not** the original filename.

| Raw source | Wiki summary |
|-----------|--------------|
| `resume_guide.md` (FAANG MLE) | `igotanoffer-mle-guide.md` |
| `resume_guide2.md` | `condensed-template.md` |
| `resume_guide3.md` | `ai-resume-mistakes.md` |
| `resume_guide4.md` | `ds-keywords-2026.md` |
| `swe_resume.md` | `swe-resume-as-product.md` |
| `techinterviewhandbookguide.md` | `tih-ats-guide.md` |
| `Resume Power Packed Resource.xlsx` | `power-packed-sheets.md` |
| `ActionVerbsList.pdf` | `action-verbs-pdf.md` |

## Required structure of each source page

```markdown
---
type: source
sources: [<original-filename-in-Reference_Materials>]
last_updated: YYYY-MM-DD
status: stable | draft | needs-review
---

# <Human title> — Source Summary

> **Raw source**: `../../Reference_Materials/<original-filename>`
> **Author / origin**: ...
> **Date published / accessed**: ...

## TL;DR
3–5 bullets, the highest-signal claims from this source.

## Unique contributions
What this source adds that others don't. If it's mostly redundant with another source, say so — and link to the canonical concept page that already covers it.

## Key claims (with section anchors)
- Claim 1 (§<section in raw source>)
- Claim 2 (§...)
...

## Direct quotes worth reusing
Short verbatim quotes that may be repurposed in bullets or summary statements.

## Links into the wiki
- Updated: [`../concepts/xyz-bullet-format.md`](../concepts/xyz-bullet-format.md), [`../concepts/ats-rules.md`](../concepts/ats-rules.md)
- Created: [`../roles/ml-engineer.md`](../roles/ml-engineer.md)
- Touched in index.md: yes
```

## What NOT to put in source pages

- Imperative rules — those live in `concepts/` and `roles/` pages.
- Verbatim copy of the source — summarize and cite, don't duplicate.
- Cross-source synthesis — that's the job of concept pages.
