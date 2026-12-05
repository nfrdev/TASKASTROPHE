# PROMPT 05 — Implement the minimal Roblox foundation

Implement only the approved foundation tasks from `VERTICAL_SLICE_TASKS.md`. Read `AGENTS.md` and all relevant architecture contracts first.

## Skill preflight

Before inspecting or editing files:

1. Read `SKILL_ROUTING.md`.
2. Inventory the skills available in the current AI environment.
3. Load directly relevant Roblox architecture, Luau, networking, or Studio skills.
4. Do not load physics or persistence skills unless the foundation tasks explicitly include them.
5. Report which skills were loaded and whether no relevant skill was available.

## Scope
- Project bootstrap using the existing workflow.
- Minimal shared config/types.
- Server-created remotes with documented schemas.
- Server service initialization.
- Client bootstrap and a small controller registry only if justified.
- Test map/spawn setup only if the existing place lacks it.
- Basic diagnostics for service startup and player lifecycle.

## Rules
- Inspect before editing and list planned files.
- Do not create empty abstraction layers “for future use.”
- Do not create every service in the blueprint if the current slice does not need it.
- Do not add fake asset IDs, placeholder UI buttons, unnecessary package frameworks, or unapproved tooling.
- Keep critical state on the server.
- Add clear types and cleanup paths.

## Verification
Provide a checklist for opening the place in Studio, checking Output, starting a local server with two clients, joining/leaving, and verifying remotes initialize once. Report any Studio-only checks not performed.

Stop after foundation tests. Do not implement the full physics mechanic yet.
