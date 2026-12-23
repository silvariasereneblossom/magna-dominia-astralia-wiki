# Ground combat

**Status:** built, as of 2026-12-21. GC1 (2026-11-14) on M8's armies and invasion; the AI's invasions in M10; the persona's and companions' bonuses in M12a and M12b; partisans in GC2 (2026-12-16, save 88); bombardment by strength in the Incursion rework (IN1b and IN1c, 2026-12-17). A 3D ground view, in-person real-time ground battles and the persona's hero brigade are designed (`07 D294`, 2026-11-28) and not built; see [ground-exploration.md](Design-Ground-exploration).

Colonies change hands by invasion. An empire recruits brigades of data-defined kinds at its colonies, carries them on transports, and lands them on an enemy colony whose system is not contested. The invasion is then fought as a front across the colony's own hex surface, one daily step at a time, shaped by terrain, districts, the fortress, morale and fire support from fleets in orbit. The colony falls when its defence pool is spent, the core hex last, and the surviving brigades garrison it. Orbital bombardment can soften a colony first. A colony taken in a war may rise again for its former owner.

## How it works

### Recruiting and carrying armies

Brigades are recruited at a colony (`ArmyRecruit` takes a kind) and boarded onto a transport with `ArmyLoad`; `Invade` lands them (`15 §1`, `05 GC1`). A transport carries 4 armies (`01 §10.5`); the catalogue's transport hull is the Troop Transport (see [ships-and-fleets.md](Design-Ships-and-fleets)). Any fleet with a transport in it can board them, whichever ship leads (SP1, 2026-12-21). The player's UI carries ArmyLoad and Invade since M-QA (2026-11-19; before that they were dev-console only) (`DESIGN.md`, autonomous calls 2026-11-19; `00-status.md`). The planet screen has one recruit button per kind (`05 GC1`).

### Army kinds

Kinds are a registry in data, `hulls.json`'s `rules.army.kinds`; mods add kinds by adding rows (`07 D90`). Kind 0 is the pre-GC1 assault army, so `01 §10.5`'s numbers hold (`15 §4`).

| Kind | Credits | Other cost | Days | Strength | Attack | Morale | Landing bonus | Tech |
|---|---|---|---|---|---|---|---|---|
| Assault | 100 | 10 goods | 60 | 5 | — | — | — | — |
| Marines | 140 | 10 goods, 5 alloys | 60 | 4 | 1.3 | — | 0.5 | Vocational Training |
| Heavy armour | 250 | 10 goods, 20 alloys | 90 | 9 | 1.4 | 1.2 | — | Nanocomposites |
| Partisans | — | — | — | 5 | — | 0.8 | — | never recruited; they rise (below) |

Values from `data/content/hulls.json` (`rules.army.kinds`). `15 §3` describes marines as "strong for the first days after landing" and heavy armour as "tech, slow and strong". A kind needs its tech and trains to its own strength and morale (`05 GC1`). The `Armies` table holds `{empire, colony, fleet, strength}` plus `kind` and `morale` (`15 §1`, `§4`).

### The defender: the defence pool

The defender's strength is the colony's **defence pool**, kept on the colony as `defence_max − def_lost` (`15 §1`); there are no defender brigades (`07 D90`), except against partisans, where the owner's garrison stands in the pool too (GC2, below):

`defence = Σ soldier jobs × 3 + fortresses × 10 + pops × 0.1` (`01 §10.5`)

Soldiers, buildings and pops keep feeding the pool through that formula (`15 §3`).

### The front across the hex surface

The invasion is fought on the colony's hex surface (`01 §5`, at most 91 hexes), daily, only for invaded colonies with landed brigades (`07 D89`, `05 GC1`). `combat::invasion` calls `sim::ground`'s daily step for each of them; the `Grounds` table holds one row per ground battle: the colony, the held hexes as two 64-bit sets, the order, the target hex, the days and the last exchange (`05 GC1`).

As built (`05 GC1`):
- brigades take a **landing hex at the rim**;
- the **held hexes follow the share of the defence pool taken** (the test: held = n × share, with the core last);
- the **target hex's terrain, district and fortress divide the day's blows**;
- **orbital fire support** raises the attack by up to +50%;
- **morale** falls with the fight; when it breaks, the brigades withdraw onto transports in orbit;
- the **core falls with the pool**.

The daily exchange underneath is `01 §10.5`'s: `attack = Σ strength × rng(0.8–1.2)`; the defence loses `attack / 10` a day and the attackers lose `defence / 10` (`15 §1`). Assault brigades on plains with no support fight that exchange unchanged (`05 GC1`). Armies land the tick the transport reaches orbit and trade blows that tick; defence `D` against strength `S` takes `ceil(D / (S × roll / 10))` exchanges (`05 M8`, `07 D38`). Invasion requires the system not to be contested by enemy fleets (`01 §10.5`).

