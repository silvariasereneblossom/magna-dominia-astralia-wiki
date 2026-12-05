# Combat

**Status:** built, with a rework in progress, as of 2026-12-04. The resolver in M8, the tactical engine's small actions in C1 and large actions in C2 (2026-11-13), the catalogue calibration in H1. The combat rework of `docs/24` (`07 D297`, `D298`) has CW0, the probes (merged 2026-11-28), and CW1, the damage model (merged 2026-11-30), and CW2, statuses and synergy (merged 2026-12-02), on `main`; CW3a+b (save 67) and CW3c, the weapon roster as CW3 built it, merged on 2026-12-04. CW3d's T1–T2 weapons land as CW4a, merged on the evening of 2026-12-04 (`f61f5ff0`; its AI-plan row, judged on the all-AIs planning day, at +0.16%, after a design-journal scan fix); CW4b's tiers 3 to 7 wait on their 300-year pair; CW5 and CW6 are not built. Escorts in battle (H2b) merged on 2026-12-01. The resolver's calibration bounds are held below the original target.

Space battles run on two engines. Every battle the player's empire is in runs on one deterministic tactical engine, which the player can **play** (pilot a ship or command squadrons), **watch** in real time, or **simulate** headless, all three giving the same result. Every other battle runs on a fast daily resolver of range bands and stances, calibrated against the tactical engine. Small actions put up to 100 ships a side at per-ship fidelity; large actions put thousands of ships into squadrons, with a drop-in to a small action inside them.

## How it works

### Which engine fights a battle

| Battle | Engine | Source |
|---|---|---|
| The player's empire is in an engaging pair there | the tactical engine; the battle waits (`Battles::tac`) for the player to play, watch, simulate or concede | `07 D48`, `D66` |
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

A battle in hyperspace is fought at the cell's place, `SystemId(1024 + cell)`, so the resolver, the fleets-in-a-system index and the battle reports work there unchanged (`02`, `07 D46`). A fleet at readiness 0 starts no fight (`05 M8`). Combat runs daily only over the `contested` set, so a tick with no battle spends nothing in combat (`02`, `05 M8`).

### The resolver (battles the player is not in)

One combat tick per day per contested system or cell (`01 §10.3`):

- **Bands.** Bands are ordered short < medium < long; a weapon fires when the engagement band ≤ its band. The day's band is the closest any engaging ship's computer prefers, approached one band a day from long.
- **Targeting.** Each ship with a weapon off cooldown and a target in band picks a weighted random enemy; the computer type weights smallest, largest or nearest in band.
- **Hit chance** = `clamp(accuracy − evasion × (1 − tracking), 0.05, 0.95)`, plus a measured `kineticHit` per target class for kinetic shots (frigate +0.09 to capital +0.34, `docs/24 §6.2`). The calibration scales the expected number of hits, with a second hit above 1, never a hit's size.
- **Damage** (CW1, `docs/24 §1.2`): the raw size `D = damage × (readiness / 100) × (1 ± 0.1 rng)` goes through the hit both engines share. Each weapon has a type: kinetic (×1.5 against shields, ×0.6 against armour), energy (×0.6, ×1.5) or explosive (×1, ×1). Shields absorb what they can and pass the rest back at raw size. Armour takes `Da² / (Da + Aeff)`, never under 15% of `Da`, with `Aeff` at least 5% of the rating, so small guns fade against heavy plate. The hull takes the rest at raw size. The resolver's armour pool is the design's armour × the class's measured `spread` (0.63–0.96).
- **Shields in battle** are the engine's capacitor counted in days: 3× the design's shields; a day that opens at a quarter full or more draws 36%, a day under it recharges 72%; a hit that empties it drops the shields for the rest of the day.
- **Side withdrawal:** as in the engine, every fleet of a side whose ships fall under 20% of their hull withdraws that day.
- **Destruction.** A ship at 0 hull is destroyed; 30% of its alloys stay as debris recoverable by a construction ship (salvage of debris is not built, `05 M8`).
- **Disengagement.** A side whose fleet hull share falls under its stance's threshold (aggressive 20%, patrol 50%, evasive and raid 80%, blockade 30%) takes the **emergency jump**: a straight 3-day jump to the nearest own system by map distance, with no route, so nothing meets it in flight; each ship has a 10% chance to fail and be destroyed (`07 D46`). A fleet's doctrine retreat share raises the side's threshold (`07 D72`).
- **Shields** regenerate 10% a day out of combat.

