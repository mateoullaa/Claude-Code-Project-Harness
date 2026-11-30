# Automated checkpointing (opt-in)

Read only when the user asks for automatic commits. It is never part of the default scaffold.
**It commits locally and never pushes**: pushing stays a manual step after the user's OK.

## Order matters

Create these files only **after** `git init` and the first commit (`SKILL.md`, GITHUB step). The `Stop`
hook fires at the end of the very next turn; with no repo it has nothing to commit into.

## `tools/checkpoint.py`

Runs from the `Stop` hook, once per Lead Agent turn (subagent completion is `SubagentStop`, not this).

- Reads the hook JSON from stdin; if `stop_hook_active` is true, exits 0 at once (no loops).
- Commits only when there is a real change: `git diff --quiet` fails **and**, on multi-agent, a task just
  moved to `[x]` in `PROGRESS.md` (on lightweight, a task just got ticked in `docs/plan.md`).
- Stages only files git already tracks (`git add -u`), never a blanket `git add -A`: new files are added
  by the Builder on purpose, and another session's stray files stay out.
- Commit message: `task N: <task title>` taken from the line that changed.
- Prints `Committed locally. Push when the user says OK.`; never runs `git push`.
- UTF-8 reconfigure, `subprocess.run([...], shell=False)`, everything inside `try/except`, and it
  **always exits 0**: a checkpoint failure must never block the session.

## `.claude/settings.json` (merge the entry, never overwrite the file)

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$HOME/.venvs/<project>/Scripts/python.exe\" \"${CLAUDE_PROJECT_DIR:-.}/tools/checkpoint.py\""
          }
        ]
      }
    ]
  }
}
```

## Manual trigger: `.claude/skills/checkpoint/SKILL.md`

```markdown
---
name: checkpoint
description: Force a local checkpoint commit now, without waiting for the Stop hook.
disable-model-invocation: true
---

Run `tools/checkpoint.py` with the venv interpreter; report what it committed, or that there was
nothing to commit. Never push.
```

`disable-model-invocation: true` keeps it user-triggered (`/checkpoint`) only.

## CLAUDE.md additions

The `Stop` hook runs once per turn and `checkpoint.py` makes it a no-op unless a task was just completed;
commits are local and pushing needs the user's OK.
