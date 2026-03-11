---
name: shipit
description: End-to-end development orchestration — branch, implement, verify, review, ship. Auto-sizes to task complexity (micro/standard/large/epic). Use when you need to take a task from description to merged PR with full quality gates. Triggers on "shipit", "ship it", "dev ship", "build and ship", "implement and merge", or when given a task that should go through the complete development lifecycle.
metadata:
  author: travisjohnson
  version: "1.0.0"
  argument-hint: "<task description>"
---

# ShipIt: End-to-End Development Orchestration

Takes a task description and executes the full development lifecycle: sizing, branch isolation, implementation, verification gates, code review, and PR creation. **Auto-adapts depth to task complexity** — a 2-line fix skips review agents; a 50-file feature escalates to planning tools.

## Usage

```
/shipit Fix the login page crash when session expires
/shipit Refactor auth module to use new session types
/shipit Add CSV export feature to the admin dashboard
```

Arguments:
- **task description** (required): What to build/fix. Can be a single task or a list of related changes.

## Principles

1. **Never break what works** — verify before and after every change
2. **Incremental and verifiable** — each commit should be independently deployable
3. **Evidence over claims** — show test output, not "tests pass"
4. **Simplest approach first** — fix > hide, simple > clever, existing patterns > new ones
5. **Clean isolation** — every task gets its own branch, no cross-contamination
6. **Right-sized effort** — don't spend $3 in agent tokens on a 2-line fix

## Workflow Phases

```
┌─────────────────────────────────────────────────────────────────┐
│                     SHIPIT PIPELINE                              │
│                                                                  │
│  0. SIZE ──► 1. PRE-FLIGHT ──► 2. UNDERSTAND ──► 3. IMPLEMENT   │
│                                                       │          │
│  7. SHIP ◄── 6. SECURITY ◄── 5. SIMPLIFY ◄── 4. VERIFY ◄┘      │
│                                                                  │
│  Phase depth adapts to task size (see Phase 0).                  │
│  Checkpoint after each phase for compaction resilience.          │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 0: SIZE (Task Complexity Detection)

**Gate: Size category determined, pipeline depth configured**

Before any work begins, classify the task to set pipeline depth:

```
┌─────────────────────────────────────────────────────────────────┐
│  SIZING HEURISTICS                                              │
│                                                                  │
│  Keywords:          "fix bug", "typo", "rename" → MICRO         │
│                     "add feature", "refactor" → STANDARD         │
│                     "redesign", "new module" → LARGE             │
│                     "rewrite", "migrate", "new system" → EPIC    │
│                                                                  │
│  File estimate:     Quick grep/explore to count affected files   │
│                                                                  │
│  User signal:       "quick fix" forces MICRO                     │
│                     "big feature" forces LARGE+                  │
│                                                                  │
│  ┌──────────┬───────┬───────────────────────────────────────┐    │
│  │ Size     │ Files │ Pipeline Depth                        │    │
│  ├──────────┼───────┼───────────────────────────────────────┤    │
│  │ MICRO    │ 1-2   │ Pre-flight → Implement → Verify →    │    │
│  │          │       │ Ship                                  │    │
│  │          │       │ SKIP: Understand, Simplify, Security  │    │
│  │          │       │ Budget: 1 commit, 0 agents            │    │
│  ├──────────┼───────┼───────────────────────────────────────┤    │
│  │ STANDARD │ 3-8   │ Full pipeline (all phases)            │    │
│  │          │       │ Simplify: 3-agent code review         │    │
│  │          │       │ Security: auto-detect trigger          │    │
│  │          │       │ Budget: 1-2 commits, 1 PR             │    │
│  ├──────────┼───────┼───────────────────────────────────────┤    │
│  │ LARGE    │ 8-20  │ Plan FIRST, then decompose            │    │
│  │          │       │ into STANDARD subtasks                │    │
│  │          │       │ Run shipit per subtask                │    │
│  │          │       │ Budget: 1 PR per subtask              │    │
│  ├──────────┼───────┼───────────────────────────────────────┤    │
│  │ EPIC     │ 20+   │ ESCALATE — shipit can't handle       │    │
│  │          │       │ Use autopilot or team orchestration   │    │
│  │          │       │ Report: "Task too large for shipit"   │    │
│  └──────────┴───────┴───────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

**Announce the sizing decision:** Tell the user which size was detected and what phases will run. Example: "Sized as STANDARD (5 files). Running full pipeline."

### Phase 0.5: CHECKPOINT (After Every Phase)

**Write a checkpoint after each phase completes** for compaction resilience. Use your notepad, TODO system, or any persistent scratch mechanism available:

