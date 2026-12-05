# TASKASTROPHE — Roblox Technical Architecture Blueprint

This is a proposed architecture, not a command to restructure an existing project blindly. Inspect the current project and adapt to its actual Studio-only or Rojo workflow.

## 1. Runtime boundaries

### Server owns
- Mission state machine and objective completion.
- Crew membership, leader permissions, and readiness validation.
- Contract acceptance/start/end.
- Object interaction permission and authoritative constraints/state.
- Reward calculation, currency, reputation, cosmetic ownership/equipping validation.
- Save/load and persistence.
- Rate limiting, anti-exploit checks, recovery and cleanup.

### Client owns
- UI presentation and local transitions/animations.
- Input collection and control hints.
- Local camera presentation, sound/VFX requests that do not determine game state.
- Optimistic visual feedback only when it can be safely reconciled with server confirmation.

### Shared modules may contain
- Pure types, constants, UI tokens, mission display data, input action names, remote payload type definitions, and functions with no secret or authority-sensitive logic.

Never move server-only reward or permission rules into ReplicatedStorage simply to reuse code.

## 2. Proposed Explorer layout

Adapt names to the current project convention. Do not create every folder in advance if the phase does not need it.

```text
ReplicatedStorage
  Shared
    Config
      GameConfig
      UITheme
      InputConfig
    Types
      MissionTypes
      CrewTypes
      InteractionTypes
    Remotes
      (RemoteEvents / RemoteFunctions created and documented by the server bootstrap)

ServerScriptService
  ServerBootstrap.server.lua
  Services
    PlayerDataService
    CrewService
    ContractService
    MissionService
    ObjectiveService
    InteractionService
    PhysicsInteractionService
    RewardService
    RateLimitService

ServerStorage
  ServerAssets
    MissionTemplates
    Interactables

StarterPlayer
  StarterPlayerScripts
    ClientBootstrap.client.lua
    Controllers
      InputController
      UIController
      CrewController
      MissionController
      InteractionController
      AudioController

StarterGui
  MainGui
    Screens
      MainMenu
      Garage
      Dispatch
      CrewLobby
      MissionHUD
      Results
      Settings
    Components

Workspace
  Hub
  MissionRuntime
  SpawnPoints

SoundService
  (sound groups and approved audio assets)
```

## 3. Service responsibility

- `ServerBootstrap`: service construction/initialization order and controlled startup.
- `PlayerDataService`: profile defaults, load/save, schema migration, session lifecycle, autosave/shutdown handling.
- `CrewService`: create/join/leave crew, leader, capacity, ready state, leader disconnect.
- `ContractService`: contract catalog availability and selection.
- `MissionService`: mission state machine, participants, start/complete/abort/cleanup.
- `ObjectiveService`: objective progression and authoritative completion checks.
- `InteractionService`: validate interaction requests, distance, eligibility, cooldown, and current state.
- `PhysicsInteractionService`: controlled grip/constraint logic for the delivery object, physics ownership and recovery.
- `RewardService`: deterministic server-side rewards and idempotent reward grant.
- `RateLimitService`: reusable server-side per-player/per-action request throttles.

Client controllers must not be allowed to mutate service-owned state directly.

## 4. State machines

### Mission
`Lobby → ContractSelected → Briefing → Active → Completed | Failed | Abandoned → Results → Lobby`

Transitions must be explicit and validated. Completion/reward must be idempotent so duplicate remote calls cannot grant duplicate rewards.

### Crew
`Forming → ReadyCheck → Starting → InMission → Returning → Forming`

Handle leader leave, member leave, disconnect, and timeout paths.

### Interactable object
`Available → Requested → Held/Controlled → Released → Delivered | Recovering → Available`

The precise physics model is a prototype decision. Preserve clear ownership and cleanup when players leave or the mission ends.

## 5. Remote API design

Define a small, documented remote surface. Prefer intent messages such as:
- `RequestJoinCrew(crewId)`
- `RequestLeaveCrew()`
- `SetReady(isReady)`
- `RequestStartContract(contractId)`
- `RequestInteraction(objectId, action, optionalGripId)`
- `RequestMissionPing(pingType, boundedTarget)`

Server-to-client notifications may include:
- `CrewStateChanged(snapshot)`
- `MissionStateChanged(snapshot)`
- `ObjectiveUpdated(snapshot)`
- `InteractionConfirmed(snapshot)`
- `InteractionRejected(reasonCode)`
- `MissionResults(snapshot)`

Payloads must be small and typed. The server must verify the caller, current crew membership, permission, allowed action, mission state, object existence, distance, cooldown, and numeric bounds. Never accept currency, reward totals, final object CFrame, or “mission complete” from the client.

## 6. Physics architecture decision gate

The shared-carry mechanic needs a deliberate prototype comparison. Do not choose a model solely from intuition.

Test at least:
1. Server-owned critical assembly (where appropriate, set network ownership to server using the current supported API) with server-created constraints.
2. A more constrained/kinematic object controller if raw physics is too unstable or costly.

For each, compare responsiveness, jitter, latency, multi-player coordination, recovery behavior, mobile performance, and exploit resistance in Studio's multi-client test.

Rules:
- Client sends intent (grab/release/desired grip), not authoritative transform.
- Server validates range, state, cooldown, and grip capacity.
- Server creates/removes critical constraints and clamps forces/velocities/rotation.
- Do not rely on client-originated `Touched` events for delivery validation.
- Delivery uses server-side zone/volume checks and valid mission state.
- Release and cleanup happen on death, disconnect, mission end, or invalid state.
- Provide a reset/recovery path if the object leaves bounds, becomes stuck, or loses all grips.

Do not assume that making every object server-owned is always performant. Measure before locking the design.

## 7. Persistence

Use a versioned player profile. Keep data schema small. Use `UpdateAsync` where concurrent update risk matters; wrap calls in `pcall`, use bounded retry with exponential backoff plus jitter for transient errors, and serialize writes per player/key. Do not save high-frequency gameplay state. Use a test-safe development data-store strategy and never test against production data unintentionally.

## 8. Performance and streaming

- Start with a compact hub and small mission space.
- Avoid excessive unanchored assemblies and complex collision on decorative props.
- Use simple collision geometry for physics-critical objects.
- Profile server and client before adding particles, moving machinery, or larger maps.
- Consider `StreamingEnabled` when the world grows; do not add it blindly without verifying mission asset availability and streaming behavior.
- Clean up temporary constraints, attachments, connections, and spawned effects.

## 9. Project workflow

- If existing project uses Rojo, follow its mapping and project file.
- If Studio-only, provide script-by-script placement paths and Studio creation steps.
- Do not introduce Rojo, Wally, third-party packages, or plugins without an explicit decision.
- Keep a source-of-truth `ARCHITECTURE_DECISIONS.md` and record changes to physics ownership, remotes, data schema, and project layout.
