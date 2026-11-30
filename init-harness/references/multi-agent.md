# Multi-agent footprint

Read only when Phase 1 picks `multi-agent`. Everything in `SKILL.md` still applies; this file adds what
changes when Planner/Builder/Reviewer run as isolated subagents instead of one Lead Agent switching roles.
The Lead Agent never adopts their hats: it invokes them with the Agent tool and relays results.

## Extra files (on top of the lightweight set; `roles/roles.md` and `docs/plan.md` are replaced)

```
.claude/agents/planner.md       # model: opus, read-only.
.claude/agents/builder.md       # model: sonnet, guard hooks.
.claude/agents/reviewer.md      # model: sonnet, guard hook, sole writer of memory.md.
PROGRESS.md                     # Build state, fixed line format.
tools/get_context.py            # Task-scoped memory/progress lookup.
tools/update_progress.py        # The only way PROGRESS.md state changes.
tools/guard_builder.py          # PreToolUse hook: Builder can't mark done or edit PROGRESS.md.
tools/guard_reviewer.py         # PreToolUse hook: Reviewer edits only memory.md.
archive.md                      # Old memory.md entries, created on demand by init.py.
```

## Models and retry ladder

| Subagent | Model | Runs | Why |
|---|---|---|---|
| Planner | opus | once per plan | One-time, highest-leverage call |
| Builder | sonnet | once per task | Runs per task; quota is the binding limit |
| Reviewer | sonnet | once per task | Sole gate before memory.md / PROGRESS.md |

**Never over-provision a model:** ask "does this task need this much reasoning?", not "would more help".
**Retry ladder, same task:** fail once → Builder retries with the concrete failure in its prompt. Fail
twice → the Lead may ask the user for one-off permission to re-run that call on Opus. Fail three times →
**STOP**, ask the user. Never re-run a paid API call without asking.

## Orchestration flow

1. **Planner** runs once: tasks with success criteria, a stable `task-id`, a `scope: <name>` tag, and
   `depends-on: <task-id>|none`; self-audits scope, coverage and sequencing. It reads `memory.md` in full.
   It writes nothing; the Lead transcribes its list into `PROGRESS.md`.
2. **Builder**, per task: first action `get_context.py <task-id>`; then `update_progress.py <task-id>
   in-progress` (sequential tasks only, see Worktrees). Implements, existing tools first, and **writes
   the test for the success criterion** when testable.
3. **Reviewer**, one call at a time (concurrent writers to `memory.md` would race): first action
   `get_context.py <task-id>`; a task passes only when the output exists on disk, its test exits 0, and
   the contract is met. It verifies from disk, never from the handoff prompt.
4. Fail → retry ladder; Reviewer appends the lesson to `memory.md` (failures and corrections only).
5. Pass → Reviewer's **last action**: `update_progress.py <task-id> done -- <test argv>` (or `--no-test`
   only if Planner marked the task untestable). The Lead commits `task N: <summary>`.

The Lead never hand-summarizes `memory.md` into a prompt; it passes the task description and `task-id`.

## Hook-enforced limits

Matchers match tool names only, so each check lives in a script that reads the hook JSON from stdin.
Exit 2 blocks the call and stderr is shown to the subagent. File paths arrive absolute (backslashes on
Windows). Project-level subagent hooks run only after the folder's workspace-trust dialog is accepted.
The Reviewer's `Bash` can still write files: the hooks **reduce** the risk of self-certification (seen in
production: Builders marking their own tasks done), they don't close it. Reviewer charters still say it.

Subagent frontmatter (keys per the Claude Code subagents docs; `<project>` is the venv name):

```yaml
# .claude/agents/builder.md
---
name: builder
description: Implements one PROGRESS.md task and writes its test. Invoked by the Lead per task.
model: sonnet
tools: Read, Edit, Write, Glob, Grep, Bash
maxTurns: 40
hooks:
  PreToolUse:
    - matcher: "Bash|Edit|Write"
      hooks:
        - type: command
          command: '"$HOME/.venvs/<project>/Scripts/python.exe" "${CLAUDE_PROJECT_DIR:-.}/tools/guard_builder.py"'
---
```

Planner: `model: opus`, `tools: Read, Glob, Grep`, no hooks. Reviewer: `model: sonnet`,
`tools: Read, Edit, Glob, Grep, Bash` (no `Write`), the same hook block on `matcher: "Edit|Write"`
calling `guard_reviewer.py`. Each body is the role charter above.

