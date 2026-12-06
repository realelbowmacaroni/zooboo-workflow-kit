## Linked Issue

<!-- Required for task, bugfix, plan-task, and hotfix PRs. Use Closes #123 or Refs #123. Use `Closes #N` only when this PR meets every done-when box of #N; otherwise `Refs #N`, and list what's left. -->
Closes #

## PR Type

<!-- Check one -->
- [ ] `task` — Planned version task (`task/<issue>-<slug>`)
- [ ] `bugfix/adjustment` — Fix or hardening for an existing flow (`fix/<issue>-<slug>`)
- [ ] `plan-task` — Spec, ADR, or roadmap planning (`plan/<issue>-<slug>`)
- [ ] `hotfix` — Urgent production fix (`hotfix/<issue>-<slug>`)
- [ ] `integration` — Branch promotion (`dev -> staging` or `staging -> main`)

## Summary

<!-- Briefly describe what changed and why. -->

## Scope Check

- [ ] Changes stay strictly within the linked issue's spec and done-when criteria.
- [ ] No out-of-spec or deferred (`vNext`) features were added.
- [ ] Any mid-work ideas discovered were filed separately as `type:idea` (`vNext`) issues.

## Verification Checklist

- [ ] CI checks pass (lint, typecheck, unit/integration tests, build).
- [ ] Real backend/API endpoints are wired end-to-end (no mock leaks, stub handlers, or sandbox imports in production paths).
- [ ] Documentation updated (or N/A — explain below if N/A).

### Verification Evidence

<!-- Paste test output, screenshots, or local verification notes. -->

## Manual Verification Link

<!-- Required for `staging -> main` promotion PRs: link the `type:manual-verify` issue carrying the `verified:manual` label. Leave N/A for non-release PRs. -->
- Manual Verification Issue: N/A (or `#<issue-number>`)
