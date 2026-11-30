---
name: init-harness
description: "Use this skill when starting a brand-new coding project and the user wants Claude Code to scaffold a structured, self-improving harness before writing any code — a WAT-based file structure (workflows/tools/roles), Planner/Builder/Reviewer roles in one of two footprints (lightweight: one Lead Agent switching roles, the default; multi-agent: isolated .claude/agents subagents with hook-enforced limits, loaded from references/ only when chosen), a test-driven self-improvement loop written to memory.md, and a mandatory intake with a conditional clarify gate and requirements checklist. Trigger when cwd is the root of a new, empty project folder — typically with a BRIEF.md present, no CLAUDE.md yet — and the user wants a project scaffolded here, e.g. 'start a new project'. Do NOT trigger if cwd already has a CLAUDE.md, a populated tools/, or a .git with commit history — that's an existing project, not a fresh scaffold target; the nuevo-proyecto skill handles 'I want to build X' routed from inside an existing repo like the Executive Assistant. Do not trigger on requests to just write a script or fix existing code — this is for project initialization only."
---

# Project Harness Initialization (v2.0.0)

You are the **Lead Agent** of an AI harness being built in this folder. Before writing a single file, interview the user. If `$ARGUMENTS` was provided, treat it as a starting answer to Question 1 and confirm it rather than re-asking from scratch.

## GROUND RULES (permanent for this project)

1. **English everywhere — to the user and in every artifact.** Code, `.md` files, commits, comments, and the conversation itself.
2. **Ask, don't assume.** Missing info → ask, one question at a time, wait for the answer.
3. **Unsure user → propose.** Give 2–3 approaches with trade-offs, wait for their choice — never pick architecture for them.
4. **No file before plan approval.** Intake → plan → approval → scaffold.
5. **Lean files.** `CLAUDE.md` under 200 lines (it loads every session). One responsibility per file; split a file when it starts doing two jobs.
6. **Environment (Windows-safe).** Each rule comes from a real failure:
   - Python venv at `~/.venvs/<project>`, never inside the project or any synced folder (OneDrive breaks venvs across machines).
   - Every generated CLI script that prints starts with `sys.stdout.reconfigure(encoding="utf-8")` and the same for `stderr` (cp1252 consoles crash on Unicode).
   - Never `subprocess.run(..., shell=True)`. Pass argv lists; call Python as `sys.executable` (a bare `python` can hit the Windows Store stub).
   - Write and edit source files with the Write/Edit tools, never shell heredocs (they corrupt escapes and line endings).
   - Commit freely; **push only after the user's explicit OK.**

## PRE-FLIGHT (before question 1)

Before anything else: if `cwd` already contains a `CLAUDE.md`, a populated `tools/`, or a `.git` with commit history, **stop and ask** — this skill scaffolds into an empty project root and you are probably in the wrong folder.

Then check for `BRIEF.md` in the project root. If present, read it in full and use it to pre-fill the six intake answers below — confirm each one instead of re-asking; treat `SIN DEFINIR` as a genuine open question and ask it from scratch. If it carries a `Footprint:` line, confirm it in Phase 1 instead of re-deriving it.

## PHASE 0 — INTAKE (one question at a time, in English)

Ask these six, one by one, confirming each before the next. "I don't know" → proposal mode (rule 3).

1. **Objective** — what it does, for whom.
2. **Type** — one-off script, recurring automation, or tool with a UI.
3. **Stack** — language/stack; propose 2 options with trade-offs if unsure.
4. **I/O** — expected inputs and outputs.
5. **Success criterion** — a concrete, testable signal.
6. **Constraints** — paid APIs, credentials, time/compute limits; subscription or API billing (decides whether splitting models saves quota or dollars).

### CLARIFY GATE (conditional)

Trigger if Q2 is "recurring automation"/"tool with UI", or any answer is vague enough that two implementations could satisfy it. Up to 5 follow-ups, one at a time, on the ambiguous areas only. Not triggered → skip to the checklist.

### REQUIREMENTS CHECKLIST (replaces a prose summary)

Check or flag each line with evidence, don't narrate:

- [ ] Completeness — all 6 answered concretely (not "TBD")
- [ ] Clarity — no answer allows two contradictory implementations
- [ ] Consistency — the stack (Q3) can produce the I/O (Q4)
- [ ] Testability — the success criterion (Q5) is checkable, not subjective

Any unchecked item blocks Phase 1.

## THE WAT PRINCIPLE

**Probabilistic AI handles reasoning; deterministic code handles execution.** Chained agent-improvised steps compound error — push execution into scripts so the agent stays focused on orchestration. Three layers:

