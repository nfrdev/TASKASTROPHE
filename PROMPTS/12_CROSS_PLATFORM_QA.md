# PROMPT 12 — Cross-platform usability and QA pass

Act as a QA lead for a Roblox game. Read the acceptance criteria and all implemented flows. Do not add new features unless required to fix a defect.

## Test platforms/input
- PC keyboard/mouse.
- Phone touch in portrait and landscape.
- Tablet touch.
- Gamepad/controller using Studio emulator or real device where available.

## Test scenarios
- First-time join and onboarding.
- Solo contract.
- 2-player contract.
- 4-player contract.
- Grab/release and object recovery.
- Player death/reset/disconnect while interacting.
- Leader disconnect in lobby.
- Repeated button tap / remote spam.
- Mission completion and replay.
- Data load failure and rejoin where safely testable.
- Window resizing/orientation changes and safe areas.

## UI checks
- Text readable at phone size.
- Touch targets large enough.
- Controls do not overlap Roblox top bar, device cutouts, or mobile movement controls.
- No hover-only action.
- Correct control hint updates when preferred input changes.
- Gamepad focus order is clear and no menu traps focus.
- Mission HUD does not hide important gameplay.

## Deliverables
- `QA_TEST_PLAN.md` updated with pass/fail/blocked status.
- `BUGS.md` with severity, reproduction, expected/actual, and affected device.
- Screenshots or video references only if actually captured.
- Prioritized fixes.

Clearly separate automated/static checks from actual Studio/device tests. Do not fabricate results.
