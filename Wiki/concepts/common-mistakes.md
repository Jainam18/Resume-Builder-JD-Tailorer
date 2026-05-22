---
type: concept
sources: [resume_guide3.md, swe_resume.md]
last_updated: 2026-05-22
status: draft
---

# Common Mistakes — The 9-Category Taxonomy of Weak AI Resume Bullets

The canonical "what to detect and rewrite" reference. Every tailoring pass on a JD-with-AI-keywords should run each existing bullet through this filter before the diff is written.

## Rules for the tailoring agent

1. Before rewriting any bullet that touches AI, GenAI, LLM, or automation, classify it against the 9 failure-mode categories below. If it fits one (or more), it MUST be rewritten or dropped before shipping. (per `resume_guide3.md` §2 — entire "Most Common AI Resume Mistakes" section)
2. **Category 1 — Vague Observer**: Bullets that describe interest, exploration, or following trends without naming a built artifact. Forbidden in Experience and Projects sections. May appear in cover letter at most. (per `resume_guide3.md` §2 Cat 1)
3. **Category 2 — Tool-Dumper**: Bullets that list AI tool names without naming what was built, what problem was solved, or what changed. Tool lists belong in the Skills section, not in bullets. (per `resume_guide3.md` §2 Cat 2)
4. **Category 3 — Inflated Generalist**: Bullets using enterprise-scale language ("Architected end-to-end AI solution", "Led AI transformation", "Spearheaded multi-modal infrastructure strategy") for work that was actually a side project, a few prompts, or a small POC. Triggers immediate distrust. (per `resume_guide3.md` §2 Cat 3)
5. **Category 4 — Undersold Real Work**: The most tragic — a genuinely valuable project described so generically ("Worked on AI tooling for customer support", "Used LLMs to improve onboarding") that it disappears. Rewrite ALWAYS — never drop. Surface what the AI actually did, the workflow it lived in, the trust/adoption signal. (per `resume_guide3.md` §2 Cat 4)
6. **Category 5 — Generic Contribution**: Bullets opening with "Collaborated", "Worked with team", "Supported development of". Without specifics, "collaborated" is a weasel word. If Jainam wrote the prompts, say so. If he designed evals, say so. If the AI piece was a teammate's work, don't claim it — drop the bullet or reframe to what Jainam *did* own. (per `resume_guide3.md` §2 Cat 5)
7. **Category 6 — Buzzword Blender**: Jargon-stacking ("multi-agent RAG pipelines leveraging zero-shot semantic clustering", "context window optimization for hybrid chain-of-thought agents"). Test: read it aloud to a smart non-AI engineer. If they can't restate the task, it's a buzzword blender. Rewrite to name the concrete task. (per `resume_guide3.md` §2 Cat 6)
8. **Category 7 — Over-Owner**: Bullets implying Jainam did *all* of the work when he did only *some* (e.g., "Built Claude-powered Slackbot to power all of customer success" when he only wrote a few prompts). Precision protects credibility in interviews. Use "Contributed to", "Built X portion of", "Owned [specific slice]" when honest. (per `resume_guide3.md` §2 Cat 7)
9. **Category 8 — Disconnected Win**: Outcome quantified but the AI's role in producing it is murky ("Reduced onboarding time by 30% through AI enhancements"). What did the AI *do* — summarize, tag, prioritize, classify? Always name the AI action in the Z clause. (per `resume_guide3.md` §2 Cat 8)
10. **Category 9 — Prompt-as-Product Illusion**: Framing a single ChatGPT prompt-and-paste session as a shipped product ("Launched intelligent assistant for legal analysis using GPT-4"). If it never had a UI, never had users beyond Jainam, never had retries/evals/fallbacks, it's an experiment — describe it as such ("Prototyped GPT-4 prompt for...; iterated 4 times based on output quality"). (per `resume_guide3.md` §2 Cat 9)
11. After classification, every kept AI bullet must satisfy the criteria in [`ai-bullet-criteria.md`](./ai-bullet-criteria.md). If Z is missing, rewrite with what the AI did, the tool/model version used, the system context, and the measurable outcome. (per `resume_guide3.md` §2 closer: "You don't need all five in every bullet. But if you're missing all of them, you're signaling nothing.")
12. When in doubt between rewriting a Category 4 bullet vs. dropping it: ASK Jainam for the missing context (workflow, AI's role, trust signal). Never invent specifics. (per `.cursor/rules/resume-builder.mdc` Hard Constraint #3 — schema-level)
13. **McDonald general mistakes** (apply to ALL bullets, not only AI): (a) buzzwords that fit any candidate ("results-driven", "synergy", "leverage"); (b) zero-impact activity descriptions ("worked on the payments team"); (c) wall of text with no hierarchy; (d) irrelevant jobs/hobbies filling space; (e) ATS keyword tricks (white text). Rewrite or drop. (per `swe_resume.md` Part 4)
14. **AI-written summary** is a distinct failure mode — treat like Cat 6 + anti-detection: vague, interchangeable 2–3 sentence blocks. See [`summary-headline.md`](./summary-headline.md) and [`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md). (per `swe_resume.md` "Write a Summary" warning)

## Synthesis

This taxonomy is the inverse of [`ai-bullet-criteria.md`](./ai-bullet-criteria.md). The criteria page defines what a *good* AI bullet contains; this page defines the 9 patterns of *bad* AI bullets to detect and rewrite.

The categories are not disjoint — a single weak bullet can be both a Tool-Dumper (Cat 2) *and* a Disconnected Win (Cat 8). Classification is a diagnostic, not a sort.

The most operationally important categories for Jainam's situation:

- **Cat 4 (Undersold Real Work)** is the dominant failure mode for technically strong candidates who are bad at self-marketing. Jainam's master content likely contains several Cat 4 bullets — rewriting them is the highest-leverage move in any tailoring pass.
- **Cat 7 (Over-Owner)** is the trap when LLMs help draft. The agent (me) writes "Built Claude-powered Slackbot to power all of X"; the user accepts; the interviewer asks "tell me about the retrieval layer" and the candidate has nothing. **The cost of over-ownership is paid at the interview, not the resume screen.** Default to honest narrowing.
- **Cat 6 (Buzzword Blender)** is the trap when the agent (me) tries to *sound* impressive. The schema's "junior editor" framing in [`using-ai-to-write-resume.md`](./using-ai-to-write-resume.md) is the antidote — describe the task in plain language first, then add jargon only where it's accurate.

The source's image (§2 closer) lists 5 things most AI bullets are missing: **specific task, named tool, system context, measurable outcome, judgment signal**. These 5 elements are codified in [`ai-bullet-criteria.md`](./ai-bullet-criteria.md) as the audit framework.

## Examples

**Cat 1 (Vague Observer) → fix:**

> BEFORE: Following trends in generative AI and LLMs.
>
> AFTER: *Drop. Belongs in cover letter at most.*

**Cat 2 (Tool-Dumper) → fix:**

> BEFORE: Used GPT-4.1, Claude 3.5, Zapier, LangChain, Pinecone, and Notion to improve operations.
>
> AFTER: Built Claude-3.5 + LangChain pipeline to triage 200+ weekly support tickets into 12 Pinecone-retrieved categories; routed 87% to correct team without human review, freeing 4 hrs/week of triage time.

**Cat 4 (Undersold Real Work) → fix:**

> BEFORE: Worked on AI tooling for customer support.
>
> AFTER: Built GPT-4.1 ticket summarizer that auto-fills CRM notes from 800+ weekly support chats; reduced manual documentation by 60% and added eval benchmarks to monitor summary fidelity.

**Cat 5 (Generic Contribution) → fix:**

> BEFORE: Collaborated on LLM integration.
>
> AFTER: Owned prompt design + eval suite for Claude-3.7-based contract-clause extractor; lifted clause-match F1 from 0.71 to 0.88 across 4 iterations of prompt tuning.

**Cat 7 (Over-Owner) → fix:**

> BEFORE: Built Claude-powered Slackbot to power all of customer success.
>
> AFTER: Built the prompt-design + eval layer of a 3-engineer Claude-3.5 Slackbot for customer success; my piece handled tone tuning and hallucination guardrails (reduced incorrect escalations 4× in 3-week pilot).

**Cat 8 (Disconnected Win) → fix:**

> BEFORE: Reduced onboarding time by 30% through AI enhancements.
>
> AFTER: Reduced new-user onboarding time by 30% by replacing manual welcome emails with a GPT-4.1 personalization step (used recent activity + signup metadata to draft first-session task plan).

**Cat 9 (Prompt-as-Product Illusion) → fix:**

> BEFORE: Launched agent for automated investment recommendations.
>
> AFTER: Prototyped GPT-4.1 prompt for investment-thesis summarization on 15 personal portfolio holdings; iterated 5 times against analyst-written reference outputs, settled on chain-of-thought + numerical-grounding prompt (manual evaluation only, not shipped).

## Disagreements

`swe_resume.md` adds **general** mistake categories (buzzwords, zero impact, wall of text, irrelevant filler, ATS tricks) that overlap Cat 6 and activity-without-outcome bullets but are not AI-specific. No contradiction — extends the filter to non-AI bullets. Cat 7 (Over-Owner) aligns with McDonald's interview-defensibility requirement.

## Citations

- (per `resume_guide3.md` §2 "The Most Common AI Resume Mistakes—and Why They Fail" — full 9-category breakdown with examples and "why it fails" diagnoses)
- (per `resume_guide3.md` §2 closer image — the 5 things most AI bullets are missing)
- (per `swe_resume.md` Part 4 — buzzwords, zero impact, templates, irrelevant info, wall of text, ATS tricks)
- (per `swe_resume.md` "Write a Summary" — AI-generated summary epidemic)
