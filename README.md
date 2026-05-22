# Resume Builder & JD Tailorer

An **ATS-friendly, one-page LaTeX resume** workspace powered by **Cursor Agent** and a compiled **Wiki** of resume-writing rules. Paste a job description (JD); the agent proposes a diff against your master resume, then generates a tailored `.tex` + changelog after you approve.

**Full walkthrough:** see **[GUIDE.md](./GUIDE.md)** (setup, tailoring, compile, wiki commands, sharing, troubleshooting).

---

## What you get

| Piece | Location | Role |
|-------|----------|------|
| **Agent rules** | `.cursor/rules/resume-builder.mdc` | How Cursor tailors, formats, and stays truthful |
| **Wiki (compiled knowledge)** | `Wiki/` | Distilled rules, role playbooks, concepts |
| **Raw guides** | `Reference_Materials/` | Source material (read-only for the agent) |
| **Your master resume** | `Resume_update/JainamRajput_Resume.tex` | Source of truth — never overwritten by tailoring |
| **Tailored outputs** | `Resume_update/tailored/` | Per-JD `.tex` + `.diff.md` |

Template: [Jake's Resume](https://github.com/jakegut/resume) — single column, `pdflatex`, ATS-safe.

> **Git note:** The entire `Resume_update/` folder is **gitignored** (see `.gitignore`). It is **not** in the repo after clone — you must create it locally and add your own `.tex` resume. See [GUIDE.md → First-time setup](./GUIDE.md#3-first-time-setup).

---

## Quick start (5 minutes)

1. **Install [Cursor](https://cursor.com)** and open this folder: **File → Open Folder** → select `Resume/`.
2. **Install LaTeX** (for PDFs): [MacTeX](https://www.tug.org/mactex/) (macOS) or [TeX Live](https://www.tug.org/texlive/) (Linux/Windows).
3. **Create `Resume_update/` and add your master resume** (required after clone — folder is not in git):

   ```bash
   cd /path/to/Resume
   mkdir -p Resume_update/tailored
   # Copy your LaTeX resume in (or start from Jake's template):
   cp /path/to/your/YourName_Resume.tex Resume_update/JainamRajput_Resume.tex
   ```

4. Open **Cursor Chat** (Agent mode) and send:

   ```
   tailor

   Company: <Company Name>
   Role: <Job Title>

   <paste the full job description here>
   ```

5. Review the **diff proposal** (BEFORE → AFTER per section). Reply **`approve`** or request edits.
6. After approval, the agent writes `Resume_update/tailored/<company>-<role>.tex` and a `.diff.md` changelog.
7. **Compile PDF** (from `Resume_update/`):

   ```bash
   cd Resume_update
   pdflatex JainamRajput_Resume.tex          # master
   pdflatex tailored/<company>-<role>.tex    # tailored
   ```

---

## Commands cheat sheet

Say these in **Cursor Chat** (Agent):

| Command | What it does |
|---------|----------------|
| **`tailor`** + JD | Parse JD → map to master → show diff-first proposal → wait for approval → write tailored files |
| **`approve`** (or edit requests) | After reviewing diff, generate `tailored/<company>-<role>.tex` |
| **`ingest <filename>`** | Add a new file from `Reference_Materials/` into the Wiki |
| **`lint`** | Check Wiki for contradictions, stale rules, orphan pages |

**Example — tailor with context:**

```
tailor

Company: Databricks
Role: Senior Data Scientist

[paste JD]

Focus: production ML + Spark; de-emphasize frontend work.
```

---

## Project layout

```
Resume/
├── README.md                 ← you are here
├── GUIDE.md                  ← detailed usage (start here if new)
├── .cursor/rules/
│   └── resume-builder.mdc    ← agent behavior (alwaysApply)
├── Reference_Materials/      ← raw guides (immutable)
├── Wiki/
│   ├── index.md              ← catalog
│   ├── rules-extracted.md    ← compiled rulebook (agent reads this)
│   ├── concepts/             ← xyz bullets, ATS, keywords, …
│   ├── roles/                ← data-scientist, ml-engineer, genai-llm-engineer, …
│   └── sources/              ← one page per ingested raw source
└── Resume_update/                ← NOT in git — create locally (see Quick start)
    ├── YourName_Resume.tex       ← MASTER you add (e.g. JainamRajput_Resume.tex)
    ├── tailored/                 ← generated per JD (you create empty dir)
    └── *.pdf                     ← compile output (local only)
```

---

## Hard rules (agent enforces these)

- **One page** — cut content before shrinking fonts below 10pt or margins below 0.4in.
- **ATS-strict** — single column, no icons/images, standard fonts, Jake's macros only.
- **Truthful** — rephrase and reorder only; no invented employers, tools, or metrics.
- **Diff-first** — you always see BEFORE → AFTER before any tailored file is written.
- **Master is sacred** — tailoring copies to `tailored/`; `JainamRajput_Resume.tex` stays intact.

---

## Role playbooks (Wiki)

When the JD matches a role, the agent loads the matching playbook under `Wiki/roles/`:

- `data-scientist.md`
- `ml-engineer.md`
- `genai-llm-engineer.md` (LLM, RAG, agents, evals)
- `data-analyst.md`

See `Wiki/index.md` for the full catalog.

---

## Sharing with friends

Copy this repo (or a fork). After clone, `Resume_update/` will be **missing** — that is intentional.

1. `mkdir -p Resume_update/tailored`
2. Add their master `.tex` under `Resume_update/` (e.g. `TheirName_Resume.tex`).
3. Edit `.cursor/rules/resume-builder.mdc` for their name and master filename — see **GUIDE.md → Sharing**.
4. Nothing under `Resume_update/` should be committed; `.gitignore` keeps resumes and PDFs private.

---

## Prerequisites

| Tool | Required? | Purpose |
|------|-----------|---------|
| [Cursor](https://cursor.com) | **Yes** | Agent + project rules |
| `pdflatex` | For PDF output | Compile `.tex` → `.pdf` |
| Python + `openpyxl` | Optional | Agent reads `Resume Power Packed Resource.xlsx` for verbs/keywords |

---

## License & sources

- Resume **LaTeX template**: [Jake's Resume](https://github.com/jakegut/resume) (MIT).
- `Reference_Materials/` may include third-party guides you obtained separately — treat redistribution carefully; the **Wiki** syntheses are the shareable knowledge layer.

---

**Next:** Open **[GUIDE.md](./GUIDE.md)** for step-by-step setup, tailoring workflow, wiki maintenance, PDF compile, and troubleshooting.
