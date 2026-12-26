# Combat

**Status:** built, as of 2026-12-21. The resolver in M8, the tactical engine's small actions in C1 and large actions in C2 (2026-11-13), the catalogue calibration in H1, escorts in battle in H2b (2026-12-01). The combat rework of `docs/24` (`07 D297`, `D298`) is merged from CW0 to CW8 (2026-11-28 to 2026-12-15) except CW5b, the AI fitting against what it has seen of its enemies. CW9 and CW10, two later tries at one calibration row, failed their tests and are not in. Per-hull durability (HB1) merged 2026-12-17. Battles are drawn in 3D since 2026-12-15 and have a battle screen since 2026-12-16. The resolver agrees with the engine within 23 points of win rate and 22 of losses, with seven matchups carried; the original target of 5 and 10 was not met.

Space battles run on two engines. Every battle the player's empire is in runs on one deterministic tactical engine, which the player can **play** (pilot a ship or command squadrons), **watch** in real time, or **simulate** headless, all three giving the same result. Every other battle runs on a fast daily resolver of range bands and stances, calibrated against the tactical engine. Small actions put up to 100 ships a side at per-ship fidelity; large actions put thousands of ships into squadrons, with a drop-in to a small action inside them.

## How it works

### Which engine fights a battle

| Battle | Engine | Source |
|---|---|---|
| The player's empire is in an engaging pair there | the tactical engine; the battle waits (`Battles::tac`) for the player to play, watch, simulate or concede | `07 D48`, `D66` |
| The AI runs the player's empire (an officer's game, and the years before the post) | the tactical engine only when the persona's own ship is in the fight; otherwise the daily resolver, and the Log reports the battle | the spec session for the owner, 2026-12-23 |
| The player joins a resolver battle | becomes the player's battle | `07 D66` |
| Every other battle, and any battle the player concedes to "Auto-resolve" | the daily resolver of `01 §10.3` | `07 D48`, `D66` |

In a tactical battle, side 0 is the player's empire and side 1 is every party hostile to it; parties hostile to neither stay out (`07 D66`).

### When combat starts

Combat starts when two hostile fleets share a system, or meet in hyperspace at the cell where their routes share a day (an intercept), or a route meets a deep encounter, and at least one side is willing to engage (`01 §10.3`):

| Stance | Engages |
|---|---|
| Aggressive | always |
| Patrol | pirates and empires its owner is at war with |
| Raid (pirates only) | civilians or weaker fleets |
| Blockade | anything entering |
| Evasive, passive | — |

Two fleets that set out from the same cell of open hyperspace, as after a battle there, don't meet in that cell again; they can in a later one. A standing order waits until the battle ends (`01 §2.1`).

A battle in hyperspace is fought at the cell's place, `SystemId(1024 + cell)`, so the resolver, the fleets-in-a-system index and the battle reports work there unchanged (`02`, `07 D46`). A fleet at readiness 0 starts no fight (`05 M8`). Combat runs daily only over the `contested` set, so a tick with no battle spends nothing in combat (`02`, `05 M8`).

### The resolver (battles the player is not in)

One combat tick per day per contested system or cell (`01 §10.3`):

- **Bands.** Bands are ordered short < medium < long; a weapon fires when the engagement band ≤ its band. The day's band is the closest any engaging ship prefers, approached one band a day from long. Since CW7 a ship's preference comes from its doctrine's or its officer's share of its longest reach, as in the engine, and no longer from its computer.
- **Targeting.** Each ship with a weapon off cooldown and a target in band picks a weighted random enemy; the computer type weights smallest, largest or nearest.
- **Hit chance** = `clamp(accuracy − evasion × (1 − tracking), 0.05, 0.95)`, plus a measured `familyHit` per target class for kinetic, energy and missile shots (kinetic +0.05 on a frigate to +0.37 on a capital; the others between −0.11 and +0.07; `docs/24 §6.2`). The calibration scales the expected number of hits, with a second hit above 1, never a hit's size.
- **Damage** (CW1, `docs/24 §1.2`): the raw size `D = damage × (readiness / 100) × (1 ± 0.1 rng)` goes through the hit both engines share. Each weapon has a type: kinetic (×1.5 against shields, ×0.6 against armour), energy (×0.6, ×1.5), explosive (×1, ×1) or dual (half kinetic, half energy). Shields absorb what they can and pass the rest back at raw size. Armour takes `Da² / (Da + Aeff)`, never under 15% of `Da`, with `Aeff` at least 5% of the rating, so small guns fade against heavy plate. The hull takes the rest at raw size. The resolver's armour pool is the design's armour × the class's measured `spread` (0.63 on a frigate to 0.96 on a super-capital, 1.32 on a starbase); against a capital or super-capital a hit meets its thick or thin facing by chance (CW7).
- **Shields in battle** are the engine's capacitor counted in days: 3× the design's shields; a day that opens at a quarter full or more draws 36%, a day under it recharges 72%; a hit that empties it drops the shields for the rest of the day.
- **Side withdrawal:** as in the engine, every fleet of a side whose ships fall under 20% of their hull withdraws that day.
- **Destruction.** A ship at 0 hull is destroyed; 30% of its alloys stay as debris in the system, from the end of the battle on (since save 106 there is one pile for each system, and every battle there adds to it; a battle between the stars leaves none). A Raider, which costs nobody anything, counts as 40 alloys (`wreck`, SP1). The persona's fleet salvages it in real space (RS3b, 2026-12-07; [flight-view.md](Design-Flight-view)); a Salvage Ship's fleet collects it unasked (SP2, `07 D342`): on the side that holds the field it makes the share 45%, and one time in four it raises the largest warship lost, up to a capital. A battle never gives back more than 75% of the alloys lost in it.
- **Disengagement.** A side whose fleet hull share falls under its stance's threshold (aggressive 20%, patrol 50%, evasive and raid 80%, blockade 30%) takes the **emergency jump**: a straight 3-day jump to the nearest own system by map distance, with no route, so nothing meets it in flight; each ship has about a 4% chance to fail and be destroyed (`07 D46`'s 10% × the calibration's 0.387). A fleet's doctrine retreat share raises the side's threshold (`07 D72`). Pirates a taken bounty names are lost instead of jumping when they flee from a captain at least as strong (`01 §19`).
- **Shields** regenerate 10% a day out of combat.

