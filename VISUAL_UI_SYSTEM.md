# TASKASTROPHE — Visual & UI System v1.0

## 1. Art direction

**Playful Industrial Chaos:** a polished, stylized cartoon world that feels like a bright, slightly ridiculous worksite. Use clear silhouettes, chunky readable props, exaggerated but not noisy visual reactions, practical industrial details, and restrained hazard-striping as a recurring motif.

The world should feel playful and welcoming, not grimy or realistic. Use industrial equipment, tool carts, cones, crates, loading bays, work lights, warning labels, and garage props as visual vocabulary.

### Reference use

The included concept board is a loose inspiration reference only. It combines too many deliverables into one image and contains illustrative AI-generated text. Do not treat its lettering, icon, characters, or menus as final assets. Do not trace third-party game art. References such as cooperative physics games and industrial puzzle games are for high-level mood and mechanic analysis only.

## 2. Color tokens

| Token | Hex | Primary use |
|---|---|---|
| SafetyYellow | `#FFC533` | Primary CTA, highlight, mission marker |
| ChaosOrange | `#FF7043` | Warning, hazard accent, secondary highlight |
| DeepCharcoal | `#20242B` | Main dark surfaces, text on bright surfaces |
| ElectricTeal | `#35C6BD` | Positive/secondary accent, cooperative status |
| WarmWhite | `#F5F1E8` | Main light surface and text on charcoal |

### Mandatory color pairing

- Safety Yellow background → Deep Charcoal text/icons.
- Chaos Orange background → Deep Charcoal text/icons.
- Electric Teal background → Deep Charcoal text/icons.
- Warm White background → Deep Charcoal text/icons.
- Deep Charcoal background → Warm White text/icons.

Never put white text on yellow, orange, or teal. Do not rely on color alone for success/error/ready/mission status; combine color with text, icon, shape, or animation.

Calculated contrast for the locked pairs (WCAG relative luminance method):
- Yellow / Charcoal: approximately 9.85:1.
- Orange / Charcoal: approximately 5.67:1.
- Teal / Charcoal: approximately 7.39:1.
- Warm White / Charcoal: approximately 13.81:1.

If the colors are changed, recalculate contrast rather than assuming the replacement is safe.

## 3. Typography — Roblox-native

Use these native font enums / FontFace options where supported by the current Studio version:

| Role | Font | Notes |
|---|---|---|
| UI display title | `BuilderSansExtraBold` | Strong, compact titles |
| Section heading | `BuilderSansBold` | Cards, panels, menu headings |
| Body / supporting | `BuilderSans` | Descriptions and instructions |
| Score / timer / numeric readout | `RobotoMono` | Stable digit rhythm |
| Brand wordmark | Imported custom logo image | Do not depend on web fonts in runtime UI |

Do not use Google/web fonts such as Archivo Black, Anton, Bricolage Grotesque, or Inter as if they were built-in Roblox fonts. If a custom font is ever proposed, verify current Roblox Studio support and asset licensing first. Prefer built-in fonts for interface text.

## 4. Shape, spacing, and component language

- Base spacing unit: 4 px (use 4, 8, 12, 16, 20, 24, 32 increments as a starting scale).
- Corner radii: 8 px for small controls, 12 px for cards, 16 px for major panels; avoid excessive pill shapes.
- Borders: 1–2 px equivalent, used sparingly. DeepCharcoal outline on bright controls; slightly lighter charcoal outlines on dark panels.
- Elevation: use subtle separation and modest shadows only where they clarify layers. Avoid heavy drop shadows and glow.
- Buttons: clearly different default, hover, pressed, disabled, and focused states.
- Primary button: Safety Yellow surface + DeepCharcoal label.
- Secondary button: DeepCharcoal surface + WarmWhite label.
- Positive/ready button: ElectricTeal surface + DeepCharcoal label.
- Warning action: ChaosOrange surface + DeepCharcoal label.
- Use icons with labels for important actions. Do not rely on unfamiliar symbols alone.

