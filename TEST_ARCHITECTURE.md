# TASKASTROPHE — Test Architecture

## Studio test matrix

| Scenario | Solo | 2 player | 4 player |
|---|---:|---:|---:|
| Grab and release | Required | Required | Required |
| Doorway route | Required | Required | Required |
| Delivery completion | Required | Required | Required |
| Stuck recovery | Required | Required | Required |
| Disconnect/rejoin | Required | Required | Required |
| Reset loop | Required | Required | Required |
| Remote replay | Required | Required | Required |

## Network tests

- Local server
- Two clients
- Four clients
- No delay
- 120 ms delay
- 300 ms delay
- Join/leave during active mission
- Player reset while gripping

## Device tests

- PC 16:9
- Ultrawide PC
- Phone portrait
- Phone landscape
- Tablet
- Gamepad emulator where available

## Diagnostics

Log only operational state and bounded identifiers:

- mission start/end
- grip acquire/release
- reset/recovery
- completion
- reject reason category
- disconnect cleanup
- remote throttling
- DataStore failure category

Do not log private profile values or secrets.

