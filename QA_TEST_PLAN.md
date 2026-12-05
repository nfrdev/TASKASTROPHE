# TASKASTROPHE — QA Test Plan

## Required test matrix

| Test | PC | Phone | Tablet | Gamepad |
|---|---|---|---|---|
| Start solo mission | Required | Required | Required | If available |
| 2-player mission | Required | Required | Required | If available |
| 4-player mission | Required | Required | Required | If available |
| Grab/release | Required | Required | Required | If available |
| Reset/recovery | Required | Required | Required | If available |
| Disconnect cleanup | Required | Not separately required | Not separately required | Not separately required |
| Replay | Required | Required | Required | If available |
| Orientation/resize | Required | Required | Required | Required if UI responds |

## Multiplayer scenarios

- Two clients complete the delivery.
- Four clients complete the delivery.
- A player disconnects while holding a grip.
- A player resets while holding a grip.
- Repeated grab/release requests are submitted.
- Repeated reset/completion requests are submitted.
- The object reaches an out-of-bounds region.
- The object becomes stuck.
- The mission is replayed after completion.
- A player leaves and rejoins.

## UI checks

- Touch targets remain readable and usable.
- Mission HUD does not hide the object or route.
- Preferred-input hints update.
- Menus can open, close, and navigate without focus traps.
- Loading, disabled, and error states are explicit.
- No action claims success before server confirmation.

## Evidence policy

Pass status requires actual Studio or device evidence. Do not mark a test passed based only on static review.
