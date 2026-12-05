# PROMPT 02 — Create the complete UI/UX specification

Act as a senior game UX designer specializing in Roblox cross-platform experiences. Read `VISUAL_UI_SYSTEM.md`, the GDD, and project audit. Do not implement UI code yet.

## Objective
Define a cohesive production-ready interface for TASKASTROPHE using the Playful Industrial Chaos art direction.

## Required screens
1. Main Menu / Garage Hub.
2. Avatar & Workwear Garage.
3. Contract Dispatch Board.
4. Crew Lobby / Ready Check.
5. Mission HUD.
6. Mission Results.
7. Settings / Accessibility.

## For every screen, specify
- purpose and entry/exit conditions;
- hierarchy and layout zones;
- components and exact labels;
- all states (loading, empty, error, locked, selected, disabled, focused, ready, unavailable);
- data shown and whether it comes from server or local presentation;
- primary and secondary actions;
- keyboard/mouse, touch, and gamepad behavior;
- loading/transition/animation behavior;
- failure and recovery states.

## Design constraints
- Follow `VISUAL_UI_SYSTEM.md` exactly.
- Use native Roblox fonts: `BuilderSans`, `BuilderSansBold`, `BuilderSansExtraBold`, and `RobotoMono`. The logo is a separately uploaded image asset placeholder.
- Respect the exact palette and contrast pairing rules.
- Use responsive layouts and safe-area awareness; do not use a fixed 1920x1080 layout.
- Touch controls must be large and reachable. Do not hide mission-critical actions behind hover.
- UI must not obscure the central physics object or necessary world view.
- Include text wireframes and a component inventory.

## Deliverables
- `UI_UX_SPEC.md` with screen-by-screen specs.
- `UI_COMPONENT_LIBRARY.md` describing reusable buttons, cards, status chips, modal, toast, objective panel, player slot, contract card, progress display, and interaction prompt.
- `UI_INTERACTION_FLOWS.md` for main user journeys.
- `UI_RESPONSIVE_TEST_MATRIX.md` for phone portrait/landscape, tablet, PC, and gamepad.

Do not generate invented image IDs. Use placeholders and describe the required export dimensions/aspect ratios for final assets. Stop before implementation.
