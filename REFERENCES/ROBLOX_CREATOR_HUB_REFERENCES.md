# Official Roblox Creator Hub references

Research checked: 2026-12-05. Documentation changes over time; re-open these pages before implementing APIs or preparing release.

## Runtime and networking
- Client-server runtime: https://create.roblox.com/docs/projects/client-server
- Remote events and callbacks: https://create.roblox.com/docs/scripting/events/remote
- Securing the client-server boundary: https://create.roblox.com/docs/scripting/security/client-server-boundary
- Security and cheat mitigation tactics: https://create.roblox.com/docs/scripting/security/security-tactics
- Network ownership, movement validation, and physics: https://create.roblox.com/docs/scripting/security/network-ownership

## Data and persistence
- Data store best practices: https://create.roblox.com/docs/cloud-services/data-stores/best-practices

## Cross-platform input and UI
- Cross-platform development: https://create.roblox.com/docs/projects/cross-platform
- Input: https://create.roblox.com/docs/input
- Gamepad input: https://create.roblox.com/docs/input/gamepad
- Proximity prompts: https://create.roblox.com/docs/ui/proximity-prompts
- Implement designs in Studio / Device Emulator: https://create.roblox.com/docs/tutorials/curriculums/user-interface-design/implement-designs-in-studio

## Fonts and avatars
- Font enum: https://create.roblox.com/docs/reference/engine/enums/Font
- Character appearance: https://create.roblox.com/docs/characters/appearance
- HumanoidDescription: https://create.roblox.com/docs/reference/engine/classes/HumanoidDescription
- Avatar settings: https://create.roblox.com/docs/studio/avatar-settings

## Implementation notes drawn from these references

- Roblox experiences use a client-server model; the server is the source of truth for shared game state.
- Client-originated requests and interaction signals require server validation. Do not trust client-provided rewards, transforms, or completion outcomes.
- Network ownership of unanchored assemblies affects who simulates physics and has security implications. Test critical object ownership deliberately.
- Data store operations can fail or be throttled. Use protected calls, bounded retry/backoff, and update semantics that avoid overwriting newer data.
- Roblox supports multiple input types. Design controls around player intent and adapt UI hints to preferred input rather than hardcoding a PC-only interaction model.
- Device emulation is important because desktop viewport assumptions do not guarantee usable mobile layouts.
- Roblox font availability is defined by its supported font API/enum. The pack uses Builder Sans family fonts and Roboto Mono rather than assuming web fonts are present in the runtime.
- Player appearance can be customized through supported avatar APIs such as HumanoidDescription; preserve player identity and verify behavior across avatar configurations.
