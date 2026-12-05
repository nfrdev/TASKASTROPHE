# PROMPT 11 — Add feedback, audio, VFX, and animation polish

Polish only mechanics that already work. Read the art direction and UI system.

## Goals
Make interaction states readable, satisfying, and funny without visual/audio overload.

## Prioritize
- Grip attached / released feedback.
- Object tension/weight feedback.
- Delivery zone confirmation.
- Objective progress and mission outcome.
- Recovery/reset feedback.
- Friendly crew award presentation.
- Workwear interaction/emotes where relevant.

## Rules
- Do not invent audio or animation asset IDs.
- Create an `ASSET_MANIFEST.md` with required asset, intended use, owner/source, approval status, and placeholder state.
- Provide placeholder fallbacks that do not break gameplay.
- Keep VFX short and optimized for mobile.
- Avoid excessive screen shake; provide reduced-motion settings.
- Audio must not be required to understand an important objective; pair with text/icon cues.
- Respect sound volume categories and avoid ear-piercing/transient audio.

## Deliverables
Asset manifest, implementation notes, feedback state mapping, and performance checks. Do not add new gameplay mechanics in this phase.
