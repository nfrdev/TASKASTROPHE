# TASKASTROPHE — Development Roadmap & Gates

## Phase 0 — Audit and product lock

**Output:** project audit, confirmed workflow, concise requirements, unresolved decisions, initial risk register.  
**Gate:** project structure and development path are understood. No broad implementation yet.

## Phase 1 — Game design and UI specification

**Output:** GDD, mission loop, first vertical slice, wireframe descriptions, screen states, responsive UI rules, component/token specification.  
**Gate:** one mission can be described end-to-end without vague mechanics; all UI controls and states are accounted for.

## Phase 2 — Technical architecture

**Output:** Explorer structure, service boundaries, state machines, remotes/payloads, data schema, physics prototype plan, test plan.  
**Gate:** server/client ownership is explicit; risks and test cases are documented.

## Phase 3 — Vertical slice prototype

**Output:** test map, two-player shared interaction, object movement, recovery, one objective, mission completion.  
**Gate:** two clients can complete a mission repeatedly without object soft-lock, severe jitter, duplicate rewards, or client-trusted completion.

## Phase 4 — Stabilize multiplayer and inputs

**Output:** four-player test, latency tests, leave/disconnect cleanup, mobile controls, device-adaptive hints, controller pass where available.  
**Gate:** stable and understandable for solo, two, and four players; controls remain accessible.

## Phase 5 — First playable experience

**Output:** garage hub, dispatch board, crew flow, 3 contract templates, results, basic cosmetics, versioned save data.  
**Gate:** end-to-end session can be completed and replayed; saved data survives rejoin and handles failed save/load safely.

## Phase 6 — Art, sound, animation, and content

**Output:** production UI assets, props, workwear, animation set, approved sounds, mission polish.  
**Gate:** visual identity is consistent and performance remains acceptable on target devices.

## Phase 7 — Playtest and balance

**Output:** playtest notes, funnel/retention hypotheses, difficulty tuning, bug fixes, accessibility improvements.  
**Gate:** new players understand the first objective; returning testers voluntarily replay; no critical blockers.

## Phase 8 — Release readiness

**Output:** privacy/safety review, moderation and reporting decisions, store assets, metadata, monetization configuration, analytics, rollback plan.  
**Gate:** all publishing checks and platform rules are verified in current Roblox Creator Hub guidance.

## Critical sequencing rule

Do not build the full progression, shop, avatar system, large map, or seasonal content before Phase 3 is proven. The central physics/teamwork mechanic is the largest gameplay risk and must be tested first.
