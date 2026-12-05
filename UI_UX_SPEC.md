# TASKASTROPHE — UI/UX Specification

## Visual rules

- Use the exact palette and contrast pairs in `VISUAL_UI_SYSTEM.md`.
- Use `BuilderSansExtraBold`, `BuilderSansBold`, `BuilderSans`, and `RobotoMono` only.
- Use the 4 px spacing scale and responsive UI constraints.
- Use clear text and icons for ready, success, warning, failure, and disabled states.
- Every primary action must remain reachable with touch and gamepad.

## Vertical-slice screens

### Mission briefing

- **Purpose:** explain the route and object before the mission becomes active.
- **Data:** contract title, objective summary, crew count, and route status.
- **Primary action:** `Start Mission`.
- **Secondary action:** `Leave`.
- **States:** loading, ready, unavailable, start rejected.
- **PC:** Enter/primary button.
- **Touch:** large bottom-primary control.
- **Gamepad:** focus the primary action first; provide clear back navigation.

### Mission HUD

- **Purpose:** communicate objective and interaction state without hiding the delivery object.
- **Data:** objective step, grip count, reset availability, and server-confirmed objective status.
- **Components:** compact objective panel, grip indicator, and input-appropriate interaction hint.
- **States:** available, grabbed, released, reset in progress, reset unavailable.
- **PC:** labels with E/key icon or currently bound key.
- **Touch:** persistent contextual action button with at least 44 px target size.
- **Gamepad:** use current button prompt and maintain focus-free world interaction.

### Mission results

- **Purpose:** communicate server outcome and replay/return actions.
- **Data:** outcome, server-validated duration, delivery result, and optional real stats.
- **Primary action:** `Play Again` only when the server confirms replay eligibility.
- **Secondary action:** `Return to Garage`.
- **States:** loading, completed, abandoned, cancelled, failed, retry unavailable.

### Reset feedback

- Reset should not be disguised as a generic loading spinner.
- The UI must show `Recovering object` and `Object recovered` states.
- A reset rejection must show `Reset unavailable` and explain the remaining cooldown or mission state.

## Shared component states

Buttons require default, hover, pressed, disabled, focus, loading, and rejected states. Cards require default, selected, unavailable, and locked states.

## Responsive requirements

- phone portrait;
- phone landscape;
- tablet;
- 16:9 PC;
- ultrawide PC;
- gamepad focus navigation.

Device Emulator is required before visual approval. Critical controls must not overlap the Roblox top bar, device cutouts, or movement controls.
