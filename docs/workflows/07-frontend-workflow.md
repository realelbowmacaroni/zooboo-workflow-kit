# WF 7: 3-Step Frontend Workflow

Frontend work progresses through three strict stages so UX flaws are caught in cheap prototypes, visual direction is settled once, and production UI never ships with leftover mock data.

## Step 1: Sandbox & Greybox

Build interactive, unstyled (or low-fidelity) prototypes inside a dedicated `sandbox/` folder before touching production frontend code.

- **Clickable App Shell from Day 1:** Always wire a working shell and router so reviewers can click through the full journey—never build dead, isolated static pages.
- **Strict User-Story Rigor:** Every greybox flow must be backed by a written user story containing:
  - **Real Persona:** Named role with concrete context (not generic "User").
  - **Friction Budgets:** Explicit target limits (e.g., max taps/clicks, max screens to complete the task).
  - **Given / When / Then States:** Cover all six state classes:
    1. Happy path
    2. First-time / onboarding
    3. Empty state
    4. Error state
    5. Offline / slow network
    6. Undo / recovery
  - **Evidence vs Assumptions:** Cite real user/domain evidence; tag every unvalidated guess explicitly as `ASSUMPTION`.
  - **Story-to-Screen Traceability:** Map each story ID to the exact sandbox route/screen that satisfies it.
  - **AI-Assisted, Human-Owned:** AI may help draft stories and scaffold greybox routes, but a human owns the product decisions and flow judgment.
- **No Code Audits on Throwaway Greyboxes:** Do **not** run lint perfection passes, security audits, or bug-hunt PR reviews on throwaway `sandbox/` prototypes. Optimize purely for UX clarity and speed.
- **Mandatory Manual Walkthrough:** A human must click through the greybox end-to-end and sign off (per [WF 8](./08-manual-verification.md)) before moving to Step 2.

## Step 2: Theme Planning & Art Pass

Establish visual direction on the approved greybox before writing production components.

- **Character & Theme Guardrails:** Define typography, color tokens, spacing, contrast (light/dark), and tone guardrails in `docs/versions/<vX.Y>/THEME.md`.
- **If No Theme Exists Yet:**
  1. Propose **≥ 3 distinct themes** applied to **2–3 representative screens** (e.g., primary list, detail/editor, modal/form).
  2. Human reviewer picks **1 winning direction** (or combines explicit elements).
  3. Apply the chosen theme across the **full greybox**.
  4. Complete a **manual visual sign-off** before Step 3.

## Step 3: Production Implementation

Translate the signed-off prototype into production code.

- **Drafted as Implementation Tasks:** Break the approved screens into scoped version issues wired to real API endpoints (aligned with the Weekly Vertical-Slice Gate in [WF 6](./06-version-lifecycle.md)).
- **Real Backend Wiring Only:** Production components must fetch and mutate real backend state—never leave hardcoded arrays, stubbed fetchers, or `sandbox/` imports in production bundles.
- **Mock-Leak CI Check:** Enforce a CI check that fails the build if production source files import from `sandbox/` or contain flagged mock markers (e.g., `MOCK_DATA`, `TODO: wire real API`).
- **Side-by-Side Proof:** PRs implementing UI screens must attach side-by-side proof (approved greybox/theme reference vs live wired implementation screenshot) so reviewers can verify visual parity and live data rendering.
