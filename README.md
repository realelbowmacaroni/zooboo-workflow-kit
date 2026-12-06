# Zooboo Workflow Kit

A modular, copy-paste-ready **Stage-Gated Iterative SDLC** kit built for **humans and AI coding agents** working together—whether solo or on a team.

## What Is the Zooboo Workflow Kit?

Built on a **Stage-Gated Iterative SDLC**, it combines four proven practices into one lightweight GitHub-native workflow:

1. **Version-Boxed Release Train** — Every milestone ships a bounded, testable version on a predictable weekly cutoff; unscheduled ideas go straight to `vNext` instead of derailing the current sprint.
2. **Phase-Gate Progression** — Work moves through explicit gates (`megaphase` → `phase` → `task` / `bugfix` / `manual-verify`) and promotion lanes (`dev` → `staging` → `main`) with objective exit criteria.
3. **Spec-Driven, UX-First Delivery** — Features start with a clear spec and testable user flows (plus optional 3-step greybox sandboxing) before production code is written.
4. **Human-in-the-Loop AI Governance** — Automated PR spec gates, collision-safe locking, swappable AI delegation, and explicit Safe-to-Proceed vs. Hard-Stop boundaries keep autonomous agents productive without letting them go off-spec.

---

## Quickstart (2-Minute Setup)

### Option A: Install as an AI Skill (Recommended)

Point your AI coding agent (Antigravity, Claude Code, Cursor, Codex, etc.) at [`SKILL.md`](SKILL.md):

1. Clone or copy this repository into your agent's skills directory (or open it alongside your target repo).
2. Prompt your agent:
   > "Apply the `zooboo-workflow-kit` skill to this repository. Start with the onboarding questionnaire."
3. Answer the 2-minute questionnaire in [`docs/onboarding-questionnaire.md`](docs/onboarding-questionnaire.md).
4. The agent scaffolds **Core** modules + your selected **Optional** modules from `templates/`, then runs the mandatory **3-PR Guardrail Dry-Run** to verify your gates before real work begins.

### Option B: Apply Manually to a New or Mid-Flight Repo

1. Read [`docs/onboarding-questionnaire.md`](docs/onboarding-questionnaire.md) and decide which optional modules you need.
2. Copy the Core files from `templates/` into your repo (`HOW-WE-WORK.md`, `AGENTS.md`, `ENV-LIMITS.md`, issue/PR templates, and GitHub Actions workflows).
3. Copy any selected Optional templates (e.g., `c-lock` workflow, frontend sandbox checklist, backend 3-layer guide, dev bootstrap scripts).
4. Run the **Workflow 0 Guardrail Dry-Run** ([`docs/workflows/00-kickoff-and-dry-run.md`](docs/workflows/00-kickoff-and-dry-run.md)).
5. **If migrating a mid-flight repo:** leave completed history frozen as read-only, create a cutover Milestone + parent `megaphase` issue, and file only your remaining open work under it.

### Keeping Your Local Skill Updated

Point your AI tool's skill directory at a single local clone using a symlink (macOS/Linux) or directory junction (Windows) so `git pull` propagates updates everywhere immediately:

```bash
# macOS / Linux (Gemini & Claude)
ln -s /path/to/zooboo-workflow-kit ~/.gemini/config/skills/zooboo-workflow-kit
ln -s /path/to/zooboo-workflow-kit ~/.claude/skills/zooboo-workflow-kit
```

```powershell
# Windows (PowerShell — no admin required with Junction)
New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\zooboo-workflow-kit" -Target "C:\path\to\zooboo-workflow-kit"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\zooboo-workflow-kit" -Target "C:\path\to\zooboo-workflow-kit"
```

Then update anytime with a single `git -C /path/to/zooboo-workflow-kit pull`.

---

## Quick Dev & Template Setup

