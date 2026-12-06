# Local Dev Bootstrap Runbook (AI & Humans)

Exact, non-interactive commands for this repository. **AI agents:** follow these commands verbatim instead of guessing package managers, env files, or startup steps.

## Prerequisites

- Docker / Compose (for local backing services)
- Runtime toolchain (e.g., Node.js 20+ / Python 3.11+ — replace with project versions)
- **Zero third-party API keys required.** `.env.example` provides safe local defaults.

## 1. One-Command Bootstrap

**Linux / macOS / WSL:**
```bash
./setup-dev.sh --non-interactive --seed
```

**Windows (PowerShell):**
```powershell
.\scripts\setup-dev.ps1 -NonInteractive -Seed
```

Expected final output line:
```text
STATUS=READY
```

## 2. Common Modes

| Goal | POSIX Command | PowerShell Command |
| :--- | :--- | :--- |
| Validate prerequisites only | `./setup-dev.sh --non-interactive --dry-run` | `.\scripts\setup-dev.ps1 -NonInteractive -DryRun` |
| Start DB/cache only | `./setup-dev.sh --non-interactive --infra-only` | `.\scripts\setup-dev.ps1 -NonInteractive -InfraOnly` |
| Wipe volumes & rebuild | `./setup-dev.sh --non-interactive --reset --seed` | `.\scripts\setup-dev.ps1 -NonInteractive -Reset -Seed` |

## 3. Local Services & Health Checks

| Service | Default URL / Port | Health Check |
| :--- | :--- | :--- |
| Frontend | `http://localhost:5173` | `curl -fsS http://localhost:5173` |
| Backend API | `http://localhost:8000` | `curl -fsS http://localhost:8000/health` |
| Database | `localhost:5432` | Managed by Compose healthcheck |

## 4. Test Commands

```bash
# Unit & integration tests (replace with project scripts)
npm test

# Lint & typecheck
npm run lint
npm run typecheck

# Mock-leak CI check
npm run check:mock-leak
```
