# Roles

Role-specific tailoring playbooks. One page per target role.

A role page is what the agent loads at step 0 of the JD workflow when the JD matches a known role. It encodes the role's keyword bank, bullet-promotion strategy, common pitfalls, and section priorities.

## Filename convention

Lowercase, hyphenated, role-name-aligned. Examples:
`data-scientist.md` · `ml-engineer.md` · `genai-llm-engineer.md` · `data-analyst.md` (planned: `data-engineer.md`, `applied-ai-research.md`)

## Required structure of each role page

```markdown
---
type: role
sources: [resume_guide.md, resume_guide4.md, swe_resume.md, ...]
last_updated: YYYY-MM-DD
status: stable | draft | needs-review
aliases: [Data Scientist, DS, Applied Data Scientist]   # JD title variants that match this role
---

# <Role Name> — Tailoring Playbook

## Keyword bank
Exact-casing keywords for this role, grouped. Synthesized from `Reference_Materials/`.

- **Languages**: Python, SQL, R, ...
- **ML/DL**: PyTorch, TensorFlow, Transformers, ...
- **MLOps/Cloud**: MLflow, Airflow, SageMaker, Vertex AI, Databricks, ...
- **Statistics & methods**: A/B testing, causal inference, ...
- **Domain buzzwords**: RAG, fine-tuning, vector DB, ...

Only include keywords that Jainam's `master.tex` can credibly support.
Mark unsupported-but-common keywords as **GAP** so they surface during tailoring.

## Bullet promotion rules
Which master bullets to surface for this role, in priority order. Which to demote or drop.

1. Always surface: <bullet identifier>
2. Surface if JD emphasizes <signal>: <bullet identifier>
3. Drop unless space permits: <bullet identifier>

## Section priorities
Which sections to emphasize, de-emphasize, or reorder for this role.

- Education: keep coursework? drop?
- Projects: surface which 2? hide which?
- Skills order: <category order specific to this role>

## Common mistakes to avoid
Role-specific anti-patterns. (Generic mistakes live in `../concepts/common-mistakes.md`.)

## Rules for the tailoring agent
1. <Imperative rule specific to this role>. (per <source.md> §...)
2. ...

## Citations
- (per `<source>.md` §...)
```

## When to create a new role page vs. extend an existing one

- Create new if the JD title has materially different keyword bank or bullet promotion rules (e.g., "Data Scientist" vs "Data Engineer" → separate pages).
- Extend existing via `aliases:` if it's just a naming variant ("Applied Scientist" → alias of `ml-engineer.md` or its own page, depending on signal mix).
- When in doubt, surface to Jainam during the next tailor pass and ask.
