# TASKASTROPHE — Remote API Contract

## Design rules

- Remotes are created once by the server bootstrap.
- Clients send intent, never transforms, rewards, or completion claims.
- Every request validates sender, type, length/range, cooldown, state, permission, distance, and object existence.
- Rejected requests receive a bounded reason code.
- Remote names are not expected to be hidden as an exploit boundary; validation remains server-side.

## Vertical-slice remotes

| Remote | Direction | Payload | Server validation |
|---|---|---|---|
| `RequestInteraction` | Client -> server | `{ objectId: string, gripId: string, action: "Grab"|"Release" }` | Sender, string length, active mission, object existence, grip existence, distance, grip capacity, cooldown |
| `RequestMissionReset` | Client -> server | `{ missionId: string }` | Sender, mission membership, mission state, reset cooldown |
| `RequestAbandonMission` | Client -> server | `{ missionId: string }` | Sender, mission membership, mission state, cooldown |
| `MissionStateChanged` | Server -> client | `{ missionId: string, state: string, objectiveState: table }` | Small, presentation-only snapshot |
| `InteractionConfirmed` | Server -> client | `{ objectId: string, gripId: string, state: "Grabbed"|"Released"|"Recovered" }` | Presentation-only confirmation |
| `InteractionRejected` | Server -> client | `{ code: string }` | Bounded reason code |
| `MissionResults` | Server -> client | `{ missionId: string, outcome: string, serverStats: table }` | Presentation-only; no client-calculated reward values |

## Payload limits

- IDs are bounded strings, not arbitrary nested data.
- Tables in notifications contain only small scalar fields.
- Remote payload size must remain small enough for normal event delivery.
- Unknown enum values are rejected.

## Idempotency

- Mission completion is keyed by mission ID and transitions only once.
- Grip toggles reconcile against current server state.
- Reset requests reuse the active recovery operation.
- Abandon and cancel transitions are terminal and cannot run twice.

