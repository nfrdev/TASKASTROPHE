# PROMPT 10 — Add Roblox avatar workwear customization

Implement cosmetic workwear around players' own Roblox avatars. Do not replace them with a custom bean/toy rig.

## Scope
- Preview the player's avatar in a safe viewport/presentation area if feasible.
- Categories: hard hat, safety vest, gloves, utility belt, back accessory, emotes.
- Equip/unequip owned cosmetics.
- Server validation against an approved catalog and owned inventory.
- Cosmetics do not change mission physics, movement speed, grip strength, or rewards.
- Use Roblox-supported avatar appearance methods and verify current API behavior before implementing.
- Preserve the player's avatar identity where possible; document any restrictions for layered accessories or avatar types.

## UI
Use the visual system. Display item name, category, owned/equipped/locked state, preview, and action. No dead buttons. Support touch and controller navigation.

## Deliverables
Cosmetic catalog schema, avatar application service/controller, minimal garage screen, safe fallback when an asset is missing, and test steps for different avatar types. Do not invent Marketplace asset IDs; use clearly marked catalog placeholders until approved assets exist.
