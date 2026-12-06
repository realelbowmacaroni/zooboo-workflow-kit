# Onboarding Questionnaire

Run this questionnaire **before** scaffolding any files into a repository. It takes ~2 minutes and determines which templates, GitHub workflows, and labels to install.

---

## 1. Project Profile & Cadence

1. **Working Mode (`mode`):**
   - `solo` — One human owner + AI coding agents
   - `team` — Multiple human contributors + AI coding agents
2. **`dev` Merge Policy (`dev_merge_policy`):**
   - `auto-on-green` *(default for `solo`)* — AI Director may merge green `task/*` / `fix/*` PRs into `dev` (with UI-proof safeguard); `staging` and `main` remain human-only.
   - `manual-review` *(default for `team`; opt-in for `solo`)* — Human review required before any merge into `dev` (safer for teams; slower for overnight solo batches).
3. **Repository State:**
   - `new` — Greenfield repo starting from scratch
   - `mid-flight` — Existing repo with active code/issues (triggers Step 4 cutover)
3. **Weekly Cutoff Day & Time:**
   - Example: `Friday 18:00 UTC` (or e.g. `14-week class cadence, weekly Thursday 23:59 local cutoff`)
4. **Tech Stack:**
   - Frontend framework & build tool: *(e.g., Next.js, Vue/Vite, React Native, None)*
   - Backend runtime & framework: *(e.g., Node/Express, FastAPI, Go, None)*
   - Database / ORM: *(e.g., PostgreSQL + Prisma, SQLite, None)*
   - Auth provider: *(e.g., Better Auth, Auth0, OAuth/JWT, None)*
   - Hosting / Staging target: *(e.g., Vercel, Railway, Docker on VPS, Local only)*
   - Package manager & test runner: *(e.g., pnpm + Vitest, uv + pytest)*

---

## 2. Core Modules (Always On)

These six workflows form the minimum viable Stage-Gate SDLC and are **always enabled**:

| ID | Workflow | What It Provides |
| :--- | :--- | :--- |
| **WF 0** | [Kickoff & Dry-Run](workflows/00-kickoff-and-dry-run.md) | `HOW-WE-WORK.md`, `ENV-LIMITS.md`, mode/cutoff config, 3-PR Guardrail Dry-Run |
| **WF 1** | [Issue Task List](workflows/01-issue-task-list.md) | GitHub Milestones + `megaphase` → `phase` → `task`/`bugfix`/`manual-verify` hierarchy |
| **WF 5** | [Deployment & PR Gate](workflows/05-deployment-and-pr-gate.md) | `dev` → `staging` → `main` lanes, PR Spec Gatekeeper, Hard-Stop matrix |
| **WF 6** | [Version Lifecycle](workflows/06-version-lifecycle.md) | 5-stage version loop, scope freeze, weekly vertical-slice gate, and deadline freeze |
| **WF 8** | [Manual Verification](workflows/08-manual-verification.md) | Human-only staging E2E walkthrough and `verified:manual` release gate |
| **WF 10** | [Documentation](workflows/10-documentation.md) | README priority structure and living docs standards |

---

## 3. Optional Per-Repo Modules

Choose which modules apply to **everyone** working in this repository:

- [ ] **WF 2 — Collaboration Lock (`c-lock`)** ([doc](workflows/02-collaboration-lock.md))
  - *Enable if:* Multiple people or multiple autonomous agents pick up issues concurrently.
  - *Adds:* `c-lock:open` / `c-lock:claimed` labels, 5-second race check, heartbeat comments, scheduled stale-lock unclaim.
- [ ] **WF 5b — AI PR Gatekeeper (`ai_pr_gatekeeper`, Layer 2)** ([doc](workflows/05b-ai-pr-gatekeeper.md))
  - *Enable if:* Running in `mode: team` and you want semantic AI diff-vs-spec PR reviews (Mode A local Director/server poll at $0 extra API cost, or Mode B cloud GitHub Action) so teammates cannot merge slop or out-of-scope features while the codeowner is away. *(OFF by default in `mode: solo`.)*
  - *Adds:* `AI-GATEKEEPER-PROMPT.md`, structured `gh pr review` + `spec-gate: pass | hold | deny` workflow, and `dev` branch protection pairing.
- [ ] **WF 7 — 3-Step Frontend Sandbox / Greybox** ([doc](workflows/07-frontend-workflow.md))
  - *Enable if:* The project has a user-facing UI where layout/UX should be validated before backend wiring.
  - *Adds:* Greybox → Interactive Sandbox → Wired UI progression and visual proof checks.
- [ ] **WF 9 — Backend 3-Layer + Auth** ([doc](workflows/09-backend-architecture.md))
  - *Enable if:* The project has an API/backend with persistence and user authentication/authorization.
  - *Adds:* Route/Controller → Service → Repository layering and auth boundary checks.
- [ ] **WF 11 — Dev Bootstrap Scripts** ([doc](workflows/11-dev-bootstrap.md))
  - *Enable if:* Contributors need one-command local setup (env check, DB seed, multi-service startup).
  - *Adds:* Standardized bootstrap script templates and onboarding verification.
- [ ] **WF 12 — GitHub Projects Dashboard** ([doc](workflows/12-github-projects.md))
  - *Enable if:* You want a read-mostly visual Kanban board and 14-week Roadmap view synced directly from GitHub Issues, Labels, and Milestones.
  - *Adds:* `gh project` setup guide, standard 7-column Status mapping, and optional `project-board-sync.yml` GitHub Action.

---

## 4. Optional Per-Person Modules (Never Forced on Teammates)

These are **strictly personal opt-in** setups. Teammates are never required to install or use them.

- [ ] **WF 3 — Personal Self-Lock** ([doc](workflows/03-self-lock.md))
  - [ ] **Variation A (Multi-PC on one GitHub account):** Local `~/.config/agent-host.json` with a short slug (e.g., `host-a`, `host-b`, `server-1`) stamped on claim comments so your machines don't collide.
  - [ ] **Variation B (Same-PC multi-agent):** Atomic per-issue lockfiles in gitignored `.agent-locks/issue-<n>.lock.json` using exclusive create (`wx`).
- [ ] **WF 4 — AI Model Delegation Table** ([doc](workflows/04-ai-delegation.md))
  - *Enable if:* You route different domains (`area:backend`, `area:frontend`, `area:infra`) to different AI models/agents via a swappable table in `AGENTS.md`.

---

## Onboarding Summary Block

Fill this out after the interview and keep it at the top of your kickoff notes:

```yaml
mode: solo # solo | team
dev_merge_policy: auto-on-green # auto-on-green (solo default) | manual-review (team default)
repo_state: new # new | mid-flight
weekly_cutoff: "Friday 18:00 UTC"
stack:
  frontend: ""
  backend: ""
  database: ""
  auth: ""
  hosting: ""
  package_manager: ""
core_modules: [WF0, WF1, WF5, WF6, WF8, WF10]
optional_repo_modules: [] # e.g. [WF2, WF5b, WF7, WF9, WF11, WF12]
optional_personal_modules: [] # e.g. [WF3-A, WF3-B, WF4]
```
