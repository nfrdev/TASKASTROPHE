# AGENTS.md — TASKASTROPHE Project Rules

## Mandatory skill preflight

Before any analysis, design, implementation, review, test, or release task:

1. Inventory the skills available in the current AI environment.
2. Read `SKILL_ROUTING.md`.
3. Identify every skill whose trigger or description matches the task.
4. Load matching project skills before reading or changing project files.
5. Do not claim a skill was used unless it was actually loaded and followed.
6. Do not substitute a skill merely because a broad category is similar. For example, do not use a Godot or generic game skill for Roblox work.
7. If no skill matches, state that explicitly and proceed with the normal project workflow.
8. Never activate a skill for a different engine or task solely to appear to have used one.

When skills are available, prefer their specialized rules over generic implementation advice. Project rules in this file and the canonical project documents remain authoritative.

You are working on **TASKASTROPHE: CHAOTIC CO-OP**, a Roblox experience. Read `PROJECT_BRIEF.md`, `GAME_DESIGN_DOCUMENT.md`, `VISUAL_UI_SYSTEM.md`, and the relevant architecture notes before making changes.

## Non-negotiable workflow

1. Inspect the existing project before modifying anything. Identify whether it is Studio-only, Rojo-managed, or another workflow. Never impose Rojo if it is not already used or explicitly approved.
2. Summarize the current state, assumptions, risks, and files you intend to change.
3. Make the smallest complete implementation that satisfies the current prompt. Do not build future phases early.
4. Preserve existing working behavior unless the task explicitly replaces it. Do not delete or overwrite user work without explaining why and receiving approval.
5. Use exact Roblox Explorer destinations for every script or asset. If you cannot write directly into the Studio DataModel, provide complete source files and explicit placement instructions.
6. Never claim that a feature was tested in Roblox Studio unless it was actually run there. Distinguish static review from Studio testing.
7. End with changed files, implementation summary, test results, manual test steps, known limitations, and the next gate.

## Roblox / Luau engineering rules

- Use Luau, not Lua-specific assumptions from unrelated engines.
- Prefer small, cohesive ModuleScripts with explicit responsibilities. Avoid giant controller scripts and circular dependencies.
- Use `--!strict` where it is practical and keep types meaningful. Do not silence type issues with pervasive `any`.
- Keep authoritative game state, rewards, inventory ownership, contract completion, crew permissions, and persistence on the server.
- Treat every client payload as untrusted. Validate types, numeric bounds, player permissions, distance, current mission state, object state, and request frequency on the server.
- Do not trust client-side `Touched`, ProximityPrompt activations, client-reported scores, client positions, currency amounts, or completion claims without server checks.
- Do not expose secrets, data-store keys, moderation controls, or privileged actions to clients.
- Use RemoteEvents for one-way requests/notifications where appropriate. Use RemoteFunctions only when a request/response yield is truly needed. Keep remote names and payload schemas documented.
- Add server-side rate limits and request debouncing for interaction remotes.
- For physics-critical objects, consciously choose network ownership and document why. Test server ownership and responsiveness in Studio multiplayer simulation. Never allow the client to set authoritative mission state or arbitrary object transforms.
- Do not assume server-authority physics features are generally available or production-ready. Verify current Creator Hub status before considering experimental/beta features.
- Use `DataStoreService` safely: `pcall`, bounded retries with backoff/jitter for transient failures, schema versioning, and `UpdateAsync` when concurrent updates matter. Do not save every frame or every small UI event.
- Never invent asset IDs, Marketplace items, animation IDs, sound IDs, or external URLs. Use clear placeholders and an asset manifest until real approved assets are provided.
- Avoid `loadstring`, arbitrary dynamic code loading, unreviewed third-party modules, and unnecessary HTTP dependencies.
- Do not use paid plugins or external frameworks unless the project owner explicitly approves them.

## Project structure and naming

Follow the existing project convention. If no convention exists, use the proposed layout in `ARCHITECTURE_BLUEPRINT.md`. Keep server code in server-only services, shared pure configuration/types in ReplicatedStorage, and client presentation/input in client controllers. Do not place server secrets or reward logic in replicated modules.

Use descriptive PascalCase for ModuleScripts and services, camelCase for local variables/functions where conventional, and consistent names for remotes. Avoid ambiguous abbreviations.

## UX / visual rules

- Follow `VISUAL_UI_SYSTEM.md` exactly unless a documented design change is approved.
- Use native Roblox fonts: `BuilderSans`, `BuilderSansBold`, `BuilderSansExtraBold`, and `RobotoMono` where appropriate. The brand wordmark is an imported vector/raster image asset, not a claim that a web font exists in Studio.
- Main colors: Safety Yellow `#FFC533`, Chaos Orange `#FF7043`, Deep Charcoal `#20242B`, Electric Teal `#35C6BD`, Warm White `#F5F1E8`.
- Use Deep Charcoal text on yellow, orange, teal, and warm-white surfaces. Use Warm White text on Deep Charcoal surfaces. Verify contrast after any color change.
- Make PC, mobile, and gamepad flows explicit. Prefer scale-based responsive sizing, anchors, layouts, constraints, safe-area awareness, and `UserInputService.PreferredInput` / Input Action System as appropriate.
- Keep touch targets comfortably large and avoid covering essential world action areas on mobile.
- Do not make color the only indicator of success, failure, danger, or team status.

## Quality bar

- No placeholder buttons that do nothing in a supposedly complete screen.
- No silent failures; use clear warnings/errors and safe fallbacks.
- No infinite loops without a bounded cadence and cleanup.
- Disconnect event connections and clean up temporary instances when their owner is destroyed or a mission ends.
- Make mission state transitions explicit and idempotent where possible.
- Test solo, 2-player, and 4-player behavior; test touch and keyboard/mouse; test gamepad where available.
- Test object recovery/reset paths. Players must not be permanently soft-locked by physics mishaps.
- Optimize for a modest mobile device. Avoid unnecessary high-frequency remotes, excessive unanchored assemblies, and large always-loaded maps.

## Required completion report

At the end of every task, report:
1. What changed.
2. Files added/modified/deleted.
3. How the feature works and which side owns the logic.
4. Checks actually run and their results.
5. Exact Roblox Studio manual tests still required.
6. Known limitations and risks.
7. Whether the current phase acceptance gate is met.