Each ship and the starbase shoot from a stream derived from (seed, unit, tick) against the start-of-tick state, hits applied in (target, shooter, slot) order (`02`). The resolver fires every one of a unit's 16 slots (`07 D72`).

**Calibration coefficients** (`hulls.json` `rules.resolver`). C2 set seven coefficients (`07 D68`): damage, evasion, disengage (the scaled threshold capped at 0.95), size, the jump's loss chance, focus, and a **closing term**: a ship whose weapons cannot yet reach the day's band takes damage × `(100 / speed)^closing`, so small fast hulls spend fewer exchanges under fire while they close. H1 added per-class and per-lineage dealt and taken (`07 D72`). CW1 retuned them (`07 D298`, CW1 as built): the resolver vector is `[0.925, 0.768, 1.3171, 0, 0.387, 1.1232, 4.9401]`, with the size term `c3` fixed at 0; class dealt / taken is frigate 0.9767 / 1.5304, destroyer 0.6097 / 1.1683, cruiser 0.8736 / 0.936, capital 1.7383 / 1.3312, super-capital 2.4817 / 1.1056. The lineage factors were held at their content values (`tools calibrate --tune --hold-lineages`). H1's values (damage 1.454, evasion 1.148, disengage 1.35, size 0.002, focus 0.457, closing 4.0) no longer apply.

**Repair.** `01 §10.3`'s closing line gives hull and armour repair at shipyards 5% a day or 2% at a friendly starbase. `01 §10.4`'s size table (`07 D39`, later) sets repair per starbase size, 1.5% to 5% a day, paid in alloys; that table is the current rule. Repair tenders mend 1% a day outside docks (`07 D72`).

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
- **The flagship** is the largest hull of the player's lead fleet (its first in order of battle), "until M12's persona brings its own" (`07 D66`).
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
- **Command,** Total War-style: select squadrons (click, Shift-click), right-click an enemy to attack it or the ground to move there (a hold), Z / X / C / V for the formations, R retreat, Q free, Space pause (`07 D67`). The persona's flagship is present and its skills apply (`11 §4`).
- **The drop-in.** With the tier-3 computing tech **Battlenet Command** (after Predictive Analytics), D at the pointer takes the squadrons within 1,500 units of it, nearest first, while each side stays within 100 ships, and opens a small action on them on its own field, with terrain and every ship's state. The large battle steps it once per step; its squadrons keep their places, frozen and untargetable. Piloting, flight and orders go to it while it runs. When it ends, or on B, its ships' state folds back. All of it is in the one input log (`07 D67`). The elite Tactics skill is the second route to the drop-in (`11 §4`).

### Play, watch, simulate

- **Play.** The player's inputs (flight, orders, time dilation) join the input log with their step, so a played battle replays exactly (`11 §2`, `07 D65`).
- **Watch.** The same run drawn at the frame rate with interpolation between steps; time dilation from 0.25× to 4× (`11 §2`).
- **Simulate.** The same run headless at full speed. It runs at once on the UI thread (100 v 100 takes about 0.1 s), so no progress bar is shown (`07 D66`). The hash in `BattleResult` leaves out time dilation, so watching and simulating give the identical result (`07 D65`).
- **Conceding.** "Auto-resolve" hands the battle to the resolver from the state it opened with; a battle half played and then conceded loses its tactical progress (`07 D66`).

### Hand-over to the strategic sim

- **The clock.** No tick runs while the player's battle waits, in RTS and in a TB turn alike; the result applies on the next tick, also inside a TB turn (`07 D66`).
- **`BattleResult`** is the single command back into the sim: ships lost, hull, armour and shields left, readiness, the battle's length in steps, and the input-log hash. A saved game stores the result, not the battle (`11 §2`, `07 D66`).
- **Write-back** (`07 D66`). A destroyed ship leaves the resolver's debris. Survivors keep hull, armour and shields. Every fleet loses 2 readiness per minute fought. A fleet whose surviving ships all left the field takes the emergency jump without its loss roll. The system is then checked again.
- **Saving mid-battle** keeps the world as it stood when the battle opened and the input log so far; on load the battle opens where its log ends (`07 D66`).

