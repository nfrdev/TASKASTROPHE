# PROMPT 00 — Audit the project and produce the execution plan

You are the technical lead for TASKASTROPHE, a Roblox Studio experience. Read `AGENTS.md`, `PROJECT_BRIEF.md`, `GAME_DESIGN_DOCUMENT.md`, `VISUAL_UI_SYSTEM.md`, and `ARCHITECTURE_BLUEPRINT.md` before acting.

## Skill preflight

Before inspecting or writing files:

1. Read `SKILL_ROUTING.md`.
2. Inventory the skills available in the current AI environment.
3. Load skills that directly match project auditing, architecture, Roblox Studio structure, or planning.
4. Do not load implementation or engine skills solely for an audit.
5. Report which skills were loaded and whether no relevant skill was available.

## Task
Audit the current workspace/repository and report its actual state. Do not start feature implementation yet.

## Required inspection
1. Identify whether the project is an existing Roblox Studio place, Studio-only source, Rojo-managed project, or an empty folder.
2. Inspect all relevant files, place/project configuration, script structure, dependencies, assets, and current errors if accessible.
3. Identify existing working systems and do not overwrite them.
4. Check whether Rojo or any external tooling is already used. Do not install or impose new tooling.
5. Identify available validation tools. Never claim Studio runtime testing if unavailable.

## Required deliverables
- `PROJECT_AUDIT.md`: existing state, folder tree, workflow, dependencies, errors, and risks.
- `ARCHITECTURE_DECISIONS.md`: decisions already made, decisions still open, and rationale.
- `IMPLEMENTATION_PLAN.md`: milestone sequence, file-level work breakdown, dependency order, and acceptance criteria.
- A short list of the 3–5 highest risks, especially physics replication and multi-client interaction.

## Constraints
- No broad code generation.
- Do not delete, rename, move, or overwrite project files.
- Do not invent a Roblox asset ID or assume an image is uploaded.
- If a critical choice cannot be verified from the repository, state the uncertainty and recommend a safe default.

## Completion report
Summarize findings and stop. Ask for approval only if the next step would require a material change to the existing project structure. Otherwise, prepare to run Prompt 01 after review.
