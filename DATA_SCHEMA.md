# TASKASTROPHE — Data Schema

Data-store implementation begins only after the mission stabilization gate.

## Profile

```text
Profile
  schemaVersion
  currencyBalance
  reputation
  ownedCosmeticIds
  equippedCosmeticIds
  settings
  lifetimeStats
```

For the vertical slice, persistence is out of scope unless explicitly required for test continuity.

## Rules

- Every profile is schema-versioned.
- The server owns all balances and inventory.
- The client never submits balances, inventory arrays, or reward totals.
- Cosmetic IDs are checked against a server-owned catalog.
- Reward processing is deterministic and idempotent.
- Writes use serialized per-key operations.
- Reads and writes use `pcall`.
- Retries are bounded and limited to transient failures.
- Use `UpdateAsync` where concurrent updates can change profile data.
- Do not save per frame or after every UI interaction.
- Test data must be separate from production data.

## Load failure policy

The recommended default is:

- show a clear loading state;
- use a temporary in-memory default after bounded retry exhaustion;
- do not enable persistence-dependent purchases or cosmetic writes;
- log the failure without private profile values;
- allow a normal session to continue only if the owner approves that policy.

