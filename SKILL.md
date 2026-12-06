---
name: zooboo-workflow-kit
description: Apply the Zooboo Workflow Kit (a Stage-Gated Iterative SDLC framework) to a new or mid-flight repository. Guides the user through the onboarding questionnaire, scaffolds Core and selected Optional modules from templates/, executes the Workflow 0 3-PR Guardrail Dry-Run, and handles clean mid-flight repository cutovers.
---

# Zooboo Workflow Kit Skill

Use this skill whenever a user wants to bootstrap a new repository or migrate a mid-flight repository onto the **Zooboo Workflow Kit** (Stage-Gated Iterative SDLC framework).

## Operating Rules

- **Never scaffold before asking.** Always complete Step 1 (Onboarding Questionnaire) first.
- **Never overwrite existing files silently.** If a target file (`README.md`, `AGENTS.md`, `.github/workflows/*`, etc.) already exists, show a summary of the conflict and ask the user whether to merge, skip, or replace.
- **Never force personal modules on teammates.** Workflows `03` (Self-Lock) and `04` (AI Delegation) are strictly opt-in per person; do not commit personal host configs or mandate a specific AI model for human teammates.
- **Keep `HOW-WE-WORK.md` and `AGENTS.md` separate.** `HOW-WE-WORK.md` is a 1-page human quickstart; `AGENTS.md` holds AI-specific operating rules and routing tables.

---

## Step 1: Run the Onboarding Questionnaire

Read [`docs/onboarding-questionnaire.md`](docs/onboarding-questionnaire.md) and walk the user through all four sections:

1. **Project Profile & Cadence:** `mode` (`solo` | `team`), weekly cutoff day/time (e.g., 14-week class or sprint cadence), tech stack, and whether this is a **new repo** or **mid-flight migration**.
2. **Core Modules (Always On):** Confirm Workflows `00`, `01`, `05`, `06`, `08`, `10`.
3. **Optional Per-Repo Modules:** Ask Yes/No for:
   - **WF 2:** Collaboration Lock (`c-lock`)
   - **WF 5b:** AI PR Gatekeeper (`ai_pr_gatekeeper`, Layer 2 semantic diff-vs-spec review; recommended for `mode: team`, OFF by default in `mode: solo`)
   - **WF 7:** 3-Step Frontend Sandbox / Greybox
   - **WF 9:** Backend 3-Layer + Auth
   - **WF 11:** Dev Bootstrap Scripts
   - **WF 12:** GitHub Projects Dashboard (Kanban + 14-week Roadmap)
4. **Optional Per-Person Modules (Opt-in Only):** Ask Yes/No for:
   - **WF 3:** Personal Self-Lock (Variation A: Multi-PC `~/.config/agent-host.json`; Variation B: Same-PC `.agent-locks/`)
   - **WF 4:** AI Model Delegation Table in `AGENTS.md`

Record the user's choices in a short summary before touching any files.

---

## Step 2: Scaffold Core + Selected Optional Modules

Copy and customize templates from `templates/` into the target repository:

