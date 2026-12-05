# PROMPT 07 — Build the mission and objective framework

Implement a minimal reusable mission framework around the proven delivery interaction. Read the GDD, mission flow, architecture, and MVP acceptance criteria.

## Scope
- Explicit server-owned mission state machine.
- Mission definition/config for ID, title, crew size, duration estimate, objectives, completion/failure rules, recovery rules, and rewards metadata.
- Objective progression with stable IDs and server validation.
- Start briefing, active, results, and return flow.
- Delivery completion verified by server conditions, not client claim.
- Idempotent completion/reward transition.
- Safe cleanup and reset between runs.

## Requirements
- One mission only: The Impossible Delivery.
- Keep authored content separate from runtime mission state.
- Avoid building a complicated generic scripting language.
- Handle player leave/death/reset and mission cancellation.
- Make solo mode possible or document the smallest safe adaptation.
- Log useful state transitions without flooding Output.

## Deliverables
Working mission flow, `MISSION_STATE_REFERENCE.md`, state transition tests/manual test steps, and a list of what is reusable for future missions. Stop before implementing multiple mission maps.
