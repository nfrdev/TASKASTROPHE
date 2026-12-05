# PROMPT 03 — Produce the technical architecture

Act as a senior Roblox network/gameplay architect. Read the audit, GDD, UI spec, and architecture blueprint. Do not build the whole game.

## Objective
Design a maintainable, secure Roblox architecture for the first vertical slice and a clear expansion path.

## Required sections
1. Explorer/project tree matched to the actual workflow (Studio-only or existing Rojo).
2. Server/client/shared responsibilities.
3. Service and controller responsibilities.
4. Startup and dependency order.
5. Mission, crew, interactable, and player-data state machines.
6. RemoteEvent/RemoteFunction inventory with payload examples, sender, receiver, validation, and error responses.
7. Server validation matrix: type, length, numeric range, distance, permission, mission state, cooldown, rate limit, object existence, and idempotency.
8. Physics network ownership options and experiment plan for the shared object.
9. Persistence schema with `schemaVersion`, load/save lifecycle, retry strategy, and test data separation.
10. Cleanup, disconnect handling, and resource lifecycle.
11. Logging/diagnostics and Studio multiplayer test plan.
12. Performance budgets and likely bottlenecks.

## Mandatory technical rules
- The server owns mission state, objective completion, rewards, player data, crew permissions, and critical object interaction decisions.
- Client requests are untrusted intent, never authoritative transforms or rewards.
- Avoid client-trusted `Touched`/ProximityPrompt outcomes; validate server-side.
- Evaluate server ownership for critical physics objects, but benchmark responsiveness and latency rather than assuming one ownership model is always best.
- No experimental API without verifying current Creator Hub status.
- Use DataStoreService safely with `pcall`, bounded retry/backoff/jitter, and `UpdateAsync` where required.
- No third-party dependencies unless reviewed and approved.

## Deliverables
- Update `ARCHITECTURE_BLUEPRINT.md`.
- Create `REMOTE_API_CONTRACT.md`.
- Create `DATA_SCHEMA.md`.
- Create `PHYSICS_TECH_SPIKE_PLAN.md`.
- Create `TEST_ARCHITECTURE.md`.

Stop for architecture review before implementation.
