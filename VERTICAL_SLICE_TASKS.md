# TASKASTROPHE — Vertical-Slice Tasks

## VS-01: Confirm Studio workflow

- **Goal:** identify whether to use Studio-only or Rojo-managed files.
- **Prerequisite:** owner supplies or confirms a place/workflow.
- **Output:** exact Explorer and DataModel layout.
- **Acceptance:** no tooling is imposed when not already used.

## VS-02: Create test place

- **Goal:** add spawn, compact route, delivery zone, and one oversized object.
- **Prerequisite:** VS-01.
- **Output:** placeholder test map and server-visible markers.
- **Studio test:** start local server and verify 1-4 player spawn.
- **Acceptance:** no external asset dependencies are required.

## VS-03: Add bootstrap and remotes

- **Goal:** create server bootstrap and the minimal remote API.
- **Prerequisite:** approved remote contract.
- **Output:** server bootstrap, shared types, and remotes.
- **Checks:** remotes initialize once and contain no client-defined authority.
- **Acceptance:** all remotes are documented.

## VS-04: Add mission state machine

- **Goal:** implement server-owned briefing, active, completed, failed, abandoned, and cancelled states.
- **Prerequisite:** VS-03.
- **Acceptance:** duplicate transitions are harmless and terminal states are idempotent.

## VS-05: Add interaction validation

- **Goal:** validate grip/release intent before creating constraints.
- **Prerequisite:** VS-02 and VS-03.
- **Checks:** distance, mission state, cooldown, capacity, object/grip existence.
- **Acceptance:** invalid and replayed requests receive bounded rejection.

## VS-06: Run physics tech spike

- **Goal:** compare server constraints and constrained/kinematic movement.
- **Prerequisite:** VS-02 and VS-05.
- **Output:** recorded metrics and selected model.
- **Acceptance:** repeatable two-player and four-player behavior at target latency.

## VS-07: Add reset/recovery

- **Goal:** recover stuck, out-of-bounds, disconnected, and reset-player cases.
- **Prerequisite:** selected physics model.
- **Acceptance:** no grip or constraint remains after cleanup.

## VS-08: Add objective completion

- **Goal:** validate server-side delivery-zone state.
- **Prerequisite:** VS-04 and VS-06.
- **Acceptance:** client cannot complete or award the mission; completion is idempotent.

## VS-09: Add minimal UI

- **Goal:** objective, grip hints, feedback, and results.
- **Prerequisite:** approved UI states and VS-08.
- **Acceptance:** actions work on PC, touch, and gamepad; UI does not obscure route.

## VS-10: Multiplayer QA pass

- **Goal:** execute the MVP matrix.
- **Prerequisite:** VS-09.
- **Acceptance:** all critical vertical-slice criteria pass or are recorded as blockers.

## Critical path

Workflow -> test place -> bootstrap/remotes -> mission state -> interaction validation -> physics spike -> recovery -> server completion -> minimal UI -> multiplayer QA.