Each ship and the starbase shoot from a stream derived from (seed, unit, tick) against the start-of-tick state, hits applied in (target, shooter, slot) order (`02`). The resolver fires every one of a unit's 16 slots (`07 D72`), its spinals first (CW3b). A battle ends after 67 days, or after 7 days in which nobody is hit, as the engine's 10 minutes and 60 seconds do (CW6).

**Calibration coefficients** (`hulls.json` `rules.resolver`). C2 set seven coefficients (`07 D68`): damage, evasion, disengage (the scaled threshold capped at 0.95), size, the jump's loss chance, focus, and a **closing term**: a ship whose weapons cannot yet reach the day's band takes damage × `(100 / speed)^closing`, so small fast hulls spend fewer exchanges under fire while they close. H1 added per-class and per-lineage dealt and taken (`07 D72`). CW1, CW7, CW8 and HB1 retuned them. The vector is now `[0.830, 0.121, 1.108, 0, 0.387, 1.581, 4.419]`, with the size term `c3` fixed at 0 since CW1. Class dealt / taken is frigate 1.4946 / 1.3804, destroyer 1.2092 / 1.02, cruiser 0.9685 / 0.936, capital 1.6398 / 0.9005, super-capital 3.198 / 1.3464; the lineage pairs are on [ships-and-fleets.md](Design-Ships-and-fleets), and an automata capital has its own taken, 1.1364 (CW8).

**Repair.** `01 §10.4`'s size table (`07 D39`) sets repair per starbase size, 1.5% to 5% a day, paid in alloys. Repair Ships mend 1% a day outside docks (`07 D72`).

### The tactical engine

The engine is its own crate, `tactics`, `#![forbid(unsafe_code)]`, under the sim's determinism rules (fixed step, `libm` maths, derived RNG streams, id tiebreaks), and depends on nothing of the game (`11 §2`, `07 D65`). It is a pure function of `(battle setup, seed, input log)`. Its numbers are content in `hulls.json` (`tactics`), checked by `datacheck`.

**Core numbers** (`07 D65`, `D67`, `data/content/hulls.json` `tactics`):

| Rule | Value |
|---|---|
| Step | 30 steps a second of battle time |
| Weapon reload | its cooldown in days × 6 s |
| Speed | strategic speed × 1.2 arena units a second, reached in 3 s |
| Battle length | a few ships to 100 a side last 1–4 minutes |
| Beams (energy) | roll `accuracy − evasion × (1 − tracking)` per shot |
| Kinetic shots | fly with a lead and an aim error of `6° × (1 − accuracy)`; roll evasion on contact |
| Missiles | home at 120°/s; roll the beam formula on contact |
| Point defence | stops `pd × 2` missiles a second within 300 units |
| Bodies | the system's star and planets (moons left out) block shots and ships; a planet's battle radius is `30 + 3 × size` (`07 D67`) |
| Arena | a disc of radius `1,800 + 110 × √ships` |
| Targeting | a 250-unit grid rebuilt each step; each ship retargets every half second, staggered by index |

**Shields and capacitor** (simplified flux, `11 §3`, `07 D65`). A ship's capacitor holds 3 × its design's shields, drawn 4% a second while shields are up and recharged 8% a second while down; emptied, it overloads for 3 s. Ships raise shields when an enemy is within long range or they took damage in the last second. There is no per-weapon flux for the player to manage. Unspent OP adds 6 shields per point (`07 D69`).

