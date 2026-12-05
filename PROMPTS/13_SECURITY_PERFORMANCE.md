# PROMPT 13 — Security, exploit resistance, and performance review

Perform a focused security/performance review of the existing implementation. Do not rewrite everything.

## Skill preflight

Before inspecting or changing files:

1. Read `SKILL_ROUTING.md`.
2. Inventory the skills available in the current AI environment.
3. Load Roblox security and networking skills for security review.
4. Load Roblox performance, physics, DataStore, or testing skills only for areas being reviewed.
5. Do not substitute a skill for a different engine.
6. Report which skills were loaded and whether no relevant skill was available.

## Security review
- Inventory every RemoteEvent, RemoteFunction, prompt callback, and client-to-server request.
- Verify type/schema validation, size/range validation, permission checks, distance checks, state checks, cooldowns, rate limits, and idempotency.
- Verify server-only ownership of mission completion, rewards, crew permissions, cosmetics ownership, and persistence.
- Check for client-trusted CFrame/velocity/score/reward claims.
- Check abuse paths through `Touched`, ProximityPrompt, object IDs, repeated requests, and disconnect/rejoin.
- Check for accidental exposure of privileged data or server modules.

## Performance review
- Profile physics assemblies, constraints, remote frequency, loops, connections, particles, UI updates, map geometry, and data-store request frequency.
- Confirm cleanup after mission end and player removal.
- Identify low-end mobile bottlenecks.
- Use measurements where possible; do not guess that an optimization helped.

## Deliverables
- `SECURITY_REVIEW.md` with severity and proof/reproduction.
- `PERFORMANCE_REVIEW.md` with measurements or explicit measurement gaps.
- Fix only high-confidence, scoped issues after explaining affected files.
- Re-run relevant tests and report the exact results.
