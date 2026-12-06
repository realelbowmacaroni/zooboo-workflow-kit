# Workflow 1: Issue Task List & Branching

> **Scope:** Core (Always On)  
> **Goal:** Keep all active work visible, bounded, and collision-resistant using GitHub Milestones, a 3-level sub-issue hierarchy, and predictable branch names.

---

## 1. GitHub Milestone + Sub-Issue Hierarchy

Organize every release under a single active **GitHub Milestone** (e.g., `v1.0`, `v1.1`) plus one permanent **`vNext`** Milestone for deferred or unscheduled ideas.

```text
Milestone: v1.0
└── megaphase  (Release-level umbrella, e.g. "v1.0 Core Launch")
    ├── phase  (Logical stage or vertical slice, e.g. "Phase 1: Auth & Onboarding")
    │   ├── task           (Scoped implementation unit)
    │   ├── task           (Dedicated integration task for shared files)
    │   ├── bugfix         (Defect found during build or staging)
    │   └── manual-verify  (Human E2E walkthrough gate before release)
    └── phase  ("Phase 2: Primary Workflow")
        └── ...

Milestone: vNext
└── idea       (New feature requests & post-release enhancements — never mixed into active sprint)
```

### Issue Types & Labels

| Label | Level | Milestone | Purpose |
| :--- | :--- | :--- | :--- |
| `megaphase` | Top | Active version | Umbrella issue tracking all phases in the release |
| `phase` | Middle | Active version | Cohesive stage or weekly vertical slice |
| `task` | Leaf | Active version | Atomic, PR-sized unit of implementation |
| `bugfix` | Leaf | Active version | Reproducible defect fix (allowed after scope freeze) |
| `manual-verify` | Leaf / Gate | Active version | Human-only staging verification checklist ([WF 8](08-manual-verification.md)) |
| `idea` | Backlog | `vNext` | Unscheduled ideas routed out of the active milestone |

---

## 2. Managing Dependencies & Shared Files

### Use `blocked` Only for True Prerequisites
Apply the `blocked` label **only** when an issue genuinely cannot start until a specific prerequisite issue is merged (for example, an API endpoint depends on a database schema migration that does not exist yet).

- Always name the blocker in the issue body or comment: `Blocked by #<issue-id>`.
- Remove `blocked` immediately when the prerequisite PR merges.
- **Do not** use `blocked` for soft preferences or "nice to do second" ordering—overusing `blocked` stalls parallel contributors and autonomous agents.

### Dedicated Integration Step for Shared Files
When multiple parallel `task` issues would otherwise edit the same central files—such as:
- route registries (`routes.ts`, `router.py`),
- global navigation or layout shells,
- shared schema/type barrels (`index.ts`, `schema.prisma`), or
- central configuration files,

split the work so each parallel `task` builds its isolated module/component cleanly, and create a **dedicated integration `task`** (marked `blocked` by those leaf tasks) that wires them into the shared files in one clean PR. This eliminates repeated rebase conflicts across concurrent branches.

---

## 3. Branch Naming & Cleanup

Every working branch must follow `<type>/<issue-id>-<slug>`:

| Branch Pattern | Used For | Target Branch |
| :--- | :--- | :--- |
| `task/<issue-id>-<slug>` | Scoped `task` implementation | `dev` |
| `bugfix/<issue-id>-<slug>` *(or `fix/<issue-id>-<slug>`)* | `bugfix` issue | `dev` |
| `plan/<issue-id>-<slug>` | Specs, greybox prototypes, design docs | `dev` |
| `exp/<issue-id>-<slug>` | Isolated spike or experiment (never merged directly to protected branches) | Review only |
| `hotfix/<issue-id>-<slug>` | Emergency production fix | `main` (then back-merged to `staging` & `dev`) |

### Mandatory Repo Setting: Auto-Delete Head Branches
Enable **Settings → General → Pull Requests → Automatically delete head branches** in GitHub so merged `task/*`, `bugfix/*`, and `plan/*` branches are cleaned up automatically and never accumulate stale refs.

---

## 4. Native GitHub Issue Status Lifecycle

GitHub's native Issue Statuses track where every issue sits across its full lifecycle so work never gets stuck toggling only between `Backlog`, `Todo`, and `Done`:

```text
Backlog → Todo → In progress → In review → Done / Not planned / Duplicate
```

| Native Status | Trigger / Signal |
| :--- | :--- |
| **`Backlog`** | `vNext` milestone/label, `type:idea` (`idea`), `blocked`, `needs-owner`, or newly opened unlabelled issue |
| **`Todo`** | `c-lock:open` (in active milestone, unblocked) |
| **`In progress`** | `c-lock:claimed`, or active `type:megaphase` / `type:phase` (`megaphase` / `phase`) |
| **`In review`** | Open non-draft PR linking the issue (`Closes #N` / `Fixes #N` / `Resolves #N` / `Refs #N`) **or** `needs-manual-verify` |
| **`Done`** | Closed as completed |
| **`Not planned`** | Closed as rejected / out-of-spec |
| **`Duplicate`** | Closed as duplicate |

This lifecycle is synced automatically by [`project-board-sync.yml`](../../templates/github/workflows/project-board-sync.yml) (`sync-native-issue-status` job) using the default `GITHUB_TOKEN` (`issues: write`)—no extra PAT or GitHub Project configuration required. See [WF 12](12-github-projects.md) for details.

---

## 5. Issue Readiness Checklist

Before a `task` or `bugfix` is ready for pickup by a human or AI agent:
- [ ] Assigned to the active Milestone (or `vNext` if `idea`).
- [ ] Linked as a sub-issue under its parent `phase` (and `megaphase`).
- [ ] Clear acceptance criteria (testable outcomes, not vague wishes).
- [ ] Shared-file touchpoints isolated or assigned to a dedicated integration task.
- [ ] `blocked` label applied **only** if a hard prerequisite `#<id>` is still open.
- [ ] **Exactly one `area:*` label per `task`/`bugfix`.** A spec or tasklist item that spans areas is split into sibling tasks (for example a backend API task, then a frontend task marked `blocked` by it), and the parent `phase` lists both.
- [ ] **Acceptance criteria are copied verbatim from the spec or tasklist line, not summarized.** Every sub-item goes to exactly one issue, or is listed under "Out of scope → handled by #id".
- [ ] Issues created through the API/CLI by agents still fill every task-template section.

### Coverage Check (when splitting a phase)

Before any task under a phase is claimed, every tasklist line or sub-item must map to an issue. A sub-item with no issue is a gap: create the issue or list it as out of scope on the task that owns the rest of the line.

### Builder Readiness Refusal

A builder (human or AI) whose issue fails this checklist comments what is missing and does not start or claim it.