**Armour.** Six 60° sectors per ship, each holding 0.4 × the design's armour (`07 D65`). Since CW1 the engine normalises the facing sector to the design's scale (`armour / sector`), so an intact sector presents the full rating to the shared hit (`07 D298`, CW1 as built; `docs/24 §2.2`).

**Readiness and manning** (`07 D65`). Rate of fire × `0.25 + 0.75 × readiness`, accuracy × `0.5 + 0.5 × readiness`; there is no peak-performance timer (`11 §3`). A hull short of its commanders (cruiser 1, capital 2, super-capital 3) has its rate of fire, thrust and turn rate × 0.75.

**Officers and personalities** (`07 D65`). Every ship's officer has a personality (aggressive, steady, cautious) drawn from the battle seed and the ship. Each fleet carries 3 commanders, given to its largest hulls first. Aggressive ships close to 55% of their longest range, steady to 80%, cautious to 95% and withdraw below 30% hull. Doctrine overrides the range: close 45%, long 95% (`07 D72`). Unarmed hulls leave by the nearest edge.

**Ship systems.** Each hull's system (burn, damper, overdrive, phase, flare, uplink, repair, capacitor) runs in the engine; the AI triggers each kind on its own condition, a pilot with F (`07 D69`).

**Fuel tier.** The tier a fleet burns changes its battle rows: crude engines −10%; cells shield regeneration +20%; exotic damage, engines and regeneration +10% (`01 §10.2`, `07 D57`).

### Small fleet actions (C1)

