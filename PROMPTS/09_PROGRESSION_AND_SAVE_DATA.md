# PROMPT 09 — Add safe persistence and light progression

Only begin after mission completion works reliably. Read `DATA_SCHEMA.md` and Creator Hub data-store best practices.

## Scope
- Versioned player profile with schema version.
- Minimal reputation/currency fields only if approved by the GDD.
- Cosmetic ownership and equipped cosmetic IDs (catalog may initially contain a few development items).
- Server-side reward calculation and grant.
- Safe load/save lifecycle, leave/shutdown handling, bounded retry/backoff with jitter for transient failures, and `UpdateAsync` where appropriate.
- Serialize writes per player/key or otherwise prevent stale writes overwriting newer data.
- A mock/in-memory data adapter for local testing if useful; never mix test data with production accidentally.

## Security and reliability
- Clients never submit reward totals, balances, owned item arrays, or save payloads.
- Validate cosmetic IDs against a server-owned catalog.
- Make reward processing idempotent.
- Do not write every frame or after every UI click.
- Provide safe defaults if load fails and clearly define whether a player can play without loaded data.
- Log data errors without exposing private values.

## Deliverables
Implementation, updated `DATA_SCHEMA.md`, migration behavior, load/save test matrix, failure simulation notes, and manual Studio data-store setup steps. Do not add monetization or paid products in this phase.
