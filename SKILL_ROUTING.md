# TASKASTROPHE — Skill Routing

Use this file before beginning any prompt. It is a routing guide, not an instruction to install or invent skills.

## Required preflight

1. Review the AI environment's available-skill list.
2. Match by skill name and trigger description.
3. Load only relevant skills.
4. Apply the skill's instructions and preserve this project's canonical rules.
5. Report which skills were loaded and how they affected the result. If no skill matched, say so.

## Routing map

| Task | Prefer | Also consider |
|---|---|---|
| Roblox architecture, Studio structure, runtime, or broad task | `roblox` | `roblox-core`, `roblox-architecture` |
| Luau syntax, strict typing, coroutines, tables, or language behavior | `roblox-luau` or `luau-core` | `godot-gdscript` must not be used |
| DataStores and persistence | `roblox-datastores` or `roblox-data` | `roblox-security` for exploit implications |
| RemoteEvents, networking, or client-server authority | `roblox-networking` | `roblox-security` |
| Physics or shared carry mechanics | `roblox-physics` | `physics-tuning`, `roblox-debugging` |
| Nodes, scenes, spawning, or Studio DataModel structure | `godot-nodes-scenes` is not suitable | `roblox-architecture`, `roblox-building`, `roblox-studio-mcp` |
| UI/UX design or screen specification | `impeccable` or `ui-ux-pro-max` | `roblox-ui`, `game-ui-ux` |
| Roblox GUI implementation | `roblox-ui` | `roblox-user-interfaces`, `roblox-input`, `roblox-camera` |
| Cross-platform input/gamepad/touch | `roblox-input` | `game-ui-ux`, `input-systems` |
| Testing, multiplayer simulation, or Studio debugging | `roblox-testing` or `roblox-debugging` | `roblox-studio-mcp` |
| Roblox asset, map, prop, or lighting creation | `roblox-building` | `roblox-vfx`, `roblox-animation-vfx` |
| Audio, animation, VFX, or motion | `roblox-audio`, `roblox-animation`, or `roblox-vfx` | `roblox-animation-vfx` |
| Publishing, live updates, or release checklist | `roblox-publish-checklist` | `roblox-security` |
| Security, anti-exploit, or abuse review | `roblox-security` | `roblox-networking`, `roblox-datastores` |
| Performance or low-end mobile profiling | `roblox-performance` | `physics-tuning`, `roblox-testing` |
| Rojo, source-control tooling, or Studio sync | `roblox-rojo` | `roblox-tooling`, `roblox-studio-mcp` |
| Roblox Studio MCP setup or automation | `roblox-studio-mcp` | `roblox-mcp` |
| Game economy, passes, or paid items | `roblox-monetization` or `roblox-gamepasses` | `roblox-security` |

## Prompt-specific routing

| Prompt | Minimum skill review |
|---|---|
| 00-04, 15 | Match a design, architecture, QA, or security skill if available |
| 05 | `roblox-architecture`, `roblox-networking`, or `roblox-luau` |
| 06 | `roblox-physics` plus `roblox-networking` and `roblox-debugging` |
| 07 | `roblox-luau`, `roblox-networking`, or `roblox-core` |
| 08 | `roblox-networking`, `roblox-luau`, and the UI/input skills if implementation is included |
| 09 | `roblox-datastores`, `roblox-security`, and `roblox-luau` |
| 10 | `roblox-luau`, `roblox-architecture`, or avatar-specific Roblox skill if available |
| 11 | `roblox-animation`, `roblox-audio`, `roblox-vfx`, or `roblox-animation-vfx` |
| 12 | `roblox-testing`, `roblox-input`, `roblox-ui`, and `roblox-performance` |
| 13 | `roblox-security`, `roblox-networking`, `roblox-performance`, and `roblox-datastores` |
| 14 | Match the exact content system being changed; do not load every Roblox skill |

## Exclusions

Do not use Godot, Unity, Unreal, Phaser, Bevy, pygame, or generic engine skills for Roblox implementation. Do not use monetization skills for cosmetic or economy work that has not been approved.

Do not load more skills than the task needs. Prefer the smallest set that accurately covers the task.
