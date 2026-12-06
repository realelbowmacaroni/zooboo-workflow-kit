# WF 8: Manual Verification

Automated tests verify code paths; **Manual Verification** verifies real human usability, visual polish, and end-to-end staging behavior.

## Core Rules

1. **Human-Only Sign-Off:** Only a human reviewer may apply the `verified:manual` label or check off manual verification checkboxes. AI agents must never self-certify manual verification.
2. **No Bare Approvals or AI Summaries:** Comments like `"LGTM"`, `"approved"`, or AI-generated walkthrough summaries are **rejected**. Verification requires structured verbatim human notes.
3. **Bugs Become `bugfix` Issues:** Any defect found during a walkthrough must be filed as a tracked `bugfix` issue (linked to the `manual-verify` issue). Never rely on ad-hoc chat pings to track fixes.

## Verbatim Human Notes Template

Paste and complete this block directly in the `manual-verify` issue or PR comment:

```markdown
### Manual Verification Notes
- **Commit:** `<git-sha>`
- **Env:** `local | staging` (`<url-or-port>`)
- **Flows walked:**
  1. `<flow name and route>`
  2. `<flow name and route>`
- **Verbatim notes:**
  - <exact observations, friction points, or pass confirmation in the reviewer's own words>
- **HITL AI role:** `none | transcription/censoring only`
```

> **HITL AI Rule:** If a human dictates notes verbally or needs sensitive strings redacted, AI may perform **transcription/censoring only**—never invent observations or rewrite judgments.

## Weekly Quorum Rule

To prevent verification bottlenecks while preserving accountability:

- **Solo Mode (`mode: solo`):** `1 / 1` sign-off required by the repo owner.
- **Team Mode (`mode: team`):** Require **≥ 50% of active team members** to submit verbatim notes before the weekly cutoff (configured in `docs/collaboration/WORKFLOW-CONFIG.md`).
- **End-of-Week Silent-Waiver:** If the weekly cutoff passes and at least one human (the owner or designated lead) has completed full verbatim verification with zero unresolved P0/P1 blockers, non-responding reviewers count as a silent waiver so the release is not permanently stalled. Record the waiver in the issue comment.
