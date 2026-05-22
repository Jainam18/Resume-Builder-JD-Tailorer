---
type: concept
sources: [resume_guide.md, resume_guide3.md, Resume Power Packed Resource.xlsx, resume_guide2.md]
last_updated: 2026-05-22
status: stable
---

# Quantification & Metrics

How and when to attach numbers to claims.

## Rules for the tailoring agent

1. Every bullet that describes an outcome MUST include a quantified metric where one exists. This is the Y in the XYZ formula. (per `resume_guide.md` §1 Tip #6 "Numbers tell a better story" AND §5.4.2 DO list)
2. Prefer business/user-facing metrics over engineering vanity metrics when both are available. Order of preference: **financial impact (revenue, cost, ROI, campaign lift $)** > user behavior change (CTR, retention, conversion) > efficiency gain (latency, throughput, training time) > model quality (F1, AUC, BLEU). When Jainam has a dollar or ROI figure, surface it — companies weight financial benefit over model family. (per `resume_guide.md` §1 Tip #6; `resume_guide2.md` §Experience/Projects — "profit is profit")
3. Anchor metrics with units AND context: not "improved by 30%" but "improved by 30% across 12M-row dataset" or "improved by 30% in a 6-week A/B test". A naked percentage is unverifiable noise. (derived from Tip #6 + §5.4.2 — implied by all examples in source)
4. If a metric is unknown, ASK Jainam before writing. Never invent. Never round wildly. If only a rough order is known, write the order ("~10×", "200K+", "double-digit %") rather than a fake precise number. (per `.cursor/rules/resume-builder.mdc` Hard Constraint #3 — schema-level; reinforces but goes beyond `resume_guide.md`)
5. Don't go so overboard with numbers that the bullet reads like a math problem. Still must be easy to read. A bullet with 4+ numbers is usually two bullets in disguise. (per `resume_guide.md` §5.4.2 DON'T list: "Go so overboard with numbers that it looks like a math problem. It still needs to be easy to read")
6. For Awards & Leadership entries, put awards in context with a denominator: "1st out of 22 applicants", not just "1st place". (per `resume_guide.md` §5.4.4 DO list: "Put awards in context. E.g. '1st out of 22 applicants'")
7. Use **xlsx Sheet 4 (Impact Examples)** as a **Y-slot pattern library** when Jainam's metric exists but phrasing is weak — common axes in sheet: % improvement, before→after (ms, hours, F1, uptime %, deployment minutes, pipeline success rate). Paraphrase structure only; never copy sheet numbers. (per `Resume Power Packed Resource.xlsx` Sheet 4; `power-packed-sheets.md`)

## Synthesis

Quantification is the difference between a claim ("improved accuracy") and a fact ("lifted F1 from 0.79 to 0.86 on a 200K-example test set"). The source calls it out so repeatedly (Tip #6, §5.4.2 DO list, §5.4.4, §6 checklist) that it's the single most reinforced rule in the entire guide.

Rishabh's framing in §1 Tip #6 is the right hierarchy: numbers exist to "clearly demonstrate the value you've added to the organization". A 30% latency reduction is interesting only if it connects to user experience or cost — otherwise it's an internal optimization the recruiter has no way to weigh.

The counter-rule in §5.4.2 ("don't look like a math problem") is a real constraint, not a hedge. A bullet like *"Cut p95 from 240ms to 80ms (-66%) on a 12M-DAU service handling 4.2B requests/day, saving $84K/yr in compute"* technically has 5 numbers and is hard to skim. Break it: one bullet on the latency win, one bullet on the cost savings — or merge two of the numbers into one anchored metric.

The Awards rule (§5.4.4) generalizes: any superlative needs a denominator. "Top 5%" only matters if you say "Top 5% of 1,200 entrants". "1st place" only matters if you say "1st out of 22 applicants".

`resume_guide3.md` corroborates from a different angle: across all 5 of its role-specific audit checklists (§4 PM, §5 Engineer, §7 Ops, §8 Generalist), "Is there a measurable or observable outcome?" appears as one of the 5 must-hit criteria. Specifically for AI/GenAI bullets, Nate names common measurable axes: accuracy/F1, hallucination rate reduction, latency, hours saved per week, % manual work reduced, users reached, adoption count. (Examples from §5: *"reduced hallucinations by 40%"*, *"improved match rate from 68% to 89%"*, *"reduced manual documentation by 60%"*; from §7: *"cut compliance review time by 80%"*, *"saved 2 hours/week"*.) The Disconnected Win category in [`common-mistakes.md`](./common-mistakes.md) (`resume_guide3.md` §2 Cat 8) is the inverse: outcome quantified, but the AI's role in producing it murky — both halves must be present.

Adjacent concepts:
- [`xyz-bullet-format.md`](./xyz-bullet-format.md) — quantification IS the Y slot.
- [`action-verbs.md`](./action-verbs.md) — the verb sets up what gets measured (e.g., "Reduced... by 30%").
- [`ai-bullet-criteria.md`](./ai-bullet-criteria.md) — measurable outcome is Criterion 4 of the 5-point AI-bullet audit.
- [`common-mistakes.md`](./common-mistakes.md) — Cat 8 (Disconnected Win) is the failure mode where the metric is present but disconnected from what the AI actually did.

## Examples

**Tiers of quantification (worst → best):**

> Tier 0 (no number): Improved model accuracy.
>
> Tier 1 (number, no context): Improved accuracy by 12%.
>
> Tier 2 (number + scope): Improved accuracy by 12% on a 200K-example test set.
>
> Tier 3 (number + scope + business hook): Improved accuracy by 12% on a 200K-example test set, which translated to a 4% lift in downstream conversion (4-week online holdout).

Tier 3 is what every Experience bullet should aim for. Tier 2 is acceptable when the business hook is unknown. Tier 1 is the minimum bar. Tier 0 is forbidden unless the bullet is structural ("Mentored 3 junior engineers" — where the "3" is already the metric).

**Overboard (broken):**

> WRONG: Cut p95 from 240ms to 80ms (-66%) on a 12M-DAU service handling 4.2B requests/day, saving $84K/yr in compute via a 3-replica deployment across 2 regions with autoscaling tuned to 12-1200 pods.
>
> RIGHT: Cut p95 from 240ms to 80ms (-66%) on a 12M-DAU recommendation service, saving $84K/yr in compute.

## Disagreements

None on metric hierarchy. Three-source corroboration — `resume_guide.md`, `resume_guide3.md`, and xlsx Impact Examples (structural Y-slot templates). Status remains `stable`.

## Citations

- (per `resume_guide.md` §1 Tip #6 "Numbers tell a better story" — Rishabh quote on cost savings/revenue/efficiency)
- (per `resume_guide.md` §5.4.2 "Work experience section" — DO/DON'T lists)
- (per `resume_guide.md` §5.4.4 "Awards and Leadership section" — denominator rule)
- (per `resume_guide.md` §6 checklist: "Have you quantified the impact of your actions?")
- (per `resume_guide3.md` §4 PM checklist #4, §5 Engineer checklist #4, §7 Ops checklist #3, §8 Generalist checklist #4 — all four roles repeat "measurable or observable outcome" as a must-hit criterion)
- (per `resume_guide3.md` §5 Engineer "Strong Bullets" — AI-specific metric vocabulary: hallucination rate, eval accuracy, hours saved, % manual work reduced)
- (per `Resume Power Packed Resource.xlsx` Sheet 4 — Impact Examples, Y-axis metric patterns)
- (per `power-packed-sheets.md` — DS/ML impact context inventory)
- (per `resume_guide2.md` §Experience/Projects — numbers/figures always; financial impact ideal; link ML step to business outcome)
