# How We Work (1-Page Quickstart)

Plain-English guide to shipping changes in this repository.

## 1. What Is Allowed Right Now

- Check [`WORKFLOW-CONFIG.md`](./WORKFLOW-CONFIG.md) for the **active version milestone** and mode (`solo` or `team`).
- Once a version milestone is frozen, only **in-scope issues**, `bugfix`, and `adjustment` issues are worked on.
- Have a new feature idea? Open an issue in the **`vNext`** milestone—never slip it into the active release.

## 2. How to Claim a Task

1. Pick an unassigned issue in the active milestone.
2. Assign yourself and apply the lock convention in [`LOCKS.md`](./LOCKS.md) (`c-lock` comment or self-lock) so nobody duplicates your work.
3. Create a short-lived branch from `main` (e.g., `feat/<issue-id>-short-name` or `fix/<issue-id>-short-name`).

## 3. How Pull Requests Work

- Keep PRs small and tied to **one issue**.
- All automated checks (lint, tests, mock-leak check) must be green.
- UI PRs must include **side-by-side proof** (approved greybox/theme vs live wired screen).
- Complete the **PR Docs-Updated Check** (update relevant `/docs/` files or state `Docs: N/A`).
- Merge only after required review passes.

## 4. Weekly Reviews & Manual Verification Quorum

- Every week we ship at least **1 real end-to-end vertical slice** wired to the real backend.
- Manual verification requires **verbatim human notes** (Commit, Env, Flows walked, Verbatim notes, HITL AI role). Bare `"approved"` comments are rejected.
- **Quorum:**
  - `solo` mode: `1/1` owner sign-off.
  - `team` mode: `≥ 50%` of active team before the weekly cutoff (see `WORKFLOW-CONFIG.md`), or end-of-week silent-waiver if at least one lead has completed full verification with zero open P0/P1 blockers.
- Any bug found during verification is filed as a `bugfix` issue—never left in chat.
