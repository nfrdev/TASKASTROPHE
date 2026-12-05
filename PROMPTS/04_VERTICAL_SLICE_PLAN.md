# PROMPT 04 — Break the vertical slice into implementation tasks

Act as a technical producer. Read all approved design and architecture artifacts. Do not implement features yet.

## Objective
Create a dependency-ordered, minimal implementation plan for “The Impossible Delivery.”

## Required sequence
1. Minimal test place and spawn setup.
2. Server bootstrap and remotes.
3. Mission state machine.
4. One mission object and delivery zone.
5. Server-validated interaction requests.
6. Shared-grip/physics experiment (prototype at least two viable approaches if appropriate).
7. Recovery/reset system.
8. Objective and completion validation.
9. Minimal UI: objective, carry hints, feedback, results.
10. 2-client and 4-client test passes.
11. Mobile input pass.

For each task specify goal, prerequisites, files to create/modify, implementation notes, manual Studio steps, automated/static checks, risks, and acceptance criteria.

## Output
Create `VERTICAL_SLICE_TASKS.md` and a concise critical-path summary. Keep tasks small enough for one coding-agent iteration. Do not add garage customization, shop, extra missions, complex economy, or procedural generation to this slice.
