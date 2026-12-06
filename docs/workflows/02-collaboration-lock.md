# Workflow 2: Collaboration Lock (`c-lock`)

> **Scope:** Optional Per-Repo  
> **Goal:** Prevent two humans or AI coding agents from duplicating work on the same GitHub issue, while ensuring abandoned claims are automatically released and cleanly continued.

---

## 1. Lock Labels

Enable two mutually exclusive lock labels on open work issues:

| Label | Meaning |
| :--- | :--- |
| `c-lock:open` | Issue is unclaimed and ready for pickup (assuming it is not `blocked`). |
| `c-lock:claimed` | Issue is actively being worked on by a human or AI agent. |

When an AI agent claims an issue, also apply `actor:ai` so the automated reaper enforces the shorter AI TTL.

### Native GitHub Issue Status Sync
Lock label transitions automatically drive GitHub's native Issue Status lifecycle (`Backlog` → `Todo` → `In progress` → `In review` → `Done` / `Not planned` / `Duplicate`) via [`project-board-sync.yml`](../../templates/github/workflows/project-board-sync.yml) (using default `GITHUB_TOKEN`, no PAT needed):

- Applying `c-lock:open` (on an unblocked active-milestone issue) moves the issue to **`Todo`**.
- Claiming (`c-lock:open` → `c-lock:claimed`) moves the issue to **`In progress`**.
- Opening or marking a linked non-draft PR ready for review (`Closes #N` / `Fixes #N` / `Resolves #N` / `Refs #N`), or applying `needs-manual-verify`, moves the issue to **`In review`**.
- Applying `blocked` or `needs-owner` moves the issue back to **`Backlog`** until unblocked.
- Releasing a lock (`c-lock:claimed` → `c-lock:open`) moves the issue back to **`Todo`**, and closing resolves it to **`Done`**, **`Not planned`**, or **`Duplicate`**.

See [WF 12](12-github-projects.md) for the complete status mapping.

---

## 2. Claim Protocol & 5-Second Race Check

Because GitHub labels and comments are not atomic transactions, every claimant (human or AI) follows this exact 4-step sequence:

1. **Verify availability:** Confirm the issue is `open`, has `c-lock:open`, and does **not** have `blocked` or `c-lock:claimed`.
2. **Claim & comment:** Assign yourself, swap `c-lock:open` → `c-lock:claimed` (add `actor:ai` if you are an AI agent), and post a single claim comment:
   ```text
   c-lock: @<handle> | host: <host-a> | branch: task/42-add-login | started: 2026-01-15 10:00 UTC
   <!-- lock-heartbeat: 2026-01-15T10:00:00Z -->
   ```
3. **Wait 5 seconds (Race Check):** Pause **5 seconds**, then re-fetch the issue's comments and assignees.
4. **Resolve any tie deterministically:** If another claim comment appeared in the same window, the **earliest comment timestamp wins**. The later claimant immediately backs off, removes their own claim note (or posts `c-unlock: race-loss`), and picks a different `c-lock:open` issue.

---

## 3. Heartbeats & TTLs

Active claimants keep their lock fresh automatically through either of two signals checked by [`.github/workflows/c-lock-heartbeat.yml`](../../templates/github/workflows/c-lock-heartbeat.yml):

1. **A git commit** pushed to an open PR referencing `#<issue-id>` (in the PR title, body, or branch name), **OR**
2. **A heartbeat comment** on the issue containing an ISO-8601 UTC marker:
   ```markdown
   Still working on integration tests.
   <!-- lock-heartbeat: 2026-01-15T11:15:00Z -->
   ```

### Stale Lock TTLs

| Claimant Type | Label | Default TTL | Behavior on Expiry |
| :--- | :--- | :--- | :--- |
| **AI Agent** | `actor:ai` | **90 minutes** | Reaper unassigns, swaps `c-lock:claimed` → `c-lock:open`, posts takeover instructions |
| **Human** | *(no `actor:ai`)* | **24–48 hours** *(24h default in workflow)* | Reaper unassigns, swaps `c-lock:claimed` → `c-lock:open`, posts takeover instructions |

### Voluntary Release (Pause / Handoff)
If you stop working before opening or merging a PR, push any WIP to your branch and post:

```text
c-unlock: @<handle> | status: wip-pushed | branch: task/42-add-login | next: finish unit tests for token refresh
```

Then unassign yourself and swap `c-lock:claimed` → `c-lock:open`.

---

## 4. Stale Takeover Rule (Always Inspect Existing Branch First)

When picking up an issue whose previous lock expired (or was voluntarily released with WIP):

1. **Inspect existing work first:** Check any linked open PRs and remote branches matching `task/<issue-id>-*` or `bugfix/<issue-id>-*` (`git fetch origin && git branch -r`).
2. **Continue from the existing branch** whenever the prior work is salvageable—rebase onto `dev` if needed and build on top of it rather than throwing away valid commits.
3. **Only start fresh** if the prior branch is empty, fundamentally off-spec, or broken beyond repair—and note why in your pickup comment so the previous author has full context.
4. **Re-claim cleanly:** Follow the standard Claim Protocol (assign self, swap to `c-lock:claimed`, post pickup comment, run the 5-second race check).
