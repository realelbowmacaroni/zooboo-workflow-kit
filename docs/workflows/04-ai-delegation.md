# Workflow 4: AI Delegation & Swappable Model Routing

> **Scope:** Optional Per-Person (**Strictly Opt-In — Never Forced on Teammates**)  
> **Goal:** Route issues to the best-fit AI model or specialist agent using durable domain labels while keeping model choices easy to swap and ensuring every secondary agent's output is reviewed.

---

## 1. Decouple Domain Labels from Model Names

Never create GitHub issue labels named after specific AI models or vendors (such as `model:xyz` or `agent:abc`). Models evolve every few months, while issues, milestones, and repo history live much longer.

Instead, tag issues with stable **domain labels**:

| Label | Domain | Typical Scope |
| :--- | :--- | :--- |
| `area:backend` | Server / API / DB | Endpoints, services, repositories, migrations, auth |
| `area:frontend` | UI / Client | Components, pages, state, styling, greybox sandboxes |
| `area:infra` | DevOps / Tooling | CI workflows, Docker, scripts, deployment config |
| `area:docs` *(optional)* | Documentation | Specs, READMEs, runbooks, architecture docs |

Human teammates benefit from `area:*` labels too—they organize the backlog cleanly without referencing any AI tooling.

---

## 2. Swappable Routing Table in `AGENTS.md`

Map domain labels and task types to your preferred agents in **`AGENTS.md`** (never in `HOW-WE-WORK.md`). When a better model ships or your quota shifts, you update one row in `AGENTS.md` without touching a single GitHub issue.

```markdown
## AI Delegation Routing Table

| Domain / Task | Role | Default Executor | Review Requirement |
| :--- | :--- | :--- | :--- |
| Planning, architecture, spec gating | Primary Director | `<primary-model>` | Human owner sign-off |
| `area:backend` | Specialist Worker | `<backend-model>` | Primary Director review required |
| `area:frontend` | Specialist Worker | `<frontend-model>` | Primary Director review + visual proof |
| `area:infra` | Specialist Worker | `<infra-model>` | Primary Director + Human review |
| `manual-verify` / `verified:manual` | Human Gate | **Human Only** | AI may never execute or self-approve |
```

*(Replace `<primary-model>`, `<backend-model>`, etc. with your current preferred models or agent profiles. **Priority vs. Ban:** Assigning a director to prioritize a domain like `area:frontend` does **not** restrict it from handling `area:backend` or `area:infra`—only explicit bans such as "never `area:frontend`" are hard exclusions.)*

**Routing needs single-area tasks.** Routing works only on single-area tasks: split a mixed-area task before routing. Otherwise an explicit ban strands it, and a preference (for example "prefer `<backend-model>` for backend") can't be honored.

---

## 3. Secondary Agents Require Primary Director Review

Delegating implementation to a faster or specialized secondary agent saves time and tokens, but **secondary agents must never self-merge**:

1. **Bounded brief:** The Primary Director hands the secondary agent a single scoped issue (`#<id>`), explicit file boundaries, and the exact verification commands to run.
2. **Draft or ready PR:** The secondary agent implements the change on `<type>/<issue-id>-<slug>`, runs local tests/linters, and reports the diff and command outputs.
3. **Mandatory Primary Director review:** Before merging into `dev`, the Primary Director (or human owner) independently inspects:
   - Diff stays strictly within the linked issue's acceptance criteria (no unrequested refactors or scope creep).
   - No forbidden changes (secrets, prod config, mock leaks, or bypassed checks).
   - Verification commands actually passed on the final commit.
4. **Escalation on conflict:** If the secondary agent hits an ambiguity, failing test outside its scope, or a Hard-Stop condition ([WF 5](05-deployment-and-pr-gate.md)), it stops and reports back to the Primary Director rather than improvising.