**The colony falls** when its defence pool is spent, which is also when its core hex falls (`ground::day`); **the invasion fails** when the brigades are destroyed or their morale breaks (`15 §3`).

### Terrain, districts and the fortress

Each terrain has a `defence` modifier in `surface.json` (`07 D90`):

| Terrain | Defence | Terrain | Defence |
|---|---|---|---|
| Plains | +0% | Tundra | +10% |
| Hills | +25% | Ice | +10% |
| Mountains | +50% | Volcanic | +20% |
| Forest | +20% | Crater | +10% |
| Wetland | +15% | Ocean | +30% |
| Desert | +0% | Deck | +30% |

Values from `data/content/surface.json`. A developed district adds +30% to its hex (urban fighting). Fortresses make the **citadel**, the colony's core hex: each fortress adds +100% to the core and +25% to the ring around it (`ground::defence`; `rules.army.ground`: `districtDefence` 0.3, `fortressDefence` 1.0, `fortressNear` 0.25). All mountains hold a front longer than all plains (`05 GC1`). Hidden (unsurveyed) hexes are fought over as their terrain, with no fog bonus (`07 D92`).

### Orbital support and bombardment

- **Fire support.** Friendly aggressive fleets in orbit raise the attack by up to +50%, scaled by their power against the defence (`07 D90`; `supportMax` 0.5, `supportPower` 4.0 in `rules.army.ground`).
- **Bombardment.** A fleet on aggressive stance in orbit of an enemy colony takes up to 2% of its maximum defence a day and 0.05% of its pops (`bombard` 0.02, `bombardPops` 0.0005). The best siege weapon in the fleet adds its own `bombard` share to that (CW3b). Since IN1b and IN1c (2026-12-17, `07 D287`) the defence loss scales with the fleet's power: the full rate needs power worth `bombardPower` (0.1) × the colony's defence in its owner's average warships, and a weaker fleet takes less in proportion; an owner with no navy takes the full rate (`combat::bombard_share`). With no enemy landed or in orbit, a colony recovers 5% of its defence a day (`defenceRecover`). A siege can be bombarded before the landing (`15 §3`). The opinion penalty with everyone in the first design is not built.
- **The Incursion.** Its fleets need no armies: one in orbit takes a colony whose defence is gone (`combat::invasion`; see [events-and-crises.md](Design-Events-and-crises)).

### Orders: play, watch, simulate

Orders are commands, so play, watch and simulate are one run by construction (`07 D89`):

| Mode | What it is |
|---|---|
| Play | daily orders as commands: `GroundOrder` (assault, hold, withdraw) and `GroundTarget` (the next target hex; a click on a frontier hex targets it) |
| Watch | the planet screen's **Ground tab**: the surface with held hexes tinted in the attacker's colour, the target ringed, the frontier marked; a side panel with the brigades by kind with strength and morale, the defence pool, the orbital support, the last day's exchange, and Assault / Hold / Withdraw. An enemy colony being invaded opens on it |
| Simulate | the default orders, assaulting the weakest frontier hex on the way to the core; every AI battle uses them |

Holding takes no hex; only the invader orders its battle (`05 GC1`). A ground battle lasts days, so it never pauses the clock as space battles do (`07 D89`).

### Occupation and conquest

At defence 0 the colony changes hands: pops keep their ethics, the colony takes stability −30 for 5 years (1,800 days), shown as "recently conquered" (`01 §10.5`). The surviving brigades garrison the colony and shrink that penalty by up to half, scaled by garrison strength against the pops, so it lies within −30 to −15 (`07 D91`, `05 GC1`; `occupation` 0.5, `garrisonPerPop` 1.0). The Legal Codes institution takes 5 more off it (`07 D282`).

During a war, every colony taken is recorded as an occupation with its owner before; a colony retaken by its owner ends its occupation. Each occupied claim gives +10 war score, and a side's exhaustion grows by 30 per 30 days × its pops occupied over its pops (`07 D112`; see [diplomacy-and-war.md](Design-Diplomacy-and-war)). Capturing a system's starbase does not take its other colonies, which still need an invasion (`07 D113`).

### Partisans (GC2)

