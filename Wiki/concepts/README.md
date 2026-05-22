# Concepts

Cross-source synthesis pages. Each page covers ONE concept and draws from multiple raw sources.

This is the heart of the wiki — where redundant claims get deduped, contradictions get resolved, and actionable rules get crystallized.

## Filename convention

Lowercase, hyphenated, descriptive. Examples:
`xyz-bullet-format.md` · `action-verbs.md` · `ats-rules.md` · `keyword-mirroring.md`

## Required structure of each concept page

```markdown
---
type: concept
sources: [resume_guide.md, swe_resume.md, ...]   # raw files this synthesizes
last_updated: YYYY-MM-DD
status: stable | draft | needs-review
---

# <Concept Title>

## Rules for the tailoring agent
1. <Imperative rule>. (per <source.md> §<section>)
2. <Imperative rule>. (per <source.md> §<section>)
...

These are the actionable output. Keep them numbered, imperative, and cited.
They feed into `rules-extracted.md`.

## Synthesis
Readable prose explaining the concept, the "why" behind the rules, and how it interacts with other concepts. Link to other concept pages with `[xyz-bullet-format](./xyz-bullet-format.md)`.

## Examples
Concrete BEFORE → AFTER examples illustrating the rules. Use markdown blockquotes or fenced blocks.

## Disagreements
Explicit list of where sources contradict each other on this concept.

- `resume_guide.md` says X. `swe_resume.md` says Y. **Resolved as**: X, because ... (or "both, conditional on ...").

## Citations
- (per `resume_guide.md` §1.5 "Cut out all waffle")
- (per `swe_resume.md` "Writing Bullets That Get Read")
```

## Guidance on splitting vs merging concepts

- One concept = one page. If a page grows past ~150 lines, consider splitting.
- If two concept pages constantly cross-reference each other and have no independent rules, merge them.
- "Common mistakes" is its own concept page, not a section inside every other concept page.
