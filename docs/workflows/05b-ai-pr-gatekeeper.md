# Workflow 5b: AI PR Gatekeeper (Layer 2 — Semantic Review)

> **Scope:** Optional Per-Repo (Recommended for `mode: team`; **OFF by default** in `mode: solo`)  
> **Goal:** Add a semantic AI diff-vs-spec review layer on top of the deterministic PR Spec Gate so teammates (and external agents) cannot merge slop, mock leaks, or disguised out-of-scope features while the codeowner is away.

---

## 1. Layer 1 vs. Layer 2: Why Both Exist

| Layer | Mechanism | Scope | What It Catches | What It Cannot Catch |
| :--- | :--- | :--- | :--- | :--- |
| **Layer 1 (Always On)** | Deterministic GitHub Action ([`pr-spec-gate.yml`](../../templates/github/workflows/pr-spec-gate.yml)) in [WF 5](05-deployment-and-pr-gate.md) | **Core** (`solo` & `team`) | Invalid branch names, `exp/*` targeting protected branches, missing `Closes #N` / `Refs #N` links, missing `verified:manual` on `staging → main` | Whether the actual code diff matches the linked issue, smuggles in a `DEFERRED` feature, introduces obvious bugs, or leaks `sandbox/` mocks into production |
| **Layer 2 (Optional)** | Semantic AI PR Gatekeeper (this workflow) | **Optional Per-Repo** (Recommended for `mode: team`; OFF by default in `mode: solo`) | Diff-vs-spec drift, disguised new features during a frozen milestone, mock/sandbox imports in production code, missing tests, broken edge cases, unapproved schema/API changes | Cannot replace human `manual-verify` ([WF 8](08-manual-verification.md)) or admin approval on `main` |

In `mode: solo`, the owner is already reviewing their own PRs and running local checks, so Layer 1 alone is usually sufficient. In `mode: team`, teammates may open PRs across time zones while the codeowner is asleep or offline—Layer 2 acts as an automated first-line semantic gatekeeper.

---

## 2. Operating Rules (Non-Negotiable)

1. **Skip Draft PRs:** Never review or fail a PR while `isDraft == true`. Authors and agents need freedom to push WIP checkpoints.
2. **Idempotent per Head SHA:** Record the reviewed `headRefOid` in a hidden HTML marker (`<!-- ai-gatekeeper:sha=<HEAD_SHA> -->`) inside the review body. If the PR's head SHA has not changed since the last review, skip it—never spam duplicate reviews.
3. **Structured Gate Verdict (`spec-gate: pass | hold | deny`):**
   - `spec-gate: pass` — Diff stays strictly within the linked issue and active `spec.md` (`IN-SCOPE`), no mock leaks or critical bugs detected, tests/checks align with the change.
   - `spec-gate: hold` — Ambiguous spec edge case, missing verification evidence, or minor fixes needed before merge (e.g., missing test coverage or unclear requirement needing `needs-owner`).
   - `spec-gate: deny` — Out-of-scope or `DEFERRED` feature smuggled into a `task/*` or `bugfix/*` PR, production code importing `sandbox/` or mock data, destructive/unsafe change, or critical bug.
4. **Always include "What IS allowed" guidance:** Every `hold` or `deny` review must explain *what failed* **and** state the exact allowed next step (e.g., revert the out-of-scope file, split the extra work into a `type:idea` issue in `vNext`, or move the prototype to an `exp/*` branch).
5. **Never silently auto-commit:** The gatekeeper posts a `gh pr review` and updates `spec-gate:*` labels only. It **never** pushes commits, rebases, or edits the author's branch.

---

## 3. Mode A — Local Server / Director Poll (Recommended, $0 Extra API Cost)

Run the gatekeeper on a scheduled loop from the codeowner's existing Director / local server agent (using your existing AI agent subscription—**$0 extra API key billing**).

### How It Works
1. A scheduled cron / automation task runs every 15–30 minutes (or on demand) on the codeowner's host.
2. It lists open, non-draft PRs targeting `dev` or `staging`:
   ```bash
   gh pr list --state open --json number,title,isDraft,headRefName,baseRefName,headRefOid,body,labels,reviews
   ```
