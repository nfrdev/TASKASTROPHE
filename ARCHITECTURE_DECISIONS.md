# TASKASTROPHE — Architecture Decisions

**Status:** Corrected after the Phase 0 Studio audit  
**Workflow:** Studio-only existing local place

## Locked decisions

| Topic | Decision | Rationale |
|---|---|---|
| Project workflow | Continue in `RobloxProject/TASKASTROPHE.rbxl` using Roblox Studio | The place exists and no Rojo/source mapping is present |
| Server authority | Mission state, completion, rewards, crew permissions, cosmetics, and persistence stay on the server | Prevents client spoofing and duplicate outcomes |
| Client responsibility | Input, presentation, hints, local transitions, and cosmetic effects only | Keeps shared state authoritative and reconcilable |
| Crew limit | 1–4 players | Matches the project brief and limits initial replication complexity |
| Vertical slice | “The Impossible Delivery” | Smallest test of shared physics, mission flow, and recovery |
| Runtime boundaries | Server code in `ServerScriptService`/`ServerStorage`; shared pure modules in `ReplicatedStorage`; client code in `StarterPlayer`/`StarterGui` | Matches Roblox execution and replication boundaries |
| Dependencies | No third-party frameworks, Rojo, Wally, paid plugins, or unapproved assets | Avoids undeclared workflow and licensing risk |
| UI | Native Roblox fonts and the locked visual token system | Supports readability and cross-platform consistency |
| Progression | Cosmetic-only direction; persistence and rewards deferred until mechanics stabilize | Avoids economy complexity before the core interaction is proven |

## Open decisions requiring approval or measurement

| Topic | Recommended default | Why it remains open |
|---|---|---|
| Physics model and ownership | Compare server-created constraints with a constrained/kinematic controller | Responsiveness, jitter, cost, and exploit resistance require Studio evidence |
| Object dimensions and grip count | Keep the first object compact and use two or more explicit grip points | Exact dimensions must be validated against the doorway and latency behavior |
| Solo assistance | Server-supported assisted grip or lighter alternate object | Solo must remain playable without weakening the cooperative test |
| Mission timer | Disabled for the vertical slice | Physics mishaps should recover rather than create arbitrary failure |
| Failure condition | Explicit abandon or server-defined genuine failure only | A physics mishap alone should not fail the mission |
| Late join | Disabled during an active vertical-slice mission | Avoids unresolved synchronization and spectator behavior |
| Reset trigger | Manual reset plus server-detected stuck/out-of-bounds recovery | Prevents permanent soft-locks while keeping reset bounded |
| Leader disconnect | Explicit transfer, cancel, or return-to-lobby rule | Requires the crew state machine to be defined |
| Rewards | Defer until mission completion and replay are stable | Prevents duplicate-reward work from obscuring mechanic validation |
| Data load failure | Temporary in-memory defaults only if approved | Persistence is out of scope for the initial mechanics gate |

## Authority and validation rules

- Clients send interaction intent, never authoritative transforms, rewards, or completion claims.
- Server handlers validate player permission, mission state, object/grip existence, distance, capacity, numeric bounds, and request rate.
- Server creates and cleans up critical constraints.
- Delivery uses server-side zone/state checks rather than client-reported transforms or client-originated `Touched` claims.
- Grip and constraint cleanup occurs on release, death, reset, disconnect, invalid state, mission end, and recovery.
- Mission transitions and completion are idempotent.

## Future architecture boundary

Do not prebuild every service in `ARCHITECTURE_BLUEPRINT.md`. The first implementation should contain only bootstrap, shared configuration/types, remotes, mission state, interaction validation, physics/recovery, and minimal UI. Add crew, persistence, rewards, cosmetics, and broader content only after their phase gates are approved.
