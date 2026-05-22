---
type: concept
sources: [resume_guide3.md, swe_resume.md]
last_updated: 2026-05-22
status: draft
---

# Sounding Human — Anti-AI-Detection Strategy

A growing share of hiring teams run resumes (and cover letters, and writing samples) through AI-detection tools — most commonly **GPTZero**. Resumes flagged as AI-generated get silently filtered out, often with no email and no recourse. This page codifies what those detectors look for and how to write so Jainam's real work doesn't get mistaken for ChatGPT output.

## Rules for the tailoring agent

1. Treat AI detection as a **second filter** that runs *after* ATS and *before* the recruiter. ATS-clean is necessary but not sufficient; the resume also has to read as human. (per `resume_guide3.md` §9 — "your resume might be flagged as AI-generated, even if you wrote it yourself")
2. Never paste an LLM-drafted bullet directly into the tailored `.tex` file. Every drafted bullet must be rewritten in Jainam's voice — keep the structure, change the cadence and word choice. (per `resume_guide3.md` §9 practical-steps list #1)
3. **Verb avoidance**: Do NOT default to the "safe AI-sounding" verbs `leveraged`, `utilized`, `developed`, `enhanced`, `streamlined`, `optimized`, `executed`, `spearheaded`, `architected`. These are what GPT reaches for when asked to "sound professional"; detectors pattern-match on them. (per `resume_guide3.md` §9: "GPT loves safe verbs: leveraged, utilized, developed, enhanced.")
4. **Verb preference**: Prefer **tactile verbs** that describe a real motion, change, or struggle: `rebuilt`, `debugged`, `restructured`, `scrapped`, `retrained`, `rewrote`, `migrated`, `refactored`, `tore down`, `cut`, `merged`, `swapped`, `instrumented`, `forked`. These score higher on burstiness and lower on perplexity-flagging. (per `resume_guide3.md` §9: "Replace them with tactile ones: rebuilt, debugged, restructured, scrapped, retrained.")
5. **Sentence-rhythm variation (burstiness)**: Do NOT ship a section where every bullet has the same length or the same structure. If 5 bullets all open with the pattern `Verb + tool + outcome`, vary at least 2 of them (different opener, different ordering of clauses, different length). Burstiness — variation in sentence length and rhythm — is what AI lacks and humans do naturally. (per `resume_guide3.md` §9 mechanics + practical-steps list #3)
6. **Perplexity**: Don't make every bullet structurally identical. Repeated patterns like `Built X using Y to achieve Z`, `Built X using Y to achieve Z`, `Built X using Y to achieve Z` lower perplexity (= make the text more predictable to the detector). Vary openers, clause order, and connectors. (per `resume_guide3.md` §9 perplexity definition)
7. **Pre-flight check**: If the user reports a high-stakes application, recommend running the final PDF through GPTZero before submission. If flagged, look at which sections scored lowest on perplexity or burstiness and rewrite those specifically — vary openers, swap safe verbs, change sentence lengths. (per `resume_guide3.md` §9 practical-steps list #2 + diagnostic guidance)
8. **Trust imperfection**: A bullet that reads slightly more colloquial, slightly more specific, slightly less "white-paper smooth" is *safer*, not weaker. Resist the urge to polish away a vivid concrete detail in favor of a clean abstraction. (per `resume_guide3.md` §9 practical-steps list #5: "Trust that a little imperfection builds credibility.")
9. **Do not** sacrifice ATS or [`xyz-bullet-format.md`](./xyz-bullet-format.md) compliance for human-voice. Humans skim verbs and metrics first; detectors gate the resume reaching the human at all. The rule order is: ATS-safe ([`ats-rules.md`](./ats-rules.md)) → XYZ-structured ([`xyz-bullet-format.md`](./xyz-bullet-format.md)) → human-voiced (this page). Treat this page as a final-pass filter, not a structural one.
10. **Never ship AI-written summary blocks** — McDonald flags interchangeable summaries ("results-driven", "passionate", "cross-functional teams") that recruiters spot instantly. Summaries must be human-authored or heavily rewritten from Jainam's specifics. (per `swe_resume.md` "Write a Summary" warning; see [`summary-headline.md`](./summary-headline.md))

## Synthesis

The mechanics in plain terms:

- **Perplexity** = how "surprising" each next word is to a baseline language model. Predictable next words → low perplexity → looks like AI. Surprising next words → high perplexity → looks like a human.
- **Burstiness** = how much the sentence rhythm changes (length, structure, opener variety). Humans burst — short fragment, then a long winding clause, then a punchy verb. AI tends to produce evenly-paced, mid-length, uniformly-structured sentences.

The cruel irony Nate flags (`resume_guide3.md` §9): **the more polished and safe your writing is, the more likely it is to be flagged.** A candidate who tightened their resume "to sound professional" — even with no AI help — can end up looking more AI-generated than someone who left in their natural cadence.

This is the trap I (the agent) am structurally most likely to fall into. My training pushes toward smooth, predictable, mid-length, evenly-paced output. Every rule on this page is a counterweight against that default.

There's a second-order risk in the **verb collapse**: if a tailoring pass mechanically swaps every weak verb for the same set of "strong" alternatives (`Built`, `Designed`, `Shipped`, `Optimized`), the page becomes uniform — high burstiness loss, low perplexity. The [`action-verbs.md`](./action-verbs.md) §Rule-4 "each verb at most once per page" rule and the tactile-verb preference here are co-defensive.

The "tactile verb" lens also produces better content downstream. "Optimized" is decision-free — you can write it whether you sped something up by 5% or 500%. "Cut" or "rebuilt" or "scrapped" makes you say what actually changed. Better bullets fall out of the same constraint that helps with detection.

This is also the page that explains why I should ASK Jainam for missing context (his voice, his specific phrasing, his recollection of a project) rather than autofill in my own clean prose — every autofilled sentence pushes the document further toward AI-detectable. The [`using-ai-to-write-resume.md`](./using-ai-to-write-resume.md) workflow is the companion.

## Examples

**Verb swap table (safe → tactile):**

| Safe (avoid as default) | Tactile alternatives (prefer when accurate) |
|--|--|
| Leveraged | Used / Repurposed / Adapted / Pulled in |
| Utilized | Used / Picked / Reached for |
| Developed | Built / Wrote / Shipped / Stood up |
| Enhanced | Tightened / Cleaned up / Sped up / Hardened |
| Streamlined | Cut / Compressed / Merged / Collapsed |
| Optimized | Sped up / Cut / Tuned / Rewrote |
| Executed | Ran / Shipped / Pushed / Delivered |
| Implemented | Built / Wrote / Wired up / Stood up |
| Spearheaded | Led / Drove / Owned / Pushed |
| Architected | Designed / Built / Sketched / Drafted |
| Operationalized | Shipped / Productionized / Wired up |

The right-column words won't always fit — pick the one that's *true* for the bullet, not the one that's edgiest. The point is to break the default reach for the left column.

**Rhythm variation (burstiness):**

> LOW BURSTINESS (every bullet same structure):
> - Built X using Y to achieve Z.
> - Built X using Y to achieve Z.
> - Built X using Y to achieve Z.
>
> HIGHER BURSTINESS (mix of openers and lengths):
> - Built X using Y; achieved Z.
> - Cut Z in half by rewriting X on top of Y.
> - On Y, shipped X. Result: Z.
> - When the legacy pipeline collapsed under 2× load, rebuilt it on Y — held Z under p99 80ms.

The high-burstiness version has the same information, but mixes opener (`Built`, `Cut`, `On Y`, `When`), clause order, length, and even punctuation (semicolon, em-dash). It scores far better on detection AND reads more confidently to humans.

**The "too clean" failure mode:**

> AI-FLAGGED RISK: Leveraged GPT-4 to develop optimized customer support workflows, enhancing efficiency and streamlining ticket triage processes across the organization.
>
> HUMAN-VOICED REWRITE: Built a GPT-4 ticket-triage prompt on top of our Zendesk webhook; cut average first-touch time from 18 min to 4 min, and caught 3 categories we hadn't realized were misrouted.

The rewrite is *longer*, *less smooth*, and *more specific*. That's the trade — and it's the right trade.

## Disagreements

`swe_resume.md` corroborates the **summary-specific** anti-AI warning (interchangeable "results-driven" prose) without contradicting GPTZero mechanics. Two-source on "don't ship AI-written top-of-page prose"; detection mechanics remain primarily `resume_guide3.md`.

## Citations

- (per `resume_guide3.md` §9 "AI Detectors Are Silently Killing Real Candidacies. Here's How to Stay Human." — entire section, including perplexity/burstiness mechanics, safe-verb list, tactile-verb list, and the 5-item practical-steps checklist)
- (per `resume_guide3.md` §9 closer: "in an era when everyone is claiming 'AI fluency,' the most compelling signal is simple — you still sound human")
- (per `swe_resume.md` "Write a Summary" — AI-generated summary epidemic; forbidden phrase examples)
