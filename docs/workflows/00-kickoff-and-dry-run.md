# Workflow 0: Kickoff & Guardrail Dry-Run

> **Scope:** Core (Always On)  
> **Goal:** Establish clear Day-1 rules for both humans and AI agents, then prove the PR Spec Gatekeeper works before any real feature work starts.

---

## 1. Day-1 Repository Artifacts

Create three lightweight files on Day 1:

### A. `HOW-WE-WORK.md` (1-Page Human Quickstart)
Keep `HOW-WE-WORK.md` **strictly separate** from `AGENTS.md`. Humans should never have to wade through prompt engineering or agent lock mechanics just to open a PR.

Include only:
- **Mode:** `mode: solo` or `mode: team`
- **Weekly Cutoff:** Exact day & time when the current Milestone freezes for release/demo (e.g., `Thursday 23:59 local` on a 14-week class cadence, or `Friday 18:00 UTC` on a weekly sprint).
- **How to Pick & Ship Work:** 5-bullet summary of Milestone → Issue → Branch → PR → Merge.
- **Promotion Lanes:** Link to `dev` → `staging` → `main` rules ([WF 5](05-deployment-and-pr-gate.md)).

### B. `AGENTS.md` (AI Operating Manual)
Holds machine-oriented instructions: Hard-Stop boundaries, branch naming regex, lock rules (if WF 2/3 enabled), and AI routing table (if WF 4 enabled).

### C. `ENV-LIMITS.md` (Hard Environment Boundaries)
Document what **cannot** be exceeded or touched so neither humans nor overnight agents break staging, billing, or data:
- **Free-tier / quota limits** (DB rows, API rate limits, serverless timeouts, storage caps).
- **Environment boundaries** (e.g., local dev uses SQLite/Docker; staging auto-deploys from `staging`; production `main` is read-only for agents).
- **Secrets policy** (`.env` never committed; where secrets live in CI/hosting).
- **Forbidden operations** (e.g., no `DROP TABLE` on staging, no force-push to `dev`/`staging`/`main`).

---

## 2. Mandatory 3-PR Guardrail Dry-Run

Before opening any real feature PR, run **three dummy PRs** against `dev` to verify that your PR Spec Gatekeeper ([WF 5](05-deployment-and-pr-gate.md)) passes valid work and blocks out-of-spec work with actionable guidance.

| Dry-Run # | Scenario | Dummy Issue Type | Branch Name | Expected Label | Required Gate Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Valid Bugfix** | `bugfix` (in active Milestone) | `bugfix/<id>-dryrun-bug` | `spec-gate: pass` | Confirms linked `bugfix` issue + valid diff scope; allows merge. |
| **2** | **Valid Experiment** | `task` or `idea` (marked experimental) | `exp/<id>-dryrun-exp` | `spec-gate: pass` | Confirms `exp/*` branch rules (isolated/non-breaking, no prod config edits); allows merge or review. |
| **3** | **Out-of-Spec Feature** | Unlinked or out-of-milestone feature | `task/<id>-dryrun-oos` | `spec-gate: deny` | Blocks merge **and** posts explicit **"What IS allowed"** guidance. |

### Required "What IS Allowed" Guidance on `spec-gate: deny`

A bare rejection frustrates humans and traps AI agents in retry loops. Every `spec-gate: deny` comment must tell the author **what IS allowed next**, for example:

```markdown
### Spec Gate: DENY
This PR introduces scope not approved in the active Milestone (`v1.0`).

**What IS allowed:**
1. Trim this PR to only the acceptance criteria listed in the linked issue (`#<id>`).
2. If this is an experimental spike, move it to an `exp/<id>-<slug>` branch following experiment rules.
3. If this is a new feature idea, open an `idea` issue in the `vNext` Milestone for owner review.
```

---

## 3. Dry-Run Execution & Cleanup Checklist

- [ ] `HOW-WE-WORK.md` created (1 page, `mode` and weekly cutoff declared).
- [ ] `ENV-LIMITS.md` created with real environment/quota boundaries.
- [ ] `AGENTS.md` created and separated from `HOW-WE-WORK.md`.
- [ ] Dry-Run #1 (valid bugfix) marked `spec-gate: pass`.
- [ ] Dry-Run #2 (valid `exp/*`) marked `spec-gate: pass`.
- [ ] Dry-Run #3 (out-of-spec feature) marked `spec-gate: deny` with **"What IS allowed"** guidance.
- [ ] Each dummy PR shows `PR Spec Gate` (and `Mock Leak Check`) running right after it opens, with no extra push. If a check only appears after a second push, the workflow is missing the `opened` trigger.
- [ ] All 3 dummy PRs closed (not merged), dummy branches deleted, and dummy issues closed as `not planned`.