### Calibration of the resolver

The harness (`tools calibrate`) runs matched setups through both engines (`07 D68`, `D72`):

- 20 matchups (C2's twelve: corvette and destroyer mirrors, swarms against capitals, mixed fleets, the player's fleet against the first AI empire's; plus eight across the catalogue: every lineage, carriers, super-capitals), 500 seeds each, in open space for the tactical runs.
- The win share is the side that holds the field; each side's loss share is ships destroyed or lost in the jump over ships at the start, counting strategic ships only (fighters are not resolver units).
- **Bounds.** `11 §2` set ±5 points of win rate and ±10% of loss share. C2 reached 7.6 / 24.9 on twelve matchups (`07 D68`). H1, with the refit catalogue, reached 25.8 / 25.2 on twenty, where the search plateaued; the worst win-rate gap is the 20-corvette swarm against 4 destroyers and 2 cruisers (27% wins on the engine, 0% in the resolver). The owner's call (2026-11-13) was **accept and hold**: `tools calibrate` and `tools bench` enforce 26 / 26 (`CAL_BOUNDS`) (`07 D72`).
- **After CW1** (2026-11-30): 15.0 / 21.8 points over the 20 matchups and the three stations × 500 seeds. The carrier matchup (Pyreholt and Glintcrown against two cruisers) is carried out of the bounds to CW2's fleet screen, since the resolver's fighters never die (`07 D298`, CW1 as built).
- **After H2b** (2026-12-01): four capital-plus-complement matchups join, 24 rows in all, worst 18.0 / 22.6 within 26 / 26. A mixed complement row is carried at a 28.7-point win gap (`07 D288 §11`). On 2026-12-01 a separate merge pinned the calibration's battlefield outside both sides' supply, after main's galaxy had put it inside one side's supply and moved the resolver column to 22.3 / 31.5 (`07 D288 §12`).
- `CAL_BOUNDS` stays at 26 / 26 through CW1 to CW5 (`docs/24 §10`). CW6 aims for ±5 / ±10 (below).

### Escorts in battle (H2b)

Built 2026-12-01 (`07 D288 §11`). A carrier, a cruiser or larger with frigates in escort clamps, is one resolver unit; its escort design's weapons fire once per live escort, aimed with the escort's own computer. A shot that picks a screened carrier takes its front escort, unless it is aimed by an artillery computer, which hits the hull. A lost carrier's live escorts become frigate rows of its fleet and fight on. A fleet's disengage health counts its carriers' escort hull. In the tactical engine each live escort joins as a frigate ship after its carrier and folds back into its clamp at the battle's end. The fleet rules for escorts are on [ships-and-fleets.md](Design-Ships-and-fleets).

### The combat rework (`docs/24`)

The owner asked to see combat's numbers beside the reference games (Stellaris 4.x, Starsector 0.98) and made four calls on 2026-11-28 (`07 D297`). She then took all thirteen recommendations of the scope's calls the same day (`07 D298`, `docs/24 §9`). The rework runs on track C after D290, in seven milestones (`docs/24 §8.1`, about 6.5k lines plus content):

| Milestone | Contents | State as of 2026-12-02 |
|---|---|---|
| CW0 | Probes (`tools cw0`, a `tools tiers` skeleton), tools only | built, merged 2026-11-28 |
| CW1 | The damage model: three types, armour by hit size, the resolver's capacitor and structural terms | built, merged 2026-11-30 |
| H2 | Capital complements (between CW1 and CW2 by call CW-13) | H2a, H2b, H2c merged 2026-11-30 to 2026-12-01; H2d and H2e not built |
| CW2 | Statuses and synergy | built 2026-12-02 (save v61) |
| CW3 | The 125-weapon roster, the spinal mount | not built |
| CW4 | The tech curve | not built |
| CW5 | Doctrine, refits and the persona's weapon skills | not built |
| CW6 | Recalibration | not built |

Sources for the states: `00-status.md` (CW0, CW1, H2a to H2c merges), `git log main`, `docs/daily/2026-12-01.md` (CW2 started).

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
- The 12 existing weapons were typed (the missile family explosive) and re-statted to the tier 1 to 2 bases, for example laser 20, torpedo 180, mass accelerator 324, particle lance 259.
- Precursor harmonic weapons will count as kinetic against shields and energy against armour (`07 D298` call 9); they arrive with CW3.

### Statuses and synergy (CW2)

Built on 2026-12-02 (`07 D298`, CW2 as built; `docs/24 §4.4`, `§8.1`), in both engines; no weapon in the content applies the new ones until CW3's roster, so a test mod carries them. Weapons apply eight statuses: Overloaded, Ionised, Breached, Marked, Burning, Suppressed, Corroded and Pinned. Statuses combine and stack, with a ×1.6 cap on synergy and a counter for each. They live only inside a battle. CW2 also added the resolver's phase order (strippers fire first), damage over time, flak and arc delivery, a fleet screen against fighters and the query-channel breakdown of a weapon's expected damage. It added `Ships::status` (4 bytes a ship, save v61).

### The 125-weapon roster (CW3, designed)

Designed and not built as of 2026-12-02 (`07 D297` call 4, `D298` calls 6, 7 and 10, 2026-11-28; `docs/24 §4`). Weapons will move to a new `weapons.json` with 125 weapons over tiers 1 to 7 (15 / 18 / 19 / 19 / 19 / 18 / 17 by tier), 14 of them fighter wings. They fall into seventeen classes:

| Group | Classes |
|---|---|
| Kinetic | ballistic, rail, ion |
| Energy | beam, plasma, disruptor, arc, phase (Veil) |
| Explosive | missile, torpedo, flak, siege, nanite (Automata) |
| Other | fighter wing (by wing), point defence (kinetic or energy), spinal (by weapon), harmonic (Precursor, dual) |

A new spinal mount, one on every capital and one or two on every super-capital, takes the spinal class: a fixed forward weapon with a 10° arc (`docs/24 §4.2`). The siege class deals ×2 against starbases and feeds bombardment. CW3 changes component indices, so it bumps the save; old designs are refitted by auto-design (`docs/24 §8.2`).

### The escalating tech curve (CW4, designed)

Designed and not built as of 2026-12-02 (`07 D297` call 3, `D298` calls 3 and 4, 2026-11-28; `docs/24 §3`). The owner's words: "Tier 1 can beat Tier 2 fairly often, Tier 5 would need an overwhelming numbers advantage to beat Tier 6." The targets, at equal numbers and hull budget, measured in both engines:

| Step | The higher tier wins |
|---|---|
| 1 → 2 | about 60–65% |
| 2 → 3 | about 70% |
| 3 → 4 | about 80% |
| 4 → 5 | about 90% |
| 5 → 6 | ≥ 97%; the lower tier needs about 2.5–3× the numbers to win half the time |
| 6 → 7 | ≥ 97%, a little gentler in numbers than 5 → 6 |

The starting quality ladder is q = 1.08 / 1.15 / 1.25 / 1.40 / 1.70 / 1.60, to be tuned by `tools tiers`. Weapons will carry offence, so new guns need a refit; the `ship.armour`, `ship.hull` and `ship.shields` tech keys will carry durability at once; damage, accuracy and evasion keys stay small (call CW-4).

### Doctrine, refits and the persona (CW5, designed)

Designed and not built as of 2026-12-02 (`07 D298` calls 5 and 11, 2026-11-28; `docs/24 §5`). Designs will upgrade in place at the next dock for the difference in cost, with a toggle per design; the player and the AI keep their own manual designs. The AI will fit by personality packages and counter-fit on its planning day. The persona gains type mastery on Gunnery, deeper stacking on Tactics and four weapon talents, held to `07 D295`'s 55% / 70%.

### Recalibration (CW6, designed)

Designed and not built as of 2026-12-02 (`07 D298` call 12, 2026-11-28; `docs/24 §6`). CW6 adds 10 matchups and retunes the coefficients, aiming for `11 §2`'s ±5 / ±10 with the structural terms CW1 put in (the class armour spread, the day capacitor, the side-level withdrawal, `c3` at 0). It enforces whatever it reaches if tighter than 26 / 26, and goes back to the owner if ±5 / ±10 is not met.

### Starbases in battle

A starbase fights as a stationary ship with its size's hull and its batteries (`01 §10.4`; the `starbase` class in `tactics.classes`). A starbase at hull 0 in a battle with an empire at war with its owner passes to that empire with its system and starbase colony, at 10% hull (`07 D113`), but only once no armed ship hostile to that empire still fights in the battle; until then it stays in the fight at one hull point (`07 D149`). Pirates destroy a base at 0 instead (`07 D113`). Since ST1 (merged 2026-11-24) a starbase's batteries are replaced by a station of mixed Forge, Line and Lumen sections at three tiers, which fights as a body of sections; its capture makes the loser's fleets in the system retreat, and the calibration harness has three station matchups (`07 D284`, `00-status.md`). Details are on [starbases.md](Design-Starbases).

### Battles and war

A battle is won by the side whose ships remain when it ends. War score gives +2 per battle won (up to 30) and 40 × enemy ships destroyed over its ships at the start (up to 40); exhaustion adds 20 × the side's ships lost over its ships at the start at each battle's end (`07 D112`; see [diplomacy-and-war.md](Design-Diplomacy-and-war)). When a battle destroys a fleet whose admiral is a notable and the persona's fleet fought on the winning side, one roll (50%) captures the admiral (`DESIGN.md`, autonomous calls 2026-11-21, `07 D219`).

### The persona in battle

| Effect | State | Source |
|---|---|---|
| Tactics: squad damage +5 / 10 / 15% | built, applied as readiness | `01 §19.2`, `07 D134` |
| Officers on the personal fleet: +2% fleet damage per officer skill | built | `07 D140` |
| The persona's Piloting and Command rows fold into each ship's `damage_mul` and `speed_mul` | hook from C1 (1 until M12) | `07 D65` |
| Gunnery, Helm flagship rows | rows with no reader | `07 D134` |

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

Ships draw as G2's lit Blender sprites, with the class arrowhead below 18 px on screen (`05 G2`). The owner's presentation call keeps high-detail 2D in battles beside a 3D map (`07 D231`; see [presentation-and-ui.md](Design-Presentation-and-ui)).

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
| Large threshold and drop-in | Large past 300 a side; drop-in by Battlenet Command, 1,500 units, ≤ 100 a side | 2026-11-13 | `07 D67` |
| Withdrawal | A side averaging under 20% hull withdraws its free squadrons | 2026-11-13 | `07 D67` |
| Calibration | Replaced ±5 / ±10 (`11 §2`) and C2's 8 / 25 (`07 D68`) with H1's reached 26 / 26, the owner's "accept and hold" | 2026-11-13 | `07 D72` |
| Emergency jump | A straight 3-day jump to the nearest own system, 10% loss per ship | 2026-11-12 | `07 D46` |
| Starbase capture | At hull 0 to an empire at war with the owner, only after the last armed defender falls | 2026-11-14, 2026-11-16 | `07 D113`, `D149` |
| Duels | None (the owner chose C over a flagship duel in the tactical engine) | 2026-11-21 | `DESIGN.md`, `07 D219` |
| Combat's numbers | Three damage types (kinetic against shields, energy against armour, explosive neutral); armour reduces each hit by its size; an escalating tech curve; a 125-weapon roster with synergies | 2026-11-28 | `07 D297` |
| The rework's thirteen calls | All recommendations: 1.5 / 0.6 multipliers, a 5% armour floor, the tier targets, weapons carry offence, refits in place plus manual designs, seventeen classes, 14 wings in the 125, eight statuses, three types only, a spinal mount, the persona's weapon skills, calibration aimed at ±5 / ±10, CW1 then H2 then CW2–CW6 | 2026-11-28 | `07 D298`, `docs/24 §9` |
| Capital complements in battle | Escorts worn down before the hull, artillery computers excepted; escorts fight as real ships in live battles | 2026-11-24 | `07 D288` |

## Not yet built or still open

- **The combat rework, CW4 to CW6** (the tech curve, refits and doctrine, recalibration): designed (`07 D297`, `D298`, `docs/24`), not built as of 2026-12-04. CW3a–CW3c merged on 2026-12-04. CW4a waits for a profile and fix of the AI-plan loop that grows with the roster; CW4b waits for that fix and a third one-try judge, its probes designing from tier-2-and-below parts (the owner's question 34, A).
- **The resolver's structural terms.** `07 D72` left the full ±5 / ±10 calibration waiting for a structural term that no milestone carried. CW1 built the side-level withdrawal, the day capacitor and the measured class spread (`07 D298`), and CW6 is the milestone that aims for ±5 / ±10 (call CW-12). It is not built.
- **Carried calibration rows.** CW3c's three calibrate matchups and CW4a's two carry to CW6 with the resolver's band model (the owner, 2026-12-03 and question 28, A). The firstwatch row (firstwatch + oldcrown v cogcathedral + 2 gearmantis, 31.3 points against 26) is carried to CW6. The Pyreholt carrier row and H2b's mixed complement row came inside the bounds with CW2 and are checked again (`07 D298`).
- **The default escort order.** The tactical engine's escorts fight under the frigate class's default behaviour until ordered; a default escort order is not built (`07 D288 §11`).
- **Cut terrain.** Storm terrain and sensor shadows in battle were cut in C1, as `05 C1` allows (`07 D65`).
- **The elite Tactics drop-in.** `07 D67` says "elite Tactics joins with M12"; the M12a record (`07 D134`) lists Tactics only as squad damage, and no source read records the drop-in through elite Tactics as built.
- **The persona's flagship.** `07 D66` makes the largest hull of the lead fleet the flagship "until M12's persona brings its own"; no source read records the tactical flagship changing to the persona's ship.
- **Captures and officer XP from battles.** `07 D66` left ship captures to M12's Boarding and officer XP to M11's leaders; Boarding's keys have no reader (`07 D134`), and no source read records officer XP from tactical battles.
- **Debris salvage.** Debris is recorded per system; its salvage by a construction ship is not built (`05 M8`).

## Discrepancies noted

- **Range bands in large actions.** The owner's answer to D5 (`07`, top, 2026-11-13): "Large fleet actions use A's range bands and stances inside C2's squadron simulation, which is kept." `07 D67` (C2 as built, 2026-11-13): "Every ship's due weapon fires at a ship of its squadron's target ... within range and within the squadron's heading arc. Every family uses the beam formula". `07 D67` and `05 C2` do not mention range bands or stances in the large action, so whether the built large action follows the D5 answer is not stated.
- **The TB battle prompt.** `11 §2`: in TB a battle "resolves inside the turn with a prompt". `07 D66`: "The driver runs no tick while the battle waits, in RTS and in a TB turn alike; the result applies on the next tick, also inside a TB turn." `07 D94` (cited in the tracker) has auto end turn wait on a waiting battle. The two may describe the same behaviour, but `11 §2` was not updated to the as-built wording.

- **The tracker's Combat row.** `docs/DESIGN.md` (Pillars, "Combat") reads "the D297 rework scoped and decided ... to build on track C after D290", while `00-status.md` records CW0 merged on 2026-11-28 and CW1 on 2026-11-30. The row predates those merges.
- **The Line station's battery type.** `docs/24 §4` gives the Line station section an explosive L weapon; `07 D298` (CW1 as built) arms it with a mass accelerator and a particle lance, since no explosive L shell exists until CW3's siege class. Recorded there as a deviation carried to CW3.

## Sources

- 01 §10.3 Combat resolution
- 01 §10.4 Starbases
- 11 §1 The owner's calls, §2 One core, three modes, §3 Small actions, §4 Large actions, §5 Budgets
- 02 Architecture (daily system 5, `combat`)
- 07 Decisions: D5 (the owner's answers of 2026-11-13 at the top), D46, D48, D57, D65, D66, D67, D68, D69, D72, D93, D112, D113, D134, D140, D149, D219, D231, D262, D284, D288, D295, D297, D298
- 24 The combat rework: §1 types, §2 armour, §3 tech curve, §4 roster and synergy, §5 fitting and the persona, §6 recalibration, §8 milestones, §9 the owner's calls, §10 the spec session's calls
- 05 Milestones: M8, C1, C2, H1, H2, G2
- 00 Status (pass 21; the CW0, CW1, H2a, H2b, H2c merges)
- Daily summary 2026-12-01 (CW2 started)
- DESIGN.md (pillar "Combat"; open questions; autonomous calls of 2026-11-21)
- `data/content/hulls.json` (`tactics`, `rules.resolver`)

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
