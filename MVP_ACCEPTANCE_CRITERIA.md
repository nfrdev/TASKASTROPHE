# TASKASTROPHE — MVP Acceptance Criteria

All critical checks require evidence from the actual Studio multiplayer environment. Static review alone is not a pass.

## Core mechanic

| ID | Pass criterion |
|---|---|
| MVP-01 | One player can start and complete the solo fallback |
| MVP-02 | Two players can complete the delivery 10 times in 10 consecutive valid attempts |
| MVP-03 | Four players do not duplicate or unexpectedly lose grip state |
| MVP-04 | The object recovers from out-of-bounds or stuck state without player reset |
| MVP-05 | The mission can be replayed without stale constraints or rewards |
| MVP-06 | Grip request, release, reset, and completion all remain server-validated |

## Multiplayer quality

| ID | Pass criterion |
|---|---|
| MP-01 | Pass under no, mild, and noticeable Studio network delay |
| MP-02 | A disconnect while gripping releases the grip without soft-lock |
| MP-03 | A player reset releases the grip and remains recoverably inside the mission |
| MP-04 | A second client cannot finish a mission whose completion payload is missing or invalid |
| MP-05 | Repeated interaction remotes do not create duplicate constraints or rewards |

## Cross-platform

| ID | Pass criterion |
|---|---|
| XP-01 | All required actions work on PC keyboard/mouse |
| XP-02 | All required actions work on phone touch |
| XP-03 | The mobile HUD leaves the object and route visible |
| XP-04 | Critical touch targets remain usable in portrait and landscape |
| XP-05 | Gamepad navigation has no focus traps when emulator support is available |

## Failure gate

The vertical slice fails if any of the following occur:

- object is permanently stuck;
- duplicate rewards are granted;
- client state can complete or reward a mission;
- a disconnect strands the object or constraint;
- two-player or four-player behavior is consistently unintuitive;
- a mission cannot be reset and replayed.

