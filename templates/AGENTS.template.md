# AGENTS.md — Repository Agent Operating Rules

Read this file before making any edits or running commands in this repository.

## Required Context Files

1. **Workflow Configuration:** [`docs/collaboration/WORKFLOW-CONFIG.md`](./docs/collaboration/WORKFLOW-CONFIG.md) — active mode (`solo` | `team`), current version milestone, weekly cutoff, and enabled modules.
2. **Task Locking:** [`docs/collaboration/LOCKS.md`](./docs/collaboration/LOCKS.md) — claim/lock rules (`c-lock` and optional self-lock) to prevent overlapping work.
3. **Local Dev Bootstrap:** [`docs/dev/local-dev-ai.md`](./docs/dev/local-dev-ai.md) — exact non-interactive commands to boot, seed, test, and reset the stack. Never guess setup commands.
4. **Environment Limits:** [`docs/dev/ENV-LIMITS.md`](./docs/dev/ENV-LIMITS.md) — staging vs production resource limits before building heavy features.

## Issue Readiness Before Claiming

Before claiming an issue, check it is ready: one `area:*` label, verbatim done-when criteria, and out-of-scope items listed. If it isn't ready, comment what's missing and don't start.

## AI Delegation Routing Table

| Task Type | Default Executor | Notes |
| :--- | :--- | :--- |
| Scoped bugfix / implementation issue | Coding Agent (Worker) | Must link to a frozen-milestone issue |
| Greybox UI prototype (`sandbox/`) | Coding Agent + Human | Human owns user stories & walkthrough sign-off |
| Code review / diff audit | Reviewer Agent / Human | Independent of the implementing agent |
| Manual E2E / visual sign-off | **Human Only** | AI may never apply `verified:manual` |
| Scope / milestone / architecture changes | **Human Only** | Escalate before coding |

*(Keep in sync with `docs/collaboration/WORKFLOW-CONFIG.md`.)*

## Safe-to-Proceed vs Hard-Stop Matrix

| Action | Classification | Rule |
| :--- | :--- | :--- |
| Implement an approved issue in the active milestone | **Safe-to-Proceed** | Follow branch/PR and test gates |
| Run `./setup-dev.sh --non-interactive` or test suites | **Safe-to-Proceed** | Use `docs/dev/local-dev-ai.md` commands |
| Update docs alongside code changes | **Safe-to-Proceed** | Follow PR docs-updated checklist |
| Add a new feature mid-version (not in `IN-SCOPE`) | **Hard-Stop** | Route to `vNext` milestone; ask human |
| Self-approve `verified:manual` or write fake human notes | **Hard-Stop** | Human-only gate |
| Run destructive DB/infra actions on staging/prod | **Hard-Stop** | Require explicit owner authorization |
| Bypass CI checks, mock-leak gates, or secret scanners | **Hard-Stop** | Fix root cause; never bypass |