## 5. Responsive implementation rules

- Build layouts with anchors, scale, `UIListLayout`, `UIGridLayout`, `UIPadding`, `UISizeConstraint`, `UITextSizeConstraint`, and `UIAspectRatioConstraint` as appropriate.
- Use offset for small fixed gaps and borders, not for positioning every major panel.
- Respect Roblox safe areas and avoid placing critical controls under top-bar / device cutout regions.
- Use `UserInputService.PreferredInput` and/or Roblox Input Action System patterns to adapt control hints and touch presentation.
- Test at narrow phone portrait, phone landscape, tablet, 16:9 PC, ultrawide-ish PC, and controller focus navigation.
- For mobile, maintain large touch targets, minimal text density, and enough visible 3D play area.
- Do not force mobile players to use tiny PC-style sidebars or hover-only interactions.

## 6. UI screen map

### Main Menu / Garage Hub
- Game logo area (wordmark image asset placeholder).
- Primary Play / Find Crew CTA.
- Garage, Dispatch, Shop/Cosmetics, Settings, and Help entries.
- Current player avatar preview and crew invite affordance.
- Social hub context visible behind or around the UI without harming readability.

### Garage / Avatar & Workwear
- Player's own Roblox avatar preview.
- Workwear categories: hard hat, vest, gloves, belt, back accessory, emotes.
- Preview/equip state and owned/locked indication.
- Cosmetics do not change mission power in the initial release.

### Dispatch / Contract Board
- Contract title, short description, district, estimated duration, difficulty, crew slots, and reward preview.
- One clear primary action: Accept / Start Contract.
- Do not display unimplemented contracts as clickable content.

### Crew Lobby
- 1–4 player slots, ready state, leader indicator, invite affordance, selected contract, equipment preview, and start requirements.
- Players must be able to see who is ready and what remains to be done.
- Make leaving/disbanding behavior clear; handle leader disconnect.

### Mission HUD
- Objective and step state in a compact panel.
- Timer only when time pressure is part of the contract; do not add a timer just for decoration.
- Crew state / contribution cues.
- Contextual interact/carry/drop hints adapted to input type.
- Ping / quick communication wheel.
- Avoid blocking the center of the screen or mobile controls.

### Results
- Mission outcome and reward summary.
- Crew awards (positive/funny, not humiliating).
- Best moment or mission stat only when it is real and server-validated.
- Replay / Return to Garage actions.

### Settings / Accessibility
- Volume categories, camera sensitivity where appropriate, motion/camera shake toggle, reduced effects, subtitles/captions for important audio cues, and control hints.

## 7. UX writing voice

Use short, clear, playful wording. The humor should be friendly and situational. Do not insult players, shame low performers, or make failure text punitive. Example: “Delivery accepted,” “That was almost professional,” “Object recovered,” “Crew saved the day (eventually).”

## 8. Brand asset separation

1. **Master wordmark:** full `TASKASTROPHE` text plus smaller `CHAOTIC CO-OP` descriptor and optional tagline. Best for banners, thumbnails, and loading screens.
2. **Experience icon:** bold `T!` badge with a simple clipboard/checklist or impact motif. No full 12-letter wordmark. Must read clearly at small mobile sizes.
3. **UI logo:** use the wordmark image at moderate size; do not repeatedly add extra bursts/stripes to every card.
4. Keep source artwork editable (SVG or layered source) before export. Export a transparent PNG for Roblox image upload. Use an uploaded Roblox asset ID only after it exists; never invent one.

## 9. UI quality gates

- All visible controls work or are clearly disabled with an explanation.
- Focus states exist for keyboard/controller navigation.
- Every primary action is reachable on touch.
- Text is readable at the smallest target viewport.
- Contrast rules are obeyed.
- Menus can be opened/closed without trapping input.
- Mission HUD does not cover the object being manipulated or required mobile action zones.
- Device Emulator screenshots and manual Studio checks are recorded before approval.