1. **Core Files (always scaffold):**
   - `HOW-WE-WORK.md` (populated with `mode`, weekly cutoff, branch flow, and links)
   - `AGENTS.md` (populated with core agent rules and Safe-to-Proceed vs. Hard-Stop matrix)
   - `ENV-LIMITS.md` (populated with the repo's local/staging/prod limits)
   - GitHub issue & PR templates (`.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md`)
   - PR Spec Gatekeeper workflow (`.github/workflows/`)
   - Required GitHub labels (`megaphase`, `phase`, `task`, `bugfix`, `manual-verify`, `idea`, `blocked`, `needs-owner`, `spec-gate: pass`, `spec-gate: hold`, `spec-gate: deny`)
2. **Selected Optional Repo Modules:**
   - If **WF 2** selected: add `c-lock:open` / `c-lock:claimed` labels and the scheduled stale-lock unclaim workflow.
   - If **WF 5b (`ai_pr_gatekeeper`)** selected (recommended for `mode: team`): enable `WF 5b — AI PR Gatekeeper (Layer 2)` in `WORKFLOW-CONFIG.md`, copy `templates/docs/collaboration/AI-GATEKEEPER-PROMPT.template.md` for Mode A (local Director/server poll) or configure Mode B (cloud GitHub Action), and pair with `dev` branch protection per [`docs/workflows/05b-ai-pr-gatekeeper.md`](docs/workflows/05b-ai-pr-gatekeeper.md).
   - If **WF 7** selected: add the 3-step Frontend Sandbox/Greybox guide and PR checklist items.
   - If **WF 9** selected: add the Backend 3-layer & auth boundary template/checklist.
   - If **WF 11** selected: scaffold the dev bootstrap script(s) matching the user's stack.
   - If **WF 12** selected: copy `templates/github/workflows/project-board-sync.yml` to `.github/workflows/project-board-sync.yml`, set `github_project_number` in `WORKFLOW-CONFIG.md`, and guide the user through the one-time `gh project` setup in [`docs/workflows/12-github-projects.md`](docs/workflows/12-github-projects.md).
3. **Selected Optional Personal Modules:**
   - If **WF 3 (Variation A)** selected: guide the user to create local `~/.config/agent-host.json` with a short slug (e.g., `host-a`, `host-b`, `server-1`)—never commit this file to the repo.
   - If **WF 3 (Variation B)** selected: add `.agent-locks/` to `.gitignore`.
   - If **WF 4** selected: add `area:backend`, `area:frontend`, `area:infra` labels and the swappable routing table to `AGENTS.md`.
4. **Repository Settings Check:**
   - Enable **Automatically delete head branches** on merge.
   - Protect `main` (and `staging` if used) according to [`docs/workflows/05-deployment-and-pr-gate.md`](docs/workflows/05-deployment-and-pr-gate.md).

---

## Step 3: Run the Workflow 0 Guardrail Dry-Run

Before starting any real feature work, execute the mandatory 3-PR dry-run defined in [`docs/workflows/00-kickoff-and-dry-run.md`](docs/workflows/00-kickoff-and-dry-run.md):

| # | Dummy PR | Branch | Expected Gate Result |
| :--- | :--- | :--- | :--- |
| 1 | Valid bugfix | `bugfix/<id>-dryrun-bug` | `spec-gate: pass` |
| 2 | Valid experiment | `exp/<id>-dryrun-exp` | `spec-gate: pass` |
| 3 | Out-of-spec feature | `task/<id>-dryrun-oos` | `spec-gate: deny` + explicit "What IS allowed" guidance |

Verify all three outcomes, then close the dummy PRs/issues and delete the dry-run branches. Do not skip this step—a misconfigured gate discovered on Day 1 costs 5 minutes; discovered mid-sprint costs hours.

---

## Step 4: Mid-Flight Repository Cutover (Existing Repos Only)

If the target repository already has active code, issues, or PRs:

1. **Freeze completed history as read-only.** Do not rewrite, relabel, or close-and-reopen past issues, PRs, or commits.
2. **Create a cutover Milestone** (e.g., `v1.1 — SDLC Cutover` or the next planned release version) and a `vNext` Milestone for deferred ideas.
3. **Create one parent `megaphase` issue** in the cutover Milestone representing the remaining scope.
4. **Migrate only remaining open work** into `phase` and `task` / `bugfix` sub-issues linked under the cutover Megaphase. Tag unscheduled backlog items with `idea` in `vNext`.
5. **Announce the cutover** in `HOW-WE-WORK.md` with the cutover date so contributors know everything before that date is legacy history.

---

## Reference Docs

- Full workflow specifications: `docs/workflows/00-*.md` through `docs/workflows/12-*.md`
- Onboarding questionnaire: [`docs/onboarding-questionnaire.md`](docs/onboarding-questionnaire.md)
- Templates directory: `templates/`
