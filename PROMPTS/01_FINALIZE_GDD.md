# PROMPT 01 — Finalize the Game Design Document

Act as a senior Roblox game designer and systems designer. Read the canonical project files and the project audit. Do not write production code.

## Objective
Turn TASKASTROPHE into a buildable, testable game design. Preserve the concept: cooperative physics-based jobs, social teamwork, recoverable comedy, short contracts, and a small crew community.

## Work
1. Define the player fantasy and the exact 30-second onboarding experience.
2. Specify the full session loop from garage spawn through contract selection, crew readiness, briefing, gameplay, results, and replay.
3. Fully specify “The Impossible Delivery” vertical slice: map flow, object dimensions conceptually, grip points, player roles, interactions, obstacle, objective checks, failure/recovery cases, and completion criteria.
4. Define solo, 2-player, 3-player, and 4-player variations. Do not make a full crew mandatory.
5. Define mission state machine and edge cases: player disconnects, leader leaves, player dies/resets, object stuck/out of bounds, mission timer if any, duplicate completion request, and player joins late.
6. Define mission data schema at the design level and distinguish authored content from runtime state.
7. Define rewards and cosmetic-only progression. Avoid pay-to-win.
8. Define a first release scope and explicit non-goals.
9. Propose two additional mission concepts that reuse the same interaction framework but introduce different teamwork verbs.
10. Create a risk register and playtest questions.

## Deliverables
- Update `GAME_DESIGN_DOCUMENT.md`.
- Create `MISSION_FLOW.md` with state diagrams in Mermaid or clear text.
- Create `MVP_ACCEPTANCE_CRITERIA.md` with measurable pass/fail checks.
- Create `OPEN_DESIGN_DECISIONS.md` only for genuinely unresolved choices; provide recommended defaults.

## Quality bar
Every action must specify who can perform it, what feedback occurs, what the server validates, and how the player recovers from failure. Avoid vague terms such as “fun,” “smooth,” or “polished” without observable criteria.

Stop after the design artifacts are internally consistent. Do not code.
