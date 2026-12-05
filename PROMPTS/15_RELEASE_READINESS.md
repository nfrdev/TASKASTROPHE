# PROMPT 15 — Release-readiness review

Act as a Roblox release manager. Audit the experience before any public launch. Do not publish or change visibility settings unless the owner explicitly asks and confirms.

## Review areas
- Core game loop and new-player onboarding.
- Mission stability, recovery, and repeatability.
- PC/mobile/controller support claims vs tested reality.
- Performance on modest devices.
- Data persistence, data-store budget, and failure handling.
- Exploit/security review and server authority.
- UI contrast, accessibility, and readability.
- Asset ownership, moderation suitability, licensing, and uploaded asset availability.
- Experience name, icon, thumbnails, description, age/safety settings, and current Roblox publishing requirements.
- Monetization transparency and fairness; cosmetics only unless explicitly redesigned.
- Reporting/moderation and community safety decisions.
- Analytics/events only when useful and privacy-appropriate.
- Rollback / known issue plan.

## Deliverables
- `RELEASE_READINESS_CHECKLIST.md` with Pass / Fail / Not Tested / Not Applicable.
- `KNOWN_ISSUES.md` prioritized by severity.
- `STORE_ASSET_REQUIREMENTS.md` with icon, thumbnail, banner, and description requirements; do not invent uploaded IDs.
- `LAUNCH_PLAN.md` with staged private test, small public test, feedback loop, and rollback approach.

## Rules
- Verify current Roblox Creator Hub requirements; policies and upload rules can change.
- Do not claim compliance or approval without evidence.
- Do not publish, spend Robux, purchase assets, or change privacy/monetization settings without explicit user authorization.
- Stop and report blockers.
