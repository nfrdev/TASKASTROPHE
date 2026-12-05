# TASKASTROPHE — Mission Flow

## Core loop

```text
Garage
  -> Crew available
  -> Contract selected
  -> Briefing
  -> Active
  -> Delivery objective complete
  -> Completed -> Results
  -> Return to Garage

Active
  -> genuine mission condition failed -> Failed -> Results
  -> player voluntarily abandons -> Abandoned -> Results
  -> owner/lobby cancels -> Cancelled -> Lobby/Garage
```

## The Impossible Delivery

1. The server creates the mission instance and participants.
2. The briefing identifies the pickup, grippable object, route, hazard, and delivery zone.
3. Players request grips by interacting with server-visible grip points.
4. The server validates crew membership, mission state, object state, distance, cooldown, and grip limits.
5. The server creates or updates the grip constraints.
6. Players may move and release at any time.
7. The server checks the object zone and mission state. It does not use the client's reported position.
8. The mission becomes completed once the object has remained valid within the delivery zone for a short stability window.
9. The server produces an idempotent results snapshot and releases runtime objects.

## Required edge transitions

| Event | Required behavior |
|---|---|
| Player disconnects | Remove grips and eligibility from the mission immediately |
| Player dies or resets | Release active grips and preserve recoverable mission state |
| Object out of bounds | Stop interaction, enter recovering state, and reset after validation |
| Object stuck | Offer a bounded reset and clear user feedback |
| Grip released | Remove server-created grip state and constraint |
| Remote replay | Ignore duplicate transitions and reward requests |
| Mission completed | Ignore later completion and delivery checks |
| Late join | Not supported in the first vertical slice |
| Leader leaves | Transfer, return to lobby, or cancel only according to the approved lobby state machine |
| All players leave | Cancel and clean up mission resources |

## Outcome rules

- `Completed`: objective satisfied, reward calculation may occur once.
- `Failed`: only a genuine failure condition exists.
- `Abandoned`: the player or crew explicitly ends the mission.
- `Cancelled`: setup or precondition failure ends the mission before meaningful objective play.

A physics mishap alone must not automatically fail or punish the crew.