3. For each PR where `isDraft == false`:
   - Check whether an existing review already contains `<!-- ai-gatekeeper:sha=<headRefOid> -->`. If yes, **skip**.
   - Read the PR diff (`gh pr diff <N>`), the linked issue (`gh issue view <issue>`), and the active milestone spec (`docs/versions/<active_version>/spec.md`, checking `IN-SCOPE` vs `DEFERRED`).
   - Evaluate the diff using the standalone prompt in [`templates/docs/collaboration/AI-GATEKEEPER-PROMPT.template.md`](../../templates/docs/collaboration/AI-GATEKEEPER-PROMPT.template.md).
   - Post a structured review via `gh pr review <N>` (`--comment` or `--request-changes`; reserve `--approve` only if the codeowner explicitly opts in to bot approvals).
   - Swap the `spec-gate:*` label atomically (`gh pr edit <N> --remove-label ... --add-label "spec-gate:<verdict>"`).

### Why Mode A Is Recommended
- **$0 incremental API cost:** Reuses your existing local agent/subscription instead of paying per-diff cloud API tokens.
- **Full repo context:** The local agent can inspect `spec.md`, `WORKFLOW-CONFIG.md`, `ENV-LIMITS.md`, and related source files directly without stuffing everything into a single cloud prompt.
- **Zero third-party secrets in GitHub:** No API keys stored in repository secrets.

---

## 4. Mode B — Cloud GitHub Action (Serverless, API Key)

If the codeowner does not keep a local host or scheduled Director running, run Layer 2 as a serverless GitHub Action triggered on `pull_request` (`opened`, `ready_for_review`, `synchronize`, `reopened`) when `github.event.pull_request.draft == false`.

### Minimal Setup Outline
1. Store **`GEMINI_API_KEY`** or **`ANTHROPIC_API_KEY`** in GitHub Repository Secrets (`Settings → Secrets and variables → Actions`).
2. Add a workflow `.github/workflows/ai-pr-gatekeeper.yml` with `permissions: { contents: read, pull-requests: write, issues: read }`:
   - Skip Draft PRs (`if: github.event.pull_request.draft == false`).
   - Fetch the PR diff, linked issue body, and `docs/versions/<active_version>/spec.md`.
   - Call the model API using the rubric from [`AI-GATEKEEPER-PROMPT.template.md`](../../templates/docs/collaboration/AI-GATEKEEPER-PROMPT.template.md), requesting structured JSON (`verdict`, `summary`, `findings`, `what_is_allowed`).
   - Post the review with the `<!-- ai-gatekeeper:sha=<HEAD_SHA> -->` marker and apply `spec-gate: pass | hold | deny`.
   - Fail the job (non-zero exit) on `deny` (and optionally on `hold`) so branch protection blocks the merge automatically.

> **Cost & Security Tip:** Cap diff size (e.g., ignore lockfiles and generated snapshots) and restrict the workflow from running on untrusted fork PRs with secrets (`pull_request`, never `pull_request_target` with checkout).

---

## 5. Branch Protection Pairing (`dev`)

Layer 2 only prevents unauthorized merges when paired with GitHub branch protection on `dev`:

- **Option 1 (Codeowner Approval Required):** Enable *"Require a pull request before merging"* + *"Require review from Code Owners"* on `dev` (via `.github/CODEOWNERS`). Teammates get instant AI feedback while you are away, and you do a fast final sign-off when back.
- **Option 2 (Gate-Enforced Self-Merge for Trusted Teams):** Require the Layer 1 `PR Spec Gate` check **and** either:
  - the Layer 2 `AI PR Gatekeeper` status check (Mode B), or
  - a lightweight label-check Action that requires `spec-gate: pass` (Mode A) before merging to `dev`.
- **Never relax `main`:** Production (`staging → main`) always requires human `verified:manual` ([WF 8](08-manual-verification.md)) and admin/codeowner merge regardless of AI verdict.

---

## 6. Enabling / Disabling WF 5b

In `docs/collaboration/WORKFLOW-CONFIG.md`:
- Set `WF 5b — AI PR Gatekeeper (Layer 2)` to `true` in `mode: team` (or `false` in `mode: solo`).
- Copy [`templates/docs/collaboration/AI-GATEKEEPER-PROMPT.template.md`](../../templates/docs/collaboration/AI-GATEKEEPER-PROMPT.template.md) into `docs/collaboration/AI-GATEKEEPER-PROMPT.md` if you want repo-specific checks (e.g., custom mock directories or forbidden file paths).