- **Core (Always On):** Workflows `00`, `01`, `05`, `06`, `08`, `10`.
- **Optional Per-Repo:** Workflows `02` (`c-lock`), `05b` (AI PR Gatekeeper — Layer 2, recommended for `mode: team`), `07` (Frontend Sandbox/Greybox), `09` (Backend 3-Layer + Auth), `11` (Dev Bootstrap scripts), `12` (GitHub Projects Dashboard).
- **Optional Per-Person (Never Forced on Teammates):** Workflows `03` (Personal Self-Lock for multi-PC or multi-agent setups) and `04` (AI Model Delegation table).
- **Modes:** Set `mode: solo` (single developer + AI agents) or `mode: team` (multiple humans + AI agents) in `HOW-WE-WORK.md`.

All ready-to-copy templates live in [`templates/`](templates/).

---

## Documentation Map

| Document | Scope | Description |
| :--- | :--- | :--- |
| [`SKILL.md`](SKILL.md) | Agent Entrypoint | Step-by-step instructions for AI agents installing or migrating a repo |
| [`docs/onboarding-questionnaire.md`](docs/onboarding-questionnaire.md) | Setup | Interactive questionnaire selecting Core, Optional Per-Repo, and Personal modules |
| [`00-kickoff-and-dry-run.md`](docs/workflows/00-kickoff-and-dry-run.md) | **Core** | Day-1 `HOW-WE-WORK.md`, `ENV-LIMITS.md`, cadence, and 3-PR Guardrail Dry-Run |
| [`01-issue-task-list.md`](docs/workflows/01-issue-task-list.md) | **Core** | GitHub Milestones, sub-issue hierarchy, `blocked` label, and branch naming |
| [`02-collaboration-lock.md`](docs/workflows/02-collaboration-lock.md) | Optional (Repo) | `c-lock` issue claiming, 5-second race check, heartbeats, and stale takeover |
| [`03-self-lock.md`](docs/workflows/03-self-lock.md) | Optional (Personal) | Multi-PC (`~/.config/agent-host.json`) & same-PC (`.agent-locks/`) self-locking |
| [`04-ai-delegation.md`](docs/workflows/04-ai-delegation.md) | Optional (Personal) | Domain labels (`area:*`) decoupled from swappable AI model routing |
| [`05-deployment-and-pr-gate.md`](docs/workflows/05-deployment-and-pr-gate.md) | **Core** | `dev` → `staging` → `main` promotion, Layer 1 PR Spec Gatekeeper, and Hard-Stop matrix |
| [`05b-ai-pr-gatekeeper.md`](docs/workflows/05b-ai-pr-gatekeeper.md) | Optional (Repo) | Layer 2 semantic AI PR Gatekeeper (Mode A local poll / Mode B cloud Action; recommended for `mode: team`) |
| [`06-version-lifecycle.md`](docs/workflows/06-version-lifecycle.md) | **Core** | 5-stage version loop, scope freeze, weekly vertical-slice gate, and deadline freeze |
| [`07-frontend-workflow.md`](docs/workflows/07-frontend-workflow.md) | Optional (Repo) | 3-step Frontend Sandbox / Greybox UI workflow |
| [`08-manual-verification.md`](docs/workflows/08-manual-verification.md) | **Core** | Human-only staging E2E walkthrough and `verified:manual` release gate |
| [`09-backend-architecture.md`](docs/workflows/09-backend-architecture.md) | Optional (Repo) | Backend 3-layer architecture and authentication/authorization boundaries |
| [`10-documentation.md`](docs/workflows/10-documentation.md) | **Core** | README priority order, living docs, and changelog discipline |
| [`11-dev-bootstrap.md`](docs/workflows/11-dev-bootstrap.md) | Optional (Repo) | One-command local dev bootstrap scripts and environment hygiene |
| [`12-github-projects.md`](docs/workflows/12-github-projects.md) | Optional (Repo) | Read-mostly GitHub Projects Kanban + 14-week Roadmap dashboard (`project-board-sync.yml`) |
| [`templates/`](templates/) | Templates | Copy-paste templates for docs, GitHub workflows, labels, and scripts |

## License

[MIT](LICENSE) © 2026 realelbowmacaroni