```
shipit checkpoint:
  task: <description>
  size: STANDARD
  branch: fix/login-crash
  completed: [PRE-FLIGHT, UNDERSTAND, IMPLEMENT]
  current: VERIFY
  files_changed: [path/to/file1.ts, path/to/file2.tsx]
  next: SIMPLIFY
```

**On resume after compaction:** Read checkpoint → skip completed phases → continue from `current`.

### Phase 1: PRE-FLIGHT (Branch Isolation)

**Gate: Clean branch from latest main**

```
┌─────────────────────────────────────────────┐
│  1. git branch --show-current               │
│  2. git status (check for dirty state)      │
│  3. Infer branch name from task description │
│     - Bug fix → fix/<description>           │
│     - Feature → feat/<description>          │
│     - Refactor → refactor/<description>     │
│  4. git fetch origin main                   │
│  5. git checkout -b <branch> origin/main    │
│  6. If dirty/wrong branch → worktree        │
└─────────────────────────────────────────────┘
```

**Rules:**
- NEVER work on `main`
- If uncommitted changes exist for a different task, stash or worktree
- Branch name inferred from task — never ask the user

### Phase 2: UNDERSTAND (Read Before Write)

**Gate: Can articulate what files change and why**
**SKIP for MICRO** — go straight to implement.

Depth adapts to size:

```
┌──────────┬──────────────────────────────────────────┐
│ MICRO    │ SKIP (read target file inline)           │
│ STANDARD │ Read target files + 1 layer of imports   │
│          │ Analyze root cause for bugs              │
│ LARGE    │ Explore to map full surface area         │
│          │ Plan and decompose before implementing   │
└──────────┴──────────────────────────────────────────┘
```

1. Read files that will be modified (bounded by size tier)
2. Trace the call chain (page → component → service → data layer)
3. Identify the root cause (for bugs) or insertion points (for features)
4. Check for existing patterns to follow (search adjacent code)
5. State the approach in 1 sentence before writing any code

**Rules:**
- Never propose changes to code you haven't read
- For bugs: find the actual issue, don't hide/disable the broken thing
- If approach touches >3 files or adds new abstractions, pause and confirm

### Phase 3: IMPLEMENT (Make Changes)

**Gate: All changes compile and follow existing patterns**

1. Make changes following existing codebase patterns
2. Keep changes minimal — only what's needed for the task
3. After each file edit, mentally verify it compiles
4. No over-engineering: no extra error handling, no feature flags, no "while we're here" cleanup

**Rules:**
- Follow the project's existing architecture and conventions
- If the project uses i18n, never hardcode user-facing strings
- If the project has a domain/service layer, route through it (not raw DB calls from UI)
- Resolve all type errors and lint errors immediately
- Never add lint-disable comments or modify lint config

### Phase 4: VERIFY (Quality Gates)

**Gate: All checks pass with zero errors**

Run verification in this order (type errors cause cascading failures):

```
┌─────────────────────────────────────────────┐
│  1. Type check (tsc --noEmit or equivalent) │
│     └─ If fails: fix type errors, re-run    │
│  2. Lint (project linter)                   │
│     └─ If fails: fix lint errors, re-run    │
│  3. Tests (project test runner)             │
│     └─ If fails: determine if your change   │
│        broke it or pre-existing, fix either  │
└─────────────────────────────────────────────┘
```

