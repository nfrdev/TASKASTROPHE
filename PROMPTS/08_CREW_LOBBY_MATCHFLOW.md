# PROMPT 08 — Implement crew formation and mission flow

Build the smallest complete crew flow supported by the approved design.

## Required features
- Create/join/leave a crew with maximum size four.
- Server-authoritative leader identity and permissions.
- Ready/unready state.
- Selected contract display.
- Start only when all required checks pass.
- Handle leader disconnect (deterministic leader reassignment or crew cancellation; document selected behavior).
- Handle member disconnect and late join attempts.
- Provide clear client updates and error reasons.
- Do not allow a client to assign itself leader or add arbitrary user IDs.

## UX
Use the established UI tokens. Show crew slots, avatar thumbnail/identity, ready state, leader marker, selected contract, and a clear start button. Support mouse, touch, and controller focus where available.

## Security
Validate every crew request server-side, rate-limit join/leave/ready requests, verify capacity and current membership, and avoid trusting client snapshots as authoritative state.

## Deliverables
Crew service, minimal UI flow, remote contract update, manual tests for 1–4 members and disconnects, and concise implementation notes. Do not add matchmaking across servers unless explicitly approved.
