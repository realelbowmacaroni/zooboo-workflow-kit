# Task Locking (`LOCKS.md`)

Lightweight locking prevents two humans or AI agents from editing the same issue or files simultaneously.

## `c-lock` (Comment Lock — Standard)

Before starting work on any issue, **read `~/.config/agent-host.json` first** (`(Get-Content "$HOME\.config\agent-host.json" -Raw | ConvertFrom-Json).host` on PowerShell, or `jq -r '.host' ~/.config/agent-host.json` on Bash) and post a single comment on the issue using that **exact** `host` string (**NEVER** invent a host alias like `claude-a`, `gemini-1`, or `host-a`; omit `host:` if the file does not exist):

```text
c-lock: @<handle> | host: <exact-host-from-agent-host.json> | branch: <branch-name> | started: <YYYY-MM-DD HH:MM UTC>
```

- **Releasing a lock:** Closing the PR/issue releases the lock automatically. If you pause or hand off, post:
  ```text
  c-unlock: @<handle> | status: <wip-pushed | unassigned> | next: <one-line handoff>
  ```
- **Stale lock rule:** A `c-lock` with no commits or comment updates for **> 24 hours** may be reclaimed after pinging the holder.

## Optional Self-Lock (Multi-Agent / Multi-Host Solo Mode)

When running multiple AI sessions or machines as a solo developer (pick your own opaque codenames — e.g., `gooboo`, `boogoo` — or fall back to role-based names if you don't need hardware privacy), also record active file/module ownership in a short local table or issue comment before launching parallel workers:

| Scope / Files | Owner / Session | Host | Branch | Since (UTC) |
| :--- | :--- | :--- | :--- | :--- |
| `src/api/auth/*` | worker-1 | `gooboo` | `feat/12-auth` | `2026-01-15 10:00` |
| `sandbox/onboarding/*` | worker-2 | `boogoo` | `feat/14-greybox` | `2026-01-15 10:15` |

> **Rule:** Never touch files listed under another active lock. If two tasks need the same file, serialize them or split the interface first.
