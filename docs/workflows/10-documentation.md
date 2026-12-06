# WF 10: Documentation Workflow

Documentation is structured so new users, developers, and AI agents find the exact right document in under 30 seconds without wading through stale notes.

## Root `README.md` Priority Order

Keep the root `README.md` concise and ordered strictly by audience urgency:

1. **User Guide / Quickstart:** What the project does and the fastest path to run or use it.
2. **Simple Dev Setup:** One-command local bootstrap (see [WF 11](./11-dev-bootstrap.md)) and how to run tests.
3. **Documentation Map:** A clean table linking into `/docs/` so detailed specs live in their proper folders instead of bloating the README.

## Standardized 5-Folder `/docs/` Layout

```text
docs/
├── user/            # End-user guides, FAQs, feature walkthroughs
├── dev/             # Local setup, ENV-LIMITS.md, local-dev-ai.md, troubleshooting
├── architecture/    # System diagrams, ADRs, backend/data contracts
├── versions/        # Per-release specs & notes: docs/versions/vX.Y/ (frozen on release)
└── collaboration/   # HOW-WE-WORK.md, WORKFLOW-CONFIG.md, LOCKS.md
```

- **Version Freeze Rule:** Once a version ships, its `docs/versions/<vX.Y>/` folder is **frozen** as an immutable historical record. Future changes go into the next version's folder or into living docs (`user/`, `dev/`, `architecture/`).

## PR Docs-Updated Check

Every pull request must verify documentation impact before merge:

- [ ] User-facing behavior changed? → Update `docs/user/` or root `README.md`.
- [ ] Setup, env vars, or resource limits changed? → Update `docs/dev/` (`local-dev-ai.md`, `ENV-LIMITS.md`).
- [ ] Schema, API contract, or architecture changed? → Update `docs/architecture/`.
- [ ] No docs impact? → Explicitly note `Docs: N/A` in the PR description.
