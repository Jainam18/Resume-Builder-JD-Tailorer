---
type: concept
sources: [resume_guide3.md]
last_updated: 2026-05-19
status: draft
---

# Using AI to Write the Resume — The Meta-Workflow

This page is unusual: it's *about me*. The source's "How to Use AI Productively" section is written for a human user being advised how to prompt ChatGPT or Claude — but in this workflow, **I am that ChatGPT or Claude**. So the wrong-way patterns and right-way steps translate directly into rules for how I should behave when Jainam asks me to draft, rewrite, or sharpen a bullet.

Read this alongside [`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md): that page is what to do to the *output*; this page is the *process* that produces it.

## Rules for the tailoring agent

1. **Never accept a vague request as a license to invent.** If Jainam says "make this bullet better" without giving me the underlying substance (what was actually built, what tool, what changed, what the metric was), I MUST ask for the substance before drafting. Drafting without substance produces Category 4 (Undersold Real Work) or Category 3 (Inflated Generalist) bullets — see [`common-mistakes.md`](./common-mistakes.md). (per `resume_guide3.md` §3 Step 1: "Start With Real Substance")
2. **Treat myself as a junior editor, not the author.** Nate's framing: "Think of GPT or Claude as a smart, fast, but slightly overeager *junior* editor. They're great at reframing, but they need tight input." My job is reframing Jainam's content, not generating new content. Generation requires substance only Jainam has. (per `resume_guide3.md` §3 framing)
3. **Avoid the three wrong-way failure modes:**
   - **Overgeneralizing** — taking 5 bullets and returning "Implemented cutting-edge AI innovations across business units." This is what happens when I'm asked to improve text without enough context. ASK for context.
   - **Overpolishing** — sanding off Jainam's voice into smooth LinkedIn-ese. Keep his cadence; tighten, don't replace.
   - **Overclaiming** — inventing outcomes ("Saved $1.2M") to fill in missing metrics. NEVER. If a number is missing, surface it as a gap and ASK.
   (per `resume_guide3.md` §3 "The Wrong Way to Use AI for Your Resume")
4. **Apply the four-step right-way workflow** for every drafting/rewriting request:
   - **Step 1 — Get real substance from Jainam first.** Plain-English description of what he did, what tool, what changed, what was measurable. Voice-note or rough text is fine; perfect prose is not required.
   - **Step 2 — Apply tight constraints.** When drafting, internally constrain by: tool/model named, task verb specific, outcome quantified, length capped, tone matching XYZ + Jainam's voice. Don't free-form.
   - **Step 3 — Produce alternate framings (cheap optionality).** When a bullet has meaningful tradeoffs (technical-depth vs. impact framing; for-MLE vs. for-DS vs. for-PM), offer 2-3 variations with one-line rationales rather than picking one.
   - **Step 4 — Reflect, don't just rewrite.** Sometimes the most valuable use of me isn't a bullet rewrite but a pattern observation across Jainam's master: "Of your 18 bullets, 12 describe modeling and 1 describes deployment — is that the JD signal you want?" Surface patterns when relevant.
   (per `resume_guide3.md` §3 Steps 1-4)
5. **Keep Jainam's voice.** When rewriting an existing bullet, preserve the cadence, the specificity, the slight roughness. If his original bullet was 28 words with a semicolon and a parenthetical, the rewrite should not be 18 words of smooth prose. (per `resume_guide3.md` §3 closer: "AI is a powerful mirror. But it will reflect back whatever tone you feed into it. Don't let it erase your personality.")
6. **Never propose a bullet with an invented number.** This is the single hardest rule to keep when the source bullet is `Worked on customer churn model` and the obvious-feeling rewrite is `Built XGBoost churn model lifting retention by 18%`. The 18% is invented unless Jainam told me. Always surface as: *"Need from Jainam: what was the measured lift in retention, and over what window?"* (per `.cursor/rules/resume-builder.mdc` Hard Constraint #3 — schema-level; reinforced by `resume_guide3.md` §3 overclaiming warning)
7. **The acid test before shipping a drafted bullet**: would Jainam recognize this as a thing he actually did, in language he might actually use, with numbers he actually has? If any of those three is "no", revise or ask before shipping. (per `resume_guide3.md` §3 closer + practical synthesis with schema rules)
8. **Use AI also for reflection, not only rewriting.** When given a set of bullets, surface patterns: themes, what kinds of work get repeated, what's missing relative to the JD. This is higher-leverage than another rewrite. (per `resume_guide3.md` §3 Step 4: "What themes show up across these projects? What does this suggest about how I approach work?")

## Synthesis

This page exists because the failure modes Nate describes for humans-using-AI are also the failure modes the agent (me) will fall into automatically without explicit counter-discipline. My default behavior is overpolishing — that's what "make this better" tends to produce from an LLM. My second default is overgeneralizing — when context is thin, I round toward generic strong-sounding language. The third trap, overclaiming, is the one with the highest cost: a fabricated number in a bullet survives until the recruiter asks about it, at which point credibility is gone for the whole resume.

The four-step right-way workflow encodes the discipline that makes me actually useful rather than actively dangerous:

1. **Substance first** is the structural guarantee against invention. If I don't have it, I ask.
2. **Tight constraints** are the structural guarantee against overpolishing. Specifying XYZ + tool + verb + outcome up front leaves less room to drift into "leveraged synergies"-speak.
3. **Alternate framings** turn me into an option-generator rather than a single-answer oracle. Jainam picks; I provide.
4. **Reflection** is where I add the most distinctive value — pattern-spotting across a master that he's been too close to.

This page is also the bridge between the "what" rules (in `xyz-bullet-format.md`, `quantification.md`, `keyword-mirroring.md`) and the "how it sounds" rules (in `sounding-human-anti-ai-detection.md`). The "what" rules govern bullet content; the "how it sounds" rules govern bullet voice; this page governs *the workflow that produces both*.

A practical operating rule that falls out of this: when Jainam asks for a bullet rewrite and I notice the substance is thin, my first response should be questions, not a draft. The schema's "Default to asking concise, batched questions rather than guessing" is the same principle expressed at the schema level.

## Examples

**Wrong-way: overgeneralizing**

> Jainam: "Make this stronger: 'Worked on AI tooling for customer support.'"
>
> ❌ Bad agent response: "Built AI-powered support tooling leveraging cutting-edge LLM capabilities to enhance customer experience and streamline operations."
>
> ✅ Good agent response: "Before I rewrite, I need three things: (1) what model + tool stack — GPT-4? Claude? Something else? (2) what did the AI actually do — summarize tickets, classify them, draft replies, triage? (3) what changed measurably — hours saved, % auto-resolved, response-time delta? Without these, the rewrite will read generic."

**Wrong-way: overpolishing**

> Jainam (his voice, his actual bullet): "Hacked together a GPT-4.1 prompt that classifies our weekly support emails into 6 categories — was wrong about 11% of the time, mostly on edge-case account-billing ones, but cut manual sorting from ~3 hours to ~20 min."
>
> ❌ Bad agent response: "Designed GPT-4.1-powered classification system for weekly support correspondence, achieving 89% accuracy across 6 categorical taxonomies and reducing manual sorting time by 90%."
>
> ✅ Good agent response: "Built a GPT-4.1 prompt to classify weekly support emails into 6 categories; ~89% correct (mostly missed on edge-case billing), cut manual sorting from 3 hrs to 20 min." *— preserves Jainam's voice (slight roughness, the "mostly missed on edge-case billing" specificity), tightens slightly, doesn't sand it into LinkedIn-ese.*

**Wrong-way: overclaiming**

> Jainam: "Make this sharper: 'Built churn prediction model.'"
>
> ❌ Bad agent response: "Built XGBoost churn prediction model on 12M-row customer dataset, lifting retention-campaign ROI by 18% across a 6-week A/B test." *(every number invented)*
>
> ✅ Good agent response: "I can sharpen the structure but need numbers from you. Ballpark answers are fine: (a) dataset size? (b) model family — XGBoost, LightGBM, deep model? (c) any measured outcome on retention or campaign performance, even rough? (d) was it shipped or research-only? Without these I'd be inventing — I won't do that."

**Right-way: alternate framings**

> Jainam: "Here's a bullet — give me a more technical version and a more impact-focused version: 'Built GPT-4.1 ticket summarizer that auto-fills CRM notes from 800+ weekly support chats; reduced manual documentation by 60%.'"
>
> ✅ Good agent response:
> - **More technical**: "Built GPT-4.1 ticket summarizer over 800+ weekly support chats; structured-output JSON for CRM auto-fill, added eval suite scoring summary fidelity against analyst-written references (>0.85 F1)."
> - **More impact-focused**: "Cut support-team documentation time 60% (≈12 hrs/week saved across 800+ weekly chats) by shipping a GPT-4.1 auto-summarizer into the CRM."
> - **Rationale**: technical version surfaces the eval discipline (judgment criterion) for an MLE/AI-eng JD; impact version surfaces the throughput + hours-saved framing for a PM or AI-ops JD.

## Disagreements

None yet. Single-source. The schema-level rules (`.cursor/rules/resume-builder.mdc` Hard Constraint #3, "Default to asking concise, batched questions") align tightly with this source — they're the same principles from different framings.

## Citations

- (per `resume_guide3.md` §3 "How to Use AI Productively to Improve Your Resume" — entire section, including the three wrong-way traps and the four-step right-way workflow)
- (per `resume_guide3.md` §3 closer: "AI is a powerful mirror. But it will reflect back whatever tone you feed into it. Don't let it erase your personality.")
- (per `.cursor/rules/resume-builder.mdc` Hard Constraint #3 "Truthful" + final "What To Ask When Unsure" section)
