# Environment Limits & Production Parity (`ENV-LIMITS.md`)

Compare staging and production ceilings so heavy features are tested under realistic constraints before release.

## Resource Parity Table

| Resource | Local Dev | Staging (`server-1`) | Production (`server-2`) | Notes / Guardrail |
| :--- | :--- | :--- | :--- | :--- |
| **RAM** | 8 GB+ | 2 GB | 4 GB | Cap Node/worker heap below container limit |
| **CPU** | Host cores | 2 vCPU | 2 vCPU | Avoid blocking main event loop > 50ms |
| **Disk / Storage** | Local SSD | 20 GB | 50 GB | Enforce upload size limits & temp cleanup |
| **DB Connections** | 20 | 25 | 50 | Pool max per app instance <= 10 |
| **Max Upload Size** | 10 MB | 10 MB | 10 MB | Enforce at reverse proxy + API route |
| **External API Quota** | Mock / Emulated | 60 req/min | 600 req/min | Zero third-party keys required locally |

## Heavy-Feature Parity Test Command

Run this before merging any PR that introduces file processing, batch jobs, large exports, or memory-intensive queries:

```bash
# Example: run app/test worker inside production-parity RAM & CPU limits
docker run --rm \
  --memory="2g" \
  --cpus="2.0" \
  --env-file .env.test \
  <project-image>:test \
  npm run test:heavy
```

### Pass Criteria
- Peak RSS stays below **80%** of target container RAM.
- P95 latency stays within budget under simulated concurrency.
- Zero OOM kills, unhandled rejections, or leaked temp files.
