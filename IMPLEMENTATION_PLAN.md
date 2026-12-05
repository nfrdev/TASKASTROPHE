# TASKASTROPHE — Implementation Plan

**Planning basis:** existing Studio-only place; no filesystem source mapping

## Phase 0 — Audit and approval

Status: **Complete conditionally**.

- Correct the audit and architecture records.
- Confirm the existing place is the source of truth.
- Approve open design decisions, the remote contract, physics spike, and MVP acceptance criteria.

**Gate:** owner approves the workflow and unresolved mechanics before place changes begin.

## Phase 1 — GDD and UX lock

1. Finalize the solo, two-player, three-player, and four-player rules for `The Impossible Delivery`.
2. Lock object dimensions, grip count, route geometry, hazard behavior, recovery feedback, and outcome rules.
3. Resolve late join, leader disconnect, abandon, timer, and failure behavior.
4. Confirm briefing, mission HUD, reset feedback, and results states against `VISUAL_UI_SYSTEM.md` and `UI_UX_SPEC.md`.

**Gate:** one end-to-end mission can be described without ambiguous actions or states.

## Phase 2 — Studio foundation and technical contracts

Use the existing place; do not create a second place or introduce Rojo.

Planned Explorer destinations:

- `ReplicatedStorage/Shared/Config` — pure constants and UI/input configuration.
- `ReplicatedStorage/Shared/Types` — mission and interaction types.
- `ReplicatedStorage/Remotes` — server-created RemoteEvents documented by `REMOTE_API_CONTRACT.md`.
- `ServerScriptService/ServerBootstrap` — ordered server startup.
- `ServerScriptService/Services/MissionService` — mission state and participants.
- `ServerScriptService/Services/InteractionService` — intent validation and rate limits.
- `ServerScriptService/Services/PhysicsInteractionService` — grip/constraint experiment and cleanup.
- `ServerScriptService/Services/RecoveryService` — bounds, stuck detection, and reset.
- `StarterPlayer/StarterPlayerScripts/ClientBootstrap` — client startup and controller wiring.
- `StarterGui/MainGui` — only the minimal approved briefing, HUD, reset, and results UI.
- `Workspace/MissionRuntime` — test route, delivery zone, object, grip points, and recovery bounds.

**Gate:** ownership, script locations, remote payloads, lifecycle order, and cleanup rules are explicit.

## Phase 3 — Vertical-slice map and mission state

1. Add a compact route, pickup area, doorway/turning challenge, simple hazard, and delivery zone to `Workspace/MissionRuntime`.
2. Add one oversized object with visible grip points.
3. Add server bootstrap and explicit mission states: `Briefing`, `Active`, `Completed`, `Abandoned`, `Cancelled`, and any approved failure state.
4. Create remotes once on the server and reject malformed or out-of-state requests.
5. Keep rewards and persistence out of this phase.

**Gate:** the mission starts, resets, and transitions without client-owned state.

## Phase 4 — Physics spike and recovery

1. Prototype server-created constraints.
2. Prototype the constrained/kinematic controller.
3. Measure input lag, jitter, position error, doorway success, recovery success, frame rate, server cost, and two/four-player behavior.
4. Test no delay, 120 ms, and 300 ms simulated delay where available.
5. Select one model based on repeatable Studio evidence.
6. Add cleanup for release, death, reset, disconnect, mission end, invalid state, and out-of-bounds recovery.

**Gate:** the selected model is recoverable, understandable, and stable enough for repeated two-player and four-player tests.

## Phase 5 — Objective completion and minimal UI

1. Validate delivery using server-side zone checks and a short stability window.
2. Add objective state, grip count, interaction hints, reset feedback, and results presentation.
3. Ensure every button performs a real server-backed action or is clearly disabled.
4. Verify responsive layout, safe areas, touch target size, and gamepad focus behavior.

**Gate:** the complete vertical slice is playable on PC and touch, with gamepad checked where available.

## Phase 6 — Multiplayer QA gate

Run the required Studio matrix:

- Solo fallback.
- Two-player repeated completion.
- Four-player grip and completion behavior.
- Disconnect/reset while gripping.
- Out-of-bounds and stuck recovery.
- Remote replay and duplicate-transition attempts.
- Mission replay without stale constraints or state.
- PC, phone portrait/landscape, tablet, and gamepad checks where available.

**Gate:** all MVP acceptance criteria pass with recorded Studio evidence, or blockers are explicitly documented.

## Deferred phases

Only after the vertical-slice gate: crew lobby/matchflow, persistence, rewards, cosmetics, garage presentation, additional contracts, audio/VFX polish, analytics, and release configuration.

## Critical path

Approval → existing-place foundation → mission route/object → server bootstrap/remotes → mission state → interaction validation → physics spike → recovery/cleanup → server completion → minimal UI → multiplayer QA.
