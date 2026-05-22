# Resume Builder — Complete Usage Guide

This guide walks you through using the **Resume Builder & JD Tailorer** from first open to a compiled tailored PDF. It matches the behavior defined in `.cursor/rules/resume-builder.mdc`.

---

## Table of contents

1. [How the system works](#1-how-the-system-works)
2. [Prerequisites](#2-prerequisites)
3. [First-time setup](#3-first-time-setup)
4. [Understanding the folder structure](#4-understanding-the-folder-structure)
5. [Your master resume (source of truth)](#5-your-master-resume-source-of-truth)
6. [Tailoring for a job (main workflow)](#6-tailoring-for-a-job-main-workflow)
7. [Reviewing and approving the diff](#7-reviewing-and-approving-the-diff)
8. [Compiling PDFs](#8-compiling-pdfs)
9. [Other agent commands](#9-other-agent-commands)
10. [Updating your master resume](#10-updating-your-master-resume)
11. [Sharing with friends](#11-sharing-with-friends)
12. [Troubleshooting](#12-troubleshooting)
13. [Prompt templates](#13-prompt-templates)

---

## 1. How the system works

Three layers work together (Karpathy-style “LLM wiki” pattern):

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 3: .cursor/rules/resume-builder.mdc                  │
│  → Agent behavior: tailor, diff-first, ATS, one page        │
└───────────────────────────┬─────────────────────────────────┘
                            │ reads
┌───────────────────────────▼─────────────────────────────────┐
│  Layer 2: Wiki/ (rules-extracted, concepts, roles)          │
│  → Compiled, recruiter-grade rules                          │
└───────────────────────────┬─────────────────────────────────┘
                            │ sourced from
┌───────────────────────────▼─────────────────────────────────┐
│  Layer 1: Reference_Materials/ (immutable raw guides)       │
└─────────────────────────────────────────────────────────────┘

         Your data: Resume_update/JainamRajput_Resume.tex
         Outputs:    Resume_update/tailored/<company>-<role>.*
```

**Typical session:**

1. You paste a JD in Cursor Chat.
2. Agent reads Wiki + maps JD keywords to your **master** resume.
3. Agent shows a **diff proposal** (no files written yet).
4. You approve (or ask for edits).
5. Agent writes `tailored/<company>-<role>.tex` + `.diff.md`.
6. You run `pdflatex` and apply with the tailored PDF.

The agent will **not** invent experience or metrics. If the JD asks for something you don’t have, it lists **Gaps to discuss** instead of fabricating bullets.

---

## 2. Prerequisites

### Required

| Requirement | Why |
|-------------|-----|
| **[Cursor](https://cursor.com)** desktop app | Project rules (`.cursor/rules/`) only apply when this folder is open as a workspace |
| **This repo/folder on disk** | Wiki + rules live here; **your** resume is local only |
| **A filled master resume** | You create `Resume_update/` and add `JainamRajput_Resume.tex` (not in git) |

### Recommended

| Requirement | Why |
|-------------|-----|
| **LaTeX (`pdflatex`)** | Generate PDFs locally |
| **Agent mode** in Cursor Chat | Multi-step read/write across Wiki and `.tex` files |

### Optional

| Requirement | Why |
|-------------|-----|
| **Python 3 + `openpyxl`** | Agent can read `Reference_Materials/Resume Power Packed Resource.xlsx` for action verbs and ATS keyword rows |
| **Git** | Version-control master and tailored outputs (exclude PDFs — see [Sharing](#11-sharing-with-friends)) |

### Install LaTeX

**macOS:**

```bash
# MacTeX (full) — or install BasicTeX for a smaller download
brew install --cask mactex-no-gui
```

**Ubuntu/Debian:**

```bash
sudo apt-get install texlive-latex-base texlive-latex-extra
```

**Verify:**

```bash
pdflatex --version
```

---

## 3. First-time setup

### Step 1 — Open the project in Cursor

1. Launch **Cursor**.
2. **File → Open Folder…**
3. Select the `Resume` directory (the folder that contains `.cursor/`, `Wiki/`, and `Reference_Materials/`).

> **Important:** Open the **project root**, not a subfolder. The rule `resume-builder.mdc` is tied to this workspace.
>
> After a **git clone**, `Resume_update/` will usually **not exist** — that is expected (see Step 3).

### Step 2 — Confirm the agent rule is active

1. Open **Cursor Settings → Rules** (or **Cursor Settings → Project Rules**).
2. You should see **“LaTeX Resume Builder & Rewriter Expert”** from `.cursor/rules/resume-builder.mdc`.
3. It is configured with `alwaysApply: true`, so it applies in Agent chat without @-mentioning a rule.

If the rule does not appear, check that `.cursor/rules/resume-builder.mdc` exists and reopen the folder.

### Step 3 — Create `Resume_update/` and add your resume (required)

The repo **gitignores** everything under `Resume_update/` (see `.gitignore`: `Resume_update/*`). Your master `.tex`, PDFs, and tailored files stay **on your machine only** and are never pushed to git.

**After clone or sharing the repo with a friend, do this once:**

```bash
cd /path/to/Resume

# 1. Create the folder and tailored output subfolder
mkdir -p Resume_update/tailored

# 2. Add your master LaTeX resume (pick one approach):

# Option A — you already have a .tex file
cp ~/path/to/YourName_Resume.tex Resume_update/JainamRajput_Resume.tex

# Option B — start from Jake's template, then fill in your content
# curl -o Resume_update/JainamRajput_Resume.tex https://raw.githubusercontent.com/jakegut/resume/master/resume.tex
# (rename sections and replace placeholder content)
```

| File | Purpose |
|------|---------|
| `Resume_update/<YourName>_Resume.tex` | **Master** — full truth; agent reads this for every `tailor` |
| `Resume_update/tailored/` | Per-JD outputs the agent writes after you approve a diff |
| `Resume_update/*.pdf` | Local compile output (also gitignored) |

**Naming:** The agent rule expects `JainamRajput_Resume.tex` for this workspace. Friends should rename their file **or** update `.cursor/rules/resume-builder.mdc` to point at their filename.

### Step 4 — Verify your master resume

1. Open `Resume_update/JainamRajput_Resume.tex` in Cursor (create it in Step 3 if missing).
2. Ensure all sections reflect your **complete** experience (everything you might tailor from).
3. Compile once to confirm LaTeX works:

   ```bash
   cd /path/to/Resume/Resume_update
   pdflatex JainamRajput_Resume.tex
   ```

4. Open `JainamRajput_Resume.pdf` and confirm one page (or note overflow for the agent to fix later).

### Step 5 — Optional: Python for the keyword spreadsheet

```bash
pip install openpyxl
```

Only needed if you want the agent to query the xlsx during tailoring; the Wiki already captures most of that knowledge.

---

## 4. Understanding the folder structure

| Path | You should… | Agent will… |
|------|-------------|-------------|
| `.cursor/rules/resume-builder.mdc` | Rarely edit (unless forking for a friend) | Follow tailoring workflow |
| `Wiki/rules-extracted.md` | Read for curiosity; don’t hand-edit unless you know the ingest flow | Treat as authoritative rulebook |
| `Wiki/concepts/*.md` | Browse for writing tips | Load 3–5 relevant pages per JD |
| `Wiki/roles/*.md` | Pick the role closest to your JD | Load role playbook (DS, MLE, GenAI, etc.) |
| `Reference_Materials/` | Add new guides here, then `ingest` | Read only when Wiki has a gap |
| `Resume_update/` | **Create locally** after clone; not in git | Expects your master `.tex` here |
| `Resume_update/JainamRajput_Resume.tex` | **You add and edit** when experience changes | Never overwrite during `tailor` |
| `Resume_update/tailored/` | Create with `mkdir -p`; review outputs | Write `<company>-<role>.tex` + `.diff.md` |

**Wiki index:** start at `Wiki/index.md` for a catalog of every concept and role page.

---

## 5. Your master resume (source of truth)

### What “master” means

- **One file** with **everything** true about your career: all roles, projects, skills you can defend in an interview.
- Tailoring **copies** from this file; it does **not** delete content from master when a JD doesn’t need it.
- Each application gets its own file under `tailored/`.

### Master resume conventions

- **Template:** Jake’s Resume macros (`\resumeSubheading`, `\resumeItem`, etc.).
- **Compile:** `pdflatex` only (no `xelatex` / `fontspec`).
- **Length:** one page for the master too (agent uses the same cut discipline).
- **Bullets:** XYZ format — outcome + metric + method/stack. Strong unique action verbs.

### When to update master (not tailor)

Update `JainamRajput_Resume.tex` when you:

- Start a new job or project
- Have new metrics (%, $, latency, users)
- Learn tools you’ll reuse across applications

Then run `tailor` again for each new JD. Do **not** edit only the tailored file and forget to backport truth to master.

---

## 6. Tailoring for a job (main workflow)

### Step 1 — Collect the JD

Copy the **full** posting: responsibilities, requirements, nice-to-haves, and tech stack. More text → better keyword mapping.

### Step 2 — Open Cursor Chat in Agent mode

Use **Agent** (not Ask-only) so the model can read Wiki files and write tailored `.tex` files.

### Step 3 — Send the tailor command

Minimum prompt:

```
tailor

Company: Acme Corp
Role: Data Scientist

<paste full job description>
```

**Stronger prompt** (recommended):

```
tailor

Company: Acme Corp
Role: Senior Data Scientist
Filename: acme-senior-ds

<paste full job description>

Notes:
- Emphasize production ML and A/B testing.
- Role is analytics-heavy; surface SQL and experimentation bullets.
- I do NOT have Kubernetes in production — flag as gap, do not invent.
```

| Field | Purpose |
|-------|---------|
| `Company` | Used in diff header and filename |
| `Role` | Picks Wiki role playbook + skills ordering |
| `Filename` | Optional; else agent derives `acme-senior-ds` from company + role |
| `Notes` | Steering without changing the rules |

### Step 4 — What the agent does (automatic)

1. Reads `Wiki/index.md`, `Wiki/rules-extracted.md`, matching `Wiki/roles/*.md`, and relevant `Wiki/concepts/*.md`.
2. Parses JD: must-haves, nice-to-haves, seniority, exact ATS terms (`PyTorch`, not `pytorch`).
3. Maps requirements to bullets/skills in **master**.
4. Posts a **diff proposal** — still **no** tailored file on disk.

### Step 5 — Wait for the diff

The proposal includes:

- **Keyword map** — JD term → where it appears on your resume
- **Section changes** — Skills, Experience, Projects, Education (BEFORE → AFTER)
- **Dropped** bullets — and why (space, weak fit)
- **Gaps to discuss** — JD requirements with no evidence in master

**Do not skip reading this.** It is your quality gate before any `.tex` is written.

---

## 7. Reviewing and approving the diff

### Approve as-is

```
Approve the diff. Generate the tailored files.
```

### Request changes

```
Before generating:
- Keep the Deloitte churn bullet but shorten it by one line.
- Do not drop the Kaggle project — promote it above Project B.
- Skills: add "Airflow" only if it appears in my Deloitte bullets (it should).
```

### Reject and restart

```
Reject this diff. Re-run tailor with more emphasis on LLM/RAG; less on classical ML.
```

### After approval — outputs

| File | Contents |
|------|----------|
| `Resume_update/tailored/<company>-<role>.tex` | Tailored one-page resume |
| `Resume_update/tailored/<company>-<role>.diff.md` | Changelog vs master with rationale |

### One-page overflow

If the tailored version exceeds one page, the agent should propose **specific cuts** (merge bullets, drop weakest project, trim coursework) — not secretly shrink fonts below 10pt.

If still tight after cuts, say:

```
Still over one page. Propose cuts in priority order; I will choose.
```

---

## 8. Compiling PDFs

### Master PDF

```bash
cd Resume_update
pdflatex JainamRajput_Resume.tex
```

Output: `JainamRajput_Resume.pdf` (same directory as `.tex`).

### Tailored PDF

```bash
cd Resume_update
pdflatex tailored/acme-senior-ds.tex
```

Output: `tailored/acme-senior-ds.pdf`.

### Compile twice (if references look wrong)

Some LaTeX builds need a second pass:

```bash
pdflatex tailored/acme-senior-ds.tex
pdflatex tailored/acme-senior-ds.tex
```

### ATS plain-text check (optional)

1. Open the PDF, select all text, paste into a plain text editor.
2. Section headers and bullets should read in order without garbled columns.
3. See `Wiki/concepts/resume-validation-tools.md` for more checks.

---

## 9. Other agent commands

### `ingest <source-filename>`

Use when you add a **new** guide to `Reference_Materials/`.

**Steps:**

1. Place the file in `Reference_Materials/` (e.g. `my_new_guide.md`).
2. In chat:

   ```
   ingest my_new_guide.md
   ```

3. Agent proposes: new `Wiki/sources/<slug>.md`, concept/role updates, `index.md` changes.
4. Reply **`approve`** to apply, or edit the proposal.
5. Agent updates `Wiki/log.md` and may regenerate `Wiki/rules-extracted.md`.

**Do not** edit `Reference_Materials/` files after ingest except to fix typos — treat them as immutable snapshots.

### `lint`

Wiki health check:

```
lint
```

Checks for contradictions, stale claims, orphan pages, and rules in `rules-extracted.md` that no longer trace to a wiki page. Results append to `Wiki/log.md`.

### Manual bullet help (no JD)

```
Rewrite the Deloitte bullet 2 in XYZ format using only facts already in my master resume. Show BEFORE → AFTER; do not write a new file yet.
```

### Convert master to pure Jake’s format

If your master still uses old draft macros:

```
Review JainamRajput_Resume.tex against Jake's Resume template. Propose a conversion diff to standard macros only; wait for approval before editing master.
```

---

## 10. Updating your master resume

### Workflow

1. Edit `Resume_update/JainamRajput_Resume.tex` with new facts.
2. `pdflatex` and verify one page.
3. Run `tailor` for new applications from the updated master.

### Metrics you don’t have yet

Tell the agent explicitly:

```
I don't have a numeric accuracy lift for project X. Ask me before adding any number.
```

Or supply the number:

```
For project X, test accuracy improved from 82% to 91% on the holdout set.
```

### Promoting a tailored bullet back to master

If a tailored rewrite is better and still true:

```
Take the approved AFTER text for Experience > Deloitte > bullet 2 from acme-senior-ds.diff.md and apply it to master JainamRajput_Resume.tex. Show diff first.
```

---

## 11. Sharing with friends

### What to share

| Include in git / zip | Never share via git (private, local only) |
|----------------------|-------------------------------------------|
| `.cursor/rules/` (genericized) | Anything under `Resume_update/` |
| `Wiki/` | Master `.tex`, PDFs, `tailored/` outputs |
| `Reference_Materials/` *only if you have rights* | `.venv_pdf/`, build artifacts |
| `README.md`, `GUIDE.md` | Personal contact details |

The repo `.gitignore` contains:

```gitignore
Resume_update/*
```

So the **`Resume_update/` folder and all files inside it are never committed.** Each person creates that folder on their own machine after clone.

### Friend setup checklist

1. Install **Cursor** + **LaTeX**.
2. Clone or copy the repo (they will **not** see `Resume_update/` in the repo).
3. Create folders and add their resume:

   ```bash
   cd /path/to/Resume
   mkdir -p Resume_update/tailored
   cp ~/TheirName_Resume.tex Resume_update/TheirName_Resume.tex
   ```

4. Update `.cursor/rules/resume-builder.mdc`: replace your name and `JainamRajput_Resume.tex` with their name and filename.
5. Open the project root in Cursor → run `tailor` with a JD.

### Optional additions to `.gitignore`

If you extend the repo, you may also ignore:

```gitignore
.venv_pdf/
.DS_Store
```

No change to `Resume_update/*` is needed — it already keeps all resumes private.

### Copyright

Third-party files in `Reference_Materials/` may not be redistributable. Safer approach: share **`Wiki/`** + rules + README/GUIDE; friends add their own copies of external guides.

---

## 12. Troubleshooting

| Problem | What to try |
|---------|-------------|
| `Resume_update/` missing after clone | Expected — run `mkdir -p Resume_update/tailored` and copy your `.tex` in (see §3 Step 3) |
| Agent says master resume not found | Confirm `Resume_update/JainamRajput_Resume.tex` exists locally; filename must match `resume-builder.mdc` |
| Agent doesn’t follow resume rules | Confirm project root is open; check rule in Settings; use **Agent** mode |
| No diff-first, file written immediately | Say: `Follow resume-builder rule: diff first, wait for my approval before writing tailored/` |
| Agent invents skills or metrics | Say: `Only use evidence in JainamRajput_Resume.tex; list gaps, do not invent` |
| Tailored resume > 1 page | `Propose cuts per one-page discipline in the wiki` |
| `pdflatex` not found | Install MacTeX/TeX Live; restart terminal |
| Missing `glyphtounicode` | Ensure `\input{glyphtounicode}` and `\pdfgentounicode=1` in preamble (Jake’s template) |
| Wiki empty / ingest not done | Say: `Read Wiki/index.md` — if empty, run ingests or proceed with raw sources (slower) |
| Wrong role emphasis | Add: `Load Wiki/roles/genai-llm-engineer.md` (or ds / mle / data-analyst) |
| xlsx not read | `pip install openpyxl` or rely on Wiki `power-packed-sheets` source page |

---

## 13. Prompt templates

Copy-paste and fill in the brackets.

### Standard tailor

```
tailor

Company: [Company]
Role: [Job Title]

[FULL JOB DESCRIPTION]
```

### Tailor with filename and steering

```
tailor

Company: [Company]
Role: [Job Title]
Filename: [company]-[role-slug]

[FULL JOB DESCRIPTION]

Steering:
- [e.g. GenAI/RAG role — prioritize agent and eval bullets]
- [e.g. Do not drop internship project]
- [Gaps to accept: no K8s, no PhD]
```

### Approve generation

```
I approve the proposed diff. Write tailored/[filename].tex and tailored/[filename].diff.md.
```

### Post-tailor compile reminder

```
List the exact pdflatex commands to compile the tailored file you just created.
```

### Ingest new material

```
ingest [filename in Reference_Materials/]

After ingest, tell me which concept pages changed.
```

### Wiki lint

```
lint

Summarize issues and suggested fixes. Do not edit files until I approve.
```

### Master-only rewrite (one bullet)

```
Using only facts in JainamRajput_Resume.tex, rewrite [section] > [role/project] > bullet [N] in XYZ format. Show BEFORE → AFTER. Unique action verb. No new file.
```

---

## Related links

- Jake’s Resume template: https://github.com/jakegut/resume
- Wiki catalog: [`Wiki/index.md`](./Wiki/index.md)
- Compiled rules: [`Wiki/rules-extracted.md`](./Wiki/rules-extracted.md)
- Agent schema: [`.cursor/rules/resume-builder.mdc`](./.cursor/rules/resume-builder.mdc)

---

*Last updated: 2026-05-22 — matches workspace layout and `resume-builder.mdc` workflow.*
