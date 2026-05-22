---
type: concept
sources: [resume_guide.md, swe_resume.md, resume_guide4.md, resume_guide2.md]
last_updated: 2026-05-22
status: needs-review
---

# Summary / Headline at Top of Resume

Whether to put a "shiny bits" summary at the very top of the resume, and what (if anything) it should contain.

## Rules for the tailoring agent

1. NEVER ship a vague "Objective" or "Career Summary" statement like *"Experienced engineer passionate about making great products"*. It wastes prime real estate. (per `resume_guide.md` §1 Tip #5, Cody quote: "Putting 'Experienced engineer passionate about making great products' doesn't tell me anything. It wastes both space and seconds of the recruiter's time")
2. IF including a top-of-resume summary, it MUST be two bullet points (Cody's recommended non-traditional layout), each carrying concrete shiny information: years of role-relevant experience, named major employers/projects, the single most impressive metric. (per `resume_guide.md` §1 Tip #1 + Tip #2)
3. For Jainam's current master (early-career, limited shiny bits), DEFAULT to **no summary block**. Use the prime real estate for Education or Projects instead. Revisit only when Jainam has either (a) a named-brand employer, (b) a quantified outcome worth headlining, or (c) explicit JD request for a summary. (Decision derived from `resume_guide.md` §1 Tip #2 caveat "perhaps the safest" + Jainam's career stage)
4. If a JD explicitly asks for a summary/objective, write 2 bullets max, both XYZ-shaped. Never a prose paragraph. (Derived from Tip #2 — the non-traditional structure is bullets, not prose, when used at all)
5. **McDonald escape hatch (requires explicit user approval in `diff_first`)**: For big-name / HM-heavy SWE targets where Jainam has shiny bits, MAY propose a **2–3 sentence tailored prose summary** at top — specific product domain, technical specialty, years + context. NEVER AI-generated buzzword prose ("results-driven", "passionate", "cross-functional"). (per `swe_resume.md` "Write a Summary")
6. NEVER add a summary block silently. Default master and most tailored `.tex` files ship **without** a Summary section. (Resolved disagreement — see Disagreements)
7. **Forbidden summary words** (never ship): passionate, hardworking, determined, motivated, results-driven (when used as filler), and similar baseline-trait claims — "that's the baseline of anyone a company wants to hire." (per `resume_guide2.md` §Summary Statement)
8. **If user approves summary for ATS/role tailoring** (in `diff_first`): prefer guide2's **2-sentence factual pattern** — role title + years + specialty + domain expertise from real employers/projects. Example shape: *"Data Scientist / ML Engineer with N+ years specializing in [methods], domain expertise in [industries] from [named employers]."* No fluff. Compatible with McDonald 2–3 sentences OR Cody 2 XYZ bullets — user picks shape. (per `resume_guide2.md` §Summary Statement)
9. **Skip summary when resume is self-explanatory** — Experience + Projects already convey role and domain; don't repeat for vertical space. (per `resume_guide2.md` §Summary Statement — corroborates Cody default)

## Synthesis

This concept has a built-in disagreement inside `resume_guide.md` itself: Tip #1 + Tip #2 (Cody) advocate a non-traditional top-of-page bullet summary; §5.3 (the recommended sections list) doesn't include a summary section at all and `Personal Information` flows directly into `Work Experience`.

Both can be right — the source's own caveat in Tip #2 is *"The layout we recommend in section 4 is the traditional one, perhaps the safest. But it's not obligatory."* The traditional layout (no summary) is the default. The non-traditional (two-bullet summary) is the upgrade once you have shiny bits worth surfacing.

For Jainam (early-career, building credibility), the calculus is:
- A weak summary ("Detail-oriented data scientist with a passion for ML") is **worse** than no summary — it actively wastes the most-scanned 6 lines on the page.
- A strong summary requires named brands or eye-catching metrics. If those exist, surface them in the first Experience bullet instead — they get the same visibility without an extra section.
- The only case where a summary block adds value is when Jainam's strongest signal is spread across multiple roles/projects and a recruiter wouldn't piece it together quickly. That's a future problem, not a today problem.

**Default verdict for Jainam: no summary block.** Revisit annually or per high-signal JD.

The marker `status: needs-review` reflects an **unresolved cross-source disagreement** on whether to include a summary at all, and in what shape (prose vs bullets).

`swe_resume.md` (Austen McDonald, ex-Meta HC Chair) is the strongest voice for **always** including a 2–3 sentence tailored summary — recruiters "heavily depend on this." `resume_guide.md` (Cody, ex-Google recruiter) defaults to **no** summary unless shiny bits exist, and when used prefers **two XYZ bullets**, not prose.

For Jainam's Jake's-Resume master: **no summary block** remains the default. The prime real estate goes to Education/Projects/Experience. A weak or AI-sounding summary is worse than none (both sources agree on that).

Adjacent concepts:
- [`section-order.md`](./section-order.md) — if a summary is added, it slots between Personal Information and Education.
- [`xyz-bullet-format.md`](./xyz-bullet-format.md) — if summary bullets are used, they follow XYZ.

## Examples

**Strong summary (hypothetical, if Jainam had the evidence):**

> - 3 years ML engineering at FAANG-tier startups (Acme, Foobar); shipped a recommendation model serving 8M DAU at p95 < 100ms.
> - Lead author on 2 NeurIPS workshop papers on RAG retrieval; Kaggle top-1% across 4 competitions.

**Weak summary (FORBIDDEN — would actively hurt the resume):**

> - Passionate data scientist with strong analytical skills and experience in machine learning.
> - Looking to apply my skills at a leading tech company.

The weak example trips on `resume_guide.md` §1 Tip #5 ("waffle"), Cody's quote directly. Never ship.

## Disagreements

**Within `resume_guide.md`**: Tip #1 + #2 (Cody, non-traditional with summary) vs. §5.3 (no summary in the default sections list). **Resolved as**: traditional default (no summary), upgrade to non-traditional only when Jainam has shiny bits and a JD that rewards it.

**`resume_guide.md` vs `swe_resume.md` (summary presence & shape)**:

| Source | Position |
|--------|----------|
| `resume_guide.md` (Cody) | Default **no** summary; if used → **2 XYZ bullets**, concrete shiny bits |
| `swe_resume.md` (McDonald) | **Always** include **2–3 sentence prose** summary, tailored; anti-AI-summary |

**Wiki resolution for Jainam pipeline**:
- **Default**: no Summary section in `.tex` (Jake's master + most tailored variants).
- **Propose in `diff_first` only when**: (a) big-name company worth extra tailoring effort, (b) Jainam has concrete domain + years + specialty to state in 2 sentences, (c) user approves.
- **If approved**: prefer McDonald's prose *only when* it passes the anti-buzzword test; if user prefers Cody's layout, use 2 XYZ bullets instead of prose.
- **Never**: AI-drafted summary; vague filler phrases McDonald lists ("results-driven", "passionate", "cross-functional teams") — also flagged by [`sounding-human-anti-ai-detection.md`](./sounding-human-anti-ai-detection.md) and [`common-mistakes.md`](./common-mistakes.md) Cat 6.

**`resume_guide3.md`**: silent on summary block; corroborates that weak/generic summaries are a top mistake (via anti-AI-detection adjacent guidance).

**`resume_guide2.md` vs Cody/McDonald**: guide2 says summary is **optional** and useful for JD/ATS tailoring; forbids passionate/hardworking/determined. **Compatible with wiki default (no summary)** — guide2 agrees skip when redundant; adds ATS-tailoring escape hatch and forbidden-word list. Does **not** resolve McDonald-always vs Cody-none on *presence* — still `needs-review` for shape (prose vs bullets).

**`resume_guide4.md` vs wiki default (DS keyword summary)**:

| Source | Position |
|--------|----------|
| `resume_guide4.md` | Optional **Summary/Objective** naming primary ML expertise — e.g. *"Data Scientist with expertise in Machine Learning, Deep Learning, and MLOps using Python, TensorFlow, and PyTorch"* |
| Wiki (Cody + Jainam pipeline) | Default **no** summary; prime space for Education/Projects |

**Wiki resolution**: unchanged — no summary in default `.tex`. If user approves summary in `diff_first` for a DS JD, guide4's one-line ML-stack pattern is acceptable (must be specific, not "passionate data scientist"). Prefer McDonald 2-sentence prose OR Cody 2 XYZ bullets per existing resolution — not guide4's single generic sentence unless user picks that style.

## Citations

- (per `resume_guide.md` §1 Tip #1 "Answer recruiters' questions immediately")
- (per `resume_guide.md` §1 Tip #2 "Consider a non-traditional structure" — Cody's two-bullet summary)
- (per `resume_guide.md` §1 Tip #5 "Cut out all waffle")
- (per `resume_guide.md` §5.3 "Choose your sections" — summary absent from default list)
- (per `swe_resume.md` "Write a Summary" — always include 2–3 tailored sentences; anti-AI-summary examples)
- (per `swe_resume.md` "Recruiters" — summary helps 5–7s min-qual + fit decision)
- (per `resume_guide4.md` §Keyword Integration Strategy step 2 — Summary/Objective may name ML stack keywords)
- (per `resume_guide2.md` §Summary Statement — optional; skip if redundant; forbidden fluff words; 2-sentence factual pattern when used)
