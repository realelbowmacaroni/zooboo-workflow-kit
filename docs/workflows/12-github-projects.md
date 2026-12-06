# WF 12: GitHub Projects Dashboard (Optional Module)

> **Scope:** Optional (Per-Repo) · **Template:** [`templates/github/workflows/project-board-sync.yml`](../../templates/github/workflows/project-board-sync.yml)

## Philosophy

GitHub Projects is a **read-mostly visual dashboard**—providing a Kanban board and a 14-week Roadmap view—layered directly on top of your repository's native GitHub Issues.

- **Single Source of Truth:** GitHub **Issues + Labels + Milestones** remain the authoritative source of truth for scope, ownership, and release gates.
- **Zero Drift:** Because every card *is* a live GitHub Issue or PR, the board never drifts out of sync with code or sprint reality the way external tools (Notion, Trello, spreadsheets) inevitably do.
- **No Double Entry:** Contributors and AI agents continue working strictly through Issues, Labels, and PRs (WF 1, WF 2, WF 5); the board reflects state changes automatically.

---

## Standard Status Column Mapping

Configure the Project's `Status` single-select field with these seven columns. When multiple signals are present on an item, apply the highest-precedence status first:

| Precedence | Source Signal (Issues / Labels / PRs) | Project `Status` Column |
| :--- | :--- | :--- |
| 1 | Issue closed or PR merged | `Done` |
| 2 | Label `blocked` or `needs-owner` | `Blocked / Needs Owner` |
| 3 | Label `needs-manual-verify` | `Manual Verify` |
| 4 | PR marked `ready_for_review` | `In Review` |
| 5 | Label `c-lock:claimed` | `In Progress` |
| 6 | Label `c-lock:open` | `Ready` |
| 7 | Milestone `vNext` (or newly opened unlabelled issue) | `Backlog` |

### Recommended Project Views

1. **Kanban Board (`Board` layout):** Group by `Status` using the seven columns above. Filter by active Milestone (e.g., `milestone:v0.2`) for daily execution.
2. **14-Week Roadmap (`Roadmap` layout):** Plot `megaphase` and `phase` issues across your 14-week cadence using `Start date` / `Target date` fields or Milestone due dates so stakeholders can see weekly vertical-slice progress at a glance.

---

## One-Time Setup via `gh` CLI

Run these commands once as the repository owner to create, link, and populate the board:

```bash
# 1. Grant the GitHub CLI access to GitHub Projects v2
gh auth refresh -s project

# 2. Create the Project (use "@me" for personal repos or your org slug for org repos)
gh project create --owner "@me" --title "<Repo Name> Roadmap"
# Note the returned Project number (e.g., 3)

# 3. Link the Project to your repository so it appears under the repo's Projects tab
gh project link <PROJECT_NUMBER> --owner "@me" --repo "<owner>/<repo>"

# 4. Backfill existing open issues onto the board
for url in $(gh issue list --repo "<owner>/<repo>" --state open --limit 200 --json url --jq '.[].url'); do
  gh project item-add <PROJECT_NUMBER> --owner "@me" --url "$url"
done
```

Next, open the Project in the GitHub web UI → **Settings → Status** and ensure the seven options match the **Standard Status Column Mapping** table above (`Backlog`, `Ready`, `In Progress`, `In Review`, `Blocked / Needs Owner`, `Manual Verify`, `Done`).

Record the Project number in `WORKFLOW-CONFIG.md`:

```yaml
github_project_number: 3
```

---

## Automation

### Tier 1: Built-In GitHub Project Workflows (Free, Zero Secrets)

Inside your Project's **Workflows** menu (top-right `...` → **Workflows**), enable the built-in automations:

- **Auto-add to project:** Automatically add newly opened issues and PRs from `<owner>/<repo>`.
- **Item closed:** Automatically move closed issues and merged PRs to `Done`.
- **Item reopened:** Automatically move reopened items back to `Ready` or `Backlog`.

Tier 1 requires **no PATs, no secrets, and zero GitHub Actions minutes**.

### Tier 2: Optional `project-board-sync.yml` Action (Full Label & PR Sync)

To sync `c-lock:*`, `blocked`, `needs-owner`, `needs-manual-verify`, `vNext`, and PR `ready_for_review` transitions automatically, copy [`templates/github/workflows/project-board-sync.yml`](../../templates/github/workflows/project-board-sync.yml) to `.github/workflows/project-board-sync.yml`.

Because GitHub's default `GITHUB_TOKEN` cannot write to GitHub Projects v2, configure two repository settings under **Settings → Secrets and variables → Actions**:

1. **Repository Variable (`Variables` tab):** `PROJECT_NUMBER` — the integer Project number (e.g., `3`).
2. **Repository Secret (`Secrets` tab):** `PROJECT_TOKEN` — a Personal Access Token (classic with `project` scope, or fine-grained PAT with **Projects: Read and write** permission).

> **Safe-by-default CI behavior:** If `vars.PROJECT_NUMBER` or `secrets.PROJECT_TOKEN` is not yet configured, `project-board-sync.yml` prints a one-line skip message and exits `0` so it never blocks PRs or breaks CI before setup is complete.
