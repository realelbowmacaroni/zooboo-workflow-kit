# Task Locking (`LOCKS.md`)

Lightweight locking prevents two humans or AI agents from editing the same issue or files simultaneously.

## `c-lock` (Comment Lock — Standard)

Before starting work on any issue, post a single comment on the issue:

```text
c-lock: @<handle> | host: <opaque-codename> | branch: <branch-name> | started: <YYYY-MM-DD HH:MM UTC>
```

- **Releasing a lock:** Closing the PR/issue releases the lock automatically. If you pause or hand off, post:
  ```text
  c-unlock: @<handle> | status: <wip-pushed | unassigned> | next: <one-line handoff>
  ```
- **Stale lock rule:** A `c-lock` with no commits or comment updates for **> 24 hours** may be reclaimed after pinging the holder.

## Optional Self-Lock (Multi-Agent / Multi-Host Solo Mode)

When running multiple AI sessions or machines using opaque codenames (e.g., `gooboo`, `boogoo`, `zooboo77x` — never role-revealing names like `main-agent`, `laptop-agent`, or `server-agent`) as a solo developer, also record active file/module ownership in a short local table or issue comment before launching parallel workers:

| Scope / Files | Owner / Session | Host | Branch | Since (UTC) |
| :--- | :--- | :--- | :--- | :--- |
| `src/api/auth/*` | worker-1 | `gooboo` | `feat/12-auth` | `2026-01-15 10:00` |
| `sandbox/onboarding/*` | worker-2 | `boogoo` | `feat/14-greybox` | `2026-01-15 10:15` |

> **Rule:** Never touch files listed under another active lock. If two tasks need the same file, serialize them or split the interface first.