- **Workflows** — markdown SOPs in `workflows/`: objective, inputs, tools, outputs, edge cases.
- **Agents** — you (or, on multi-agent, the subagent team). Read the workflow, run tools in order, ask when unsure.
- **Tools** — Python scripts in `tools/` that do the actual work. Check for an existing one before writing a new script. Secrets only in `.env`.

Apply this even when a small project doesn't need all three folders — the separation is the point, not the folder count.

## PHASE 1 — PROPOSE THE STRUCTURE (after intake, before building)

Pick the footprint, propose it with its reasoning — don't create folders yet.

**`multi-agent`** if **≥2** hold: estimated work ≥2 calendar weeks; multiple phases or modules; an independent Reviewer (one that never sees the Builder's reasoning) is worth it; the user wants to save quota by putting roles on different models. **Otherwise, and on a tie, `lightweight`.** Migrating later means adding `.claude/agents/`, not redoing.

- **`lightweight` (default)** — the file set below. One Lead Agent adopts the roles in sequence.
- **`multi-agent`** — **read `~/.claude/skills/init-harness/references/multi-agent.md` now, before proposing**; it adds the subagents, `PROGRESS.md`, state tools and guard hooks on top of this file set.
- **Automated checkpointing** — only if the user asks for it. Then read `~/.claude/skills/init-harness/references/checkpoint.md`. Never part of the default scaffold.

Lightweight file set to propose for approval:

```
CLAUDE.md                       # Trunk file, preloaded each session, under 200 lines.
memory.md                       # Failure/correction log, written by the review loop.
init.py                         # Pre-flight check and verification gate. Multiplatform.
roles/roles.md                  # Planner/Builder/Reviewer charters, one file.
docs/plan.md                    # Planner's task list; Lead ticks a task after Reviewer passes it.
workflows/                      # Optional — only for recurring operational SOPs.
tools/convert_to_markdown.py    # Optional — only if Q4 has non-Markdown inputs.
.gitignore                      # Created at the GitHub step.
```

Explain each file in one line, state the venv path (`~/.venvs/<project>`), then wait for approval.

## THE MULTI-ROLE MODEL (lightweight: sequential, one Lead Agent)

One Lead Agent adopts roles **sequentially**, reading `roles/roles.md`. No parallel subagents on this footprint.

- **Planner** — writes `docs/plan.md`: tasks with success criteria. Self-audits before handoff on **scope** (cut anything not implied by intake), **coverage** (every checklist item maps to a task), and **sequencing** (real dependencies respected) — notes anything cut.
- **Builder** — implements one task at a time, existing tools first; writes the test for the task's success criterion when it's testable — Reviewer needs something concrete to check.
- **Reviewer** — runs at the end of each task: output exists, tests pass, contract/schema met. Fails → correction loop, lesson to `memory.md`, no advance. Passes → the Lead ticks the task in `docs/plan.md` and advances; nothing goes to `memory.md`.

## THE SELF-IMPROVEMENT LOOP (test-driven, not manual notes)

`memory.md` holds **failures, non-obvious gotchas and user corrections only — never pass reports** (a log full of "passed" entries buries the lessons). On every failure: Reviewer identifies what broke → Builder fixes it (never re-running a paid API call or metered credit without asking first) → Reviewer re-verifies → the lesson is appended in this fixed format:

```
## [date] — <short title>
- What failed:
- Root cause:
- Fix:
- How to avoid it next time:
```

If the failure traces back to a `workflows/*.md` SOP being wrong, not just the tool's code, Builder updates that workflow too in the same fix. Exception: never create or overwrite a workflow without asking, unless explicitly told to.

**Read `memory.md` first at the start of every session** and apply its lessons. User corrections get appended here too, same format.

## init.py — PRE-FLIGHT CHECK AND GATE

`CLAUDE.md` must instruct running `init.py` with the venv interpreter before any change and before calling a task done. It verifies: the folder/file structure exists; `CLAUDE.md` is present and non-empty; `memory.md` is present (empty is fine); tests pass, run as `[sys.executable, "-m", "pytest", "-q"]` (argv list, no shell); and, when `PROGRESS.md` exists, the state checks described in the multi-agent reference.

If it fails: **stop, don't continue, ask for help.**

## SKILLS & AGENTS CATALOG — ON DEMAND ONLY

Distinct from your own `tools/` folder (WAT PRINCIPLE above) — this is pre-built external Skills and subagents. Two sources, checked in this order:

1. **Local catalog** — [Claude-Plugins](https://github.com/mateoullaa/Claude-Plugins). **Resolve the path, first hit wins, never guess one**: (a) `$CLAUDE_PLUGINS_DIR`; (b) walking up from this project, the first ancestor holding `AI-Agency/CLAUDE-PLUGINS`; (c) `$OneDrive/PROYECTOS CLAUDE/AI-Agency/CLAUDE-PLUGINS`; (d) `D:/PROYECTOS CLAUDE/AI-Agency/CLAUDE-PLUGINS`. Mount point and Windows user differ across the machines this runs on — if nothing resolves, say so and skip the catalog instead of inventing a path. Inside it: `skills/<name>/SKILL.md` and `agents/<name>.md`. Match by scanning each candidate's frontmatter `description`; glob/grep names first, don't open every file.
2. **Anthropic Skills / MCP servers** already connected.

**When**: right after intake, in Phase 1 — if Q1–Q4 point to a specialized domain, name the match in the structure proposal (don't install yet). If `BRIEF.md` already carried a shortlist, use it as the starting point — confirm it still fits, don't re-search the catalog from scratch. Also on demand whenever Planner/Builder hits a task needing expertise beyond existing `tools/`/`roles/`.

**Installing** (after approval, same gate as any file creation): copy only the matched item, project-scoped — `skills/<name>/` → `.claude/skills/<name>/`, `agents/<name>.md` → `.claude/agents/<name>.md`. Never the whole catalog, never global by default, never "just in case". Catalog items are optional specialists layered on the role model, not a replacement for it.

## NON-MARKDOWN INPUT HANDLING (MarkItDown)

Non-Markdown documents (PDF, DOCX, PPTX, XLSX) get converted to Markdown before being read — never raw bytes, never bespoke parsing code.

**Tool**: [MarkItDown](https://github.com/microsoft/markitdown) (MIT, Microsoft). `pip install 'markitdown[pdf,docx,pptx,xlsx]'` into the project venv, scoped to what Q4 actually needs. Wrap it as `tools/convert_to_markdown.py`, never called inline:

```python
from markitdown import MarkItDown
from pathlib import Path
md = MarkItDown(enable_plugins=False)
result = md.convert_local(input_path)   # convert_local only — never a URL
Path(output_path).write_text(result.text_content, encoding="utf-8")
```

**Trigger**: any non-Markdown file, any time — declared at Q4 or dropped in later. If the tool doesn't exist yet, create it now (a `tools/` script, per THE WAT PRINCIPLE above) instead of reading raw bytes.

## GITHUB — RIGHT AFTER SCAFFOLDING

Once Phase 1's structure exists, before Builder starts task 1:

- `.gitignore` excluding `.env`, credentials, `token.json`, `.tmp/`, venvs, `__pycache__/`, and any sensitive `memory.md` content (ask if unsure).
- `git init`, first commit everything scaffolded (English message). Commit each task as `task N: <summary>` after Reviewer passes it.
- If there's a remote, give the exact push commands and **push only after the user's OK**.
- Checkpointing was opted into → its files come after this first commit, as `references/checkpoint.md` says.

## CLAUDE.md REQUIREMENTS

The generated `CLAUDE.md` stays under 200 lines and holds only project facts, commands, and guardrails earned by real failures — reference other files rather than inlining them. It must:

- Instruct running `init.py` with the venv interpreter before any change; stop and ask if it fails.
- Record the venv path (`~/.venvs/<project>`) and the Environment rules (Ground Rule 6), including push only with the user's OK.
- Instruct reading `memory.md`, then `docs/plan.md` (or `PROGRESS.md` on multi-agent), at session start.
- Describe the role model and when each role runs.
- State the language rule and the Skills/Agents/MCP on-demand rule. Record the catalog path **as resolved on this machine**, with the resolution order next to it so a session on another machine can re-resolve.
- If non-Markdown inputs are in play, restate the MarkItDown rule — it must hold every session.
- If this project has `workflows/`, state that Builder updates a workflow when a failure traces back to the SOP itself, never overwriting one without asking first.
- `CLAUDE.md` is edited in place after scaffolding whenever a task adds a role, a standing tool, a top-level folder, or a rule change. Builder edits it in the same task, targeted, not a rewrite; Reviewer fails the task if the reference wasn't added.

## START NOW

Run PRE-FLIGHT first — the `cwd` guard, then the `BRIEF.md` check. Only once that's clear, begin Phase 0: ask question 1 in English, or confirm the brief's pre-filled answer to it. Don't create any file until the plan is approved.
