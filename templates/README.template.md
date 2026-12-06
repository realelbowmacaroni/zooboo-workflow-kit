# <Project Name>

> One-sentence description of what `<Project Name>` does and who it is for.

## 1. User Guide / Quickstart

- **Live / Staging URL:** `https://app.example.com` *(replace or remove if CLI/library)*
- **What you can do:**
  - `<Core capability 1>`
  - `<Core capability 2>`
  - `<Core capability 3>`

See [User Guide](./docs/user/README.md) for full walkthroughs and FAQs.

## 2. Simple Dev Setup

Zero third-party API keys are required for local development.

**Linux / macOS / WSL:**
```bash
./setup-dev.sh --non-interactive --seed
```

**Windows (PowerShell):**
```powershell
.\scripts\setup-dev.ps1 -NonInteractive -Seed
```

**Run Tests:**
```bash
# Replace with your repo's test command
npm test
```

For flags (`--infra-only`, `--reset`, `--dry-run`) and AI agent commands, see [docs/dev/local-dev-ai.md](./docs/dev/local-dev-ai.md).

## 3. Documentation Map

| Area | Path | Purpose |
| :--- | :--- | :--- |
| User Docs | [`docs/user/`](./docs/user/) | End-user guides, tutorials, FAQs |
| Dev & Ops | [`docs/dev/`](./docs/dev/) | Local bootstrap (`local-dev-ai.md`), `ENV-LIMITS.md` |
| Architecture | [`docs/architecture/`](./docs/architecture/) | System design, ADRs, API/data contracts |
| Versions | [`docs/versions/`](./docs/versions/) | Per-version specs (`vX.Y/SPEC.md`, frozen on release) |
| Collaboration | [`docs/collaboration/`](./docs/collaboration/) | `HOW-WE-WORK.md`, `WORKFLOW-CONFIG.md`, `LOCKS.md` |