**Run lint and tests in parallel** (they're independent) after type check passes.

**Rules:**
- All checks must pass before proceeding
- If a test fails, investigate whether it's from your changes or pre-existing
- Never skip or disable failing tests
- Run the full test suite, not just files you changed

### Phase 5: SIMPLIFY (Code Review)

**Gate: No actionable findings remain**
**SKIP for MICRO** — go straight to ship.

Launch three parallel review passes on the git diff:

```
┌─────────────────────────────────────────────┐
│  Review Pass 1: CODE REUSE                  │
│  - Existing utilities that replace new code │
│  - Duplicated functionality                 │
│                                             │
│  Review Pass 2: CODE QUALITY                │
│  - Redundant state or computation           │
│  - Copy-paste, leaky abstractions           │
│                                             │
│  Review Pass 3: EFFICIENCY                  │
│  - Hot-path bloat, missed concurrency       │
│  - Memory leaks, N+1 patterns              │
└─────────────────────────────────────────────┘
```

Use a `/simplify` skill if available, or run the three review passes using subagents or inline analysis.

**Iteration budget:** Run simplify at most ONCE. After fixes, re-run Phase 4 verify gates only (no re-simplify). If verify fails after simplify fixes, debug directly — do not loop.

### Phase 6: SECURITY CHECK (Auto-Triggered Gate)

**SKIP for MICRO.** For STANDARD+, auto-detect whether security review is needed.

```
┌─────────────────────────────────────────────────────────────────┐
│  AUTO-TRIGGER: Scan changed file paths and diff for signals     │
│                                                                  │
│  File path signals:                                              │
│  - auth/, session, middleware, guard, proxy                      │
│  - api/, route, endpoint, webhook, callback                     │
│                                                                  │
│  Content signals (in diff):                                      │
│  - password, token, secret, key, credential, cookie              │
│  - sql, query, raw, exec, eval, innerHTML, dangerouslySet       │
│  - redirect, cors, origin, permission, role                     │
│                                                                  │
│  If ANY signal matched → run a security review                   │
│  If NO signals → skip (log: "No security signals detected")     │
│                                                                  │
│  Fix any findings rated HIGH or CRITICAL before shipping.        │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 7: SHIP (Commit, Push, PR)

**Gate: PR created with passing CI**

```
┌─────────────────────────────────────────────┐
│  1. git add <specific files> (never -A)     │
│  2. git commit with descriptive message     │
│     - feat/fix/refactor prefix              │
│     - "why" not "what" in message body      │
│     - Co-Authored-By trailer                │
│  3. git push -u origin <branch>             │
│  4. gh pr create                            │
│     - Title: short, under 70 chars          │
│     - Body: Summary bullets + Test plan     │
│  5. Report PR URL to user                   │
│  6. Clean up worktree if used               │
└─────────────────────────────────────────────┘
```

**PR body format:**
```markdown
## Summary
- <1-3 bullet points describing what and why>

## Test plan
- [x] Types: type check passes
- [x] Lint: 0 warnings
- [x] Tests: all pass (N tests)
- [ ] Manual: <specific things to verify>
```

## Size-Specific Pipeline Summary

```
┌────────────────────────────────────────────────────────────────────┐
│                                                                    │
│  MICRO (1-2 files)                                                │
│  Pre-flight → Implement → Verify → Ship                           │
│  Fast, 0 agents, 1 commit                                         │
│                                                                    │
│  STANDARD (3-8 files)                                             │
│  Pre-flight → Understand → Implement → Verify →                   │
│  Simplify → Security(auto) → Ship                                 │
│  Full pipeline, 3-4 review agents, 1-2 commits                    │
│                                                                    │
│  LARGE (8-20 files)                                               │
│  Plan → decompose into N subtasks →                               │
│  [shipit STANDARD] × N → N PRs                                    │
│  Uses planning + per-subtask pipeline                              │
│                                                                    │
│  EPIC (20+ files)                                                 │
│  ESCALATE to autopilot or team orchestration                      │
│  shipit reports: "Task exceeds single-dev scope"                  │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

## Multi-Task Mode

When given multiple tasks, evaluate independence:

```
┌─────────────────────────────────────────────┐
│  Independent tasks (no file overlap)?       │
│  ├─ YES → Separate branches + separate PRs  │
│  │        Run phases in parallel per task    │
│  └─ NO  → Single branch, sequential commits │
│           One PR with clear commit history   │
└─────────────────────────────────────────────┘
```

For independent tasks, use git worktrees to avoid conflicts:
```bash
git worktree add .worktrees/<branch> -b <type>/<desc> origin/main
cd .worktrees/<branch>
# install deps — worktrees don't share node_modules
```

## Error Recovery

| Situation | Action |
|-----------|--------|
| Type error you can't resolve | Fix the root cause; never add type assertions or `any` |
| Lint error you can't resolve | STOP and ask for guidance (never disable) |
| Test failure from your change | Fix the code, not the test |
| Pre-existing test failure | Offer to fix; create issue if deferring |
| Merge conflict | Resolve conflicts, re-run full verify phase |
| Build fails in CI but passes locally | Check for missing deps or stale caches |
| Context compaction mid-task | Read checkpoint, resume from last phase |
| Simplify creates new issues | Fix directly (no re-simplify loop), verify once |

## Escalation Paths

When shipit isn't the right tool:

| Need | Redirect To |
|------|-------------|
| Architecture decisions before coding | A planning/architect workflow |
| Full idea-to-working-code autonomy | An autopilot/autonomous workflow |
| Retry-until-verified persistence | A persistence loop workflow |
| N parallel agents on subtasks | A team/swarm orchestration workflow |
| Bulk audit issue remediation | An audit-fix workflow |
| PRD/spec decomposition to code | A PRD-to-code workflow |

This skill is the **single-developer, single-task, full-quality pipeline**. It's the "do it right the first time" workflow — scaled to match the job.
