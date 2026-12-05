# TASKASTROPHE — Physics Tech Spike Plan

## Experiment models

### A. Server-created constraints

- Server validates grip intent.
- Server creates constrained joints or attachments.
- The critical assembly uses deliberately selected network ownership.
- Forces and velocities are bounded.

### B. Constrained/kinematic controller

- Server selects the target pose from validated grip state.
- The object moves toward the target while preserving selected physical boundaries.
- Raw player velocity is not applied directly to the object.
- Movement is reconciled against the server objective state.

Both approaches must be compared; a final model cannot be chosen from documentation alone.

## Measurements

Record:

- median and worst perceived input lag;
- network-visible position error;
- jitter score;
- doorway completion success;
- stuck/reset success;
- frame rate on the test device;
- server CPU estimate;
- behavior with 2 and 4 players;
- behavior at 120 ms and 300 ms simulated delay.

## Guardrails

- Bound linear and angular velocity.
- Clamp force and rotational changes.
- Avoid forcing the player outside the mission boundary.
- Clean all constraints on release, death, disconnect, reset, and mission end.
- Use server-side zone checks for delivery.
- Do not use client `Touched` events as completion proof.

## Acceptance

Select the model that provides repeatable 2-player and 4-player behavior, acceptable latency, low soft-lock risk, and bounded server cost.

