# WF 7: 3-Step Frontend Workflow

Frontend work progresses through three strict stages so UX flaws are caught in cheap prototypes, visual direction is settled once, and production UI never ships with leftover mock data.

**Manual first.** AI builds; humans judge. AI may draft stories and scaffold screens, but a model never decides whether a layout or flow feels right, never grades taste, and never signs anything. The human reviewers' own notes are the constraint source every later AI change must follow.

## Step 1: User Stories, Sandbox & Greybox

`sandbox/` is the plan for the frontend before it is implemented. It exists only for humans to review layouts and UX by hand, and later the UI once a theme is applied, so nobody approves a design they never actually opened.

### 1a. Write the user stories first

Do not one-shot screens or mocks with AI. Before any greybox is built, write a story for every feature.

**Draft first, in plain words.** For each feature, answer these before writing anything formal:
- How do we make this easy (or deliberately hard) for the user?
- How do we make it encouraging (or, for risky actions, appropriately discouraging)?
- Which proven methods, components, layouts or user journeys already solve this?

**What a story must contain before it can be signed:**

1. **Who and why.** "As a ⟨persona⟩, I want ⟨goal⟩, so that ⟨outcome⟩." One goal per story.
   - The persona is a real kind of user with concrete context, taken from user research, tester feedback or audits where possible. "A user" doesn't count.
   - No UI words in the story. "I want a button" fails; the button belongs in the greybox.
2. **Friction intent, with numbers.** Pick one:
   - **Low friction** (the core loop): the most taps or clicks, the most screens, and a time target, for both first-time and returning users. Say what the user must already know; if it's anything, the screen has to teach it.
   - **Deliberate friction** (deleting an account or data, discarding work, signing out on a shared device): name the safeguard (a confirm dialog that explains the consequence, typing to confirm, re-entering a password, an undo window) and the recovery path. State the consequence plainly, never guilt-trip, never hide the action.
3. **Motivation, honestly.** What tells the user it worked, and why they would come back. Feedback uses real data the app actually has. **Banned:** fake numbers, invented social proof, streaks or nags that don't serve the goal, and confirm-shaming. For actions that should feel discouraging, the brakes come from clarity, not punishment.
4. **Proven pattern, cited.** Name the pattern and a real reference (an app, a video, a design-system guideline) and say why it fits this persona and goal. "Looks nice" doesn't count. Map the **user journey** from the entry point (including where users arrive from) to the outcome.
5. **Acceptance criteria**, written as Given / When / Then, checkable by a tester who is not told where to tap. Cover all six state classes:
   1. Happy path
   2. First-time / onboarding (vs returning user)
   3. Empty state
   4. Error state (validation and server)
   5. Offline / slow network, and what still works
   6. Back, cancel, undo / recovery
6. **Evidence.** Link the research finding, tester comment or reference behind the story. With none, tag it **`ASSUMPTION – test before signing`**; an assumption can't be signed until a real person has tried it.
7. **Cost and accessibility.** API calls per screen, what is cached, what happens without a connection. Touch target size, contrast, text scaling, and the smallest supported screen width.
8. **Traceability, both ways.** Every screen, pop-up, toast and empty state in the greybox lists the story IDs it serves. An element that serves no story is removed; a story with no screen means the greybox is incomplete.

**Red flags (any one rejects the story):** the persona is missing or just "user"; the story contains UI; it says "easy", "intuitive" or "engaging" with no number or criterion; it covers only the happy path; it has no evidence and no assumption tag; it cites a pattern with no reference; a risky action has no safeguard or no recovery; a greybox element maps to no story.

**Sign-off:** signers (the owner in `mode: solo`; 2–3 members in `mode: team`) check sections 1–8 for every story themselves. One failed criterion fails the story; one failed story rejects the greybox.

**Story template**

