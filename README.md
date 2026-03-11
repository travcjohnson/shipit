# shipit

End-to-end development orchestration for Claude Code. Branch, implement, verify, review, ship — auto-sized to your task.

## Install

```bash
npx skills add travcjohnson/shipit
```

## What it does

`/shipit` takes a task description and runs the full development lifecycle:

```
SIZE → PRE-FLIGHT → UNDERSTAND → IMPLEMENT → VERIFY → SIMPLIFY → SECURITY → SHIP
```

It **auto-adapts depth to complexity** — a typo fix skips review agents and ships fast; a 15-file feature gets planning, 3-agent code review, and security scanning.

### Size Tiers

| Size | Files | Pipeline |
|------|-------|----------|
| **MICRO** | 1-2 | Pre-flight → Implement → Verify → Ship |
| **STANDARD** | 3-8 | Full pipeline (all 8 phases) |
| **LARGE** | 8-20 | Plan first, decompose into subtasks |
| **EPIC** | 20+ | Escalate to team/autopilot workflows |

### Key Features

- **Branch isolation** — every task gets its own branch, worktrees for parallel work
- **Compaction-resilient** — checkpoints after each phase so context loss doesn't lose progress
- **Auto security gates** — scans diff for auth/credential/injection signals, triggers review only when needed
- **3-agent code review** — parallel passes for reuse, quality, and efficiency
- **Evidence-based** — shows test/lint/type-check output, never just claims "it passes"

## Usage

```
/shipit Fix the login crash when session expires
/shipit Add CSV export to the admin users page
/shipit Refactor the auth module to use JWT
```

## Principles

1. Never break what works — verify before and after
2. Simplest approach first — fix > hide, simple > clever
3. Evidence over claims — show output, not assertions
4. Right-sized effort — don't burn tokens on a one-liner

## License

MIT
