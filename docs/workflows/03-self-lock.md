# Workflow 3: Personal Self-Lock (Multi-PC & Same-PC Multi-Agent)

> **Scope:** Optional Per-Person (**Strictly Opt-In — Never Forced on Teammates**)  
> **Goal:** Prevent your own machines or parallel local AI agents from colliding on the same issue when they share a single GitHub account.

> [!IMPORTANT]
> Workflow 3 is a **personal** guardrail. Never require human teammates to create host config files or use local lock directories, and never commit personal host configuration files into the repository.

---

## Variation A: Multi-PC on One GitHub Account

### The Problem
If you run AI agents or dev sessions on multiple machines (for example, a desktop, a laptop, and a remote server) all authenticated to the **same GitHub account**, GitHub's `@handle` alone cannot distinguish which machine claimed an issue.

### The Setup
On each machine you personally use, create a small local config file **outside** the repository at `~/.config/agent-host.json` (on Windows: `%USERPROFILE%\.config\agent-host.json`):

```json
{
  "host": "gooboo"
}
```

Use short, script-safe slugs (lowercase alphanumeric + hyphens). **Come up with your own opaque/goofy codenames** if you don't want public comments to reveal your hardware or machine roles (e.g., `gooboo`, `boogoo`, `zooboo77x`), or fall back to simple role-based names (e.g., `main-agent`, `laptop-agent`, `server-agent`) if you don't mind exposing roles in a private repo.

*(Keep which opaque codename maps to which physical machine strictly in your private local `~/.config/agent-host.json`.)*

### How It Works (Mandatory Host Resolution)
1. **MUST read `~/.config/agent-host.json` before claiming:** Before posting any `c-lock:` comment or writing `.agent-locks/`, run the exact shell lookup:
   - **PowerShell:** `(Get-Content "$HOME\.config\agent-host.json" -Raw | ConvertFrom-Json).host`
   - **Bash / zsh:** `jq -r '.host' ~/.config/agent-host.json`
2. **NEVER invent or guess a `host:` value** (e.g., never fabricate `claude-a`, `gemini-1`, `host-a`, `local`, or `main-pc`). `host:` identifies the **physical machine** from `~/.config/agent-host.json` — NOT the AI model name (model/session goes in the optional `agent` field of `.agent-locks/issue-<n>.lock.json`).
   - If `~/.config/agent-host.json` exists, you **must** stamp its exact `host` string verbatim into the claim comment:
     ```text
     c-lock: @yourhandle | host: gooboo | branch: task/42-add-login | started: 2026-01-15 10:00 UTC
     <!-- lock-heartbeat: 2026-01-15T10:00:00Z -->
     ```
   - If `~/.config/agent-host.json` does **not** exist on a teammate's machine, omit `host:` completely and fall back to standard `c-lock` (never make up a placeholder).
3. When an agent on `boogoo` scans open issues, it sees `host: gooboo` on issue `#42` and knows not to touch it unless the lock has gone stale per WF 2.

---

## Variation B: Same-PC Multi-Agent (Atomic Lockfiles)

### The Problem
When you launch multiple concurrent AI agents on the **same machine** (e.g., two terminals or parallel subagents working against the same repo), they can read GitHub simultaneously before a claim comment propagates—or accidentally touch the same issue at the exact same millisecond.

### The Setup
1. Add `.agent-locks/` to the repository's `.gitignore` (or your global gitignore):
   ```gitignore
   .agent-locks/
   ```
2. Each agent acquires an **atomic per-issue lockfile** at `.agent-locks/issue-<n>.lock.json` using **exclusive create** (`wx` in Node.js, `x` mode in Python, or `O_CREAT | O_EXCL` at the OS level) *before* posting a GitHub claim or creating a branch.

### Lockfile Format

```json
{
  "issue": 42,
  "host": "gooboo",
  "agentId": "worker-1",
  "pid": 18432,
  "branch": "task/42-add-login",
  "acquiredAt": "2026-01-15T10:00:00Z"
}
```

### Atomic Acquisition Example (Node.js)

```js
import fs from "node:fs";
import path from "node:path";

const lockDir = path.resolve(".agent-locks");
fs.mkdirSync(lockDir, { recursive: true });

const lockPath = path.join(lockDir, `issue-${issueNumber}.lock.json`);
const payload = JSON.stringify({
  issue: issueNumber,
  host: "gooboo",
  agentId: process.env.AGENT_ID || "local-agent",
  pid: process.pid,
  acquiredAt: new Date().toISOString(),
}, null, 2);

try {
  // 'wx' fails atomically with EEXIST if another agent created the file first
  fs.writeFileSync(lockPath, payload, { flag: "wx", encoding: "utf8" });
} catch (err) {
  if (err.code === "EEXIST") {
    // Another local agent already owns this issue — pick a different issue
    process.exit(1);
  }
  throw err;
}
```

### Release & Stale Cleanup
- **Normal release:** Delete `.agent-locks/issue-<n>.lock.json` when the PR is opened/merged or when the agent hands off the task.
- **Crash recovery:** If a lockfile is older than the AI TTL (90 minutes) and its recorded `pid` is no longer running on the local machine, remove the stale lockfile, inspect any existing local branch/worktree first, and re-acquire atomically.
