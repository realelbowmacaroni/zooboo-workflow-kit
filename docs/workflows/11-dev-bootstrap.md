# WF 11: One-Command Dev Bootstrap

Both humans and AI agents must be able to go from a fresh clone to a working local stack with **one non-interactive command** and **zero third-party API keys**.

## Bootstrap Scripts

Provide cross-platform entrypoints at the repo root / `scripts/`:

- **POSIX (Linux / macOS / WSL):** `./setup-dev.sh`
- **Windows (PowerShell):** `./scripts/setup-dev.ps1`

### Required Flags

| POSIX Flag | PowerShell Flag | Behavior |
| :--- | :--- | :--- |
| `--non-interactive` | `-NonInteractive` | Never prompt for stdin; fail fast with actionable error if a prerequisite is missing |
| `--seed` | `-Seed` | Load deterministic local fixture/seed data after migrations |
| `--infra-only` | `-InfraOnly` | Start backing services (DB, cache, queues) without starting app servers |
| `--reset` | `-Reset` | Tear down local volumes/state and rebuild cleanly from scratch |
| `--dry-run` | `-DryRun` | Print planned steps and checks without mutating files, containers, or databases |

### Machine-Readable Output Contract

End every run with a deterministic status line so CI and AI agents can parse the outcome reliably:

- `STATUS=READY` — Environment bootstrapped and health checks passed.
- `STATUS=DRY_RUN_OK` — Dry-run validation succeeded.
- `STATUS=FAILED REASON=<short_code>` — Exited non-zero with a clear reason.

### Zero Third-Party Keys Locally

Local development must boot cleanly without paid or external credentials (OAuth secrets, Stripe, LLM keys, SMTP). Use local emulators, mail catchers, or safe dev-only defaults in `.env.example` so any contributor or agent can run the full stack offline or in a clean sandbox.

## AI Bootstrap Runbook (`docs/dev/local-dev-ai.md`)

Maintain `docs/dev/local-dev-ai.md` with exact copy-paste commands for:

1. Bootstrapping (`--non-interactive --seed`)
2. Running unit, integration, and E2E tests
3. Checking service health and ports
4. Resetting state (`--reset`)

This prevents AI agents from burning tokens guessing package managers, Node/Python versions, or database startup commands.
