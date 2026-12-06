# Workflow Configuration (`WORKFLOW-CONFIG.md`)

Single source of truth for this repository's SDLC settings. Update when switching modes or starting a new version.

## Active Settings

```yaml
mode: solo                    # solo | team
dev_merge_policy: auto-on-green # auto-on-green (solo default) | manual-review (team default); staging/main always human-only
active_version: v0.1          # Active milestone (spec in docs/versions/v0.1/)
milestone_frozen: false       # true once implementation begins (zero new features)
weekly_cutoff: "Fri 18:00 UTC" # Quorum / silent-waiver deadline for manual-verify
manual_verify_quorum: "1/1"   # solo: "1/1" | team: ">=50% active team or silent-waiver"
github_project_number: null   # Optional (WF 12): GitHub Project number for Kanban/Roadmap sync
```

## Enabled Optional Modules

| Module | Enabled | Notes |
| :--- | :--- | :--- |
| 3-Step Frontend Workflow (WF 7) | `true` | `sandbox/` greybox -> theme -> production |
| Mock-Leak CI Gate | `true` | Fails CI if production imports `sandbox/` or mocks |
| Greenfield Backend 3-Layer + Auth (WF 9) | `true` | `argon2id` + short-lived JWT + rotating refresh |
| Staging Multiplayer E2E (`manual-verify`) | `true` | Required before release tag |
| Deadline Freeze Protocol (`T-48h/T-24h/T-2h`) | `true` | Enforced on launch/demo milestones |
| Multi-Host Self-Lock (`LOCKS.md`) | `false` | Enable when running parallel agents across hosts |
| WF 5b — AI PR Gatekeeper (Layer 2) | `false` | Semantic AI diff-vs-spec PR review (`false` in `solo`, `true` in `team`; Mode A local poll or Mode B cloud Action) |
| WF 12 — GitHub Projects Dashboard | `false` | Optional Kanban + 14-week Roadmap view synced via `project-board-sync.yml` |

## AI Delegation Routing Table

| Work Category | Primary Owner | AI Role | Human Gate Required |
| :--- | :--- | :--- | :--- |
| Version Spec & Scope (`IN-SCOPE` / `DEFERRED`) | Human | Draft options & trade-offs | Yes (before freeze) |
| User Stories & Greybox (`sandbox/`) | Human + AI | Scaffold clickable shell & states | Yes (walkthrough) |
| Theme Selection (≥3 proposals) | Human | Generate theme proposals | Yes (visual sign-off) |
| Scoped Backend / Frontend Implementation | AI / Human | Implement & write tests | PR review + CI |
| Manual Verification (`verified:manual`) | **Human Only** | `none` or transcription/censoring only | Mandatory |
| Staging / Prod Deploys & Rollbacks | Human | Prepare runbook / verify health | Explicit owner approval |
