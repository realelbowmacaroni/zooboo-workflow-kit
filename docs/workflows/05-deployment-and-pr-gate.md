# Workflow 5: Deployment Lanes & PR Spec Gatekeeper

> **Scope:** Core (Always On)  
> **Goal:** Promote code safely from feature branches to production through explicit branch gates, automated PR spec validation, and clear Safe-to-Proceed vs. Hard-Stop rules for autonomous agents.

---

## 1. Branch Promotion Lanes

Code flows strictly forward through three long-lived branches, plus an emergency hotfix lane:

```text
task/<id>-<slug>   ──┐
bugfix/<id>-<slug> ──┼──▶ dev ──▶ staging (auto-deploy) ──▶ main (production)
plan/<id>-<slug>   ──┘                                       ▲
                                                             │
hotfix/<id>-<slug> ──────────────────────────────────────────┘
                   (then back-merge hotfix into staging and dev)
```

| Branch | Purpose | Merge / Protection Rules |
| :--- | :--- | :--- |
| **`dev`** | Active integration branch for the current Milestone | PR required; PR Spec Gate + CI checks must pass; auto-delete head branches; merge authority governed by `dev_merge_policy` below |
| **`staging`** | Pre-release verification environment (**auto-deploys** on merge) | **Human Owner / Co-owner merge only**; accepts promotion PRs from `dev` (or back-merges from `hotfix/*`); tested with real accounts/data |
| **`main`** | Production release branch | **Human Admin / Codeowner-only merge**; requires a linked, closed `manual-verify` issue carrying the `verified:manual` label ([WF 8](08-manual-verification.md)) |
| **`hotfix/*`** | Emergency P0 production fix | Branches off `main`; merges to `main` with codeowner approval, then immediately back-merges into `staging` and `dev` so fixes are never lost |

### `dev` Merge Policy (`dev_merge_policy`, Configurable in `WORKFLOW-CONFIG.md`)

- **`auto-on-green` (Default for `mode: solo`):** An AI Director **may** merge a `task/*` or `fix/*` PR into `dev` automatically once **all four** hold:
  1. The PR links an approved issue in the active Milestone (`Closes #N`).
  2. All CI checks (`typecheck`, `lint`, `tests`, builds), `pr-spec-gate`, and `mock-leak-check` are **green**.
  3. The Director independently verified the local checks.
  4. **UI safeguard:** If the PR touches UI/frontend, it implements an already-signed mock with Grader `ACCEPT` proof (any new/unmocked UI or layout restructure stays open for human review).
- **`manual-review` (Default for `mode: team`; optional override in `mode: solo`):** AI agents **never** merge into `dev` — PRs stay open until a human reviewer/codeowner approves and merges (recommended whenever teammates are contributing, or if a solo owner prefers manual review on every `dev` PR).
- **`staging` and `main` are ALWAYS human-merged**, regardless of `dev_merge_policy`.

---

## 2. PR Spec Gatekeeper (Layer 1 vs. Layer 2)

PR governance is split into two layers:

- **Layer 1 — Deterministic PR Spec Gate (Core, Always On):** Automated GitHub Action ([`.github/workflows/pr-spec-gate.yml`](../../templates/github/workflows/pr-spec-gate.yml)) that validates branch naming, linked issues, and release gates on every non-draft PR.
- **Layer 2 — Semantic AI PR Gatekeeper (Optional Per-Repo, Recommended for `mode: team`):** Optional diff-vs-spec AI review defined in [WF 5b: AI PR Gatekeeper](05b-ai-pr-gatekeeper.md) (`OFF` by default in `mode: solo`). It inspects actual diffs against the linked issue and active `spec.md` (`IN-SCOPE` vs. `DEFERRED`) to catch slop, mock leaks, or disguised new features while the codeowner is away.

### Layer 1 Core Operating Rules
1. **Runs on every non-draft PR, from the moment it opens:** Triggers on `opened`, `ready_for_review`, `synchronize`, `reopened`, and `edited` (the Mock Leak Check uses the same list without `edited`). Keep `opened` in the list: without it, a PR opened with a single push is never gated, and `auto-on-green` can merge it.
2. **Skips Draft PRs:** Explicitly checks `github.event.pull_request.draft == false` so authors and agents can push WIP checkpoints freely without noisy gate failures.
3. **Sets clear gate state (`spec-gate: pass | hold | deny`):**
   - `spec-gate: pass` — Valid branch name, linked approved issue (`Closes #N` or `Refs #N`), within Milestone scope, and release gates met (`verified:manual` for `staging → main`).
   - `spec-gate: hold` — Needs owner clarification or missing prerequisite (e.g., waiting on `needs-owner` decision or `verified:manual` sign-off).
   - `spec-gate: deny` — Out-of-spec scope, invalid branch target (such as `exp/*` targeting `dev`/`staging`/`main`), or missing issue link.
4. **Always includes "What IS allowed" guidance:** Every `hold` or `deny` comment explains *why* the check failed **and** lists the exact allowed next paths (e.g., trim PR to issue `#N`, move spike to `exp/*`, or file an `idea` in `vNext`).
5. **Never silent auto-commits:** The gatekeeper only posts/updates PR comments, applies labels, and sets check status. It **never** silently edits code or pushes commits onto the author's branch.

---

## 3. Safe-to-Proceed vs. Hard-Stop Matrix (Overnight & Autonomous Agents)

Autonomous or overnight coding agents must classify every action before executing it:

| Action | Classification | Required Behavior |
| :--- | :--- | :--- |
| Implement an approved `task` or `bugfix` in the active Milestone | **Safe-to-Proceed** | Claim issue, branch off `dev`, write tests, open PR |
| Push commits to your own `task/*` or `bugfix/*` branch | **Safe-to-Proceed** | Keep commits scoped; update heartbeat if using WF 2 |
| Run local setup, build, lint, and automated test suites | **Safe-to-Proceed** | Use commands documented in `docs/dev/local-dev-ai.md` |
| Update docs/changelogs alongside code changes in the same PR | **Safe-to-Proceed** | Follow [WF 10](10-documentation.md) |
| Open a Draft PR for partial progress before stopping | **Safe-to-Proceed** | Note remaining steps in the PR description |
| Add an unrequested feature or expand scope mid-Milestone | **Hard-Stop** | File an `idea` issue in `vNext` and stop; do not implement |
| Merge into `main`, force-push protected branches, or bypass CI | **Hard-Stop** | Escalate to human admin/codeowner |
| Self-approve `manual-verify` or apply `verified:manual` | **Hard-Stop** | Human-only gate; never fabricate walkthrough notes |
| Run destructive DB, billing, or infra commands on `staging`/`prod` | **Hard-Stop** | Require explicit owner authorization |
| Resolve ambiguous product/UX decisions or conflicting specs | **Hard-Stop** | Tag issue `needs-owner`, post concise options, and move to another unblocked task |
| Exceed resource limits in `ENV-LIMITS.md` or expose secrets | **Hard-Stop** | Halt immediately and report to owner |

---

## 4. Promotion Checklist (`staging → main`)

Before a codeowner merges `staging` into `main`:
- [ ] All in-scope issues for the Milestone are merged into `dev` and promoted to `staging`.
- [ ] Staging auto-deploy succeeded and smoke checks are green.
- [ ] `manual-verify` issue completed by a human with real accounts/data, labeled `verified:manual`, and closed.
- [ ] Promotion PR `staging → main` references the `manual-verify` issue (`Refs #<id>` or `Closes #<id>`) and passes PR Spec Gate.
- [ ] Release tag created after merge ([WF 6](06-version-lifecycle.md)).
