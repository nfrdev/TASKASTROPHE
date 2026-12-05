# TASKASTROPHE — Open Design Decisions

| ID | Decision | Recommended default | Owner approval needed |
|---|---|---|---|
| OD-01 | Solo fallback | Assisted server grip or alternate lighter object | Yes |
| OD-02 | Exact object dimensions and grip count | Decide after physics spike | Yes |
| OD-03 | Mission timer | Disabled for vertical slice | Yes |
| OD-04 | Late join | Disabled | Yes |
| OD-05 | Abandon penalty | No currency or reputation penalty | Yes |
| OD-06 | Failure condition | Only a server-defined timeout or explicit crew abandon | Yes |
| OD-07 | Rewards | Defer until mission system is stable | Yes |
| OD-08 | Player indicator | Clear grip count and ready-state icons | No, within visual system |
| OD-09 | Reset trigger | Manual reset plus server-detected stuck/out-of-bounds reset | Yes |
| OD-10 | Leader leave | Design after crew service exists | Yes |

No implementation should silently resolve these decisions. Update this file and the relevant canonical GDD or architecture file before coding.