```text
ID: <version>-<feature>-<n>
As a <persona>, I want <goal>, so that <outcome>.
Friction: low (≤ N taps / N screens / N s) | deliberate (safeguard: …, recovery: …)
Motivation: <real feedback shown>
Pattern: <name> (ref: <app / guideline>), why: <…>
Journey: <entry> → <step> → … → <outcome>
Acceptance: Given/When/Then × (happy, first-time, empty, error, offline, back/undo)
Evidence: <link> | ASSUMPTION – test before signing
Cost: <API calls, cache, offline>
A11y: <touch targets, contrast, text scale, smallest width>
Screens: <sandbox routes / pop-ups / toasts>
AI use: none | <what the AI did, e.g. drafted acceptance rows>
Human review: <name> checked persona, numbers, evidence links, acceptance rows, assumptions tested (<date>)
Signed: <name>, <name>
```

### 1b. AI assists, a human owns every story

A story with any human step missing is unsigned, whatever an AI says.

| Part | AI may | A human must, personally |
| :--- | :--- | :--- |
| Draft answers | Brainstorm options, ask follow-up questions | Choose the answers and write them in their own words |
| Who and why | Suggest personas from research text you paste in | Pick the persona from real findings and confirm the goal is what users actually said |
| Friction | Count taps and screens; suggest safeguards | Set the limits; choose the safeguard and recovery |
| Motivation | Suggest kinds of feedback | Confirm it uses data the app really has, nothing faked |
| Pattern | Suggest patterns and references | Open the reference and confirm it shows what the story claims |
| Acceptance | Draft Given/When/Then rows; point out missing states | Read every row, fix it, confirm a tester could check it |
| Evidence | Summarize comments you give it, with links | Open every link and confirm it says what the story claims. **AI never supplies evidence or links on its own.** |
| Assumptions | Point out claims with no evidence | Test with a real person before removing the tag. **AI never marks an assumption as tested.** |
| Cost and a11y | List API calls; check sizes on a greybox | Confirm against the backend and on a real device |
| Traceability | Map greybox elements to story IDs | Check the map element by element |
| Red flags | Run the list as a first pass | Run it again; the human pass is the one that counts |
| Sign-off | Nothing | Sign. **AI cannot sign or count as a signer.** |

Pasting AI output in unchanged counts as **not reviewed**. A story whose evidence or reference turns out to be made up is rejected along with the greybox built on it, and whoever signed it re-checks every other story they signed.

### 1c. Build the sandbox

Build interactive, unstyled (or low-fidelity) prototypes inside `sandbox/` before touching production frontend code.

- **Clickable App Shell from Day 1:** Always wire a working shell and router so reviewers can click through the full journey—never build dead, isolated static pages.
- **Built from the signed stories:** every route and element traces to a story ID (1a, section 8).
- **No Code Audits on Throwaway Greyboxes:** Do **not** run lint perfection passes, security audits, bug hunts or fake-data optimization on `sandbox/`. The only sandbox changes are (a) fixes for the reviewers' verbatim notes, (b) linking greyboxes together, and (c) an approved art/theme pass (Step 2). Code audits belong on the real app.

### 1d. Manual walkthrough and page records

- **Mandatory Manual Walkthrough:** A human opens the greybox on a real browser or phone, clicks through it end-to-end, and signs off (per [WF 8](./08-manual-verification.md)) before Step 2.
- **Verbatim notes only:** review notes are written in the reviewer's own words. A bare "approved", an AI summary, or an AI code audit does not count as a review. Being a UX novice is fine: "this feels off here" is a valid note; you don't need to explain why.
- **All design input now:** raise layout, flow, wording and UX opinions during this step. "I'll comment later" is not allowed; late objections from people who skipped the walkthrough are waived.
- **Page record:** keep one short note per page in `docs/versions/<vX.Y>/pages/<page>.md`: who the page is for and what they are trying to do (one paragraph), the story IDs it serves, and every reviewer decision and note **verbatim** with its date and status. AI changes to the page follow this record; when a note and an AI suggestion conflict, the note wins.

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