```python
# tools/guard_builder.py — blocks "update_progress.py ... done" and any edit to PROGRESS.md
import json, re, sys
sys.stderr.reconfigure(encoding="utf-8")
data = json.load(sys.stdin)
tool, inp = data.get("tool_name", ""), data.get("tool_input") or {}
if tool == "Bash" and re.search(r"update_progress\.py\b.*\bdone\b", inp.get("command", "")):
    sys.exit(print("Builder can't mark a task done; the Reviewer does.", file=sys.stderr) or 2)
if tool in ("Edit", "Write"):
    name = inp.get("file_path", "").replace("\\", "/").rsplit("/", 1)[-1]
    if name.lower() == "progress.md":
        sys.exit(print("PROGRESS.md changes only through update_progress.py.", file=sys.stderr) or 2)
sys.exit(0)
```

```python
# tools/guard_reviewer.py — the Reviewer may edit only <project root>/memory.md
import json, os, re, sys
sys.stderr.reconfigure(encoding="utf-8")
def rel_to_root(path):
    norm = lambda s: s.replace("\\", "/").rstrip("/")
    path, root = norm(path), norm(os.environ.get("CLAUDE_PROJECT_DIR") or os.getcwd())
    if not re.match(r"^([A-Za-z]:)?/", path):
        return path.removeprefix("./")
    if path.lower().startswith(root.lower() + "/"):
        return path[len(root) + 1:]
    return None
data = json.load(sys.stdin)
inp = data.get("tool_input") or {}
if (rel_to_root(inp.get("file_path", "")) or "").lower() != "memory.md":
    sys.exit(print("Reviewer may edit memory.md only.", file=sys.stderr) or 2)
sys.exit(0)
```

## Parallel Builders in worktrees

Tasks with `depends-on: none` may fan out as parallel Builder calls with `isolation: worktree` passed for
that invocation. **Ask the user before the first fan-out**: parallel calls drain the usage window in a
burst. Rules:

- Commit the main tree first: worktrees branch from the default branch (unless `worktree.baseRef` is
  `"head"`), so uncommitted work is invisible to them.
- The Lead marks every fanned-out task `in-progress` in the main tree **before** spawning. Worktree
  Builders never run `update_progress.py`; `PROGRESS.md` is written only in the main tree.
- When a Builder finishes, the Lead finds its branch with `git worktree list`, merges it into the main
  tree, and only then runs the Reviewer and `update_progress.py done`. Reviewing an unmerged worktree
  means reviewing code that isn't there.
- Sequential tasks run in the main tree, where the Builder marks its own `in-progress`.

The bundled `/batch` skill also fans out edits, but each of its subagents publishes its change (usually
as a pull request); don't use it without the user's OK to push.

## PROGRESS.md and the state tools

States: `[ ]` pending · `[~]` in progress · `[x]` done and verified. Fixed format, one line per task:

```
[ ] T5 (scope: auth, depends-on: T3) — Add login endpoint
```

Both tools start with the UTF-8 reconfigure (Ground Rule 6) and never use `shell=True`.

- **`get_context.py <task-id> [--include-archive]`**: looks up the task in `PROGRESS.md` (missing →
  clear error, exit ≠ 0), prints its raw line, then the `memory.md` entries whose `Scope:` matches (none →
  says so explicitly, never silent output). `--include-archive` also searches `archive.md`.
- **`update_progress.py <task-id> in-progress`**: informational marker flip.
- **`update_progress.py <task-id> done -- <argv...>`** (or `--no-test`): the test command comes after
  `--` as an argv list, runs with `shell=False`, and a leading `python` is replaced with
  `sys.executable`. Only a real exit 0 of that run writes `[x]`; anything else leaves `PROGRESS.md`
  untouched and exits ≠ 0. The argv must be the test Builder wrote for this task's success criterion,
  not one chosen in the moment. If the test would call a paid API, mock it or use `--no-test` with a note.

`memory.md` entries on this footprint carry a `- Scope: <tag>` line matching the task's scope, so
`get_context.py` can filter by exact match.

## init.py additions

- Check `.claude/agents/` and `PROGRESS.md` exist; every `PROGRESS.md` line matches the fixed format; every
  `memory.md` entry has a `Scope:` line. A mismatch → stop and ask (it silently breaks `get_context.py`).
- **Auto-archiving**: past ~15 entries, move the oldest `memory.md` entries to `archive.md`, except entries
  whose scope matches a task still `[ ]` or `[~]`. A normal step, not a failure.

## CLAUDE.md additions

The team, model per role and why (one line each), the parallel-fan-out gate, the retry ladder's hard stop,
"never over-provision a model", and that Builder/Reviewer start with `get_context.py <task-id>`.
