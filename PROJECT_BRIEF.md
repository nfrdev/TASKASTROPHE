# TASKASTROPHE — Project Brief

## One-line pitch

A small crew takes on ridiculous jobs in a playful industrial world, using shared tools and physics-based teamwork to solve problems—and occasionally creating memorable disasters along the way.

## Identity

- **Experience title:** TASKASTROPHE
- **Descriptor:** CHAOTIC CO-OP
- **Tagline:** ONE CREW. TOO MANY PROBLEMS.
- **In-world company:** JumbleWorks Dispatch
- **Working brand direction:** Playful Industrial Chaos
- **Logo system:** separate full wordmark for banners/thumbnails and compact `T!` icon for small surfaces.
- **Important:** title and branding are working project decisions. Before public release, check Roblox experience title availability and trademark conflicts. Do not claim clearance.

## Player promise

“Join friends, take on a ridiculous job, coordinate your tools, and create a story worth retelling.”

## Core pillars

1. **Cooperation is the mechanic.** Players should need to coordinate positions, grips, controls, tools, timing, or information—not merely share a server.
2. **Physics creates comedy.** Objects feel physical and responsive, but mishaps are readable and recoverable.
3. **Short, replayable contracts.** Each assignment has a clear objective, a few meaningful decisions, and a satisfying result.
4. **Crew identity.** The garage, cosmetics, shared records, and awards make the group feel like a team.
5. **Accessible controls.** The experience should work with keyboard/mouse and touch, with gamepad support designed in.

## First audience hypothesis

Friends and small groups who enjoy cooperative tasks, physics comedy, social play, and short sessions. Treat this as a hypothesis to validate through playtests—not a proven demographic claim.

## Session and population targets

- Mission length target: 6–10 minutes.
- Crew size: 1–4 players.
- First prototype: test server max 4 players.
- Solo must be possible through assistive mechanics or adjusted requirements; never make a full crew mandatory for basic progression.

## Setting and structure

JumbleWorks Dispatch is an eccentric maintenance and logistics company. Its workers receive assignments across a compact town and industrial sites. The initial experience should be one garage hub plus one mission space. Future districts are added as modular mission packages.

## First playable mission: The Impossible Delivery

A crew must transport one awkward oversized object through a small building/course and place it in a delivery zone. The first version should contain:
- one start location and one clearly marked destination;
- one oversized object with two or more grip/handle points;
- at least one doorway or turning challenge;
- one simple hazard/obstacle;
- clear carry/hold/release feedback;
- a recovery/reset mechanism;
- server-validated completion and results.

Keep the first object and route simple. Do not add vehicles, procedural maps, multiple mission types, or economy complexity to this prototype.

## Feature priorities

### Must prove before expansion
- Character controls and basic interaction.
- Shared object handling with at least two clients.
- Fairness and stable replication under latency.
- Objective start/progress/complete/fail flow.
- Recoverable object reset.
- PC and mobile usability.

### First release candidates after the prototype
- Garage/social hub.
- Contract dispatch board.
- Crew formation and ready flow.
- Three distinct contract templates.
- Character workwear cosmetics.
- Basic reputation and cosmetic unlocks.
- Results screen and crew awards.

### Later expansion candidates
- New districts, equipment combinations, weekly contracts, crew records, vehicle cosmetics, seasonal jobs, community challenges.

## Explicit non-goals for first release

- Massive seamless open world.
- Large MMO-scale server architecture.
- PvP combat.
- Mandatory voice chat.
- Deep class/skill trees.
- Pay-to-win upgrades.
- Random paid loot boxes.
- Unbounded free-physics chaos with no recovery logic.

## Technical priorities

- Server-authoritative mission, reward, and progression decisions.
- Strict validation of all client requests.
- Deliberate physics network ownership.
- Versioned and fault-tolerant save data.
- Modular mission definitions and reusable UI components.
- PC/mobile first; gamepad-conscious design.
- Stable performance on modest mobile devices.
