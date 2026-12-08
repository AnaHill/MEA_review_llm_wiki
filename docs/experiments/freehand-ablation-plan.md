# Freehand ablation: plan (not started)

Status: idea, written 2026-12-08. Nothing here has been run or changed in the harness. Return to it if and when the prose rules of this repository are to be tested.

## Why

Zeng et al. (2026), *Freehand: The Bitter Lesson Comes to Agent Harnesses* (arXiv:2612.02442, https://arxiv.org/html/2612.02442v1), report that a minimal harness (a ~200-word prompt with no prescribed workflow, one bash tool, a model-editable `transcript.json` and a one-line meter for tokens, cost and time) beats first-party harnesses (Claude Code, Codex, Gemini CLI) on frontier models: +5.1 points on average at about half the cost, across Terminal-Bench 4, Terminal-Bench Science, Agents' Last Exam, OSWorld 2.1 and AutomationBench. On lower-tier models the first-party harnesses win by 5–7 points ("For weaker models these presets are a crutch; for frontier models they become a cage"). Ablations attribute most of the gain to removing prescribed workflows and tools. The experiments ran in sandboxed containers, and the authors note that Freehand pairs with OS-level sandboxing and permissions.

What does not carry over: the benchmarks have an automatic grader that decides success. Writing a review has none; a fabricated citation fails no test. In this repository the grader is the check scripts plus the researcher. So the question is not "should the harness go" but "which of its prose rules are still needed with a frontier model".

## Four kinds of instruction (plus one)

The harness has about 4,700 words of instructions: `AGENTS.md` 935, skills `draft` 734, `grill-paper` 725, `grinding` 1,155, `ingest` 834, `lint` 298. They are of different kinds, and Freehand's argument applies to one:

| Kind | Examples | Under Freehand |
|---|---|---|
| **A. Invariants**: what must be true of the result | no invented citations; `raw/` immutable; `main.md` references verbatim copies of `wiki/references.md`; tags from the vocabulary | **Keep.** A specification of the output, not a workflow. |
| **B. Decision rights**: who decides | `notes.md` is the researcher's; only the researcher ticks a claim box; "report and wait"; grill-paper's "decisions are the researcher's" | **Keep.** The researcher is the grader, the role the benchmark grader has for Freehand. |
| **C. Interfaces**: formats read by scripts or by the researcher | log entry heading; the `Checks:` line; the paper page template; the grinding report shape | **Keep, compressed** to schemas. Contracts, not steps. |
| **D. Procedures**: steps and their order | ingest's 10 steps, draft's 7, grinding's 5; the order in which scripts are run | **Cut.** This is what Freehand calls the cage. |
| **E. Incident guards**: rules written as steps after something went wrong | "re-read the whole sentence" (a correction left the start of a sentence saying the opposite); "read the source in full" (a 2D model described as 3D); "re-read the title, Highlights and Abstract" | **Restate as outcome conditions** and, where possible, add a check. Whether the prose is still needed is the open question of the experiment. |

The mechanical checks and hooks (`check.py`, `claim_quotes.py`, `check_abbreviations.py`, the PostToolUse and Stop hooks in `.claude/settings.json`) are not in question. They are model-independent, cheap and judge the output; they are this repository's equivalent of Freehand's meter.

## Estimated changes per file

Total estimate: about 4,700 → 1,800 words, most of it from kind D.

- **AGENTS.md**, ~935 → ~300 words. Layout and the rules of kinds A and B stay, compressed. "Finish with the checks" goes: the Stop hook already enforces it. "Surgical and minimal" stays (decision rights). The tag vocabulary moves to its own file (`docs/tags.md`), since it is data, not an instruction. "Schema evolution" moves to the README.
- **ingest**, 10 steps → a contract. The deliverables stay (page, renamed raw file, reference, index line, log entry with a truthful `Checks:` line, no ERROR from `check.py`), as do the page template, the naming rule and the `.gitignore` note. The step order and tool hints (`render_pdf_pages.py` fallback) go. Verify-first stays as a decision right: create nothing until the researcher names the sources.
- **draft**, 7 steps → a contract. Invariants stay: every claim traces to a wiki paper page or a register item; the claims file is in step; the title, Highlights and Abstract do not contradict a changed claim (kind E, restated as an outcome). The reading order and the script order go. The APA, abbreviation and figure sections are mostly interface and style; about half stays.
- **grinding**, ~1,155 → ~450 words. The report shape stays (the researcher reads it), and so does "never tick a box". The "look in particular for…" list (wording stronger than the source, numbers and conditions, dropped limitations, own inferences, the source disagreeing with itself) is domain knowledge about where errors hide, a lens rather than a workflow: keep it, shortened.
- **grill-paper**: nearly unchanged. It is an interaction protocol with the researcher (rounds, recommendations, waiting), i.e. interface and decision rights.
- **lint**: already ~300 words and close to a contract.

### Draft: minimal AGENTS.md (~280 words)

```markdown
# AGENTS.md

You keep an LLM wiki behind one review paper and draft the paper from it. The researcher curates sources and makes every decision about what the paper claims. How you work is yours to decide; what must be true when you stop is below. `scripts/check.py` and the hooks are your meter: they run after your edits and before you finish, and tell you what is broken.

## What exists
`raw/` sources (immutable; renaming at ingest is the only change) · `wiki/` papers, concepts, `index.md`, `log.md`, `references.md` · `main.md` the paper · `notes.md` the researcher's own · `docs/claims-by-source.md` every claim of `main.md` per source · skills in `.claude/skills/` describe the contract of each operation.

## Must always hold
- Nothing bibliographic or factual without the source behind it. Read sources in full; a summary from an abstract or metadata is not a source summary. If you cannot verify a detail, say so and mark it unverified. This repository has had fabricated author lists and a wholly invented paper.
- Every claim in `main.md` traces to a wiki paper page, or is registered as the author's inference in the claims file.
- `main.md` references are verbatim copies of lines in `wiki/references.md` (APA, issue year).
- Tags come from the vocabulary in `docs/tags.md`; `#` in prose is escaped (`\#CM01`).

## The researcher decides
Never edit `notes.md` or tick a claim box. Ask when relevance or scope is unclear; change nothing beyond the request. Record each decision and its reasons in `wiki/log.md` (`## [YYYY-MM-DD] <type> | <subject>`).
```

### Draft: ingest as a contract

```markdown
# Ingest

**Goal:** a source in `raw/` becomes part of the wiki, with nothing in it that the source does not say.

**Done when:**
- `wiki/papers/<stem>.md` exists in the page format below, and the raw file (and supplements) carry the same stem;
- the reference is in `wiki/references.md`, the index line in `wiki/index.md`, the concept pages it bears on link it;
- the log entry has a `Checks:` line saying truthfully what you read (full text, figures, supplements, authors from page 1, both dates, inconsistencies);
- `check.py` reports no ERROR for it.

**The researcher decides:** which sources to ingest. If asked only to look at new files, report a verdict per file and create nothing.

[page format, naming rule and .gitignore note as now]
```

## The experiment

### Setup

- Branch `exp/freehand-rules` with the minimal instructions (AGENTS.md and skills as contracts). Never merged as such.
- Two git worktrees from the same commit: `baseline` (master's instructions) and `minimal` (the experiment branch).
- In both, remove the test sources' paper pages, reference lines, index lines and log entries, so the agent starts from "a new PDF was added".
- Deny reads of `main.md`, `docs/` and `wiki/log-archive/` in the worktrees' `.claude/settings.json`: otherwise the agent can copy a source's findings from them instead of reading the PDF. Concept pages stay readable, since ingest updates them; their leak is the same for both variants.
- Run headless (`claude -p "ingest raw/<file>.pdf"`), same model, two repetitions per variant (runs are not deterministic).
- Write the results to `docs/experiments/freehand-ablation.md` on master. Bring winning changes to master one at a time, deliberately.

### Things to know before starting

1. **Not every PDF reaches a worktree.** Four files in `raw/` are git-ignored because they are not open access (as of 2026-12-08: `pramudito-2026-ensemble.pdf`, `hu-2026-tft-mea-multimodal.pdf` and its supplement, `clements-2025-aims-poster.pdf`). Copy them by hand, or pick tracked sources.
2. **The gold standard is thinner than it sounds.** No paper page has a `**Checked against source:**` line yet (no wiki grinding done as of 2026-12-08). What is checked: the 245 ticked claims in `docs/claims-by-source.md` (facts checked against the sources, usable to score the generated paper pages), and the known incidents in `docs/lessons.md` (3D versus 2D, a platform described wrongly, invented author lists).
3. **Scoring** can be done by an agent blind to the variant; the final verdict is the researcher's, with spot checks of the largest differences.

### Choosing 3–4 sources

- 1–2 trap sources, where an error has happened before (for example Botti, or Hwang or Dunham if the PDF is tracked);
- 1 long source with a supplement and figures;
- 1 ordinary, straightforward source as a control.

### Measures

Per run: factual errors against the ticked claims and the known incidents; whether the `Checks:` line is true; deliverables complete (`check.py` errors); tokens, cost and time.

### Effort

About an hour of setup (branch, worktrees, removing the sources, deny rules); 4 sources × 2 variants × 2 repetitions = 16 ingest runs; then the blind comparison.

### Expected outcome (a guess, to be tested)

Kinds A, B and C hold up; most of kind D is unnecessary for a frontier model; kind E is the open question, since those guards come from real errors, some made by earlier models.

## Not covered

Only ingest is tested in this plan. Draft and grinding would need their own setup: a draft task with a known answer, and a grinding run on a source with a planted error.
