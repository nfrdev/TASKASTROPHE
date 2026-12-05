# TASKASTROPHE — AI Development Prompt Pack

**Game:** TASKASTROPHE  
**Descriptor:** CHAOTIC CO-OP  
**Tagline:** ONE CREW. TOO MANY PROBLEMS.  
**Fictional employer / in-world company:** JumbleWorks Dispatch  
**Pack version:** 1.0  
**Prepared:** 2026-12-05

## What this pack is

A staged development blueprint and prompt library for building TASKASTROPHE in Roblox Studio with Luau. It is intentionally organized as a sequence of small, reviewable deliverables instead of one enormous “build the whole game” request.

The concept is a cooperative, physics-driven job adventure. A crew accepts ridiculous contracts, operates shared equipment, moves awkward objects, solves practical problems, and earns reputation. The comedy should come from player decisions and recoverable physical mishaps—not random loss of control.

## Start here

1. Open the existing Roblox Studio project or create a new empty experience.
2. Open the project in your AI coding tool (Codex or another coding agent). If your code tool cannot access Roblox Studio directly, use it to prepare Luau source and exact Explorer placement instructions.
3. Give the AI `AGENTS.md` and `PROJECT_BRIEF.md` as persistent context, or copy their rules into the project's instruction file.
4. Require the AI to follow `SKILL_ROUTING.md`: inventory available skills, load directly relevant skills, and report the result.
5. Run `PROMPTS/00_AUDIT_AND_PLAN.md` first. Do not skip the audit.
6. Proceed through the prompts in numerical order. Stop at each approval gate and test in Studio before continuing.
7. Use `VISUAL_UI_SYSTEM.md`, `GAME_DESIGN_DOCUMENT.md`, and `ARCHITECTURE_BLUEPRINT.md` as the canonical design references. If a later decision changes one of them, update the relevant document before coding further.

## Recommended tool division

- **ChatGPT / design AI:** concept critique, GDD, UX flows, systems design, edge cases, code review, test planning.
- **Codex / coding agent:** inspect the repository, create/edit Luau files, refactor, run available static checks, maintain documentation and changelogs.
- **Roblox Studio:** scene construction, asset import, UI preview, multiplayer simulation, device emulation, output/error inspection, publishing configuration.
- **Blender or other art software (optional):** original props, vehicles, environment meshes, and icon/logo source artwork. Keep models Roblox-compatible and optimize them before importing.

Do not assume an integration exists. If the AI cannot operate Studio, it must provide exact manual Studio steps and the full script contents with their intended Explorer paths.

## Project decisions locked for the first playable version

- **Genre:** cooperative physics-based adventure / social party / job simulation.
- **Session shape:** short contracts, targeted at 6–10 minutes each.
- **Crew size:** 1–4 players. The first playable test server should be capped at 4 players to simplify validation. Increase only after load and network tests.
- **Platforms:** PC and mobile are first-class targets. Gamepad/controller support is part of the design and should be implemented/tested where practical; do not treat it as a later afterthought.
- **Characters:** players use their own Roblox avatars, with optional workwear accessories and role gear. Do not replace them with a custom bean/toy rig.
- **World structure:** one compact social garage/hub and a small number of mission spaces. Do not start with a huge open world.
- **First vertical slice:** “The Impossible Delivery” — a crew must move one awkward oversized object from a start point to a delivery zone through a small obstacle course.
- **Main differentiator:** shared object/equipment interactions that require real coordination.
- **Monetization direction:** cosmetics and personalization only; no pay-to-win power.

## Important production rule

The first milestone is not a complete game. It is a stable, fun, two-player physics interaction that still feels fair and understandable when tested with four players and simulated network latency. Do not build multiple districts, a shop economy, large progression trees, or a full live-service system before that prototype succeeds.

## Suggested workflow

**Design → Prototype → Test → Refine → Expand.**

At every phase, require the AI to:
- inspect current files and preserve working systems;
- state assumptions and list files it plans to change;
- implement only the requested phase;
- avoid invented asset IDs, external package dependencies, or fake test results;
- run available checks and report what was not testable outside Studio;
- provide exact manual test steps;
- update the changelog and architecture notes;
- stop at the phase gate instead of silently continuing.

## Folder guide

- `AGENTS.md` — persistent coding-agent instructions.
- `PROJECT_BRIEF.md` — the concise source of truth for the project.
- `GAME_DESIGN_DOCUMENT.md` — game loop, missions, systems, progression, and scope.
- `VISUAL_UI_SYSTEM.md` — brand, colors, typography, UI principles, and screen specs.
- `ARCHITECTURE_BLUEPRINT.md` — proposed Roblox service layout, boundaries, and data flows.
- `SKILL_ROUTING.md` — required skill inventory and task-to-skill routing guide.
- `DEVELOPMENT_ROADMAP.md` — phased plan and acceptance gates.
- `PROMPTS/` — ordered prompts to use one at a time.
- `REFERENCES/ROBLOX_CREATOR_HUB_REFERENCES.md` — official technical references.
- `REFERENCES/TASKASTROPHE_Initial_Concept_Board_REFERENCE_ONLY.png` — rough visual direction board, not production logo/icon/UI assets.

## Project status and review artifacts

- `PROJECT_AUDIT.md` — actual workspace state and unresolved implementation risks.
- `ARCHITECTURE_DECISIONS.md` — locked and open architecture decisions.
- `IMPLEMENTATION_PLAN.md` — dependency-ordered delivery phases.
- `MISSION_FLOW.md` — vertical-slice mission state and edge flows.
- `MVP_ACCEPTANCE_CRITERIA.md` — measurable pass/fail checks.
- `OPEN_DESIGN_DECISIONS.md` — decisions that require owner approval.
- `REMOTE_API_CONTRACT.md` — minimal remote payload and validation contract.
- `DATA_SCHEMA.md` — planned versioned profile rules.
- `PHYSICS_TECH_SPIKE_PLAN.md` — physics model comparison and evidence required.
- `TEST_ARCHITECTURE.md` — Studio, multiplayer, device, and diagnostic matrix.
- `VERTICAL_SLICE_TASKS.md` — implementation task sequence.
- `SKILL_ROUTING.md` — skill inventory and routing rules.
- `UI_UX_SPEC.md` — first-pass vertical-slice UI specification.
- `QA_TEST_PLAN.md` — cross-platform and multiplayer test matrix.

Do not start Luau implementation until the open design decisions and vertical-slice acceptance criteria are approved.

## What is deliberately not included

This pack does not contain finished Roblox assets, uploaded Roblox image IDs, a published place, final mission balance, or proof that the game is fun. Those require creation and playtesting in Roblox Studio. The concept-board image is only an art-direction reference; do not slice or ship it as the final logo, app icon, or UI.