- **Size.** Up to 100 ships a side on the field, deployed in up to three waves by the fleet's order of battle; the next wave arrives when a side is down to 50; the rest stay in reserve and keep their state. There are no deployment points (`11 §3`, `07 D65`).
- **Control is a toggle**, at any step, between piloting and command (`11 §3`, `07 D48`):
  - **Piloting:** fly the flagship (move, aim, fire groups, shields). Only frigates and destroyers can be piloted.
  - **Command:** select and order squadrons from a radial menu or one-key orders, with pause. Orders: attack (an enemy squadron), escort, hold (a point), flank (left or right of the enemy's centre) and retreat; `Auto` follows the officer's personality (`07 D65`). Squadrons form automatically by side and hull class, 10 ships each.
  - **Larger flagships are commanded, not piloted.** A cruiser, capital or super-capital flagship takes orders like any other ship, with the Command skills applying (`11 §3`, `07 D66`).
- **The flagship** is the persona's own ship when its fleet is in the battle: the one the player picked or a superior assigned, else its fleet's largest warship, or its largest ship when it has none (`07 D329`; `sim::persona::flagship`). That fleet stands first in the order of battle. Without it, the flagship is the largest hull of the player's lead fleet, a warship first (`07 D66`).
- **The end** (`07 D65`, `D67`). A side with nothing on the field and nothing to come is out. At 10 minutes, or after 60 s without a hit, the side with the smaller hull share on the field withdraws (the enemy on a tie). A side whose ships on the field average under 20% of their hull withdraws its free squadrons, in small and large actions alike.
- **Smoothness** (`11 §3`): one-key orders, no command-point cost, instant retreat by the nearest edge, camera follow and free camera, every ship's hull, armour, capacitor and order readable at a glance.

### Large fleet actions (C2)

- **When.** A side with more than 300 ships (`largeAt`) makes the battle a large action (`07 D67`); a target of 2,000 ships (100–200 squadrons) at 60 fps (`11 §4`).
- **Squadrons** of up to 20 ships of one class, by side and class in order of battle. A squadron moves and turns as one body at its slowest ship's speed and least agility; its ships stand on its formation's slots, spaced by three of their radii plus 30 units (`07 D67`).
- **Formations** (`07 D67`):

| Formation | Damage dealt | Damage taken | Speed |
|---|---|---|---|
| Line | 1.1 | 1.0 | 1.0 |
| Wedge | 1.0 | 1.1 | 1.15 |
| Screen | 0.9 | 0.85 | 1.0 |
| Englobe | 1.05 | 1.05 | 0.8 |

- **Aggregate fire.** Every ship's due weapon fires at a ship of its squadron's target (rotating through the target's ships) within range and within the squadron's heading arc. Every family uses the beam formula, with no projectiles in flight; point defence subtracts from a missile's chance, as in the resolver. Hull, armour sectors and capacitor stay per ship, so losses are whole ships (`07 D67`).
- **Command,** Total War-style: select squadrons (click, Shift-click), right-click an enemy to attack it or the ground to move there (a hold), Z / X / C / V for the formations, R retreat, Space pause (`07 D67`). The persona's skills apply to the personal fleet (`11 §4`).
- **The drop-in.** With the tier-3 computing tech **Battlespace Command** (after Predictive Analytics), D at the pointer takes the squadrons within 1,500 units of it, nearest first, while each side stays within 100 ships, and opens a small action on them on its own field, with terrain and every ship's state. The large battle steps it once per step; its squadrons keep their places, frozen and untargetable. Piloting, flight and orders go to it while it runs. When it ends, or on B, its ships' state folds back. All of it is in the one input log (`07 D67`). The tech is the only way to it: `11 §4`'s second route, the elite Tactics skill, is not built.

### Play, watch, simulate

- **Play.** The player's inputs (flight, orders, time dilation) join the input log with their step, so a played battle replays exactly (`11 §2`, `07 D65`).
- **Watch.** The same run drawn at the frame rate with interpolation between steps; time dilation from 0.25× to 4× (`11 §2`).
- **Simulate.** The same run headless at full speed. It runs at once on the UI thread (100 v 100 takes about 0.1 s), so no progress bar is shown (`07 D66`). The hash in `BattleResult` leaves out time dilation, so watching and simulating give the identical result (`07 D65`).
- **Conceding.** "Auto-resolve" hands the battle to the resolver from the state it opened with; a battle half played and then conceded loses its tactical progress (`07 D66`).

### Hand-over to the strategic sim

- **The clock.** No tick runs while the player's battle waits, in RTS and in a TB turn alike; the result applies on the next tick, also inside a TB turn (`07 D66`).
- **`BattleResult`** is the single command back into the sim: ships lost, hull, armour and shields left, readiness, the battle's length in steps, and the input-log hash. A saved game stores the result, not the battle (`11 §2`, `07 D66`).
- **Write-back** (`07 D66`). A destroyed ship leaves the resolver's debris. Survivors keep hull, armour and shields. Every fleet loses 2 readiness per minute fought. A fleet whose surviving ships all left the field takes the emergency jump without its loss roll. The system is then checked again. What else a battle leaves is the same in both engines, listed in 11 §2.1.
- **Saving mid-battle** keeps the world as it stood when the battle opened and the input log so far; on load the battle opens where its log ends (`07 D66`).

### Calibration of the resolver

The harness (`tools calibrate`) runs matched setups through both engines (`07 D68`, `D72`):

- 20 matchups (C2's twelve: corvette and destroyer mirrors, swarms against capitals, mixed fleets, the player's fleet against the first AI empire's; plus eight across the catalogue: every lineage, carriers, super-capitals), 500 seeds each, in open space for the tactical runs.
- The win share is the side that holds the field; each side's loss share is ships destroyed or lost in the jump over ships at the start, counting strategic ships only (fighters are not resolver units).
- **Bounds.** `11 §2` set ±5 points of win rate and ±10% of loss share. C2 reached 7.6 / 24.9 on twelve matchups (`07 D68`) and H1 25.8 / 25.2 on twenty; the owner's call (2026-11-13) was **accept and hold** at 26 / 26 (`07 D72`). That stood through CW1 to CW7.
- **Now 23 / 22** (`CAL_BOUNDS`, CW8, the owner's call of 2026-12-15). CW6 gave the matchups fleets fitted by weapon class and tier, the resolver the engine's stall rule, and siege guns their own row; CW7 gave it range closing and the armour facings of big hulls; CW8 an automata capital's own taken. `tools calibrate` and `tools bench` enforce it over 42 rows, 39 fleet matchups and 3 stations.
- **Seven rows are carried** outside the bounds (`carried` in `crates/tools/src/duels.rs`; GitHub issue 1): 20, a battleship and six against 14 corvettes (48 points apart on wins since 2026-12-25); 31, two Glintcrowns and a Pyreholt against cruisers and destroyers; 34, an Eldermonarch against a battleship and a cruiser (50 on wins); 41, the size-6 station; and since `07 D350` 13, 15 and 26, led by Glasswings, a Pyreholt and Halobrights (22 to 30 on losses). The owner accepted these with the resolver tuned anew under the new automatic fitting ("Rule with re-tune", 2026-12-25). CW9 (a rule for which side sets the band) and CW10 (the Lumen capacitor) both failed to move row 31, and it is parked.

### Escorts in battle (H2b)

Built 2026-12-01 (`07 D288 §11`). A carrier, a cruiser or larger with frigates in escort clamps, is one resolver unit; its escort design's weapons fire once per live escort, aimed with the escort's own computer. A shot that picks a screened carrier takes its front escort, unless it is aimed by an artillery computer, which hits the hull. A lost carrier's live escorts become frigate rows of its fleet and fight on. A fleet's disengage health counts its carriers' escort hull. In the tactical engine each live escort joins as a frigate ship after its carrier and folds back into its clamp at the battle's end. The fleet rules for escorts are on [ships-and-fleets.md](Design-Ships-and-fleets).

### The combat rework (`docs/24`)

The owner asked to see combat's numbers beside the reference games (Stellaris 4.x, Starsector 0.98) and made four calls on 2026-11-28 (`07 D297`). She then took all thirteen recommendations of the scope's calls the same day (`07 D298`, `docs/24 §9`). The rework ran on track C after D290:

| Milestone | Contents | State as of 2026-12-21 |
|---|---|---|
| CW0 | Probes (`tools cw0`, a `tools tiers` skeleton), tools only | merged 2026-11-28 |
| CW1 | The damage model: three types, armour by hit size, the resolver's capacitor and structural terms | merged 2026-11-30 |
| H2 | Capital complements (between CW1 and CW2 by call CW-13) | H2a to H2c merged 2026-11-30 to 2026-12-01; H2d and H2e-1 2026-12-17; H2e-2's panels 2026-12-24 |
| CW2 | Statuses and synergy | merged 2026-12-02 (save 61) |
| CW3 | The weapon roster's file, tiers 1 and 2, the spinal mount, auto-design by role | merged 2026-12-04 (save 67) |
| CW4 | Weapons of tiers 3 to 7 and the tech curve | merged 2026-12-04 |
| CW5a | Refits in place | merged 2026-12-05 (save 75) |
| CW5b | The AI fits against the designs it has met | **not merged**: gated on 2026-12-07, it failed one line of its test (AI planning 3.28% dearer against 3%); the owner chose to trim it and test again, which has not happened |
| CW5c | The persona's weapon skills | merged 2026-12-08 |
| CW6, CW7 | Recalibration; range closing and the armour facings of big hulls | merged 2026-12-15 |
| CW8 | An automata capital's own row; bounds tightened to 23 / 22 | merged 2026-12-15 |
| CW9, CW10 | Two tries at row 31 | failed their tests, not in |

### Damage types and armour by hit size (CW1, built)

Built 2026-11-30 (`07 D298`, CW1 as built). The rules are in the resolver's "Damage" item above. In short:

| Type | Against shields | Against armour | Against hull |
|---|---|---|---|
| Kinetic | ×1.5 | ×0.6 | ×1 |
| Energy | ×0.6 | ×1.5 | ×1 |
| Explosive | ×1 | ×1 | ×1 |

- The types replace the old `shieldPen` and `armourPen`. Before the rework, kinetic passed armour and energy passed shields, the reverse of both reference games (`07 D297`).
- An optional `pierce` (at most 0.4, on about one weapon in ten) lets part of a hit pass shields (`07 D298` call 1).
- Armour takes `max(Da² / (Da + Aeff), 0.15 × Da)`, with `Aeff = max(A_local, 0.05 × rating)` (`07 D297` call 2, `D298` call 2). Small guns fade against heavy plate; big guns punch through.
- One hit function, `tactics::Rules::hit`, serves both engines (`docs/24 §10`).
- Precursor harmonic weapons are dual: half of each hit is kinetic and half energy (`07 D298` call 9).

### Statuses and synergy (CW2)

Merged on 2026-12-02 (`07 D298`, CW2 as built; `docs/24 §4.4`), in both engines. Weapons apply eight statuses: Overloaded, Ionised, Breached, Marked, Burning, Suppressed, Corroded and Pinned. Statuses combine and stack (up to three), with a ×1.6 cap on synergy and a counter for each. They live only inside a battle. Of the 121 weapons, 42 apply one and 54 hit harder against a target carrying one. CW2 also added the resolver's phase order (strippers fire first), damage over time, flak and arc delivery, a fleet screen against fighters and the breakdown of a weapon's expected damage.

### The weapon roster (CW3 and CW4)

Merged 2026-12-04 (`07 D297` call 4, `D298` calls 6, 7 and 10; `docs/24 §4`). `weapons.json` holds 121 weapons over tiers 1 to 7 (14 / 15 / 17 / 17 / 17 / 20 / 21 by tier), and the 14 fighter wings are components of `hulls.json`. The owner's figure was 125 with the wings counted in; the build has 135. Seven are known at the start and 97 open with ordinary techs; 17 (the harmonic and nanite weapons and ten rift weapons, marked `salvage` or `capture` in the file) open with techs that have to be found rather than chosen.

| Damage type | Classes (weapons) |
|---|---|
| Kinetic | ballistic (13), rail (9), ion (7), most point defence (6 of 8), most spinals (7 of 10) |
| Energy | beam (11), plasma (9), disruptor (5), arc (4), phase (5, Veil), 2 point defence, 1 spinal |
| Explosive | missile (13), torpedo (10), flak (6), siege (4), nanite (3, Automata), 2 spinals |
| Dual | harmonic (4, Precursor) |

The spinal mount, one on every capital and one or two on every super-capital, takes the spinal class: a fixed forward weapon with a 10° arc (`docs/24 §4.2`). The siege class deals ×2 against starbases and is what bombards a colony ([ground-combat.md](Design-Ground-combat)).

### The escalating tech curve (CW4)

Merged 2026-12-04 (`07 D297` call 3, `D298` calls 3 and 4; `docs/24 §3`). The owner's words: "Tier 1 can beat Tier 2 fairly often, Tier 5 would need an overwhelming numbers advantage to beat Tier 6." The targets, at equal numbers and hull budget:

| Step | The higher tier wins |
|---|---|
| 1 → 2 | about 60–65% |
| 2 → 3 | about 70% |
| 3 → 4 | about 80% |
| 4 → 5 | about 90% |
| 5 → 6 | ≥ 97%; the lower tier needs about 2.5–3× the numbers to win half the time |
| 6 → 7 | ≥ 97%, a little gentler in numbers than 5 → 6 |

Weapons carry offence, so new guns need a refit. Their damage follows `tierScale` in `hulls.json`, tuned with `tools tiers`: 1 / 1.002 / 1.008 / 1.082 / 1.199 / 3.297 / 4.12 for tiers 1 to 7. Durability comes at once from the techs' `ship.armour`, `ship.hull` and `ship.shields` rows; the damage, accuracy and evasion rows stay small (call CW-4).

### Doctrine, refits and the persona (CW5)

- **Refits in place (CW5a).** A ship on a replaced design refits when its fleet stops at an own yard, with a switch on each design's card; see [ships-and-fleets.md](Design-Ships-and-fleets). The player and the AI keep their own manual designs.
- **AI fits.** Each personality has its own mix of weapon classes (`ai.json`, CW3c), against a default enemy for the era. Fitting against what it has met is CW5b, not merged.
- **The persona (CW5c).** Gunnery rank 3 gives type mastery and Tactics rank 3 faster stacking; four talents touch weapons: Breaker's Eye, Point Discipline, Torpedo Run and Gun Captain of the Line. The persona's edge in even duels is held to `07 D295`'s 55% / 70%; the test of 2026-12-05 read 52 / 51% fresh, 59 / 60% mid and 72 / 74% late (resolver and engine).

### Starbases in battle

A starbase fights as a stationary ship with its size's hull and its batteries (`01 §10.4`; the `starbase` class in `tactics.classes`). A starbase at hull 0 in a battle with an empire at war with its owner passes to that empire with its system and starbase colony, at 10% hull (`07 D113`), but only once no armed ship hostile to that empire still fights in the battle; until then it stays in the fight at one hull point (`07 D149`). Pirates destroy a base at 0 instead (`07 D113`). Since ST1 (merged 2026-11-24) a starbase's batteries are replaced by a station of mixed Forge, Line and Lumen sections at three tiers, which fights as a body of sections; its capture makes the loser's fleets in the system retreat, and the calibration harness has three station matchups (`07 D284`, `00-status.md`). Details are on [starbases.md](Design-Starbases).

### Battles and war

A battle is won by the side whose ships remain when it ends. War score gives +2 per battle won (up to 30) and 40 × enemy ships destroyed over its ships at the start (up to 40); exhaustion adds 20 × the side's ships lost over its ships at the start at each battle's end (`07 D112`; see [diplomacy-and-war.md](Design-Diplomacy-and-war)). When a battle destroys a fleet whose admiral is a notable and the persona's fleet fought on the winning side, one roll (50%) captures the admiral (`DESIGN.md`, autonomous calls 2026-11-21, `07 D219`).

### The persona in battle

| Effect | State | Source |
|---|---|---|
| Tactics and Gunnery: damage, +0.5, +1 and +2.5% (Tactics) or +1.5% (Gunnery) as each rank comes; rank 3 adds stacking or mastery | built, in both engines | `persona.json` (`persona.damage`), `docs/24 §5.5` |
| Officers on the personal fleet: +2% fleet damage per officer skill | built | `07 D140` |
| Helm: evasion +0.5, +1 and +3%, speed +1, +2 and +6% as each rank comes | built, in both engines | `persona.json`, `persona::helm_factors` |
| Four weapon talents | built (CW5c) | `docs/24 §5.5` |
| Boarding: capture of disabled hulls | **known gap:** the skill does nothing in battle; planned with the specialist ships (`docs/40`, track C) | `persona.json` (`persona.capture`) |

### Battle reports and playback

Each battle row keeps per-tick loss rings, and the battle report records per-tick losses for playback (`01 §10.3`, `05 M8`). Battle notifications, the battle reports and planet defence are in the UI from M8 (`00-status.md`, pass 21). In TB, the turn report's playback scrubber shows the turn's battles from the battle events: a battle runs from its open to its end, or to the turn's last tick while still open, and the scrubber rings each system fighting at the frame's tick (`07 D93`). The playback track is the driver's and is neither saved nor hashed (`07 D93`).

A committed battle fixture (Tiny, seed 7) writes one line per combat tick and is compared with `tests/det/battle-log.txt` on every gate (`05 M8`).

### Budgets

| Situation | Line (`11 §5`) | Measured |
|---|---|---|
| Small action step, 100 v 100, 30 Hz | ≤ 0.5 ms native, ≤ 1.5 ms web | 54.2 µs p50 / 261.8 µs p99 (H1, calibration 1.25) |
| Small action simulated, a 5-minute battle | ≤ 5 s native, ≤ 15 s web | 0.23 s (H1) |
| Large action step, 2,000 ships | ≤ 1.5 ms native, ≤ 4 ms web | 135.1 µs / 377.4 µs (H1) |
| Battle frame GPU, 2,000 ships, 1080p, GTX 1060 | ≤ 4 ms native | 0.071 ms p50 (C2) |
| Resolver, 60 ships | ≤ 60 µs × calibration | 39.2 µs (H1); 45.5 µs against a line of 70 (CW1) |

Measured values from `05 C2`, `05 H1` and `07 D298` (CW1's bench, which also measured one tactical step at 200 ships at 53.6 / 196.7 µs). Combat is not a candidate for `sim::par` threading (`07 D262`).

### Presentation

Battles are drawn in 3D: BS1 to BS5 merged 2026-12-15, which replaced `07 D231`'s flat battles. Ships are lit models of six size classes in three styles each (`docs/31`), with a part on every armed mount, the owner's livery, and three levels of detail by size on screen; a class arrowhead stands in below 18 px. Ships are lit by the star of the system they fight in, in its colour (2026-12-23, `docs/41 §4`). A starbase is its 3D model too, with its sections on their arms and turrets that turn to their marks (2026-12-24, `docs/41 §9`); on Low and in the browser it is a picture. Shots, shield flashes, deaths and debris are drawn as they happen; a struck shield lights on the side the shot came from. The battle screen (VX, 2026-12-16) shows ours in blue and theirs in red (a setting), a plate with hull and shield bars over each squadron, and a card for the picked ship. See [presentation-and-ui.md](Design-Presentation-and-ui).

**Keys** (`crates/ui/src/battle.rs`):

| Mode | Keys |
|---|---|
| Both | Space pauses, Tab switches between piloting and command (frigates and destroyers can be piloted), B leaves a drop-in, speed 0.25× to 4× |
| Piloting | W / S thrust, A / D strafe, the mouse aims, left button fires the small, medium and large guns, 4 held fires the spinal, right button works the shields, F the ship's system |
| Command | H hold, A attack the nearest, E escort, F / G flank, R retreat, Q free, Shift+R everyone retreats; right-click an enemy attacks it, a friend escorts it |
| Large action | right-click moves, Z / X / C / V formations, D drops in at the pointer |
| Camera | chase, orbit (middle drag), and a director while watching (V takes it or gives it back) |

### RTS and TB

The strategic clock pauses while the player's battle waits, in both clocks; the battle's result applies on the next tick (`07 D66`). Resolver battles are a daily system in both clocks; TB plays battles back from their rows (`05 M8`, `07 D93`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Combat model | Replaced D5-A's resolver-only model: small actions positional on the tactical engine; large actions use A's range bands and stances inside C2's squadron simulation | 2026-11-13 | `07` D5 (owner's answers at the top) |
| Fully simulated | A. Hybrid: the player's battles on one deterministic tactical run; others on the calibrated resolver | 2026-11-13 | `07 D48` |
| Control | A toggle between piloting and command; larger flagships need commanders and cannot be piloted | 2026-11-13 | `07 D48` |
| Large actions | A squadron-level simulation with a drop-in to a small action through late-game perks | 2026-11-13 | `07 D48` |
| Shields | A single capacitor with overload, not per-weapon flux | 2026-11-13 | `07 D48`, `D65` |
| Engine numbers | 30 Hz, capacitor 3× shields, six armour sectors, three waves of 100, 3 commanders per fleet | 2026-11-13 | `07 D65` |
| Conceding | Auto-resolve restarts from the opening state; simulate runs at once, no progress bar | 2026-11-13 | `07 D66` |
| Large threshold and drop-in | Large past 300 a side; drop-in by Battlespace Command, 1,500 units, ≤ 100 a side | 2026-11-13 | `07 D67` |
| Withdrawal | A side averaging under 20% hull withdraws its free squadrons | 2026-11-13 | `07 D67` |
| Calibration | Replaced ±5 / ±10 (`11 §2`) and C2's 8 / 25 (`07 D68`) with H1's reached 26 / 26, the owner's "accept and hold"; tightened to 23 / 22 after CW8 | 2026-11-13; 2026-12-15 | `07 D72`; `00-status.md` |
| Emergency jump | A straight 3-day jump to the nearest own system, 10% loss per ship | 2026-11-12 | `07 D46` |
| Starbase capture | At hull 0 to an empire at war with the owner, only after the last armed defender falls | 2026-11-14, 2026-11-16 | `07 D113`, `D149` |
| Duels | None (the owner chose C over a flagship duel in the tactical engine) | 2026-11-21 | `DESIGN.md`, `07 D219` |
| Combat's numbers | Three damage types (kinetic against shields, energy against armour, explosive neutral); armour reduces each hit by its size; an escalating tech curve; a 125-weapon roster with synergies | 2026-11-28 | `07 D297` |
| The rework's thirteen calls | All recommendations: 1.5 / 0.6 multipliers, a 5% armour floor, the tier targets, weapons carry offence, refits in place plus manual designs, seventeen classes, 14 wings in the 125, eight statuses, three types only, a spinal mount, the persona's weapon skills, calibration aimed at ±5 / ±10, CW1 then H2 then CW2–CW6 | 2026-11-28 | `07 D298`, `docs/24 §9` |
| Capital complements in battle | Escorts worn down before the hull, artillery computers excepted; escorts fight as real ships in live battles | 2026-11-24 | `07 D288` |

## Not yet built or still open

- **CW5b, the AI's counter-fitting.** Written and gated, not merged; it waits for a cheaper version and a new test (above).
- **The full calibration.** ±5 / ±10 is not met, seven rows are carried, and no more work on row 31 is planned (DESIGN change log, 2026-12-16).
- **The default escort order.** The tactical engine's escorts fight under the frigate class's default behaviour until ordered; a default escort order is not built (`07 D288 §11`).
- **Cut terrain.** Storm terrain and sensor shadows in battle were cut in C1, as `05 C1` allows (`07 D65`).
- **The elite Tactics drop-in** (`11 §4`, `07 D67`) is not built; only Battlespace Command opens a drop-in.
- **Known gap: captures.** No ship can be captured. `07 D66` left captures to M12's Boarding skill, and nothing reads its bonus. Track C plans it with the specialist ships (`docs/40 §3`).
- **Debris salvage by construction ships** (`05 M8`). The persona's fleet can salvage (RS3b), and so can any fleet with a Salvage Ship (SP2).

## Discrepancies noted

- **Range bands in large actions.** The owner's answer to D5 (`07`, top, 2026-11-13): "Large fleet actions use A's range bands and stances inside C2's squadron simulation, which is kept." `07 D67` (C2 as built, 2026-11-13): "Every ship's due weapon fires at a ship of its squadron's target ... within range and within the squadron's heading arc. Every family uses the beam formula". `07 D67` and `05 C2` do not mention range bands or stances in the large action, so whether the built large action follows the D5 answer is not stated.
- **The TB battle prompt.** `11 §2`: in TB a battle "resolves inside the turn with a prompt". `07 D66`: "The driver runs no tick while the battle waits, in RTS and in a TB turn alike; the result applies on the next tick, also inside a TB turn." `07 D94` has auto end turn wait on a waiting battle. The two may describe the same behaviour.

## Sources

- 01 §10.3 Combat resolution
- 01 §10.4 Starbases
- 11 §1 The owner's calls, §2 One core, three modes, §3 Small actions, §4 Large actions, §5 Budgets
- 02 Architecture (daily system 5, `combat`)
- 07 Decisions: D5 (the owner's answers of 2026-11-13 at the top), D46, D48, D57, D65, D66, D67, D68, D69, D72, D93, D112, D113, D134, D140, D149, D219, D231, D262, D284, D288, D295, D297, D298
- 24 The combat rework: §1 types, §2 armour, §3 tech curve, §4 roster and synergy, §5 fitting and the persona, §6 recalibration, §8 milestones, §9 the owner's calls, §10 the spec session's calls
- 05 Milestones: M8, C1, C2, H1, H2, G2
- 00 Status (pass 21; the merges of CW0 to CW8, H2, HB1, BS and VX)
- DESIGN.md (pillar "Combat"; open questions; autonomous calls of 2026-11-21)
- `data/content/hulls.json` (`tactics`, `rules.resolver`), `data/content/weapons.json`, `data/content/persona.json`

## Related pages

- [Overview](Overview)
- [ships-and-fleets.md](Design-Ships-and-fleets)
- [starbases.md](Design-Starbases)
- [ground-combat.md](Design-Ground-combat)
- [diplomacy-and-war.md](Design-Diplomacy-and-war)
- [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)
- [time-and-modes.md](Design-Time-and-modes)
- [factions-and-characters.md](Design-Factions-and-characters)
- [presentation-and-ui.md](Design-Presentation-and-ui)
- [architecture-and-performance.md](Design-Architecture-and-performance)
- [ai-and-victory.md](Design-Ai-and-victory)
