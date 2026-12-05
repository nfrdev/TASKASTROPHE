# Prompt sequence at a glance

| Order | File | Purpose | Coding? |
|---:|---|---|---|
| 00 | `00_AUDIT_AND_PLAN.md` | Inspect current project and plan | No |
| 01 | `01_FINALIZE_GDD.md` | Lock mission/game design | No |
| 02 | `02_UI_UX_SPEC.md` | Screen and responsive UX specification | No |
| 03 | `03_TECHNICAL_ARCHITECTURE.md` | Services, remotes, data, physics architecture | No |
| 04 | `04_VERTICAL_SLICE_PLAN.md` | Break MVP into small tasks | No |
| 05 | `05_BUILD_CORE_FRAMEWORK.md` | Bootstrap and minimal foundation | Yes |
| 06 | `06_PHYSICS_COOP_INTERACTION.md` | Shared object physics prototype | Yes |
| 07 | `07_MISSION_SYSTEM.md` | Mission/objective state machine | Yes |
| 08 | `08_CREW_LOBBY_MATCHFLOW.md` | Crew and ready flow | Yes |
| 09 | `09_PROGRESSION_AND_SAVE_DATA.md` | Safe persistence and light progression | Yes |
| 10 | `10_AVATAR_AND_COSMETICS.md` | R15 avatar workwear customization | Yes |
| 11 | `11_AUDIO_VFX_ANIMATION.md` | Feedback and polish | Yes |
| 12 | `12_CROSS_PLATFORM_QA.md` | Device/input QA | QA + fixes |
| 13 | `13_SECURITY_PERFORMANCE.md` | Security/performance audit | Review + scoped fixes |
| 14 | `14_POLISH_AND_CONTENT_EXPANSION.md` | Add one validated content feature | Yes |
| 15 | `15_RELEASE_READINESS.md` | Publishing checklist | No publishing action |

Use one prompt at a time. Do not skip gates. The AI should not move to the next phase automatically.

## Skill preflight required for every prompt

Before using any prompt:

1. Read `AGENTS.md` and `SKILL_ROUTING.md`.
2. Inventory the skills available in the current AI environment.
3. Load every directly relevant skill before implementation or review.
4. Use specialized instructions for Roblox, Luau, UI, physics, networking, data, testing, security, or publishing.
5. State in the completion report which skills were loaded and whether none matched.
6. Do not use engine-specific skills for another engine or use a skill without loading it.

Prompt routing examples:

- Audits and planning: match assessment, architecture, or planning skills when available.
- Luau implementation: use Luau/Roblox-language skills.
- Physics: use the Roblox physics and networking skills.
- UI: use Roblox UI plus the UI/UX skill that best matches the task.
- QA and security: use the Roblox testing/security/performance skills.
- No matching skill: proceed directly under `AGENTS.md` and state that no skill was available.
