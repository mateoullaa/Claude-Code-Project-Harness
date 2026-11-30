# Claude Code Project Harness

One Claude Code **Skill** that turns a blank folder into a structured, self-improving
development agent — with a real verification loop, not just a longer system prompt.

Install once. Run `/init-harness` in any new project, forever.

## The problem this solves

Left alone, an agentic coding tool degrades in two predictable ways:

1. **Accuracy compounds downward.** If each unsupervised step is ~90% correct, five
   sequential steps land at ~59% success. Most "vibe coding" sessions fail here.
2. **Context saturates.** As a session grows, instructions buried early get diluted or
   forgotten — the agent gets _worse_, not better, the longer it runs.

This harness addresses both with one mechanism: **deterministic execution + a mandatory
review gate**, not more prompting.

## Why this is a Skill, not a prompt you paste

Claude Code Skills (`~/.claude/skills/<name>/SKILL.md`) are the native way to package
reusable agent behavior — installed once, invoked with `/name`, loaded on demand instead of
pasted every time:

- **Install scope matches the use case.** A personal default for every new project, so it's
  installed at the personal level (`~/.claude/skills/`), not re-copied per repo.
- **Progressive disclosure.** Claude Code reads the name and description at session start;
  the body only loads when `/init-harness` runs, and the `references/` files only load when
  the project actually needs them.
- **One command, not one paste.** `/init-harness` in an empty folder. That's the interface.

## Two footprints, one skill

- **`lightweight` (default)** — one Lead Agent adopts Planner/Builder/Reviewer roles
  sequentially, in the same conversation, with a task list in `docs/plan.md`. No parallel
  subagents, no extra quota cost.
- **`multi-agent`** — chosen when at least two hold: ≥2 weeks of work, multiple modules, an
  independent review is worth it, or roles should run on different models to save quota.
  Planner/Builder/Reviewer become isolated `.claude/agents/*.md` subagents (Opus/Sonnet),
  build state lives in `PROGRESS.md`, and **hooks** stop the Builder from marking its own
  tasks done and the Reviewer from editing anything but `memory.md`. Loaded from
  `references/multi-agent.md`.
- **Automatic checkpoint commits** are opt-in (`references/checkpoint.md`): local commits
  only, never a push.

## How it works

- **Structured intake before any code is written** — six fixed questions, a conditional
  clarification gate for ambiguous or complex projects, and a requirements checklist that
  blocks progress until the intake is actually complete (not just answered).
- **WAT separation** (Workflows / Agents / Tools) — the agent orchestrates, deterministic
  Python scripts execute. Execution isn't left to probabilistic re-guessing on every step.
- **A Reviewer that actually gates progress.** It runs at the end of every task, checks the
  output against a defined success criterion, and blocks advancement on failure.
- **`memory.md` holds failures and corrections only** — in a fixed, greppable format, read
  back at the start of every session. Pass reports stay out, so the lessons stay visible.
- **`init.py` as the gate** — structure, tests (through the project venv), and build-state
  format, checked before any change.
- **Windows-safe defaults** — venv outside synced folders, UTF-8 console output, no
  `shell=True`, source files written with the editor tools, push only with the user's OK.
- **On-demand tool use** — Skills, MCP servers, and document-to-Markdown conversion
  (via [MarkItDown](https://github.com/microsoft/markitdown)) only when a task needs them.

## Installation

```bash
git clone https://github.com/mateoullaa/Claude-Code-Project-Harness.git
mkdir -p ~/.claude/skills
cp -r Claude-Code-Project-Harness/init-harness ~/.claude/skills/init-harness
```

Copy the whole folder: `SKILL.md` reads its `references/` from
`~/.claude/skills/init-harness/references/`.

## Usage

1. Open a new, empty project folder and start Claude Code (`claude`).
2. Run `/init-harness` (optionally with a one-line project description as an argument).
3. Answer the intake questions. No file is created until you approve the proposed structure.

## Repository structure

```
Claude-Code-Project-Harness/
├── README.md
├── CHANGELOG.md
├── init-harness/
│   ├── SKILL.md                 # intake, lightweight footprint, rules
│   └── references/
│       ├── multi-agent.md       # subagents, PROGRESS.md, state tools, guard hooks
│       └── checkpoint.md        # opt-in local auto-commits
└── .gitignore
```

## Status

v2.0.0. The v1 skills ran against two real projects (`llm-wiki` on the subagent variant,
`desktop-hands-mcp` on the lightweight one). Every v2 fix traces to a failure logged there;
the evidence is in `CHANGELOG.md`.

## Design log

Every non-trivial decision — why sequential roles by default, when subagents pay off, why
`init.py` over `init.sh`, why the review loop writes to `memory.md` instead of the human — is
documented with its reasoning in `CHANGELOG.md`, not just its outcome.
