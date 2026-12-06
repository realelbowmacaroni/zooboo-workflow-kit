# WF 6: Version Lifecycle

Every release follows a single repeatable 5-stage loop. Scope is locked before implementation starts so mid-version drift cannot derail shipping.

## The 5-Stage Loop

1. **Plan & Approve**
   - Draft the version spec in `docs/versions/<vX.Y>/SPEC.md` with an explicit **Scope Table** (`IN-SCOPE` vs `DEFERRED (vNext)`).
   - Create `plan-tasks` issues for upfront design work (e.g., greybox flows, theme selection, architecture decisions).
   - Obtain owner/team sign-off before opening implementation issues.
2. **Freeze Version Issues**
   - Once implementation starts, **zero new features** are added to the active milestone.
   - New ideas are immediately routed to the `vNext` milestone.
   - Only `bugfix` and `adjustment` issues may be added to the frozen milestone.
3. **Build with Weekly Vertical-Slice Gate**
   - Break work into small, reviewable issues (`feature`, `bugfix`, `adjustment`).
   - **Weekly Vertical-Slice Gate:** Every week, at least **1 real end-to-end user flow** must be wired to the real backend and verifiable in local/staging—no multi-week stretches of disconnected mocks or unintegrated backend code.
4. **Staging Multiplayer E2E (`manual-verify`)**
   - Deploy the release candidate to staging and open a `manual-verify` issue (see [WF 8: Manual Verification](./08-manual-verification.md)).
   - Walk all in-scope flows with real accounts and realistic data.
   - **Minimal P0/P1 fixes only:** Patch blockers and critical regressions; any structural rework or nice-to-have polish moves to `vNext`.
5. **Ship & Loop**
   - Tag the release, freeze `docs/versions/<vX.Y>/`, close the milestone, and open the next version's planning cycle.

## Scope Table Template (`docs/versions/<vX.Y>/SPEC.md`)

| Capability | Status | Rationale / Target |
| :--- | :--- | :--- |
| Core user signup & login | `IN-SCOPE` | Required for release MVP |
| Primary workflow (end-to-end) | `IN-SCOPE` | Weekly vertical-slice target |
| Advanced analytics dashboard | `DEFERRED (vNext)` | Not required for core loop |
| Bulk CSV export | `DEFERRED (vNext)` | Post-launch polish |

## Deadline Freeze Protocol

When shipping against a hard date (demo, launch, or milestone cutoff), enforce three progressive freeze gates:

| Gate | Window | Allowed Changes | Blocked Changes |
| :--- | :--- | :--- | :--- |
| **Feature Freeze** | `T-48h` | `bugfix`, copy/config tweaks, staging E2E fixes | New features, schema rewrites, refactors |
| **Code Freeze** | `T-24h` | P0/P1 `bugfix` only (must have reproduction + verification) | P2/P3 fixes, UI polish, dependency upgrades |
| **Deploy Lock** | `T-2h` | Emergency rollback or single-line config fix only | Any code merge or untested hotfix |

> **Rule:** If a fix at `T-24h` requires a broad refactor, cut or feature-flag the broken capability and move the rework to `vNext` rather than risking the release.