Built and merged 2026-12-16 (`07 D323`, the owner's calls of 2026-12-15; `15 §5`; `ground::rising`, `ground::partisans`). They exist only in colonies taken in a war, and only while that war lasts.

- **The Resistance situation.** A war conquest starts it on the colony. It moves daily at 1/30 of a monthly rate: 6, plus the approach (Garrison Rule 0, Amnesty −4 for 2 influence a month, Crackdown −7 for 10 credits a month), plus 0.2 for each point of stability under 25, less up to 12 for a full garrison (`narrative.json`, `resistance`). The garrison is counted against the pops, as for occupation. At 60 it sabotages the colony (stability −5 for 6 months). At the top it rises; at 0 it is crushed (stability +5 for a year).
- **A rising** raises the former owner's partisan brigades on the ground, up to 6 of strength 5. Their strength is 1.2 × (the colony's defence + its garrison) × (1 − the garrison's share), × 1.25 for each era the former owner leads and ÷ 1.25 for each it trails.
- **The battle** is the front above, fought from the next day. The owner's garrison stands in the defence pool and takes its share of the losses. If the partisans win, the colony goes back to its former owner. In the judged run they won 35 of 53 (66%), which the owner accepted.
- **Peace** ends a resistance with no event.

### The persona and companions

| Effect | Rule | Source |
|---|---|---|
| Inspiration skill | empire army strength +5 / 10 / 15%, through the `army.attack` key | `01 §19.2`, `07 D91`, `D134` |
| Leading in person | a brigade's blows × 1.25 when the personal fleet stands in the colony's system | `07 D137` |
| Companion admirals | a companion admiral whose fleet stands in the colony's system adds 5% per skill point to the persona empire's brigades' blows there | `07 D140` |

### The AI

The AI fights its ground battles on the default orders (`07 D91`). Its war AI (M10) chooses invasions (`07 D116`): at war, the enemy colony needing the least force (`force_needed`) among those it can reach in space that are not contested (no battle, no armed enemy fleet, no hostile starbase, so a captured or absent starbase first). Transports at home load `force_needed × 1.5` of the home system's brigades and invade together; one brigade is recruited at the capital each plan, and transports are built up to the force, four at most. These numbers were left untuned until the economy balance pass (`07 D116`).

When the seven `ship.*` keys began to act in both space combat engines (track M, merged 2026-11-28, `07 D295`), invasions in an eight-seed balance run rose from 11 to 54 and colonies changing hands from 47 to 138, almost all on seeds 1 and 2, where tech now decides the wars (`07 D295`; `DESIGN.md` change log, 2026-11-28). The ground rules themselves did not change.

### Ground combat in 3D (designed, not built)

The 3D ground view is designed and not built as of 2026-12-21 (`07 D294`, the owner's calls of 2026-11-28 on `docs/22`). The colony's own 3D hex board (HX1, HX2) is built, and is a different view: the planet screen's hexes drawn as lit prisms. The ground view is planned as milestones GR0–GR6, extending the project's own `wgpu` renderer. For ground combat it means:

- **A 3D diorama over the hex simulation** (GR1–GR4). The daily front stays the rule; the diorama shows it (G3D-2 A).
- **In-person real-time ground battles** (GR5, G3D-2 B), with third-person free roam on the surface as a later goal (C).
- **The persona's hero brigade** built with GR3 (G3D-7 A): strength from skills, gear and boons, present on its hex, with a death roll saved by a story point. Companions lead brigades as heroes.
- **The web fallback.** The 3D ground view needs WebGPU; WebGL2 browsers keep the 2D Ground and surface tabs (G3D-4 A).

The renderer, editor, asset and graphics calls are on [ground-exploration.md](Design-Ground-exploration).

### Budget

A ground battle's day costs ≤ 25 µs native for 91 hexes and 20 brigades, and nothing while no colony is invaded; there is no per-tick polling (`07 D92`). GC1 measured 23.9 µs against its 30 µs line (25 µs × calibration 1.19) on the AI's largest surface (61 hexes) with 20 brigades (`05 GC1`).

### RTS and TB

One daily step in both clocks (`07 D92`). In RTS, orders take effect on the next tick, and the feed reports the player's landings and withdrawals; the clock never pauses for a ground battle. In TB, orders are given in the planning phase and the turn's 30 days resolve them; the turn report lists the days (`15 §3`).

### Other ground numbers in data

`rules.army.ground` in `data/content/hulls.json` also holds these, as `ground::day` uses them:

- `landingDays` 5: the first days, in which a kind's landing bonus adds to its attack.
- `moraleLoss` 1.5: a brigade loses 1.5 × the share of its full strength (× its kind's morale) lost that day.
- `moraleBreak` 0.25: under this average morale, weighted by strength, the brigades withdraw. Those with no room on a transport in orbit are lost.
- `moraleRecover` 0.05: morale regained a day while holding.
- `hold` 0.5: both sides' blows are halved while the invader holds.

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Ground combat | The owner: design a ground combat system; planet-surface exploration still undecided | 2026-11-13 | `07` D7 (the owner's answers at the top) |
| Representation | B. A front across the colony's hex surface, resolved daily (not the abstract exchange alone, nor a real-time ground engine of about 4k LOC) | 2026-11-14 | `07 D89` |
| Modes | Play = daily orders as commands, watch = the Ground tab, simulate = default orders; no clock pause | 2026-11-14 | `07 D89` |
| Unit kinds | A. A data registry: assault, marines, heavy armour | 2026-11-14 | `07 D90` |
| Defences | A. The defence pool stays the defender's strength; terrain, districts and the fortress hex shape where it holds | 2026-11-14 | `07 D90` |
| Orbital support | A. Fire support up to +50% plus bombardment | 2026-11-14 | `07 D90` |
| Persona and companions | A. Hooks in GC1, built with M12a and M12b | 2026-11-14 | `07 D91`, `D137`, `D140` |
| Occupation | A. Garrisons shrink the conquest penalty by up to half; revolts with M11's situations | 2026-11-14 | `07 D91` |
| Partisans | Only in colonies taken in a war, while it lasts; a win hands the colony back; a Resistance situation triggers them; the garrison prevents and fights; a rising is sized against the colony's defence, with an era gap | 2026-12-15 | `07 D323` |
| Bombardment | Scales with the attacking fleet's strength, in every war | 2026-12-16 | `07 D287` (IN1b, IN1c) |
| AI | A. Default orders; M10's war AI decides invasions with `force_needed` | 2026-11-14 | `07 D91`, `D116` |
| RTS and TB | A. One daily step in both | 2026-11-14 | `07 D92` |
| Surface exploration | A. Out of MVP, with hooks | 2026-11-14 | `07 D92` |
| Owner review | The owner kept all of GC1's recommended calls ("Keep all") | 2026-11-14 | `07 D89`–`D92`, `DESIGN.md` |
| Ground in 3D | Own `wgpu` renderer extended; a 3D diorama over the hex sim, then in-person real-time ground battles, free roam later; the persona's hero brigade with GR3; WebGPU only, 2D tabs as the web fallback; after R1 | 2026-11-28 | `07 D294` |

## Not yet built or still open

- **The persona's own brigade.** Leading an assault in person as a brigade with the persona's bonus and a death roll, saved by a story point (`15 §3`, D91), was not built in M12a or M12b (`07 D137`, `D145`); FC2's plan moved it to M16 and FC3 (`07 D216`). On 2026-11-28 the owner placed the persona's hero brigade in GR3 (`07 D294` G3D-7). No source read records it as built; only the ×1.25 leading-in-person bonus exists.
- **The 3D ground view and real-time ground battles** (GR0–GR6, `07 D294`) are not built as of 2026-12-21.
- **Bombardment's opinion penalty** (`01 §10.5`'s first design) has no code.
- **Surface exploration** (sites, ruins and encounters on hexes) was left out of the MVP with hooks (`07 D92`; `07` D7). `07 D294` (2026-11-28) makes third-person free roam on the surface a later goal of the 3D ground work; see [ground-exploration.md](Design-Ground-exploration).
- **AI invasion tuning.** M10's invasion numbers were left to the economy balance pass (`07 D116`).
- **Known gap: how the front advances.** `15 §3`'s design flips one hex for each won day. The built rule ties the number of held hexes to the share of the defence pool taken (`05 GC1`, `ground::day`), and no record says the owner was asked. Track C has been asked about it (2026-12-21).

## Sources

- 01 §10.5 Armies and invasion
- 01 §5.2 Surface hexes
- 15 §1 What exists, §2 The reference games, §3 The calls, §4 How GC1 builds it
- 07 Decisions: D7 (the owner's answers of 2026-11-13 at the top), D38, D89, D90, D91, D92, D112, D113, D116, D134, D137, D140, D145, D216, D294, D295
- 22 Ground in 3D: scoping
- 05 Milestones: M8, GC1
- 00 Status (M-QA merge, 2026-11-19)
- DESIGN.md (pillar "Ground combat"; autonomous calls of 2026-11-14 and 2026-11-19)
- `data/content/hulls.json` (`rules.army`, defence and bombardment rules) and `data/content/surface.json` (terrain defence)

## Related pages

- [Overview](Overview)
- [ground-exploration.md](Design-Ground-exploration)
- [combat.md](Design-Combat)
- [colonies-and-surfaces.md](Design-Colonies-and-surfaces)
- [diplomacy-and-war.md](Design-Diplomacy-and-war)
- [ships-and-fleets.md](Design-Ships-and-fleets)
- [factions-and-characters.md](Design-Factions-and-characters)
- [events-and-crises.md](Design-Events-and-crises)
- [starts-and-exploration.md](Design-Starts-and-exploration)
- [ai-and-victory.md](Design-Ai-and-victory)
- [time-and-modes.md](Design-Time-and-modes)
