# TASKASTROPHE — Game Design Document v1.0

## 1. High concept

TASKASTROPHE is a cooperative physics-based job adventure for small groups. Players work for JumbleWorks Dispatch, accepting unusual contracts and using shared tools, awkward-object handling, and coordination to complete assignments. The fun comes from readable physical challenges, teamwork, and recoverable mistakes.

## 2. Design pillars

### Cooperation with mechanical purpose
At least one central interaction in each contract should require players to coordinate. Examples: carry from separate handles, operate a machine from two stations, guide a load while another player controls a winch, or communicate information that is split across players.

### Funny, not random
Players should be able to understand why a mishap happened. Physics should be expressive, but systems must have guardrails, reset paths, and anti-griefing constraints.

### Short sessions, meaningful replay
Contracts are built around a small number of clear objectives. Variation should come from mission variants, object routes, hazards, optional objectives, and team composition—not endless grind.

### Personal identity without power creep
Roblox avatars remain the player's identity. Workwear, tools' appearance, vehicle styling, emotes, and garage decoration offer expression. Cosmetic ownership must not create mission advantages.

## 3. Core player fantasy

“We are a crew of slightly underqualified professionals. We can solve this job—but probably not elegantly.”

## 4. Core loop

1. Spawn in the JumbleWorks Garage.
2. Form or join a crew (1–4 players).
3. Choose a contract from Dispatch.
4. Read the briefing and confirm readiness.
5. Enter the mission and inspect the problem.
6. Coordinate movement, equipment, object handling, and optional objectives.
7. Complete, fail, or abandon the contract through explicit rules.
8. Receive server-calculated rewards and friendly crew awards.
9. Return to the garage, personalize, and choose another contract.

## 5. First vertical slice: The Impossible Delivery

### Objective
Move one oversized object from a marked pickup zone to a marked delivery zone through a compact obstacle route.

### Minimum mechanics
- A mission start/briefing state.
- One large object with clearly visible grip points.
- Server-validated grip request and release request.
- Carry feedback (held state, grip indicator, optional tension/weight cue).
- Object movement that reflects multiple players' input.
- One doorway/turning puzzle and one simple hazard.
- A safe reset/recovery method if the object becomes stuck or leaves the playable area.
- Destination validation and mission completion.
- Results screen data produced by the server.

### Design constraints
- First test with two clients, then four.
- Solo mode must have a reasonable workaround (lighter substitute, assisted grip, adjustable object handling, or solo-friendly route); decide during prototype testing.
- Do not require voice chat.
- Players can release at any time; no forced permanent attachment.
- Avoid physics impulses that can fling players or objects outside the mission.
- Do not use client-reported transforms as the source of truth.

## 6. Mission template

Each mission definition should declare:
- stable mission ID and display metadata;
- recommended and maximum crew size;
- estimated duration;
- difficulty tier;
- objectives and objective dependencies;
- interactable object/equipment identifiers;
- completion conditions;
- failure/timeout conditions if any;
- recovery/reset rules;
- rewards and optional objectives;
- accessibility notes and control requirements.

Mission content should be data-driven where practical, but do not build an overgeneralized mission scripting language for only one mission. Make the simplest reusable framework that supports three different contracts.

## 7. Future contract concepts (post-prototype)

- **Power Panic:** restore a broken amusement-park power system using split controls and cable routing.
- **Robot Roundup:** corral malfunctioning cleaning robots with traps, magnets, and teamwork.
- **Museum Mayhem:** move fragile exhibits and manage a simple water/pump hazard.
- **Weather Emergency:** secure equipment and repair a structure while wind/rain changes the route.

These are future concepts, not MVP requirements.

## 8. Player roles and tools

Roles are flexible responsibilities, not permanent classes:
- Technician: diagnose/repair.
- Handler: grip and move objects.
- Operator: run machinery/winch/lift.
- Scout: locate routes, objective clues, or hazards.

Future tool examples: repair kit, scanner, grabber, suction gloves, winch, stabilizer, magnet, drone. For the MVP, implement only tools needed by the delivery mission.

## 9. Social features

- Crew membership and leader.
- Ready state and invite/join path.
- Ping wheel and quick messages; voice is optional and not assumed.
- Friendly post-mission awards based on real server-recorded actions.
- Shared crew records later, not required for the first playable release.

Example awards: Best Recovery, Precision Master, Quick Thinker, Crew MVP. Avoid negative labels like “Worst Player” or humiliation mechanics.

## 10. Progression and economy

### Initial progression hypothesis
- Contract completion grants reputation and a modest currency reward.
- Reputation unlocks new contract tiers and cosmetic categories.
- Cosmetics include workwear, gloves, hard hats, tool skins, vehicle/garage decorations, and emotes.
- No stat boosts or paid gameplay advantages.

### Save data candidates
- schemaVersion;
- currency balance;
- reputation / unlocked contract tiers;
- owned cosmetic IDs;
- equipped cosmetic IDs;
- settings preferences if persistence is appropriate;
- selected emotes;
- basic lifetime/weekly records if needed.

Never trust a client to calculate or grant rewards. All rewards are generated and applied by server services.

## 11. Mission outcome model

Use clear outcomes: Completed, Failed (only when a genuine failure condition exists), Abandoned, or Cancelled. A physics mishap alone should normally lead to recovery, not immediate mission failure. The result should explain the outcome and show server-validated rewards.

## 12. Anti-frustration requirements

- Object recovery or reset path.
- Clear objective markers and interaction hints.
- No mandatory voice communication.
- Solo-friendly fallback.
- Rejoin/disconnect behavior documented.
- Avoid griefing through object throwing, blocking, or remote spam.
- No permanent loss of cosmetics or paid items due to mission failure.
- Players understand what went wrong and how to recover.

## 13. Scope boundaries

The game is not an open-world MMO. The garage is a focused social hub. Missions are designed as modular spaces. Build a strong repeated activity loop before expanding the map.
