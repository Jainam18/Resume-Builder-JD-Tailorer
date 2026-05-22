---
type: concept
sources: [swe_resume.md, resume_guide2.md]
last_updated: 2026-05-22
status: draft
---

# Projects Section — When, How Much, GitHub Bar

How to use the Projects section as a tailoring lever without wasting one-page vertical space.

## Rules for the tailoring agent

1. **Default for experienced candidates with strong paid ML work**: Projects are secondary — prioritize paid Experience bullets; cap Projects at 1–2 strongest JD-relevant entries. (per `swe_resume.md` "Projects & Proof of Work" — "marginal" outside two exceptions)
2. **Promote Projects when either exception applies**: (a) new grad / little paid experience — projects are the main proof of work; (b) career pivot into a new technical area (e.g. AI/LLM) where paid work lacks the target domain. (per `swe_resume.md` same section)
3. **For Jainam (early-career DS/ML)**: Projects section stays **essential** on the master and most tailored variants — do NOT demote to marginal unless Jainam has 2+ years of strong post-grad ML roles that fully subsume project signal. (Derived from exception (a) + `.cursor/rules/resume-builder.mdc` Projects-as-lever)
4. **Career-pivot / GenAI JD**: Reorder so Projects appear **above** Work experience if paid work lacks AI evidence and a strong LLM project exists in master. Flag as structural change in `diff_first`. (per `swe_resume.md` "Reorder the sections" — "leaving those projects at the bottom is a sure way to get ignored")
5. **GitHub link in contact block**: Include ONLY if profile has deployed, well-documented repos (README, tests) — not just green contribution squares. Otherwise omit GitHub from contact line. (per `swe_resume.md` GitHub paragraph)
6. **Side-project bullets**: Skip generic descriptions ("AI-powered todo app in React Native"). Write personality + specificity that shows real initiative and domain fit. (per `swe_resume.md` side projects example)
7. **Technical writing**: If included, make the 2–3 best pieces easy to find — don't bury a blog URL without curation. (per `swe_resume.md` "Technical blogs or writing")
8. When one page overflows, drop the **least JD-relevant project** before dropping Experience bullets (schema cut order step 4 — compatible with McDonald's "prioritize paid work"). (per `swe_resume.md` paid-work priority + `.cursor/rules/resume-builder.mdc` One-Page Discipline)
9. **No paid experience**: Projects section replaces Experience as primary proof — use the same **Egor 4-step / XYZ** framing (problem → tech → metric → business value) and order projects by JD relevance. (per `resume_guide2.md` §Experience/Projects, §Education)

## Synthesis

`resume_guide.md` §5.3 doesn't list Projects in its default section list, but the schema mandates Jake's-Resume Projects as a tailoring lever. McDonald's framing resolves the tension: Projects are **not** equal to Experience for most senior SWEs, but they are **load-bearing** for new grads and pivots.

For Jainam today, every DS/ML JD should keep Projects unless:
- The JD is senior/production-heavy AND Jainam's Experience bullets already demonstrate end-to-end ML at scale, AND
- Space requires a cut — then trim to one flagship project, not zero projects.

The GitHub bar is higher than "I have a profile." Pin repos that are deployed somewhere with real READMEs. An empty or tutorial-only GitHub hurts more than no link.

Adjacent concepts:
- [`section-order.md`](./section-order.md) — where Projects sits; pivot reorder rule.
- [`one-page-discipline.md`](./one-page-discipline.md) — project is step 4 in cut order.
- [`xyz-bullet-format.md`](./xyz-bullet-format.md) — project bullets follow same XYZ rules as Experience.
- [`ml-engineer.md`](../roles/ml-engineer.md) — GenAI JD promotion of LLM projects to top.

## Examples

**Strong project bullet (pivot into LLM role):**

> Built RAG pipeline over 8K policy PDFs with LangChain + Pinecone + GPT-4.1, answering 400+ internal Slack queries/week at 82% eval pass-rate; added human-handoff on low-confidence retrieval.

**Weak project bullet (generic — rewrite or drop):**

> AI-powered chatbot using OpenAI API and React.

**When to move Projects above Experience (diff note example):**

> JD: "LLM fine-tuning, RAG, production GenAI" — master has zero LLM in paid roles but strong `LegalQA-RAG` project. Proposed order: Personal → Education → Projects (LegalQA first) → Experience → Skills.

## Disagreements

**McDonald vs Jainam pipeline default**: McDonald says projects are "marginal" for most experienced engineers; Jainam's early-career stage + schema both require Projects. **Resolved**: apply McDonald's marginal rule only when Experience fully covers the JD; otherwise keep Projects prominent.

**McDonald vs `section-order.md`**: McDonald default order lists Projects before Skills but after Education; Jainam effective order keeps Projects after Experience except on pivot JDs. **Resolved**: Experience-first for Jainam default; pivot override explicit in Rule 4.

## Citations

- (per `swe_resume.md` "Projects & Proof of Work" — two exceptions, marginal otherwise, paid-work priority)
- (per `swe_resume.md` GitHub — deployed + documented bar)
- (per `swe_resume.md` side projects — personality over generic)
- (per `swe_resume.md` "Tailoring Your Resume" — reorder sections for AI pivot)
- (per `.cursor/rules/resume-builder.mdc` — Projects as tailoring lever, one-page cut order)
- (per `resume_guide2.md` §Experience/Projects — projects substitute with same technical + business framing when no paid work)
