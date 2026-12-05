# PROMPT 06 — Prototype the shared physics interaction

Act as a senior Roblox physics/networking engineer. This is the highest-risk mechanic in TASKASTROPHE. Read `PHYSICS_TECH_SPIKE_PLAN.md`, `REMOTE_API_CONTRACT.md`, and the relevant Creator Hub references.

## Goal
Create a small, repeatable test where 2–4 players can coordinate to move one awkward oversized object through a doorway and into a delivery area.

## Required prototype behavior
- Object has clear visual grip/handle points.
- Player requests grab/release using input intent.
- Server checks character existence, distance, mission state, object state, grip availability, permissions, and request rate.
- Server creates/removes constraints or controlled attachments.
- Multiple players influence the object in a predictable, bounded way.
- Object motion is clamped to safe limits; no extreme velocity/force or deliberate player flinging.
- Object recovery works if it leaves bounds, is stuck, all holders disconnect, or mission ends.
- Delivery is validated by the server using an approved zone/overlap method and current mission state.

## Engineering approach
1. Inspect the current place and physics spike results.
2. Compare viable approaches (e.g. server-owned assembly with server-created constraints versus a constrained/kinematic controller).
3. Select the smallest approach supported by actual Studio measurements.
4. Document network ownership and latency trade-offs.
5. Keep client feedback responsive without making the client authoritative.
6. Clean up constraints, attachments, connections, and state on every exit path.

## Security
Never accept client-provided CFrame, Velocity, score, delivery confirmation, or reward. Treat client character movement and prompt signals as inputs that require validation. Add a server-side rate limit.

## Test matrix
- Solo.
- Two players holding separate handles.
- Three/four players.
- One player releases while others continue.
- Holder disconnects or resets.
- Object stuck against door/wall.
- Object outside bounds.
- High-latency simulation.
- Repeated remote spam / invalid object ID.
- Mission end while holding object.

## Deliverables
- Working prototype code and exact Explorer placement.
- `PHYSICS_INTERACTION_NOTES.md` with chosen design, measurements, and alternatives rejected.
- Test results separated into actual Studio results vs code inspection.
- Known issues and tuning values.

Do not add additional mission content or progression. Stop when the acceptance criteria are met or clearly explain the blocker.
