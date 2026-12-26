# Magna Dominia Astralia: design document

Every design page in one document. Generated from `docs/wiki/design/`; edit the pages there, not this one.


---

# Time and modes

**Status:** built, as of 2026-12-21. The clocks in M2, the turn-based polish and parity in M13, the automation defaults across M3–M12b and M14; the crisis pause in M20e (2026-11-28), the round time control in UF3 (merged 2026-12-01) and the five game lengths in GP0–GP6 (merged 2026-12-14 to 2026-12-16).

The simulation advances in whole days (ticks), and every rule resolves on every tick. Two controllers drive that one deterministic loop: real-time-with-pause (RTS) and turn-based (TB), and the player can switch between them at any day in single-player without changing the game state. The automation defaults let a fresh game run with very little input, so the player can choose how much of the empire to manage by hand.

## How it works

### Units of time

| Unit | Definition |
|---|---|
| Tick | 1 day. Everything resolves: movement, combat, construction and its material draw, production, trade dispatch and arrivals, market allocation and pricing, pop growth and migration, research, ledger, happiness, piracy, events, diplomacy decay, AI reactions. |
| Month | 30 ticks. A display and rate period only: content rates are written per 30 days (`/mo`), the simulation applies `rate / 30` each tick, and the UI shows 30-day rolling sums ("income this month"). |
| Year | 12 months = 360 ticks. Autosave (RTS), score, crisis checks, leader ageing. |
| Turn (TB) | One month (30 ticks) by default; 10 days, or the Pace Month of `30 × p` days, by choice (below). |

Durations given in months mean 30-day spans. The month is not a processing boundary for the economy: stocks, prices, happiness and research move day by day.

### Game length and pace

New Game offers five lengths (`07 D322`, `docs/33`). The length `L` in years sets one number, the pace `p = L / 300`.

| Length | Years | Pace | Playtime at speed 3 |
|---|---|---|---|
| Accelerated | 200 | × 0.67 | 5 h |
| Quickened | 300 | × 1 | 7.5 h |
| Normal (default) | 450 | × 1.5 | 11.3 h |
| Grand | 600 | × 2 | 15 h |
| Epic | 800 | × 2.67 | 20 h |

- **Progression stretches:** build, research, survey and terraforming days × p, the bills that pay for them × p, growth rates ÷ p, and years that mark progress × p. The research and unity that events and precursor caches give are × p too, so a find keeps its worth against those costs; what a fleet meets on its way through hyperspace is not, because travel is real and a longer game brings more of it (`07 D348`).
- **The action stays real:** combat, travel, weather, the economy's daily flows, crew training, warships' building days and bills, lifespans and the time to answer an event.
- **Where it is set:** `data/pace.json` gives every time key in the content one of five classes (days, bill, rate, year, real), and `datacheck` refuses a key without one. `view::pace` holds the arithmetic.
- **The numbers in the docs and the content are the 300-year base.** Every screen shows the paced figure.
- **End year:** `L` by default, from `L/2` to `L × 5/3` (225–750 at Normal), or Endless. **Crisis year:** `L × 2/3` by default (300 at Normal), from `L/3` to `L × 4/3`, or Off.
- **The engine's own default is 300 years.** The tests, `tools det` and `tools balance` run at that length.
- **A calm long game gets a hint** (GP3b): at Grand and Epic with nothing contested, RTS shows a chip suggesting speed 4 and the TB report suggests the Pace Month.

### One step for both clocks

The simulation exposes `step(world, commandsForThisTick)`, which advances exactly one tick. Nothing in the simulation knows which clock drives it. No event trigger, modifier or rule may test which clock is active, and every feature must state its RTS and TB behaviour in its data or code comment; a feature that only makes sense with reactive input is cut or given a standing order (`01 §15`).

State changes from outside the simulation only through a `Command`, a serialisable order applied at a tick boundary. The UI never mutates simulation state.

### AI planning, the only periodic work

AI empires run their heavy planner once every 30 days, staggered across the month. With `day = tick % 30 ∈ 0..29`, AI empire `e` (0-based among AI empires) of `N` plans on `planDay = floor(e × 30 / N)` and queues its commands in the saved `pendingCommands` table to apply on the following tick. No tick carries more than one plan. Plans run inline at the start of the planning tick under either clock, with no worker thread; a tripwire fails CI if the dearest empire's average plan exceeds 330 µs × the host's calibration (250 until 2026-12-24, `07 D346`; `07 D55`, the owner's call of 2026-11-13, replacing the worker-thread design first written into `05 M9`).

### The real-time clock (RTS)

| Speed | Ticks per second |
|---|---|
| Paused | 0 (pause is free and instant) |
| 1 | 1 |
| 2 | 2 |
| 3 (default) | 4 |
| 4 | 10 |
| 5 | as fast as the budget allows, capped at 120 |

At the default speed 3 one year takes about 90 s and a Normal game of 450 years about 11.3 h. Player commands apply at the start of the next tick. An event choice applies on the tick after the choice is made.

**In the hyperspace view** (`docs/42 §3.2`, `07 D353`, the owner, 2026-12-25: "One clock everywhere; distance gets compressed.") days pass at their usual rate. Pausing or changing speed there keeps the part of the day still to come. The fastest speed shows the trip on the map.

**Crisis pause** (`07 D287` call 3, M20e, merged 2026-11-28). A crisis's start, the fall of one of its seats, portals or hives, and its defeat pause the RTS clock. A stage step only notifies. Before M20e no major event paused the game except the flight view's "Pause on Incident", so this is its own Settings toggle, "Crisis Pause", on by default. TB never pauses for it.

### The round time control

UF3 (`07 D309`, the owner's call of 2026-12-01, merged 2026-12-01) added a round time control at the map's lower right (`docs/23 §8`). In RTS it holds pause and five speed pips; in TB it holds End Turn with the turn number. The owner chose that it replaces the top bar's speed buttons. Those buttons still stand: the milestone that was to remove them, U2c, was never built, and later passes reworked them. Otherwise both clocks show the same layout.

### The turn-based clock (TB)

A turn runs in four phases:

1. **Planning** (simulation halted). The player issues commands; they are queued, shown as pending, and can be revoked at no cost (the × on each row of the report strip's list, while no tick runs). Pending commands are part of the save.
2. **End Turn.** The batch is locked and tagged with the tick it applies on, tick 1 of the turn. Movement orders are continuous once issued.
3. **Resolution.** One `step()` call a day of the turn. With the hyperspace view on a fleet, the days that fleet spends in hyperspace play one at a time, one second each, until they end or the player skips (`docs/42 §3.2`). Reactions during resolution come only from standing orders (fleet stance, market policies, auto-build), never from new input. AI planners run on their planning days inside the resolution, as in RTS.
4. **Turn report.** A window that opens after each turn and is toggled by Report beside End Turn. It holds the choices waiting, a playback scrubber and a digest (below). Event popups that require a choice are presented now, in order; their effects apply on the tick after the choice, which is tick 1 of the next turn.

As built in M13 (`07 D93`, `D94`), with the Pace Month from GP2:

- **Playback.** While a turn resolves, the app's driver records after each tick the fleets the player can see, at their map positions. The track lives in the turn report only and is dropped at the next turn; nothing is saved or hashed, so RTS and TB parity is untouched. Battles come from the battle events. While "Show on Map" is on, the scrubber's frame replaces the live fleet layer on the galaxy map. One scrub step is budgeted at 2 ms (`07 D96`).
- **Digest.** Each empire's credits, influence, unity and banked research at the turn's start and end; the player's markets' price moves of 10% or more, the eight largest; the player's new techs, a count of other empires' techs, first contacts and conquests.
- **Turn length.** `Control::SetTurn` takes 30, 10 or the Pace Month while no tick runs. The TB bar shows 30 Days, 10 Days and, in a game that isn't 300 years long, Pace Month (45 days at Normal). A command issued during a resolving turn applies on the first tick of the next turn of that length. The length is a driver setting and is not saved: a loaded game starts at 30.
- **Auto End.** A switch beside End Turn. In the planning phase it ends the turn when no choice is waiting and no battle waits for its result.
- **Stance nudge.** In TB each military fleet's orders show its stance as a picker, with the reason in the hover text: no reactions until the next turn.

### Battles and the clock

When a battle is the player's (its empire is in an engaging pair there; while the AI runs that empire, only when the persona's own ship is in the fight), the battle waits for the tactical screen. The driver runs no tick while the battle waits, in RTS and inside a TB turn alike; the result applies on the next tick (`07 D66`). Ground battles are the exception: they are daily orders and do not pause the clock (`07 D89`). See [combat.md](Design-Combat) and [ground-combat.md](Design-Ground-combat).

### Events and timeouts

An unanswered event auto-resolves to its default option after `timeoutDays` in both modes.

### RTS and TB compared

| Concern | RTS | TB |
|---|---|---|
| Player command application | next tick | tick 1 of the next turn (movement continuous once issued) |
| Economy | every tick, all empires | identical (one daily resolution for each day of the turn) |
| AI planning | every 30 days per AI empire on its planning day `floor(e × 30 / N)` | identical (runs during resolution) |
| Reactions | standing orders + player can pause | standing orders only; the UI nudges stance selection on every fleet order |
| Events needing a choice | a popup at once while the clock runs on, with optional pauses for a flight incident and for a crisis; effects the tick after the choice. In both modes the map under it takes no clicks, and an answered popup closes at once | collected into the turn report; effects on tick 1 of the next turn |
| Combat and price visibility | live | playback scrubber from battle reports and daily price logs |
| Autosave (a Settings toggle, on by default) | yearly, into a ring of 5 | every turn, into the same ring |
| Research picks | auto-pick by default (a setting); with it off, the empty slot waits for the player | the same |
| Undo | none | planning-phase commands revocable |
| Speed | 1–5 | End Turn + optional Auto End |
| Persona actions | commands next tick; contracts have tick deadlines | identical; the turn report lists contract state and cargo sales |

**Switching clocks** is allowed in single-player at any day; the state is identical. The choice is remembered per save (the save container's tag carries the clock mode).

**Parity test** (`rts_and_tb_runs_hash_alike`, `05 M13`, `07 D94`): Tiny, seed 3, 2 AI empires, six scripted commands at apply ticks 0, 17, 30, 95, 200 and 213, no event answered. 360 RTS ticks, 12 TB turns of 30 days and 36 of 10 days give one hash. A revoked planning command leaves the turn's hash equal to a run without it.

### Automation defaults

Automation runs as standing orders on the timer heap, never by per-tick polling. A fresh game with all automation on is meant to be playable by only picking techs, setting fleet orders in wars, and answering events.

| System | Default automation | Player override |
|---|---|---|
| Science ships | auto-explore and auto-research anomalies | manual target, project queue |
| Construction ships | auto-build stations on every surveyed deposit in owned systems (home system first), then habitats at the richest in-system bodies while alloys exceed 200, in owned systems only; materials by the local rule of `01 §10.4` | manual |
| Colonies | the governor builds districts and buildings toward the designation, keeps 1 slot free, fixes projected shortages in a priority order, builds a Spaceport when freight utilisation is over 80%, builds housing when crowding is over 1.1, zones before it builds; auto-expedition | the Automatic Building switch on each colony (the governor here is that automation, not the leader) |
| Markets | all stock policies `auto`; sells overflow; every 30 days buys any traded commodity that covers under 30 days of demand up to 30 days, while credits stay at 3 months of upkeep or more (`07 D308`) | per commodity |
| Research | each slot on auto takes the goals' next step, else the cheapest tech of the field with the fewest slots at work; a slot off auto takes only the goals' next step | per slot |
| Fleets | auto-upgrade when docked; auto-refuel; auto-return to supply when readiness < 50 or fuel < 10 hyperspace days (`2 × Σ fuelPerJump`) | stance, manual orders |
| Diplomacy | none (always manual); AI proposals arrive as notifications | — |
| Trade fleets | a freighter with the standing order takes the best route itself (M17a, `07 D275`, 2026-11-22) | manual route |
| Hub designation | manual; the suggestion at 30 route days is not built | manual |

**The governor's shortage rule.** A shortage is projected when `stock / max(dailyDemand − dailyProduction − imports30d, 0.0003) < 360` days, where `imports30d` is the market's 30-day mean of arrivals. It is never raised for a commodity that another market in the same system holds 90 days or more of, so import-fed domes do not demand their own farms. The fix order is: food → energy → goods → gas → refined fuel → alloys → rare ore → ore → components → luxuries → rare metals (a Metal Refinery where the empire already makes rare ore in the system, else a Smelter, `07 D162`) → machine tools → batteries → crude fuel. The system's most populous own colony also counts its starbase's refined-fuel draw and stock (`07 D57`). A fix that could not be ordered is not tried again at that colony for 3 governor periods, or until a construction in its system finishes or the colony gains a slot or a surveyed hex (`07 D242`).

**Governor timing.** Governor decisions are evaluated when a colony's state changes or once every 30 days per colony (staggered by colony id), never every tick.

**Stuck builds** (`07 D264`). A governor's own district or building that has made no progress for over `budget.cancelAfter` (360) days since it started drawing is cancelled on the colony's governor day. The slot and the hex are freed and nothing drawn comes back. The player's own orders are never cancelled. The AI cancels any district, building, ship or upgrade of its own stuck that long, on its planning day, in RTS and TB alike. Since 2026-11-30 a build still gathering its first stock is marked idle on its first waiting day, so it too is cancelled after `cancelAfter`; before, such a build held its slot forever (track M's construction deadlock fix, `00-status`).

**Settings screen** (`07 D145`, built in M12b for M14). Three automation defaults, all on by default: research auto-pick, colony governors, and science ships' auto-explore. They are saved with the settings and passed to a new game as `GameSettings::manual`; the chosen ones start off for the player's colonies, science ships and research, including new colonies and new science ships. Each stays the per-colony, per-fleet or research toggle it was in play.

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Daily resolution | Every rule resolves every tick at 1/30 of the per-30-day content rate; the month is display only | 2026-11-01 | `01 §1` (v0.8) |
| Default TB turn length | One month (30 ticks) | 2026-11-13 (owner's answer to `D6`) | `07 D6` |
| AI planning | Inline at the start of the planning tick, no worker thread, a tripwire of 250 µs × calibration, 330 since 2026-12-24; replaces the worker-thread plan of `05 M9` | 2026-11-13, 2026-12-24 | `07 D55`, `D346` |
| Player battles pause the clock | No tick runs while the player's battle waits, in RTS and TB | 2026-11-13 | `07 D66` |
| Turn report | Playback kept by the driver, unsaved and unhashed; digest of ledgers and price moves; a TB window after each turn | 2026-11-14 | `07 D93` |
| 10-day turns and auto end turn | 10-day turns built as an unsaved driver setting; auto end turn waits only on choices and a waiting battle; TB stance picker on military fleets | 2026-11-14 | `07 D94` |
| Automation defaults on the settings screen | Research auto-pick, governors and auto-explore as saved settings passed to a new game | 2026-11-16 | `07 D145` |
| Governor retry back-off | A fix that could not be ordered waits 3 governor periods or a change | 2026-11-18 | `07 D242` |
| Stuck-build cancel | Governor and AI builds stuck 360 days are cancelled without refund; player orders never | 2026-11-19 | `07 D264` |
| Research auto-pick | The research draw and its category focus are gone; a slot with Auto on takes the cheapest researchable tech when no goal step is available (a field's slot until `07 D314` gave every empire one pool and six slots). This replaces the "auto-pick by focus" wording of `07 D145` | 2026-11-21 | `07 D278` |
| Threads | Threads only through `sim::par`, det hashing the same single- and multi-threaded; the harness is merged, the Cores setting is not built until a pass pays | 2026-11-18 | `07 D240`, `DESIGN.md` autonomous calls |
| Crisis pause | A crisis's start, a fall and its defeat pause RTS under a "Crisis pause" toggle, on by default; stages only notify; TB never pauses | 2026-11-28 | `07 D287` call 3 |
| Round time control | To replace the top bar's speed buttons; RTS pause and speed pips, TB End Turn with the turn number. The control is built, the removal is not | 2026-12-01 | `07 D309` call 3 |
| Game length | Five presets with one pace each; progression stretches and the action stays real; Normal (450 years) is New Game's default | 2026-12-09, the default flipped 2026-12-15 | `07 D322`, `docs/33` |
| Pace Month | A third turn length of `30 × p` days, so a TB game stays at 3,600 turns | 2026-12-09 | `docs/33 §8` call 10 |

## Not yet built or still open

- The Cores setting for core offloading (`07 D240`) is not built; `sim::par` exists with no parallel caller.
- The top bar's speed buttons still stand beside the round time control. The owner chose to remove them (`07 D309` call 3), and no milestone holds that work now.
- `05 M2`'s hidden-tab web check (ticks elapsed with the tab hidden) is owner-manual and not recorded as measured.

## Discrepancies noted

None.

## Sources

- 01 §1 Time model
- 01 §15 Turn-based vs real-time specifics
- 01 §17 Automation defaults
- SPEC.md (glossary: tick, month, turn, command, planning day)
- 07 Decisions: D6 (the owner's answers of 2026-11-13 at the top), D55, D66, D89, D93, D94, D96, D97, D145, D240, D242, D264, D275, D278, D287, D308, D309, D314, D322, D348
- 33 Game length
- 23 The UI/UX pass, §8 (UF3's round time control)
- 00 Status (M20e, the construction deadlock fix, UF3)
- 05 Milestones: M2, M9, M13, M14
- DESIGN.md (pillar "Time and modes"; autonomous calls of 2026-11-14 and 2026-11-18)

## Related pages

- [Overview](Overview)
- [ai-and-victory.md](Design-Ai-and-victory)
- [architecture-and-performance.md](Design-Architecture-and-performance)
- [colonies-and-surfaces.md](Design-Colonies-and-surfaces)
- [combat.md](Design-Combat)
- [ground-combat.md](Design-Ground-combat)
- [events-and-crises.md](Design-Events-and-crises)
- [presentation-and-ui.md](Design-Presentation-and-ui)
- [progression.md](Design-Progression)
- [flight-view.md](Design-Flight-view)


---

# Galaxy and hyperspace

**Status:** built, as of 2026-12-21. Galaxy generation in M1, hyperspace and deep space in M8c (verified 2026-11-13); lock trade links in M19a (2026-11-23); the galaxy's shape and the Milky Way for Sol starts (`07 D305`, merged 2026-11-30) and Elliptical's central falloff (merged 2026-12-01); a home with no system in range no longer panics generation (seed 1934, merged 2026-12-04); the star types ST0 to ST3 and the galactic centre (merged 2026-12-09) and the stars' events and works, ST5 (merged 2026-12-14; `docs/29 §5`, `docs/30`); the automata's raids, PR2 (2026-12-05); 3D hyperspace, HS1 to HS3 (merged 2026-12-04 and 2026-12-08).

The galaxy is generated as a pure function of the seed and the settings. There are no hyperlanes: star systems sit in hyperspace, an open and dangerous medium that fleets cross from any system to any other along routes planned at departure. Its weather (storms and currents) is fixed by the seed and the month, so travel is forecast exactly but never stable. Empires build beacon corridors that the shifting currents keep bending, and later techs add warp and buildable wormholes (Hyperspace Locks). Beyond charted space, deep space grows more dangerous and more rewarding with distance.

![A schematic of hyperspace: routes, storms, currents, corridors, Locks, anchors and deep space](img/hyperspace.svg)

The schematic is not to scale. The rules behind each numbered item are in the sections below.

## How it works

### Conventions

Map coordinates are a 1000 × 1000 unit square. Ship `speed` is map units per 10 days. Generation is a pure function of `(seed, settings)`: same inputs, same galaxy, on every platform. Costs, building days and a cache's research on this page are the 300-year base; a longer or shorter game multiplies them by its pace, × 1.5 at Normal (`07 D322`; see [Time and modes](Design-Time-and-modes)). Travel, weather and the 3-day windup are the same at every length.

### Settings

| Setting | Options (default bold) |
|---|---|
| Size | Tiny 150, Small 250, **Medium 400**, Large 700, Huge 1000 systems |
| Shape | **Spiral-2**, Spiral-4, Elliptical, Ring, Clustered; a Sol start is always the Milky Way, which is not in the creator's list (`07 D305`) |
| AI empires | 0–24, **8** on Medium (Tiny 4, Small 6, Large 16, Huge 24). A Lore galaxy has at least 5, or 6 when the player's people is not one of the core peoples |
| Mode | **Lore**, Sandbox |
| Star mix (`docs/29 §1.4`) | **Curated**, Realistic (the shares near the Sun) |
| Habitable density | Sparse 0.6×, **Normal 1×**, Dense 1.5× |
| Hyperspace weather | Calm 0.5×, **Normal 1×**, Turbulent 1.5× (scales storm count and current strength) |
| Game length | 200, 300, **450**, 600 or 800 years |
| Game end year | 225–750 at Normal, **450**; Endless |
| Endgame crisis year | 150–600 at Normal, **300**; Off |

There is no setting for pirates.

### Generation algorithm

1. **Density mask** from the shape: spiral arms by a logarithmic spiral, 0.08 + 0.06 r of an arm period wide with a 0.03 floor between arms (`07 D305`); elliptical by a Gaussian; ring by an annulus; clustered by 6–12 Gaussian blobs; the Milky Way for a Sol start (below).
2. **Placement:** Poisson-disc sampling within the mask, minimum separation `d_min = 0.9 × sqrt(area / N)`, the area being the mask's own (its mean density on a 64 × 64 grid, `07 D305`), shrinking by 8% after 2,000 rejections in a row, until N systems (`01 §2`). Neighbouring systems end up about 20–45 units (1–2 cells) apart at Medium.
3. **Hyperspace clouds:** 6–12 cloud discs of radius 2–6 cells and 0.6–1.8 extra drag at the centre, rolled after empire placement (step 9) and moved off any home system, so no empire starts blind (`07 D46`).
4. **Stars** by weight, from 22 classes in `stars.json`. One of them, `supermassive`, is never rolled: it is Sagittarius A* at the centre of the Milky Way (`docs/30`). The curated weights:

   | Class | Weight | Class | Weight |
   |---|---|---|---|
   | Orange dwarf (K) | 22 | Neutron star | 1.2 |
   | Yellow dwarf (G) | 17 | Black hole | 0.8 |
   | Red dwarf (M) | 16 | Pulsar | 0.6 |
   | F | 10 | Red supergiant | 0.6 |
   | Flare star | 8 | O | 0.5 |
   | A | 5 | Blue supergiant | 0.5 |
   | Brown dwarf | 5 | Cepheid | 0.4 |
   | White dwarf | 4 | Carbon star | 0.3 |
   | B | 3 | Wolf–Rayet star | 0.3 |
   | Red giant | 3 | Magnetar | 0.3 |
   | Young star | 1.5 | | |

   The class drives the planet count (0–6), the light on each orbit and the system's effects. A pulsar or magnetar takes shields to nothing in combat and a Wolf–Rayet star halves them. A station delivers more energy at a neutron star (+50%), a pulsar or a magnetar (+100%), and more research at a black hole, pulsar or young star (+25%). The heaviest stars add drag to their hyperspace cell. A star may have a companion by its class's chance, 44% for F, G and K. The full table is in `docs/29`.
5. **Bodies:** an orbit's starlight puts it in one of five bands (scorched, hot, temperate, cold, outer), and each planet slot rolls a type from its band's weights. Habitable classes are continental, ocean, tropical (wet); arid, desert, savanna (dry); alpine, tundra, arctic (cold). Non-habitable: barren, molten, toxic, frozen, gas giant, ice giant, asteroid belt. Sizes: habitable 8–22 (normal 12–18), gas and ice giants 25–30 (uncolonisable), others 5–15. Each body gets a surface seed and 0–3 orbital deposits `(kind ∈ ore | gas | rare ore | energy | research, amount 2–6)`, exploitable by a station. Every gas or ice giant carries a gas deposit (`07 D290`).
6. **Home systems** follow one template (see [starts-and-exploration.md](Design-Starts-and-exploration)). Beyond the home system, each empire gets two habitable planets of the same climate group within 8 cells.
7. **Regions:** every system belongs to one of 8 sectors (nearest of 8 seed systems by map distance, ties by lower id); sectors name the map and own the pirate loot pools. A system whose cell's cloud drag reaches 2.2 is flagged **nebula** (6–19 systems at Medium), with a sensor penalty of −2 jumps (−4 cells) for a source inside, minimum 0 (own system only).
8. **Points of interest:** anomalies are not placed at generation; they are rolled at survey time from the body's seed. Archaeology sites 1 per 25 systems, precursor sites 6 per galaxy (one chain), derelicts 1 per 40 systems, pirate pockets 1 per 50 systems at least 10 cells from any homeworld (the pocket's region starts at piracy 0.5 with a pirate base). One system, the farthest from every home, is sealed: the Recusants' (M20c).
9. **Empire placement:** greedy farthest-point by map distance, ties broken by the habitable count within 4 cells. An Elliptical galaxy keeps its homes within 0.7 of its radius while it has enough eligible stars.

**Output:** systems, bodies, sectors, points of interest and the hyperspace grid with its clouds. At Medium: 400 systems, about 1,300 bodies, of which about 150 are habitable.

### The galaxy's shape and Sol's place

The owner asked (2026-11-30, to track U) that "the galaxy map should actually reflect the galaxy shape, and Sol starts should actually be fixed in the actual position that our solar system is in the galaxy" (`07 D305`). Track U had found that the 2- and 4-arm spirals read as a blob: their arms were wide (0.11–0.21 of a turn), the floor between arms was 0.08, and the packing filled the gaps to reach the system count. Her two calls: **"Milky Way shape"** for every Sol start, and **"Published numbers"** for that shape. Track M built it, merged 2026-11-30 (`00-status`).

| Change | As built (`07 D305`) |
|---|---|
| Every spiral | Arm width 0.08 + 0.06 r of an arm period (was 0.11 + 0.1 r), with a 0.03 floor between arms (was 0.08): the spec session's middle setting, after a sharper one cost the year-50 expansion box. 59–64% of systems sit near an arm, against 27% before |
| Every shape | The Poisson disc's first spacing comes from the mask's own area, `0.9 × √(area × fill / N)`, so a narrow mask packs its arms instead of spilling into the gaps. Elliptical, Ring and Clustered pack their masks tighter too |
| The Milky Way (`Shape::MilkyWay`) | A central bar; Scutum–Centaurus and Perseus as the major arms; Sagittarius and Norma–Outer as the minor arms; the Local arm (the Orion Spur) between Sagittarius and Perseus. The arms are Reid et al. 2019's log-spiral fits, the bar is Wegg, Gerhard and Portail 2015's (half-length 5.0 kpc at 28° to the Sun–centre line), and R0 = 8.15 kpc is 0.55 of the disc. The bar and bulge pack at 0.5 of the Poisson spacing, the minor arms up to 1.5 |
| Sol | Fixed 0.55 of the radius out, below the centre, in the Local arm (`galaxy::sol_point`). The home-eligible system nearest that point is moved onto it and taken as the first pick of empire placement; the AI homes follow farthest-first. Sol's 18 real neighbours take the nearest systems, with their own names and classes (`galaxy.json` `neighbours`; `docs/29 §8a`) |

The parameter table, its citations and the map's departures from the measurements (the major arms 1.5× wide, each arm carried 120° past its measured span except the Local arm, the 3-kpc arm left to the bar) are in `01 §2`. The shape was compared by eye with a published top-down illustration; nothing from it ships. `tools galaxy [--sol]` draws the map as a PNG. On the Sol start the player had 20 colonies outside home by year 50 against an AI median of 15, with the nearest rival 280 units away (`00-status`, 2026-11-30). Generation only: RTS and TB are the same.

**Elliptical's central density** (track M, merged 2026-12-01): `galaxy::spacing` returns `1 / sqrt(max(density, 0.08))` for an Elliptical, so it is dense at the core and thins toward the rim. The spec session had noted that D305's area-based spacing still left an Elliptical filling its ellipse evenly (DESIGN open questions, 2026-11-30). No default seed uses Elliptical, so the goldens did not move (`00-status`).

**The look.** How the galaxy is painted from this shape (`07 D306`, the artist's impression built in UF2b) and the dimmer stars with the shape carried by luminous dust (`07 D310`, UF2c, merged 2026-12-01) are on [Presentation and UI](Design-Presentation-and-ui).

### The hyperspace grid

Hyperspace is a coarse grid over the galaxy's bounding box (`07 D43`, corrected by `07 D46`):

| Size | Cells across the world | Grid with the 12-cell margin |
|---|---|---|
| Tiny | 28 | — |
| Medium | 45 | 69 × 69 |
| Huge | 71 | 95 × 95 |

Cells are `0.45 × sqrt(1,000,000 / N)` units wide (22.5 at Medium). The 12-cell margin on every side holds the outer depth bands. Each cell stores byte columns:

| Column | Range | Changes |
|---|---|---|
| `drag` | 1.0 to 3.0, the factor on travel time | static, from the generation clouds and the heaviest stars (Sagittarius A* 1.2 over 3 cells) |
| `storm` | 0 to 1 | monthly weather |
| `current` | a direction and a strength 0 to 1 | monthly weather |
| `corridor` | an owner and a strength 0 to 1 | when corridors are built, drift or break |

### Weather

Weather is a pure function of `(seed, month)`, changed only where a great work acts on it.

- **Storms:** K drifting discs, K = systems / 10 (times the weather setting). Each storm slot lives through periods of 20 months; each life lasts 3–18 months from a seeded origin anywhere on the grid, drifts up to 1.5 cells a month, has a radius of 2–6 cells, and its intensity rises and falls over the life (`0.6–1.0 × sin`) (`07 D46`).
- **Currents:** a low-frequency field of three sinusoidal modes per component, with periods of 120, 180 and 240 months, strength at most 0.5 at Normal. It rotates and drifts over years. The cost factor from currents runs 0.75–1.25.
- **Caching:** the current and the next month are rasterised and cached. Cells a route enters after the next month take the next month's weather; the route's computed legs are what the simulation applies, so a route arrives on its computed day with its computed fuel and damage by construction (`07 D46`, correcting D43's "exact forecast").
- The weather moves on the first tick of a month. The monthly raster is budgeted at 2 ms.

### Travel

- **Departure.** A fleet leaves a system after a 3-day jump windup at the system edge, enters hyperspace and follows a route planned once, at departure, on the forecast grid. Arrivals appear at the destination's edge on the route's computed day. Neighbouring systems 20–45 units apart are about 2–5 days at speed 100 in calm space (`01 §10.2`).
- **The planner:** A* over the eight neighbours of a cell, with days as the cost, at the slowest ship's speed (a ship in a Tug's tow moves at the tug's; [ships-and-fleets.md](Design-Ships-and-fleets)).
- **Cell cost:** `cell / (speed / 10) × (drag + storm) × (1 − 0.5 × current·heading)` days. Inside a corridor of strength `s` that the fleet's empire may ride (its own, an ally's, or one of an empire it has open borders with), the cost is `× (1 − 0.33 s)`, and drag and storm are scaled by `(1 − s)`. A stranger's corridor is no faster, but storms in it do only `(1 − s)` of their damage.
- **Stances:** `direct` minimises days; `cautious` adds the expected storm damage at 10 days per 1% hull and each expected encounter at 50 days. `FleetRoute` sets a fleet's stance for its next trips.
- **Settled, never stepped.** The route's cells, entry days, arrival day, fuel and storm damage are computed at departure, stored in a shared route arena (a CSR column, no per-fleet `Vec`) and applied by settling on the route's events. A fleet in transit does no work on the ticks between them.
- **Fuel:** `Σ fuelPerJump / 5` per hyperspace day, times `1 + storm` and the depth factor. Leaving a system for hyperspace burns a share on top (`07 D299`), except through a Lock. A fleet's tank holds `10 × Σ fuelPerJump`.
- **Storm damage:** `0.5% × storm` of hull per day, armour first, halved by shields, never taking hull below one point. Weather wears fleets down; battles destroy them.
- **Stranding:** the route's cumulative fuel beyond the fleet's fuel at departure turns the rest of the route to 25% speed. A fleet that departs dry crawls the whole route.
- **Re-planning:** a route never re-plans in flight. A new order re-plans from the fleet's current cell, with no windup when the fleet stands in hyperspace. A fleet may be ordered to a cell; a fleet stopped in hyperspace stands at the cell's place, `SystemId(1024 + cell)`.
- **Emergency jumps** after a lost battle stay M8's straight 3-day jump to the nearest own system by distance, with no route, so nothing meets a retreating fleet (`07 D46`).

### Intercepts

Each route's `(cell, day)` footprint, one per day it spends in a cell, is indexed in an ordered map. When a route is planned, the planner finds the earliest shared `(cell, day)` with a hostile footprint the fleet can sense and schedules an intercept there as a heap event, if either side is willing (`01 §10.3`). At the event the other fleet must be in that cell that day, else the fleet's next event is scheduled. The battle happens at the cell's place, and survivors take up their orders when it ends. Nothing is polled.

### Corridors

Corridors are the built structure of hyperspace, trade routes that empires build and that the currents keep trying to bend. AI empires link their hubs with them, one at a time on their planning day, and order a broken one again (2026-12-22; 01 §2.1).

| Aspect | Rule |
|---|---|
| Order | `BuildCorridor` between two own starbases (tech: Beacon Engineering) |
| Path | the route a freighter plans that day |
| Cost | 20 alloys and 2 components per cell, over 6 days per cell, built as two halves at the two starbases, each drawing half the bill by the local rule of `01 §10.4` |
| Strength | built cells take 1.0; a newer corridor takes a shared cell |
| Who gains | shelter from storms for everyone; speed and drag cover for the owner, its allies and empires it has open borders with; trade only on an empire's own |
| Drift | each month a cell loses `0.2 × shear × (1 − stabilisation)`, where `shear` is the change in the current across it since last month over the Normal strength (so Turbulent weather wears faster) |
| Break | a cell below 0.3 breaks (0.2 with Corridor Stabilisation) |
| Repair | a broken corridor stops charting its cells; `BuildCorridor` on the same pair re-surveys it at the same cost |
| Effects | speed and storm and drag cover (above), freight at half cost, +0.2 piracy security in the regions it crosses |
| On screen | "beacon road": the starbase panel lists its roads with their strength, built share or fading, and Build Beacon Road picks the other end on the map, with the route, cost, days and gain before the order (`crates/ui/src/roads.rs`, `Query::Road`; 2026-12-22) |
| CPU | decay is settled per corridor on its own staggered day of the month by a heap timer; every corridor event recomputes its owner's trade fields |

Megastructures add corridor holding: a Hyperspace Anchor stabilises every corridor within its radius and lowers depth around it, and a Beacon Spire holds nearby corridor cells (`07 D78`; see [megastructures.md](Design-Megastructures)).

### Tiers of travel

| Tier | Tech | Effect |
|---|---|---|
| 1 | Hyperspace Drive (physics; leads to the First Jump) | hyperspace travel |
| 1 | Beacon Engineering (engineering) | `BuildCorridor` |
| 2 | Corridor Stabilisation (physics) | corridor decay −50% (`stabilisation` 0.5), break threshold 0.2 |
| 3 | Warp Drive (physics) | a warp core, a utility component with power 6. A fleet whose every ship carries one charges 10 days at the system edge in place of the windup when its target is within 8 cells, then arrives the next day, ignoring drag, storms and intercepts (no footprints), at 3× the fuel of the straight distance's days |
| 4 | Lock Theory (physics) | a Hyperspace Lock megastructure at an own starbase of size 6 or more |
| 6 | Wormhole Engineering (physics) | a Grand Lock, which also sends a fleet to a charted system with no Lock, within 15, 25 or 40 cells by its stage |

**Hyperspace Locks** (`07 D46`, moved unchanged onto the megastructure model in S1):

- Cost 5,000 alloys and 800 components from the starbase's market over 1,080 days; upkeep 30 credits and 4 components.
- Each crossing draws 20 energy per unit of hull size from the Lock's market. A Lock whose market holds no energy is shut (`07 D292`).
- A fleet in a Hyperspace Lock system ordered to another own Hyperspace Lock system crosses in 1 day after the windup.
- A fleet may also cross between its own Hyperspace Lock and the Hyperspace Lock of an ally (`07 D327`) or of an empire it holds an open-borders treaty with (`07 D114`), as between its own. The Lock it leaves pays the energy, whoever owns it. A federation alone opens no Locks, as it opens no borders.
- **Trade links** (`07 D283`, built in M19a on 2026-11-23): an empire's own hub pair with usable Hyperspace Locks at both hubs' systems (its own, an ally's or an open-borders partner's) takes the jump's days when quicker than the flown route, with no piracy and no loss on the jump, freight paid on the shorter days only, and closed by a blockade at either gate. A Hyperspace Lock serves the hub at its own system. Pact routes and the Galactic Exchange's legs still fly.

There are no natural wormholes: they were removed with the lanes, and Hyperspace Locks are the buildable wormholes (`07 D46`).

### Distance replaces hops

With no lanes, every range that once counted jumps is measured in cells or route days (`07 D46`):

- Supply range and sensor range are radii in cells from the source's cell. Content keeps its ranges in jumps, at `cellsPerJump` 2.
- The trade network's freight is `amount × (routeDays + 2 × 2.5) × 0.05`, at half on a route's corridor share. A shipment lands its route days plus one later; the longest route is 60 days before the split at a hub.
- Routes are planned per hub by a Dijkstra field of route days at freighter speed 100 over the month's grid, through the empire's corridors. Each hub is recomputed on its own day of the month (its market id mod 30), so every field is at most a month old; its tick is saved so a loaded world recomputes it on that month's grid.
- Piracy is kept per region of 6 × 6 cells (12 × 12 regions at Medium with the margin, 16 × 16 at Huge). A route's exposure is the sum over the regions it crosses of level × days. A region's security is its best starbase's, its patrolling ships', 0.1 × the claimed share of its systems, and +0.2 with an intact corridor through it.
- Migration looks within 16 cells, weighted by `1 + cells / 2`.
- Sectors, empire placement, retreats and the automations' "nearest" use map distance.

See [trade-and-logistics.md](Design-Trade-and-logistics) for the trade network built on these routes.

### Deep space

Danger and reward rise together with distance from charted space (`07 D45`).

**Depth.** Each cell has a depth: its distance in cells to the nearest system or to a corridor cell of strength 0.3 or more. Corridors push charted space outward, and a breaking corridor lets the deep back in. Depth is computed once per galaxy and refreshed by one breadth-first pass when a corridor is built or breaks, never per tick.

| Band | Depth (cells) |
|---|---|
| charted | 0–2 |
| fringe | 3–5 |
| deep | 6–9 |
| abyss | 10 or more |

**Attrition** from depth `d` above 2, per hyperspace day:

| Effect | Amount |
|---|---|
| Readiness | `−0.5 × (d − 2)` |
| Fuel | `× (1 + 0.1 × (d − 2))` |
| Hull wear | `0.1% × (d − 2)`, which repair restores |

**Unknown threats.** Deep factions are spawned as encounters. All fight under the pirate row (hostile to everyone, no ledger), with their own hulls, aggressive; what is left of them goes when their battle ends (`07 D46`).

| Faction | Where | Hull multiplier |
|---|---|---|
| Pirate raiders | fringe and deep | 1× (raider hulls) |
| Derelict automata (precursor guardians) | as a cache's guards, met by the fleet that enters the cache, and as raids (below) | 1.5× (`automaton`) |
| Void fauna | abyss | 2× (`void_fauna`) |
| The Crossing's guardians | where the Crossing's stages stand (`07 D280 §4`) | 1.5× (`elder_ward`) |

Encounter odds per day are `0.002 × (d − 2)²`, capped at 0.15. Strength is `power = 200 × (d − 2)` times the faction's multiplier, in as many ships as reach it. An encounter is rolled for each cell-day of a route when the route is planned, from a stream derived from `(seed, cell, day)`, scheduled like an intercept and fought through the combat resolver. A planned encounter re-rolls at its event on the depth of that day, so a corridor built in between can spare it. A `cautious` route weighs expected encounters.

**The automata raid** (`07 D280 §3`, PR2, 2026-12-05). An empire's deep outposts, deep works and corridors that reach depth 6 or more add up to a pressure. Raids come every `1,440 / pressure` days, at least 120 apart, and grow with it. A raid that holds its target for 30 days takes the outpost, ruins the work or breaks the corridor. Three clues reveal the First Foundry, and its fall ends the automata.

**Rewards.** Sites are a pure function of `(seed, cell)`, with a chance per cell of `0.01 × (d − 2)`, at most 0.12, never at depth 2 or less. Site depth is taken from the galaxy's own depth (systems only), so building or breaking a corridor never makes sites appear or vanish (`07 D46`). Kinds are weighted cache 0.3, stash 0.4, field 0.3; a cache only from the deep band inward, else a stash.

| Site | Contents |
|---|---|
| Precursor cache | guarded by automata; 600 research into the empire's pool from each. One in three holds a derelict exotic hull at half strength; the rest give half the insight a technology needs, and half of these also one of six precursor items (a unique component or hull mod for the persona's fittings; nothing can fit one yet, known fault 61). Opened caches also give precursor clues (`07 D85`) |
| Stash | a derelict destroyer at half hull (20%; a smaller warship the finder can build while it cannot build destroyers, and credits only when it can build no warship), a load of 50–200 into the hold (30%), or 200–800 credits; 15% more for each cell of depth past 2 |
| Rich resource field | a deposit of amount 6–10 of ore, gas, rare ore, research or exotic matter, mined by a deep outpost |

**Wild space** *(start; 2026-12-23, `docs/research/2026-12-23-free-exploration.md`)* gives a trip off the roads something to find and something to fear. It is every cell of depth 1 or 2 more than 4 cells from every home when the galaxy was made, about 740 in a Medium galaxy, marked once.

| What | Number |
|---|---|
| Finds, besides signals | 3% of its cells, about 22 a galaxy, each paying once |
| Of them lost cargo | seven in ten: a stash without the gain from depth, its ship a warship of a kind the finder can build |
| Of them dead Concord beacons | two in ten: the charts show every find within 6 cells and the beacon gives a quarter of the insight a technology needs; they stand unlit in the flight view once found, the road beacon's own model without its lamp |
| Of them precursor caches | one in ten, with a guard of power 300 |
| Raiders | 0.6% a day from year 5, at depth 3's strength (200), sparing any fleet of over three times that, in the unlit part more than 4 cells from any owned system |
| Incidents there | depth 3's odds, from the first day |
| Wear, readiness, fuel | as in charted space |

The raiders' part is marked again only when a system changes hands or a road opens or breaks (`deep::rewild`). A cautious route weighs their odds. A computer empire's science ship picks up lost cargo and dead beacons too, between two jobs: within 10 cells of an own system and nearer to it than to any other empire's, no farther off than its next survey, at most a 5% chance of raiders on the way, and one in five years at most (`deep::errand`, 2026-12-23). A plotted route's tooltip names the chance of meeting them and what makes it up. An older save has the finds too, since they follow from the seed: they show the next time a fleet passes, except in a cell where a work already stands. Relighting a dead beacon waits for `docs/42 §4.3`.

- **Finding sites:** a site is found when a fleet's route passes within its sensor radius in cells, or by a `DeepSurvey` order: a science ship holds a cell for 20 days (a fleet with only an Explorer, 40) and reveals every site within 3 cells. A found site is looted or claimed by a fleet entering its cell.
- **Deep outposts:** `BuildOutpost` loads the bill (120 alloys, 10 components) at the own starbase market where the construction ship stands when ordered. The ship flies to the found field and builds for 90 days. The hold fills at 6 per deposit unit per 30 days, up to 500, and a freighter standing at the outpost loads what fits and unloads where it docks. A Pharos in reach ships the hold itself. Nothing teleports (`07 D39`). A research field reports to the ledger like a research station.
- **Ruins:** megastructure ruins sit at 6% of systems, 80% of them in cells of depth 6 or more; deep ruins are claimed by beating automata (`07 D78`, `D79`; see [megastructures.md](Design-Megastructures)).

### The map layer

The hyperspace layer is one texel per cell (clouds violet, storms amber, the deep darker), uploaded when the month or a corridor changes. Routes are drawn as lines from where each fleet is, trade flows along their legs' cells, the piracy haze per region (a soft red cloud in the galaxy's gas, under every route and mark; 2026-12-25); the system panel shows its cell's drag, storm and beacon road (`07 D46`). Every finished beacon road is an ice-blue line from star to star, whoever built it: yours bright, another empire's dim and only where you know both its systems, your own faded ones broken (the owner, 2026-12-22). The chosen starbase's roads also carry their state, dashed while building. G4 blends the storms toward next month in the shader. The flight view draws hyperspace in 3D over the same 2D grid, as a place of its own (`docs/42`), with a 2D setting; it is described in [flight-view.md](Design-Flight-view).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Star types | Twenty-one real classes from sourced figures, a curated mix with a Realistic setting, planets placed by flux in five bands, companions in place of the binary class, moderate star hazards, Sol's real neighbours on a Sol start; designed in `docs/29`; ST0 to ST3 built with the galactic centre on 2026-12-09 and ST5 on 2026-12-14, first-survey insight at 10 hundredths (the trade test's components bound) | 2026-12-05 | `docs/29 §8a`, the owner |
| No hyperlanes | A dangerous hyperspace crossed from any system to any other, as in Starsector; replaces the hyperlanes | 2026-11-12 | `07 D43` |
| Simulation model | A coarse grid with monthly weather; routes planned at departure with arrival and hazards computed then (live storms with free flight rejected) | 2026-11-12 | `07 D43` |
| Who a corridor helps | Safe for everyone near it, faster only for its owner, allies and those with open borders | 2026-12-22 | `docs/42 §4.1` |
| Strategic structure | Built beacon corridors bent by shifting currents; higher techs counter with stable corridors, warp or wormholes | 2026-11-12 | `07 D43` |
| Late travel | All three tiers plus buildable Hyperspace Locks as a fourth tier | 2026-11-12 | `07 D43` |
| Deep space | Danger rising with depth; three deep factions; caches, stashes and rich fields with deep outposts; built in M8c. The Crossing's guardians joined later | 2026-11-12 | `07 D45` |
| Grid size | Cells of `d_min / 2` with a 12-cell margin (69 × 69 at Medium); replaces D43's "about 128 × 128 cells" | 2026-11-13 | `07 D46` |
| Piracy regions | 6 × 6 cells; replaces D43's 16 × 16 | 2026-11-13 | `07 D46` |
| Long routes | Cells after the next month take the next month's weather; replaces D43's exact forecast | 2026-11-13 | `07 D46` |
| Trade fields | Each hub recomputed on its own day of the month; replaces D43's one hub a day | 2026-11-13 | `07 D46` |
| Freight | `amount × (days + 2 × 2.5) × 0.05`, half on corridor share; replaces D43's `amount × routeDays × 0.05` | 2026-11-13 | `07 D46` |
| Storms slow | A storm adds its strength to the drag | 2026-11-13 | `07 D46` |
| Clouds after empires | Clouds rolled after placement and moved off homes | 2026-11-13 | `07 D46` |
| Natural wormholes | Removed; Hyperspace Locks are the wormholes | 2026-11-13 | `07 D46` |
| Allied Hyperspace Locks | Read as open borders, since alliances were 1.0 at the time | 2026-11-14 | `07 D114` |
| Allies and Locks | Allies share them, without the open-borders treaty | 2026-12-22 | `07 D327` |
| Hyperspace Anchor | Holds every corridor in its radius, not only its owner's | 2026-11-14 | `07 D78`, `DESIGN.md` |
| Hyperspace Lock trade | A route shortcut for an empire's own hub pairs, as the Mass Driver's | 2026-11-23 | `07 D283` |
| Galaxy shape for Sol starts | "Milky Way shape": a bar, two major and three minor arms with the Orion Spur, Sol fixed about 0.55 of the radius out; sharper arms for every spiral (option B, the chosen shape with Sol between two arms, not taken) | 2026-11-30 | `07 D305` |
| How the Milky Way is drawn | "Published numbers": the arm and bar fits from the measurements, not traced from a picture | 2026-11-30 | `07 D305` |
| Elliptical's falloff | Mask-scaled spacing, dense at the core | 2026-11-30 (open item); built 2026-12-01 | DESIGN open questions, `00-status` |

## Not yet built or still open

- The `07 D46` call set (M8c's calls beyond the spec) is listed in `DESIGN.md` as still open for the owner's review.
- The `01` passages that M8c converted from hops by ratio (5 route days per old hop, 2 cells per jump; listed at the end of `07 D46`) await the owner's eye.
- `05 M8c`'s bench box is unticked. The full tick was 15–17% over M8b's; that line was replaced when P1 re-baselined the budget (`docs/08 §1`), and P1's route plan read 214–225 µs at calibration 1.2, inside 200 µs × calibration.
- AI Hyperspace Locks: nothing in the AI's works planner (`ai::works`) rules the Lock out, and nothing prefers it. It comes only as "a kind it holds none of", after the works that answer a need. How often one is built has no recorded count.
- **3D hyperspace** (track HS): HS1 merged 2026-12-04, HS2 and HS3 on 2026-12-08. The plan's HS4 and HS5 have no merge on record.
- **Hyperspace as its own place** (the owner, 2026-12-22): beacons that make it safe, streams, AI empires that build and follow roads. Designed in `docs/42`; the rules are settled; the numbers and the balance are not. AI empires build and mend beacon roads since 2026-12-23 (`docs/42 §4.1`); streams, sight and the other rules are not built. Its clouds are a moving volume (track AN), which changes no rule of the grid above.
- The looks of the new star classes, ST4 (`docs/29 §5`), and Sagittarius A*'s look and map mark, GC3 (`docs/30`), are not built.

## Discrepancies noted


## Sources

- 01 §2 Galaxy generation
- 01 §2.1 Hyperspace
- 01 §10.2 Movement and logistics
- 07 Decisions: D39, D43, D45, D46, D78, D79, D85, D114, D278, D279, D280, D283, D290, D292, D299, D305, D306, D310, D322
- 29 Star types and 30 The galactic centre
- 05 Milestones: M8c, S1, M19
- 00 Status (M8c verification; M19a merge, 2026-11-23; D305 merge, 2026-11-30; Elliptical falloff merge, 2026-12-01)
- Research: game feel and UI (2026-11-29) §7 (track U's findings on the spiral shapes)
- Daily summaries, 2026-11-30 and 2026-12-01
- 13 Ships, fleets, megastructures (Hyperspace Anchor, Beacon Spire)
- DESIGN.md (pillars "Galaxy and hyperspace" and "Deep space"; open questions)

## Related pages

- [Overview](Overview)
- [starts-and-exploration.md](Design-Starts-and-exploration)
- [flight-view.md](Design-Flight-view)
- [trade-and-logistics.md](Design-Trade-and-logistics)
- [starbases.md](Design-Starbases)
- [ships-and-fleets.md](Design-Ships-and-fleets)
- [combat.md](Design-Combat)
- [megastructures.md](Design-Megastructures)
- [diplomacy-and-war.md](Design-Diplomacy-and-war)
- [progression.md](Design-Progression)
- [events-and-crises.md](Design-Events-and-crises)
- [architecture-and-performance.md](Design-Architecture-and-performance)
- [presentation-and-ui.md](Design-Presentation-and-ui)


---

# Starts and exploration

**Status:** built, as of 2026-12-21. The standard origin and exploration in M3–M8c, the Sol start in M9, first contact, archaeology and the precursor chain in M11, shared sensor cover for allies in M18a; Sol's fixed place in a Milky Way galaxy (`07 D305`, merged 2026-11-30); persona origins (M15d) and the new-game Origin picker (merged 2026-12-01); Lore and Sandbox galaxies with five core peoples (SP1a, `07 D285`, merged 2026-12-04; named 2026-12-21) and the species creator (SP1b, 2026-12-05); archaeology's eight digs and the codex (PR6a and PR6b, 2026-12-07 and 2026-12-09). Eight empire origins and the persona's life path are in the simulation (OR1, OR4 and OR5, merged 2026-12-21); New Game and the character creator have had their screens since OR3 (merged 2026-12-22).

Every empire begins as a fledgling near-space civilisation with no faster-than-light travel: a homeworld, three small off-world colonies and four resource stations in one home system. The home system is the first map, and interstellar flight is earned by exploiting it and researching Hyperspace Drive, which leads to the First Jump. New Game opens on a realistic Sol system; a made-up home system, the standard start, is one click away. After the First Jump, science ships explore outward: systems move from unknown to sensed to surveyed, surveys roll anomalies, and sensors set what each empire can see.

## How it works

Costs and days on this page are the 300-year base. Another game length multiplies building, survey, dig and project days, the bills for them, and the research and unity a find gives, by its pace: × 1.5 at Normal (`07 D322`; see [Time and modes](Design-Time-and-modes)).

### The home system template

Every generated homeworld system follows one template with randomised sizes, names and surface seeds, orbits 1–7 from the star (`01 §2` step 6):

| Orbit | Body | Size | Deposits and features |
|---|---|---|---|
| 1 | hot barren world | 6–8 | energy 3 |
| 2 | **homeworld**, with a barren moon | 16 (moon 5) | the moon's 7 hexes hold at least one `ore_deposit` and two hills |
| 3 | cold rocky world, base habitability 30 until terraformed | 10 | the centre ring holds a `crystal_field` and an `ore_deposit`, one hazard outside ring 0 |
| 4 | asteroid belt | — | ore 4, rare ore 2 |
| 5 | gas giant with two ice moons (sizes 4 and 6) | — | gas 4; one moon gas 2, one moon research 2 |
| 6 | ice giant | — | gas 3, research 1 |
| 7 | outer ice body | 6 | research 2 |

Moons carry a `parent` body and share its orbit. Beyond the home system, each empire gets two habitable planets of its climate group within 8 cells.

### The standard starting state

| Item | Value |
|---|---|
| Homeworld (orbit 2) | size 16, habitability 100 for the founding species; surface rings 0–2 (19 hexes) surveyed; ring 1 forced to contain 2 fertile basins, 2 hills, 1 geothermal, 1 gas vent. Districts: 2 city, 3 agriculture, 2 mining, 1 generator, 1 industrial (housing 24), placed by the template with zero adjacency and every district served. Buildings: Capital I, Research Lab, Foundry, Factory, Metal Refinery. Jobs 30: 4 clerks, 6 farmers, 4 miners, 2 technicians (workers); 4 artisans, 2 metallurgists, 2 metal refiners, 2 researchers, 2 bureaucrats (specialists); 2 administrators (rulers). Designation Capital |
| Highport (orbital habitat at the homeworld) | habitability 70; Habitat Core (housing 10, Quality of Life 4); 1 city district (housing 5); Spaceport. Jobs 4: 2 clerks, 2 merchants |
| Moon base | domed colony, habitability 30; Dome Core (housing 6, Quality of Life 4); 1 mining district (housing 2); all 7 hexes surveyed. Jobs 2: 2 miners |
| Cold rocky colony (orbit 3) | domed colony, habitability 30; Dome Core; 1 mining district, 1 rare-ore mining district (housing 3); centre ring surveyed. Jobs 3: 2 miners, 1 rare-ore miner |
| Pops | 39: 23 worker, 14 specialist, 2 ruler; one cohort per stratum per colony; skill 0.5 |
| Stations | asteroid belt ore (4/mo) and rare ore (2/mo), gas giant gas (4/mo), ice giant gas (3/mo); all deliver to the home Station's market, which offers them on to the homeworld by in-system shipment (1 day) |
| Starbase | a size-2 Station at the homeworld's star, a small colony with its own market and no crew at start |
| Ships | 1 science, 1 construction, 2 corvettes (auto-design); fuel tanks full; no hyperspace travel until the First Jump |
| Leaders | Ruler level 2; Scientist level 1 assigned to the science ship (both hired traitless from data, `07 D85`) |
| Techs | all 7 tier-0 techs known; Hyperspace Drive is a tier-1 physics tech |
| Ledger | 500 credits, 100 influence, 0 unity, 0 research; energy backing at Standard |
| Market stock | homeworld: 300 food, 400 ore, 100 gas, 150 alloys, 100 goods, 30 luxuries, 20 components, 50 refined fuel, 40 rare metals, 20 rare ore, 100 energy. Each off-world colony: 5 food, 10 goods, 20 ore (deliberately thin, so the in-system supply line starts on day 1) |
| Visibility | homeworld, moon, cold rocky world, asteroid belt, gas giant and ice giant surveyed; the hot barren world, the gas giant's moons and the outer ice body unsurveyed (the science ship's first job); systems within 4 cells (2 jumps) sensed by telescope, none surveyed |

All output multipliers start at 1.0: every cohort at happiness 50 and skill 0.5, every colony at stability 50, every market at base prices, policies at Taxation Standard, Commerce Credits, Education Standard and immigration Selective.

### The opening balance

Per 30 days, applied daily at 1/30 and asserted by the headless runner over the first 30 ticks.

| Check | Value |
|---|---|
| Housing | homeworld 44 for 30 pops; Highport 15 for 4; moon 8 for 2; rocky 9 for 3 |
| Jobs | 39 = pops, by stratum on every colony |
| Food | 6 farmers × 7 = 42; eaten 41 → **+1** on day 1, **+3** by day 30 |
| Goods | **+6.75** (early export surplus) |
| Ore | 8 miners × 5 and the station's 4 = 44 produced, 20.8 used → **+23.2** (`07 D101`) |
| Gas | **+7**, no consumer at the start |
| Rare metals | **+2.6** (40 in stock) |
| Energy | **+30.9**, half backed at the treasury |
| Alloys, luxuries | +6; −1 |
| Refined fuel | about 14 months of stock |
| Credits | **+8.2** (+9.45 running from the first month) |
| Freight | capacity 295; in-system shipments spend about 4 |
| Stability targets | homeworld 66.5, Highport 68, moon 58, rocky 58; a default game's Democratic government adds 5 to each |
| Research | **21 a month**, one pool (`07 D314`); the start's shares put half of it on the first slot, so Hyperspace Drive (about 163 points) lands at about 16 months on this income alone; at an even sixth about 46 months |

**The sanity line** asserted over the first 30 ticks: housing ≥ pops + 4 on every colony; jobs = pops on every colony; empire food balance ≥ +1 on day 1 and ≥ +3 at day 30; goods and ore balance ≥ 0; energy balance ≥ +20; refined fuel ≥ 4 months of demand at day 30; credits ≥ +3, the first issuance included; stability ≥ 45 on every colony at day 30; births − deaths > 0 everywhere; no pop migrates except into the home Station's two crew jobs; vitality stays 1.0 and private wealth is 11.9 ± 0.3 at day 30 (the homeworld's 7.3); luxury stock ≥ 24 months of demand; every off-world market receives a food shipment by day 5 and no market's food satisfaction drops below 1; the homeworld receives ore from both domes by day 3.

See [economy-and-resources.md](Design-Economy-and-resources) and [colonies-and-surfaces.md](Design-Colonies-and-surfaces) for the rules behind these lines.

### The Sol start

A new-game option, `GameSettings.start = sol` (`07 D41`). **New Game opens on it** (the owner, 2026-12-25, 19:45 ET: "Yes, Sol first"), with Humanity, and *Standard* is one click away. On that page Sol goes with Humanity: another people, a new one or a persona of another people turns the start to Standard, and each start keeps its own empire while the player clicks between the two. `GameSettings::default()`, which the fixed games, the judges and the tools play, stays the standard start. Sol is also Humanity's home in every Lore galaxy, so an AI Humanity starts there when the player leads another people (`people::seats`); every other AI empire keeps a generated home system. On the New Game screen the choice, "Standard" or "Sol (Human)", sits under Start.

**Sol's place in the galaxy** (`07 D305`, the owner's call "Milky Way shape", 2026-11-30; built on track M, merged 2026-11-30). Every Sol start uses a Milky Way galaxy (`Shape::MilkyWay`, which the creator's shape list does not offer), built from published measurements. Sol is fixed about 0.55 of the radius out, below the centre, in the Local arm (the Orion Spur). The home-eligible system nearest that point is moved onto it, and galaxy generation's farthest-first placement takes it as the fixed first pick, so the AI homes are placed after it (`galaxy::sol_point`). Sol is a lone G star; its 18 real neighbours stand round it, and Sagittarius A* at the galaxy's centre (`docs/29 §8a`, `docs/30`). Sol's bodies are the table below. The galaxy shapes are on [Galaxy and hyperspace](Design-Galaxy-and-hyperspace#the-galaxys-shape-and-sols-place).

Body names are fixed (the system shows "Sol"), and the named major bodies are drawn with fixed NASA/USGS public-domain textures (`07 D41`, built in G3). The founding species on the New Game page is Humanity (continental home, Charismatic); the simulation itself would seat any people on Earth.

| Body | Orbit | Class, size | Deposits | At start |
|---|---|---|---|---|
| Mercury | 1 | molten, 6 | ore 5, energy 4 | — |
| Venus | 2 | toxic, 14 | gas 4 | — |
| Earth | 3 | continental, 16 | — | homeworld, as the standard origin's |
| Luna (Earth) | 3 | barren moon, 6 | ore 3 | moon base |
| Mars | 4 | arid cold rocky, 9 (habitability below 40, so a dome) | ore 4, rare ore 2 | the domed colony in place of the cold rocky colony |
| Phobos, Deimos (Mars) | 4 | barren moons, 4 each | ore 2; — | — |
| The Belt (Ceres) | 5 | asteroid belt | ore 6, rare ore 3 | ore and rare-ore stations |
| Jupiter | 6 | gas giant, 30 | gas 6, research 3 | gas station |
| Io, Europa, Ganymede, Callisto | 6 | molten 6; frozen 6; frozen 8; frozen 7 | energy 3; research 4; ore 3; ore 2 | — |
| Saturn | 7 | gas giant, 28 | gas 5 | gas station |
| Titan (Saturn) | 7 | toxic moon, 8 | gas 4 | — |
| Mimas, Enceladus, Tethys, Dione, Rhea, Iapetus (Saturn) | 7 | frozen 4; 4; 5; 5; 5; 5 | —; research 3; —; —; —; — | — |
| Uranus | 8 | ice giant, 25 | gas 3 | — |
| Miranda, Ariel, Umbriel, Titania, Oberon (Uranus) | 8 | frozen 4; 5; 5; 5; 5 | — | — |
| Neptune, Triton, Proteus | 9 | ice giant, 25; frozen moon, 5; barren moon, 4 | gas 3; ore 2; — | — |

**The Sol opening** (M9, `07 D56`). The colonies, jobs, stock, ledger, ships, starbase, leaders and techs are the standard origin's, placed in Sol: Earth with the homeworld layout and Highport and the size-2 Station, the moon base on Luna, and the domed colony on Mars with the cold-rocky districts and forced hexes. The four stations sit on Sol's richer deposits: the Belt's ore 6 and rare ore 3, Jupiter's gas 6 and Saturn's gas 5. Everything starts surveyed but four bodies, which are left for the science ship: Mercury, Venus, Titan and Triton. The small moons are charted from the start, or a science ship would spend its first months on them: with twelve of them left to survey, a computer Humanity was about a seventh behind in colonies and people by year 40. Fourteen of Sol's twenty-one moons came on 2026-12-23 (the owner: "Full bodies"); a game saved before keeps its seven. Neptune sits at orbit 9, one past the system edge (orbit 8). The panels give each planet's measured distance and the starlight it gets there (`docs/29`); the map draws the orbits evenly spaced, and travel goes by the orbit's number.

| Check | Value (per 30 days) |
|---|---|
| Housing | as standard: Earth 44 for 30 pops, Highport 15 for 4, Luna 8 for 2, Mars 9 for 3 |
| Food, goods | as standard: **+1** (+3.1 at day 30), **+6.75** |
| Ore | Earth 20 + Luna 10 + Mars 10 + Belt station 6 = 46; used 20.8 → **+25.2** |
| Gas | Jupiter 6 + Saturn 5 → **+11** |
| Rare ore, rare metals | 4 rare ore; the Metal Refinery uses 3 → rare metals **+2.6**, rare ore +1 |
| Energy, refined fuel, alloys, luxuries, credits, stability, freight | as standard (freight: in-system shipments about 36 units, spending about 4) |
| Research | as standard, 21 a month in one pool; when M9 measured it, the player's headless First Jump median was +11% on the standard origin's (seeds 1–6: 798.5 against 717.5 ticks) |
| Unworked deposits | Mercury ore 5 and energy 4; Venus gas 4; Luna ore 3; Mars ore 4 and rare ore 2; Jupiter research 3; Io energy 3; Europa research 4; Ganymede ore 3; Callisto ore 2; Titan gas 4; Uranus gas 3; Neptune gas 3; Triton ore 2; and on the small moons, Phobos ore 2 and Enceladus research 3 |

The fourteen small moons are poor worlds. Only two hold a deposit, Enceladus and Phobos (the spec session, 2026-12-24). The first draft gave nine of them one, and a computer Humanity, whose construction ship builds on every deposit in reach, had a fifth fewer colonies at year 10. With two it has 8.5% fewer then (over 96 games, 95% range 15 to 2%), and as many as before from year 20. More can come back once computer empires weigh a poor station against the next colony. Those empires see the moons among their sites, but rate them below Mercury and far below the good worlds of other systems, so in 96 games of 60 years none settled one; a player may.

The standard sanity line holds on the Sol start unchanged (`economy::sol_opening_passes_the_sanity_line`), and M9 measured the First Jump inside the required ±20% of the standard origin.

### Origins and galaxy modes

The owner split origins in two on 2026-12-21 (`docs/34`): an empire has an origin of its own, and a persona has a life path set in the character creator. Both are in the simulation, and New Game picks them (OR3, `docs/34 §7.5`).

**Empire origins** (OR4 and OR5, merged 2026-12-21). `exploration.json` holds eight, their names and texts placeholders: A Common Beginning (the standard start above), The Harbour State, The Quiet Fleet, First to Hear, The Old Leases, The Long Truce, The Red Sun and The Cooling World. An origin can change the home system, the colonies, the stock, the ships, the neighbours and first contact. New Game's *Your Empire* card picks the player's. With *AI Origins* on (New Game's default), each AI empire draws one of the three marked `ai`: A Common Beginning, The Harbour State or First to Hear. An empire that heard its neighbours sends its explorers to their homes first (OR6).

**The persona's life path** (OR1, merged 2026-12-21): birth, upbringing, career and turning point, 26 choices in all. The birth says what kind of place home is, and the game draws one among the good ones (OR6): a better score is more likely, but not certain. The Port means an empire's largest port outside its capital's system, and Ship-Born fits any port, wherever the ship last docked. They bring 32 events of their own over the first four years (OR2, [Events and crises](Design-Events-and-crises)).

**The twelve backgrounds** (M15d, `07 D301` call 4, merged 2026-12-01) were New Game's Origin until OR3 and stay for the saves that use them. Each has credits, gear, skill ranks, permanent modifiers and a two-event story chain; all are placeholders. The life path took their place. See [Factions and characters](Design-Factions-and-characters).

**Lore and Sandbox galaxies** (`07 D285`, SP1a, merged 2026-12-04). A Lore galaxy, the default, seats the five core peoples and Humanity, with Humanity at Sol. A Sandbox galaxy has none of the five. It has humans when the player plays them, or when New Game's Human Empire is ticked (off by default): one of the AI empires is then human, on a generated world (`07 D328`). See [Civilisations and species](Design-Civilisations-and-species).

### Dawn: the pre-FTL era

- **No hyperspace travel at start.** Fleets move between the bodies of a system but cannot enter hyperspace until the empire knows **Hyperspace Drive** and has completed the **First Jump** special project. The project takes 60 days; it starts as soon as the tech is known and a science ship is at the system edge, by standing order or by an explicit `FleetResearch` command. Hyperspace is refused empire-wide until it completes. The flight view is greyed out with a reason before FTL (M-QA2, 2026-11-20).
- **Hyperspace Drive's place in research.** Since the tech tree rework (`07 D278`, built as T1 on 2026-11-23), there is no research draw: Hyperspace Drive is every new empire's first research goal, and it carries an explicit cost of 150 so that the First Jump stays at about two years. Measured at 300 years, the median AI jumps at about day 380 (`07 D314`) and the player's empire on its governors at about day 320 (`docs/34 §7.3`).
- **In-system movement.** Within a system a fleet is at a body, at the starbase or at the edge; moving between two of these takes `1 + |orbit_a − orbit_b|` days (the edge is orbit 8; moons share their parent's orbit; the starbase sits at the homeworld's orbit) and uses no fuel.
- **Telescopes.** Systems within 4 cells are sensed from day 1 (star class, large bodies), so the player sees the neighbouring systems before they can reach them.
- **Three kinds of colony:**

  | Kind | Where | Rules |
  |---|---|---|
  | Surface colony | a habitable world | the homeworld; later the two guaranteed habitable planets nearby |
  | Domed colony | any body whose base habitability for the species is below 40 | habitability fixed at 30, plus genes; founded by a colony ship with a free Dome Core (housing 6, Quality of Life 4, +1 building slot); no agriculture districts; consumption +40% |
  | Orbital habitat | around any body in an owned system, built by a construction ship (`BuildHabitat`) | 300 alloys + 50 components from the system's markets, 180 days; its own body row (kind `habitat`), size 4 with 7 deck hexes; habitability 70 for every species; free Habitat Core (housing 10, Quality of Life 4, +1 slot); city, industrial and gas districts only (city cap 2, industrial 1); opens with 1 worker pop moved from an own colony in the system |

- **In-system logistics.** Every colony is its own market. Shipments between markets of the same system take 1 day, spend 2.5 days of freight (`amount × 0.125`), cross no piracy region and are never blockaded from outside.
- **What the era asks:** survey the remaining bodies, put a station on every deposit, found domes and habitats where the deposits are, build the home system's internal economy (food and goods outward; ore, gas and rare ore inward), and research Hyperspace Drive. AI empires follow the same path: the Expansion advisor targets in-system bodies first, and an AI keeps the start's research shares (half the pool on the Hyperspace Drive's slot) until its First Jump, then shares evenly (`07 D55`, `D314`).

### Visibility and fog

Each empire holds a visibility state per system:

| State | Meaning |
|---|---|
| unknown | nothing known |
| sensed | within sensor range of an owned starbase or fleet (or a telescope); shows the star and fleet blips |
| surveyed | all bodies, deposits and anomalies known |

An unsurveyed world shows its type and nothing else; deposits, anomalies and features need the survey (the owner, 2026-12-03; `01 §4`).

Fog never reveals fleets outside sensor range. There are no levels of intel on foreign empires; agents act through intrigue's operations (FC4, `07 D219`). A dirty empire recomputes its whole cover from its sources on the ticks a source moved, arrived or was built, with no per-tick work otherwise (`07 D23`).

**Sensor ranges** are radii in cells from the source's cell, written in content in jumps of 2 cells each; the maximum over sources applies (`07 D46`):

| Source | Range (jumps) |
|---|---|
| A fleet | its best ship's: most hulls 1; a cruiser, battleship, science ship or Explorer 2 |
| An Explorer in the fleet | +1 |
| Starbase | by size, 1–5 |
| Sensor Suite; Pathwright Array | +1; +2 |
| Source in a nebula | −2, minimum 0 (own system only) |

No tech widens these ranges. The techs with a sensor bonus lengthen how far every fleet of the empire sees in hyperspace, a cell each, for finding deep sites and sighting groups. Routes also find deep sites within their sensor radius (see [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)). The nebula's old "fleets hidden unless adjacent" rule was dropped with the lanes (`07 D46`).

**Shared cover** (M18a, `07 D279`, merged 2026-11-23): allies share sensor cover, each seeing what the other's starbases and fleets sense. It is read through an unsaved alliance mask rather than rescanned from the allies' sources, and each empire's own recompute raises the systems it covers to sensed for its allies.

**What a fleet needs to show:** it is the player's own, or it stands in a system the player's or an ally's sensors cover now (`fog::fleet_visible`). The galaxy map, the flight view, the turn replay, a system's own view and real space all ask this one rule. The last two have done so since 0.3.4; before that they drew every fleet in the system.

### Survey and anomalies

- **Survey time** per body: `days = 8 + 0.4 × size` (gas and ice giants 12, asteroid belts 6), divided by the empire's survey speed, which techs raise. The scientist's skill doesn't shorten it.
- **Anomaly chance** per surveyed body: `p = 0.18`, which techs can raise. Anomaly level 1–10, weighted toward low early.
- **Research project:** `days = 20 × level / (1 + 0.1 × skill)`. Completion fires a weighted event from that anomaly's pool (small resource, deposit reveal, tech boost, chain start, special project). There is no failure outcome; bad outcomes are rare and event-driven.
- A ship that finds an anomaly while auto-exploring researches it at once and then resumes exploring (`07 D23`).

**Auto-explore** (standing order, on by default when idle): the First Jump when the drive is known, then the nearest open anomaly project, then the rest of the current system, then the nearest sensed system that isn't surveyed, by map distance. It skips systems with a pirate pocket, the Recusants' sealed system and any system another own science ship is bound for. It skips systems behind closed borders, as the player's own order does, and a ship left with nowhere to go sets off when an open-borders treaty or an alliance opens them. It doesn't weigh hostile fleets, and neither does the player's order. A computer empire's science ship may collect a find near home before the next system (2026-12-23; [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)); the player's never does so by itself. A path may cross systems the empire has not sensed. Auto-explore is one of the three automation defaults on the settings screen (`07 D145`; see [time-and-modes.md](Design-Time-and-modes)).

**Deep survey:** a science ship holding a hyperspace cell for 20 days reveals every deep site within 3 cells.

### Stations and claims

- **Stations** (construction ship, on a surveyed deposit in an owned system): 60 alloys drawn from the system's markets by the local rule, 60 days, upkeep 1 credit/mo. A station yields `amount` units per 30 days of its deposit kind, delivered daily to its system's starbase market, from which in-system shipments carry it to the colonies. Nothing is delivered to another system except by trade (`07 D39`). Energy deposits yield 2 energy per unit; research deposits yield 1 research point per unit into the empire's one pool (`07 D314`). Some stars raise a station's energy or research (`docs/29`).
- **Claims:** a system is claimed by founding a starbase there, from a colony in the system or directly by a colony ship. Construction ships do not claim. See [starbases.md](Design-Starbases).

### Archaeology, first contact and the precursor chain

| Feature | Rule | Detail |
|---|---|---|
| Archaeology sites | 3 chapters at difficulty 4; each takes `30 × difficulty / (1 + 0.15 × skill)` days, then rolls `d10 + skill ≥ difficulty`; failure costs another attempt; each chapter ends in an event with a choice, and the last pays research with progress on a tech, or unity, credits or stock for the other choice | a skill-3 scientist digs 3 × 83 = 249 days, the roll always passing (`07 D86`); eight digs, drawn by the body's class, and four smaller ruins (`narrative.json`) |
| First contact | sensing an unknown empire's ship or starbase starts a 60-day contact project per empire pair; completion opens comms, with an event whose choices are open, cautious or hostile | 60 real days at every game length; starts in the sensor recovery pass; comms open both ways as a ledger bit (`07 D85`) |
| Precursor chain | 6 clues from survey and anomaly outcomes, each a special project; the sixth reveals the precursor home system, whose event pays 200 unity, +10% physics research and progress on a tech | clues from the six precursor sites and every opened deep cache; the home is the lowest-id precursor site's system (`07 D85`) |

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Home system as the first map | Empires start pre-FTL with a homeworld, three off-world colonies and four stations; exploiting the home system precedes interstellar flight | 2026-11-01 | `07 D20`, `01 §4.1` |
| Sensor recomputation | A dirty empire recomputes its cover on the ticks a source changes | 2026-11-02 | `07 D23` |
| Sol start offered | A new-game option for the player; standard origin stays; AI keeps generated homes | 2026-11-11 | `07 D41` |
| Sol's numbers | Realistic Sol, rebalanced with its own opening table and the same sanity line (the recommended mapping onto the standard template was not chosen) | 2026-11-11 | `07 D41` |
| Sol textures | NASA/USGS public-domain imagery, 512 × 256 WebP for the named major bodies | 2026-11-11 | `07 D41` |
| Sol rebalance | Same colonies, richer stations; Mars `arid` size 9; Neptune at orbit 9; four bodies left unsurveyed; First Jump +11% accepted | 2026-11-13 | `07 D56` |
| Ranges in cells | Sensor and supply radii in cells at 2 cells per jump; nebula adjacency rule dropped | 2026-11-13 | `07 D46` |
| AI opening | AI research half on the Hyperspace Drive's slot until the First Jump (the start's shares, `07 D314`; a Focused split before it), Hyperspace Drive weighted | 2026-11-13 | `07 D55` |
| M11 exploration content | Contact in the sensor recovery pass; archaeology at 3 chapters, difficulty 4; precursor clues from sites and deep caches | 2026-11-14 | `07 D85`, `D86` |
| Hyperspace Drive in research | No draw; Hyperspace Drive is every new empire's first goal, cost 150, First Jump at about two years; replaces the fixed slot among the first three options | 2026-11-21 | `07 D278` |
| Allied sensors | Allies share sensor cover through an unsaved mask (the owner's fix A) | 2026-11-22 | `07 D279` |
| Lore and Sandbox galaxies | Two modes at new game; humanity a core people, at Sol in a Lore galaxy | 2026-11-23 | `07 D285` |
| Persona origins | About 12, each a start template, a story event chain and a modifier | 2026-11-29 | `07 D301` call 4 |
| Origins redesigned | Persona origins become a life path in the character creator; empires get origins of their own; birthrights leave new games | 2026-12-21 | `docs/34`, DESIGN change log |
| Sol's place | Every Sol start is a Milky Way from published measurements, Sol fixed about 0.55 of the radius out in the Orion Spur (option B, keeping the chosen shape with Sol between two arms, not taken) | 2026-11-30 | `07 D305` |

## Not yet built or still open

- The names and texts of the eight origins (`docs/34`).
- The five core peoples have the owner's names since 2026-12-21; their histories wait for her, and the world names chosen with them wait for a field (`07 D285`, `docs/21 §11`).
- Discovery beyond the digs (`docs/17`, `07 D230`): relics as items or planet bonuses, and exploration on the ground by teams or the persona ([Ground exploration](Design-Ground-exploration)). Anomalies are still rolled at survey time.
- The texts of the core peoples' home sites and story threads, for which SP1c built the places (`07 D285`).
- The shared-sensors federation law is part of M18d (`07 D279`), not yet built.
- Free-text empire and species names are a hook; names come from each species' list (`07 D97`).

## Discrepancies noted

None.

## Sources

- 01 §2 Galaxy generation (step 6, home systems)
- 01 §3 Empires and species
- 01 §3.1 The Sol start
- 01 §4.1 Dawn
- 01 §4.2 Interstellar exploration
- 01 §10.2 Movement and logistics
- 07 Decisions: D20, D23, D39, D41, D46, D55, D56, D85, D86, D97, D145, D230, D278, D279, D285, D301, D305, D314, D322
- 34 Origins
- 05 Milestones: M3, M9, M11, T
- 00 Status (M-QA2, 2026-11-20; M18a merge, 2026-11-23; D305 merge, 2026-11-30; M15d and the D307 controls with the Origin picker, 2026-12-01)
- 23 The UI/UX pass §8 (the Origin picker)
- 14 Resource model (crystal to rare ore)
- DESIGN.md (pillar "Starts")

## Related pages

- [Overview](Overview)
- [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)
- [time-and-modes.md](Design-Time-and-modes)
- [colonies-and-surfaces.md](Design-Colonies-and-surfaces)
- [economy-and-resources.md](Design-Economy-and-resources)
- [starbases.md](Design-Starbases)
- [civilisations-and-species.md](Design-Civilisations-and-species)
- [progression.md](Design-Progression)
- [events-and-crises.md](Design-Events-and-crises)
- [diplomacy-and-war.md](Design-Diplomacy-and-war)
- [ai-and-victory.md](Design-Ai-and-victory)
- [flight-view.md](Design-Flight-view)


---

# Flight view

**Status:** built, as of 2026-12-22. F1 merged 2026-11-15 (save 23), with the persona hooks wired by M12a. The hyperspace view is in 3D (track HS): HS1 merged 2026-12-04, HS2 and HS3 2026-12-08; HS4 and HS5 are dropped for hyperspace as its own place (`docs/42`), whose scene merged 2026-12-22 and its moving clouds 2026-12-24, and is described here. The clouds have depth on Standard and High; Low and the browser draw painted layers. The view goes on into real space inside a system (track RS; `07 D296`, `docs/23 §4`): RS1 (save 68) and RS2 merged 2026-12-04, RS3a and RS3b 2026-12-07; RS4 is not built.

The flight view is a Starsector-style, fleet-centred mode of the galaxy map for interstellar travel, beside the top-down strategic map. The player's fleet sits at the centre of the hyperspace field (weather, currents, corridors, depth) and is steered by commands. Travel has two modes with their own truth: simulated travel, used whenever the view is closed and by every AI fleet, rolls incidents from the conditions of each cell; piloted travel, for the fleet the player flies in the view, rolls no dice and meets what is there: storms it flies into, hostile groups that chase it once sensed, and points of interest it chooses to visit.

## How it works

### Foundation: the route model

The flight view sits on M8c's hyperspace (see [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)). A route is planned once at departure by A* on the forecast grid, stored in the route arena with its entry ticks, fuel, storm damage, wear and readiness, and applied by settling on its events, never stepped. The view therefore presents and commands the route; it never moves the fleet itself. Nothing in the view changes simulation state: all input becomes `Command`s at tick boundaries.

### The view

A close, fleet-centred mode of the galaxy map, a screen like the battle screen (`07 D120`):

| Aspect | Rule |
|---|---|
| Window | the map's layout with far more room: the usual gap between two stars is 6 units, and the view is 18 units high, 4 to 30 on the wheel. Under 6 the camera follows low behind the fleet (HS2). The wheel past the widest is the map again |
| The medium | a volume of cloud in many colours that flows, curls and glows (`docs/42`), below the ships and in places above them, and moves on while the game is paused: storms stand up dark, with amber fire inside that lights the banks round it, and beacon roads are calm, ice-blue lanes with a light at each beacon and small ones between. It replaced HS1's volumes, which held the weather field (drag, storm and next month's storm blended across the month), currents as drifting arrows, corridors with strength and owner colour, depth bands darkening toward the abyss, nebulae; HS3 gave it a violet grade and a faint lattice of the hyperspace cells |
| Places | systems as openings, holes down through the clouds, with their star inside and lighting their walls, and their name over them, paler with distance (only those the player has found); found deep sites and outposts; signals |
| Subject fleet | its flagship's hull in 3D with up to 11 of its own ships behind it (in a bigger fleet one hull can stand for several, as the hover on the count in the card says), flying a smooth curve through its route with weight: they gather speed, bank, brake and answer an order at once (`docs/42 §3.4`); never drawn more than 1.2 units from the simulation's place. The route ahead with day ticks and the arrival day |
| Other fleets | those within sensor range, passing above each other where they meet head-on and side by side where they meet at an angle, with their routes when visible, and a marker on a scheduled intercept with a sensed hostile |
| Route marks | each day coloured by danger: whichever is higher of the storm and the encounter odds |
| Hazards | found sites and signals as gold diamonds; met hostile groups ringed in red, gliding through the day as fleets do, with a line to where they are heading |
| No spoilers | encounters are pre-rolled from the seed, so the view shows odds and never outcomes; a contact chasing the fleet is shown once it appears |

**The HUD** (as built, `05 F1`): fuel and days left, readiness, hull, the depth band, the storm, today's odds and the arrival. The incident figure counts the fleet's own bonuses since 2026-12-24, and its tooltip lists them. A piloted fleet rolls no incident dice; the tooltip then says what it would roll. The *Pause on incident* toggle lives in the HUD.

### Controls

Click to move, plus nudge keys (`07 D121`):

| Input | Command |
|---|---|
| Click a cell | `FleetMove { to: Place::Cell(c) }` |
| Click a system or starbase | `FleetMove` to that system |
| Right-click | a move to the fleet's current cell: the fleet halts in hyperspace |
| WASD or arrows | one command per key press: a move to the cell 4 cells ahead in that direction, from where the fleet is now |
| Hover | plots the route the planner would take, its days, the share of the tank it needs and what is aboard (a short fleet's plot flies at its slow speed, as the move does, since 2026-12-16), the strip of odds, the chance of meeting raiders or other hostile ships with the days and odds that make it up, and at a found site its name and guard, through `Query::Plot { fleet, cell }` on the query channel, answered by the simulation's own planner on the live world and never committed; asked once per hovered cell change |
| `R` | toggles the route stance between `direct` and `cautious` |
| Tab | cycles the player's fleets in hyperspace |
| Q / E, middle or Alt drag, Home | turn the camera, orbit it, reset it (HS1); WASD follows the camera's turn |
| C | the close follow camera, on or off (HS2) |
| *Steer This Fleet*, on the card | off, the view follows the fleet and gives it no orders, and its route rolls incidents again from tomorrow |
| Esc, or the wheel past the widest | returns to the map as it was, centred on the fleet |
| F (on the map) | flies the persona's fleet (`07 D137`) |

Held-key steering every tick was rejected because it is non-deterministic under frame timing and would re-plan a route every day.

### Time

There is one world and one clock (`07 D122`). A day lasts as long with the 3D view open as anywhere else (the owner, 2026-12-25: "One clock everywhere; distance gets compressed."; `docs/42 §3.2`), and fleets fly alike in hyperspace and inside a system (the owner, 2026-12-26: "Yes, like this"; `07 D353`). At the fastest speed the map takes over from the 3D view and follows the fleet, and a slower speed or a pause brings the view back, unless the player has moved the map. Incident popups pause the clock exactly as other event popups do.

### Simulated travel

Simulated travel covers every journey with the view closed, every AI fleet, and the player's fleets the player is not flying (`07 D123`).

- **Encounters:** M8c's intercepts and deep encounters, unchanged (`0.002 × (d − 2)²` a day, capped at 0.15, with deep-faction strength by depth).
- **Incidents are events.** Each hyperspace day of a route rolls an incident chance from the cell's conditions. On a hit, an event with the trigger `on_hyperspace` is drawn, by weight, among those whose conditions pass.
- **The odds:**

  `p = min(base × (1 + 2 × storm + 0.5 × (drag − 1) + 0.25 × max(d − 2, 0)) × (1 − 0.5 × corridor), cap)`

  with `base` 0.01 and `cap` 0.08, all of it data in `exploration.json` `hyperspace.incident`. A 20-day trip through charted calm runs about 18%; through a storm on the fringe, about 50%. An Explorer in the fleet takes the result to 0.7 (`scoutDeep`, SP1, 2026-12-21), beside its empire's bonuses and the persona's own share (below).
- **When it is rolled:** like encounters, a pure function of `(seed, cell, day)`, found when the route is planned. `hyper::next_event` schedules `EV_INCIDENT` on the heap, with no polling. Firing it does not change the route.
- **Who:** every empire's fleets under the same rules; the AI takes each event's default option. Pirates and deep factions roll none.

### Piloted travel

Piloted travel covers the fleet the player flies in the view. There are no incident dice; what happens comes from what is there, and flying well is how trouble is avoided (the owner's call, 2026-11-14).

- **Storms** hurt when flown into, through M8c's existing per-day storm damage (`0.5% × storm` of hull, armour first, halved by shields) and fuel `× (1 + storm)`. An Explorer takes the damage to 0.7, not the fuel (SP1).
- **Operational fuel burn** (`07 D299`, built as D290b, merged 2026-11-29). On top of upkeep, every fleet burns fuel on departure (0.25 × `fuelPerJump`), on an emergency jump (1 ×) and each battle day (0.05 ×); the hyperspace burn is Σ`fuelPerJump` / 5. The owner's call says the persona's fleet burns fuel the same way in the flight view and in real space. Burns are charged on the existing departure, jump and battle events, at tick boundaries in RTS and TB (`07 D290 §15`).
- **Hostile groups are placed in space** (`07 D123` option A, the spec session's reading of the owner's call):
  - **Placement:** pirates and deep factions as a pure function of `(seed, cell, month)`, with density by depth (`patrolOdds × (d − 2)` per cell and month, up to `patrolMax`) and strength by depth as for encounters. None stand in charted space, except raiders in wild space from year 5 (`wild.patrolOdds`, 0.13% a cell and month, about the 0.6% a day a fleet that is not piloted meets). A group of raiders doesn't appear to a fleet of more than three times its power.
  - **Sighting:** a piloted route's sight event (`EV_SIGHT`) falls on the first day its sensor range reaches a group. The groups in sight then materialise at their home cells and are recorded for the month (the ledgers' `pmonth`, `pcells` and `pfleets`); a defeated group stays gone until the next month's placement; those far out of sight are dropped.
  - **Noticing:** a group notices the fleet only if its route passes within `patrolSense` cells (3, less than most sensor ranges) at a cell the group can reach while the fleet is there. It moves there and waits; otherwise it gives up where it is.
  - **The meeting:** a group waiting on the route is a rival there, so M8c's intercept decides the meeting. Every re-plan of the piloted fleet re-plans the chase, so a player who sees a group ahead can route around it before it notices.
  - **As built:** groups wait at their home cell for the month rather than patrolling, and a group that cannot catch the fleet gives up and is dropped once out of sight rather than on a 10-day timer.
  - **Cost:** groups are materialised only on the piloted fleet's route events, re-plans and month changes, and only for cells within its sensor range. No per-tick work.
- **Points of interest (`signal` sites):** a site kind placed as a pure function of `(seed, cell)` off the systems' cells (`signalOdds`), found within sensor range as other sites are. Flying into one fires an `on_hyperspace` event drawn among those whose conditions pass in its cell (`07 D124`).

### What incidents and signals do

Effects come through the events engine (`07 D124`):

- the existing effects: ledger, stock into the owner's capital, flags, chained events, clues, leaders;
- one new effect, `fleet`, acting on the scope's fleet, with operations `fuel`, `hull` and `readiness` (each a ± share), `survey` (reveals the sites within `amount` cells) and `ambush` (halts the fleet and spawns the band's deep faction at its cell, opening a battle as an encounter does).

**Scope:** the owner, the cell's place (`SystemId(1024 + cell)`), and the fleet in `other`.

**Condition stats:** `hyper.depth`, `hyper.storm`, `hyper.drag`, `hyper.corridor`, `fleet.ships`, `fleet.fuel`, `persona.aboard`.

**No incident costs fuel.** A route's fuel is fixed when it is planned, so an incident that burned fuel mid-route would empty a tank whose planned speed did not change.

**The incidents** (`events/hyperspace.json`) are shared by both modes: the simulated table for un-piloted fleets, and the content of the signals a piloted fleet flies into. F1 shipped these eight; the later content passes (EV) added more, and the file now holds 38 events with their follow-ups.

| Incident | Where | Effect |
|---|---|---|
| Ion squall | in a storm | hull or readiness |
| Slipstream eddy | — | fuel back |
| Derelict signal | from the fringe outward | chart the area, strip the wreck and meet its guards, or hold course |
| Distress beacon | charted | answer for credits and unity, at some readiness |
| Sensor ghosts | deep | readiness |
| Drag shoal | clouds | hull |
| The void song | abyss | physics research at a cost in readiness, or shut it out |
| Beacon chatter | in a corridor | readiness back |

### Piloting, entering and leaving

- **The piloted state** (`07 D125`): the command `FleetPilot { fleet, on }`. Opening the view on a fleet pilots it; closing the view or switching fleets lets it go. One piloted fleet per empire is kept as the ledger column `piloted`, so piloting another fleet lets the first go.
  - The command applies before the day's timers; a piloted fleet's roll already scheduled for today lapses at its event.
  - A fleet let go rolls again from tomorrow, so a toggle never fires a day's roll twice; its next route event is found again and taken if it comes sooner.
  - Because the switch is a command, both modes stay deterministic and a run repeats exactly.
- **Entering** (as built): the fleet orders' *Flight view* button (also on a fleet in a system, to plot a course out, centred on its system's cell), a double-click on the player's fleet in hyperspace on the map, or F on the map for the persona's fleet; these take the helm. Since 2026-12-22 two ways only look: zooming in on a fleet of the player's in hyperspace past the map's closest step, and *View from Here* on a standing road in a starbase's Beacon Roads, which opens on its first beacon. The view is greyed out with a reason before the First Jump (M-QA2, 2026-11-20).
- **Subject:** the persona's fleet (its flagship's fleet) is the default subject since M12a; a double-click or the fleet list still flies any fleet of the player's (`07 D128`, `D137`).
- **Arrival:** the view stays open with the fleet at the system's edge and offers *Open system*.
- **Battle:** the battle screen opens over the view, and the view returns when it closes.
- **Destroyed:** the view closes with a notice.
- **Pauses:** a new incident popup (a simulated fleet's incident, or a signal flown into) pauses the RTS clock while *Pause on incident* is on, which is the default. Encounters and chases open a battle as other battles do (see [combat.md](Design-Combat)).

### Turn-based behaviour

In TB a turn plays the days the fleet in view spends in hyperspace, one second each, and resolves the rest at once; Space, Enter or *Skip* runs to the end (`docs/42 §3.2`). The view then shows the fleet where the turn left it and its route ahead (`07 D127`). Clicks and nudges are queued commands that apply on the next turn's first tick. Incidents and signals show in the turn report and take their choice on the next turn. A fleet piloted in TB stays piloted until the view closes, across turns. Identical orders give identical results under both clocks, because nothing in the view touches the simulation. See [time-and-modes.md](Design-Time-and-modes).

### Persona hooks

Three modifier keys, registered by M12a with their sources. The persona's own bonuses count only aboard its fleet; technologies' count for the empire's other fleets too, as the table says (`07 D128`, `D134`, `D137`):

| Key | Persona skill | Effect |
|---|---|---|
| `hyper.incident` | Navigation | the incident odds, −10%, −20% and −30% as each rank comes, on the persona's fleet; eleven technologies, Storm Pilots and the Psionic Singularity lower them for every fleet of the empire, by 26% all together (2026-12-24; `07 D334`, `01 §2.1`) |
| `hyper.sensor` | Survey | the cells of sensor radius for site finding, group sighting and the view's ring (`deep::sight_radius`); the sensor techs' cells count on every fleet of the empire, the persona's only on its own (2026-12-21) |
| `hyper.burn` | Logistics | fuel per day; since D290b (2026-11-29) the fuel techs' `hyper.burn` cuts every fleet's upkeep and burns, while the persona's rows cut only its own fleet's (`07 D290 §15`) |

Techs carry `hyper.sensor` and `hyper.incident` rows too, such as Long-Range Scanners and Storm Forecasting (`techs.json`). The `persona.aboard` stat lets incident conditions test for the persona, so companion and story incidents need no engine change. See [factions-and-characters.md](Design-Factions-and-characters).

### Real space (RS1 to RS3, built)

The owner decided on 2026-11-28 (`07 D296`, call U-2) that the flight view goes on inside a system, Starsector-style. The design and the as-built notes are in `docs/23 §4`.

- **The flow.** When the persona's fleet arrives, a short emergence (Escape or Space skips it, *Reduced motion* makes it a plain fade, no loading screen) opens the system in 3D at the system view's scale, and the persona's fleet flies on. Flying to the edge or pressing *Jump* (J) returns to hyperspace. Without a persona fleet, arrival works as before.
- **The arrival rift** (the owner, 2026-12-04; HS3). A ragged tear with a pale blue rim opens over hyperspace and widens for 1.2 seconds until the system fills the view. It opens on the arrival system's star, or in the middle of the view, with the star drawn there, when the star is out of sight. Hyperspace stays drawn outside the tear while the view's names and marks fade. With *Reduced motion* it is a 0.1-second fade. View only, alike in RTS and TB.
- **Flying.** A click or WASD sets a target (`PilotTo`), right-click stops, F frees the camera or puts it back on the fleet. The fleet moves toward its target each day at a fixed speed. Only the persona's fleet holds a position in a system (saved since save 68).
- **Other fleets** stand where a pure function puts them, `realspace::pos(seed, fleet id, day, anchor)`: parked fleets orbit their anchor, arriving and leaving fleets glide between the edge and the anchor, patrols loop. The simulation does not move them, and works the positions out only for the persona's system, on its day step. They are drawn as 3D hulls, lit by the system's own star in its colour (2026-12-23). A hostile fleet whose sensors reach the persona at a day boundary moves to intercept.
- **What the persona can do.** A click on a fleet, a world or the starbase opens a card. Each act needs the persona's fleet in range (`exploration.json` `realSpace`, in orbits):

| Act | Range | What it does |
|---|---|---|
| Follow | — | keeps the course on that fleet until it leaves |
| Attack | 1 | opens the battle at once |
| Dock | 0.5 | sets the course on a colony's or the starbase's berth and opens the captain's console on Business |
| Fly Here | any | sets a course to a world, the starbase, a wreck or a signal while its own act is out of reach |
| Scan | 2, +1 for each jump the persona's fleet sees: its best ship's sensor, and an Explorer's reach (SP1) | the fleet's hulls and cargo |
| Hail | 2 | Demand, Bribe or Threaten, each with its credits and odds shown, and the system's last two battles as news |
| Salvage | 0.5 | takes a system's battle debris into the hold, when 5 t or more drift there |
| Visit | 0.5 | opens the system's derelict or signal |

- **When the persona's fleet fights** (the owner, question 19): only when it is intercepted, when it attacks, or when it docks at a starbase with an armed hostile in the system. Sharing a system no longer opens a battle for it.
- **RTS and TB.** In RTS, flight runs with the clock. In TB the persona's moves and acts are orders that apply when the turn resolves. Only the persona flies; the player's other fleets can be watched.

### Budget

- Nothing runs while the view is closed: no snapshot is built and no frame is drawn.
- While it is open, its mesh of a 41 × 41-cell window, its routes and up to 64 sensed fleets is built in ≤ 0.3 ms native, rebuilt only when the window, the month, a route or the visible fleets change; a frame draws only the sprites' interpolation; no repaint while paused and idle. The 3D view (`docs/42`) draws every frame while it is open: its ships move while time runs, and bob in moving clouds while paused (the owner, 2026-12-22). As measured at F1: 8.6 µs against 351 µs.
- The incident roll adds one hash per route cell-day at planning (the route's event scan with its incident rolls measured 13.1 µs); the route-plan row across Huge stayed inside its line (223.1 µs against 234 µs).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| A flight view | Top-down in strategic mode, plus a secondary Starsector-style flight view for interstellar travel; travel can also be simulated, with a percentage chance of an encounter or event depending on stellar conditions | 2026-11-13 | `07` D3 (the owner's answers of 2026-11-13) |
| What the view is | A close, fleet-centred mode of the galaxy map, about 41 × 41 cells (an overlay and a free-flight scene rejected) | 2026-11-14 | `07 D120` |
| Controls | Click to move, right-click halts, WASD nudges 4 cells, `R` stance, hover plots via `Query::Plot` | 2026-11-14 | `07 D121` |
| Time scale | The strategic clock, with interpolation (the owner, 2026-12-25: "One clock everywhere; distance gets compressed."; from 2026-12-22 until then "A seventh" of its pace while the 3D view was open) | 2026-11-14, 2026-12-25 | `07 D122`, `D353`, `docs/42 §3.2` |
| No dice when piloted | "The incident chance doesn't occur on the flight view - that one is the most clearly reminiscent of Starsector." Simulated travel keeps per-day incidents; piloted travel meets storms, placed groups and signals. This replaced the first design, in which every route day rolled incidents for every fleet | 2026-11-14 (the owner) | `07 D123`, `D125`, `DESIGN.md` change log |
| Hostile groups when piloted | Placed per `(seed, cell, month)` by depth (option A), rather than the encounter roll spawning a chaser at sensor range | 2026-11-14 | `07 D123` |
| Incident effects and content | The `fleet` effect, seven condition stats, eight MVP incidents shared by both modes; no incident costs fuel | 2026-11-14 | `07 D124` |
| Opening and pauses | A *Flight view* button; pause on incident on by default | 2026-11-14 | `07 D125` |
| Entering and leaving | Fleet panel, double-click, Tab, Esc, arrival offers *Open system* | 2026-11-14 | `07 D126` |
| TB | Orders queue for the next turn; incidents in the turn report | 2026-11-14 | `07 D127` |
| Persona hooks | Persona fleet as default subject; `hyper.incident`, `hyper.sensor`, `hyper.burn`; `persona.aboard` | 2026-11-14, wired 2026-11-15 | `07 D128`, `D137` |
| Budget and size | Nothing while closed; ≤ 0.3 ms mesh; about 1.6k LOC after the owner's call (built at +1,302) | 2026-11-14 | `07 D129`, `05 F1` |
| Real space | The flight view continues inside a system; other fleets drawn at deterministic positions and reached through commands; only the persona's fleet holds an in-system position (save version up); on a new track U ahead of the MVP | 2026-11-28 (the owner) | `07 D296` U-2, `docs/23 §4` |
| Operational burn | Hyperspace travel, jumps and battle burn fuel on top of upkeep; the persona's fleet burns the same way in the flight view and real space | 2026-11-28 (the owner); built 2026-11-29 | `07 D299`, `07 D290 §15` |

## Not yet built or still open

- The owner has set the incident rule; the other flight-view calls (`07 D120`–`D129`) were built on the recommended options and are listed in `DESIGN.md` for the owner's review.
- The spec session's reading of the owner's call for hostile groups (placed groups, option A) is marked "for the owner to confirm" in `07 D123`.
- Cut in F1 (the cut-if-late list): the feed's *Flight view* button; the *Flight view on departure* setting's Auto and Never options (only the button exists); groups patrolling around their home cell within the month. The pause toggle is in the HUD, not in the saved settings.
- **Hyperspace as its own place** (the owner, 2026-12-22): the scene is built (`docs/42 §3.3`). Not built: its rules, freighters on the roads, a failing road's flicker, and warp streaks. The *2D Flight View* setting keeps the flat view, about 41 cells across (21 to 81).
- **RS4**: not built. It was to agree a fuller news trigger for Hail with the events track (`docs/23 §4.4`). Hail opens no trade, contracts or recruiting; those stay with Dock.
- **Ambient freighters** drawn from real shipments (`docs/23 §4.2`), and `07 D275`'s trade fleets: neither is drawn in real space.
- RS2's 1440p real-space GPU row missed its 0.5 ms judge at 0.700 ms, on record, below the system view's own 0.820 ms.

## Discrepancies noted

- **HUD contents.** `docs/16` (D120) lists "the fleet's fuel (days left at today's burn), readiness and power"; `07 D120` lists "fuel, readiness, hull, supplies, the band and today's odds"; `05 F1` (as built) lists "fuel and days left, readiness, hull, the band, the storm, today's odds, the arrival". The game has no supplies commodity (`DESIGN.md` lists Starsector-style supplies as offered and not scoped). This page follows `05 F1`.
- **TB turn animation.** `docs/16` (D127) says "when a turn resolves, the view animates the turn's path over about a second (G4's turn replay)". `05 F1`'s implementation notes say only "in TB the view shows where the turn left the fleet". In real space the persona does ease along its path as the turn's days resolve (RS2).
- **What a piloted fleet stops rolling.** `05 F1` says "A piloted fleet's incident and encounter rolls lapse", while `docs/16` (D125) and `07 D125` speak only of "a piloted fleet's roll already scheduled for today", and `docs/16` §4 describes the chase as replacing "a piloted fleet's instant encounter". Whether M8c's intercepts with other empires' sensed hostile footprints still apply to a piloted fleet is not stated beyond "a group waiting on the route is a rival there, so M8c's intercept decides the meeting".

## Sources

- 16 The flight view (all sections; the calls in §3)
- 07 Decisions: the owner's answer to D3 (2026-11-13, top of the file), D120–D129, D134, D137, D231, D278, D290 (§15, D290b as built), D296, D299, D304
- 23 The UI/UX pass, §4 Hyperspace to real space
- 05 Milestones: F1, M12a
- 00 Status (F1 merge, 2026-11-15; M-QA2, 2026-11-20; HS1 to HS3 and RS1 to RS3b, 2026-12-04 to 08)
- 01 §2.1 Hyperspace
- 18 Presentation and UI
- DESIGN.md (pillar "Interstellar travel view"; autonomous calls of 2026-11-14; change log)

## Related pages

- [Overview](Overview)
- [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)
- [time-and-modes.md](Design-Time-and-modes)
- [ships-and-fleets.md](Design-Ships-and-fleets)
- [combat.md](Design-Combat)
- [events-and-crises.md](Design-Events-and-crises)
- [factions-and-characters.md](Design-Factions-and-characters)
- [presentation-and-ui.md](Design-Presentation-and-ui)
- [architecture-and-performance.md](Design-Architecture-and-performance)
- [starts-and-exploration.md](Design-Starts-and-exploration)


---

# Colonies and surfaces

**Status:** built, except terraforming gas giants (TF1d) and planetary exploration (PX1); as of 2026-12-21. Surfaces, placed districts and colonies in M4a, the economy around them in M4b, expeditions and features in M6, starbase colonies in M8b; colony pacing in release 0.2.0 (2026-11-23); great works that found habitats or act on a colony in `07 D277` O1–O5 (merged 2026-11-27 to 2026-11-29); job priorities (`07 D307`, 2026-12-01); terraforming, TF1a to TF1c2 (2026-12-04 to 2026-12-14); the 3D board, HX1 to HX2b (2026-12-09 to 2026-12-17); replacing and upgrading buildings (`07 D319`, 2026-12-07 to 2026-12-09).

Build days and bills on this page are the 300-year base. The game multiplies both by its pace: ×1.5 at Normal, 450 years (`07 D322`, `docs/33`). Monthly upkeep, the governor's limits and the food buffer are the same at every length. The screens show faction amounts ×100,000 and a pop as a billion people (`07 D313`); this page uses the content's units.

A colony is a settled body with its own market, pops, jobs and a hex surface. The player develops it as a light citybuilder: districts are placed on surveyed hexes, neighbouring districts help or hurt each other, the capital's service radius decides which hexes work at full output, and zoned hexes are filled by private construction paid from the colony's wealth. Exploring the surface by expedition reveals features and raises what the colony can build.

## How it works

### Kinds of colony

| Kind | Where | Founded by | Habitability | Core building | What it may build |
|---|---|---|---|---|---|
| Surface colony | a habitable world | colony ship | by climate match (below) | Capital I | every district kind its hexes allow |
| Domed colony | any body whose base habitability for the species is below 40 (moons, barren and cold rocky worlds, ice bodies) | colony ship | fixed 30 | Dome Core: housing 6, Quality of Life 4, +1 building slot | every district kind but agriculture, from its hexes, so food comes from imports or a Hydroponics Bay |
| Orbital habitat | around any body in an owned system | construction ship (`BuildHabitat`) | 70 for every species | Habitat Core: housing 10, Quality of Life 4, +1 slot | city (cap 2) and industrial (cap 1) districts only, and gas extraction on a Cloudhold |
| Starbase colony | at a system's star | a colony in the system, or a colony ship | consumes like a habitat | `starbase_core` (gives nothing) | no districts, no buildings; see [Starbases](Design-Starbases) |

- An orbital habitat costs 300 alloys + 50 components from the system's markets by the local rule of `01 §10.4`, takes 180 days, and is its own body row (kind `habitat`, parent the host body, same orbit), so a planet can carry a surface colony and a habitat at once. It is size 4, with 7 "deck" hexes that give no terrain caps. One habitat per host body (`07 D25`).
- A habitat opens with 1 worker pop moved from an own colony in the system. As built, the donor is the lowest-id own colony in the system with a pop to spare (`07 D25`).
- Stations exploit deposits without pops; they belong to [Starts and exploration](Design-Starts-and-exploration).

### Great works and colonies

Several great works found a habitat colony through the `habitat` hook: the Hanging Garden (which also speeds life projects on the world below) and the Cloudhold (whose deck takes gas vents) around a body with no colony, the Crown City on a planet of size 8–30 (+6 housing, +2 Quality of Life and +1 building slot on its habitat), the Giant's Hearth on a gas giant, and the Ringworld and Topopolis around a star (`07 D277`). A multi-stage habitat work founds its habitat with its first stage (fixed 2026-11-28; the Ringworld had put its housing on the starbase colony). Others act on a colony the builder already holds: the Atmospheric Processor (+3 housing, +10% growth, faster pressure and air projects), the Soletta (+2 housing, +10% growth, and a mirror or a shade for temperature), the Skyhook (+0.1 accessibility), the Granary Ring (no food spoilage, a 180-day food buffer), the Second Sky (housing, a building slot and +25% City and Industrial caps a quadrant, colony pops −10% at the last) and the Psionic Singularity on a colony of 120+ pops. Seated works follow their colony when it is captured (`07 D277` O5, merged 2026-11-29). The full list, with sites, bills and stages, is on [Megastructures](Design-Megastructures).

### Founding by colony ship

- A colony ship is built only in a system with an own starbase, from that system's stock by the local rule (`07 D39`): 120 alloys plus a cargo of 50 food, 20 goods, 100 ore and 50 alloys, 120 days. The first one takes years to afford: ready on day 1,141 of a 300-year game and day 2,088 of a 450-year one if the player leaves it alone. The owner keeps it so: "Colonies should probably be more of a long-term investment early" (2026-12-21). Cost discounts scale the hull's 120 alloys only; the cargo is paid for whole, as it lands (`07 D282`, 2026-12-02). It is consumed on arrival at a body in an owned or unclaimed system.
- On a habitable body it founds a surface colony with Capital I; on any other body, a domed colony with a Dome Core. Either way the colony starts with 1 worker pop of the ship's species, the centre ring surveyed, the cargo as its market stock and all policies `auto`.
- In an unclaimed system the colony ship also founds the size-1 starbase at 75 influence, paced like a bill (`07 D40`). New colonies fill by migration from the empire's own colonies: "colonies are settled, not bred" (`01 §6.2`).
- **The founding gate** (`07 D273`, built 2026-11-21, every empire). Ordering a colony ship needs the empire's pops ≥ R(n), where n counts its planetary colonies (starbases aside) plus colony ships flying or queued. R(n) = `colonyStep` × m(m + 1)/2 × `empire.colonyPops`, with m = max(0, n + 1 − `colonyFree`). Content ships `colonyFree` 10 and `colonyStep` 16 (the draft's 8 was raised after host runs). The gate is checked when the ship is ordered, so a ship in flight is never stranded, and it moves no pops. The order greys out with "needs N pops (has M)". Beside the gate, a sprawling empire pays a civil upkeep per pop; the empire panel shows the gate and the upkeep, and the player is warned two colonies ahead (release 0.2.0 notes, "Colony pacing"). Mitigations for both (techs, the ringworld, the matrioshka brain, a ruler trait, persona skills) are listed on [Pops and society](Design-Pops-and-society#civil-upkeep-per-pop).
- **Food-supply resilience** (`07 D274`, built 2026-11-21). For any site, R = 1 if an own market in its system makes a daily food surplus, else min(1, accessibility × `importCapMul`) while the best route lands at least `landFloor` (0.5), else 0. The colony-ship target and the Colonize button show "Food supply: imports land N% of demand" with its terms; it informs and refuses nothing for the player. The AI scores sites × (1 − 0.5 × (1 − R)) and vetoes a site with R < 1 and no farmland.
- **The food buffer** (`07 D274`, every empire, on by default for the player): on a colony's monthly governor timer, a market that makes less food than it uses, whose imports cannot land its demand (access × `importCapMul` under `governor.bufferMargin` 1.1) or which is starving (30-day food satisfaction under 0.5), and whose food stock plus inbound is under 60 days of demand, buys food on the spot market up to 90 days. It also tops up the system's starbase market. It is switched off per colony by the food row's Forbid import.

### Habitability

Base habitability by climate match: same group 80, adjacent (wet↔cold, dry↔cold) 60, opposite (wet↔dry) 20; a Gaia biosphere 100 for every species; homeworlds 100 for their founding species. Domes 30, habitats 70. A surface colony needs 40. A people's own group is that of its homeworld's class.

The figure is read from the world's temperature, atmosphere, water and life, so terraforming changes it. Star conditions such as tidal lock lower it (`docs/29 §3.3`). Genes add up to +20 on worlds of one climate group, or +15 on domes and habitats, scaled by the share of pops that carry them ([Pops and society](Design-Pops-and-society#genemodding)). No tech adds habitability directly. Effects:

| Effect | Rule |
|---|---|
| Fertility | × (0.5 + hab/200) |
| Happiness | −(80 − hab)/4 when hab < 80 |
| Food and goods consumption | +1% per point under 70 (a dome at 30 consumes +40%) |

### Surface hexes

Planet size `s` (5–25) gives rings `r = clamp(ceil(s/5), 1, 5)` and `H = 1 + 3r(r+1)` hexes:

| Size | 5 | 6–10 | 11–15 | 16–20 | 21–25 |
|---|---|---|---|---|---|
| Rings | 1 | 2 | 3 | 4 | 5 |
| Hexes | 7 | 19 | 37 | 61 | 91 |

Each hex carries a terrain (plains, hills, mountains, forest, wetland, ocean, desert, tundra, ice, volcanic, crater), a feature (none ≈ 60%, ore_deposit, gas_vent, crystal_field, fertile_basin, geothermal, ruins, alien_life, crash_site, monolith, hazard) and a state (hidden → surveyed). Habitats and starbases have a terrain of their own, deck. Terrain follows the planet class. Contents are generated once from the body seed when a colony is founded, then stored; only terraforming that changes the class re-rolls the terrain. A new colony starts with the centre ring (7 hexes) surveyed; homeworlds with 19.

**The board.** The planet screen draws the hexes in 3D or flat, by a switch. In 3D each hex stands as tall as its terrain (HX1, 2026-12-09), with mountains, hills, volcanoes and trees on top (HX2a, 2026-12-16) and models for the seven districts, ten features and districts under construction (HX2b, 2026-12-17). A colony in the open air wears its own cities, mines and farms (TX2, 2026-12-22; `docs/38 §9`), and since 2026-12-24 industrial, generator, gas and crystal districts to match, in three sizes and two ages. Its special buildings stand among them as landmarks, each in the district it belongs to, and stay where they were put (`docs/38 §10`). Cities have five sizes, from Landing Camp to Tower-City, by its people, and three ages by its owner's progress, the second from Arcology Design or Type I and the third from Matter Printing or Type II. Since 2026-12-23 the hexes are one landscape instead of separate tiles: mountains, dunes, coasts and woods run on from hex to hex, each of thirteen classes of world has its own soil, rock and cover, the land round cities and farms is worn, and the camera comes three times nearer (`docs/38 §8`, steps 2 and 3). On Standard and High the ground wears textures that are built into the game, and sharper ones with the texture pack; the browser keeps the older board. Since 2026-12-24 the cities, mines and farms have textured walls, roofs, streets and fields, and on Standard and High a standing sun casts shadows between the buildings. The ten features are part of the landscape too: a crystal field, hot springs, a wreck in its furrow, a lake in a fertile basin, each with a shape and colour of its own. In the sea most lie under water: the basin is an atoll, a vent a dark cone under its steam (approved by the owner on 2026-12-25: "Yes, they go in"; `docs/38 §4`). Each kind of world grows trees of its own (2026-12-25, `docs/38 §8`): broadleaves, palms, jungle, acacias, scrub, cacti, firs, larches, spruces under snow and giant fungi; barren and molten worlds have none. Where two terrains meet the line wanders instead of following the hex, and the sea has shallows and depth. The sun over the board follows the banner's globe (`docs/38 §8.4`, 2026-12-24): shadows swing round, and windows and lamps come on as it sinks. The world turns at a fifth of its usual pace while the board is open. The Build tab lists the colony's buildings beside the board: pointing at a row rings its building, pointing at a building marks its row, and both say what it adds a month. An age is saved with the colony and never falls, even under a less advanced conqueror. Domes and habitats keep the older models. The player drags to turn it and zooms with the wheel. Low graphics and Reduced Motion keep the flat view. With a tool in hand, the board draws every hex's line, and dims and hatches the hexes the tool can't take (TX2's step 1, 2026-12-22). A district's mark is a small plate at its hex's near edge. It is presentation only. A district being built wears its symbol, dimmed, on a plate whose edge fills clockwise as it is built; pointing at its hex tells the days left and what its bill draws on (the owner, 2026-12-25: "2, the filling edge").

Its limits are 0.6 ms of GPU time at 1440p on the GTX 1060, measured at 0.52 without the glow (`08 §1`), 200 triangles for a terrain shape and 400 for a model. A hex of city, mine or farm may have 500 to 15,000 (2026-12-22), and two large generators have 20,250 and 23,270 (2026-12-24); a board with nine city hexes took 0.61 to 0.65 ms, and 1.38 at full zoom, before the new ground and the textures. A model's full version for up close may have more, up to 96,337. The new ground's line is 2.0 ms and the board is over it at 2.7 to 6.5; the whole screen is well inside a frame (`08 §1`, 2026-12-23).

### Districts and caps

A district's cap is the number of eligible free surveyed hexes plus the placed ones (`07 D25`: a fertile basin on plains is one Agriculture hex, not three).

| District | Eligible hexes | Jobs | Housing |
|---|---|---|---|
| City | any hex not ocean, ice or an uncleared hazard; 1 per 3 surveyed hexes | 2 Clerks | 5 |
| Agriculture | plains, wetland, forest, fertile_basin | 2 Farmers | 2 |
| Mining | hills, mountains, crater, ore_deposit | 2 Miners | 2 |
| Generator | desert, volcanic, tundra, geothermal | 2 Technicians | 2 |
| Industrial | as City; 1 per 4 surveyed hexes | 2 Metallurgists or 2 Artisans (by designation) | 2 |
| Gas Extraction | gas_vent | 1 Gas Extractor | 1 |
| Rare Ore Mining (id `crystal`) | crystal_field | 1 Rare Ore Miner | 1 |

Ocean and ice hexes give no cap by themselves. A hazard hex holds no district or zone until cleared (150 credits, 90 days). Techs that carry `district.<kind>.cap` raise the caps.

**Costs.** Build 60 days; upkeep 1 credit a month. The bill is drawn from the local market daily over the build time, and each day's progress scales with that day's draw satisfaction, so a dry market stalls the build.

| District | Cost |
|---|---|
| City | 150 ore + 20 alloys |
| Agriculture, Generator | 100 ore + 10 alloys |
| Mining | 10 alloys + 100 credits (`07 D102`, replacing 100 ore + 10 alloys) |
| Industrial | 150 ore + 40 alloys |
| Gas Extraction, Rare Ore Mining | 120 ore + 30 alloys |

Bills may carry credits, paid with the order (`07 D102`). A construction starts drawing only once its market holds 30 days of its daily draw of every bill commodity; until then it queues and posts demand so imports come, with the waiting reason shown (`07 D100`).

### Placement, adjacency and service (`07 D29`)

Districts are placed, not counted; buildings stay in slots. A district occupies one surveyed, eligible hex. The centre hex holds the capital or the Core. Adjacency between developed hexes is folded into the district's yield modifier whenever a neighbour changes:

| District | Adjacency bonus |
|---|---|
| Agriculture | +10% per adjacent Agriculture (max +20%); −10% per adjacent Industrial or Mining (pollution) |
| Mining | +10% per adjacent Mining (max +20%) |
| Generator | +10% per adjacent Industrial or Generator (grid; max +20%) |
| Industrial | +10% per adjacent City (labour; max +20%) |
| City | +1 housing per adjacent City (max +3); −1 Quality of Life per adjacent Industrial, Mining, Gas or Rare Ore; +1 per adjacent Park (+2 when the park is forest, wetland or ocean) |
| Gas, Rare Ore | none |

Jobs of a district type scale by the mean yield modifier of that type's districts. Which jobs fill first is set by job priorities (off, low, normal, high; empire-wide with per-colony overrides, `07 D307`, merged 2026-12-01); see [Pops and society](Design-Pops-and-society#jobs-and-job-filling). The tech Urban Planning (engineering tier 1) multiplies every bonus by +50% (`adjacency.scale`).

**Service.** The capital serves every hex within radius 2 (Capital II 3, Capital III 4); the tech Mass Transit (engineering tier 2) adds +1, and so does the institution Service Networks. A served City extends service to its neighbours (a flood fill on change). An unserved district yields −25% and takes no housing adjacency. Domes and habitats are always served.

**Zoning and private construction.** Each hex has a zone (none, a district kind, or Park), free to set. A Park stays undeveloped and gives the City bonus. A zoned district hex is built by the private sector when the colony's wealth is ≥ 1.5 × the bill at local prices, one at a time per colony, checked on the governor timer, paying each day's draw (and any credits in the bill) from wealth. The state builds anywhere eligible at any time.

**Starting layout** (the home template, `07 D25`): capital at ring 0; ring 1 forced to hold 2 fertile basins, 2 hills, 1 geothermal and 1 gas vent, with Agriculture on both basins, the Generator on the geothermal and one Mining on a hill; the vent and the second hill stay free. Ring 2 holds the two Cities, a third Agriculture on a forced forest hex, the Industrial and the second Mining on a forced hill. Every starting adjacency is 0 and every starting district is served; `datacheck` asserts both.

Not built: transit hexes, buildings on hexes, pollution spread, land value (`01 §5.8`).

### Buildings

Building slots = 1 + floor(pops / 8) + capital slots, max 12; the capital occupies none. Lost people take slots away but no building ("10 of 9"; the count explains itself on hover). Build 90 days (capital upgrades 180), drawn from the local market. Upkeep is credits only; jobs consume commodities, buildings do not. The techs and works that add slots (such as Arcology Design) count inside the 12. `buildings.json` has 47 rows: those below, their tier-2 forms, and the starbase core.

| Building | Cost | Upkeep /mo | Jobs | Effect |
|---|---|---|---|---|
| Capital I / II / III | — / 200 alloys / 400 alloys + 50 components | 2 / 4 / 6 cr | 2 / 3 / 4 Administrators and 2 / 3 / 4 Bureaucrats | housing 20 / 30 / 40; Quality of Life 15 / 25 / 35; slots +2 / +3 / +4; research +3 / +6 / +9 per field; II needs 20 pops, III 40 |
| Research Lab | 60 alloys | 2 cr | 2 Researchers | — |
| Foundry | 40 alloys, 120 ore | 2 cr | 2 Metallurgists | — |
| Metal Refinery | 40 alloys, 120 ore | 2 cr | 2 Metal Refiners | rare metals from rare ore |
| Smelter | 30 alloys, 120 ore | 2 cr | 2 Smelters | rare metals from ore where no rare ore is in reach (`07 D162`) |
| Factory | 80 alloys | 2 cr | 2 Artisans | — |
| Workshop | 120 alloys | 3 cr | 2 Fabricators | components |
| Luxury Works | 120 alloys | 3 cr | 2 Luxury Artisans | luxuries |
| Tool Works | 120 alloys | 3 cr | 2 Toolmakers | machine tools |
| Battery Works | 80 alloys | 2 cr | 2 Battery Makers | batteries |
| Power Plant | 80 alloys | 2 cr | 2 Technicians | energy |
| Fuel Depot | 60 alloys | 1 cr | 2 Depot Workers | crude fuel |
| Refinery | 40 alloys, 120 ore | 2 cr | 2 Refiners | fuel |
| Catalytic Refinery (Chemical Refining) | 80 alloys, 10 components | 2 cr | 2 Catalytic Refiners | fuel; the Refinery upgrades to it |
| Fuel Synthesiser (Molecular Fabrication) | 100 alloys, 10 components; 120 days | 2 cr | 1 Fuel Synthesist | fuel from energy; one a colony |
| Exotic Refinery (Vacuum Power) | 150 alloys, 30 components; 120 days | 4 cr | 2 Exotic Refiners | exotic fuel |
| Assembly Plant (Robotic Workforce) | 150 alloys, 20 components; 180 days | 2 cr | 2 Assemblers | robots and synthetics ([Pops and society](Design-Pops-and-society#robots-and-synthetics-built)) |
| Genetics Lab (Genome Mapping) | 60 alloys | 2 cr | 1 Researcher | genes spread faster |
| Naval Academy (Naval Academies) | 150 alloys; 120 days | 4 cr | 2 Instructors | trained crew; one a colony |
| War College (Fleet Staff Colleges) | 400 alloys, 60 components; 180 days | 6 cr | 6 Staff Instructors | trained crew; needs 40 pops; the Naval Academy upgrades to it |
| Administrative Office | 60 alloys | 2 cr | 2 Bureaucrats | + admin cap |
| Light Theatre | 60 alloys | 2 cr | 2 Entertainers | + Quality of Life |
| Spaceport | 120 alloys, 20 components | 4 cr | 2 Merchants | +75 freight capacity; one a colony |
| Clinic | 60 alloys | 2 cr | 1 Medic | −5% mortality |
| School | 60 alloys | 2 cr | 1 Teacher | the Teacher carries the skill modifier |
| Fortress | 100 alloys | 3 cr | 2 Soldiers | +10 defence, +2 stability |
| Depot | 60 alloys | 1 cr | — | +500 stock capacity per commodity |
| Dome Core | free at founding | 1 cr | — | housing 6; Quality of Life 4; slots +1 |
| Habitat Core | free at founding | 1 cr | — | housing 10; Quality of Life 4; slots +1 |
| Hydroponics Bay | 60 alloys | 2 cr | 2 Farmers at 4 food each | the only food source on domes and habitats |

**Replace and upgrade** (`07 D319`, the owner's "big oversight", 2026-12-05). A built building's menu offers Upgrade, Demolish and Replace With, with a preview of the change (R4, 2026-12-07). The old building works until the new one is finished, so no extra slot is needed, and nothing is refunded (R1, 2026-12-07). An upgrade along the building's own chain pays only the difference between the two bills (R3, 2026-12-09). Governors and the AI do not replace buildings in full colonies; the owner retired that phase (R2) on 2026-12-09.

**Tier 2** (`07 D319` R3, 2026-12-09). Fourteen buildings have a second tier behind a tech: one more job of the same kind, upkeep × 1.5, the bill × 1.5 plus 20 components, 120 days. They are the Research Institute, Advanced Foundry, Automated Factory, Precision Workshop, Atelier (from the Luxury Works), Admin Complex, Arena (Light Theatre), Hospital (Clinic, 2 Medics), Vertical Farm (Hydroponics Bay), Blast Smelter, Electrolytic Refinery (Metal Refinery), Machine-Tool Works, Cell Works (Battery Works) and Fusion Plant (Power Plant). `01 §5.5` lists the tech for each.

Buildings carry an `item` column for loot (`07 D30`), which nothing fills yet. Species-specific and megaplex buildings are not in content.

### Designation

Designation is set automatically by the dominant district type (mining: Mining World; agriculture: Farm World; industrial: Factory World; city: Trade World; ties in the `districts.json` order) once that type counts `designationMinDistricts` (2) districts; before that a colony has the neutral designation with no bonus (`07 D33`). Foundry World and Research World have no district of their own, so only the player sets them. The homeworld is Capital (no job bonus; industrial districts make goods). A designation gives +15% output to the matching jobs and sets the industrial district's job (Foundry World → Metallurgists, otherwise Artisans). The player may override it.

### Expeditions and surface features

- An expedition costs 100 credits + 10 consumer goods and runs until the planet is fully surveyed, revealing `3 + 0.5 × leaderSkill` hexes per 30 days (1.5 without a leader), one hex at a time on a timer that carries the fraction (`07 D35`: 20 days exactly at 1.5). The rates are divided by the game's pace.
- **Auto-expedition** is on at founding for every empire's colonies; it starts when the cost fits above three months of the empire's expenses, on the governor's 30-day timer (`07 D35`). The player can point an expedition at a hidden hex to chase a visible feature.
- **Feature events** (13 that a surveyed hex can start and 5 that follow from them, for every empire): an ore deposit gives +40 ore without a popup; ruins start a 2-chapter mini-archaeology; alien life offers tame (the hex becomes a fertile basin), cull or study; a crash site gives salvage research or unity; a monolith gives unity and a chain; a hazard reveals its clearing cost. A habitat is fully surveyed at founding.
- Surface exploration beyond this (sites, ruins and encounters on hexes) is not built (PX1), with hooks (`07 D92`): hidden hexes are fought over by [ground combat](Design-Ground-combat) as their terrain.

### Terraforming

Built in TF1a (the measures, 2026-12-04), TF1b (projects, 2026-12-08), TF1c1 (the AI, 2026-12-09) and TF1c2 (the Terraforming tab, 2026-12-14), on the owner's calls in `07 D230` and `D283`.

A world has four measures: temperature, atmosphere (pressure and the kind of air), water and life (sterile, microbial, seeded, living, Gaia). Its class, climate group and habitability are read from them. A project moves one measure one step at a time toward a goal the player sets, and several may run at once. Per step, at planet size 15:

| Measure | Step | Days | Bill | First tech |
|---|---|---|---|---|
| Temperature | 2 °C | 2,500 | 30 machine tools, 200 energy | Climate Modelling |
| Pressure | 0.06 atm, or 25% if that is more | 5,000 | 40 machine tools, 600 energy | Engineered Ecosystems |
| Air | one kind (none, thin CO₂, breathable, toxic, corrosive) | 3,600 | 30 machine tools, 300 energy | Engineered Ecosystems |
| Water | 8% of the surface | 2,500 | 20 machine tools, 400 gas | Climate Modelling |
| Life | one stage | 6,000 | 20 machine tools, 300 food | Engineered Ecosystems; living needs Synthetic Ecologies, Gaia needs Ecosystem Seeding |

- **The bill** scales with size ÷ 15 and is drawn daily from the world's market, or from the owner's most populous colony in the system if the world has none.
- **Speed.** The owner's baseline is 100 to 150 years for a Mars-like world at early tech. `terraform.speed` techs multiply to about × 26 by tier 7. Bad air, dense air and very small or very large worlds lengthen a step, by at most × 2.5.
- **Pace.** Careful (days × 1.5, risk × 0.5), Standard, or Crash (days × 0.6, risk × 2.5; needs Planetary Remodelling).
- **Order.** Breathable air needs seeded life first; life needs −50 to 70 °C; cooling needs a Soletta shade.
- **Great works.** The Atmospheric Processor halves the days of pressure and air. The Hanging Garden halves the days and risk of life. The Soletta takes a mirror (halves the days and risk of warming) or a shade, not both.
- **Side effects** are chances (`terraform.effects`): a runaway greenhouse (2% a step at 30 °C and 1.5 atm or more: +60 °C, and every project on the world stops), flooding when a world thaws past 0 °C (35%: low hexes become ocean and lose their districts) and a biosphere crash on a life step (12%: mortality up for 360 days, half the step lost).
- **On the ground.** A change of class re-rolls the hexes' terrain; survey state, features and districts stay. A dome whose world reaches habitability 40 becomes a surface colony.
- **Sol starts** open with projects on Mars, Luna and Venus already 40% through their first step ([Starts and exploration](Design-Starts-and-exploration)).
- **The tab** shows each measure with its goal, pace, days left and daily draws, and says when a project is short of something.
- **The AI** runs one project at a time: first a dome that could become a surface colony, then a surface colony under 60. It never terraforms its capital.

### Colony governor

The governor (default on, per-planet manual toggle) builds districts and buildings on a colony's state change or its staggered 30-day timer, never every tick. It works down this list and orders the first thing it can (`governor.rs`, `economy.json` `governor`):

1. City districts when crowding exceeds 1.1.
2. A Spaceport at the busiest market when the empire's freight use exceeds 80%.
3. An Assembly Plant after 3 robot jobs have stood open for 90 days, if energy is not short.
4. Alloy and rare-metal capacity.
5. A shortage projected within 360 days, in this order: food, energy, goods, gas, fuel, alloys, rare ore, ore, components, luxuries, rare metals, machine tools, batteries, crude fuel.
6. A Light Theatre where the colony is under its Quality of Life floor, or where that one building reaches the next tier (`07 D317`).

It zones before it builds, on the best eligible hex by adjacency, and leaves zoned hexes it has not reached to the private sector. A fix that could not be ordered is not retried at that colony for 3 governor periods, or until a construction in its system finishes or the colony gains a slot or a surveyed hex (`07 D242`). Its own district or building stuck with no progress for over 360 days is cancelled with no refund (`07 D264`); the player's own orders are never cancelled.

### RTS and TB

Placement, zoning, expeditions, hazard clearing and colony-ship orders are Commands applied at tick boundaries, so both modes behave alike; adjacency and service are computed at placement, and the daily tick reads the folded per-colony multipliers.

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Opening as a fledgling civilisation | Empires start pre-FTL with a homeworld and three small off-world colonies; domes and habitats moved into the MVP | 2026-11-01 | `07 D20` |
| Surface exploration in MVP | Lite version (hex generation, survey, caps, auto-expedition, 6 feature events) in MVP; full feature set and terraforming later | 2026-11-01 | `07 D7` |
| Citybuilder colonies | Placement, adjacency, service, zoning and parks (option A); transit hexes declined | 2026-11-02 | `07 D29` |
| M4a calls | Starting layout corrected (one Mining on ring 2); cap read as eligible free hexes; habitat donor is the lowest-id colony | 2026-11-02 | `07 D25` |
| Neutral designation | No designation bonus until the dominant kind counts two districts | 2026-11-03 | `07 D33` |
| Expedition details | Fractional timer, auto-expedition above three months' expenses, hazard clearing as a construction row | 2026-11-05 | `07 D35` |
| Starbases as colonies | A colony ship needs an own starbase in its yard system; colony ships claim unclaimed systems with a size-1 starbase | 2026-11-08 | `07 D39`, `D40` |
| Start rule and mine bills | Constructions wait for 30 days of stock before drawing; mines billed in 10 alloys + 100 credits | 2026-11-14 | `07 D100`, `D102` |
| Ground combat on surfaces | Surface exploration out of MVP with hooks | 2026-11-14 | `07 D92` |
| Post-MVP surfaces | Terraforming by four measures plus late gas giants, physical inputs, real but not guaranteed side effects; planetary exploration by teams or the persona; relics as items or planet bonuses; rated resource nodes | 2026-11-16 | `07 D230` |
| Governor back-off and stuck builds | Failed fixes back off three periods; stuck governor builds cancelled after 360 days | 2026-11-18, 2026-11-19 | `07 D242`, `D264` |
| Founding gate | Pops needed for the next colony rise past ten planetary colonies; ships at `colonyStep` 16 | 2026-11-21 | `07 D273` |
| Supply resilience | Food-supply resilience weighs site choice; AI veto; food buffer as the backstop | 2026-11-21 | `07 D274` |
| Terraforming placement | Left to TF1, not built as `01 §5.7`'s stopgap in M19 | 2026-11-23 | `07 D283` |
| Great works' identities | The Hanging Garden and the Soletta take terraforming roles (built with TF1); the Crown City a building slot on its habitat | 2026-11-26 | `07 D292` |
| Job priorities | Player-set priorities, four levels, every job normal by default; the AI keeps the defaults until `D308` | 2026-11-30 (built 2026-12-01) | `07 D307` |
| Terraforming built | Four measures and five lanes; a 100 to 150 year baseline that techs speed up; primitive projects on Mars, Luna and Venus in Sol starts | 2026-12-04 (built 2026-12-04 to 2026-12-14) | `07 D283`, DESIGN |
| Replace and upgrade | A building replaced in place with no downtime and no refund; a second tier for 14 families; an upgrade pays the difference | 2026-12-05 (built 2026-12-07 to 2026-12-09) | `07 D319` |
| Quality of Life | The player's name for amenities, with tiers over an easy floor; the governor builds toward the next tier | 2026-12-05 (built 2026-12-05 to 2026-12-07) | `07 D317` |
| First colony ship | It takes years to afford, and stays so: colonies are a long-term investment early | 2026-12-21 | DESIGN change log, the owner |

## Not yet built or still open

- **Terraforming gas giants (TF1d).** Designed, about 300 lines: a giant is stripped to a core world late in the game, at the Giant's Hearth.
- **The 3D board's lighting piece** (after HX2b).
- **The 3D board's real materials (`docs/38`).** Ground that blends where terrains meet, buildings with lit windows, and a sun shadow with soft shade. The owner approved the sample on 2026-12-21, with shadows, smaller district marks and a cost line of 2.0 ms on the GTX 1060 (glow included, at every zoom; `08 §1`). The build plan, in eight steps, is `docs/38 §8`; steps 1 to 3 are merged, so are the small built-in textures (2026-12-23), and of steps 4 and 5 the standing sun with its shadows and all seven districts as textured models (2026-12-24). The special buildings, drawn 1.6 times as large (the owner, 2026-12-23), stand on the board in play, each on a place the game picks and saves (2026-12-24). The board's night and the features followed; the owner approved the night on 2026-12-24 and the features on 2026-12-25. The first step's smaller marks, clear hex lines and dimmed, striped hexes were approved by the owner on 2026-12-22. The board's sun follows the planet's own turning, night included, for looks only (the owner, 2026-12-22). Low, the browser and the decks of habitats keep the older board until their steps. More and finer detail on the PC (`docs/38 §4.2`) was approved from a second sample on 2026-12-22 and is not built.
- **Planetary exploration (PX1, ≈ 2.0k LOC).** Expedition teams (a leader, a companion or the persona in person) will crawl hidden hexes on timers, finding rated resource nodes that boost districts, relics usable as items or planet bonuses, treasure caches, and dangers that hook into ground combat (`docs/17 §3.7`).
- **The private sector's scope.** Private wealth is spent only on zoned construction.
- **A per-colony tax override** and species-specific buildings.
- The buildings' `item` column is a hook for loot (Nanoforge: Foundry +50%).

## Discrepancies noted

None open. Those listed here before were settled against the code on 2026-12-21.

## Sources

- 01 §4.1 Dawn: exploiting the home system
- 01 §5 Planets and planetary exploration, especially §5.3, §5.5 and §5.8
- 01 §10.1 Hulls (colonisation)
- 01 §17 Automation defaults
- 07 decisions: `D7`, `D20`, `D25`, `D29`, `D33`, `D35`, `D39`, `D40`, `D92`, `D100`, `D102`, `D162`, `D230`, `D242`, `D264`, `D273`, `D274`, `D277`, `D283`, `D292`, `D307`, `D313`, `D317`, `D319`, `D322`
- Release 0.2.0 notes (colony pacing)
- 09 §4 Colonies as mild citybuilders
- 17 §3.6 Terraforming, §3.7 Planetary exploration
- 15 D92
- 38 Ground and district textures (the board's planned look)
- 08 CPU budget (HX1's row)
- 05 milestones (M4a, M4b, M6, M8b), 00 status, DESIGN tracker

## Related pages

- [Overview](Overview)
- [Pops and society](Design-Pops-and-society)
- [Starbases](Design-Starbases)
- [Starts and exploration](Design-Starts-and-exploration)
- [Economy and resources](Design-Economy-and-resources)
- [Trade and logistics](Design-Trade-and-logistics)
- [Ground combat](Design-Ground-combat)
- [Megastructures](Design-Megastructures)
- [Civilisations and species](Design-Civilisations-and-species)
- [Progression](Design-Progression)


---

# Pops and society

**Status:** built, as of 2026-12-21, except the later genemodding phases (GM2 to GM4) and the Synthetic ascension path. Cohorts, jobs, happiness, migration, skill and taxation in M4b (`07 D24`, `D26`–`D28`); the per-colony stagger in HP1; halt growth in M-DEFICIT; civil upkeep with `07 D273`; party politics on cohorts in FC1; robots and synthetics in SY1 (`07 D289`; SY1a merged 2026-11-26, SY1b 2026-11-27); Stellaris's eight ethics and ethics drift in M15a and M15b (`07 D301`; merged 2026-11-29 and 2026-11-30); player-set job priorities (`07 D307`; merged 2026-12-01); Quality of Life in place of amenities (`07 D317`; Q1 and Q2 merged 2026-12-05, Q3 2026-12-07); gene pools in GM1 (`07 D286`; merged 2026-12-09) and lifespans in GM-L (merged 2026-12-14); partisans in colonies taken in a war in GC2 (`07 D323`; merged 2026-12-16).

Rates and day counts here are the 300-year base. The game's pace (`07 D322`; ×1.5 at Normal, 450 years) divides fertility, mortality, promotion and skill, and multiplies demotion's days. Migration, happiness, stability and the days to starvation are the same at every length. The screens show 1 pop as 1 billion people and faction amounts ×100,000 (`07 D313`); this page uses the content's units.

Population is held as fractional cohorts per colony, species and stratum rather than as individual pops. Cohorts are born and die as two separate flows, fill jobs by stratum, consume a basket that responds to prices, grow happier or unhappier toward a target, learn skill by working, migrate by gravity across hyperspace, and earn income that the state taxes and that builds the colony's private wealth. Two machine strata, robots and synthetics, work beside them. These are the levers through which the player's policies reach output, growth and stability.

## How it works

### Cohorts and strata

A cohort is `{ planet, species, stratum, count: float, happiness: 0–100, skill: 0–1, ethics: float[8] }`. The organic strata are **worker**, **specialist** and **ruler**; SY1 appended **robot** and **synthetic** as indices 3 and 4 of `strata.json` (`07 D289`; see [Robots and synthetics](#robots-and-synthetics-built)). A slave stratum is not built. A planet typically has 3–9 cohorts. A cohort's ethics vector is set at creation as `0.7 × empireVec + 0.3 × speciesVec` and then drifts monthly (M15b; see [Ethics on cohorts](#ethics-on-cohorts)). Cohorts that exist at game start have skill 0.5. When pops join a cohort (births, promotion, migration) its happiness, skill and ethics become the count-weighted means. No per-pop entity exists anywhere (`07 D14`: fractional cohorts).

If the cohorts table is full, new pops join the colony's cohort of the stratum, of any species, else any of its cohorts (`07 D175`).

### Update cadence

The economy runs every tick at 1/30 of the per-30-day rates. Since HP1 (merged 2026-11-17, `07 D175`), each colony's births, deaths, skill and migration run on its own day, `(tick + colony) mod 5`, at 5 days' rates (`pops.growthEvery` 5), and happiness and stability step on the same day with 5 days of the 0.1 smoothing at once (1 − 0.9⁵). Jobs, promotion and demotion stay daily.

### Births, deaths and crowding

```
crowding   = pops / housing
fertility  = 0.009 × (0.5 + hab/200) × foodSat × (0.75 + happiness/200) × clamp(1.5 − crowding, 0, 1) × speciesGrowthMod   // per pop per 30 days
mortality  = 0.0045 × max(0.5, 1 − 0.05 × (clinics + medics)) × (1 + max(0, crowding − 1)) × (starving ? 5 : 1)
starving   = foodSat < 0.5 for ≥ 90 consecutive days
```

- Births land in the worker cohort of the same species on the planet; deaths come from every cohort.
- Two flows give population momentum: a famine keeps killing until `foodSat` recovers, and a boom overshoots housing before crowding bites. Starvation is ×5 mortality, ≈ 2.25% of pops per 30 days.
- **Housing is a soft ceiling.** With full satisfaction, happiness 50 and no clinics, births equal deaths at pops = housing; a happy colony settles a little above it (happiness 76 → ≈ 1.04 × housing) and pays the crowding penalty; an unhappy or hungry one settles below.
- Low habitability halves fertility at worst, so domes grow slowly on their own and fill by immigration: colonies are settled, not bred.
- `pop.growth` modifiers (Prolific) multiply fertility; `pop.mortality` modifiers (Clinic, Medic: −5% each) multiply mortality.

**Halt growth** (`07 D264`, built 2026-11-19). `Command::HaltGrowth` stops births at an own colony and makes migrant packets skip it until lifted; deaths, leavers and resettlement go on. The player toggles it on the colony panel, with the reason in the tooltip. The AI halts a colony whose food runs a projected 30-day deficit, whose food stock covers fewer than `budget.haltCoverDays` (90) days, and where no food producer can be placed and staffed that plan. It lifts on a positive daily food balance, or when a food producer completes there. A colony too small to staff the cheapest food producer is not halted (DESIGN, 2026-11-20).

### Jobs and job filling

Jobs come from districts, buildings and the capital; each has a stratum. Filling runs for a colony whenever its jobs or pops change. Order: ruler jobs → specialist → worker; within a stratum by job priority (below), then in `jobs.json` order. A job is listed after every job of its stratum that makes one of its inputs, so producers fill ahead of their consumers (`07 D266`; `datacheck` enforces it). Machine strata fill after the organic ones (robots first in robot-flagged jobs under Full Automation; see [Robots and synthetics](#robots-and-synthetics-built)).

**Job priorities** (`07 D307`, the owner's call "Player-set priorities", 2026-11-30; built on track M, merged 2026-12-01; the controls by track U, merged 2026-12-01). Track M had found that content order left admin offices unstaffed whenever specialists ran short.

| Level | Meaning |
|---|---|
| 0 off | the job is never staffed, by organics or machines |
| 1 low | |
| 2 normal | every job's content default (`jobs.json` `priority`, datacheck 0–3) |
| 3 high | |

- The player sets a level empire-wide and may override it per colony, through `SetJobPriority { colony, job, priority }`; the command marks the touched colonies' jobs dirty, so the change takes effect at the next daily fill. The state stores each level plus one, with 0 meaning "inherit": a colony inherits its empire's level, and the empire the content's.
- Fill walks a cached order: high to low, within a level the designation's jobs first, then content order, then id. The cache is dropped by the command and on load, never rebuilt per tick, and is not saved or hashed. Save v56 holds the levels.
- **Government jobs at high by default was tried and dropped** on 2026-11-30: it failed the year-3 balance box on all 8 seeds because early specialists went to bureaucrats instead of researchers.
- **The AI sets no priorities** as of 2026-12-21 (the spec session's call, 2026-12-01): every AI empire keeps the content defaults. A rule raising government jobs over 0.95 of the admin capacity was built and dropped; it starved producer jobs and raised the AI-plan row to 407 µs against its 315 µs tripwire. `07 D308` gives the AI that lever from its forecast. Other parts of `D308` are built (its price fix, 2026-12-03, and its solvency step, 2026-12-05); this one is not: no code in `crates/ai` issues `SetJobPriority`.
- **The controls:** a picker on each planet Jobs row (the colony override; "Empire's" clears it) and a collapsed "Job priorities" grid on the Empire screen, government jobs first. An "Offices unstaffed (N)" top-bar chip shows while sprawl is over the admin cap and government jobs stand open (`07 D307`, `docs/23 §8`).
- **RTS and TB:** identical.

| Mechanic | Rule (per 30 days, applied daily) |
|---|---|
| Promotion | `min(freeWorkers, 0.1 × openSpecialistJobs) × (0.5 + skill)` pops move from the worker cohort to the specialist cohort (same species); ruler promotion likewise from specialists |
| Demotion | specialists unemployed for 180 days move back |
| Unemployed | still consume |

Job outputs scale with designation (+15%), stability, Quality of Life, skill, adjacency and service, vitality, species traits, techs, buildings and edicts. The job table itself is on [Economy and resources](Design-Economy-and-resources).

### Consumption basket

| Stratum | Food | Consumer goods | Luxuries |
|---|---|---|---|
| Worker | 1.0 | 0.25 | 0 |
| Specialist | 1.0 | 0.5 | 0 (0.25 under Comfortable) |
| Ruler | 1.0 | 1.0 | 0.5 |

Per pop per 30 days. Robots and synthetics have baskets of their own ([below](#robots-and-synthetics-built)). The **living standard** policy scales goods and luxuries (Austere 0.6× and no luxuries, Standard 1×, Comfortable 1.4× with specialists gaining 0.25 luxuries) and trades consumption for happiness (−10 / 0 / +10). Food never scales.

**Price elasticity** (`07 D24`). Demand is `basket × livingStandard × priceFactor_c`, with `priceFactor_c = clamp(1 − elasticity_c × (price_c / basePrice_c − 1), 0.5, 1.25)`. Elasticity: food 0, goods 0.5, luxuries 1.0, everything else 0. Pops buy less of what is expensive before it runs short; the scaling costs happiness as `priceStrain`.

### Happiness and stability

```
ethicsMatch     = 5 × Σ_{p ∈ empire poles} points_p × (cohort[p] − cohort[opposite(p)])     // −15..+15; +10.5 at game start
happinessTarget = 50
          + livingStandardMod
          + ethicsMatch
          + qualityOfLife          // under the floor clamp((amenities − 0.5 × pops) × 2, −20, 0); else the tier's 0 / +3 / +6 / +10 (below)
          − shortagePenalty        // food 25×(1−foodSat); goods 20×(1−goodsSat); luxuries 10×(1−luxSat) for strata with luxuries
          − habitabilityPenalty    // (80 − hab)/4 when hab < 80
          − unemploymentPenalty    // 10 if the cohort has ≥ 0.5 unemployed pops
          − crowdingPenalty        // 15 × max(0, crowding − 1)
          − priceStrain            // Σ over goods and luxuries of 5 × max(0, 1 − priceFactor_c); at most 5
          − taxStrain              // 20 × max(0, taxRate − fairTax)
          + prosperity             // min(5, wealth / (20 × pops))
          + eventMods + party approval
          + socialDividend          // Social Ownership of robots, at most 5
          + machineRights           // synthetics only: 0 / −5 / −15 / −25 by grade
happiness += (happinessTarget − happiness) × 0.1 per day
stabilityTarget = weighted mean happiness (ruler ×2, specialist and synthetic ×1.5, worker ×1, robot 0)
          + jobs (Soldier +1, Administrator +3 each) + Fortress +2 + planet.stability modifiers − 2 while raided
stability += (stabilityTarget − stability) × 0.1 per day
```

`foodSat`, `goodsSat` and `luxSat` are 30-day rolling means of daily satisfaction.

| Stability | Effect |
|---|---|
| < 20 | the colony's pops are displaced (see Migration) |
| < 25 | −25% output; after 30 days the unrest situation starts, which ends in a revolt if nothing stops it |
| > 60 | +5% output |
| > 80 | +10% output |

As built in M11, an unrest revolt costs its colony happiness and stability, not empire influence (`07 D86`). FC1's party approval moves members' happiness by ± (approval − 50) / 5 (`01 §9.4`).

A colony taken in a war gets the **Resistance** situation (GC2, `07 D323`, merged 2026-12-16). Stability under 25 pushes it up and the garrison holds it down. The occupier may rule by garrison, offer an amnesty or crack down. At the top, partisan brigades of the former owner rise on the colony; peace ends it. See [Ground combat](Design-Ground-combat).

### Quality of Life

The player's name for amenities since `07 D317` (Q1 and Q2 merged 2026-12-05, Q3, the names on the screens, 2026-12-07). Content and code keep the word `amenities`. A floor of 0.5 a pop is easy to reach. Gains above it need more per pop as a colony grows:

```
need_k = 0.5 × pops + c_k × pops^1.2        c = 0.10 Comfortable, 0.25 Good, 0.50 Excellent
```

| Tier | Happiness | Job output | Migration pull |
|---|---|---|---|
| Poor (under the floor) | −2 per point missing, at most −20 | × 1 | × 1 |
| Basic | 0 | × 1 | × 1 |
| Comfortable | +3 | × 1.02 | × 1.10 |
| Good | +6 | × 1.05 | × 1.20 |
| Excellent | +10 | × 1.08 | × 1.35 |

The tier is set on the colony's growth day. Capitals, cores, buildings, jobs, civics and works give flat amounts, so they count for more on a small colony. The institution Leisure Society multiplies the part above the floor by 0.85. The governor builds a Light Theatre where a colony is under the floor or where that one building reaches the next tier. A worked table is in `01 §6.5`.

### Migration (`07 D24`, `D26`)

```
border(s, d) = 1     same empire, or a migration treaty between the two (M18a, 2026-11-23; refugees still meet the refugee policy)
             = 0.5   d's immigration is Open
             = 0.25  d's immigration is Selective and the cohort's skill ≥ 0.6 or its species already lives on d; else 0
             = 0     d is Closed, s's emigration is Closed, or s and d are at war
standardPull = clamp(0.5 + 0.5 × livingStandard_d / livingStandard_s, 0.5, 1.5)
attract(d, stratum) = freeJobs_stratum(d) × (0.5 + hab_d/200) × (1 + happiness_d/100) × clamp(1.5 − crowding_d, 0, 1)
                      × border(s, d) × standardPull × qualityOfLifePull_d / (1 + cells(s, d) / 2)²
leavers per 30 days = (0.002 × count + 0.02 × (unemployed + (happiness < 30 ? count : 0))) × (displaced ? 5 : 1)
```

- Every colony recomputes, on its 30-day governor timer, the three most attractive destinations per stratum among the colonies of any empire within 16 cells across open hyperspace, and caches them.
- A cohort whose best cached destination beats its own colony's `attract` by 1.2× sends its leavers in one packet to the best of them, and none while the packet would be under 0.01 pops (`minPacket`, `07 D242`).
- **Displaced** cohorts (colony starving, under bombardment, conquered within 5 years, or stability < 20) leave at ×5, move at a threshold of 1.0, and read the destination's refugee policy (Accept 1, Refuse 0) instead of its immigration policy.
- Policies: immigration Open / Selective / Closed (default Selective), emigration Free / Closed, refugees Accept / Refuse, each with a 1-year lock. Robots never migrate; synthetics do under Citizenship.
- `Resettle { from, to, cohort, count }` moves pops between own colonies for 2 influence per pop, same day, the movers entering at −10 happiness. It is allowed into a halted colony.
- Foreign arrivals keep species, ethics and skill; a species new to the colony creates its cohort. Travel is abstract (same-day arrival). At game start no colony has a free job, so nothing moves until the governor builds one.

### Skill (`07 D27`)

```
skill += (1 − skill) × 0.01 × employedShare × pop.skill_gain     // per 30 days; half the gap closes in ≈ 6 years unmodified
skill −= skill × 0.02 × unemployedShare × pop.skill_decay          // per 30 days
job output × (1 + (0.25 + Σ pop.skill_output) × (skill − 0.5))     // 0.875 at 0, 1.0 at 0.5, 1.125 at 1, unmodified
```

| Source | Effect |
|---|---|
| Public Education (society tier 1) | `pop.skill_gain` +25% |
| Vocational Training (tier 2) | `pop.skill_output` +0.10 |
| Lifelong Learning (tier 3) | `pop.skill_decay` −50% |
| Neural Interfaces (tier 3) | `pop.skill_gain` +50% |
| Education policy | Minimal ×0.75 (free) / Standard (free) / Generous ×1.5 at 0.2 credits per pop per 30 days; 1-year lock |
| School's Teacher job | planet `pop.skill_gain` +25%, +1 amenity |
| Meritocracy civic | `pop.skill_gain` +15%, `pop.skill_output` +0.05 |
| Governor trait Educator | planet `pop.skill_gain` +25% |
| Institutions: Guilds, Schools, Vocational Colleges | `pop.skill_output` +0.05; `pop.skill_gain` +10%; `pop.skill_decay` −20% |
| Genes (`07 D286`) | gifted +25% and slow learners −15% `pop.skill_gain`, scaled by carriers |
| The Athenaeum, a great work, at stage 2 | empire `pop.skill_gain` +10% |
| Synthetics (SY1b) | synthetic cohorts start at 0.75 (`machines.synthSkill`), then learn by the organic rule |

Some later techs add more. Whatever the modifiers, the factor is 1.0 at skill 0.5, so the opening is unchanged.

### Taxation, private wealth and vitality (`07 D28`)

```
G       = 4 × tradeValue produced on the colony        // clerks 8, merchants 16 per pop per 30 days
I       = 1.2 worker, 2.4 specialist, 8.0 ruler         // gross income per pop per 30 days
taxRate ∈ { Low 0.10, Standard 0.25, High 0.40, Punitive 0.60 }      // empire policy, 1-year lock
ledger  += taxRate × (G + Σ I) × collection             // collection = 1 − 0.5 × maxPiracyOnSpoke
wealth  += 0.1 × (1 − taxRate) × (G + Σ I)              // per colony
wealth  −= 0.01 × wealth per 30 days                     // depreciation
fairTax  = 0.25 + Σ tax.tolerance
vitality target = clamp(1 + (fairTax − taxRate), 0.5, 1.2); vitality += (target − vitality) × 0.02 per 30 days   // half-life ≈ 3 years
every job output × vitality; I × vitality
```

- Standard reproduces the opening ledger exactly: the homeworld's `0.25 × (80 + 77.2) = 39.3` is trade value 20 plus pop tax 19.3.
- **Commerce policy** sets what the state's `G` share becomes: Credits (default), Mercantile (0.75 credits + 0.25 unity), Innovation (0.75 credits + 0.25 research). The `I` share is always credits.
- **Private wealth** is spent on private construction on zoned hexes ([Colonies and surfaces](Design-Colonies-and-surfaces#placement-adjacency-and-service-07-d29)), paying each day's draw and any credits in the bill. The **Levy** edict seizes 50% of every colony's wealth for 100 influence and −10 happiness empire-wide for a year. Conquest leaves a colony's wealth as it is (the designed loss of half is not built).
- **Tolerance** (`tax.tolerance`): Fiscal Administration (society tier 1, +0.03), Automated Audit (tier 3, +0.04), the Corporate Charter civic (+0.05, trade value +5%), the institution Fair Levies (+0.05). With all four, Punitive settles at vitality 0.82 instead of 0.65. Several later techs add 0.01 to 0.05 each, and an agitated owners class takes 0.05 or 0.10 away.
- Worked cases: Punitive from day 1 gives 2.4× revenue at first (91 against 38 per 30 days), vitality 0.82 after 3 years and 0.68 after 10. Low from day 1 gives revenue 15, vitality 1.15 after 10 years and private construction at 2.3× the Standard pace.
- **Wealth classes** (FC1, DESIGN 2026-11-18): a colony's private wealth is held 5 / 25 / 70% by workers, specialists and rulers, at a 5% return a month against wages of 2 / 4 / 6 a pop; this sorts cohorts into owners or wage-earners for party politics.

### Civil upkeep per pop

`07 D273` (built 2026-11-21, every empire): each day the ledger charges pops × u(n) ÷ 30 credits, with u(n) = `popUpkeep` × max(0, n − `colonyFree`) × `empire.popUpkeep`; `popUpkeep` is 0.01 credits a pop a month, `colonyFree` 10, and n the planetary colony count. It rises with colonies, not pops, so tall is cheaper than wide. It is credits only, booked on the sprawl expense row and not surcharged by sprawl.

| n (planetary) | 12 | 15 | 20 | 22 | 30 | 36 |
|---|---|---|---|---|---|---|
| u(n), credits a pop a month | 0.02 | 0.05 | 0.10 | 0.12 | 0.20 | 0.26 |

The same decision gates founding on pops ([Colonies and surfaces](Design-Colonies-and-surfaces#founding-by-colony-ship)). Mitigations, multiplicative and clamped at 0.25:

| Source | Entry |
|---|---|
| `bureaucratic_protocols` (tech t1) | popUpkeep −0.10 |
| `planetary_bureaucracy` (tech t2) | colonyPops −0.10, popUpkeep −0.10 |
| `galactic_administration` (tech t3) | colonyPops −0.15, popUpkeep −0.15 |
| Ringworld section 3 | colonyPops −0.15 |
| Matrioshka Brain stage 3 | popUpkeep −0.15 |
| Second Sky, the fourth quadrant | colonyPops −0.10 |
| Topopolis section 6 | colonyPops −0.20 |
| Tabularium stage 2 | popUpkeep −0.10 |
| Institutions Founding Grants; The Thousand Worlds | colonyPops −0.10; popUpkeep −0.10 |
| Civics Environmentalist; Festival Culture | popUpkeep −0.05; +0.05 |
| Some late techs | popUpkeep −0.03 each |
| Ruler trait `centralizer` | colonyPops −0.10, popUpkeep −0.10 |
| Persona `planning` ranks 1/2/3 | colonyPops −0.05 / −0.10 / −0.15 |
| Persona `bureaucracy` ranks 1/2/3 | popUpkeep −0.05 / −0.10 / −0.15 |

The AI takes the same rules with no handicap; only the persona's skills are the player's (DESIGN, 2026-11-21).

### Ethics on cohorts

Cohorts carry an 8-vector, two poles per axis, each axis summing to 1, over Stellaris's eight ethics (`07 D230` call 1) on four axes: Authoritarian–Egalitarian (renamed from Collectivist–Individualist in M15a, merged 2026-11-29, `07 D301` call 6), Militarist–Pacifist, Rationalist–Devout, Cosmopolitan–Nativist. The vector feeds `ethicsMatch` in happiness. FC1's monthly politics day also moves each cohort toward the material bloc of the jobs it works (Mining, Logistics, Researchers, Bureaucracy, Soldiers), its unemployed share back to unaffiliated; that is bloc membership, separate from ethics (`01 §9.4`; details on [Factions and characters](Design-Factions-and-characters)).

**Ethics drift** (M15b, merged 2026-11-30; `07 D301`). Once a month per empire, on its staggered politics day, each cohort's axis moves 0.01 toward its colony's target from lived conditions, then 0.02 of the way toward the empire's ethic point on that axis; promoted and suppressed parties pull and push their pole by 0.02. The eleven conditions (war, peace, other species, raids, research, low stability, war exhaustion, the ruler–worker gap, a universal vote, a Comfortable living standard, no suppressed party) and their leans are content in `government.json` `politics.drift`; the table and the embrace rule are on [Civilisations and species](Design-Civilisations-and-species#ethics-built). Low tax and private robot ownership left the ethic poles for FC1's owners class (`07 D301` call 6).

### Robots and synthetics (built)

Built in SY1 on track M (`07 D289`, the owner's ten calls, 2026-11-25): SY1a (robots, the Assembly Plant, the automation and robot-ownership policies; merged 2026-11-26, save v48) and SY1b (synthetics, machine rights, upgrades, the AI and UI, the Uprising's draw; merged 2026-11-27, save v49). Machine cohorts are keyed by their maker's empire id, so captured machines keep it and serve the new owner's policies. Every name is a placeholder for the owner.

| | Robots (`robot`, index 3) | Synthetics (`synthetic`, index 4) |
|---|---|---|
| What | non-sapient labour; count for housing, crowding and amenities | sapient machines, after the `synthetic_minds` tech (physics · computing · tier 4) |
| Jobs | only worker jobs flagged `robot: true` (farmer, miner, technician, gas extractor, rare miner, depot worker, crew); never clerk or soldier | worker and specialist jobs (ruler jobs under Citizenship); never robot-flagged jobs |
| Basket per 30 days | energy 0.5, alloys 0.05; no food | energy 1.0, goods 0.25 |
| Income | 1.2, routed by the ownership policy | 1.8 |
| Skill | fixed at 0.5 | 0.75 at assembly, then learnt by working |
| Happiness and politics | none (happiness weight 0) | happiness weight 1.5; a voice under Citizenship |
| Births, wear | no births; wear 0.003 per 30 days, × 5 after 90 days unpowered | no births; wear 0.002 |
| Migration | none; `Resettle` at 0.5 influence a machine | by the rights grade |

- **Output** of machine-held jobs is × `(1 + machine.output) × esat`, so an unpowered robot idles in proportion (`07 D289` SY1a, code fact 3). A job shared by organics and machines works at the employment-weighted mean skill of all who fill it.
- **Exemptions:** machines pay no per-pop civil upkeep (`07 D273`) and do not count toward the founding gate or the politics cohorts, except that synthetics under Citizenship count as specialists for wage and vote (`07 D289` SY1b).
- **The Assembly Plant** (tech `robotic_workforce`, engineering · industry · tier 2): 150 alloys and 20 components, 180 days, 2 credits upkeep as built, 2 Assembler jobs (specialist). An Assembler draws 2 alloys and 0.5 components per 30 days and makes 0.25 robots per 30 days, only while its colony has an open robot job; once `synthetic_minds` is known and the grade is Servitude or higher, with no robot job open, it makes 0.15 synthetics per 30 days at 1 component each. No machine is made into unemployment. The governor builds a plant after 3 open robot-eligible jobs for 90 days with the market's energy not in deficit.
- **`UpgradeRobots { colony, count }`** turns robots into synthetics at 1 component each.

**Three policy groups** (the owner's own rules on calls 3 and 5 made two of them):

| Group | Grades (default in bold) | Lock | Effect |
|---|---|---|---|
| `machine_rights` | Outlawed, Servitude, **Limited rights**, Citizenship | 5 years; moving up ignores it | synthetics' happiness −25 / −15 / −5 / 0; `machine.output` −0.10 / +0.10 / 0 / 0; AI exposure 0 / +0.5 / 0 / −0.5. Outlawed makes no synthetics and reverts 10% of them to robots per 30 days; Servitude routes their income as robots', sets goods × 0, allows no movement; Citizenship gives ruler jobs, migration, luxuries 0.1 and a voice |
| `automation` | **Assisted**, Labour Protection, Full Automation | 1 year | Assisted: robots take what organics leave. Labour Protection: robots capped at 25% of flagged jobs, plants idle while organics are unemployed. Full Automation: robots first in flagged jobs, displacing organic workers into unemployment; `machine.output` +0.05 |
| `robot_ownership` | **Owners**, State, Social Ownership | 1 year | where the robot income `R` goes: Owners taxes it and adds the rest to private wealth as any income; State takes it whole into the ledger; Social Ownership taxes it and pays the rest as a dividend that adds happiness (at most 5) and cuts the unemployment penalty by `d / dividendRef` |

- **Politics:** demand rows that count only for empires holding machines. Rationalist wants rights not Outlawed and Devout Outlawed or Servitude; after M15a, Authoritarian demands state robots, Egalitarian social robots, and the owners class private robots (`07 D301` M15a). Labour maps to FC1's wage-earners class and Rentiers to owners (DESIGN, 2026-11-26).
- **Opinion:** Citizenship +5 with Rationalist and Cosmopolitan empires; Outlawed −10 with Rationalist ones; Labour Protection +5 with Egalitarian ones (after M15a).
- **The AI** takes a grade by personality (industrialist and militarist Servitude, expansionist and trader Limited rights, scholar Citizenship); a Devout-ruled AI takes Outlawed; an Egalitarian-ruled AI owns its robots socially and never automates fully, and an Authoritarian-ruled one owns them by the state (`07 D301` M15a). Any AI leaves Full Automation once idle workers pass 10% of its workers.
- **M20's Machine Uprising** draws its colonies from `pops::synth_colonies`: colonies with at least 1 synthetic pop, highest synthetic share first, never the capital, at most 15% of the empire's colonies; robots never rise ([Events and crises](Design-Events-and-crises)).
- **The Synthetic ascension path** (`07 D289 §6`, three projects converting organics into synthetics) is designed and not built; it comes with the ascension paths' milestone after SY1.
- **RTS and TB:** assembly, wear and reverting run daily inside the pops step; the grades, `UpgradeRobots` and `Resettle` are commands; both modes alike.

<a id="genemodding-designed"></a>

### Genemodding

The owner's gene-pool model (`07 D286`, 2026-11-23), "except less restrictive" than RimWorld's genetics. GM1, the gene pool, merged on 2026-12-09 (save 82). GM-L, lifespans, merged on 2026-12-14 (save 85). GM2 to GM4 are designed and not built. Every name is a placeholder. The numbers below are in `genes.json`.

**Built (GM1):**

- **The gene pool.** Each people in an empire has one pool: its founding traits at 100% plus the genes added to it. Each gene has a **share**, the fraction of that people's pops in the empire who carry it, and its effect scales with the share. At 99.5% it is fixed at 100%. Carriers are not split into separate cohorts, so genemodding never adds a cohort. A gene or a founding trait can be bred out the same way.
- **How it spreads**, settled once a month per empire: `share += (1 − share) × (births × reach + edit)`. `reach` is 0.25 + 0.15 for each Genetics Lab, up to 5 labs and 1.0. `edit` is 0 / 0.02 / 0.04 for funding Off / Standard / Intensive, which costs 0 / 0.01 / 0.03 research per pop of that people a month. Immigrants bring their own pool's shares. A pool whose people have had no pops for 10 years is dropped.
- **Cost.** Inserting a gene is a project of at least 120 days costing `400 × points × (1 + 0.012 × techsKnown) × 1.5^over` research. `over` is how far the sum of positive traits exceeds the baseline: 2 points, plus what the negative traits give back, plus 1 from each of `gene_tailoring` and `clade_engineering`. A negative trait costs a flat 200. Removing one is priced as inserting a positive.
- **Upkeep.** Ten traits carry upkeep, in food, goods or energy a pop, scaled by the share. Founding traits cost nothing.
- **Access.** `genome_mapping` (society, tier 3) opens the pool, 2 genes and the Genetics Lab (one Researcher). `gene_tailoring` (tier 4) and `clade_engineering` (tier 6) add 2 genes each, 6 in all.
- **Traits.** `species.json` has 23. Ten can only be added as genes, and one belongs to a crisis. Four of the genes move habitability: cryophile, xerophile and hydrophile +20 on cold, dry and wet worlds, and extremophile +15 on domes and habitats.
- **The screen** is the Genetics tab.

**Built (GM-L, lifespans).** People live 120 years at base and old age starts at 100, the owner's reading of 22nd-century medicine. Six techs together add 105 years to leaders and rulers. The gene for long life adds 30 years and the one for short life takes 20. With Immortality Protocols a ruler can be cloned.

**Designed, not built:**

| Phase | Contents |
|---|---|
| GM2 Risk and politics | A pool over its baseline rolls once a year, at 1% per point over, for an Unstable Genome. A genetic stance policy (Banned, Therapeutic, Directed, Unbound) and party demands on it |
| GM3 The persona | The persona's own genome on the same rule: a gene takes hold at 100% after a procedure, children inherit it and clones keep it |
| GM4 The Biological path | Three special projects and a capstone, the **Worldseed**, a great work that makes barren worlds near it settle as surface colonies. Biological combines with Psionic; Synthetic excludes it ([Megastructures](Design-Megastructures)) |

### RTS and TB

Every rule above runs inside the daily tick (or its 5-day stagger) and every player lever (policies, Resettle, HaltGrowth, the Levy) is a Command applied at a tick boundary, so both modes behave alike; TB resolves the same days over a turn.

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Quality of Life | Amenities become Quality of Life: a floor of 0.5 a pop, then Comfortable, Good and Excellent tiers needing 0.5·pops + c·pops^1.2 (c 0.10/0.25/0.50), giving happiness +3/+6/+10, output +2/+5/+8% and migration pull ×1.10/1.20/1.35; governors build for the next tier | 2026-12-05 (built 2026-12-05 to 2026-12-07) | `07 D317`, the owner |
| Pop model | Fractional cohorts | 2026-11-01 (confirmed 2026-11-13) | `07 D14` |
| Beyond Stellaris | Births and deaths as two flows, housing as a soft ceiling, price-elastic baskets, skill, gravity migration; wages and age bins deferred to 1.0 | 2026-11-02 | `07 D24` |
| Cross-empire migration | Border factor from immigration, emigration and refugee policies; living-standard pull; displaced cohorts; Resettle | 2026-11-02 | `07 D26` |
| Skill modifiers | Three keys, four techs, Education policy, School and Teacher, Meritocracy, a perk, 1.0 hooks | 2026-11-02 | `07 D27` |
| Taxation | Tax on gross commerce and incomes, commerce policy, private wealth, vitality, `taxStrain`, Levy | 2026-11-02 | `07 D28` |
| M4b calls | Wealth accrues per colony; numbers corrected to the measured run (settling at ≈ 1.04 × housing) | 2026-11-03 | `07 D33` |
| Revolt cost | An unrest revolt costs local happiness and stability, not empire influence | 2026-11-14 | `07 D86` |
| Eight ethics | Stellaris's eight ethics, replacing the four-axis model, in 1.0 | 2026-11-16 | `07 D230` |
| HP1 stagger | Pop growth and happiness per colony every 5 days at 5 days' rates; jobs stay daily (replaces daily growth and happiness) | 2026-11-17 | `07 D175` |
| Migrant packets | One packet to the best destination, minimum 0.01 pops (replaces a daily three-way split) | 2026-11-18 | `07 D242` |
| Factions on cohorts | Parties from ethic poles plus material blocs and wealth classes (FC1) | 2026-11-18 | `07 D241`, `D214` |
| Halt growth | A command for player and AI; AI food-halt parameters | 2026-11-19 | `07 D264` |
| Job order | Producers fill ahead of their consumers | 2026-11-20 | `07 D266` |
| Empire size paced by pops | Per-pop civil upkeep rising past ten planetary colonies, with mitigations; same rules for the AI | 2026-11-21 | `07 D273` |
| Genemodding | A gene pool per species in an empire (shares rising with births and research, cost climbing over the baseline, per-trait upkeep), the persona's genome, a genetic stance policy, the Biological path and the Worldseed | 2026-11-23 (GM1 built 2026-12-09, GM-L 2026-12-14) | `07 D286` |
| Robots and synthetics | Two machine strata keyed by maker; the Assembly Plant building only for open jobs; four machine-rights grades; automation and robot-ownership policies (the owner's own rules); the Uprising drawn from colonies with synthetics | 2026-11-25 (built 2026-11-26/27) | `07 D289` |
| M15 ethics and drift | Authoritarian–Egalitarian by lived conditions, the old poles mapped by meaning, drift monthly per empire | 2026-11-29 (built 2026-11-29/30) | `07 D301` |
| Job priorities | Player-set priorities, empire-wide with colony overrides, four levels, every job normal by default; the AI keeps the defaults until `D308` | 2026-11-30 (built 2026-12-01) | `07 D307` |
| Lifespans | Old age from 100, up to 105 more years for leaders through techs, ruler cloning late | 2026-12-09, 2026-12-13 (built 2026-12-14) | DESIGN, `07 D286` |
| Partisans | A Resistance situation and partisan brigades in colonies taken in a war, while the war lasts | 2026-12-16 | `07 D323` |

## Not yet built or still open

- **Genemodding, the rest** (`07 D286`): GM2 (risk and the stance policy), GM3 (the persona's genome) and GM4 (the Biological path and the Worldseed). The names are the owner's.
- **Robots and synthetics, the rest:** the Synthetic ascension path (`07 D289 §6`); whether it combines with Psionic, whether Citizenship's synthetics may lead parties or stand in elections, and the names, all the owner's (`§12`).
- **The AI's use of job priorities** is `07 D308`'s job-priority lever, not built.
- **Wages** (jobs paying credits per pop, floating with vacancies) and **age bins** per cohort (`07 D24`).
- A slave stratum, and migration routed through the inbound ring instead of same-day arrival.
- A per-colony tax override.

## Discrepancies noted

None.

## Sources

- 01 §6 Pops, strata, jobs: §6.2, §6.3, §6.4, §6.5, §6.6, §6.8
- 01 §7.9 Taxation, private wealth and vitality, §7.3 Jobs
- 01 §9.3 Ethics and drift, §9.4 Factions, §9.5 Government, civics, policies, edicts
- 07 decisions: `D14`, `D24`, `D26`, `D27`, `D28`, `D33`, `D86`, `D175`, `D214`, `D230`, `D241`, `D242`, `D264`, `D266`, `D273`, `D285`, `D286`, `D289`, `D301`, `D307`, `D308`, `D313`, `D317`, `D322`, `D323`
- 09 §1, §2, §3 (rationale for D26–D28)
- 17 §0 The owner's calls
- 19 §3 Macro layer
- 05 milestones (M4b, M15, SY1), 00 status, DESIGN tracker (Pillars: Genemodding, Robots and synthetics; change log)
- 23 UX pass §8 (the D307 controls)

## Related pages

- [Overview](Overview)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Economy and resources](Design-Economy-and-resources)
- [Trade and logistics](Design-Trade-and-logistics)
- [Factions and characters](Design-Factions-and-characters)
- [Civilisations and species](Design-Civilisations-and-species)
- [Progression](Design-Progression)
- [Events and crises](Design-Events-and-crises)
- [Starbases](Design-Starbases)
- [Megastructures](Design-Megastructures)


---

# Starbases

**Status:** built, as of 2026-12-21. Starbases as colonies, sizes and physical logistics in M8b (`07 D39`, `D40`); capture in M10 (`07 D113`, fixed by `D149`); the Starsector-style station of sections in ST1 (`07 D284`, `05 ST1`), merged into main on 2026-11-24 with save v43 (`00-status.md`); crew training and hiring in CR1–CR6 (`07 D320`, 2026-12-13 to 15).

Every claimed system holds one starbase, and every starbase is a small colony with its own market, housing and crew. The starbase is the claim: a system belongs to whoever owns its starbase. Its size, from 1 to 8, scales everything it does (hull, yard, docking, storage, sensors, supply, repair, freight, security, upkeep), and the larger sizes are unlocked by general construction techs. Its guns come from a separately built station of sections. Nothing reaches a starbase except by shipment, and a base fed from its own system earns a self-sufficiency bonus.

## How it works

### A starbase is a small colony

- It is its own body row (kind `starbase`, class `starbase`, parent the star) at the starbase orbit, surveyed by every empire (`07 D40`).
- It has a one-ring deck surface of seven hexes that takes no district and no building; the core `starbase_core` gives nothing; the size row's housing and crew jobs are added in the surface fold. No governor and no expedition run on it (`07 D40`).
- **Crew jobs** are worker jobs (`crew`) that make no goods; since CR1 each trains 60 naval crew a month (`07 D320`). The yard, repair and upgrades run at `50% + 50% × filled / jobs`. Crew pops consume like habitat pops and arrive by migration.
- Starbase colonies count as colonies for claims, supply and migration, and for their system's sprawl through their pops and districts only (not the colony term), but not toward the era gates' colony counts or victory (`07 D39`, `D40`). The founding gate of `07 D273` counts planetary colonies, starbases aside.
- There are no modules and no buildings on an empire starbase (`07 D39`).

### The claim and founding

| Route | Cost | Result |
|---|---|---|
| `FoundStarbase` from a colony in a system with no starbase | 100 alloys + 75 influence, 90 days; the influence at the order, the alloys from the founding colony's own market (`07 D40`) | a size-1 starbase; 1 worker pop moves from that colony to the crew on completion; refused while another founding runs in the system |
| A colony ship aimed at the star of an unclaimed system | 75 influence on arrival (checked at the order and again on arrival) | a size-1 starbase colony; the ship is consumed, its pop becomes the crew and its cargo the starbase market's stock |
| A colony ship founding a planetary colony in an unclaimed system | 75 influence | the colony and its size-1 starbase together |

A system without a starbase is unclaimed. Outposts and the construction ship's claim are gone (`07 D39`). A pirate base is a starbase row without a colony and adds no freight or docking (`07 D40`).

### Sizes

| Size | Name | Unlocked by | Upgrade cost | Days | Hull | Yard (largest class, slots) | Docking | Storage | Sensor | Supply range | Repair /day | Freight | Housing, crew jobs | Security | Upkeep /30 d |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Outpost | founding | (founding) | 90 | 1,000 | civilian, 1 | 7 | 250 | 1 | 1 | 1.5% | 25 | 2, 1 | 0.25 | 1 cr, 1 alloy, 0.5 fuel |
| 2 | Station | Industrial Automation (tier 0, known at start) | 200 alloys, 20 parts | 120 | 3,000 | frigate, 1 | 14 | 500 | 2 | 2 | 2% | 100 | 4, 2 | 0.58 | 5 cr, 2 alloys, 1 fuel |
| 3 | Starport | Assembly Robotics (tier 1) | 350 alloys, 40 parts | 180 | 5,000 | destroyer, 2 | 21 | 750 | 2 | 3 | 2.5% | 150 | 6, 3 | 0.94 | 7 cr, 3 alloys, 1.5 fuel |
| 4 | Keep | Orbital Habitation (tier 2) and Era II | 500 alloys, 60 parts | 240 | 8,000 | cruiser, 2 | 28 | 1,000 | 3 | 4 | 3% | 200 | 8, 4 | 1.32 | 9 cr, 4 alloys, 2 fuel, 0.5 parts |
| 5 | Bastion | Fortified Installations (tier 2) | 800 alloys, 100 parts | 300 | 12,000 | capital, 3 | 35 | 1,500 | 3 | 4 | 3.5% | 250 | 10, 5 | 1.72 | 11 cr, 5 alloys, 2.5 fuel, 1 parts |
| 6 | Fortress | Molecular Fabrication (tier 3) and Era III | 1,200 alloys, 150 parts | 360 | 16,000 | super-capital, 3 | 42 | 2,000 | 4 | 5 | 4% | 300 | 12, 6 | 2.15 | 14 cr, 6 alloys, 3 fuel, 1.5 parts |
| 7 | Citadel | Planetary Defense Grid (tier 3) | 1,800 alloys, 220 parts | 420 | 22,000 | super-capital, 4 | 49 | 3,000 | 4 | 5 | 4.5% | 350 | 14, 7 | 2.59 | 17 cr, 7 alloys, 3.5 fuel, 2 parts |
| 8 | Bulwark | Arcology Design (tier 3) | 2,500 alloys, 300 parts | 480 | 30,000 | super-capital, 5 | 56 | 4,000 | 5 | 6 | 5% | 400 | 16, 8 | 3.06 | 20 cr, 8 alloys, 4 fuel, 2.5 parts |

Each size is one row of `starbases.json`. Costs and days, the station's below included, are the 300-year base and scale with the game's length (`07 D322`; `data/pace.json`). Until ST1 the table also had a Batteries column (0, 0, 1, 2, 3, 4, 6 and 8 mounts of the mass accelerator from size 1 to 8; `07 D40`); ST1 removed it, and a starbase's guns are now its station's sections (below, `07 D284`). Reading the columns:

| Column | Meaning |
|---|---|
| Yard | builds civilian hulls (colony ships included) at every size and military hulls up to the named class, with that many constructions in parallel; ships past the slots are accepted and wait; pirate hulls never; one upgrade at a time (`07 D40`) |
| Docking | the starbase's fleet capacity (×3.5 since `07 D290 §12`), the capital's also 16 + tech: past it, its supported fleets pay +2% ship upkeep a ship over, repair slower and fight at lower readiness (no hard stop). A Fleet Drydock adds 12 docking, a yard slot and hulls up to capital at its starbase (CR6, [Megastructures](Design-Megastructures#cr6s-military-works-07-d320)) |
| Storage | the stock capacity of the starbase's own market |
| Sensor, supply range | in jumps of 2 cells each |
| Repair | share of hull and armour restored per day to docked ships, paid at 1 alloy per 100 points from the starbase market, as far as its alloys pay; a damaged starbase mends its own hull the same way (`07 D40`) |
| Freight | adds to the empire's freight capacity |
| Security | the starbase term of the piracy formula |
| Upkeep | credits to the ledger plus commodities drawn daily at 1/30 from the starbase's own market; a base short of a commodity runs its yard, repair and upgrades at half rate and shows the shortage |

A trade hub needs an own starbase of size 2 or more (`07 D40`). The opening's home Station is size 2 with no crew at start; its two crew jobs fill from the domes in the first days, so the home yard builds at half rate until then (`07 D40`).

### Physical logistics: nothing teleports (`07 D39`)

- Every construction (a starbase's founding or upgrade, a ship in a yard, a station, a habitat) draws its daily bill only from the markets of its own system. The order needs an own starbase in the system, so stations and habitats in unclaimed systems are gone.
- The bill is posted as construction demand on the system's starbase market, at least its daily draw (`07 D40`), so the trade solver imports what the system lacks like any other demand, with freight, transit days and piracy exposure. In-system markets ship to the starbase market in 1 day.
- Progress each day is limited by what is in stock; a construction whose market is short reads its share built and what it still needs, such as "42% Built, Needs 7.10M More Alloys" (the commodity it is shortest of, in days of its own use). It gives days left only while its market holds the rest of the bill (TU2). The order is accepted without the materials present.
- Construction is never carried by the construction ship. The ledger (credits, influence, unity, research) stays an empire number; only commodities are physical.
- Stations deliver their output to the system's starbase market, which offers it on to the system's colonies by in-system shipment.
- **The starbase market is the system's depot** (`07 D40`): it offers its stock above its own reserve, takes no push and pushes nothing; what reaches it is pulled to the deficits by need.
- Fuel and alloys reach a starbase only by shipment. Docked fleets top up from its fuel, and its market demands the docked fleets' use so the solver stocks it (`07 D40`). It orders at least 20 refined fuel for visiting fleets, whatever its use (`fuelReserve`, `07 D332`).

### Self-sufficiency

Each starbase keeps a rolling 90-day count, in three 30-day buckets, of the units of its upkeep and construction commodities (alloys, parts, fuel, food, goods) that reached its market from its own system against those imported. With the local share `r`, the starbase gains

```
bonus = 25% × clamp((r − 0.5) / 0.25, 0, 1)
```

to build and upgrade speed, the core's and sections' hull and damage, and the same share off its credit and commodity upkeep: nothing at half or less, the full bonus from 75% local. Imports pay only what the trade network already charges and are never otherwise penalised. The bonus is a colony-scoped `starbase.local` modifier row with its breakdown in the tooltip. Units are counted at dispatch with the amount that will land; stations' deliveries and local output count as local; no units gives no bonus (`07 D40`). The home system earns the full bonus on the Station's first turn, which takes its upkeep from 5 to 3.75 credits (`07 D40`).

### Supply and docking

A fleet is in supply within its supply range of a friendly starbase: readiness +10 per 30 days (to 100). Out of supply: no refuel, no repair, readiness −5 per 30 days. Docked means at an own starbase in the system. A starbase also sells the persona's own fleet fuel, repairs and readiness when it belongs to another empire that trades with the persona ([factions-and-characters.md](Design-Factions-and-characters)). A docked fleet also takes on crew from the empire's reserve, up to its whole need in 30 days, and contract crew can be hired from the starbase's own pool, 250 a pop of the owner's colonies in the system (`07 D320`; see [ships-and-fleets.md](Design-Ships-and-fleets)). The supply bits are rebuilt with the trade network rather than rechecked daily against fuel stock (`07 D40`).

### Combat and capture

- A starbase fights as its core (hull from its size, no armour or shields) plus its station's standing sections (below). The self-sufficiency bonus raises the core's maximum hull and the damage it deals (as readiness `100 × (1 + bonus)`) (`07 D40`), and since ST1 the sections' hull and weapon damage too (`07 D284`).
- **Capture** (`07 D113`, as fixed by `D149`): a starbase at hull 0 in a battle with an empire at war with its owner passes to that empire, with its system and its starbase colony, recorded as an occupation, with hull reset to 10%. It passes only once no armed ship hostile to the captor still fights in the battle; until then it stays in the fight at one hull point. Other colonies in the system still need an invasion. Pirates destroy a base at 0 instead.
- **Retreat at capture** (ST1, `07 D284` call 3): every fleet of the old owner in the system takes the emergency jump to its nearest own system on the same tick (`diplomacy::retreat_from`). The station's sections are kept with their lineage and damage, and its commander leaves the post and stays with the old owner (DESIGN, ST1's autonomous call 3).
- **Charges** (`07 D325`): a starbase whose owner laid charges falls bare. Its buildings, its sections and the system's stations are wrecked, and its hull, size and stores pass to the captor.
- A starbase colony cannot be invaded; it changes hands only by capture (`07 D40`, `D113`).

### Holdings (persona-owned)

A **holding** (`07 D30`) is owned by the persona, not an empire starbase; as built it is a row of its own table (`Holdings`). As designed in `01 §10.4`: built at a free orbit by the persona's construction ship (150 alloys + 20 parts, 90 days) or leased at an empire's starbase (50 credits per 30 days, reputation ≥ 30); tiers 1–3 with 2 / 4 / 6 modules (upgrades 200 / 500 alloys); modules Hangar (stores ships, fleet cap +2), Warehouse (cargo 500 units), Workshop (repair 10% per day while docked, refit), Barracks (hire crew and armies), Trade Post (sell cargo with no tariff), Comms (+1 sensor range), Battery (defence). Pirates raid an undefended holding by the piracy rule. As built in M12a (`07 D133`): holdings in systems that are unowned, the persona's or where it is favoured, with the Warehouse (400 credits, 500 units) and Trade Post (600 credits) modules only, each ready 90 days from its order; a raider at the holding's system with no armed persona fleet there takes the piracy share a day.

### Stations of sections (built, ST1)

The owner's calls of 2026-11-23 moved starbases toward Starsector's stations (`07 D284`). The size ladder keeps docking, storage, yard, supply range, sensor, repair, freight, crew, security and upkeep (call 1 A). The guns left the table and became a separately built **station** that fights as a body of sections. Track M built it as ST1, merged on 2026-11-24 with save v43 and +892 lines of Rust (`00-status.md`, `07 D284`'s as-built notes).

**Tiers** are a `stations` block in `starbases.json`, not a separate file (a deviation the spec session accepted, `07 D284`):

| Tier | Available from | Cost | Days | Section mounts |
|---|---|---|---|---|
| 1 | size 2 | 150 alloys + 20 components | 120 | 2 |
| 2 | size 4 | 400 alloys + 60 components | 240 | 4 |
| 3 | size 6 | 900 alloys + 140 components | 360 | 6 |

- **The core.** The size table's hull stays as the starbase's own hull, so capture and the self-sufficiency bonus keep their meaning. A size-1 starbase, or one with no station, fights as the bare core (`07 D284`).
- **Sections.** Six kinds: Forge, Line and Lumen (the core lineages of `13 §3`), each as a weapon section or a defence section, chosen per mount so one station can mix them (call 2 A). Each costs 40 alloys + 10 components, takes 60 days and has an upkeep of 0.5 credits + 0.25 alloys per 30 days. Defence sections carry heavy hull and armour (Forge), armour and shields (Line) or shields (Lumen). While any defence section stands, the core takes `coreShare` (0.5) of a hit (`07 D284`).
- **Weapons.** At ST1's tuning round the weapon sections carried two mass accelerators (Forge), two mass accelerators (Line), and a particle lance and a heavy laser (Lumen) (`07 D284`). The content file now gives the Line weapon section a mass accelerator and a particle beam and the Lumen one a particle beam and a heavy laser, and its `stations.dealt` factors are all 1: the combat rework's CW1 made the factor neutral (DESIGN, 2026-11-29; `docs/24 §6.2`).
- **Orders.** Tiers and sections are constructions (`Work::Tier`, `Work::Section`) drawn from the starbase market under local sourcing. `starbase::station_ok` checks the order: the tier its size allows, a section on a mount the tier has, and one tier and one section per mount under way at a time (`07 D284`).
- **The fight.** In the fast resolver the core and each standing section are units; a section's armour and shields wear in a battle as a ship's do. In the tactical engine the sections are fixed, separately targetable bodies around the core. The core's half damage is one flag pair (`guard`, `guarded`) in `crates/tactics` (`07 D284`).
- **Repair.** The starbase repair pass rebuilds sections, a destroyed one included, at the core's rate and paid in alloys; shields regenerate at the ships' 10% a day (`07 D284`).
- **Commander.** `Command::StationCommander` takes an own hired officer, admiral or governor serving nothing else (call 4 A). The effect is skill × `officerDamage`: an officer or admiral adds it to the sections' damage, a governor adds half of it to their rebuild rate. One character cannot command a station and a ship at once (`07 D284`).
- **The Belt Redoubt.** The great work keeps adding its battery weapons to the core, since its batteries are a structure, not the size table's (DESIGN, ST1's autonomous call 2). See [Megastructures](Design-Megastructures).
- **AI.** `ai::stations` makes one order a plan, with nothing of its own in flight, at its largest starbases: the tier their size allows, else a section on the first empty mount, in the lineage most of its warships are, weapon and defence by turns, within the month's margin (`07 D284`).
- **Save.** v43. `starbase::migrate` gives an older save's starbases the tier their size allows and Line weapon sections for the batteries their size had, up to its mounts. New games' starbases get the tier of their founding size, so the home Station opens at tier 1 with no sections and `01 §3`'s opening keeps its numbers (`07 D284`).
- **UI.** The starbase panel has a station line (mounts with lineage, role and hull; the core's share), and, right under its name, the commander's plate (face, class, level; what they change on the hover; a click opens the list of who can take the post). Upkeep includes the sections (`07 D284`). The next tier and the sections for a free mount are on the build list under Station.
- **The build list (2026-12-21, the owner: "Yes, build it"):** under the starbase's name, size, yard and free slots stand four bars: Civilian Ships, Warships (by class), Station and Great Works (by scale), each with how many can be built. An entry has a line on what it is for, its cost, its days and its key, and says when the market here is short of a material. What can't be built yet folds behind one "Not Yet" line and says what it needs. The rules are the sim's own (`build::starbase_ok`), in both time modes.
- **Tuning.** The target was that each tier's calibration fleet wins 40–70% and loses at least 30% of its hulls when it wins (DESIGN, 2026-11-24). Over 500 seeds (win rate tactical / resolver; the fleet's losses in its wins):

| Station | Matchup fleet | Win | Losses in wins |
|---|---|---|---|
| size 2 | 6 corvettes | 46% / 51% | 41% |
| size 4 | 4 destroyers + 1 cruiser | 40% / 34% | 35% |
| size 6 | 3 cruisers + 1 battleship | 55% / 51% | 14.5% |

The spec session accepted size 6's measured loss: the four-ship fleet withdraws at 20% losses, so one lost ship usually turns a win into a withdrawal (`07 D284`, DESIGN 2026-11-24). These figures predate the combat rework's recalibrations (CW1 to CW8 and HB1, `docs/24`). Since CW6 a battle with a defending starbase has no time limit, and the size-6 matchup is one of the four calibration rows carried outside the 23 / 22 bounds, 0.2 points over on losses (HB1, 2026-12-17; see [combat.md](Design-Combat)).
- **AI cores** are not station items: they go to the tech tree (a researchable tech improving characters' efficiency) and to the synthetic ascension (`07 D284` call 5).

### RTS and TB

Founding, upgrades, ship orders and colony-ship claims are Commands applied at tick boundaries. Commodity upkeep is drawn inside the existing per-colony market pass, and the only per-starbase work outside constructions is the heap timer of its 30-day turn (`07 D40`), so both modes behave alike. Station tiers, sections and the commander change by Command at tick boundaries; capture and the retreat happen inside the combat tick (`07 D284`, `05 ST1`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Basebuilding | Persona holdings with modules, a raid stance, a building item slot | 2026-11-02 | `07 D30` |
| Starbase redesign | No modules and no starbase-only techs; 8 sizes unlocked by construction techs; one table scaling with size; freight plus a local bonus of up to 25%; the starbase as a small colony and the claim; colony ships built only in a starbase's system; nothing moves without a shipment (replaces M8's tiers, modules, buildings and outposts) | 2026-11-08 | `07 D39` |
| M8b calls | Starbase body and deck; crew jobs gating the rate; founding and colony-ship claims; batteries with no armour or shields; repairs paid in alloys; the starbase market as depot; self-sufficiency counted at dispatch | 2026-11-09 | `07 D40` |
| Capture | A starbase at hull 0 passes to the hostile empire at 10% hull | 2026-11-14 | `07 D113` |
| Capture waits for defenders | Capture only once no armed hostile ship still fights in the battle (fixes the ping-pong of `D157`) | 2026-11-16 | `07 D149` |
| Holdings as built | Warehouse and Trade Post only; leasing, the other modules and the tier-3 upgrade not built | 2026-11-15 | `07 D133` |
| Stations on Starsector's model | The size ladder keeps the services; batteries become a station of sections in Forge, Line or Lumen, mixed per section; capture stays and the loser's fleets in the system retreat; an officer or governor commands; AI cores to the tech tree and synthetic ascension | 2026-11-23 | `07 D284` |
| ST1 placed | On track M after M19c, then M20 | 2026-11-23 | DESIGN change log, `07 D284` |
| ST1's build calls | Starbases get the tier their size allows, with Line weapon sections up to their old battery count; the Belt Redoubt keeps adding batteries to the core; a captured station's commander stays with the old owner | 2026-11-23 | DESIGN change log, `07 D284` |
| ST1's tuning | Each tier's matchup fleet wins about 40–70% and loses at least 30% of its hulls in wins; the resolver gains a per-target-class factor on a station's shots (`stations.dealt`); size 6 accepted at 14.5% losses | 2026-11-24 | DESIGN change log, `07 D284` |
| ST1 merged | Stations of sections, save v43 | 2026-11-24 | `00-status.md` |
| Station factor neutral | CW1 sets `stations.dealt` to 1 for every class (it now scales expected hits, not their size) | 2026-11-29 | DESIGN change log, `docs/24 §6.2` |

## Not yet built or still open

- **The station numbers** (tiers, section costs, the 50% core protection, commander effects) were the implementer session's proposals; the owner may overturn any (`07 D284`). DESIGN's list of ST1's autonomous calls stands for her review.
- **Holdings**: leasing, the Hangar, Workshop, Barracks, Comms and Battery modules, and the tier-3 upgrade into a starbase colony are not built (`07 D133`).
- **AI cores** as a researchable tech and as synthetic-ascension persona cores belong to the tech tree (`07 D278`) and the synthetic-ascension scope, not yet built.
- **A 3D model that grows.** The owner accepted a starbase model with eight sizes and its built sections, for the outliner, the starbase panel and the system view (2026-12-05, DESIGN change log). It is SD6 of `docs/31`, built on 2026-12-23 for the system view, the colony list, the build list and the starbase panel (`docs/41 §9`), and since 2026-12-24 for the banner of a starbase's or a habitat's own window. It turns, and its dish and rings turn on their own. In battles it is the same model since 2026-12-24, with turrets that turn to their marks (`docs/41 §9`; approved by the owner on that day). On Low and in the browser a starbase is still a sprite.
- `07 D40` is among the M-calls DESIGN lists as open for the owner's review.

## Discrepancies noted

None known.

## Sources

- 01 §10.4 Starbases, §10.3 Combat resolution, §10.1 Hulls, §4.2 Interstellar exploration
- 07 D39, 07 D40, 07 D284; also `D30`, `D113`, `D133`, `D149`, `D157`, `D273` in the same file
- 09 §5 Starsector-style basebuilding
- 13 §3 Design lineages, species and civics
- 05 milestones (M8b, M10, ST1), 00 status (ST1's merge), DESIGN tracker (ST1's calls and tuning, CW1's calibration)
- 24 The combat rework (§6.2, CW1's calibration)
- `data/content/starbases.json` (sizes and the `stations` block)

## Related pages

- [Overview](Overview)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Trade and logistics](Design-Trade-and-logistics)
- [Economy and resources](Design-Economy-and-resources)
- [Ships and fleets](Design-Ships-and-fleets)
- [Combat](Design-Combat)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Factions and characters](Design-Factions-and-characters)
- [Megastructures](Design-Megastructures)
- [Starts and exploration](Design-Starts-and-exploration)


---

# Economy and resources

**Status:** built, as of 2026-12-21. The resource model shipped in E1 (merged 2026-11-14); the governor and AI economic governance in M9, the economy balance pass and the later balance rulings (`07 D100`–`D109`, `D162`, `D237`, `D264`, `D273`, `D274`); piracy at scale (`07 D291`, merged 2026-11-26), gas as a limit on navies (`07 D299`, merged 2026-11-29 and 2026-11-30) and job priorities (`07 D307`, merged 2026-12-01). Since then: the AI's price fix, the stock-cover rule and the vault fix (`07 D308`, 2026-12-03) and its budget fixes (2026-12-04); the display scale and personal money (`07 D313`, SC1 and SC2, 2026-12-03); the AI's solvency rules (RB2, `docs/28 §3`, 2026-12-05); crews and their pay (`07 D320`, 2026-12-13); the game-length pace (`07 D322`, 2026-12-15). The forecast that `D308` planned was tried and dropped.

The economy is the game's spine (`SPEC.md` pillar 1). Every colony and starbase is a market holding physical commodities with stock, production, demand and a price; goods are always somewhere, never "in the empire". On top of the markets sits an empire ledger of non-physical numbers (credits, influence, unity, one pool of research, administrative capacity). Seventeen commodities form a production chain from raw ore, gas, food and energy up to components, machine tools, charged cells and four fuel tiers, and energy is itself a physical commodity that backs the currency. The player sees alloys on one world at a given price, a shipment arriving in three days, and a shortage stalling a shipyard elsewhere; the governor and the AI read the same markets to decide what to build.

```mermaid
flowchart LR
    subgraph RAW["Raw: mined, grown or generated"]
        FOOD["Food"]
        ORE["Minerals"]
        RORE["Rare ore"]
        GAS["Volatiles"]
        EXO["Exotic matter"]
        EN["Energy"]
    end
    subgraph MADE["Manufactured"]
        RM["Rare metals"]
        AL["Alloys"]
        CO["Components"]
        MT["Machine tools"]
        CG["Consumer goods"]
        LX["Luxuries"]
        BA["Batteries"]
        CE["Charged cells"]
        CF["Crude fuel"]
        RF["Refined fuel"]
        XF["Exotic fuel"]
    end
    subgraph USE["Where it goes"]
        POPS["Pops: baskets and services"]
        BUILD["Construction, ships, great works"]
        FLEET["Fleets: fuel and upkeep"]
        CR["Credits: energy backs the currency"]
    end
    ORE --> RM
    RORE --> RM
    ORE --> AL
    RM --> AL
    EN --> AL
    AL --> CO
    RM --> CO
    AL --> MT
    EN --> MT
    ORE --> CG
    EN --> CG
    CG --> LX
    RM --> LX
    AL --> BA
    RM --> BA
    BA --> CE
    EN --> CE
    GAS --> CF
    GAS --> RF
    EN --> RF
    EXO --> XF
    EN --> XF
    FOOD --> POPS
    CG --> POPS
    LX --> POPS
    AL --> BUILD
    CO --> BUILD
    MT --> BUILD
    CF --> FLEET
    RF --> FLEET
    XF --> FLEET
    CE --> FLEET
    EN --> CR
```

The diagram shows which goods feed which, from the job recipes in `data/content/jobs.json`; the quantities are in the tables below. Every arrow is a physical flow: the goods sit in a market's stock and move between markets only as shipments. Energy moves between systems only as charged cells.

## How it works

### Two layers: the ledger and the markets

| Layer | Holds | Where | How it moves |
|---|---|---|---|
| Ledger | credits, influence, unity, research (one pool, `07 D314`), administrative capacity | a number on the empire | income and upkeep flow daily at 1/30 of the stated per-30-day rates; the UI shows 30-day rolling sums |
| Markets | physical commodities: stock, production, demand, price | per colony and per starbase colony (each starbase is a small colony with its own market, `07 D39`) | by production, consumption, construction draws and shipments; goods in transit are somewhere on a route |

Only commodities are physical; the ledger stays an empire number (`07 D39`, the spec session's call inside the owner's redesign). Content rates are written per 30 days and every market resolves every tick at 1/30 of them; only AI planning is periodic (`01 §7.1`, `CLAUDE.md`).

**What the screens show** (`07 D313`, SC1 and SC2, built 2026-12-03; 27 The scale of money). This page gives the sim's units. The UI shows faction credits, energy and goods × 100,000, goods in tonnes, with K, M, B and T (10,000 credits read 1.00B), and a pop as a billion people. Prices, influence, unity and research are not scaled. A person's money is in plain credits.

**Game length** (`07 D322`, `docs/33`, built 2026-12-15). Build days and bills on this page are the 300-year base. They take the game's pace: ×1.5 at Normal (450 years, the default). The markets, trade, taxes, upkeep, wages, edicts and the budget's rules run in real days at every length (`data/pace.json`). In a test game left alone, the first colony ship was ready on day 1,141 of a 300-year game and day 2,088 of a 450-year one, and the owner kept it so: "Colonies should probably be more of a long-term investment early" (DESIGN, 2026-12-21 15:51 ET).

### The commodities

Seventeen commodities, within the registry cap of 32 (`docs/14 §2`, `07 D73`, built in E1). The first ten keep their save indices (crystal became rare ore, parts became components, machinery became machine tools; fuel stays as refined fuel) and the seven new ones are appended (`07 D57`).

| id | Name | Tier | Base price | Made by |
|---|---|---|---|---|
| food | Food | raw | 1.0 | Farmer |
| ore | Minerals | raw | 1.0 | Miner, mining station |
| gas | Volatiles | raw | 2.0 | Gas Extractor, gas station |
| rare_ore | Rare ore | raw | 3.0 | Rare Ore Miner, rare-ore station |
| alloy | Alloys | mfg | 4.0 | Metallurgist |
| goods | Consumer Goods | mfg | 2.0 | Artisan |
| components | Components | mfg | 8.0 | Fabricator |
| machine_tools | Machine tools | mfg | 12.0 | Toolmaker |
| luxury | Luxuries | mfg | 6.0 | Luxury Artisan |
| fuel | Refined fuel | mfg | 3.0 | Fuel Refiner, Catalytic Refiner, Fuel Synthesist |
| rare_metals | Rare metals | mfg | 6.0 | Metal Refiner (from rare ore); Smelter (from ore) |
| energy | Energy | raw | 1.0 | Technician, energy station |
| batteries | Batteries | mfg | 5.0 | Battery Maker |
| cells | Charged cells | mfg | 15.0 | any market with spare energy and empties (1 battery + 10 energy) |
| crude_fuel | Crude fuel | mfg | 2.0 | Depot Worker |
| exotic_matter | Exotic matter | raw | 10.0 | deep-space fields |
| exotic_fuel | Exotic fuel | mfg | 12.0 | Exotic Refiner (Vacuum Power) |

Uses (`01 §7.2`): alloys go into districts, buildings and ships; components into advanced buildings, ship systems and starbase sizes; machine tools into megastructures, terraforming and advanced buildings; the four fuels into fleets; luxuries to rulers and entertainers; goods to pops, research and bureaucracy.

### The chain and what rare metals mean

The owner's direction for E1 (`07 D73`, 2026-11-13) was higher-level commodities built on commodity supply: alloys from minerals, rare metals and energy; machine tools from alloys; energy moved in batteries made from alloys and rare metals. Crystals merged into rare metals (option A).

The metals-chain retune (`07 D162`, the owner's call of 2026-11-16) changed what rare metals mean: they are the **higher tier's input**. Components, batteries and luxuries bind on them, while alloys take only a pinch (0.2 rare metals per 3 alloys), so alloys are bound by ore and energy. A Metal Refinery makes rare metals from rare ore one for one; where the empire makes no rare ore in the colony's system, a Smelter makes them from ore at two for one. The governor and the AI build the Smelter there instead of a Refinery that would starve (`governor.fixes` entries can name `needs`). The metals producers (Foundry, Metal Refinery, Smelter) are billed partly in ore (120 ore plus 40, 40 and 30 alloys), so they do not wait behind the alloys they unblock.

### Jobs (output per pop per 30 days, applied daily at 1/30)

The numbers of `data/content/jobs.json` (31 jobs), as in `01 §7.3`:

| Job | Stratum | Inputs | Outputs |
|---|---|---|---|
| Farmer | worker | — | 7 food |
| Miner | worker | — | 5 ore (`07 D101`) |
| Technician | worker | — | 18 energy |
| Gas Extractor | worker | — | 3 gas (`07 D290`) |
| Rare Ore Miner | worker | — | 1 rare ore |
| Clerk | worker | — | 2 trade value, +1 Quality of Life |
| Depot Worker | worker | 3 gas | 3 crude fuel |
| Metal Refiner | specialist | 1.5 rare ore | 1.5 rare metals |
| Smelter | specialist | 3 ore | 1.5 rare metals |
| Metallurgist | specialist | 2.4 ore, 0.2 rare metals, 0.75 energy | 3 alloys |
| Artisan | specialist | 4 ore, 0.9 energy (`07 D101`) | 6 goods |
| Fabricator | specialist | 2 alloys, 1 rare metals | 2 components |
| Luxury Artisan | specialist | 2 goods, 0.4 rare metals | 2 luxuries |
| Fuel Refiner | specialist | 2 gas, 1 energy | 3.75 refined fuel (`07 D290`, `D299`) |
| Catalytic Refiner | specialist | 2 gas, 1.25 energy | 5.25 refined fuel (the Catalytic Refinery, over a Refinery in place) |
| Fuel Synthesist | specialist | 8 energy | 1.5 refined fuel (the Fuel Synthesiser, one a colony) |
| Toolmaker | specialist | 2 alloys, 2 energy | 2 machine tools |
| Battery Maker | specialist | 1 alloy, 1 rare metals | 2 batteries |
| Exotic Refiner | specialist | 1 exotic matter, 2 energy | 2 exotic fuel |
| Assembler | specialist | 2 alloys, 0.5 components | 0.25 machine pops (Assembly Plant, `07 D289`) |
| Researcher | specialist | 0.5 goods | 6 research, into the one pool |
| Bureaucrat | specialist | 0.5 goods | 3 unity, +2 admin cap |
| Entertainer | specialist | 0.5 luxuries | +4 Quality of Life, +1 unity |
| Merchant | specialist | — | 4 trade value, +10 freight capacity |
| Administrator | ruler | — | 3 unity, +0.5 influence, +3 stability, trains 150 crew |

Soldiers (who also train 50 crew), medics and teachers are listed in `01 §7.3` and belong to [Pops and society](Design-Pops-and-society). Crew, Instructor and Staff Instructor jobs train the people who man warships (`07 D320`, [Ships and fleets](Design-Ships-and-fleets)). Quality of Life was called amenities until `07 D317`. Outputs scale with designation (+15%), stability, skill, adjacency and service, vitality, species traits, tech modifiers, buildings and edicts. Inputs are drawn from the local market each day; if an input is short, that day's output scales by the satisfaction ratio.

Jobs fill in content order within a stratum, so producers are listed ahead of their consumers: the metal refiner and the smelter come before the jobs that use rare metals, and the battery maker before the service jobs (`07 D266`, 2026-11-20). `datacheck` refuses a job listed after a job of its own stratum that uses its output (`01 §6.3`).

### Energy as a physical commodity

- **Production.** Technicians (18 energy each), energy stations (2 energy per deposit unit to their market) and Dyson structures make energy; technicians and energy stations no longer pay credits (`07 D57`).
- **Within a system** energy is beamed between markets at a **10% loss**, with no batteries.
- **Between systems** it travels only as **charged cells**. Energy never enters the trade network's source lists or the push to a hub, so no trade-flow row carries it (`07 D57`).
- **Charging and discharging** run in the markets pass. A market below its energy target (90 days of demand) discharges cells: each yields 10 energy and an empty battery, less 2% wear per cycle. A market above its target charges its empties at 10 energy each. A market short of energy asks for cells, one with a surplus asks for empties, and the trade network carries both, like any commodity. Charging leaves the batteries the market's builds gather: 31 days of their draw. Until the fix of 2026-12-03 it charged them all, and an Accumulator Vault could wait for ever (`07 D308`).
- **Cells are a commodity in their own right:** bought, sold, stockpiled, shipped and burned as battery fuel (the owner's answer, `07 D73`).
- **Storage.** Energy past a market's storage is lost (no overflow sale), except at the treasury, which banks it.

### The energy-backed currency

The owner's call (`07 D73`, 2026-11-13): energy is a market commodity that backs the currency; the more energy, the more credits, with diminishing returns, and spending credits on resources makes resources dearer. The numbers are the spec session's (`docs/14 §3`), as built in E1 (`01 §7.4`, `07 D57`):

- **The treasury** is the capital's market. Each day it banks, as backing:
  - the **Energy backing** policy's share of its energy production less its demand: Standard ½ (the default), High ¾, Low ¼;
  - every charged cell it holds, at 10 energy each (it keeps the empties);
  - whatever energy its storage cannot hold.
- The treasury asks for cells for its empire's energy surplus in other systems and charges none itself, so energy made in other systems still backs the currency.
- **Issuance.** On the last day of the empire's staggered month it issues `2 × B^0.8` credits for the `B` energy banked since the last issuance. Doubling the backing gives about 1.74× the credits (`2^0.8`), so Dyson-scale energy keeps paying at a worsening rate.
- **Price index.** It sets the empire's price index `π = max(1, (S / 1.5B)^0.5)`, where `S` is the credits spent on market purchases over 30 days. Its purchases pay `price × π`. Every purchase estimate by the governor and the AI includes `π`.
- **Cross-empire settlement.** A cross-empire import pays at the ratio of the two empires' indices (`π_importer / π_exporter`).
- **Credits keep their other sources:** taxes, trade value and market sales.

In the standard opening the capital backs 15.45 energy per 30 days (half its +30.9 surplus) and issues `2 × 15.45^0.8` = 17.9 credits on its first issuance (tick 29) (`01 §3`).

### Fuels

Four tiers in MVP (`07 D73` option A; numbers `docs/14 §4`, `01 §10.2`). Each fleet has a preferred fuel and falls back down the tiers.

| Tier | Source | Range (units per refined unit of range) | Speed | Readiness | Combat |
|---|---|---|---|---|---|
| Crude | crude fuel | 1.5 | −15% | recovery in supply −50% | engines −10% |
| Refined | refined fuel (baseline) | 1 | — | — | — |
| Battery | charged cells | 4 | +15% | — | capacitor and shield regeneration +20% |
| Exotic (tier 3) | exotic fuel | 0.5 | +10% | — | damage, engines and regeneration +10% |

The tank holds units by tier and burns the preferred tier first, then down, then up; the effects follow the tier burning. Docked, a fleet refuels with its preferred tier from the market, falling back down. Fuel is a bottleneck by design: a large mid- or late-game navy needs either a strong refinery chain (volatiles plus energy) or a large energy surplus charged into cells (the owner's design note, `07 D73`). Fleet movement and supply are on [Ships and fleets](Design-Ships-and-fleets).

### Gas as a limit on navies

D290 merged with fuel never binding: the median Era IV empire fielded 89 capitals (12–304), held back by credits and components. The owner had said "gas should be a limiter on fleet size as well", and on 2026-11-28 she chose both of the ways offered (`07 D299`):

- **A moderate upkeep tightening:** refinery and synthesiser output and capital fuel upkeep retuned so that about the top third of empires' navies meet their gas supply by Era IV. Gas giants become worth fighting over.
- **Operational burn**, as in Starsector: moving through hyperspace, jumping and fighting burn fuel on top of upkeep, so gas also limits how far and how long a large navy can project. The AI plans fuel for its war targets and patrols. The persona's fleet burns fuel the same way.

**As built (D290b, track C, merged 2026-11-29, save v53):** capital fuel upkeep 2.5 and super-capital 5.5; departures, emergency jumps and battle days burn fuel; one-way reach is capped at one tank; refiner output ×1.5. The AI sizes refiners to fleet need, chains gas, ships fuel to docking markets and refuses warships "short of fuel". The census on the merged tree: the top third of empires bind at year 125 and the middle third at year 200, refusals start from year 175, and Era IV capitals sit at a median of 141 at year 200 and 156 at year 275 (`00-status`).

**D290c (track C, merged 2026-11-30):** an empire whose markets make no fuel is not refused a warship for its fuel while its navy's power is under `navy.defence` 0.5 of its threat floor (0.6× the strongest foreign fleet near home). Such an empire, with the Fuel Synthesiser unknown, buys the fuel where its yard draws it (`07 D299`, "D290c as built"). Both modes behave the same; it is AI planning only.

### Daily market resolution

Every market resolves every tick in this order (`01 §7.5`, `02 §3.4`): **production → trade dispatch → arrivals and allocation → prices**. Construction draws its materials in the separate daily `construction` system. Daily quantities are the per-30-day rates divided by 30.

1. **Production.** Pass 1 adds raw-job output and station deliveries to stock (available today). Pass 2 records each manufacturing job's input requests and potential output; nothing is drawn yet.
2. **Demand** per commodity, in units per day, is the sum of:
   - pops: cohorts × the stratum's basket × living standard × price factor;
   - jobs: the manufacturing input requests;
   - builds: the remaining cost of in-progress and queued constructions ÷ 90 (counts toward targets, prices and caps; never allocated here);
   - fleets: the fuel fleets drew here over the last 30 days ÷ 30.
3. **Trade dispatch** (see [Trade and logistics](Design-Trade-and-logistics)): shipments leave source stock today and are placed in the destination's inbound ring.
4. **Arrivals and allocation.** Available = stock + today's inbound slot. Consumers are served in priority order, each getting min(request, remaining): (1) pops' food; (2) tomorrow's construction draw, held back from the jobs (`07 D57`); (3) manufacturing job inputs, the colony designation's jobs first and then the rest by job id, each job's satisfaction being the minimum over its inputs; (4) pops' goods, then luxuries, then machines' energy and alloys; (5) a starbase's commodity upkeep, then the treasury's backing and the charging of cells. Realised manufacturing output enters stock, usable tomorrow.
5. **Spoilage and storage.** Food stock is multiplied by 0.99829 a day (5% per 30 days). Stock is capped at the market's capacity (1,000 plus 500 per commodity for a Depot, times the storage techs; a starbase's market holds its size's storage, 250 to 4,000); overflow is sold at 50% of the price (energy overflow is lost instead).
6. **Satisfaction** is allocated ÷ requested; the satisfaction used by shortage effects is its 30-day rolling mean.

**Conservation** is a property test per commodity per tick: Δstock + Δinbound = production + purchases − allocated − dispatched + arrived − construction draw − spoilage − overflow − sales − pirate losses. Fleet cargo and the spot market are external source and sink terms (`01 §7.5`, `§10.6`).

### Prices

After allocation (`01 §7.5`; content `economy.json` `market`):

```
inflow    = today's production (pass 1 + realised pass 2) + today's arrivals
flowRatio = (demand + ε) / (inflow + ε)                         // ε = 2/30 units a day
target    = 90 × demand                                          // 90 days of demand
stockAdj  = clamp((target − stock) / max(target, 1/30), −0.5, 0.5)
rawPrice  = basePrice × clamp(sqrt(flowRatio) × (1 + 0.5 × stockAdj), 0.25, 4.0)
price     = 0.95 × price + 0.05 × rawPrice                       // ≈ 20-day smoothing
```

Behaviour: a non-perishable at steady state (inflow = demand, stock at target) prices at base. Goods nobody demands price at 0.75 × base while stock is held, lower (to the 0.25 floor) if they keep flowing in, and are exported as surplus. A small unmet demand prices at about 0.9 × base while a stock lasts and about 1.5 × base once it is gone. Raw → manufactured works within a day on one planet; manufactured → manufactured lags a day; any cross-market input lags its transit time.

For energy, the price reads only the market's own use against production plus arrivals, so a producer exporting its surplus as cells still prices as if the surplus were unused; with a full store, the price falls under 0.5 × base once inflow exceeds 2.25× the market's own demand (`docs/research/2026-11-20-energy-price-and-rare-metals.md`). Counting the charging draw as demand (option E1 of that note) was dropped on 2026-11-20, since it would lift the median price on paper but move no energy (DESIGN change log).

The `01 §18` price sanity target: per commodity, the median of price ÷ base over market-days with demand lies in [0.5, 2.0], shortage days are under 15% of market-days with demand, and the empire freight utilisation median is under 90%.

### Shortage effects

Continuous while the 30-day rolling satisfaction is under 1 (`01 §7.6`):

| Commodity short | Effect |
|---|---|
| food | fertility × sat; happiness −25 × (1 − sat); starvation (×5 mortality) after 90 days at sat < 0.5 |
| goods | happiness −20 × (1 − sat) for all strata; research and unity jobs output × sat |
| luxury | happiness −10 × (1 − sat) for strata with luxuries in their basket; entertainer output × sat |
| job inputs (ore, gas, rare ore, rare metals) | downstream job output × sat (that day) |
| alloys, components | construction and shipbuilding progress × sat (daily draw) |
| energy | machines' job output × sat; synthetics' happiness −25 × (1 − sat); machines wear out five times as fast after 90 days at sat < 0.5 (`07 D289`) |
| fuel | a fleet docked here cannot fill its tank; a dry fleet moves at a quarter of its speed and loses 2 readiness a day on top of its supply's rate |

A starbase short of an upkeep commodity runs its yard, repair and upgrades at half rate (`01 §10.4`).

### Buying, selling and stock policies

Any market trades credits for goods with an off-map spot market at the local price: buy at `price × 1.1` (times the empire's price index), capped at `max(0.2 × stock, 50)` units per commodity per 30 days; sell at `price × 0.9`, uncapped (`01 §7.7`). Per market and commodity, standing orders set the stock target (`auto`, `stockpile N`, `export surplus above N`, `forbid import`, `forbid export`, and since M17d `ban`). Both are described in full, with the Galactic Exchange, on [Trade and logistics](Design-Trade-and-logistics).

### The ledger

**Credits** (`01 §7.4`):

| In | Out |
|---|---|
| energy issuance (above) | building, district, starbase, station, ship and leader upkeep, and education |
| taxation: `taxRate × (G + Σ I)` (`01 §7.9`); at Standard exactly the trade value plus a pop tax of 0.3 / 0.6 / 2.0 per worker / specialist / ruler per 30 days | edict costs and subsidies |
| market sales | market purchases (at `price × π`) and cross-empire imports |
| | crew wages (`07 D320`, below) |
| | civil upkeep (`07 D273`, below) |

- **Negative credits** are allowed. While the balance is negative, all job outputs fall 25%, and after 180 consecutive days the Recession situation starts. No fleet recovers readiness in debt, and each loses 5 per 30 days more (`07 D326`). The owner kept the −25% rule (DESIGN change log, 2026-11-17).
- **Taxation, private wealth and vitality** (`07 D28`): tax rates Low 0.10, Standard 0.25, High 0.40, Punitive 0.60 with a one-year lock; vitality drifts toward `clamp(1 + (fairTax − taxRate), 0.5, 1.2)` with a half-life of about 3 years and multiplies every job output. Gross commerce `G = 4 × trade value` is collected at the hub (see [Trade and logistics](Design-Trade-and-logistics)). The full rules are on [Pops and society](Design-Pops-and-society).
- **Crew wages** (`07 D320`, `docs/32`, built 2026-12-13): 0.0001 credits a head per 30 days aboard, half that for the reserve ashore, and 1.5 times for heads hired on contract. They are booked on the ships row. The docking overflow and the hull maintenance bonuses do not change them. They run in real time at every game length.
- **The lone Trader** pays no ship or companion upkeep until SC3 is built (`07 D313`).
- **Influence:** +3 base, +0.5 per administrator, +1 per rivalry (`narrative.json` `rivalryInfluence`), and up to +3 from parties by support and approval; spent on claims, edicts, reforms, diplomacy and hub designation; hard cap 1,000.
- **Unity:** from bureaucrats, administrators, entertainers, the Mercantile commerce policy, eras, events, and finished great works under Monument Keepers; spent on institutions (`07 D282`; traditions until 2026-12-01) and laurels.
- **Research:** one pool (`07 D314` RR1, merged 2026-12-03), from researchers, the capital bonus, research stations and events, shared between the paid research slots. A bonus to a field acts on the slot that studies it.
- **Administrative capacity:** base 30 plus bureaucrats, offices and tech. `sprawl = colonies × 2 + systems × 0.5 + pops × 0.1 + districts × 0.2`. Each 1% of sprawl over the cap adds 1% to tech and institution costs and 0.5% to all upkeep.
- **Civil upkeep** (`07 D273`, the owner's call of 2026-11-21, built): each day an empire pays `pops × u(n) ÷ 30` credits (machines aside), where `u(n) = popUpkeep × max(0, n − colonyFree) × empire.popUpkeep`, with `popUpkeep` 0.01 credits a pop a month, `colonyFree` 10, and `n` the planetary colony count (starbases aside). It is booked on the sprawl row and not surcharged by sprawl. Wide costs more than tall. The founding gate that goes with it is on [Colonies and surfaces](Design-Colonies-and-surfaces); the statecraft techs, the Ringworld, the Matrioshka Brain, the `centralizer` ruler trait and the persona's administration skills reduce both.

| n (planetary colonies) | 12 | 15 | 20 | 22 | 30 | 36 |
|---|---|---|---|---|---|---|
| u(n): credits a pop a month | 0.02 | 0.05 | 0.10 | 0.12 | 0.20 | 0.26 |

### Construction: local sourcing, slots and the start rule

- **Local sourcing** (`07 D39`): every construction (a starbase's founding or upgrade, a ship in a yard, a station, a habitat) draws its daily bill only from the markets of its own system. The bill is posted as construction demand on the system's starbase market and the trade solver imports what the system lacks. An order needs an own starbase in the system. The rule is described with the rest of physical logistics on [Trade and logistics](Design-Trade-and-logistics).
- **Construction slots** per system: `max(3, 2 + local alloys per 30 days / 10)`, up to 6 (`07 D58`; content `governor.slots` = [2, 10, 6, 3]). Builds past the slots wait unstarted, draw nothing and post no demand; started builds keep their slots (`07 D55`).
- **The start rule** (`07 D100`): a build starts drawing only once its market holds 30 days of its daily draw of each bill commodity (`market.gatherDays` 30), or the whole bill if smaller. Until then it waits unstarted, posting demand so imports come; its row reads "Not Started, Waiting for Alloys, 12 of 30 Days in Stock". This applies to player builds too; there is no force-start.
- **Draw order.** Manufacturing holds back each market's next daily construction draw, so builds rank ahead of job inputs; builds draw in a daily rotation, and a build stalled on a missing commodity yields its slot (`07 D57`).
- **Bills carry credits** where content says so (`07 D102`): the mining district costs 10 alloys and 100 credits, since a mine billed in the ore it makes deadlocked ore-short markets.
- **Stuck builds are cancelled** (`07 D264`): a district, building, ship or upgrade that has started drawing and made no progress for over 360 days (`budget.cancelAfter`) is cancelled by the AI for its own builds, and by the governor for the builds it ordered. The slot and hex are freed and nothing drawn is refunded (no cancel refund exists). The player's own orders are never cancelled.

### Deliveries to great works and piracy at scale (P-DELIV)

On 300-year runs, 30–51% of ordered builds waited over a year for stock. Every waiting great work's starbase market held none of what it waited for, while a maker elsewhere in the empire sat full on a direct route of 13–60 days. The cause was piracy saturating as the economy grew: a region's exposure grew without limit while security was capped near 1.6, so every cross-system route to a waiting market landed under half its cargo (`landFloor` 0.5) and the dispatcher refused it (`07 D291`).

The owner's calls (2026-11-26, `07 D291`): option C plus the AI's response; a flatter starbase security curve (the spec session set `0.252 × size^1.2`); the best beacon in a region counts (Beacon Spire 0.5, Hyperspace Anchor 1.0). Built by track P and merged 2026-11-26:

- starbase security 0.25 / 0.58 / 0.94 / 1.32 / 1.72 / 2.15 / 2.59 / 3.06 for sizes 1–8 (`starbases.json`); a size-8 hub alone holds about 510 units a month;
- `economy.json` `lossMul` from 0.05 to 0.02 (cargo lost a day per level of piracy);
- the AI, on its planning day, upgrades a hub starbase in a region at piracy 0.6 or more toward the top size first, and ranks a beacon first among the great works after the Kardashev gate while any of its starbases sits in such a region.

Measured over eight seeds × 300 years: builds waiting over a year fell from a median of 45.8% to about 5.5–6.5%; unmet demand went from a miss on all eight seeds (median 17.4%) to holding on all eight (median 8.8%); colonies outside home at year 100 rose from 16 to 23.5 (`07 D291`, `00-status`). The cost was CPU: the owner set new lines (the Medium year-150 tick about 6.5 µs a colony, wasm 228 ticks/s), and PERF-D won part of it back. The piracy rules are on [Trade and logistics](Design-Trade-and-logistics).

### Job priorities

Players set which jobs fill first, at four levels (off, low, normal, high), empire-wide with per-colony overrides, through `SetJobPriority` (`07 D307`, the owner's call of 2026-11-30; sim side merged 2026-12-01, save v56; controls merged 2026-12-01); the AI keeps the content default. The rules are on [Pops and society](Design-Pops-and-society).

### The economy AI (`D308`)

The owner's direction of 2026-12-01 (`07 D308`) was an AI that balances energy construction, materials and goods production and trade, and tunes job priorities ahead of projected shortages with a cheap predictive calculation. Track P built it in measured steps. Each had a rule fixed before its run.

| Step | Outcome |
|---|---|
| A forecast of shortages ("feed ahead", then a 180-day outlook) | tried and dropped 2026-12-02: right 5.5% of the time against the 50% set beforehand |
| AI job priorities for what is already short | stopped 2026-12-03: a probe found only 6.2% of cases where moving people would help, against the 30% set beforehand. A lasting food or goods shortage nearly always had every job filled |
| **The price fix:** the AI had counted what new jobs make and use at a thirtieth of the real figure | merged 2026-12-03. Its AI-plan row ran 4.5% over main's; the owner accepted the miss |
| **The stock cover** of governed colonies (below) | merged 2026-12-03 |
| **The vault fix** (charging keeps a build's batteries, above) | merged 2026-12-03 |
| **The budget fixes:** landed imports count as supply, tribute is paid from surplus | merged 2026-12-04 |
| **R2,** the cash reserve: upkeep orders also wait below the reserve | merged 2026-12-04 with its switch off (`budget.upkeepWaits` false), since it cost early colonies. Play does not change |
| **RB2,** solvency (`docs/28 §3`): the recovery steps below | merged 2026-12-05 (`73919519`). The owner accepted four misses in its 300-year run (question 29, DESIGN 2026-12-04) |
| **The churn guard:** a reserve sale never sells what the same market bought in the last 30 days | merged 2026-12-05 (`25a8e188`) |

The probe also asked why AIs do not build more workplaces: in 83.6% of short cases the empire's income could not carry the new building's upkeep. Details are on [AI and victory](Design-Ai-and-victory).

### Governance: the colony governor

The player's colony governor (`01 §17`) acts when a colony's state changes or once every 30 days per colony (staggered by colony id), never every tick.

- **Shortage projection.** It builds a fix when a shortage is projected within 360 days: `stock / max(dailyDemand − dailyProduction − imports30d, 0.0003) < 360`, never for a commodity that another market in the same system holds 90 days of (`07 D33`). The system's most populous own colony also counts its starbase's refined-fuel draw and stock (`07 D57`).
- **Fix order** (content `governor.fixes`): food, energy, goods, gas, refined fuel, alloys, rare ore, ore, components, luxuries, rare metals (Metal Refinery where rare ore is made in the system, else Smelter), machine tools, batteries, crude fuel. Energy's fix sits right after food, with a Power Plant (2 technicians) as the fallback (`07 D57`).
- **Back-off.** A fix that could not be ordered is not retried at that colony for 3 governor periods, or until a construction in its system finishes or the colony gains a slot or a surveyed hex (`07 D242`).
- **Slots and freight.** It keeps one building slot free (the fuel fix may take that spare slot, `07 D162`). Before the fix list it answers, in order: crowding over 1.1 (housing), empire freight utilisation over 80% (a Spaceport at the busiest market), an Assembly Plant where machines could fill open jobs, and capacity for alloys and rare metals. After the list it raises Quality of Life with a Light Theatre.
- **Markets automation.** All stock policies `auto`; sells overflow; buys to cover a shortage while credits stay above 3 months of upkeep.
- **The governor's stock cover** (`07 D308`, merged 2026-12-03): every 30 days a governed colony's market buys each traded commodity whose stock and inbound cover under 30 days of demand, up to 30 days, within the purchase allowance and while three months of upkeep remain. Food is the buffer's below; empties and cells move by trade.
- **The food buffer** (`07 D274`): on every colony's monthly governor timer, whether or not its governor is on, a market whose imports cannot land its food demand buys food on the spot market. Its rules are on [Trade and logistics](Design-Trade-and-logistics).

**The supply forecast and ordering rule** (`07 D55`, the owner's call of 2026-11-13: a supply-aware governor plus construction slots, with local sourcing intact). The forecast, computed only when a governor timer, an AI plan or a tooltip asks, adds per system and commodity over a 90-day horizon: stock (a starbase depot's at half), inbound shipments, production less non-construction demand, less every committed build's remaining bill, plus what an outside hub can deliver within the horizon. A build is ordered only if its system has a free slot and its bill fits the forecast. A producer of a missing input is judged on stock and inbound alone, and a starbase upgrade may count the empire's stock of commodities the empire produces. The player may order anything; the starbase panel shows the forecast with the slots and shortfalls. Further guards: the upkeep margin (a build only while the 30-day margin after its upkeep stays ≥ 0, unless its output value pays its upkeep back), fill-aware builds (only while idle pops plus 12 months' growth staff the new jobs), and the hub's projection of its spokes' unmet need.

### Governance: the AI economic model

The owner asked for the AI's economic root cause to be fixed rather than patched and chose option A (`07 D237`, 2026-11-17, built 2026-11-18): **one budget per AI empire, kept in the sim**, refreshed once per AI plan on the 30-day stagger and saved. The AI and the governor (for AI empires) read and debit it. The player's governor is unchanged.

- **What it holds:** a forecast of recurring income (spot sales excluded), committed upkeep (including builds and colonies in flight with their sprawl step), and a margin against a reserve of `reserveMonths` (3) × upkeep; the supply balance for eight commodities (food, energy, alloys, rare metals, goods, components, refined fuel, gas), with growth, spoilage and the net imports that land from other empires (`07 D308`); and the crew its next ships need (`07 D320`).
- **Pricing:** every commitment is priced by its marginal recurring cost (upkeep, sprawl step, the supply it draws, what it makes at expected staffing); a colony ship is priced as the colony it founds, including its civil-upkeep step (`07 D273`).
- **The priority ladder:**
  1. restore the reserve by selling surplus (never food, a short commodity, what its own builds wait for, its spokes' 90 days, or what the same market bought in the last 30 days);
  2. after `shedAfter` (3) plans in deficit, retire the building with the least output value per upkeep, but never the last working producer of a good the empire uses (`07 D331`), nor a refinery that its fleets' burn needs (`D332`);
  3. fix supply at the best site in the empire (most idle pops, a slot, inputs by quantity); the first producer of a missing good goes in even in deficit (`07 D331`), and so does every refinery that the fleets' burn needs (`D332`);
  4. grow within the headroom (colonies, upgrades, military, pacts).
- **Recovery** (RB2, `docs/28 §3`, built 2026-12-05): an empire in debt, or committed past its income, takes one step a plan, in this order: cancel its own upkeep and growth orders that have not started, the first producer of a missing good and the refineries its fleets need aside; retire idle warships over the navy budget; forbid the import of goods that land beyond their need, but not where a job uses them (`07 D332`; reopened when the reserve is back); sell stock above 360 days of demand; raise the tax a step.
- **The Supply rung:** a commodity its markets make under `budget.critical` (0.5) of their demand is critical; the ladder may place a second producer for it in the same plan, at another colony, admitted on the empire's stock and inbound (`07 D237`, 2026-11-18).
- **Deficits** (`07 D264`, the owner's call of 2026-11-19): when a colony's or the empire's projected 30-day balance of a commodity is negative, the AI acts instead of waiting for the market. The ladder answers every forecast shortage, worst first, with up to `budget.deficitMax` (3) producers per commodity per plan, counting producers in flight; then each non-capital colony with a negative 30-day balance gets one local producer, skipped when another own market in the system makes a daily surplus that covers the gap (`07 D273`'s energy fix).
- **Halt growth** (`07 D264`): `Command::HaltGrowth` stops births and immigration at a colony. The player toggles it on the colony panel; the AI halts a colony whose food deficit has no producer placed this plan and whose stock covers under 90 days (`haltCoverDays`), lifting it on a positive food balance or when a food producer completes.
- **Expansion pace:** a colony ship is built only while the empire's planetary colonies plus ships in flight stay under `colonyBase` (8) + pops ÷ `popsPerColony` (40) (`07 D237`), and the founding gate of `07 D273` applies to every empire; the stricter binds.
- **Site supply** (`07 D274`, the owner's call of 2026-11-21: "Supply resilience should be a factor in colony formation"): each candidate site's food resilience R (the share of a new colony's food the empire can land there) multiplies its score by `1 − 0.5 × (1 − R)`, and a site with R < 1 and no farmland is vetoed (never leaving the AI with no legal site). The player sees the same figure on the colony-ship target and the Colonize button.
- **The old guards it replaced:** the colony-ship guard, `affordable`'s margin path for AI empires, the AI's producer and warship checks, the credits-freeze in `supply()` and the per-colony food fix for AI empires; the parked `07 D200`–`D202` patches were folded into the ladder.

AI commercial pacts, personalities and difficulty are on [AI and victory](Design-Ai-and-victory) and [Diplomacy and war](Design-Diplomacy-and-war); the pact trade rules are on [Trade and logistics](Design-Trade-and-logistics).

### The opening economy

The standard origin's opening ledger nets +8.2 credits on day 1 (+9.45 running, once the home system's self-sufficiency bonus takes 25% off the Station's upkeep), within E1's ±2 of +7 (`01 §3`, `07 D57`). The homeworld carries a Metal Refinery with 2 refiners from day 1; the opening stock adds rare metals 40, rare ore 20, energy 100 and refined fuel 50 (about 14 months). There is no day-1 refinery; the governor and AI build one before refined fuel falls under four months of demand (`07 D57`). The opening and the Sol start are on [Starts and exploration](Design-Starts-and-exploration).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Commodity count | 10 commodities (option A) at first; deferred to E1 by the owner and replaced by the 17 of `docs/14` | 2026-11-01; 2026-11-13 | `07 D4` |
| Ledger stays non-physical | Only commodities are physical; credits, influence, unity and research are empire numbers | 2026-11-08 | `07 D39` |
| Resource model | Energy backs the currency with diminishing returns; charged cells tradable as they are; crystals merge into rare metals; four fuel tiers with a preferred fuel and fallback. Replaced `01 §7.2`'s 10-commodity table, the energy credits of `§4.2` and `§7.9` and the single fuel of `§10.2` | 2026-11-13 | `07 D73`, `docs/14` |
| E1's numbers | Industry's energy draw halved from `docs/14`'s first proposal (alloys 0.25 per unit, goods 0.15); backing policy Standard ½ / High ¾ / Low ¼; the treasury banks cells and overflow and asks for cells from other systems; technicians 18 energy. Replaced `docs/14 §2`'s 0.5 and 0.3 | 2026-11-14 | `07 D57` |
| Supply-aware governor and slots | The owner's call: a supply forecast and construction slots with local sourcing intact; upkeep margin, fill-aware builds, the hub's projection | 2026-11-13 | `07 D55` |
| Construction slots | `max(3, 2 + local alloys / 10)` up to 6. Replaced `07 D55`'s `2 + floor(alloys / 20)` capped at 6 | 2026-11-14 | `07 D58` |
| The start rule | A build draws only once its market holds 30 days of its draw | 2026-11-14 | `07 D100` |
| Ore numbers | Miners 5 ore (was 4), metallurgists 2.4 ore (was 3.6), artisans 4 ore (was 6), in the owner's order of the supply try | 2026-11-14 | `07 D101` |
| Mines billed in alloys and credits | Mining district 10 alloys + 100 credits. Replaced 100 ore + 10 alloys | 2026-11-14 | `07 D102` |
| Building-materials priority | The owner's lever (construction draws before job draws at a source) was built, measured and then dropped by the owner; parked on `lever-park` | 2026-11-15 | `07 D108` |
| Metals-chain retune | Rare metals become the higher tier's input; metallurgists 0.2 rare metals per 3 alloys (was 0.6); the Smelter as fallback; metals producers billed partly in ore | 2026-11-16 | `07 D162` |
| AI economic model | One saved budget per AI empire with a priority ladder; replaced the separate guards and the parked debt patches | 2026-11-17 | `07 D237` |
| Rule-change bundle | No change to the sprawl cost; build-retry back-off; AI pacts only from year 25 (with `D236`) | 2026-11-18 | `07 D242` |
| Deficits, halt growth, stuck builds | The AI answers projected deficits; a halt-growth command; AI and governor cancel builds stuck over 360 days | 2026-11-19 | `07 D264` |
| Energy's price box | Counting the charging draw as demand dropped (moves no energy); the job-order fix (R1) cleared the box | 2026-11-20 | DESIGN change log, `07 D266` |
| Producers fill first | Rare-metal producers and the battery maker ahead of their consumers in the job order; `datacheck` enforces it | 2026-11-20 | `07 D266` |
| Empire size | A founding gate that steepens with colonies, and civil upkeep per pop rising with colony count; `colonyStep` shipped at 16. The owner declined a harsher sprawl cost (`D242`) | 2026-11-21 | `07 D273` |
| Supply resilience | Food resilience weighs AI site choice and vetoes farmless unreachable sites; a food buffer as the backstop for every empire | 2026-11-21 | `07 D274` |
| Piracy at scale | Option C (a starbase curve, beacons, `lossMul` 0.02) plus the AI's response; the flatter curve; the best beacon in a region counts | 2026-11-26 | `07 D291` |
| Gas limits navies | A moderate upkeep tightening and operational burn, both | 2026-11-28 | `07 D299` |
| Job priorities | Player-set priorities per job, four levels; the AI keeps the defaults (`07 D308`'s AI half was stopped, 2026-12-03) | 2026-11-30; amended 2026-12-01 | `07 D307` |
| The economy AI | A forecast once per AI plan driving job priorities, construction and trade. The forecast and the priorities were dropped on their probes; the price fix, stock cover, vault and budget fixes were built | 2026-12-01 to 12-04 | `07 D308` |
| The scale of money | Faction amounts shown × 100,000, a pop a billion people, a unit of goods 100,000 t, personal money in plain credits | 2026-12-02; SC1 and SC2 built 2026-12-03 | `07 D313`, `docs/27` |
| One research pool | Research stopped being three field rates | 2026-12-03 (built) | `07 D314` |
| AI solvency | RB2's recovery steps, with four misses at year 300 accepted; RB1 (diplomacy that weighs its costs) parked | 2026-12-05 | `docs/28`, `07 D316` |
| Crews | Ships carry crews, paid by the head | built 2026-12-13 | `07 D320`, `docs/32` |
| Game length | Bills and build days scale with the game's length; the daily economy does not | 2026-12-14; built 2026-12-15 | `07 D322`, `docs/33` |
| The first colony ship's build time | Kept: "a long-term investment early". The guide tells the player it takes years | 2026-12-21 | DESIGN, 15:51 ET |

## Not yet built or still open

- **Owner review still open:** the M5 implementer calls (`07 D34`) and the M8c calls (`07 D46`) stay on DESIGN's list of `07` call sets open for review.
- **Starsector-style extra commodities** (supplies, crew, marines, organics, contraband) were offered and are not yet scoped (DESIGN, open questions).
- **The stall box** ("constructions stuck a full year ≤ 15% of construction-years", carried from M9) is still unchecked in `05 E1`. After `07 D264`'s cancel rule and `D265`, the stuck share measured 0.2% mean (seeds 1–5 to year 150); the queue ("waiting over a year") box measured 20.2% mean, holding on two of five seeds.
- **Rare-metal ladder gates** (R2 of the 2026-11-20 research note: one free slot for a short commodity's producer) is held until rare metals are shown to stay binding (`07 D266`).
- **Perishable stock target** (a shorter `targetDays` for food) waits for a post-MVP economy pass (`07 D194`, `D195`).
- **Hub food forwarding** (hubs offering food above their reserve) was not built; the counter showed the import cap, not the source side, limits long-spoke food (`07 D194`).
- **A per-colony tax override** (`01 §7.9`) is not built.
- **Difficulty extras:** Ruthless's free hub and full map are not built (`07 D55`).
- **The persona's AI cores** go to the tech tree and the synthetic-ascension scope, not to the economy (`07 D284` call 5).
- **R2's switch** (`budget.upkeepWaits`) stays false until someone proposes turning it on. That would need the AI-plan row and an arena run first (`07 D308`).
- **RB1,** diplomacy that weighs its consequences (`docs/28 §2`), is parked on `track-m-rb1` and `track-m-rb1lite`. Its war preview is built (2026-12-05).
- **AI planning is over its budget** (issue 3).
- **Fuel hauling's cost:** with D290b, trade dispatch at year end doubled (fuel hauled), carried to PERF-2 (`07 D300`), which merged on 2026-12-07 with an exact dispatcher shortcut (`00-status`).
- **The scale of money** (`07 D313`, `docs/27`): SC3 (small craft, and ports that sell them) and SC4 (trader contracts and balance) are not built.

## Discrepancies noted

None open. Those listed here before were settled against the code and `01` on 2026-12-21.

## Sources

- SPEC.md
- 01 §3 Empires and species (the opening)
- 01 §7.1 Two layers
- 01 §7.2 Commodities
- 01 §7.3 Jobs
- 01 §7.4 Ledger flows
- 01 §7.5 Daily economic resolution
- 01 §7.6 Shortage effects
- 01 §7.7 Buying and selling
- 01 §7.9 Taxation, private wealth and vitality
- 01 §10.2 Movement and logistics (fuel)
- 01 §10.4 Starbases
- 01 §17 Automation defaults
- 01 §18 Default numbers and targets
- 05 Milestones (E1, M9, the 1.0 table)
- 07 Decisions: `D4`, `D28`, `D33`, `D39`, `D55`, `D57`, `D58`, `D73`, `D100`–`D108`, `D162`, `D194`, `D195`, `D237`, `D242`, `D264`, `D266`, `D273`, `D274`, `D284`, `D290`, `D291`, `D289`, `D299`, `D300`, `D307`, `D308`, `D313`, `D314`, `D316`, `D317`, `D320`, `D322`
- 00-status.md (merge records for D291, D290b, D290c, D307)
- Daily summary, 2026-12-01
- 14 The resource model
- 27 The scale of money, 28 AI robustness, 32 Crews, 33 Game length
- DESIGN.md (pillars, open questions, change log)
- Research: supply diagnosis (2026-11-16)
- Research: shortage diagnosis (2026-11-19)
- Research: shortage options (2026-11-19)
- Research: energy price and rare metals (2026-11-20)
- `data/content/jobs.json` and `data/content/economy.json` (content values)

## Related pages

- [Trade and logistics](Design-Trade-and-logistics)
- [Pops and society](Design-Pops-and-society)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Starbases](Design-Starbases)
- [Ships and fleets](Design-Ships-and-fleets)
- [Megastructures](Design-Megastructures)
- [Starts and exploration](Design-Starts-and-exploration)
- [AI and victory](Design-Ai-and-victory)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Progression](Design-Progression)
- [Architecture and performance](Design-Architecture-and-performance)
- [Overview](Overview)


---

# Trade and logistics

**Status:** built, as of 2026-12-21. The network, dispatcher and piracy shipped in M5 and were moved onto the hyperspace grid in M8c; physical logistics in M8b; trade fleets, subsidies and embargo, the Galactic Exchange and smuggling in M17a–d (merged 2026-11-22 to 2026-11-23); lock trade in M19a (merged 2026-11-23). P-DELIV, piracy at scale (`07 D291`), merged 2026-11-26; the dispatch rework PERF-D merged in two parts on 2026-11-27; the Hyperspace Lock's energy draw (`07 D277` O3) merged 2026-11-28; the war-time route refresh merged 2026-11-30; PERF-2, which made the dispatcher cheaper with the same results, merged 2026-12-07.

Goods move between markets only by shipment. Every empire runs a hub-and-spoke trade network over the hyperspace grid, and a daily dispatcher ships surplus to deficit along it, paying freight, transit days and losses to piracy, under each market's accessibility and import cap. Nothing teleports: a construction draws only from its own system, so a remote starbase upgrade waits for its alloys to arrive. On top of the abstract network sit commercial pacts with tariffs, physical trade convoys, subsidies and embargoes, a neutral Galactic Exchange, smuggling, and gateway shortcuts. Amounts here are the sim's units; the screens show goods and credits × 100,000 (`07 D313`). Everything on this page runs in real days at every game length (`07 D322`). Trade is drawn on the map, so the player sees where goods flow, where pirates feed and where a blockade has cut a route.

## How it works

### Nothing teleports: physical logistics

The owner's redesign of 2026-11-08 (`07 D39`, built in M8b): resources never transmit magically through the empire but physically go place to place; resource flows to bases are managed, with self-sufficiency rewarded. It replaced every "nearest own market by hops" draw.

- **Local sourcing.** Every construction (a starbase's founding or upgrade, a ship in a yard, a station, a habitat) draws its daily bill only from the markets of its own system. The bill is posted as construction demand on the system's starbase market, and the trade solver imports what the system lacks like any other demand: with freight, transit days and piracy exposure. In-system markets ship to the starbase market in 1 day. A stalled construction names what it waits for. An order is refused only where the system has no own starbase (`01 §10.4`).
- **The construction ship carries nothing:** its bill is demand at the site's starbase market (`07 D39`, the spec session's call).
- **Colony ships** can only be built in the same system as a starbase with enough local resources (`07 D39`).
- **Fuel and alloys reach a starbase only by shipment;** docked fleets repair in alloys and refuel from that market (`01 §10.2`).
- **Energy crosses systems only as charged cells** (`docs/14 §2`); see [Economy and resources](Design-Economy-and-resources).
- **Cargo is physical.** A raiding fleet with no cargo space takes nothing (`07 D39`); a deep outpost's output fills a 500-unit hold that a freighter must collect (`01 §2.1`).
- **Self-sufficiency** (`07 D39` option A, the owner's call): imports pay only the network's freight, transit time and piracy exposure, and a starbase supplied from its own system gains a bonus. Each starbase keeps a rolling 90-day count of its upkeep and construction commodities (alloys, components, fuel, food, goods) that came from its own system against those imported. With local share `r`, it gains `25% × clamp((r − 0.5) / 0.25, 0, 1)` to build and upgrade speed, battery damage and hull, and the same share off its upkeep: nothing at half or less, the full bonus from 75% local (`01 §10.4`).

### The network: hubs, fields, spokes and legs

From `01 §8.1`, on the hyperspace grid of `07 D43` (there are no hyperlanes):

- **Hubs.** Every empire has at least one hub (the capital by default). A further hub is designated for 50 influence, from Era II, and needs an own starbase of size 2 or more in the system (`trade::hub_ok`). The AI designates a second hub at a market past 30 route days, or past 15 once eight colonies lie outside the home system and only the capital is a hub, upgrading that starbase first if only its size blocks it (`07 D55`). The player gets no prompt; the planet's Market tab says when a market can be a hub and shows its days to one (`01 §17`).
- **Fields.** Each hub keeps a Dijkstra search of route days from its cell over the month's hyperspace grid at freighter speed 100, through its empire's corridors, stopped once its targets (its empire's market systems, its hubs and its pact partners' hubs) are settled. Each hub is recomputed on its own day of the month, chosen when it becomes a hub as the day with the fewest hubs (earliest on a tie) and saved (`07 D268`), so every field is at most a month old. A corridor built, drifted or broken, or an ownership change, recomputes the fields concerned (`07 D46`). A drifted corridor, and a hub's own day with nothing changed, renew only the part of the field behind a changed step; the field is the same as from a new search.
- **Spokes and hub pairs.** Each market links to its nearest hub by route days, walked back along that hub's field (a spoke). Hubs link to each other (hub pairs) along the same fields. Commercial pacts link each party's hubs to the other's. Spokes, hub pairs and pact routes are the network's **legs**; each keeps the piracy regions it crosses with its days in each, the systems it passes (for blockades) and its corridor share.
- **A shipment route** is source spoke → source hub → hub pair → destination hub → destination spoke. A shipment arrives route days + 1 after dispatch; the inbound ring holds 64 days (`07 D46`).
- **In-system shipments** take 1 day, cost `amount × 0.125` freight, cross no region and are never blockaded from outside. Markets in a system that holds a hub are 0 days from it. A shipment that leaves a system adds 2.5 freight-days for each in-system end. The longest route is 60 days; longer routes are split at the hub (`07 D46`).
- **Corridors** give freight at half cost on a route's corridor share and +0.2 piracy security (`01 §2.1`).
- **The Mass Driver and the Conveyor** shorten routes: a linked pair of Mass Drivers cuts the days between them to a quarter (`07 D78`, `D283`), and a Conveyor cuts a route between two own markets in its radius to a tenth. Megastructures are on [Megastructures](Design-Megastructures).

### Freight capacity

Empire freight capacity, in tonnage per 30 days (`01 §8.2`):

```
capacity  = 100 base + Σ starbase freight by size + Σ Spaceports × 75 + Σ merchants × 10
spend     = amount × (routeDays + 2 × 2.5) × 0.05      // the corridor share at half
```

- The daily allowance is `capacity / 30`; unused allowance does not carry over. 100 units over 15 route days spends 100.
- Cross-empire shipments spend the **importer's** freight. Trade fleets add nothing to capacity (their cargo moves physically, `07 D275` call 1).
- **Utilisation** is the 30-day rolling share of capacity spent. The governor builds a Spaceport at the busiest market when it exceeds 80% (`01 §17`).
- A starbase that is new, grows or changes hands counts at once (since 2026-12-23; it was from the next day).
- Starting capacity is 295 per 30 days (base 100, the homeworld's size-2 Station 100, Highport's Spaceport 75, two merchants 20).

Starbase freight and piracy security by size (`01 §10.4`; security from `07 D291`, 2026-11-26, the owner's flatter curve `0.252 × size^1.2`; `data/content/starbases.json`):

| Size | 1 Outpost | 2 Station | 3 Starport | 4 Keep | 5 Bastion | 6 Fortress | 7 Citadel | 8 Bulwark |
|---|---|---|---|---|---|---|---|---|
| Freight | 25 | 100 | 150 | 200 | 250 | 300 | 350 | 400 |
| Security | 0.25 | 0.58 | 0.94 | 1.32 | 1.72 | 2.15 | 2.59 | 3.06 |

Before `07 D291` the security row ran from 0.15 at size 1 to 0.70 at size 8.

### Accessibility and the import cap

Each market has an accessibility factor (Starsector's), from `01 §8.2` with the gentler curve of `07 D193`:

```
accessibility = clamp(clamp(0.3 + 0.7 × (1 − daysToHub / 80) − 0.5 × maxPiracyOnSpoke, 0.1, 1.2) + modifiers, 0, 1)
```

`daysToHub` is the market's route days to its hub; `maxPiracyOnSpoke` is the worst region level on its spoke, its own region included. The modifiers are `market.accessibility` from techs, institutions and the Skyhook. The factor never passes 1. Imports into a market are capped at **`accessibility × 2 × demand` per day** (15% more with the Free Ports institution), and the cap counts **landed** tonnage: the dispatcher ships up to the cap ÷ the route's landed share, so a lossy route still lands its cap and pirates take more of the larger shipment (`07 D272`, the owner's call of 2026-11-20). A market with accessibility under 0.5 can therefore land at most `accessibility × 2` of its demand however much freight there is; that structural case is what the food buffer below covers (`07 D274`).

### The daily dispatcher

Per empire, then cross-empire, each tick after production (`01 §8.3`, with `07 D164`, `D236`, `D265`, `D272`; content `economy.json` `trade`):

1. **Positions.** Only markets below target or above 1.5 × target are considered. A market reorders once it is 20% under target (`trade.band` 0.20, raised from 0.10 by `07 D291` B, the spec session's call), so it refills in one lot about every 18 days. For each market and commodity: target = the policy target (default 90 × daily demand); position = stock + Σ inbound + 30 × (potential production − demand); deficit = max(0, target − position); surplus = min(stock, max(0, position − 0.5 × target)), keeping a half-target reserve and never promising unproduced goods.
2. **Push (extraction colonies).** A market with zero demand for a commodity and more than 10 in stock ships the excess to a market of its own system that demands it, else to its hub if the hub demands it, without waiting for a deficit there and outside the import cap. A starbase's market neither pushes nor is pushed to. This is how a mining dome's ore reaches the homeworld every day.
3. **Order.** Deficits are sorted by price ÷ base price, most stressed first (subsidised markets first, see below).
4. **Candidates.** Each deficit takes up to k = 6 candidate surplus markets reachable in the network, ordered by cost per unit landed:
   ```
   cost = (0.02 × routeDays + (1 − accessibility) + (blockaded ? ∞ : 0) + 0.06 × Σ (level × days)) / landedShare
   landedShare = Π (1 − min(1, lossMul × level × days)) over the regions crossed,  lossMul = 0.02
   ```
   A route landing under `landFloor` (0.5) is not used, the push included (`07 D164`). The shipment is min(deficit, surplus, source stock, the day's freight left ÷ the per-unit freight, the import cap). Stock is deducted from the source at dispatch.
   **Pooling** (PERF-D step 3, a `sim-change`, merged 2026-11-27): freight from another hub is pooled by hub and drawn from that hub's cheapest spoke first, so a deficit walks hub heads priced from stored spoke and hub-pair parts instead of pricing a route per source. The pooled dispatcher costs 11–12% less a ship call (`00-status`, DESIGN 2026-11-27).
5. **Losses.** In each region crossed at piracy level p for d days the shipment loses min(1, 0.02 × p × d) of what is left (`07 D291`, 2026-11-26; 0.05 from `07 D265` before it); the goods vanish and their value at the source price goes to the loot pool of the sector of the region's nearest system. Blockaded routes carry nothing. The remainder lands in the destination's inbound ring at slot routeDays + 1.
6. **Cross-empire** (after the domestic dispatch, against the partner's stocks as they stand): see commercial pacts below.
7. **Flows** are recorded per leg (30-day rolling) for the map layer and the market screens.

Two further rules sit beside it:
- **The starvation draw** (`07 D55`): a spoke whose food in stock and inbound is below 30 days of its net need (`trade.starvingDays` 30) draws on its hub below the hub's reserve, down to the hub's own 30 days of demand. It keeps no landed floor, since starvation outranks the reserve (`07 D164`).
- **Energy** never enters the source lists or the push; it reaches other systems only as charged cells (`07 D57`).

### Stock policies

Per market per commodity (`01 §7.8`): `auto` (the solver targets 90 days of demand; a port's refined fuel at least its reserve of 20, served after every other order, `07 D332`), `stockpile N` (target N; imports until reached), `export surplus above N`, `forbid import`, `forbid export`, and `ban` (M17d, below). Defaults are `auto` everywhere; never touching them is the low-overhead path.

### The spot market

Any market trades credits for goods with an off-map spot market at the **local** price (`01 §7.7`): `market.buy` creates stock at `price × 1.1` (times the empire's price index), capped at `max(0.2 × stock, 50)` units per commodity per 30 days as a rolling allowance; `market.sell` destroys stock at `price × 0.9`, uncapped. Both are external terms in the conservation test. Stock past capacity is sold at 50% of the price. The markets automation buys to cover a shortage while credits stay above 3 months of upkeep (`01 §17`).

**The food buffer** (`07 D274`, the owner's backstop, built 2026-11-21): on every colony's monthly governor timer, whether or not its governor is on, a market that makes less food than it uses is checked. If its imports cannot land its demand (access × `importCapMul` under `governor.bufferMargin` 1.1) or it is starving (30-day food satisfaction under 0.5), and its food stock plus inbound falls under 60 days (`bufferDays`) of demand, it buys food on the spot market up to 90 days of demand, within the allowance. It needs only the credits for the purchase, not the three-month reserve. It also tops up the system's own starbase market. The food row's Forbid import turns it off; the player's default is on, and the AI's is always on. The spend books on the purchases row.

### Commercial pacts and tariffs

- **Cross-empire trade needs a commercial pact.** Empire A's deficits draw on B's surpluses in step 6. A's ledger pays B's ledger at dispatch, at the source price times the ratio of the two empires' price indices (`π_A / π_B`, `07 D57`).
- **Tariffs** (MVP, `01 §8.3` step 5): A's trade policy sets the tariff t (free 0, protectionist 20%). It adds `3 × t` to the candidate cost and caps A's imports from B at (1 − t) × the accessibility cap. There is no tariff cash flow; tariffs act only through the solver.
- **Domestic sources first** (`07 D236`, the owner's call of 2026-11-17, T1 and T2 both): a pact source is a candidate only when A's own candidates cannot cover the deficit, and it ranks after them; A's pact imports over 30 days stay under `pactImportShare` (25%) of A's 30-day income. An empire with no income imports nothing over a pact.
- **AI pacts** (`07 D242`): an AI proposes Commerce only from year 25 (year 37 of a Normal game: the year takes the pace, `07 D322`), and only when it and the partner each hold 2 trade hubs and meet the budget's reserve. This replaced `07 D116`'s "AIs propose no commercial pacts to each other". Diplomacy itself is on [Diplomacy and war](Design-Diplomacy-and-war).

### Trade value

Clerks (2) and merchants (4) produce trade value, collected daily at the hub along the spoke (`01 §8.4`). Gross commerce `G = 4 × tradeValue`; the state's share converts at the hub by the commerce policy: `credits += taxRate × G × (1 − 0.5 × maxPiracyOnSpoke)`. At Standard this is exactly `Σ tradeValue × (1 − 0.5 × maxPiracyOnSpoke)`. Lost trade value feeds the loot pool, which gives piracy a reason to exist on every spoke.

### Piracy

Per **region** of 6 × 6 hyperspace cells (12 × 12 regions at Medium with the margin), `piracy ∈ [0, 1]`; a system's piracy is its region's (`01 §8.5`, `07 D46`). Daily, at 1/30 of these rates:

```
exposure = (unitsThrough30d + tradeValueThrough30d) / 100     // only cargo that survives the region counts (07 D165)
security = starbaseTerm (the best own starbase in the region; 0.25 at size 1 to 3.06 at size 8, 07 D291)
         + min(0.6, 0.2 × patrollingShipsInRegion)
         + 0.1 × claimedSystems / systems
         + (an intact corridor through the region ? 0.2 : 0)
         + the best active beacon whose radius reaches the region   // Beacon Spire 0.5 (3 cells), Hyperspace Anchor 1.0 (6)
piracy   = clamp(piracy + (0.05 × exposure − 0.08 × security − 0.01) / 30, 0, 1)
```

**Piracy at scale** (P-DELIV, `07 D291`, the owner's calls of 2026-11-26; built by track P, merged 2026-11-26). On 300-year runs, 30–51% of ordered builds waited over a year for stock. Every cross-system route to a waiting great work's market landed 0.00–0.47 of its cargo, under `landFloor`, so the dispatcher refused it. The cause was saturated piracy: a region's exposure grows with the economy without limit, while security was capped near 1.6. The owner chose option C plus the AI response (call 1), a flatter starbase curve (call 2) and the best beacon in a region counting (call 3):
- `lossMul` 0.05 → 0.02 in the landed share and the losses;
- the starbase security row above;
- the best active beacon (an anchor with a `security` value) in reach of a region adds to its security. `hyper::refresh_depth` folds it into `Hyper::region_beacon` when an anchor goes active or falls to ruin, and on load; it is derived and not saved;
- **the AI's answer** (planner only, on its planning day, `ai.json` `caps.piracyHigh` 0.6): a hub starbase in a region at that level upgrades toward the top size before its other upgrades, and while any of its starbases sits in such a region a beacon ranks first among its great works after the Kardashev gate, built at the most pirated of its largest starbases.

Measured over eight seeds × 300 years (`07 D291`): builds waiting over a year fell from a median of 45.8% to about 5.5–6.5%; unmet demand fell from a median of 17.4% to 8.8%; colonies outside home at year 100 rose from a median of 16.0 to 23.5. Regions stay saturated (the saturated share of regions with traffic at year 300 went from 60% to 65%), so piracy keeps its bite as cost and loot. Twice the freight now lands, which raised the dispatcher's cost; see [Architecture and performance](Design-Architecture-and-performance).

- **Loot and raiders.** Losses go to the loot pool of the sector of the region's nearest system. A pool over 2,000 drains 5% of its excess a month (`07 D288 §8`, merged 2026-11-25). When a sector's pool exceeds 2,000, a system in it has piracy over 0.5 and no friendly fleet is there, `clamp(lootPool / 1,000, 1, 8)` raiders appear with stance raid, joining a raider fleet already there up to 8 ships; the pool loses 1,000 per raider (`07 D174`). Raid fleets were bounded as a bug fix after Huge galaxies grew to 58,717 pirate ships (`07 D174`).
- **Pirate behaviour.** Raiders engage civilian ships and weaker fleets and flee stronger ones; in raid stance they take 10% of a market's stock per 30 days; after 180 days unchallenged they found a pirate base (+0.3 to the region's piracy, once, until destroyed); after 360 days unchallenged they retire, returning 1,000 per ship to the pool. A beaten pirate fleet that isn't a crisis's retreats to the nearest system where no one else's fleet or live starbase stands, and to the nearest system where there is none (`07 D315`, merged 2026-12-03).
- **Route exposure** is Σ level × days over the regions crossed; it feeds the solver's cost and the landed share.
- **What moves a region, in the game.** With the Trade Layer on, pointing at empty space in a region where the player knows a system, or at the Pirates line of a system's panel, lists what moves the level: goods and trade value passing through, the strongest starbase, ships on patrol, claimed systems, a beacon road, a Beacon Spire or Anchor, laws and Great Works, events, and the steady decay, each with its amount in 30 days (`trade::piracy_stack`, the sum the daily pass uses; `track-u-piracy`, 2026-12-25).
- **Worked examples** (`01 §8.5`, 50 units per 30 days through one region): an unclaimed region climbs from 0 to 0.5 in about 33 months; two patrolling corvettes (security 0.4) bring 0.5 down to 0.2 in about 18 months. Inside owned space a size-1 starbase alone holds piracy flat below about 60 units per 30 days (76 with the region fully claimed), a size-2 Station below about 113 (129), a size-4 Keep below about 231 and a size-8 Bulwark below about 510. An intact corridor adds about 32 units, a Beacon Spire about 80 and a Hyperspace Anchor about 160. Heavy hub spokes (several hundred units per 30 days) need developed starbases, patrols, corridors or beacons even in owned space.
- **Player counters:** patrol-stance fleets, starbase sizes and hangar modules, beacons, shorter spokes (more hubs), fewer trade-dependent planets. Rising piracy shows on the trade layer as a soft red haze that widens and thickens with it, in the regions where the player knows a system; weak pirates are plain to see too, and storms and far clouds lose their red while the layer is on (2026-12-25).

### Blockade

A route is **blockaded** when a system it passes holds a hostile fleet with blockade stance (`01 §8.1`). A blockaded route has infinite cost in the solver and carries nothing; blockaded legs are barred on the map. A blockade at either gate system closes a gateway jump (`07 D283`), and a blockade in its system closes the Galactic Exchange (`07 D275`). In-system shipments are never blockaded from outside. Separately, a fleet at a colony of an empire it is at war with steals 5% of the market's stock per 30 days into its cargo (`01 §10.6`).

### Trade fleets (M17a)

The owner's calls of 2026-11-21 (`07 D275`), built and merged 2026-11-22:

- **Routes.** `AssignTradeRoute` gives a freighter fleet (any fleet with cargo room; escorts merged into it ride along) a route between two own markets, or an own market and a pact partner's. The player picks up to three priority commodities; by default the destination's three most stressed commodities the source can spare.
- **Loading and unloading.** Docked at the source it loads each priority's stock above half its target (the dispatcher's reserve). Docked at the destination it unloads into stock **outside the import cap and the freight allowance**, which is what a convoy is for. A convoy adds nothing to freight capacity (call 1 A; `01 §8.2`'s trade-fleet capacity term was dropped).
- **The leg** is an ordinary fleet move with fuel, storms, intercepts and incidents. A convoy destroyed loses its cargo to the sector's loot pool. A convoy that flees a battle, or loses its order to a rival in its way (`explore::jump`, `explore::fail_order`), frees its route, and with standing orders on it takes a new one when next idle. A war declared or joined while fleets fly hyperspace routes planned at peace reruns `hyper::refresh` for the new side's fleets in hyperspace, so routes that cross on a cell and day intercept instead of passing through each other; the cost falls on the war's first day only (the war-time route refresh, the owner's call, track C, merged 2026-11-30; `00-status`).
- **Cross-empire** unloading pays as the dispatcher's pact flows do (source price × the indices' ratio, no tariff cash); no pact, no route.
- **Insurance** (call 2 A): every empire may insure a route; each loaded leg pays 1.2 × the expected loss × the hold's value at the source price. A convoy lost is paid its cargo and its freighter's alloys, whichever ship leads the fleet. Premiums and payouts book on the ships expense row.
- **Automation.** An idle freighter with automation on (never a Salvage Ship, whose hold is for wreckage) takes a route from its capital's market to an own market in another system that cannot land its demand (`07 D274`'s test). The AI builds up to two freighters (`ai.caps.tradeFleets`) while it has capped markets. That comes late: in six Medium games (2026-12-23; lengths 300 and 450, 200 years each) the first trade fleet sailed between years 21 and 40, and by year 100 there were 14 to 16 freighters among eight empires.
- **Hulls.** The Freighter carries 150; the small and large freighters carry 60 and 400 (`hulls.json`).

### Subsidies and embargo (M17b)

Built 2026-11-22 (`07 D275` calls 5 A and 6 A, `01 §8.7`):

- **Subsidy.** `Subsidize { market, level }`, levels 1–3, multiplies every stock target of the market by 1.5 / 2 / 3 and sorts its deficits first in the dispatcher, for level × 0.05 × Σ base price × demand a day, booked on the edicts row. It raises targets only (the price step keeps its own target) and does not lapse in debt.
- **Embargo.** A diplomatic action that closes a commercial pact for 5 years and bars a new one, at −50 opinion with the target and −10 with its pact partners; convoys' routes between them are freed. It cannot be lifted early. The AI embargoes each rival it holds, one a plan.

### The Galactic Exchange (M17c)

Built and merged 2026-11-23 (`07 D275` call 3 A; the spec session's call to trade it as a pseudo pact partner, 2026-11-22):

- **Where.** A neutral market of the unowned row at the unclaimed system nearest the centroid of the first three pact-holding empires' capitals, founded on the third empire's first commercial pact (or monthly when absent, for older saves). No one owns it; there is no Exchange treasury.
- **Members** are empires with any commercial pact. In step 6, after a member's own pact sources, one Exchange candidate is tried per deficit: the member buys from the Exchange's stock at index × 1.05 × its price index, within the pact-import share. Each member's market offering most sells surplus into it at index × 0.95 × its price index while it is under target (one sale per member and commodity a day).
- **Index and target.** Monthly, per commodity, the index is the members' demand-weighted median price (base price while no member demands it); the target is 90 days (`trade.exchangeDays`) of the members' median market demand.
- **Embargoes leave it alone:** its stock is pooled, not any one empire's, and the Exchange's code reads no embargo. An empire left with no commercial pact stops being a member.
- **Freight is real.** Shipments run over a lossy leg from the member's hub field to the Exchange's cell, losing cargo to piracy like any. The pillar is a physical economy, so lossy freight is the point (the spec session's call, 2026-11-22). The 5% fee each way is money destroyed (buys) and created (sales). Exchange tonnage counts toward economic victory's cross-empire tonnage.

### Smuggling (M17d)

Built and merged 2026-11-23 (`07 D275` call 4 B):

- **Contraband.** A sixth stock policy, `ban`, per market: its target is 0 and no legal import reaches it (dispatcher, push and food buffer). Its black-market price is the market price, at most twice base, read at sale.
- **Detection.** A market's empire catches a smuggler where it patrols the system, with a chance of 0.3, cut by a quarter for each Smuggling rank. A catch seizes the cargo into that market, fines 50 (50 plain credits for a lone Trader, 50 at faction scale for a company or a ruler, `07 D313`) and adds to the region's detected smuggling, which fades over 360 days.
- **The persona.** With its transponder off it may trade where outlaw and sell contraband at the black-market price, untaxed; Smuggling grows by such trades. A catch also costs reputation.
- **AI smugglers** (the owner chose B, AI empires too): on its planning day an AI runs up to two smuggling routes into the nearest rival market (rivalry or war) that bans a good one of its markets makes in surplus, when the margin beats the catch risk. It takes an idle freighter first, else one off a legal route. A caught AI smuggler costs −15 opinion for a year and a year's cooldown; the rival's patrol choice weighs detected smuggling beside piracy.

### Hyperspace Lock trade (M19a)

The owner's call of 2026-11-23 (`07 D283` call 1 A: a route shortcut, as the Mass Driver's), merged the same day. An empire's own hub pair jumps when both hubs' systems hold a Hyperspace Lock it may use (its own, an ally's, or an open-borders partner's, as fleets use them) and the jump is quicker than the flown route. The jump's leg takes the gateway's days, crosses no piracy region, loses nothing, has no corridor share, and is closed by a blockade at either gate. Freight is paid on the shorter days only. It is derived at route time, with no field rebuild when a gate is built or falls. Pact routes and the Exchange's legs still fly (their hub pairs are two empires').

**Energy** (`07 D277` O3, the `D292` rider; merged 2026-11-28): a Lock is shut, for fleets and trade, while its starbase market holds no energy. A fleet's crossing needs 20 energy a unit of its hull size at that market and debits it (`07 D277 §23`). A trade jump draws none; it needs only a Lock that is not shut.

**The AI.** M19c (`07 D283` call 5 A, merged 2026-11-23) made T2's great-works advisor rank works by the personality's need after the Kardashev gate, with gates among the works it ranks under the economy weight, so an AI may order a Hyperspace Lock (`07 D283`, M19c build record). M19's other phases moved out: the ascension paths (M19b) go to a later milestone and terraforming (M19d) to TF1 (`05` M19 row, `07 D283`).

### Map visualisation

The trade layer is part of MVP and is the pillar "trade is visible" (`01 §8.8`): each leg drawn along its route's cells, width proportional to 30-day tonnage, coloured by dominant commodity; hubs ringed; piracy haze per region; blockaded legs barred; shortages as a pulsing market ring; goods in transit as moving ticks along the route; the player's trade routes from source to destination, as wide as the freighter's hold (`07 D275`). The hyperspace layer shows clouds, storms, corridors and the deep (`07 D46`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Physical logistics | Nothing teleports; every construction draws from its own system; imports through the trade network; self-sufficiency rewarded with up to 25%. Replaced every "nearest own market by hops" draw | 2026-11-08 | `07 D39` |
| Hyperspace routes | Hub fields over the hyperspace grid, regions of 6 × 6 cells, 60-day route limit, a 64-day inbound ring. Replaced hyperlane hops | 2026-11-13 | `07 D43`, `D46` |
| Second hub | Past 30 route days, or 15 once eight colonies lie outside home. Replaced `01 §17`'s 30 days alone for the AI | 2026-11-13 | `07 D55` |
| AI commercial pacts (first) | AIs propose no commercial pacts to each other; superseded by `D242` | 2026-11-14 | `07 D116` |
| Pirates bounded | Raids merge into a standing pirate fleet up to a cap and retire to the loot pool | 2026-11-16 | `07 D174` |
| Landed-share pricing | Sources priced per unit landed; routes landing under 0.5 refused | 2026-11-17 | `07 D164` |
| Surviving cargo counts | A region's traffic counts only what survives it | 2026-11-17 | `07 D165` |
| Accessibility curve | `accessibility.days` 40 → 80 (gentler) | 2026-11-17 | `07 D193` |
| Pact trade protects the importer | Domestic sources first (T1) and pact imports capped at 25% of income (T2) | 2026-11-17 | `07 D236` |
| AI pacts from a buffer | Diagnose first (B), then pacts only from a strong buffer; built as the year-25, two-hub, reserve floor | 2026-11-17; 2026-11-18 | `07 D235`, `D242` |
| Piracy loss weight | `lossMul` 0.1 → 0.05 in the landed share and the losses (option A); a 0.3 floor and AI patrols against refused routes not chosen | 2026-11-19 | `07 D265` |
| Balanced hub days | A new hub takes the least-loaded day of the month, saved. Replaced market id mod 30 | 2026-11-20 | `07 D268` |
| Import cap on landed tonnage | The cap counts landed tonnage; the dispatcher ships up to cap ÷ landed share. A food buffer or auto-buy for small import-fed colonies not chosen | 2026-11-20 | `07 D272` |
| Supply resilience | AI site choice weighs food resilience and vetoes farmless unreachable sites (D), with a food buffer as the backstop (B); a food floor on the import cap (C) not chosen | 2026-11-21 | `07 D274` |
| M17's six calls | Convoys physical only (capacity term dropped); insurance for every empire at 1.2 × expected loss; the Exchange a neutral unowned station with a 5% fee; smuggling with AI smugglers (B); three subsidy levels; embargo as `§8.7` with the AI using it | 2026-11-21 | `07 D275` |
| Exchange as a pseudo pact partner | Members trade with the Exchange through step 5 over lossy legs (A), not an off-map spot market (B) | 2026-11-22 | `07 D275`, DESIGN |
| Hyperspace Lock trade | A route shortcut for an empire's own hub pairs (A), not lock edges in the fields (B) | 2026-11-23 | `07 D283` |
| AI megastructure advisor | M19c folded into T2's works advisor (need by personality, a first-stage upkeep reserve); ascension paths moved out of M19, terraforming to TF1 | 2026-11-23 | `07 D283` |
| Piracy at scale (P-DELIV) | Option C plus the AI response: `lossMul` 0.02, a flatter starbase security curve (`0.252 × size^1.2`), the best beacon in a region counting (Spire 0.5, Anchor 1.0); `trade.band` 0.20 | 2026-11-26 | `07 D291` |
| New CPU lines, then PERF-D | Merge D291 with new year-150 lines (6.77 µs a colony after correction) and win the cost back in a dispatch rework (PERF-D, track P) | 2026-11-26 | `07 D291`, DESIGN |
| PERF-D pooling | Freight from another hub pooled by hub, drawn from that hub's cheapest spoke first; aimed at the D291 line, since the pre-D291 lines were out of reach | 2026-11-27 | DESIGN, `00-status` |
| Lock energy | A Lock is shut while its market holds no energy; a fleet's crossing pays 20 energy a unit of hull size | 2026-11-28 (built) | `07 D277` O3, `D292` |
| War-time route refresh | A war declared in transit reruns the new side's hyperspace routes so they can intercept | 2026-11-30 (built) | `00-status` (track C) |

## Not yet built or still open

- **AI patrols against refused routes** (R2 of `07 D265`) are kept as a later design option.
- **Narrowing each field's pact targets** (S2 of `07 D267`) would change pact routes and is not built.
- **The dispatcher's cost.** PERF-D (merged 2026-11-27) brought the Medium year-150 tick back to `07 D291`'s line of 6.77 µs a colony, not to the owner's original 5.09 µs or a web build at 300 ticks/s (`07 D300`). An event-driven wake for cells that shipped nothing (at most about 6% of the tick) was measured and not built (`07 D291`). A walk cut proposed by track M ("C2 at this scale", `07 D274`) is not built either.
- **PERF-2 and PERF-2b** (`07 D300`) merged on 2026-12-07 with an exact dispatcher shortcut: the daily tick at year 150 fell from 3,909 to 3,320 µs, under its line, with the same results. The larger lever, trade dispatch driven by change instead of re-planned daily, is not built.
- **Hub food forwarding** and a **perishable stock target** are not built; long-spoke food stays a probe for the MVP (`07 D194`, `D195`).
- **The war-storm stress row** (a Huge total war) runs about 64 ms a day, over its budget (issue 2, `CHANGELOG.md` 0.3.1).
- **Small craft and ports for a lone trader** (SC3) and **trader contracts** (SC4) are not built (27 The scale of money).
- **Owner review still open:** the M5 calls (`07 D34`) and the M8c calls (`07 D46`) stay on DESIGN's open list.

## Discrepancies noted

None open. Those listed here before were settled against the code and `01` on 2026-12-21.

## Sources

- SPEC.md
- 01 §2 Galaxy generation (corridors, deep outposts)
- 01 §7.7 Buying and selling
- 01 §7.8 Stock targets and policies
- 01 §8 Trade routes and logistics
- 01 §8.1 Network
- 01 §8.2 Capacity
- 01 §8.3 Daily trade dispatch
- 01 §8.4 Trade value
- 01 §8.5 Piracy
- 01 §8.6 Trade fleets
- 01 §8.7 Subsidies and embargo
- 01 §8.8 Map visualisation
- 01 §10.2 Movement and logistics
- 01 §10.4 Starbases
- 01 §10.6 Raid stance and cargo
- 01 §17 Automation defaults
- 05 Milestones (M5, M8b, M8c, the 1.0 table: M17, M19)
- 07 Decisions: `D39`, `D43`, `D46`, `D55`, `D57`, `D78`, `D116`, `D164`, `D165`, `D174`, `D193`–`D195`, `D235`, `D236`, `D242`, `D265`, `D267`, `D268`, `D272`, `D274`, `D275`, `D277` (O3), `D283`, `D288` (§8), `D291`, `D292`, `D300`, `D313`, `D315`, `D322`
- 14 The resource model
- 00 Status (merge records, 2026-11-21 to 2026-11-30)
- 08 CPU budget §1 (the D291 lines)
- DESIGN.md (pillars, autonomous calls, change log)
- Research: supply diagnosis (2026-11-16)
- Research: shortage diagnosis (2026-11-19)
- Research: shortage options (2026-11-19)
- `data/content/economy.json` (`trade`, `piracy`, `governor` values)

## Related pages

- [Economy and resources](Design-Economy-and-resources)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Starbases](Design-Starbases)
- [Ships and fleets](Design-Ships-and-fleets)
- [Combat](Design-Combat)
- [Megastructures](Design-Megastructures)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Factions and characters](Design-Factions-and-characters)
- [AI and victory](Design-Ai-and-victory)
- [Presentation and UI](Design-Presentation-and-ui)
- [Architecture and performance](Design-Architecture-and-performance)
- [Overview](Overview)


---

# Ships and fleets

**Status:** built, as of 2026-12-24. The hull catalogue and fleet hierarchy in H1 (2026-11-13), on M8's ships and logistics; the persona's per-ship fitting in M12a and its officers in M12b; the AI navy scale-up (`07 D290`) merged 2026-11-28, with gas limits (`07 D299`: D290b 2026-11-29, D290c 2026-11-30). Capital complements (`05 H2`, `07 D288`): H2a, H2b and H2c merged 2026-11-30 to 2026-12-01, H2d (the AI's side) and H2e-1 (clamps on the player's own designs, save 91) on 2026-12-17; H2e-2, the designer's escort picker and the fleet manager's escort figures, was built on 2026-12-24. The full weapon roster came with CW3 and CW4 (2026-12-04), in-place refits with CW5a (2026-12-05), crews with CR1–CR6 (2026-12-13 to 15) and per-hull durability with HB1 (2026-12-17).

Ships are known by named hulls (98 in the catalogue) while six general size classes carry the rules, in the manner of Starsector. Each hull belongs to one of six design lineages, is fitted from an ordnance-point budget with weapons, fighter wings and hull mods, and carries one ship system. Ships sail in fleets that are divided automatically into squadrons and task groups under a doctrine, supplied with fuel and readiness from starbases and support ships. The persona's own fleet is the only one fitted ship by ship; navies use designs.

## How it works

### Size classes

Six classes carry the rules (`07 D70`; `13 §2`). Classes are data in `hulls.json` (`tactics.classes`), so no code names a class (`07 D69`). A seventh class row, `starbase`, holds the starbase's tactical shape.

| Class | Role (`13 §2`) | Commanders | Pilotable | OP scale (mods) | Size | Radius | Turn |
|---|---|---|---|---|---|---|---|
| Fighter | strike craft in wings of 1–6, launched from hangars; not built alone | 0 | no | 0 | 0.25 | 8 | 200 |
| Frigate | screens, raiders | 0 | yes | 1 | 1 | 18 | 120 |
| Destroyer | escorts, gunships; the largest pilotable class | 0 | yes | 2 | 2 | 28 | 80 |
| Cruiser | line, carriers | 1 | no | 3 | 4 | 44 | 45 |
| Capital | battle line, carriers | 2 | no | 5 | 8 | 66 | 25 |
| Super-capital | flagships of a navy | 3 | no | 8 | 16 | 95 | 15 |

Size, radius and turn are the `tactics.classes` values in `data/content/hulls.json`; commanders, piloting and the OP scale are stated in `07 D65`, `D69` and `D70` and match that file. A hull short of its commanders fights at 0.75 rate of fire, thrust and turn rate (`07 D65`; see [combat.md](Design-Combat)).

**Yards.** A hull needs a starbase whose size's yard allows its class (`01 §10.1`, `§10.4`). Capitals build at a Bastion (size 5); super-capitals at a Fortress (size 6) and above (`07 D71`), or at a Shipyard Ring, whose `yard` hook builds super-capitals with 2 extra slots and repair × 2 (`07 D79`), or up to capital at a Fleet Drydock (CR6; see [megastructures.md](Design-Megastructures)). The full ladder in `data/content/starbases.json` is Outpost civilian, Station frigate, Starport destroyer, Keep cruiser, Bastion capital, Fortress, Citadel and Bulwark super-capital.

### Lineages

Lineages are design philosophies, not quality tiers (`13 §3`). Three are core and buildable from the start; three are exotic (`07 D70`).

| Lineage | Philosophy (`13 §3`) | Source (`07 D71`) | Classes it covers | Resolver dealt / taken |
|---|---|---|---|---|
| **Forge** (core) | heavy armour, kinetic and missile mounts, slow, cheap to repair | start | frigate to super-capital | 1.1282 / 0.9724 |
| **Line** (core) | balanced armour and shields, mixed mounts | start | frigate to super-capital | 1 / 0.9288 |
| **Lumen** (core) | light armour, strong capacitors and shields, energy mounts, fast | start | frigate to super-capital | 1.3213 / 1.1493 |
| **Veil** (exotic) | phase/void hulls that slip out of combat space | the tier-3 physics tech Veil Drives, after Corridor Stabilisation | frigate to capital | 1.2867 / 0.9208 |
| **Precursor** (exotic) | unique systems no tech reaches | not buildable: derelicts in a fifth of looted deep caches | frigate to super-capital | 0.6031 / 0.8933 |
| **Automata** (exotic) | the deep faction's hulls | not buildable: derelicts from caches; capture by Boarding planned | frigate to capital | 1.5189 / 1.8212 (a capital takes 1.1364) |

The class coverage and the dealt/taken multipliers are `lineages[]` in `data/content/hulls.json`; the multipliers are the resolver's per-lineage levers (`07 D72`), last fitted in HB1 (2026-12-17). They exist to make the fast resolver agree with the tactical engine and are not bonuses in a played battle. A derelict exotic hull joins the looting fleet at half hull (`07 D71`). Each lineage has a colour shown on the ship's core (`07 D71`).

**Pirate conversions.** Pirates field Mk II conversions of core hulls with extra mounts and built-in d-mods (`13 §3`); the catalogue's raider hull is the Brigand Mk II.

**Civic and species flavour.** Civics and species traits add modifier rows to lineages; no hull is species-locked (`13 §3`). Built rows (`07 D71`), applied to an empire's design stats and to its ship builds' daily draws:

| Civic | Effect |
|---|---|
| Martial Code | Forge builds 10% cheaper |
| Merchant Republic | Line builds 5% cheaper |
| Technocracy | Lumen +5% shields |

Hulls are drawn as 3D models in battle, in the Fleets view, in the designer and in flight (2026-12-15; `docs/31`), and warships in the system view (2026-12-22; `docs/41`), where the player's own fleets show up to four of their ships (2026-12-23): 18 models, three styles for each of the six classes (`07 D311`, `D312`), with the design's own look and paint, and a part standing on each mount for the weapon fitted there. No named hull has a model of its own. G2's sprites (`05 G2`) stay for the map, and stand in on the web until the models have loaded.

### The catalogue

H1 built 94 hulls (`05 H1`): 64 military, 12 fighters, 16 support and civilian, and 2 deep encounters (the Brigand Mk II raider and the Void Leviathan). `hulls.json` now holds 98: two super-heavy wings (Lumenwisp and Slagmaw) and two precursor-site guardians, the Crossing Warden and the Foundry Sentinel, whose names are still marked as placeholders. By the file's `role` that is 63 military, 14 fighters, 16 civilian and 5 pirate; the Cogwarden, counted as the seventeenth destroyer below, carries the pirate role. All names are original (`07 D71`). The twelve pre-H1 hulls keep their ids and indices and take new names: corvette Bannerwick, destroyer Halyard, cruiser Lodestar, battleship Grandmarch, automaton Cogwarden (`07 D69`).

`13 §4` asked for 16 / 15 / 13 / 10 / 4 per class, which sums to 58, not 64; the build makes 64 as **18 frigates, 17 destroyers, 14 cruisers, 11 capitals and 4 super-capitals**, of which 6 Veil, 6 Precursor and 6 Automata (`07 D71`).

Military hulls by class and lineage (display names from `data/content/strings/en.json`):

| Class | Forge | Line | Lumen | Veil | Precursor | Automata |
|---|---|---|---|---|---|---|
| Frigate (18) | Rivetjaw, Cinderling, Slagbiter, Anvilkin | Bannerwick, Tidewarden, Quillon, Gallowglass, Keelrunner | Glasswing, Prismfin, Sunthread, Lanternmoth | Hushwing, Duskglass | Firstlight | Cogling, Rustwasp |
| Destroyer (17) | Slagwall, Pitforge, Breakwater, Cindermaul | Halyard, Warrantor, Keelmark, Morrowgard | Shimmerline, Aureole, Flarewing, Beamglass | Nightveil, Gloamskiff | Oldcrown | Gearmantis, Cogwarden |
| Cruiser (14) | Smeltmaster, Crucible, Ingotreach, Pyreholt | Lodestar, Constancy, Ironwake | Prismata, Halobright, Glintcrown | Umbravault | Firstwatch, Elderwatch | Cogcathedral |
| Capital (11) | Mountainforge, Anvilthrone, Cinderhall | Grandmarch, Sovereignty, Steadhold | Sunvault, Dawnspire | Eclipsehold | Eldermonarch | Cogmonolith |
| Super-capital (4) | Worldanvil | Concordance | Lightmother | — | Eldest | — |

Fighter wings (14, role `fighter`, carried in bays, not buildable alone): Dartfly, Needlejack, Pikebolt (Line); Whipsting, Emberbee, Burrfly, Slagmaw (Forge); Sparkmoth, Glowmite, Thornseed, Lumenwisp (Lumen); Wraithlet (Veil); Eldermote (Precursor); Cogspark (Automata).

Support and civilian hulls (16): Science Ship, Construction Ship, Colony Ship, Light Freighter, Freighter, Heavy Freighter, Light Tanker, Tanker, Heavy Tanker, Troop Transport, Passenger Liner, Salvage Ship, Explorer, Tug, Repair Ship and Supply Ship. They carry plain job names since 2026-12-22 (the owner: "Plain job names"; `docs/DESIGN.md` has the names they had before). The light and heavy freighters, the three tankers, the liner, salvage ship, explorer, tug, repair ship and supply ship are new in H1 (`07 D71`). The Passenger Liner and the Salvage Ship have no job in the sim, so since 2026-12-21 no yard builds them and neither the build list nor the designer shows them (the owner: "Remove them from build list, scope jobs for them"; `docs/40` has the jobs). A save that has one keeps it.

**Balance.** The owner's target since 2026-12-25 (`07 D350`): in the middle of its tiers, ten ships of any warship hull match 8 to 12 of its class's standard ship, and at no tier fewer than 7 or more than 14. `tools calibrate` counts it tier by tier, both sides fitted automatically with the parts and ship technologies of that tier, in open space with full commanders. 26 of the 58 hulls miss it today; their strengths are the next step.

Before that, a hull was judged by its share of wins at equal numbers, with every component open. In H1 two passes moved 47 hulls and brought them all inside (`07 D71`, `05 H1`). The combat rework undid that, and **HB1** (merged 2026-12-17, the owner's "Fix by cause") put it back: carriers pick their strongest wing, the two new wings take tier-1 guns, and 30 hulls have their own durability factor of 0.825 to 3.0 on hull, armour and shields together, already in their rows. The owner widened the band's top to 85% for precursor hulls. Two hulls were outside it then (`00-status.md`); the count by tier found many more.

`01 §10.1` prints the four Line reference hulls and the common civilian hulls; every other hull's numbers are its `hulls.json` row.

### Hull schema

A hull row holds (`13 §4`, `05 H1`): size class, lineage, role, tech unlock and the yard class needed; ordnance points; mounts (size S/M/L × type); hangar bays; one ship system; built-in hull mods; hull, armour sectors, shields and capacitor; speed and turn rate; logistics (fuel per jump, cargo, crew minimum and maximum, supply use); readiness; and a composition cost used only by the AI and auto-design, never a deployment limit.

### Mounts, ordnance points and fitting

**One layout for designs and fitted ships** (`07 D69`). A design is `fit: [u8; 24]`: slots 0–15 are its mounts in the hull's order (a weapon, or a fighter wing on a bay), slots 16–23 are eight hull mods; `u8::MAX` is empty. The persona's per-ship fitting reads the same 24 bytes.

**Mounts** are a size (S, M, L) and a type: kinetic, energy, missile, hybrid (kinetic or energy), universal, a bay (`B`, wings only) or a spinal (`X`, spinal weapons only: one on each capital, two on the Worldanvil and the Eldest, one on the other super-capitals). A weapon fits a mount of its size or larger and of its type (`07 D69`).

**Ordnance points (OP)** (`07 D69`):

| Item | OP |
|---|---|
| Weapon, S / M / L / X | 5 (a few 4) / 10 / 20 / 40 |
| Fighter wing | its own OP (8–16 in `hulls.json`) |
| Escort clamp, M / L | 10 / 20 |
| Hull mod | its base OP × the class's `opScale` (frigate 1, destroyer 2, cruiser 3, capital 5, super-capital 8) |
| Built-in hull mod | free |
| Unspent OP | becomes capacitor at `capPerOp` = 6 shields per point |

`datacheck` checks every hull's auto-design against its budget, over every component and over the starting set; `DesignCreate` refuses a design over budget (reason `Power`). Civilian and support hulls carry no OP and are unfitted (`07 D69`).

**Components** (`data/content/weapons.json`, 121 rows, and `hulls.json`, 56):

| Kind | Count | Rows |
|---|---|---|
| Weapons | 121 | 16 classes over tiers 1–7 (ballistic, rail, beam, plasma, missile, torpedo, point defence, flak, ion, disruptor, arc, siege, spinal, phase, nanite, harmonic); 7 are known at the start, 97 open with ordinary techs and 17 with a tech that has to be found (marked `salvage` or `capture` in the file) |
| Fighter wings | 14 | one per fighter hull |
| Hull mods | 37 | base OP 0–4; three are d-mods, flagged `dmod` and refused in a design (`07 D69`); four are counters to statuses (CW2) |
| Combat computers | 3 | picket, line, artillery |
| Escort clamps | 2 | M and L mounts (`07 D288`) |

Since CW1 (merged 2026-11-30) each weapon carries a damage type in place of its penetration values: kinetic ×1.5 against shields and ×0.6 against armour, energy the reverse, explosive ×1 / ×1, and dual weapons half kinetic and half energy; a few carry `pierce` (`07 D298`). Each weapon has a range band, damage, cooldown in days, accuracy and tracking. CW3 and CW4 (2026-12-04) replaced M8's 12 weapons with this roster; see [combat.md](Design-Combat).

**The computer stays the hull's**, set by its role, with no computer slot (`07 D69`). In the resolver the computer type picks targets (smallest, largest, nearest); since CW7 the range a ship closes to is its doctrine's or its officer's (`01 §10.3`).

### Ship systems

Ship systems are data: 32 systems over 8 kinds, one per hull, shared across hulls, each with power, seconds and cooldown. The tactical engine runs them; the AI triggers each kind on its own condition, and a pilot triggers it with F (`07 D69`).

| Kind | Systems in `hulls.json` |
|---|---|
| burn | Sprint Coil, Lunge Drive, Surge Vanes, Comet Kick |
| damper | Brace Field, Kinetic Sponge, Stone Skin, Bulkhead Lattice |
| overdrive | Breech Rush, Hot Loader, Volley Fervour, Gunlock Surge |
| phase | Veilstep, Ghostfold, Umbral Slip, Fade Gate |
| flare | Chaff Bloom, Glint Swarm, Decoy Fan, Mirror Spray |
| uplink | Spotter Net, Range Sextant, Longsight Mast, Plotting Choir |
| repair | Mender Swarm, Weld Choir, Scab Foam, Patchwork Drones |
| capacitor | Charge Well, Static Bank, Arc Reservoir, Flux Flush |

(System names are the `systems[]` ids in `data/content/hulls.json`, title-cased.)

### Designer and auto-design

A design is a hull plus its fit within the OP budget (`07 D69`). **Auto-design** is the default: it generates a sensible design for each hull when new components are researched (`01 §10.1`). A role whose best gun on a mount scores under 70% of the best that fits there is left out on it (`07 D350`). The player may make designs in the ship designer (`05 H1`), whose larger view shows the ship over the whole console (2026-12-21).

**In-place refits** (CW5a, merged 2026-12-05, save 75; `docs/24 §5.4`). A design names its successor. A ship on a replaced design refits where its fleet stops at an own yard: a construction that takes a yard slot, a fifth of the hull's build days and the share of its bill its changed slots take. The owner of a design can turn this off on its card (`DesignUpgrade`). On loading a version-14 save every design is refitted by auto-design from what its empire knows (`07 D69`).

### The persona's fleet: per-ship fitting

Only the persona's personal fleet gets per-ship state (`07 D44`, `01 §19.1`):

- **Refit** (`Captain::Refit`) gives a ship its own design row, at a starbase the persona's empire owns or where it is trusted; its d-mods stay; the fit passes the design rules with the components the persona's empire or the yard's owner knows; its OP less the s-modded hull mods must fit the hull (`07 D135`).
- **s-mods.** A story point builds a hull mod into a ship, its OP off the budget (`07 D134`).
- **d-mods** are lasting damage carried by salvaged or badly repaired hulls (`01 §19.1`). A refit keeps them. `01 §19.2` has the Damage Control skill remove one at a starbase for alloys and Boarding leave fewer on salvaged hulls; neither is built. As built Damage Control's ranks mend the personal fleet 25 / 50 / 75% faster (`persona.json`).
- **Templates** (`Captain::Template`) make a ship's fit an empire design with its d-mods cleared and no s-mods, which the empire's yards build like any design (`07 D135`).
- **Officers** (M12b): a leader class `officer`, assigned to a ship of the personal fleet, with two traits that add skill. There are 2 slots plus `persona.officers` (Coordination ranks, the neural link implant). Each officer's skill adds 2% to the personal fleet's damage, spread over its ships. A lost ship frees its officer; a companion officer whose loyalty reaches 0 leaves and takes their ship (`07 D140`).
- **Size cap.** The personal fleet holds at most `4 + renown / 50` ships; merges past it are refused (`07 D134`, `01 §19.2`).

### Capital complements (H2)

The owner's direction of 2026-11-24 (`07 D288`): bias the AI toward large capital ships; from the mid game, corvettes (the 18 military frigates) ride inside capitals as escorts instead of separate ships; the persona's fleet and live battles are unchanged; the goal is far fewer ship rows in big wars, against AI corvette spam. Her model is Starsector's carriers and fighter wings. "Carriers over battleships" is a fitting choice on the same capital hulls, not a class. She made ten calls the same day (`07 D288 §1`). The milestone `05 H2` was split into H2a to H2e (`05 H2`).

**Built (H2a 2026-11-30, H2b and H2c 2026-12-01, save 59; H2d and H2e-1 2026-12-17, save 91):**

| Rule | As built | Source |
|---|---|---|
| Escort clamps | Component kind `escort`: `escort_clamp` (M mount, 1 frigate, 10 OP) and `escort_clamp_heavy` (L mount, 2 frigates, 20 OP), sharing the fit's OP budget with weapons | `07 D288 §10` |
| Escort cap | cruiser 2, capital 6, super-capital 12 (`escortCap`); a design over it is refused | `07 D288 §1` call 3, `§10` |
| State | `Ships::esc` (12 health bytes), `Designs::escort`, `Fleets::escorts`, `Ships::refit` | `07 D288 §10`, `§12` |
| Terms | a live escort adds its design's power × its health share, its hull's credit and fuel upkeep and tank, half a ship to the docking booking, and a whole ship to patrol strength | `07 D288 §10` |
| The switch | the tech Integrated Escorts (engineering tier 3, after nanocomposites) unlocks the clamps; the AI's auto-design fills `escortShare` (0.3–0.6 by personality) of the cap; the player's auto-design fills half (`rules.escorts.share`) | `07 D288 §12` |
| Conversion | on the research's tick: pickets kept (up to 3 per region), other military frigates fold into free clamps, the overflow retires for 0.5 × its hull's bill at base prices, the rest fly to a carrier within 4 cells or wait as reserves at the nearest own starbase; previewed in the tech's tooltip and reported in one notice | `07 D288 §12` |
| A carrier dies | its escorts fight on as frigates; at the battle's end they regroup into free clamps or fly on as above | `07 D288 §11`, `§12` |
| Refills | docked at an own yard that builds the escort hull, every empty clamp refills at the hull's build days; elsewhere in supply, one escort per 90 days from the fleet's support stock | `07 D288 §12` |
| Pickets | after the switch a new military frigate is a picket on patrol stance, capped per region (`Reason::Cap`) | `07 D288 §12` |
| In battle | see [combat.md](Design-Combat) (escorts worn down before the hull; real frigates in live battles) | `07 D288 §11` |
| The AI's navy (H2d) | saves for cruisers and larger instead of falling back to a smaller hull; aims for at most `1 + navy power / (8 × its best capital design's)` fleets and sends its weakest idle fleet to join its strongest, one a plan; orders pickets up to 3 a region; sends a fleet with free clamps to collect frigates waiting within 4 cells. In the judged runs AI fleets fell 30% at year 100 and 21% at year 300 | `07 D288 §5`; `00-status.md` 2026-12-17 |
| The player's designs (H2e-1) | a design with clamps carries an escort design: the auto-pick (the empire's strongest frigate design, of the hull's lineage if it has one), or one of its own frigate designs. Older saves' clamped designs take the pick on load | `07 D288 §13` |

Pirates keep their small hulls. The persona's fleet is exempt from the conversion and keeps frigates as real ships (`07 D288 §1` calls 7 and 8). In H2c's runs few AI empires had Integrated Escorts by year 100 (the year-100 leader held it on 1 of 16 seeds; `07 D288 §12`).

**Not built:**
- **H2e-2, the panels** (built 2026-12-24, `07 D288 §14`): the Designer's Escorts row picks the frigate design and counts the clamps; the Designer's Power counts the escorts; a fleet's card has "Escorts N of M" with every carrier and what it waits for on hover; a starbase's panel counts the escorts in reserve.
- Also left from H2c: escort health repair, Mk II pirate cruisers leading pirate fleets from galactic Era III, keeping pickets to own space, the per-ship list behind the conversion notice.
- **Stacked squadrons** wait until after H2 and a measurement of real AI navies (`07 D288 §1` call 10).

### Fleet hierarchy

Ship → squadron → task group → fleet → navy (`07 D70`, `13 §5`). The hierarchy is **computed from a fleet's ships, not stored** (`military::groups`, `07 D72`):

| Level | Rule (`07 D72`, `13 §5`) |
|---|---|
| Squadron | the fleet's ships in id order, grouped by class and lineage, up to `squad` (20) each |
| Task group | led by a commander; holds up to `2 + coordination` squadrons; task group `g` takes squadrons from `g × (2 + coordination)` onward |
| Support group | task group 7, holding the fleet's support and civilian ships |
| Fleet | led by an admiral; holds up to `2 + admiral level / 3` combat task groups |
| Navy | the empire's whole fleet; its size set by fleet capacity |

`rules.command` in `hulls.json` fixes coordination at 0 and admiral level at 3 for every fleet, so a fleet holds 3 task groups of 2 squadrons (`07 D72`). That was a stand-in until M11's leaders; M11 is built and no leader feeds these values yet (`military::groups`). A merge or rejoin past the cap is refused (`Cap`). Fleets move and fight as one (`13 §5`).

**Detach and rejoin** (`07 D72`). A stopped fleet's task group leaves as its own fleet with its share of fuel and stock, keeps its parent, and takes the group's doctrine as its own. It rejoins its parent when both stand in the same system, within the cap. Merge, split and reinforce are commands from M8 (`05 M8`).

### Doctrine

Doctrine is a packed `u32` per fleet plus eight task-group overrides (`fleets.doctrine`); a task group without an override takes the fleet's (`07 D72`).

| Setting | Values (`07 D72`) |
|---|---|
| Engagement range | standard keeps the officer's; close closes to 45% of the longest weapon's range; long holds at 95% |
| Retreat | a hull share, which raises the side's withdrawal threshold |
| Formation | a squadron's formation in a large action (line, wedge, screen, englobe) |

The **stance** stays the fleet's (`01 §10.2`): aggressive, patrol, evasive, passive, blockade, and `raid` (pirate fleets only). Patrol is aggressive toward pirates and toward empires its owner is at war with, passive otherwise.

### Support ships

Support ships sail in the support group and draw stock loaded at a docked market, so nothing teleports (`13 §5`, `07 D72`):

| Ship | Effect (`07 D72`) |
|---|---|
| Light Tanker / Tanker / Heavy Tanker | add 40 / 100 / 250 to the fleet's tank |
| Repair Ship | holds 200 stock (alloys); mends 1% of hull a day outside a dock, drawing alloys at the starbase repair rate |
| Supply Ship | holds 200 stock (goods); keeps the fleet in supply anywhere, drawing 0.1 goods per ship a day, so readiness recovers; with its stock spent the fleet is out of supply |

| Tug | pulls 8 hull sizes (one capital, two cruisers): the slowest ships go in tow and move at the tug's 90; 3 fuel a jump. Unlocked by Asteroid Tugs |
| Explorer | the fleet sees 1 jump past its best sensor, takes 0.7 of the deep's wear, readiness loss, storm damage and incidents, and surveys at half a science ship's pace; no anomalies or ruins. Unlocked by Deep Space Telemetry |
| Salvage Ship | where its side holds the field, lost ships leave 45% of their alloys instead of 30%; takes wreckage aboard after a battle and wherever its fleet stops (hold 80); one time in four raises the largest warship lost, up to a capital, for twice its wreckage in alloys: a quarter of its hull and no crew. Unlocked by Cargo Haulers |

The Tug and the Explorer are SP1's (`07 D324`, docs/40), the Salvage Ship SP2's (`07 D342`). The Fleets screen shows a tile for each, with its figures on hover (`Query::Jobs`), and marks a raised ship. A battle's result card gives the chance to raise a ship and its terms before the result is sent. The Passenger Liner has no job yet; `docs/40` scopes it.

**The lead ship** is a fleet's heaviest warship, by class and then by hull, or its first ship when it has none. In the persona's fleet it is the persona's own ship, if that is a warship (`07 D330`). It decides whether the fleet counts as a war fleet, what it does by itself and how the fleet looks on the map. Reinforce orders the design the fleet has most warships of, the heavier on a tie. On an order, any ship's job counts: a warship-led fleet with a science ship aboard surveys (SP1).

On a hyperspace route, repair stock halves hull wear and supply stock halves readiness attrition (`07 D72`). A fleet halted in hyperspace (an intercept, an ambush, a deep group, a cancelled move) has its supply re-checked where it stops; a tender with stock still keeps it supplied (`07 D191`).

### Movement

Fleets cross hyperspace on routes planned at departure at the slowest ship's speed (a ship in tow moves at the tug's), after a 3-day jump windup at the system edge; within a system, moving between a body, the starbase and the edge takes `1 + |orbit_a − orbit_b|` days and no fuel (`01 §10.2`). Routes, intercepts and depth are on [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace); flying a fleet by hand is on [flight-view.md](Design-Flight-view).

**Sailing with a freighter** (43; track ST, 2026-12-23): `Command::FleetEscort` sends a fleet (`ORDER_ESCORT`) to a freighter that waits in port (`ORDER_CONVOY`). `explore::set_off` starts both on the same day, and `hyper::share` gives the freighter a copy of the escort's course at the slower one's speed. `hyper::halt` stops both. The map rings the freighter's port and draws its course dashed. The escort contract gives the order, from its **Sail With It** key on the Contracts card (`sim::convoy`).

### Fuel

| Rule | Value (`01 §10.2`, `data/content/hulls.json`) |
|---|---|
| Tank | `10 × Σ fuelPerJump` (`tankJumps` 10), starts full, plus tankers |
| Burn | `Σ fuelPerJump / 5` per hyperspace day, × `1 + storm` and the depth factor |
| Operational burns (D290b) | a departure 0.25 × `fuelPerJump`, an emergency jump 1 ×, a battle day 0.05 ×; pirates take none of these (`07 D290 §15`, `D299`) |
| Fuel upkeep | drawn from the tank daily at 1/30 of the per-30-day figure |
| Docked top-up | every day in a system with a friendly market holding fuel stock, from that stock |
| Short route | the route beyond the fleet's fuel at departure runs at 25% speed; a fleet that departs dry crawls the whole route (`07 D46`) |
| Empty tank | −2 readiness per day |

**Fuel tiers** (E1, `07 D73`, `07 D57`). A tank holds units by tier, and a fleet burns its preferred tier first, then down the tiers, then up (`FleetFuel` sets the preference; new fleets prefer refined).

| Tier | Commodity | Units per refined unit of range | Effects of burning it |
|---|---|---|---|
| Crude | crude fuel | 1.5 | speed −15%; readiness recovery in supply −50%; engines −10% in battle |
| Refined | fuel | 1 | baseline |
| Battery | charged cells | 4 | speed +15%; shield regeneration +20% |
| Exotic | exotic fuel | 0.5 | speed +10%; damage, engines and regeneration +10% |

The Logistics skill cuts the personal fleet's fuel by 10 / 20 / 30% (`hyper.burn`, `07 D134`). Since D290b, `hyper.burn` (the fuel techs) cuts every fleet's use, upkeep and burns alike (`07 D290 §15`).

### Gas as a limit on navies (D299)

D290 merged with fuel never binding: the median Era IV empire fielded 89 capitals, held by credits and components (`07 D299`). The owner's call (2026-11-28) was **both** of two levers: a moderate upkeep tightening, so that about the top third of empires' navies meet their gas supply by Era IV while the median stays about 90–150 capitals, and Starsector-style operational burn, so that moving, jumping and fighting cost fuel on top of upkeep (`07 D299`). It was built on track C as D290b, merged 2026-11-29 (save v53), and D290c, merged 2026-11-30 (`00-status.md`):

| Rule | As built | Source |
|---|---|---|
| Fuel upkeep | military capital 2.5 and super-capital 5.5 fuel per 30 days (D290 had set 2 and 4.5) | `07 D290 §15` |
| Refiners | output ×1.5: refiner 3.75 fuel, Catalytic Refinery 5.25, Fuel Synthesizer 1.5 | `07 D290 §15` |
| Burns | the operational burns in the fuel table above | `07 D290 §15` |
| The AI's forecast | fuel and gas are budget commodities; a warship's price draws its fuel (upkeep × 1.25), and a build short of it is refused "short of fuel" | `07 D290 §15` |
| The AI's fuel calls | an undocked fleet under a quarter of its tank docks to refuel; an attack or patrol first refuels when its tank is under the one-way reach to its target | `07 D290 §15` |
| Minimum defence (D290c) | an empire whose markets make no fuel is not refused a warship for fuel while its navy is under 0.5 of its threat floor, and buys fuel at the yard when it cannot make it | `07 D299` |

The final census (seed 1, 275 years) put Era IV capitals at a median 156 at y275 (low 24, high 357); the top third's fuel forecast reaches zero at y125 and the middle third's at y200, and "short of fuel" refuses hulls from y175 (`07 D290 §15`).

### Supply and readiness

A fleet is **in supply** within the supply range of a friendly starbase whose market holds fuel (range by starbase size, 1–6 jumps of 2 cells each), or anywhere with a stocked Supply Ship (`01 §10.2`, `§10.4`, `07 D72`).

| State | Effect (`01 §10.2`) |
|---|---|
| In supply | readiness +10 per 30 days, to 100 |
| Docked at a starbase | repair at the size's rate (1.5–5% a day) paid in alloys from its market (1 alloy per 100 points); refuel from its fuel stock |
| Out of supply | no refuel, no repair, readiness −5 per 30 days |
| Empire in debt | no recovery in supply, and readiness −5 per 30 days more: −5 in supply, −10 out of it (`07 D326`) |
| Kept ready at a foreign port (the persona's own fleet, for pay; `01 §19`) | as in supply, and burning no fuel; its empire's debt does not touch it |
| Deep space, above depth 2 | per day, per cell of depth: readiness −0.5, fuel +10%, hull 0.1% (`07 D45`) |

Readiness sets battle performance: in the tactical engine, rate of fire × `0.25 + 0.75 × readiness` and accuracy × `0.5 + 0.5 × readiness` (`07 D65`); in the resolver, damage × `readiness / 100` (`01 §10.3`). Each minute of a tactical battle costs every fleet 2 readiness (`07 D66`). A fleet at readiness 0 starts no fight (`05 M8`).

### Fleet capacity and upkeep

Fleet capacity is per starbase (`07 D290 §12`, the owner's call; `01 §10.4`): each starbase supports its size's docking (×3.5: 7 … 56), and the capital's starbase also `fleetCap` 16 with the empire's fleet-capacity rows. A military fleet is supported by the own starbase it is docked at, else by its home (set with `FleetHome` in the fleet manager; a new ship's fleet takes its yard). Past a starbase's capacity its fleets pay ship upkeep +2% a ship over (`overCap`, weighted by ships across the empire), repair at capacity / load and fight at readiness × max(`overFloor` 0.5, capacity / load); there is no hard stop. The fleet manager's support line shows the base's load against its capacity with the penalties on hover. An H2 escort counts as half a ship in a starbase's load (`07 D290 §12`, `D288 §10`). The Coordination skill adds +2 / 4 / 6 empire fleet capacity, and its elite rank exempts the personal fleet from the over-capacity upkeep (`01 §19.2`). Upkeep per hull is credits and fuel per 30 days (`01 §10.1`). D290 cut military upkeep for the player and the AI alike (`07 D290 §12` call 2, `§14`), D299 raised capital and super-capital fuel again (above), and CR1 split the credits into the hull's maintenance and its crew's wages (`07 D320`). Maintenance is now 1 / 1.9 / 2.5 / 2.5 / 3.5 credits for a Line frigate / destroyer / cruiser / capital / super-capital; wages add 0.0001 credits a head.

### Crew (CR1–CR6, `07 D320`, `docs/32`)

Built and merged 2026-12-13 (CR1–CR5, save 84) and 2026-12-15 (CR6 with the AI's side, save 87). Crew sits beside docking and does not replace it (the owner, 2026-12-09): docking counts hulls and says where ships can be based, fuel says how far and how long, crew counts people and says how big the ships can be and how fast a navy recovers its losses.

- **Baselines (the owner's, 2026-12-09):** corvette 40, other frigates 200, destroyer 1,550, cruiser 5,450, capital 25,000, super-capital 125,000; Forge hulls 15% more, Lumen 10% less, Automata none. A design's fit and its empire's techs change them (a wing or Weldline Crews adds, Automated Systems cuts); the fleet manager shows the stack.
- **Where crew comes from:** an empire-wide trained stock. Each colony's capital building trains 150 a month per administrator, the Naval Academy 2,000 (two instructors) and the War College 6,000 (six; "Colleges train more", the owner, 2026-12-09), each soldier 50 and each starbase crew job 60, raised by up to half by unused administrative capacity. The stock fills to an **establishment** of training a month × `term` (60 months), and a reserve at half pay holds `reserveMonths` (4) of training at most.
- **Hiring at starbases:** contract crew stand outside the establishment, for a fee (`hireFee`) and 1.5 times the wage, limited by the starbase's pops. It is a free company's only route.
- **Wages:** crew are paid in credits each day; the wage takes over part of a warship's credit upkeep, so credits are not a fourth separate limit.
- **Short of crew:** the hull is still built. An undermanned fleet fights at its manning, and under the skeleton share (half) it cannot fight. There is no hard stop, as with docking. Crews lost in battle are refilled from the reserve, faster when docked.
- **The game's length (GP4, 2026-12-15, the owner's "Train at real speed"):** crews train, and keep their heads, at the same speed at every game length; `base`, `term`, `planMonths` and `reserveMonths` are not scaled (`data/pace.json`). Warships' costs and build days are not scaled either.
- **The AI** budgets crew with its navy, and builds schools when its plan is short of crew. On Medium the median AI empire fields about a third fewer capitals at year 100 than before crew (17.56 against 25.88 on seeds 17 to 32); the owner accepted that on 2026-12-09 ("Accept, go to gate").
- **CR6's four military great works** are on the [Megastructures](Design-Megastructures#cr6s-military-works-07-d320) page.
- **RTS and TB:** the same in both. Training, wages and refills resolve every tick at 1/30 of the monthly figures; nothing is per ship per tick.

Not built: veterancy, AI mercenary companies. Known gaps: crew in service does not fall when the establishment does; the AI never replaces a building for a school; auto-design gives Automated Systems no weight; crew alerts name no fleet.

### Fleet power

Fleet power, shown in the UI and used by the AI and pirates, is `Σ (dps × ehp)^0.5` over ships, where dps = Σ damage / cooldown and ehp = hull + armour + shields, kept per fleet incrementally (`01 §10.3`, `05 M8`).

### The AI's navy

An AI empire that makes no components buys them at the yard within the governor's reserve and builds a warship from the bill on hand, but only at war or with its navy under half its target power, so losses are replaced (`07 D116`). Its war orders send the strongest idle fleet against the enemy system nearest its capital once its power is twice what stands there (`07 D116`; see [ai-and-victory.md](Design-Ai-and-victory)).

**The navy scale-up (D290, built, merged 2026-11-28).** The owner's target (2026-11-25): "I'd expect hundreds of capital ships per empire at late game", read by the spec session as hundreds of capitals per major AI empire by the late game on Huge (`07 D290`). Her four calls (`07 D290 §12`) and the build (`§14`, save v52):

| Rule | As built | Source |
|---|---|---|
| Navy budget | income × 6 / 12 / 20 / 26% by era × the personality's `navy` (Expansionist 0.9, Industrialist 1.0, Militarist 1.4, Trader and Scholar 0.8) × 1.5 at war, plus a term for credits hoarded above the reserve; the threat floor stays | `07 D290 §12` call 1, `§14` |
| Mix | slots by class: capital 60%, cruiser 25%, destroyer 10%, frigate 5%; from era 3, one capital slot in 8 (Militarist 5) is a super-capital | `07 D290 §14`, `ai.json` `navy` |
| "Major" | the top third of AI empires by income | `07 D290 §12` call 4 |
| Throughput | each yard with a free ship slot takes one warship a plan; components are a forecast commodity of the budget (drawn from Era IV) | `07 D290 §14` |
| Capacity | the owner's per-starbase rule (above); the AI rehomes fleets from overflowing bases, splits fleets too large for any room, orders a docking upgrade when its free capacity runs short, and orders no warship while docking is full | `07 D290 §14` |
| Retirement | in debt, with navy upkeep over budget, it retires its weakest idle warships (`Command::FleetRetire`, no refund) | `07 D290 §14` |

Since H2d (2026-12-17) the AI saves for a cruiser or larger rather than building the small hull it can afford, and gathers its fleets (see "Capital complements" above). It also keeps a crew budget: a warship it cannot man is refused, and it orders schools and naval works for what its navy lacks (CR3, CR6b).

D290's final census (seed 1, 275 years) put Era IV capitals at a median 89 (low 12, high 304); D290b's gas rules moved that to 156 (`07 D290 §14`, `§15`). Both predate crews and H2d. The four balance boxes of `07 D290 §8` are not built; they are census lines (`07 D290 §14`).

### RTS and TB

Designs, refits, merges, splits, doctrine, detach and rejoin are commands that apply on the next tick or turn in both clocks (`05 H1`, `05 M8`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| In-place refits | A design names its successor; ships on a replaced design refit when their fleet stops at an own yard, holding a yard slot only; the AI-plan cost line re-based for the larger world refits make, and AI-cost judges compare on one shared saved world | 2026-12-05 | `docs/24 §5.4`, the owner (19:27 ET) |
| Stuck orders | An unarmed fleet intercepted drops its order (unreachable) instead of resuming into the same intercept; a founding fails other fleets' colonise orders on its target; each failure is an event said in the feed in plain words | 2026-12-05 | `DESIGN.md` 2026-12-05, track T |
| Ship identity | Named hulls carry identity; six general classes carry the rules, after Starsector | 2026-11-13 | `07 D70` |
| Size classes | Six for now, to be tweaked | 2026-11-13 | `07 D70` |
| Lineages | Three core (Forge, Line, Lumen) and three exotic (Veil, Precursor, Automata), plus species and civics flavour; the names are spec-session proposals | 2026-11-13 | `07 D70` |
| Hull count | 60+; built as 64 military, 12 fighters, 16 support (18 / 17 / 14 / 11 / 4 per class, replacing `13 §4`'s 58-sum counts) | 2026-11-13 | `07 D70`, `D71` |
| Fleet structure | A layered hierarchy with doctrine and support ships, computed rather than stored | 2026-11-13 | `07 D70`, `D72` |
| Commanders | 1 for a cruiser, 2 for a capital, 3 for a super-capital | 2026-11-13 | `07 D70` |
| Fitting layout | One 24-byte fit (16 mounts, 8 mods) for designs and the persona's fitted ships; OP replaces `01 §10.1`'s power budget | 2026-11-13 | `07 D69` |
| Fitting scope | Per-ship fitting only on the personal fleet; templates carry fits to the navy | 2026-11-12 | `07 D44`, `D135` |
| Exotic sources | Veil by tech; Precursor and Automata from cache derelicts until Boarding | 2026-11-13 | `07 D71` |
| Fuel tiers | Four tiers with a preferred fuel and fallback; fuel as a real bottleneck for fleets | 2026-11-13 | `07 D73`, `D57` |
| Calibration | The owner accepted H1's reached resolver calibration ("accept and hold"), enforced at 26 / 26; tightened to 23 / 22 with CW8 | 2026-11-13; 2026-12-15 | `07 D72`; `docs/24` |
| Hull balance (HB1) | Fix by cause; the band's top widened to 85%; two hulls outside it accepted | 2026-12-16 | `00-status.md` 2026-12-17 |
| How far apart hulls may be | Ten ships match 8 to 12 of the class's standard ship, 7 to 14 at any one tier; replaces the band | 2026-12-25 | `07 D350` |
| Automatic fitting | A role with only a weak gun for a mount (under 70% of the best) is left out there | 2026-12-25 | `07 D350` |
| Escorts on the player's designs | An escort design per design, the auto-pick by default; older saves filled on load; the panels parked, then built on 2026-12-24 | 2026-12-17 | `07 D288 §13`, `§14` |
| Crew trains at real speed | Not scaled by the game's length | 2026-12-15 | GP4, `data/pace.json` |
| Officers per ship | Built in M12b with the companions (deferred from M12a) | 2026-11-16 | `07 D135`, `D140` |
| Capital complements | Corvettes ride as escorts in capitals from the mid-game tech Integrated Escorts; caps 2 / 6 / 12; conversion at once with the overflow refunded; the owner's carrier-death rule; Starsector's damage and rebuild; pirates and pickets keep small hulls; the persona exempt; AI consolidation; stacked squadrons later | 2026-11-24 | `07 D288` |
| AI navy scale-up | Navy share 6 / 12 / 20 / 26% of income by era; capital, super-capital and cruiser upkeep cut for everyone; fleet capacity per starbase (her own rule); "major" is the top third by income | 2026-11-25 | `07 D290 §12` |
| Gas limits navies | Both a moderate upkeep tightening and operational burn | 2026-11-28 | `07 D299` |

## Not yet built or still open

- **Known gap: what H2c left** (escort repair, Mk II pirate leads): designed (`07 D288`), not built as of 2026-12-24. See "Capital complements (H2)" above.
- **D290's balance boxes** (`07 D290 §8`) are census lines, not built boxes (`07 D290 §14`).
- **Fleet power and readiness.** D290b's census found that fleet power does not read readiness, so a dry fleet scores as a full one and the AI compares it as one; left as is (`07 D290 §15`).
- **Owner review.** The lineage names and the commander counts are spec-session proposals awaiting the owner (DESIGN.md, open questions).
- **Calibration to ±5 / ±10.** The resolver agrees with the tactical engine within 23 points of win rate and 22 of loss share (`CAL_BOUNDS`, CW8), with seven carried matchups (`07 D350`). The full bounds of `11 §2` were not reached; CW9 and CW10 failed their tests and are not in. See [combat.md](Design-Combat).
- **Known gap: capture by Boarding.** Automata hulls were to be captured by Boarding (`13 §3`, `01 §19.2`), but nothing reads the skill's bonus (`persona.capture`), so exotic hulls come only from derelicts. Track C plans it with the specialist ships (`docs/40 §3`).
- **Species flavour rows.** `13 §3`'s example (an aquatic species giving Lumen +5% capacitor) has no built counterpart; only the three civic rows of `07 D71` exist.
- **Command capacity.** `13 §5` says command capacity counts commanders and admirals while fleet capacity counts ships; no built rule for command capacity appears in `07 D72` or `05 H1`.
- **Leaders feeding the hierarchy.** `07 D72` set coordination 0 and admiral level 3 "until M11's leaders"; the fixed values are still the only ones the caps read.
- **Story-point ship recovery.** "Recover a ship lost in a battle" (`01 §19.2`) waits for its system (`07 D134`).
- **Removing a d-mod** other than by a template (`01 §19.2`) is not built.

## Discrepancies noted

- **Two squadron definitions.** `13 §5`: "Squadrons form automatically from ships of one class and lineage, 5–20 strong". `07 D72` (fleet hierarchy): "form squadrons by class and lineage, up to `squad` (20) each". `07 D65` (small tactical action): "By side and hull class in order of battle, 10 ships each" (`tactics.squad` 10). `07 D67` (large action): "Squadrons of up to 20 ships of one class" (`tactics.squadLarge` 20). The sources do not say whether the hierarchy's squadrons and the battle squadrons are meant to be the same groups.
- **An escort's weight in fleet capacity.** `07 D288 §2` calls "an escort counts as half a ship" a spec proposal, not an owner call; `07 D290 §12` and H2a as built (`07 D288 §10`) apply it. No source read records the owner confirming it.

## Sources

- 01 §10.1 Hulls
- 01 §10.2 Movement and logistics
- 01 §10.3 Combat resolution (fleet power)
- 01 §10.4 Starbases (yards, supply range, fleet capacity)
- 01 Game design: §19.1 (the personal fleet), §19.2 (skills)
- 13 §2 Size classes, §3 Lineages, §4 Hulls, systems and fitting, §5 Fleet hierarchy
- 07 Decisions: D38, D44, D45, D46, D57, D65, D69, D70, D71, D72, D73, D116, D134, D135, D140, D191, D288, D290, D299
- 05 Milestones: M8, H1, H2 (H2a–H2e), G2
- 00 Status (M12a, M12b, D290, D290b, D290c, H2a, H2b, H2c merges)
- Daily summary 2026-12-01
- `data/content/ai.json` (`navy`)
- DESIGN.md (pillars "Ships" and "Fleets"; open questions)
- `data/content/hulls.json` (classes, lineages, systems, components, rules) and `data/content/strings/en.json` (hull names)

## Related pages

- [Overview](Overview)
- [combat.md](Design-Combat)
- [starbases.md](Design-Starbases)
- [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)
- [flight-view.md](Design-Flight-view)
- [economy-and-resources.md](Design-Economy-and-resources)
- [factions-and-characters.md](Design-Factions-and-characters)
- [megastructures.md](Design-Megastructures)
- [ground-combat.md](Design-Ground-combat)
- [ai-and-victory.md](Design-Ai-and-victory)
- [modding-and-data.md](Design-Modding-and-data)


---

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


---

# Megastructures

**Status:** built, as of 2026-12-21. The shared model with 8 Prima and 8 Maiora works and ruins in S1, the 5 Magna works and their ruins in S2 (both 2026-11-14), Hyperspace Lock trade links in M19a and the AI's orders for great works in T2 (both 2026-11-23); eleven works took the game's own names on 2026-11-26; `07 D277`'s first phase, O1 (2026-11-27), renamed the tiers to scales, raised the registry to 128 works, made five works produce goods at a place and removed the Nicoll-Dyson Lance; O2 (2026-11-27) added the 22 Prima and Maiora works below; O3 (2026-11-28) added six Magna works and the Brain's augur; O4a (2026-11-28) added nine Grandia works, the Brain's Chorus and Dark Matter; O4b (2026-11-28) added the two weapons; O5 (merged 2026-11-29, with its seat fix the same day) added the four restore-only works, Grandia ruins, captured and razed works and the Ascendant state; O6a (the AI side) and O6b (the UI side), both merged 2026-11-30, closed `D277`'s phases. Added since: the First Foundry (`07 D280` PR2, 2026-12-05), the Elder Work's ruin and the Threshold (PR3 and PR4, 2026-12-08 and 12-09), the Soletta's two upgrades (TF1c1), the Magnetic Shield and the Lifter Ring (ST1 and ST2, merged 2026-12-09), and four military works (CR6, 2026-12-15) (`00-status.md`).

Megastructures, the great works, are large staged constructions in four scales: Prima, Maiora, Magna and Grandia Opera Astralia. The first set was inspired by the Stellaris mod Gigastructural Engineering & More; the names and identities here are the game's own. There are 70, all data in `megastructures.json`: 23 Prima, 21 Maiora, 13 Magna and 13 Grandia. 65 can be built and five exist only as ruins to restore. They place by rules on stars, bodies or starbases, draw each stage's bill from their own system's markets like any construction, and act through modifier rows and a few code hooks (corridor anchors, yards, mass-driver links, habitats, the Hyperspace Lock). The game calls every one of them a great work. Bills and days on this page are for a 300-year game and scale with the game's length (`07 D322`). Ruined structures lie mostly in deep space and the abyss, guarded by automata, and can be restored at a quarter of their cost.

![The great works in four scales](img/great-works.svg)

The chart lists every work in `data/content/megastructures.json`, matches it on 2026-12-21, and is drawn from it by `.github/scripts/wiki_charts.py`. Three works gate the Kardashev types:

![The Kardashev climb from Type 0 to Ascendant](img/kardashev.svg)

## How it works

### The shared model

One data-driven model serves every scale (`13 §6`, `07 D78`):

| Part | Rule |
|---|---|
| Scale | Prima, Maiora, Magna or Grandia Opera Astralia (`scale` in the content since O1; `tier` and `kilo`, `mega`, `giga` still read, `07 D277`) |
| Placement | on a star, a body or the system's starbase: body kinds, classes and size; the body's colony (any, none or own); star classes; the cell's depth; the starbase's least size; per-system and per-empire limits; one structure a body (`07 D78`) |
| Prerequisites | `requires` another of the builder's structures, active in the same system; `consumes` replaces it on completion (`07 D81`) |
| Stages | each stage and upgrade has a bill, days, upkeep (credits and commodities), modifier rows (`07 D78`), and an `output` of goods landed at the system's own starbase market, times the star's luminosity with `lum` and the body's size / 16 with `bySize` (`07 D277`, `D292`) |
| Failure and decay | optional yearly roll (ruin or decay) (`07 D78`); with `storm`, its odds scaled by the storm on the system's cell in the month of the roll (`07 D292`) |
| Hooks | code opted into by data (below) |
| Ruins | a ruin weight per structure (`07 D78`) |
| Settings switch | one per structure in the game settings; at most 128 structures, so the switch is one `u128` (`07 D78`, `D277`) |

The placement rule lives in one function, `view::explore::structure_ok`, so the sim's validation and the build menu's preview agree (`07 D78`). A refused order gives its reason (`Ineligible`, `Occupied`, `Cap`, `Requires`, `Unavailable`) (`05 S1`, `05 S2`).

**Stages are constructions** (`Work::Structure`), drawn at the system's own starbase market under the local-sourcing rule, so a stage stalls like any build; the next stage is ordered when one finishes; an upgrade is the same construction (`07 D78`). See [starbases.md](Design-Starbases) and [trade-and-logistics.md](Design-Trade-and-logistics).

**Effects are modifier rows**, added when each stage finishes under source `src::STRUCTURE`, and shown in every stack tooltip under the structure's name (`07 D78`, `05 S1`). Scopes (`07 D78`, `D81`):
- empire (the default);
- colony: the structure's habitat, the own colony on its body, or its system's own starbase colony;
- system: a row on every own colony of the system at the stage's completion, removed with the structure; colonies founded there later do not get it.

Nothing runs per tick: stages run on construction timers, effects are rows, failure is a yearly heap timer (`13 §6`). A bench row with 200 finished structures measures their bookkeeping (`05 S1`, `07 D81`).

**Presence.** In the Empire framework, ordering a megastructure in a system with an ungoverned colony needs the personal fleet stopped in that system; a governed colony's governor orders it remotely (`07 D136`, `01 §19.1`).

### Hooks

The first hooks, from S1 and S2. Later works added more, such as `beam`, `calm`, `drift`, `waygate`, `foundry`, `terraform`, `shield` and `drill`; `crates/data/src/structures.rs` lists them all.

| Hook | What it does (`07 D78`, `D81`) |
|---|---|
| `gateway` | crossing days; the Hyperspace Lock keeps M8c's `gate` column, so hyperspace is unchanged |
| `anchor` (radius, depth) | caps depth at the Chebyshev distance less the radius; drift skips cells within the radius; holds every corridor in reach, not only its owner's |
| `yard` (class, slots, repair) | on the system's starbase |
| `driver` (fraction) | a new Mass Driver links to the empire's oldest unlinked driver in another system; routes between the two systems take the fraction of their days |
| `habitat` | founds a habitat colony around the body; on a star-anchored structure, around the system's star (the Ringworld) |
| `batteries` | adds batteries to the system's starbase |

### S1's Prima works (8 of the 23 Prima)

| Structure | Placement | Bill | Days | Upkeep /30 d | Effect |
|---|---|---|---|---|---|
| Belt Foundry | an asteroid belt, no colony | 2 stages × 400 alloys, 40 components | 240 | 3 cr a stage | 30 ore and 8 alloys a month a stage at the system's starbase market (`07 D277`) |
| Belt Redoubt | an asteroid belt, no colony | 500 alloys, 60 components | 240 | 2 cr, 0.5 components | +0.05 piracy security and 4 batteries on the system's starbase core, kept beside the station's sections since ST1 (DESIGN, ST1's autonomous call 2; `07 D284`) |
| Hanging Garden | a barren, molten, toxic or frozen body, no colony | 600 alloys, 60 components, 200 food | 300 | 3 cr | founds a habitat-like colony around the body, housing +2; terraforming the body toward life takes half the days at half the risk |
| Atmospheric Processor | a planet with an own colony | 500 alloys, 50 components, 200 gas | 360 | 3 cr, 1 gas | +3 housing and +10% growth on the colony below; its pressure and air terraforming take half the days |
| Cloudhold | a gas giant, no colony | 700 alloys, 80 components, 100 gas | 360 | 4 cr | a colonisable gas giant (`13 §6`): its habitat hook founds a habitat around the body |
| Coronal Collider | a star | 800 alloys, 120 components, 100 rare ore | 360 | 5 cr, 1 rare ore | +20% physics, each further one an empire finishes adding half of the one before (+10%, +5%: `stack` 0.5, `07 D278 §16`); 1 exotic matter a month at the system's starbase market (`07 D277`); a 2% yearly failure, which ruins it, scaled by the storm on its cell in the month of the roll, so never in a calm one (`07 D292`). An AI orders at most three (`worksGain`, `07 D293`) |
| Crown City | a planet of size 8–30, no colony | 900 alloys, 100 components, 200 goods | 420 | 5 cr | +6 housing, +2 Quality of Life and +1 building slot on its habitat (`07 D292`) |
| Beacon Spire | a starbase of size ≥ 2 | 300 alloys, 30 components | 180 | 2 cr | a small hyperspace anchor: radius 3, holding corridors, no depth change |

### S1's Maiora works (8 of the 21 Maiora)

| Structure | Placement | Stages × bill | Days a stage | Upkeep /30 d | Effect |
|---|---|---|---|---|---|
| Hyperspace Lock | a starbase of size ≥ 6, charted space (depth 0) | 1 × 5,000 alloys, 800 components | 1,080 | 30 cr, 4 components | fleet crossings between Hyperspace Locks (`01 §2.1`), each drawing 20 energy a unit of hull size at the departure market; trade shortcut (M19a, below) |
| Hyperspace Anchor | a starbase of size ≥ 4 | 1 × 2,500 alloys, 300 components, 200 rare ore | 720 | 15 cr, 2 components | radius 6: holds every corridor and lowers depth |
| Shipyard Ring | a starbase of size ≥ 4 | 1 × 3,000 alloys, 400 components, 100 machine tools | 720 | 20 cr, 2 components | builds super-capitals; +2 yard slots; repair × 2 |
| Mass Driver | a starbase of size ≥ 3 | 1 × 1,500 alloys, 200 components | 540 | 10 cr, 1 fuel | a linked pair's routes take 0.25 of their days; +5% freight |
| Dyson Swarm | an O, B, A, F, G, K or M star, an M flare star, a white dwarf, a T Tauri star, a giant or supergiant, a cepheid, a carbon star, a Wolf-Rayet star or the supermassive black hole; known from the start (T5b, `07 D278 §16`) | six sections: 400 / 600 / 1,000 / 1,600 / 2,200 / 2,500 alloys and a tenth as many components | 240 / 240 / 300 / 360 / 360 / 360 | 2 / 3 / 5 / 8 / 10 / 12 cr | each section lands energy at the system's starbase market, times the star's luminosity: 40 / 60 / 120 / 230 / 350 / 400 a month (1,200 in all on a G star), and by 1.5 at a red giant, carbon star or cepheid and 2 at a supergiant; sections two to six wait for Orbital Solar Arrays, Beamed Power, Stellar Collectors, Statite Engineering and Swarm Fabrication; finished, it is the Type I structure |
| World Quarry | a barren, molten, toxic or frozen body of size 8–30, no colony | 2 × 1,200 alloys, 150 components, 50 machine tools | 360 | 6 cr (and 0.5 machine tools in the first stage) | per stage 60 ore and 6 rare ore a month at the system's starbase market, times the body's size / 16 (`07 D277`, `D292`); 5% yearly decay |
| Core Auger | a molten body with the builder's Mantle Tap, which it replaces; no colony | 1 × 1,500 alloys, 200 components, 50 machine tools | 540 | 8 cr, 0.5 machine tools | 20 rare ore and 60 energy a month at the system's starbase market (`07 D277`) |
| Athenaeum | a starbase of size ≥ 4; 1 per empire | 2 × 2,000 alloys, 300 components, 200 rare ore | 540 | 15 cr a stage | +15% to each research field and +10% skill gain; a quantum-core upgrade (+10% physics) |

### S2's Magna works (4 of the 13 Magna)

These four are one per empire each, with long staged builds and large upkeep (`13 §6`, `07 D82`).

| Structure | Placement | Stages × bill | Days a stage | Upkeep /30 d | Effect (`07 D82`) |
|---|---|---|---|---|---|
| Matrioshka Brain | a star | 3 × 4,000 alloys, 600 components, 400 rare ore | 720 | 30 cr and 3,000 energy a stage (and 2 rare ore in the first) | +25% to each field in the first two stages; then −10% tech cost, +5% build speed and −15% civil upkeep |
| Dyson Sphere | an O, B, A, F, G, K, M or T Tauri star; 1 per empire; requires and consumes the finished Dyson Swarm | 3 × 5,000 alloys, 500 components, 200 machine tools | 720 | 25 cr a stage | each stage lands 8,000 energy a month at the system's starbase market, times the star's luminosity; the third closes it and cools the system's planets (habitability −20) until the Dyson Aperture upgrade (3,000 alloys, 600 components, 200 machine tools, 720 days; tier 6) gives it back; closed, it is the Type II structure |
| Ringworld | an F, G, K or M star | 3 sections × 6,000 alloys, 600 components, 500 goods | 900 | 20 cr a section | a habitat around the star: +15 housing per section, +2 building slots in the first two, +5 Quality of Life in the last, which also gives colony pops −15% |
| Sun Dredge | a star | 2 × 3,500 alloys, 500 components, 200 machine tools | 720 | 20 cr (and 1 machine tool in the first stage) | per stage 80 gas a month at the system's starbase market, and 4 exotic matter more in the second, times the star's luminosity, and doubled at a red giant, carbon star or red supergiant; +5% physics in the second (`07 D277`, `D292`) |

Placement, bills, days and upkeep are from `data/content/megastructures.json`; the commodity names are E1's (parts became components, crystal rare ore, machinery machine tools; `07 D57`). `07 D79` gives the S1 ranges as Prima works 300–900 alloys, 30–120 components, 180–420 days, 2–5 credits upkeep, and Maiora works 1,200–3,000 alloys and 150–400 components a stage, 360–720 days a stage, 6–20 credits upkeep. Effects are first guesses for balance passes (`07 D79`, `D82`).

### O2's Prima and Maiora works (`07 D277 §4`–`§5`, `§22`)

| Work | Where | Stages | What it does |
|---|---|---|---|
| Heliostat Array | a star with light | 2 | energy 25 × lum a stage (under the Swarm section its tech opens) |
| Flux Tether | a gas giant, no colony | 1 | energy 90; 1% a year to decay |
| Mantle Tap | a molten body, no colony | 1 | energy 60 and rare ore 2; 2% a year to ruin; the Core Auger is built on it and replaces it |
| Accumulator Vault | a starbase of size 2 | 2 | the market's energy storage × 4, then × 8 |
| Cometary Icehouse | a frozen body or a belt, no colony | 1 | gas 12 |
| Skyhook | a planet with the builder's colony | 1 | accessibility +0.1 on that colony |
| Granary Ring | a body with the builder's colony | 1 | food at that market stops spoiling, and the food buffer holds 180 days |
| Soletta | a planet with the builder's colony | 1, and one of two upgrades | housing +2, growth +10%. The Focusing Mirror (400 alloys, 60 components, 240 days) halves the days and risk of warming the planet; the Sunshade (500 alloys, 80 components, 300 days) lets it be cooled. Taking one rules out the other |
| Deepwatch | a starbase of size 2 | 1 | sensor range +4 cells; the deep sites within 4 found |
| Breaker's Yard | a starbase of size 3 | 1 | reverse engineering there, not only at the capital |
| Tempest Vane | a starbase of size 2 | 1 | storms within 2 cells at half strength (a Collider there is sheltered) |
| Careening Dock | a starbase of size 2 | 1 | a yard up to destroyers, repair × 1.5 |
| Praetorium | a starbase of size 3; one an empire | 2 | the persona's fleet repairs faster, then one officer more |
| Radiant Causeway | a starbase of size 3, paired | 1 | up to 2,000 energy a month to its pair over a standing corridor, 15% lost |
| Current Mill | a starbase of size 3 | 2 | energy 1,200 × the current's strength at its cell a stage |
| Trunkway | a starbase of size 3, paired | 1 | the corridor between the pair never drifts |
| Giant's Sieve | a gas giant, no colony | 2 | gas 40 and crude fuel 20 a stage |
| Exotic Condenser | a neutron star, pulsar or magnetar | 2 | exotic matter 6 a stage, ×1.5 at a magnetar; 3% a year to decay |
| Tabularium | a starbase of size 4; one an empire | 2 | admin capacity +20, then civil upkeep −10% |
| Aegis Shell | a starbase of size 4 | 2 | 12 batteries and piracy security +0.15 |
| Snare | a starbase of size 3 | 1 | drag +1 within 3 cells |
| Cenotaph | a body with the builder's colony | 1 | one for each dead persona: the heir gains a quarter of its renown; stability +5 |

O2 left the paired works, the persona works and the Breaker's Yard to O6; O6a's advisor orders them (below); the AI orders research works ahead of works of a kind it holds none of. O2 did not build the Cloudhold's gas districts, which O3 answered with gas vents on its habitat's deck (`07 D277 §23`, call O3-h). The Soletta's two upgrades came with terraforming (TF1c1, December 2026). Not yet built: the Breaker's Yard's scrapping (`07 D277 §22`).

### O3's Magna works (`07 D277 §6`, `§23`)

| Work | Where | Stages | What it does |
|---|---|---|---|
| Second Sky | a planet of size 12+ with the builder's colony; two an empire | 4 | each quadrant: housing +10, a building slot, City and Industrial caps +25%; the last: colony pops −10% |
| Matter Loom | a size-5 starbase with the builder's Swarm or Sphere in the system | 3 | energy 4,000 a stage for alloys 150, rare metals 50 and components 20 |
| Halcyon Engine | a size-5 starbase; two an empire | 2 | storms at a quarter within 6, then 10 cells, and corridor drift halved there, for everyone |
| Giant's Hearth | a gas giant, no colony; two an empire | 3 | a habitat, housing +12 a stage |
| Pharos | a deep cell (depth 6–9), raised by a construction ship; one an empire | 3 | an anchor of 4, 6, then 8 cells (security 1.0), a dock for its owner's fleets; outposts in its radius ship to the nearest market |
| Stormcaller | a size-5 starbase; one an empire | 2 | a weapon: a year's storm at a cell within 20, every 360 days, for 400 charged cells; −40 opinion with everyone in contact |

The Matrioshka Brain now draws energy 3,000 a stage and makes its empire's first research goal a tech in use. A Hyperspace Lock draws energy at its market for each crossing and is shut when that market is empty; a Cloudhold's deck has gas vents from its giant's gas. O3 left the Stormcaller to O6; O6a has a militarist AI call storms at war (below). O3 left the Stormcaller's `CallStorm` and the Pharos's `BuildWork` without a UI for want of a cell picker (`07 D277 §23`); the UI cell picker, merged on 2026-11-28, added Call storm to the starbase panel and Raise Pharos to the fleet orders (`00-status.md`).

### O4a's Grandia works (`07 D277 §7`, `§24`)

| Work | Where | Stages | What it does |
|---|---|---|---|
| Star Lattice | a size-6 starbase with the builder's Dyson Sphere | 4 | energy 5,000 × lum at every own starbase within 6, 10, 14, then 18 cells; Type III's gate |
| Penrose Sphere | a black hole, or the supermassive one at the galaxy's centre | 4 | energy 62,500 and exotic matter 10 a stage, by the share of its 400 ore a stage that arrives; ×5 at the supermassive hole |
| Abyssal Well | a deep cell (depth 10+ before anchors) within 8 cells of the builder's Pharos | 3 | energy 66,000 a stage at the nearest own market; decays unless a fleet stands guard |
| Current Engine | a size-6 starbase | 3 | swings the currents within 8, 12, then 16 cells to a heading over a year; corridors there stop drifting |
| Conveyor | a size-6 starbase on a trade hub | 3 | routes between own markets within 8, 12, then 16 cells take a tenth of their days |
| Topopolis | an O, B, A or F star, or a blue supergiant | 6 | a habitat: housing +40, 3 slots, Quality of Life +5 a section; colony pops −20% at the last |
| Grand Lock | a size-6 starbase with the builder's Lock | 3 | a day's crossing to any charted system within 15, 25, then 40 cells, for charged cells |
| Umbral Harvester | a size-5 starbase in a nebula; two an empire | 3 | Dark Matter 2, 4, 6 a month to 240, hauled by ship; the cloud thins |
| Psionic Singularity | a body with the builder's colony of 120+ pops | 3 | unity, stability, 6% fewer route incidents for every fleet, the persona's lifespan, scaled by that colony's pops |

The Matrioshka Brain gains the Chorus as its upgrade. O4a left `SetCurrent` and hauling without a UI; O6b added the Heading and Haul controls (below).

### O4b's weapons (`07 D277 §8`, `§25`)

| Weapon | Where | Order | What it does |
|---|---|---|---|
| Lux Separatio | a size-6 starbase; one an empire | `Sever { cell }` within 30 cells; 40 Dark Matter, 2,000 charged cells; 720 days to charge | for 360 days within 5 cells the corridors fall, gates go dark, anchors and beams fail; −80 opinion and war with the owners cut off |
| Degenerative Collapse | a size-6 starbase with the builder's Dyson or Penrose Sphere; one an empire | `Collapse { system }` within 6 cells plus 1 for every 4 Dark Matter (36 at most); 20,000 charged cells; 1,080 days to charge | every empire is told; 180 days on the star becomes a black hole and everything in the system dies; −200 opinion and every treaty with the firer ends. Never a capital's system or a dead star |

Neither leaves a ruin. Since O6a a militarist AI at war fires the Lux Separatio, and an AI holding a Degenerative Collapse may fire it at its own empty star to site a Penrose Sphere (below, `07 D277 §28`).

### CR6's military works (`07 D320`)

Four works on starbases, merged 2026-12-15 (save 87). None has a ruin. Costs are per stage.

| Work | Scale | Tech | Where | Cost and time | Effect |
|---|---|---|---|---|---|
| Drill Yards | Prima | `fleet_logistics` | a starbase of size 3 | 600 alloy, 80 components; 300 days; 4 credits upkeep | Fleets supported there refill crew at ×2; the starbase's hiring pool ×1.5 |
| Fleet Drydock | Maiora | `drydock_engineering` | a starbase of size 4 | 2,500 alloy, 350 components, 80 machine tools; 600 days; 15 credits and 1 components upkeep | One capital-class yard slot, repair ×1.5, +12 docking |
| Admiralty | Maiora | `fleet_staff_colleges` | a starbase of size 4, one an empire | two stages, each 2,000 alloy, 300 components, 60 machine tools; 540 days; 12 credits upkeep | Stage 1: crew training +25%. Stage 2, the Fleet Reserve Depot: +8 months on the reserve's cap |
| Automaton Cradle | Magna | `fleet_autonomy_doctrine` | a starbase of size 5, one an empire | 4,000 alloy, 600 components, 150 machine tools; 720 days; 30 credits and 2 components upkeep | Capital and supercapital crews −15%; AI risk 2 |

The AI orders each only for what its navy lacked at that plan, in one navy year in `navalYears` (CR6b): Drill Yards at war or past `drillShips` hulls, the Drydock when its docks are full, the Admiralty when crew is the limit, the Cradle for its capitals' share of crew. In the judged Huge runs (seeds 4 to 6, year 200) 22 to 24 of the 24 or 25 AI empires had finished Drill Yards, 5 to 8 a Drydock, 8 to 11 the Admiralty and 8 to 11 the Cradle; on Medium by year 100 only Drill Yards were built and no AI empire knew the Admiralty's or the Cradle's tech. One judged line failed (Medium capitals at year 100, 77% of main's on 16 seeds against a 95% line); 208 further seeds read 96%, inside the noise of a pair, and the owner's call on 2026-12-14 was "Merge it as is". RTS and TB behave the same.

### Works of the star types and the precursors (December 2026)

| Work | Scale | Tech | Where | Cost and time | Effect |
|---|---|---|---|---|---|
| Magnetic Shield | Prima | `shield_harmonics` | an O star, M flare star, blue supergiant, Wolf-Rayet star, pulsar or magnetar | 500 alloys, 60 components; 300 days; 3 credits upkeep | Lifts the flare term on the habitability of the system's surface colonies and halves the ultraviolet and radiation terms (`docs/29 §3.7`) |
| Lifter Ring | Grandia | `stellar_disassembly` | a red giant, carbon star, cepheid, or red or blue supergiant with the builder's own Dyson Swarm; one an empire | four stages, each 12,000 alloys, 2,000 components, 800 machine tools and 100 exotic matter; 1,080 days; 40 credits upkeep | Stages 1 and 3: energy 1,600 × the star's luminosity and class factor. Stages 2 and 4: gas 80 and exotic matter 4, times the star's lifting factor (`docs/29 §3.7b`) |

Neither has a ruin. The First Foundry and the Elder Work, which can only be restored, are under Ruins below.

### The game's own names (2026-11-26)

Eleven works and five techs carry the game's own names (the owner's calls of 2026-11-26, `07 D292`). Only the display names changed: every id in `megastructures.json` and `techs.json` is kept, so saves, mods and sprites are untouched. Older decisions and milestone notes use the earlier names.

| Id | Earlier name | Name |
|---|---|---|
| `science_nexus` | Science Nexus | **Athenaeum** |
| `gateway` | Gateway | **Hyperspace Lock** |
| `asteroid_manufactory` | Asteroid Manufactory | **Belt Foundry** |
| `asteroid_battery` | Asteroid Battery | **Belt Redoubt** |
| `orbital_ecosystem` | Orbital Ecosystem | **Hanging Garden** |
| `gas_giant_stabiliser` | Gas Giant Stabiliser | **Cloudhold** |
| `stellar_particle_accelerator` | Stellar Particle Accelerator | **Coronal Collider** |
| `orbital_arcology` | Orbital Arcology | **Crown City** |
| `strip_mine_engine` | Strip-mine Engine | **World Quarry** |
| `crystal_megabore` | Rare-ore Megabore | **Core Auger** |
| `star_lifter` | Star Lifter | **Sun Dredge** |

Techs: Gateway Theory, Gateway Networks and Gateway Lattice became **Lock Theory**, **Lock Networks** and **Lock Lattice**; Zero-Point Power became **Vacuum Power**; Megaengineering became **Megascale Engineering**.

The scales are written Prima, Maiora, Magna and Grandia Opera Astralia, and since O1 the content's `scale` field reads `prima`, `maiora`, `magna` and `grandia` (`07 D277`).

### The Nicoll-Dyson Lance (removed)

Built in S2 on provisional rules (`07 D80`, `D82`; the war on a strike by M10, `D115`) and removed in O1 (`07 D277 §8`, the owner: "keep all except the lance"); three strategic weapons replace it in later phases. A saved Lance is dropped on load, its standing opinion rows run out, and a recorded strike order is refused.

### Failure and decay

A structure with a `failure` arms a yearly timer at a year plus its row mod 360; the roll is a pure function of `(seed, row, year)` (`07 D78`). Failure ruins it: its rows, upkeep and hooks go, and the row stays, unowned. Decay costs the top stage; a one-stage structure falls to ruin (`07 D78`). Seven works can fail: the Coronal Collider (2% a year), Mantle Tap (2%) and Psionic Singularity (1%) fall to ruin; the World Quarry (5%), Flux Tether (1%), Exotic Condenser (3%) and Abyssal Well (4%, unless guarded) decay. A fixture gave 202 failures in 10,000 structure-years at 2% (`05 S1`).

### Ruins

Galaxy generation scatters ruins, seed-hashed so no game stream moves (`07 D78`, `D81`; `megastructures.json` `ruins`):

| Rule | Value |
|---|---|
| Prima and Maiora ruins | `perSystem` 0.06 × systems; `deepShare` 0.8 in cells of depth `deepMin` 6 or more (for kinds whose depth range reaches that), the rest on an eligible star or body of a system with no home |
| Magna ruins | `gigaPerSystem` 0.006 × systems; `gigaDeepShare` 0.8 in cells of depth `abyssMin` 10 or more |
| Grandia ruins | `grandiaMost` 3 tries, all in cells of depth `abyssMin` 10 or more, after the passes above so their ruins keep their places (`07 D277` O5) |
| Restore-only works | each its own `ruinCount` × systems, in the deep or in systems by its depth range (`07 D277` O5); the First Foundry and the Elder Work one a galaxy each, in cells of depth 10 or more (`07 D280`) |
| Deep ruin | a deep site of its own kind: the first fleet in meets automata like a cache, the next claims it |
| System ruin | known once its system is surveyed; needs no claim |
| Restoration | a construction ship (`RestoreRuin`) loads `restore` 0.25 of every stage's bill at its system's own starbase market and carries it; the restoration takes the same share of the days, and the structure comes back complete; a Magna or Grandia ruin needs `work_restoration`; a deep ruin of a star, body or system work is seated at its restorer's nearest own market, its habitat, gate and colony rows there (`07 D277` O5) |

Five works exist only as ruins (`ruinOnly`):

| Work | Scale | Where and how many | Guard | Restored |
|---|---|---|---|---|
| Concord Waygate | Maiora | charted systems, about five in a Medium galaxy | the usual | a free one-day crossing to any other open Waygate, closed to those at war with its holder or shut out by it |
| Concord Lighthouse | Magna | the deep, about two in a Medium galaxy | the usual | an anchor of radius 8 at security 1.0, with no upkeep |
| Automata Foundry | Maiora | the deep, about two in a Medium galaxy | ×3 | a licence for Automata-lineage warships |
| The First Foundry (`foundry_core`) | Magna | the abyss, one a galaxy | ×6 | the Automata's master Foundry; destroying it beats the Automata for everyone (`07 D280` PR2) |
| The Elder Work (`elder_work`, also called the Crossing) | Grandia | the abyss, one a galaxy | ×8, and ×1.5 more a stage | four stages restored one at a time: energy 130,000 at the first, then calm and steady currents within 20 cells, then a record that pays insight at the third (`07 D280` PR3; the numbers are placeholders) |

A work follows its colony when it is captured; a captured Grandia work sleeps five years; `RazeWork` ruins a hostile work in 90 days once its owner's starbase is gone.

### Ascendancy and the Threshold

An empire past Type III with five active Grandia works is **Ascendant** (`07 D277` O5). An Ascendant empire can win the game by the **Threshold**, built in `07 D280` PR4 (2026-12-08 and 12-09). Five conditions open it: the empire is Ascendant; the Recusants have fallen; the Automata are defeated; every other empire that was ever Ascendant is gone, a subject, or beaten and without a Grandia work; and the empire holds the Elder Work at its third stage. Then `OpenThreshold` starts a special project in the last awake research slot: 450,000 research over 1,800 days, with 40,000 alloys, 5,000 components and 500 exotic matter taken from the capital's market at the start (a 300-year game's numbers, all placeholders). It pauses in any month a condition fails. Finishing it is the victory. AI empires open it too (PR7a, 2026-12-15). See [Precursors and the Expanse](Design-Precursors-and-the-expanse) and [AI and victory](Design-Ai-and-victory).

Medium seeds 1–3 gave 23, 24 and 23 ruins, of which 19, 21 and 21 lie at depth 6 or more, and 2, 2 and 1 Magna ruins, all at depth 10 or more (`05 S1`, `05 S2`). Switching a structure off removes it from building and from generated ruins (`05 S1`). Deep space and its depth bands are on [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace).

### Hyperspace Lock trade links (M19a)

An empire's hub pair takes the Hyperspace Lock jump when both hubs' systems hold a Hyperspace Lock it may use (its own, an ally's or an open-borders partner's) and the jump is quicker than the pair's route: the jump's days, no piracy, all cargo landed, closed by a blockade at either gate system. It is derived at route time, with no state, no save bump and no field rebuild; pact routes and the Galactic Exchange's legs still fly (`07 D283`, owner's call 1A; merged 2026-11-23 per `00-status.md`). The Mass Driver is the other structure trade reads (`07 D78`). See [trade-and-logistics.md](Design-Trade-and-logistics).

### Technology and the Kardashev gates

Every structure names its tech in `megastructures.json` (`tech`). Under the tech-tree rework, the Dyson Swarm is part of the gate to Kardashev Type I and the Dyson Sphere the gate to Type II; the Sphere's tech moves from tier 3 to tier 5 (and waits for 222 known techs, `07 D293`); the Swarm is known from the start and its sections climb a ladder of five techs to tier 3 (T5b, `07 D278 §16`); the works of tiers 6–7 are the path to Type III. The Lance's tech became `collapse_engineering` (Degenerative Collapse) (`07 D278`). A Kardashev type needs its structure for every empire (`07 D278`, call 8). See [progression.md](Design-Progression).

### The AI and megastructures

S1 left the AI building no structures (`07 D79`). T2 (merged 2026-11-23) has the AI order great works: once a year, with none of its own under construction and its month's margin not negative, an AI empire orders the first work it knows whose first stage its markets hold `worksStock` (2) times over, with the treasury's credits and influence for it; the next Kardashev type's structure before the others; at the first of its eight largest starbases whose system takes it (`ai::works`, `07 D278` call 8). After the gate's structure it orders a kind it holds none of before a kind it already holds (the owner, 2026-11-25, `07 D278 §16` call 20), and within each group the work its personality needs most (M19c, `07 D283`). T5b (`07 D278 §16` items 24 to 26): the reserve of twice the bill stays strict for what expansion spends (the colony ship's and the starbases' bills) and is met for the rest by what the empire holds and makes over the stage's build days; a Type 0 AI leaves its Swarm until it holds three colonies outside home (`worksColonies`); and an AI's half-built work does not start its next stage on its own: its plan orders each one under the same reserve, the type's own work first. T5c (`07 D293`): an AI orders a further work of a stacking kind only while it would still add `worksGain` (5%) of its largest effect, which stops it at three Coronal Colliders; before, AIs finished 138 of them in eight 300-year games while rare ore kept 21 empires from a first Athenaeum. O6a (2026-11-30) widened the advisor to every deferred kind, ruins and the weapons (below).

### O6a: the AI uses the great works (2026-11-30)

O6a is the AI side of `07 D277`'s last phase, built on the spec session's rulings O6-a to O6-h (`07 D277 §27`, `§28`; merged 2026-11-30, `00-status.md`). It adds no saved state.

- **The works advisor** (yearly, `ai::works`). It may order every kind that O2 to O4 had left out: the paired works (Radiant Causeway, Trunkway) at the two ends of a standing own corridor, the Praetorium, Cenotaph, Breaker's Yard, Current Engine, Grand Lock and Psionic Singularity, each under its existing site rule. The three weapons stay out for every personality below `weaponsMilitary` (1.5), which is all but the militarist and the machine row. Cell works (the Pharos, the Abyssal Well) and restore-only works stay out of its orders (`§28`, O6-c). Since CR6b one works year in `navalYears` (3) is the navy's (above), and since K-pace a Type I empire's gate and research works no longer wait for the doubled reserve.
- **Three needs** sort the advisor's choices after the gate work and the beacon: while short of the next Kardashev type's rating, the energy work with the best output over its first stage's bill; then a Vault or a Causeway while an own market holds `storeFull` (0.95) of its energy storage; then a work whose output answers what the empire lacks (`§28`, O6-b).
- **Restoration.** One ruin at a time: the nearest known ruin it may restore under the works' reserve, ranked as a build of that kind, carried by an idle construction ship; with no construction ship, it orders one (`§28`, O6-d).
- **The weapons step** (monthly, after the works). At war, a militarist's charged Stormcaller and Lux Separatio target the enemy system in range whose region has the most 30-day trade units. A charged Degenerative Collapse fires only at the nearest own system with no colony and no work, to site a Penrose Sphere it knows and holds none of (O6-e). A Lux Separatio short of Dark Matter for its next shot sends one idle fleet to haul one shot's worth from the fullest Harvester (O6-f). At war, an idle armed fleet standing at an enemy's gate work (Swarm, Sphere, Lattice) or Grandia work razes it, and each Waygate is kept shut to the holder's rivals (O6-g). A finished Current Engine is aimed at the capital, and re-aimed only if the capital moves (O6-h) (`§28`).
- **Measured.** Over eight seeds to year 300 against main, empires at Type I fell from 57 to 40 and at Type II rose from 3 to 13; one Radiant Causeway stands at year 300, and no AI holds a weapon (`§28`). On the AI-plan bench neither new step is among any empire's three slowest; the AI plan read 185.5 / 278.9 µs against the 294 µs tripwire (`§28`, `00-status.md`).

### O6b: the great works' interface (2026-11-30)

O6b is the UI and tools side (`07 D277 §29`, rulings O6-i to O6-m; merged 2026-11-30 with no sim change, `00-status.md`).

| Part | What it does |
|---|---|
| Domains | the systems layer's mark list tints a ring on systems within an own Lattice's radius, an own Conveyor's, or holding an own active Waygate; unknown systems are skipped and sensed ones dimmed (O6-i) |
| The rating by work | `Query::Rating` gives the Kardashev tooltip's energy by work: the top ten as "Name at System: N", then "N other works" (O6-j) |
| The build list | sorted by scale, under Prima, Maiora, Magna and Grandia headers; restore-only works stay hidden (O6-k) |
| Controls | on the starbase panel, Heading… (`SetCurrent`, a map pick), Close… (`CloseWaygate`, to everyone or one empire), Haul… (`HaulDarkMatter`) and Raze… (`RazeWork`, at a foreign work where an own armed fleet stands); `Query::Order` runs the sim's validation, and a refused control is greyed with its reason (O6-l) |
| datacheck | two rules: a Kardashev gate no work can build or restore, and a work spending Dark Matter that none makes (O6-m) |
| Bench | two rows: the S1 world at 400 works, and the monthly raster with 8 storms and 40 calm, snare or current works (O6-m); merged before they ran, and both later passed (`docs/daily/2026-11-30.md`) |

Left out: razing a deep cell's work from the panel, which is per system (`§29`).

### Ownership

S1 built no transfer, on the premise that no MVP path moved a starbase to a new owner (`07 D78`). Since O5 (2026-11-29), works follow their colony row when it is captured, at the end of `combat::conquer`, so capture, peace, rebels and the court are covered. A non-Grandia work's rows and upkeep move to the new owner. A captured Grandia work goes dormant for 1,800 days and then stands again. A cell work follows nothing (`07 D277 §26`, O5-a, O5-c).

### RTS and TB

Orders, stages and restorations are constructions and commands that resolve on ticks; failure and decay run on yearly timers; both clocks behave alike (`07 D78`, `13 §6`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Set | The themed set of great works in three scales (its first names were replaced with the game's own on 2026-11-26) | 2026-11-13 | `07 D70` |
| Scale | Up to the Magna scale in MVP; replaces `01 §9.8`'s 1.0 list (Orbital Ring, Dyson Swarm, Athenaeum with +25% skill gain, Habitat) | 2026-11-13 | `07 D70` |
| Ruins | Deep-space rewards, sometimes in normal space as in Stellaris | 2026-11-13 | `07 D70` |
| The model | One data model; effects as modifier rows; hooks opted into by data; stages as constructions | 2026-11-14 | `07 D78` |
| Anchor reach | A Hyperspace Anchor holds every corridor in its radius, not only its owner's | 2026-11-14 | `07 D78` |
| Restoration | A construction ship carries 25% of the stages' bill from its system's starbase market; deep ruins claimed by beating automata | 2026-11-14 | `07 D78` |
| Driver link | A new Mass Driver auto-links to the empire's oldest unlinked driver; the pair's routes take a quarter of the days | 2026-11-14 | `07 D78`, `D79` |
| Cuts | The World Quarry's shrinking (it decays instead) and star ageing; the Ringworld kept its three sections | 2026-11-14 | `07 D79`, `D82` |
| Sphere and Swarm | The Sphere needs and replaces the Swarm; its dimming is a growth malus on the system's own colonies at completion | 2026-11-14 | `07 D81` |
| The Lance | Provisional rules, fired on energy since E1; removed in O1 | 2026-11-14, 2026-11-27 | `07 D80`, `D82`, `D57`, `D277 §8` |
| Lance war | A strike outside war declares war (to humiliate) | 2026-11-14 | `07 D115` |
| Megabore name | The Crystal Megabore became the Rare-ore Megabore, now the Core Auger (id `crystal_megabore` kept) | 2026-11-14 | `07 D57` |
| Kardashev gates | Swarm in the Type I gate, Sphere in the Type II gate; a new roster of great works scoped separately | 2026-11-21 | `07 D278` |
| AI and great works | The AI builds great works as part of development, triggered by having the resources | 2026-11-23 | `07 D278` call 8 |
| Hyperspace Lock trade | A route shortcut, as the Mass Driver's | 2026-11-23 | `07 D283` call 1 |
| Capstones | New capstone structures, designed with the ascension paths later | 2026-11-23 | `07 D283` call 3 |
| AI advisor | M19c: one structure at a time | 2026-11-23 | `07 D283` call 5 |
| Own names | Eleven works and five techs take the game's own names, display names only with every id kept; each renamed work's own effect rides on the great-works phases; the docs stop using kilo, mega and giga | 2026-11-26 | `07 D292` |
| O1 | Scales for tiers, 128 works and 4,096 rows, five works making goods at a place, the Lance removed; save v50 | 2026-11-27 | `07 D277 §21` |
| Belt Redoubt under ST1 | Its batteries stay on the starbase core, since they are a structure's, not the size table's | 2026-11-23 | DESIGN (ST1's autonomous call 2), `07 D284` |
| O5's calls | O5-a to O5-m, each A: works follow their colony, `RazeWork` once the owner's starbase is gone, a captured Grandia work sleeps, Waygates closed at war and closable by their holder, Ascendancy counted with no victory code | 2026-11-29 | `07 D277 §26` |
| O5's seat fix | A deep ruin of a star, body or system work is seated at its restorer's nearest own starbase market, not system 0 | 2026-11-29 | `07 D277 §26` |
| O6's calls | O6-a to O6-m, each A: two phases (AI, then UI and tools); every deferred kind for the advisor; restoration one at a time; weapons at war for militarists only; one Collapse for a Penrose; razing only where a fleet stands | 2026-11-29 | `07 D277 §27` |
| O6a's own calls | Energy lost to storage read as a market at 0.95 of its storage; the Collapse's "at most one" approximated without saved state; hauling for the Lux Separatio only; cell works left out | 2026-11-30 | `07 D277 §28`, DESIGN |

## Not yet built or still open

- **The great works roster.** `07 D277`'s roster is built, and so are the victory check, the Elder Work's placement and guards, and the Automata's core (`07 D280`). Their numbers are placeholders for a balance pass. How the eras of `01 §9.6` sit beside the Kardashev ages is open (`07 D278`; DESIGN.md open questions).
- **UI gaps:** no razing of a deep cell's work from the panel (`07 D277 §29`); the Stormcaller's 20-cell range circle and a depth readout for the cell picker are not done (`00-status.md`, 2026-11-28). The AI builds no cell work, so it never builds a Pharos or an Abyssal Well (`§28`). The Stormcaller's casus belli is not built (O3-b, `§23`).
- **Capstone structures** for the three ascension paths will be designed with the paths, after the Expanse and the later genemodding phases (`07 D283`).
- **The renamed works' own effects** (`07 D292`): built in O1 (the World Quarry's output by its body's size, the Sun Dredge's by its star's luminosity, the Coronal Collider's failure tied to hyperspace weather, the Crown City's slot), O2 (the Core Auger built on a Mantle Tap) and O3 (the Hyperspace Lock drawing energy for a crossing, the Cloudhold's gas vents) (`07 D277 §21`–`§23`). Not built: the Breaker's Yard's scrapping (`§22`).
- **Star ageing** (the Sun Dredge) and the **World Quarry's shrinking** were cut (`07 D79`, `D82`).

## Discrepancies noted

- **Two AI rules for building structures.** `07 D278` call 8 (2026-11-23, built in T2 and merged): an AI orders great works once a year, the first work it knows whose first stage its markets hold twice over, the next Kardashev type's structure first. `07 D283` call 5 (2026-11-23, owner's answer A): M19c will add "an advisor on the planning day: the highest-value structure it can afford within its budget's reserve (energy, research, trade and defence weights by personality), one at a time". `D283`'s survey also states "the AI builds none (`D78`'s gap)". Later sources treat T2's yearly `ai::works` as the works advisor: `07 D277 §27`–`§28` add O6's needs to "the advisor" inside `works`, and M19c's personality weighting sits within its groups. `D283` call 5 still places the advisor "on the planning day", while `works` runs once a year.

## Sources

- 13 §6 Megastructures
- 13 §7 Milestones
- 01 §9.8 Megastructures and ascension
- 07 Decisions: D57, D70, D78, D79, D80, D81, D82, D113, D115, D136, D277 (§21–§29, O1 to O6b), D278, D280, D283, D284, D292, D320, D322
- 05 Milestones: S1, S2, M19
- 00 Status (S2, M19a, T2, O5, O6a and O6b merges)
- Daily summary 2026-11-30 (O6a, O6b, O6b's bench rows)
- DESIGN.md (pillar "Megastructures"; open questions; autonomous calls of 2026-11-14; change log)
- `data/content/megastructures.json` (placement, stages, hooks, ruins) and `data/content/strings/en.json` (names)

## Related pages

- [Overview](Overview)
- [starbases.md](Design-Starbases)
- [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)
- [trade-and-logistics.md](Design-Trade-and-logistics)
- [economy-and-resources.md](Design-Economy-and-resources)
- [progression.md](Design-Progression)
- [colonies-and-surfaces.md](Design-Colonies-and-surfaces)
- [diplomacy-and-war.md](Design-Diplomacy-and-war)
- [ai-and-victory.md](Design-Ai-and-victory)
- [ships-and-fleets.md](Design-Ships-and-fleets)
- [modding-and-data.md](Design-Modding-and-data)


---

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
- **How the front advances** (the owner, 2026-12-22, `07 D326`): the hexes held follow the share of the defence pool broken, and the core falls last. `15 §3`'s first design, one hex for each won day, is dropped.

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


---

# Progression

**Status:** in progress, as of 2026-12-21. Built: government, policies, edicts and the modifier system (M7), eras I to III (M7) and Era IV (M20a); the open tech tree of `07 D278` (T1 to T5c, 2026-11-23 to 11-27); institutions in place of traditions (`07 D282` I1 and I3 on 2026-12-01, I2a on 12-02, I2b on 12-04); research slots and implementation (`07 D314` RR1 on 2026-12-03, RR2 on 12-05); and the re-pacing of `07 D321` (T2r, 2026-12-14). Not built: the rest of I2, I4 and I5; RR3 to RR6; the ascension paths.

Progression is how an empire changes what it is and what it can do over a game. Technology is an open tree of 415 techs climbing toward Kardashev Type III. Institutions are policy trees bought with unity and gated by administrative capacity, and finished trees lead to laurels. Authority, civics, policies and edicts set the rules of government. Eras mark how far an empire has grown. Every effect of all of these reaches the simulation through one path, the modifier system, so every number on screen can show the stack that made it. Costs, days and years on this page are for a 300-year game unless it says otherwise. At another length the costs and days scale with it, so on Normal (450 years) they are half as much again (`07 D322`, `docs/33`).

![The Kardashev climb from Type 0 to Ascendant](img/kardashev.svg)

![The tech tree: one mark per tech, by category and tier](img/tech-tree-overview.svg)

The same chart with every tech named: [the full tech tree](img/tech-tree.svg). Both are drawn from `data/content/techs.json` by `.github/scripts/wiki_charts.py`.

## How it works

### The modifier system: one effect pathway

Every effect from techs, institutions, civics, authorities, policies, designations, laurels, edicts, events, situations, leaders, difficulty and the persona's skills is a modifier row (`02 §5`, built in M7, `07 D36`).

- A row is `(scope kind, scope id, key, value, op, source, expires tick)`. Keys are interned names such as `job.miner.output` or `pop.skill_gain`; an unknown key is refused at load.
- The effective value of a `(scope, key)` pair is `base × Π(1 + mul) + Σ add`.
- **Factors** (job outputs, research, unity, trade value, freight, costs, growth, mortality, skill gain and decay, adjacency scale, piracy growth) fold with base 1, and the consumer multiplies in its own base (for example 4.0 per miner). **Terms** (happiness, stability, Quality of Life (its key is still `planet.amenities`), housing, slots, caps, service radius, skill output, tax tolerance, accessibility, piracy security, influence's add) fold with base 0 (`07 D36`).
- The cache holds one entry per `(scope, target, key)` with `[Π(1 + mul), Σ add]`. Empire entries sit in a dense empire × key array; a colony's value is its owner's entry combined with its own, written into colony columns on refold.
- Any insert, removal or expiry marks its key dirty. Dirty entries refold in daily step #9 and again in #27 (`cleanup`), so nothing is reapplied unless its inputs changed. The cache is derived, never saved, and rebuilt on load.
- The tooltip query returns the full stack with sources, for example "Miner output: 4.0 base; +15% Mining World; +10% Mining Guilds; −25% low stability". `CLAUDE.md` requires a breakdown on every number shown.

The M7 acceptance test folds the Mining designation, Mining Guilds and Deep-Core Mining into the homeworld's miner factor `1 × 1.15 × 1.15 × 1.10`, and changing one modifier refolds exactly one cache key (05 M7).

Designed and not built: under the tech rework, tech modifiers will stop being rows. The fold of a dirty `(empire, key)` entry will add the known techs that carry the key from an index built at load, and the tooltip will list them as it lists rows (`07 D278 §13`).

### Technology: an open tree to Kardashev Type III

The owner reworked the tree on 2026-11-21 (`07 D278`). The rules below are `01 §9.1` as rewritten for it.

**What is built.** Track T built the rework in phases, each merged into `main` after its gate (`00-status`; `07 D278`'s "Built" blocks; `07 D293`):

| Phase | What it holds | Merged into `main` |
|---|---|---|
| T1 | the open tree: 399 techs in the first content pass, goals, deeds, no draw | 2026-11-23 |
| T2, first slice | the Kardashev rating and type gates, tier 3's doubled cost, the idle bank cap | 2026-11-23 |
| T2, second slice | insight, tech skipping, reverse engineering of a fleet (save v41) | 2026-11-24 |
| T2, keys slice | five keys the tree raises (`survey.speed`, `dig.speed`, `anomaly.chance`, `structure.cost`, `structure.speed`) | 2026-11-24 |
| T3 | the AI researches by goals from need and personality | 2026-11-24 |
| T4 | the tree view | 2026-11-25 (built 2026-11-24) |
| T5a | six keys on trade and intrigue, two bench rows, a pace line in `tools balance` | 2026-11-25 |
| T5b | the Dyson line (`07 D278 §16`): a basic Swarm known at the start, six sections, the Sphere and the Aperture; tier 3 at 4,600; new energy anchors | 2026-11-26 |
| T5c | the pace after the delivery fix (`07 D293`): the count gates at 178 and 222 techs, the AI's Coronal Collider floor, the knowledge lines at about 70% | 2026-11-27 |
| T2r | the re-pacing (`07 D321`): each known tech adds 1.6% to a tech's cost, up from 1.2% | 2026-12-14 |

**Fields and categories.** Three fields, physics, society and engineering, with four categories each (twelve in all). Physics gained astrogation, society gained security, engineering gained spacecraft (`07 D278 §1`). Since the research rework's first phase (`07 D314` RR1) research is one pool divided between six to ten free slots; the fields group the tree, the tier gate and the `empire.research.<field>` bonuses (below).

**Researchable.** There is no draw. An empire may research any tech that is researchable:

| Condition | Rule |
|---|---|
| Prerequisites | all of its `prereqs` known, and at least one of its `any` when it names some; either may be in another field |
| Tier | tier t + 1 of a field opens once 6 of its tier-t techs are known (was 4 before the rework) |
| Deed | its `when` condition holds, when it has one: for example a dig, a first contact, a battle, a pact, a deep dive or a finished great work; the tree shows the deed in words |
| Age | its age's Kardashev type is reached: Type I for tiers 4–5, Type II for tiers 6–7 |
| Insight (built in T2, 2026-11-24) | or its insight has reached half, which waives all of the above (tech skipping). Dead beacons give a quarter of one and precursor caches half, in a technology of the finder's highest tier or the next that waits for no deed (`01 §2.1`) |

No prerequisite sits in a higher tier, and there are no forks: nothing an empire researches closes anything else (`07 D278 §3`).

**Tiers and ages.**

| Age | Tiers | Content | Gate |
|---|---|---|---|
| Toward Type I | 0–3 | near space, the first jump, an interstellar empire; ends with the Dyson Swarm | none |
| Toward Type II | 4–5 | stellar engineering toward a full Dyson Sphere | Type I |
| Toward Type III | 6–7 | speculative science and the largest great works | Type II |

All tier-0 techs are known at game start.

**Counts** (counted in `data/content/techs.json`, 2026-12-21). 415 techs: 136 in physics, 134 in society and 145 in engineering.

| Field | Tier 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | Total |
|---|---|---|---|---|---|---|---|---|---|
| Physics | 2 | 18 | 22 | 24 | 21 | 18 | 16 | 15 | 136 |
| Society | 2 | 18 | 22 | 25 | 20 | 18 | 16 | 13 | 134 |
| Engineering | 3 | 18 | 23 | 25 | 20 | 18 | 21 | 17 | 145 |
| All | 7 | 54 | 67 | 74 | 61 | 54 | 53 | 45 | 415 |

By category: computing 35, particles 36, astrogation 33 and field physics 32 (physics); biology 35, statecraft 37, economics 31 and security 31 (society); industry 36, materials 36, propulsion 37 and spacecraft 36 (engineering). T1 shipped 399 techs. The largest addition since is the ten for the Incursion's ship parts (`rift_salvage_*`, four at tier 6 and six at tier 7).

52 techs carry a `when` gate: 50 deeds, and two counts of techs known (`swarm_fabrication` at 178 and `sphere_closure` at 222, `07 D293`). 14 are `found` rather than researched and are reached only by insight: `phase_shielding`, `cosmic_string_harvest`, `guardian_intelligences`, `programmable_matter` and the ten `rift_salvage_*`. No empire is meant to finish the tree: the aim is that a strong one knows about 70% of it at the end and reaches Type III late (the owner, 2026-11-26; `07 D293`). Techs grant buildings, ship hulls and components, modifiers, a policy and the great works.

**One pool, six slots** (`07 D314` RR1, `01 §9.1`). Researchers, the Capital and research stations make one pool a day. An empire divides it between its slots by whole-percent shares summing to 100. A slot holds any researchable tech that no other awake slot is on. An empire has six slots and one more for each administrative-capacity breakpoint it holds, ten at most; a slot above capacity goes dormant after a month of grace, keeps its project, bank and share, and is paid nothing until it wakes. A slot's pay is its share of the pool times `empire.research.<field>` of its project's field, and it buys hundredths of the tech that stay on the tech when the slot moves on. A new empire starts with half the pool on its first slot (the Hyperspace Drive's) and a tenth on each of the other five. A slot's days left are at the usual rate: points an event or a cache gives at one go count as progress but not in the rate (`Ledgers::rday`). A computer empire funds its gene pools from the same rate.

**Goals are the queue.** An empire keeps up to six goals in order. An awake slot with no project takes the cheapest researchable tech no awake slot is on, on the way to the first goal that has one (a prerequisite or the goal itself; from an `any` group with none known, any of them). When the way holds a tech in a tier of its field still shut, the slot takes the cheapest researchable tech of the tier under that field's lowest shut one, so a goal opens its own tiers. With no such step, a slot on Auto takes the cheapest researchable tech of the field the fewest awake slots are working; with Auto off it waits and prompts. A slot on Auto, the player's or an AI's, serves that field first: the goals' step in the field, else the field's cheapest (`07 D314`). Every empire starts with the Hyperspace Drive as its first goal. `PickResearch` puts any researchable tech in a slot at any time; what was paid stays on the tech the slot leaves. Goals, picks, Auto and shares are commands (`SetResearchGoals`, `PickResearch`, `ResearchAuto`, `SetResearchShares`) in both RTS and TB.

**Cost.**

```
cost(tech) = base(tier) × (1 + 0.016 × techsKnown) × sprawlPenalty × empire.techCost
             × (1 − diffusion) / research.speed(category)
base = [0, 110, 380, 4600, 4800, 10000, 22000, 50000][tier]
```

The Hyperspace Drive carries an explicit cost of 150. `research.speed.<category>` divides the cost; it replaced the old draw weights, at a third of their values (`07 D278 §2`).

**Diffusion.** A tech costs 4% less for each empire in contact that knows it, 8% for a commercial-pact partner, and 12% for a pact partner while the empire's trade policy has no tariff (Free), times `research.diffusion`, capped at 50%. Free trade with empires ahead is the fastest way to catch up (the owner's call 4, `07 D278 §15`). As built, diffusion is summed over the contact mask at the cost check (track T's call).

**The Kardashev rating and types** (built in T2's first slice; anchors re-set in T5b, `07 D278 §16`).

| Rating | Energy made by the empire's markets a month |
|---|---|
| K 0.73 | 45 |
| K 1.0 | 1,200 (a full Dyson Swarm on a G star) |
| K 2.0 | 15,000 (a K star's closed Sphere, 18,000, clears it alone) |
| K 3.0 | 1,000,000 |

The anchors were 45 / 2,000 / 50,000 / 1,000,000 after T2's first slice; T5b set them from the Dyson line's yields (`01 §9.1`, `07 D278 §16`). The rating is read once a year, interpolated on the logarithm between the anchors (`research.kardashev.energy`). A type is a latch: an empire takes the next type when its rating reaches it and it holds that type's finished structure, checked yearly and when a work is finished. The structures are the Dyson Swarm for Type I, the Dyson Sphere for Type II and the Star Lattice for Type III (`research.kardashev.types`, `07 D277`). An empire keeps the type whatever happens to its energy afterwards. The same rule holds for AI empires, which order the great works themselves (below). Two techs wait for breadth as well as prerequisites: the Swarm's last section's tech (`swarm_fabrication`) for 178 known techs and Sphere Closure for 222 (160 and 210 until T5c), so a type cannot be had by a beeline (`07 D293`).

**The idle slots' banks** together hold at most the cost of one tech of the next age's first tier at that day's price: tier 4 before Type I, tier 6 before Type II, tier 7 after.

**Pacing.** The starting empire makes 21 points a month (2 researchers × 6, plus Capital I's 3 per field) and puts half of it on the Hyperspace Drive. That costs `150 × (1 + 0.016 × 7) = 167`, so it lands after about 16 months, or about 24 on Normal (`07 D314`). Opening tier 2 takes six tier-1 techs at 124 to 133 each, about 770 points a field.

The last measured pace, in 300-year test games of 8 AI empires each (`07 D321`; read the years as shares of the game on Normal):

| Measure | Result |
|---|---|
| Strongest AI's share of the tree at year 300 | 75% (the owner accepted it, 2026-12-13) |
| Typical AI's share | 70% |
| AI empires reaching Type I | 118 of 128 |
| The leaders' first Type I, median | year 114.5 |
| AI empires reaching Type II | 70 of 128 |
| The leaders' first Type II, median | year 190.5 (target 190 to 225) |

**The three ways to learn a tech** (the owner's call 2, `07 D278 §5`; built in T2's second slice, 2026-11-24, except taking a captured building apart):

| Way | Rule |
|---|---|
| Research | the empire's researcher pops, points a field a month against the project's cost |
| Reverse engineering | a ship, building or relic of unknown tech taken apart at the capital, or a ship at a system with the empire's finished Breaker's Yard (`ReverseEngineer`): the hulls' build days; each unknown tech aboard gains 30% insight; the item is consumed |
| Scavenging | digs and anomalies pay insight through the event effect `{ "tech": "progress", "id", "points" }`; caches pay hulls and relics to use or take apart |

**Insight** is the share of a tech's cost already paid. An empire holds up to sixteen insights; when full, the smallest gives way. Holding and using an item of unknown tech builds insight at 1% a month to a ceiling of 50%. A battle against a design with a component the empire cannot build gives 2% a battle, to 25%. FC4's steal-tech operation gives 50% on the stolen tech. At half, the tech can be researched without its prerequisites, tier, type or deed; at the whole, it is known.

**The tree view** (T4, built 2026-11-24) is the research screen: tiers as columns under the three ages' banners, a category a row, a tech a card, every prerequisite a line. The header carries the era, the techs known, the Kardashev rating and type, and what the next type still needs. A card shows its state (known, the project, researchable, waiting for its deed, locked), its insight, and in its hint what it does, what shuts it and its cost factor by factor. The research slots run across the top as tiles, each with its share, its Auto switch and its project. A click puts a researchable card in the chosen slot, queues the implementation of a known card marked "!", and sets or clears a goal on any other. The goals (six, in order, drag to reorder), the implementation queue, a search and the filters sit beside the tree. The fleet screen lists a fleet's unknown tech and carries the Reverse engineer order; reaching a type fires its event and a line in the turn report (`01 §9.1`).

**Tech hooks.** 153 techs were listed as carrying one modest modifier where they should do more. Many have been wired since, mostly by the great works, terraforming, genes and weapon techs. `docs/20` lists every one and says which are done (docs/20).

**Bigger without power creep.** Over tiers 0–3, the stacked bonus on every modifier key the old tree had equals the old tree's; `07 D273`'s two size levers (`empire.colonyPops`, `empire.popUpkeep`) stay on their own techs (track T's call, `07 D278 §15`).

### The research rework (first two phases built)

The research rework is the owner's direction of 2026-12-02 (`07 D314`), scoped by track T in docs/26. Its first phase, RR1 (one pool, the slots and their shares, progress kept on the tech, the goal walk per slot), merged on 2026-12-03 (save v65). RR2, implementation, merged on 2026-12-05 (save v73). RR3 to RR6 are not built. The owner asked to move research away from the physics / society / engineering frame toward more specialisation, with one research total divided between six slots, and with research in two components: knowledge that spreads slowly by trade and openness, and implementation that takes faction-scale capital "(or immense personal wealth)" (`07 D314`).

**Implementation as built** (`01 §9.1`). A known tech that opens a building, hull, part, policy option or great work must be implemented before that thing can be used; its modifiers apply at once. 156 of the 415 techs open a thing. An implementation is a project at the capital: credits are paid when it starts and goods are drawn over its days, both by tier. Two run at once and eight wait in a queue. Each empire in contact that has implemented the tech takes 10% off the bill, to half. Auto starts them from a budget, 25% of the month's margin by default. The top bar counts the techs not implemented.

What the scope proposed (`docs/26`; the first two phases are built, the rest is a plan):

- **Disciplines.** The tree's twelve categories become the disciplines that research is divided among. The three fields stay as groupings: a colour, a band on the tree, and the breadth the tier gate counts (six techs of a field's tier still open the next). No tech moves (`docs/26 §3`).
- **One pool, six slots.** Researchers make one research pool; the `research_split` policy went. The pool is divided between six slots, each with a project, a share in steps of 5% (the shares sum to 100%) and optionally a lead. Progress is kept on the tech, so moving a slot loses nothing. Goals stay the queue, walked per slot (`docs/26 §3`).
- **Knowledge and implementation.** Knowledge is a share from 0 to 100% held on every tech; insight folds into it, and the tree's gates read it. Once any faction knows a tech, every other faction gains knowledge of it each year through a link term (contact, commercial pact, research pact, free trade) and a new Openness policy (Open, Guarded, Sealed); this replaces the diffusion discount. Implementation makes a known tech usable: a project billed in credits and commodities by tier and by what the tech opens, with a queue and a budget, 10% cheaper for each faction that has implemented it, to half. A persona can implement a tech for her own company or buy a licence (`docs/26 §4`).
- **Specialisation.** Leads on slots (3% a level, 10% more in the lead's trait discipline), civics, authorities, origins, institutions, factions and great works act on the per-discipline keys (`research.speed.<discipline>` exists for all twelve) (`docs/26 §5`).
- **Synergy.** Pairs: each discipline has two to four partners taken from the tree's cross-category prerequisite lines (398 of 929 lines cross categories); two slots on partner disciplines, each with at least 10% of the pool, both run 10% faster. Paths: eight named arcs across two or three disciplines, each a tag on about a dozen techs, with bonuses at three, six and nine implemented (`docs/26 §6`).
- **Phases.** RR1 (one pool, slots, knowledge, the goal walk per slot, 700–900 lines), RR2 (implementation, 600–800), RR3 (spread and the Openness policy, 250–350), RR4 (leads, discipline keys, pairs and paths, 300 lines and content), RR5 (the persona's implementation and licences, 250–350), RR6 (balance on eight seeds) (`docs/26 §8`). The spec session's placement: track T plans RR1 and builds nothing until K-pace and `07 D282` I2a are on `main`; RR1 and RR2 come before I5's re-tune and `07 D308`'s final acceptance (`07 D314`).

**The owner's four calls** (2026-12-02; `docs/26 §9`):

| Call | Her answer |
|---|---|
| What each slot holds | "6 free slots, and you gain an extra slot for a given amount of admin capacity" (her own words; the recommended option was a discipline with its own project) |
| How far implementation reaches | "Only techs that open a thing": 81 of the 404 techs then (buildings, hulls, parts, policies, great works), 156 of 415 now; research costs stay as they are. A tech that opens a weapon needs implementing too (2026-12-03) |
| The form of synergy | "Pairs and named paths (Recommended)" |
| How fast knowledge spreads | "Slow, still needs the capital/implementation component" (her own words): about forty years for a tier-3 tech from one commercial-pact partner, and a tech that opens a thing still needs implementing |

The owner confirmed track T's two readings: a slot is not bound to a discipline and takes any tech; and there is one more slot at each institution capacity breakpoint, to ten at most.

### Institutions (formerly traditions) and ascension

The owner replaced the Stellaris-style traditions with Civilization 5-style policy trees named **institutions**, gated by administrative capacity (`07 D282`, 2026-11-23). Phases I1 (rules and content) and I3 (the AI) were built by track M and merged into `main` on 2026-12-01 (save v58, `00-status`). The traditions built in M7 (three trees of an adoption effect, five perks and a finisher) are gone from the game; saves convert them on load.

- **Trees.** Twelve: the owner's seven (Exploration, Expansion, Commerce, Internal Development, Research, Industrialism, Militarism) and the five she added (Diplomacy, Statecraft, Intrigue, Great Works, Commonwealth) (`07 D282 §6–§7`, call 1).
- **Shape.** Each tree has an opener, 15 institutions in five tiers of three, and a finisher: 17 choices a tree, 204 in all, of which 180 are institutions. An institution needs its tree open, its tier unlocked by capacity, and one institution of the tier before. Every institution can be taken in time; there are no exclusive picks (call 2). A finished tree grants a laurel slot (`07 D282 §2`).
- **Capacity tiers.** Tier I is open from the start. `07 D282 §3` set tiers II to V at administrative capacity 60 / 110 / 180 / 270; as built they are provisionally 45 / 57 / 120 / 220, read off the AI's median capacity curve, for I5 to re-tune. After 30 days under a breakpoint the tiers above go dormant: their effects stop, they stay held, and they wake at no cost when capacity returns (call 3). No institution grants capacity.
- **Cost** in unity: `150 × (1 + 0.15 × held) × (1 + 0.20 × breakpointsReached) × sprawlPenalty × empire.institutionCost`. Taking an institution spends no capacity (`07 D282 §4`).
- **Opening.** Every tree is open from the start except Diplomacy and Intrigue (a first contact) and Great Works (one finished great work) (`07 D282 §5`).
- **Live and pending.** 117 of the 180 institutions work; 63 need a rule the game does not have yet, are shown as "(coming)" and cannot be taken. Live by tree: Exploration 4, Expansion 15, Commerce 12, Internal Development 14, Research 13, Industrialism 15, Militarism 13, Diplomacy 0, Statecraft 15, Intrigue 0, Great Works 11, Commonwealth 5.
- **Finishing.** A tree finishes when every live institution in it is held and it has at least 8 live. Eight can: Expansion, Commerce, Internal Development, Research, Industrialism, Militarism, Statecraft and Great Works. Some finishers add a grant: a colony ship (Expansion), 2,500 credits (Commerce), a free great-work stage (Industrialism, Great Works), a flagship (Militarism) or a free reform (Statecraft).
- **Interim openers.** Two stand until I5: Expansion's opener gives pop growth +10% and Internal Development's gives +5% output on every job. Intrigue's opener and finisher do nothing yet.
- **Other built rules.** The command is `AdoptInstitution`; the third civic slot opens at 8 institutions held; the AI takes the available option with the best personality weight and builds an administrative office when capacity is within 10 of a breakpoint (I3). The Institutions tab on the research screen is plain; I4 will draw the grid and the capacity bar.
- **Laurels.** Built: three perks (Age of Inquiry, Long Reach, Common Purpose), each bought with unity once one tree is finished. Builders' Pride and the ascension path openers are not built.

**Ascension paths** are designed and not built. The first plan had Biological, Synthetic and Psionic paths, each a chain of three perks. The owner revised this on 2026-11-23 (`07 D283`, call 2): the Psionic path is the path to the Singularity (the Expanse scope); a Synthetic path opens after contact with the Automata; Biological ties to genemodding, which `07 D286` scoped for both the persona and the empire's species and whose first phase (GM1) is built. The capstones will be new structures designed with the paths (call 3, option B). M19b, the ascension phase, left M19 and will be built once those three scopes land. Full AI persona cores belong to the synthetic ascension; AI cores as a researchable tech that improves characters' efficiency are the owner's call of 2026-11-23 (`07 D284`).

### Authority, civics, policies and edicts

Built in M7 (`01 §9.5`).

**Authority.**

| Authority | Elections | Bonus |
|---|---|---|
| Democratic | every 5 years (`07 D241` call 5) | +5 stability; vote weight 1 per pop |
| Oligarchic | every 10 years (council) | +5% research |
| Autocratic | ruler for life | +1 influence |

Reform costs 200 influence and has a 10-year cooldown. 1.0 adds Hive, Machine and Corporate authorities (`01 §3`); machine and hive species are NPC only (`07 D230`). The authority also sets whose weight counts in politics, the agitation rate and suppression price ([Factions and characters](Design-Factions-and-characters)).

**Civics.** Two per empire, a third once 8 institutions are held (`07 D282` I1; it was a finished tradition tree). Each is a set of data-driven modifiers. M15c (`07 D301` call 3, merged 2026-11-30) grew the civics from 8 to 30, each gated by ethics and authority, set with `Command::SetCivic` (see [Civilisations and species](Design-Civilisations-and-species)). The eight built in M7:

| Civic | Effect |
|---|---|
| Mining Guilds | +15% ore |
| Merchant Republic | +10% trade value |
| Technocracy | +10% research; needs Rationalist |
| Martial Code | +10% fleet damage; needs Militarist |
| Yeoman Worlds | farmers +10%, Quality of Life +2; needs Pacifist |
| Meritocracy | `pop.skill_gain` +15%, `pop.skill_output` +0.05 |
| Corporate Charter | `tax.tolerance` +0.05, +5% trade value; not with Egalitarian |
| Feudal (FC4) | no modifier rows; NPC fiefs. Open to autocracy and oligarchy only; a seeded 25% share of AI empires hold it (`07 D219`) |

Ethics drift (`01 §9.3`) was built in M15b (merged 2026-11-30): each cohort moves 1% a month toward its colony's lived-conditions target (`00-status`).

**Policies.** Twelve, free to set, each then locked for some years:

| Policy | Options |
|---|---|
| Living standard | Austere / Standard / Comfortable; 10-year lock |
| Immigration | Open / Selective (default) / Closed; 1-year lock |
| Emigration | Free / Closed; 1-year lock |
| Refugees | Accept / Refuse; 1-year lock |
| Trade | Free (tariff 0) / Protectionist (domestic markets first, tariff 20%); 1-year lock |
| Taxation | Low 0.10 / Standard 0.25 / High 0.40 / Punitive 0.60; 1-year lock |
| Commerce | Credits / Mercantile / Innovation; 10-year lock |
| Education | Minimal (`pop.skill_gain` × 0.75, free) / Standard (free) / Generous (× 1.5 at 0.2 credits per pop per 30 days); 1-year lock |
| Energy backing | Low (a quarter) / Standard (a half) / High (three quarters); 1-year lock |
| Automation | Labour Protection / Assisted (default) / Full; 1-year lock |
| Robot ownership | Owners (default) / State / Social; 1-year lock |
| Machine rights | Outlawed / Servitude / Limited (default) / Citizenship; 5-year lock |

Conceding a party's demand is a policy change.

**Edicts.** Temporary empire buffs paid in influence or credits. Three open at Era II, run 2 years and are paid per 30 days: Mining Subsidies (+10% ore, 30 credits), Research Grants (+10% research, 40) and the Trade Charter (+10% trade value, 30). The Levy is open from the start (100 influence once; seizes 50% of every colony's private wealth; −10 happiness for a year). M17b's market subsidies (levels 1–3) are paid on the edicts row.

### Eras

Eras I to III were built in M7 and Era IV in M20a (`01 §9.6`; `07 D287` call 2).

| Era | Gate | Unlocks |
|---|---|---|
| I Dawn | start (pre-FTL) | in-system colonies, domes, habitats, stations; the Levy |
| II Expansion | Hyperspace Drive known, First Jump completed, and ≥ 1 colony outside the home system | hubs beyond the capital, starbase size 4 (Keep), the other three edicts |
| III Consolidation | 8 colonies across ≥ 4 systems, and any tier-3 tech | starbase size 6 (Fortress); the mid-game crisis, by the galactic era |
| IV Apex | any tier-5 tech and 20 colonies, or a finished great work above Prima scale | the endgame crisis, by the galactic era |

Era is per empire; the **galactic era** is the highest over all empires and drives crisis eligibility. A gate is checked on the day one of its counters moves. Reaching an era pays unity (100, 250 and 500); Eras II and III also fire a flavour event. Factions, trade fleets, the Galactic Exchange and the great works do not wait for an era. Score weights scale by era (era bonus 0 / 50 / 150 / 400). FC4's AI operations take their rank from the era (rank 1, 2 or 3 in Dawn, Expansion and Consolidation, `07 D219`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Modifiers as the one pathway | Every effect is a modifier row folded into a dirty-keyed cache; factors at base 1, terms at base 0; refold in #9 and #27 | 2026-11-06 | `07 D36` |
| Skill modifiers | `pop.skill_gain`, `skill_decay`, `skill_output`; Education policy; Meritocracy; Guilds | 2026-11-02 | `07 D27` |
| Taxation | Four tax rates, commerce policy, the Levy edict, Fair Levies | 2026-11-02 | `07 D28` |
| Tree size and shape | About 400 techs as a climb to Kardashev Type III (replaced 76 techs over tiers 0–4) | 2026-11-21 | `07 D278 §15` call 1 |
| How research is chosen | An open tree with goals; research, reverse engineering and scavenging; use of unknown tech builds insight and allows skipping (replaced the Stellaris-style draw of three, `01 §9.1` before the rework and `07 D36`) | 2026-11-21 | `07 D278 §15` call 2 |
| Forks | No forks | 2026-11-21 | `07 D278 §15` call 3 |
| Deeds and diffusion | Deeds gate techs; diffusion, with free trade with stronger empires raising the catch-up rate | 2026-11-21 | `07 D278 §15` call 4 |
| Kardashev rating | Measured from energy captured | 2026-11-21 | `07 D278 §15` call 5 |
| Megastructures in the tree | Swarm part of the Type I gate, Sphere of Type II, speculative tech the path to Type III; a separate session scopes the great works (Prima, Maiora, Magna, Grandia Opera Astralia) | 2026-11-21 | `07 D278 §15` call 6 |
| Unknown tech | Use to 50%, dismantle for more | 2026-11-21 | `07 D278 §15` call 7 |
| The Dyson line | A basic Swarm known from the start; techs raise its enclosure; a full Sphere takes the star's whole output; a Dyson Aperture later; Type I is a full Swarm, Type II a closed Sphere; anchors and costs re-set to the pace | 2026-11-25 | `07 D278 §16` |
| The AI and the great works | The AI builds the great works as part of development, triggered by having the resources; a type needs its structure for every empire | 2026-11-23 | `07 D278 §15` call 8 |
| Track T's cost calls | Tier 3 at twice its first cost (base 2,400, tier 4 4,800, tier 5 10,000), replacing `07 D278 §6`'s starting base of 1,200 / 3,400 / 9,000; energy anchors 45 / 2,000 / 50,000 / 1,000,000 (**T5b, `07 D278 §16`:** tier 3 at 4,600, carrying Type I's timing, and the anchors 45 / 1,200 / 15,000 / 1,000,000, set from the Dyson line's yields); idle bank capped | 2026-11-23 | `07 D278 §15` |
| Institutions | Traditions replaced by twelve institution trees of 17 choices, every choice takeable in time, tiers unlocked by administrative capacity, dormant after a month under a breakpoint, named "Institutions" (replaces `01 §9.2`'s traditions) | 2026-11-23 | `07 D282 §13` calls 1–4 |
| The Dyson line's open points | Each ladder tech opens the Swarm's next section and "fully built" means every section; six sections; a tier-6 Aperture | 2026-11-25 | `07 D278 §16` calls 7–10, DESIGN change log |
| Knowledge target and the count gates | Strongest empire about 70% of the tree at year 300 (was 80%); the Swarm's and the Sphere's gate techs at 178 and 222 techs known, section costs unchanged; the AI's Collider floor at 5% | 2026-11-26; 2026-11-27 | `07 D293` |
| Research rework | Disciplines from the twelve categories; one pool divided between six free slots, more from administrative capacity; knowledge that spreads slowly and implementation for "Only techs that open a thing"; pairs and named paths | 2026-12-02 | `07 D314`, `docs/26 §9` |
| Ethics model | Stellaris's eight ethics (replaces `01 §9.3`'s Collectivist–Individualist axis with Authoritarian–Egalitarian in CV1) | 2026-11-16 | `07 D230` call 1 |
| Ascension paths | Psionic is the Singularity path; Synthetic after Automata contact; Biological with genemodding; new capstones; M19b leaves M19 (replaces `01 §9.8`'s three generic paths) | 2026-11-23 | `07 D283` calls 2–3 |
| Election intervals | 5 years for democracies, 10 for oligarchic councils (replaced 10 and 20) | 2026-11-18 | `07 D241` call 5 |
| Feudal civic | Autocracy and oligarchy only; no modifier rows; 25% of AI empires hold it | 2026-11-21 | `07 D219` |

## Not yet built or still open

- **Left from T2 to T4:** taking a captured building apart and the colony screen's unknown-tech mark, which wait for a recorded capture (`07 D284`); `unlocks.deposits`, left out of T5 for T4's field readout or the exotic chain; tech modifiers read from an index instead of rows (`07 D278 §13`).
- **The Type II pace.** Settled for now by `07 D321` (T2r) and its check run T2w; the table under Pacing holds the result. Sphere Closure stays at 222 techs known; a try at 232 was dropped.
- **Institutions, phases I2, I4 and I5** (`07 D282 §12`): the rest of I2 makes the 63 pending institutions live as their systems exist; I4 draws the grid, the capacity bar and the turn report's dormant lines; I5 re-tunes the breakpoints and the cost. Carried to I5 from the I1 merge: tiers opened at years 13 / 22 / 69 / 100 against §3's 15 / 40 / 90 / 160, and institutions were held far ahead of pace (all 74 then live by year 200, against 35–50 by year 300) (`00-status`, 2026-12-01).
- **The research rework, RR3 to RR6** (`07 D314`): knowledge that spreads and the Openness policy, leads on slots, pairs and named paths, the persona's licences, and the balance pass.
- **Type III.** The Star Lattice, its gate work, was built in O4a. No AI empire reached Type III by year 300 in the test runs of that build.
- **Ascension paths and their capstones**, after the Expanse (`07 D281`), the Automata and the genemodding phases. The Ascendant's own victory, the Threshold, is built (`07 D280`; [Megastructures](Design-Megastructures)).
- **Era IV** has no flavour event, and nothing for an empire opens at it except the endgame crisis.
- **Open with the owner:** how the eras of `01 §9.6` sit beside the tech tree's three Kardashev ages. As built, a finished Dyson Swarm, which is Type I's work, also gives Era IV (`07 D278 §15`; DESIGN's open questions).

## Discrepancies noted

None open on 2026-12-21.

## Sources

- 01 §9 Civilisational progression (§9.1 to §9.8)
- 01 §3 Empires and species (opening research row)
- 02 §5 Modifiers
- 05 M7, 05 T and the 1.0 milestones
- 07 decisions: `D27`, `D28`, `D36`, `D219`, `D230`, `D241`, `D277`, `D278`, `D282`, `D283`, `D284`, `D288`, `D286`, `D287`, `D293`, `D301`, `D308`, `D314`, `D321`, `D322`
- 26 Research rework
- `data/content/techs.json`, `institutions.json`, `government.json`, `policies.json`, `economy.json`, `megastructures.json` (counts, options and gates)
- Daily summary, 2026-12-01 (K-pace, I2a)
- 20 Tech hooks
- 17 Civilisations, discovery and terraforming (§0, §1)
- DESIGN.md (open questions, change log)
- 00-status.md (merge records for T1 to T5c, D282 I1+I3, M15b, M15c, H2c)

## Related pages

- [Overview](Overview)
- [Civilisations and species](Design-Civilisations-and-species)
- [Factions and characters](Design-Factions-and-characters)
- [Megastructures](Design-Megastructures)
- [Economy and resources](Design-Economy-and-resources)
- [Pops and society](Design-Pops-and-society)
- [Events and crises](Design-Events-and-crises)
- [AI and victory](Design-Ai-and-victory)
- [Starts and exploration](Design-Starts-and-exploration)
- [Roadmap and status](Design-Roadmap-and-status)


---

# Civilisations and species

**Status:** in progress, as of 2026-12-21. Built: species and traits (M14), the eight ethics, drift and 30 civics (M15a to M15c, 2026-11-29 and 11-30), Lore and Sandbox galaxies with six core peoples counting Humanity (SP1a, 2026-12-04, save 70; the other five named by the owner on 2026-12-21), the species creator (SP1b, 2026-12-05), the persona's people (SP1d, 2026-12-05, save 76), gene pools (GM1, 2026-12-09, save 82), lifespans and ruler cloning (GM-L, 2026-12-14, save 85), the codex and its threads (PR6a and PR6b, 2026-12-07 and 12-09), and eight empire origins (OR4 and OR5, 2026-12-21, saves 93 and 94). The core peoples' home sites and the places for their event chains (SP1c) are built, their texts not written. Not built: AI origins (OR6), GM2 to GM4, and planetary exploration (PX1).

This system is what a civilisation is made of: the species its pops belong to, the ethics they hold, the civics that shape its government, the layered backstory of the precursors who came before, and the discoveries that reveal it. An empire picks a people or makes one, and its ethics, authority and civics, in New Game. A Lore galaxy seats five core peoples and Humanity; a Sandbox seats generated ones. The persona's people may differ from its empire's. The backstory is told only through what players dig up. The five core peoples have their names; their histories, governments and bodies are the owner's to write.

## How it works

### Species (built)

A species is data (`01 §3`, `species.json`): a name list, a portrait, a ship set, a home world type and up to four traits from a trait list with point costs, on a budget of 2. Traits are modifiers on the cohorts of that species, so they reach the economy through the modifier pathway ([Progression](Design-Progression)).

Ten rows: four generic ones from M14 (`07 D99`), and six core peoples from SP1a. The owner named the five on 2026-12-21 (`docs/21 §11`), and each has four empire names, 20 first names and 16 family names. New Game shows a line or two on who a core people are.

| Species | Kind | Home world | Its own traits |
|---|---|---|---|
| Vaelan | generic | generated | Hardy |
| Orrin | generic | generated | Nimble, Keen-Eyed |
| Sesk | generic | generated | Hardy, Stalwart |
| Lumen | generic | generated | Keen-Eyed |
| Nimlow (`core_a`) | core | ocean | Intelligent |
| Kettock (`core_b`) | core | desert | Industrious |
| Brammond (`core_c`) | core | tundra | Hardy, Stalwart |
| Farrivane (`core_d`) | core | tropical | Prolific, Nimble |
| Athmere (`core_e`) | core | alpine | Long-lived |
| Humanity | core | continental; Sol in a Lore galaxy | Charismatic |

Of the 23 traits, twelve can be picked for a people. Ten more come only from genes (below), and one belongs to a crisis.

| Trait | Cost | Effect |
|---|---|---|
| Industrious | +2 | +4% job output |
| Intelligent | +2 | +5% to each research field |
| Prolific | +1 | +10% growth |
| Charismatic | +1 | +10% influence |
| Hardy | +1 | +5% hull |
| Stalwart | +1 | +5% armour |
| Keen-Eyed | +1 | +5% accuracy |
| Nimble | +1 | +5% evasion |
| Slow Learners | −1 | −15% skill gain |
| Quarrelsome | −1 | −3 stability |
| Long-lived | +2 | +30 years, −10% mortality |
| Fleeting | −1 | −20 years, +5% mortality |

**Gene-only traits:** Cryophile, Xerophile, Hydrophile, Extremophile, Robust, Efficient Metabolism, Gifted, Placid, Frail and Gluttonous.

The generic species' own traits are combat traits because economic defaults (Industrious, Prolific, Charismatic, Intelligent) grew seed 1's year-150 world from 127 to 144 colonies and pushed one AI plan over its CPU tripwire (`07 D99`). Leader and empire names come from each species' list; a leader who goes over to another empire (won over, defecting, crowned there, or with a realm that joins the persona's) keeps its people, and so its name and lifespan; a created people's name and adjective are typed, up to 28 characters (SP1b). FC2 added given and family names per species in `notables.json`, moddable (`07 D216`).

**Lifespan** (GM-L, merged 2026-12-14): a people lives 120 years at base, moved by its traits. A leader's or persona's own roll of 110 to 130 years moves by its people's difference from 120.

**AI peoples.** Each empire has a people of its own. The generator gives an AI people one to three traits on the budget; weighting them by the AI's personality is not built.

### The empire (built)

An empire has a name, an adjective, a flag (shape and 2 colours), a species, **ethics** (3 points over the ethic axes; a fanatic pole costs 2 points), an **authority** and **civics** (`01 §3`). New Game's "Start" is Sol, which it opens on with Humanity, or Standard, and its "Origin" is the empire's founding story (see Origins below). Authority, civics and policies are described on [Progression](Design-Progression).

### Ethics (built)

**The axes** (`01 §9.3`; M15a, merged 2026-11-29, `07 D301` call 6): Stellaris's eight ethics (`07 D230` call 1, two pairs renamed by `07 D318`) on four axes with two poles each: Authoritarian–Egalitarian, Militarist–Pacifist, Rationalist–Devout, Cosmopolitan–Nativist. M15a renamed Collectivist–Individualist to Authoritarian–Egalitarian; the pole indices did not change, so no save column moved. Each pop cohort holds an 8-vector of pole weights, each axis summing to 1. Cohort ethics feed `ethicsMatch` in happiness, so pops that disagree with the state are unhappier ([Pops and society](Design-Pops-and-society)).

**The old poles were mapped by meaning, rule by rule** (`07 D301` call 6): Authoritarian takes order (the stability demand), a new demand for an Autocratic or Oligarchic authority, state ownership of robots, and the patrol and stabilise missions. Egalitarian takes democracy, provision (Standard or Comfortable living), social ownership of robots and labour protection. Low tax and private ownership of robots left the ethic poles: they are material interests, carried by FC1's owners class ([Factions and characters](Design-Factions-and-characters)).

**Drift** (M15b, merged 2026-11-30; `07 D301` calls 1, 2 and 5). Drift runs once a month per empire on its staggered politics day, inside the loop that FC1 and FC4 already run over every cohort; it never runs daily. Per colony, each axis's target starts at 0.5 and adds the leans of the conditions that hold, clamped to 0–1. Each cohort's axis moves 0.01 toward the target, then 0.02 of the way toward the empire's ethic point on that axis; a promoted party's pole pulls 0.02 and a suppressed party's pole pushes as much. The conditions are content (`government.json` `politics.drift`):

| Condition | Pole and lean | Reading |
|---|---|---|
| war | Militarist +0.4 | at war within 1 year |
| peace | Pacifist +0.4 | no war for 10 years |
| aliens | Cosmopolitan +0.4 | other species ≥ 25% of the colony's pops, at a mean happiness ≥ 50 |
| raided | Nativist +0.4 | raided within the year, or invasion losses standing |
| research | Rationalist +0.3 | the colony's share of researchers' jobs over the empire's mean share |
| unstable | Devout +0.3, Authoritarian +0.2 | stability under 30 |
| exhaustion | Authoritarian +0.2 | a war's exhaustion ≥ 50 |
| gap | Authoritarian +0.2 | the rulers' mean happiness 25 over the workers' |
| democracy | Egalitarian +0.2 | a universal vote |
| comfort | Egalitarian +0.2 | a living standard consuming ≥ 1.2× (Comfortable) |
| open | Egalitarian +0.1 | no party suppressed |

**Government ethics change only by embrace** (call 2). An embrace costs `embrace × (1 − 0.5 × lean)`, where `lean` is the empire's pops' mean weight on the pole over a half, doubled; the terms show on the party's tooltip (`07 D301` M15b). Drift moves parties and happiness in the meantime. The AI reads drift only through parties and happiness.

### Civics (built)

M15c (merged 2026-11-30; `07 D301` call 3, which answered `07 D230` call 3):

- **30 civics** (8 before), each a modifier set on existing keys in `government.json` `civics`. None has a unique rule yet; the "at most one unique rule" stays open for content.
- **Gates:** `ethics` (the empire holds a point on one of the listed poles) and `forbid` (on none of them), beside the authority gate. Examples: Police State and Imperial Cult need Authoritarian; Open Society needs Egalitarian; Priestly Estate needs Devout; Parliamentary System needs Democratic; Technocracy needs Rationalist; Corporate Charter forbids Egalitarian. Lean Ministries, Compact Building and Artisan Halls are ungated.
- **Slots:** two, plus a third. M15c opened the third with the first finished tradition tree; since D282's institutions replaced traditions (I1, merged 2026-12-01) it opens at 8 institutions held, openers and finishers counted (`07 D282` I1; [Progression](Design-Progression)). FC4's seeded Feudal still takes the third slot from the start, and so does the origin The Long Truce (OR5).
- **`Command::SetCivic { slot, civic }`:** an empty slot fills free; a held civic is replaced at a reform's `reformInfluence` and cooldown; the civic must fit the authority and the ethic points, and an empire never holds one twice. A civic that stops fitting after an embrace or a reform is kept.
- **The AI** takes its pair at world generation from its personality's list in `ai.json`, else the first fitting civics in content order, and fills an open third slot on its plan.
- There is no nativist civic in the content; closed immigration plays its part in refusing foreigners (`07 D139`).

### Origins

Both the empire and the persona have origins since 2026-12-21 (`docs/34`), which replaces `07 D230` call 2, "persona origins, not planet origins".

- **The empire's** is one of eight in `exploration.json`: A Common Beginning (the standard start), The Harbour State, The Quiet Fleet, First to Hear, The Old Leases, The Long Truce, The Red Sun and The Cooling World. The simulation is built (OR4 and OR5). New Game's *Your Empire* card picks it (OR3); with *AI Origins* on, as New Game has it by default, each AI empire draws one of the three marked for the AI (OR6). See [Starts and exploration](Design-Starts-and-exploration).
- **The persona's** is a life path of four steps (OR1, save 92), made on the character creator's Past tab (OR3). It took the place of the twelve placeholder backgrounds of M15d in new games. See [Factions and characters](Design-Factions-and-characters).

### The peoples (SP1)

The owner's fifteen calls of 2026-11-23 (`07 D285`) are built, apart from the texts SP1c waits for. This replaces `docs/17`'s call 4 (humans plus seven) and widens call 5 (the persona's species). Call 6 stands: machine and hive species are NPC only, and the creator cannot make them. The five core peoples' names are the owner's, final since 2026-12-21; the worlds chosen with them are not used yet (`docs/21 §11`).

| Kind of people | Written by | Origin in the lore | Where it appears |
|---|---|---|---|
| Five core peoples | the owner | Concord member peoples, stranded on one world each by the Severance | every Lore galaxy; never a Sandbox |
| Humanity | the owner | arose alone, after the Severance | every Lore galaxy, at Sol; a Sandbox when the player plays it, or with Human Empire ticked, on a generated world |
| Created peoples | the player in the creator, or the game's generator | arose alone, always | the seats left, in both modes |
| Mod peoples | a mod | the mod declares it | as core peoples |

- **One people, one empire, one homeworld** at the start of a game. A default Lore game (the player and 8 AI empires) seats the six authored peoples and two or three created ones (`07 D285 §1`).
- **"People fixed, empire free"** (call 6): the player may play a core people and may not change its traits, climate, looks, ship set or homeworld; the empire's ethics, authority, civics, flag and persona stay free. A core people has an authored homeworld and history, traits from the ordinary list and budget (no signature trait), a lifespan, a portrait set and ship set reserved to it, name lists, a default government for the AI, and its own event chain. The home Concord sites with a codex thread for each of the five, and the event chains, have their places since SP1c and wait for the owner's texts; a home site stays buried, with no dig and no label, until its text is in the game, and then opens by itself, in saved games too; humanity has none (`07 D285 §2`).
- **The species creator** (call 5, "the full set"): free-text names, a generic portrait set (one of them humanoid), a generic ship set, a home world type that sets the climate, traits on the point budget, and a lifespan through traits (a base of 120 years moved by Long-lived and Fleeting; 80 in the design). There are four portraits and four ship sets; `species.json`'s `bodies` names the body plan each portrait number shows, all of them the human one until the peoples' own bodies are in. A created people is saved as a file the player can keep and share; a saved people marked to appear is used by the AI. The generator builds the AI's peoples from the same parts in one seeded draw (`07 D285 §3`).
- **Lore and Sandbox galaxies** (call 2), a choice at new game. A Lore galaxy seats all six authored peoples, so its lowest AI count is five when the player plays an authored people and six otherwise. A Sandbox seats none of the five, with a switch for the story: with it, the Concord's ruins and the Ascendancy victory stay and the heirs' thread ends with the line lost; without it, precursor ruins are generic content and the story victories are off (`07 D285 §4`).
- **The founders' heirs** (call 4) are drawn each game from the five stranded peoples, one hidden byte the codex fragments read through a people token (`07 D285 §5`). Built in SP1a, and the tokens in PR6b. The first codex entry the player finds that names them brings one event, a choice of 50 Unity or 150 Society research; AI empires get none, and no rule changes for that people (SP1e, `07 D328`; its text is a placeholder).
- **The persona's people** (call 10) defaults to its empire's; the player may pick any people in the galaxy, or create one for the persona alone. Such a people is **stateless**: it is seeded as a minority of 4 pops on the capitals of up to three host empires that accept foreigners, then lives as ordinary cohorts. The people's lifespan feeds the persona's mortality (M12b), its traits with `persona` rows apply to the persona (Intelligent: Research XP +10%), built in SP1d (`07 D285 §6`). The birthrights left new games with OR3's life path (`docs/34 §8`); sixteen persona traits took their place on 2026-12-22 (`docs/34 §10`).
- **Genemodding** (call 12): a core people can be gene-modded in play like any other; a clade of it still counts as that people for the lore (`07 D285 §7`; see genemodding below).

| Phase | Contents | State |
|---|---|---|
| SP1a Peoples and the two modes | the `species` registry, the `peoples` table, one people an empire, Lore and Sandbox seating, home world type and lifespan, an AI humanity at Sol, the story switch, the heirs' draw | merged 2026-12-04 (`34c25e3f`), save 70 |
| SP1b The creator | names, the pickers, lifespan traits, saved people files, the generator | merged 2026-12-05 (`e28d7a27`) |
| SP1c Core extras and the story | home Concord sites, the event-chain hook | built; the five site texts and the event chains are the owner's to write |
| SP1d The persona's people | the persona's people and picker, `persona` trait rows, lifespan into M12b, the stateless people, birthrights | merged 2026-12-05 (`e0acfa8c`), save 76 |
| SP1e A human AI empire, the heirs' event | the Sandbox's Human Empire check box; the event that names the founders' heirs | built; the words and the two amounts are placeholders for the owner |

The content asks for twelve portrait sets (six reserved, about six generic), which `07 D285 §14` names as the largest art ask so far.

**Habitability per species** is a function of the planet's measures against the people's preference (TF1, `docs/17 §3.6`; [Colonies and surfaces](Design-Colonies-and-surfaces)). A climate gene moves it.

**Genemodding** (`07 D286`, 2026-11-23). GM1 built a gene pool per people in an empire: genes are inserted or bred out on the Research screen's Genetics tab, and their share of the people grows with births, funding and Genetics Labs. GM-L built longer lives for leaders and cloning for rulers. Instability and the stance policy (GM2), the persona's genome (GM3) and the Biological path with the Worldseed (GM4) are not built. The rules are on [Pops and society](Design-Pops-and-society#genemodding).

### Precursors and the layered backstory

**Built** (M11, `07 D85`, `D86`):

- **Six precursor sites** placed at galaxy generation; each is a project of 180 days whose event gives a **clue**. Every opened deep cache also gives a clue (S1's caches, [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)).
- **The sixth clue** reveals the precursor home system and fires `precursor_home`; the home is the lowest system id among the six sites, and it is surveyed in full. The event's one choice, Study the Records, gives 200 unity, +10% physics research for good and 50 points toward Guardian Intelligences. The relic and the unique system modifier of the first design were not built.
- The deep-space **Automata** guard caches; the **Precursor** hull lineage comes from salvage; ruined Maiora and Magna works sit in deep space and sometimes in normal space ([Megastructures](Design-Megastructures)).
- Four techs are gated on clues: Precursor Ciphers (1 clue), Precursor Studies (3), Precursor Inheritance and Galactic Denial (6 each) (`techs.json`; `07 D278 §5` had about twelve).

**The layers** (LR1 in `docs/17 §3.4`; the names are now those of `docs/21`):

| Layer | What it is |
|---|---|
| The Elders | an ancient, long-extinct civilisation; made the Magna ruins, the deep-space anomalies and the oldest relics |
| The Concord | a recent galactic polity that built the original Gateway network and the beacon corridors; fell in the Severance, whose cause stays ambiguous until late; its relics are the colony items and blueprints; its automata are the deep-space Automata faction |
| The Successors | the present empires and pirates, the Concord's scattered heirs |
| A dormant power | the Recusants, a Concord remnant sealed in its own systems, which wake as one of M20's crises (built, `07 D280`) |

The owner's calls (`07 D230` calls 9–11): the fallen precursors are an offshoot of the storyline precursor (the dormant power is a Concord offshoot); lore is delivered as a **codex of fragments**; **the owner writes the lore**, and the spec session keeps only placeholders and hooks. Track PR built it: a site registry and a codex (PR6a, 2026-12-07) and 48 fragments in three threads, one for each precursor power, found at 13 kinds of site (PR6b, 2026-12-09). The texts are kept drafts. The rules are on [Precursors and the Expanse](Design-Precursors-and-the-expanse).

FC4 built the hooks for the owner's 20–30 authored characters: a condition list (an empire of the character's species reaching an era, a dug precursor site, a crisis) read when the roster fills a vacancy, and codex fragments revealed through Converse. No characters ship until she writes them (`07 D219` call 6).

### Discovery

**Built** (M3, M6, M8c, M11, F1; summarised in `docs/17 §1`):

| Mechanic | Rule |
|---|---|
| Survey | per body; an anomaly roll of p 0.18 (× 1.5 in a system with a research-related modifier) |
| Anomalies | level 1–10, weighted toward low early; a research project of `20 × level / (1 + 0.1 × skill)` days ending in a weighted event from the anomaly's pool; no failure outcome (`01 §4.2`) |
| Archaeology | sites at about 1 per 25 systems, of eight kinds of dig and four of ruin (EV2); 3 chapters at difficulty 4 as built, each `30 × difficulty / (1 + 0.15 × skill)` days then `d10 + skill ≥ difficulty` ([Events and crises](Design-Events-and-crises)) |
| Deep space | caches, stashes and rich fields, found by sensors along routes or by a deep survey; odds rising with depth (`07 D45`) |
| Hex features | ruins, alien life, crash sites, monoliths, hazards, ore veins found by expeditions (M6) |
| Flight-view signals | `signal` sites placed per (seed, cell) that carry the hyperspace incident events when flown to ([Flight view](Design-Flight-view)) |

**Lost technology** (`07 D230` call 7: "a visible tree plus lost technology that has to be discovered manually") is realised by the tech rework: 14 techs are found rather than researched, and reverse engineering, scavenging and the use of unknown items build insight toward any tech (`07 D278 §5`; [Progression](Design-Progression)). **Risky tech** is approved (call 8): `docs/17 §3.3` proposed a handful of lost techs with risks such as an AI-uprising risk feeding M20's crises. The tech rework's events table names "an AI-rights chain after Sapient AI; a containment failure; a precursor signal answered" among about a dozen `on_tech` events (`07 D278 §7`).

**Discovery sites** (DX1; `07 D230` calls 12–14). Track PR's site registry covers the sites that carry the codex. The rest of DX1 is designed and not built:

- Sites will be a moddable data registry **placed at galaxy generation** in hyperspace, deep space and systems, revealed by sensors and survey.
- Proposed kinds (`docs/17 §3.5`): derelict ships (salvage hulls or blueprints), research stations (lost tech, with a guard chance), cryosleeper vaults (pops plus a crew boost), beacon wrecks (lore and corridor charts), comm relays (reveal regions), automata factories (guarded; Automata hulls).
- Each site will have a condition (intact, damaged, looted), danger set by depth, and a **layered payout: reveal, then dig, then deep dig**.
- **Planet conditions with ratings**, from survey: deposits sparse, moderate, abundant, rich, ultrarich; ruins scattered, widespread, extensive, vast. The ratings would feed district output and planetary exploration.
- Anomalies stay: EV1 to EV3 rewrote their pools into 38 events.

**Planetary exploration** (PX1, designed; calls 18–20): teams led by a leader, a companion or the persona in person will crawl hidden hexes on timers, finding rated resource nodes that boost districts, relics usable as items or planet bonuses, treasure caches and dangers that hook into ground combat ([Colonies and surfaces](Design-Colonies-and-surfaces), [Ground combat](Design-Ground-combat)).

### The 1.0 milestones of `docs/17`

| # | Milestone | Contents | State |
|---|---|---|---|
| CV1 | Ethics, civics and origins | built as M15a–M15d, 2026-11-29 to 2026-12-01 (`07 D301`) | built |
| SP1 | Species | replaced by `07 D285`'s SP1a–SP1d (the peoples, the creator, the story extras, the persona's people); the habitability function moved to TF1 | built; SP1c's texts not written |
| TT1 | Tech tree to 1.0 | replaced by track T's rework (`07 D278`, T1–T5) | built, 2026-11-23 to 11-27 |
| LR1 | Lore and precursors | the eras, the codex, fragment chains, the dormant remnant hook into M20 | built by tracks PR and M (`07 D280`); the lore is the owner's to finish |
| DX1 | Discovery sites | the site registry, layered digs, planet condition ratings, anomalies re-pooled | in part: the site registry (PR6a) and the anomalies (EV) |
| TF1 | Terraforming | the parameter model, projects with physical inputs, side effects, new Prima works | TF1a to TF1c2 built by 2026-12-14; TF1d not |
| PX1 | Planetary exploration | expedition teams, hex crawl, resource nodes, relics as items, surface dangers | not built |

FC1 shipped on the four built axes with the rename left as "a content and string change on top" (`07 D214`); track M found the rename was not only strings, which led to call 6's mapping by meaning (`07 D301`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| The persona's people | The persona belongs to a stateless people of its own, living as pops on up to three other empires' capitals; lifespan and trait XP from its people; birthrights; a child takes its people | 2026-12-05 | `07 D285 §6`, SP1d |
| MVP species and traits | Four species with combat traits; ten traits on a 2-point budget; economic traits are the creator's | 2026-11-14 | `07 D99` |
| Precursor chain as built | Clues from the six precursor sites and every opened deep cache; the home is the lowest-id site's system (the alternative, clues from anomaly outcomes, was not taken) | 2026-11-14 | `07 D85` |
| Ethics | Stellaris's eight ethics (replaces the four-axis set of `01 §9.3` and the `docs/17` proposal) | 2026-11-16 | `07 D230` call 1 |
| Origins | Persona origins, not planet origins (replaced 2026-12-21: both have them, `docs/34`) | 2026-11-16 | `07 D230` call 2 |
| Civic count | Not answered; about 30 stands (answered by `07 D301` call 3) | 2026-11-16 | `07 D230` call 3 |
| Baseline species | Humans plus seven core species, expandable by mods (replaced by `07 D285`) | 2026-11-16 | `07 D230` call 4 |
| The persona's species | Yes: lifespan, core traits, traits picked at creation | 2026-11-16 | `07 D230` call 5 |
| Machine and hive species | NPC only | 2026-11-16 | `07 D230` call 6 |
| Research shape | A visible tree plus lost technology discovered manually (realised by `07 D278`) | 2026-11-16 | `07 D230` call 7 |
| Risky tech | Yes | 2026-11-16 | `07 D230` call 8 |
| Precursor eras | The fallen precursors are an offshoot of the storyline precursor | 2026-11-16 | `07 D230` call 9 |
| Lore | A codex of fragments; the owner writes it | 2026-11-16 | `07 D230` calls 10–11 |
| Discovery | Sites placed at generation; reveal, dig, deep dig; rated planet conditions | 2026-11-16 | `07 D230` calls 12–14 |
| Planetary exploration | By teams or by the persona; relics as items or planet bonuses; rated nodes that boost districts | 2026-11-16 | `07 D230` calls 18–20 |
| Authored characters | Hooks now, the owner's characters later | 2026-11-21 | `07 D219` call 6 |
| Genemodding | To be scoped for persona and species, tied to the Biological path | 2026-11-23 | `07 D283` call 2 |
| The peoples | Five core peoples plus humanity, authored and fixed; a species creator with the full set; Lore and Sandbox galaxies; created peoples arose alone; the heirs drawn each game from the five; the persona of any people, even a stateless one; mods declare their peoples' origin | 2026-11-23 | `07 D285` |
| The peoples' bodies | All five on the human skeleton and mesh, shapes as on the grey sheet; Brammond, Farrivane and Athmere with four digits a hand | 2026-12-24 | `07 D333`, `07 D335` |
| A made-up people's body | Mixed from the five peoples and ours on a page of New Game, at most 60% from any one; hands whole, with a chosen number of fingers; the save keeps it since 2026-12-25 (an older build loses it when it saves the game again) | 2026-12-24 | `07 D336` |
| The peoples' colours | Each of the five in all three of its proposals, drawn from the person's own seed; no colour stands for rank, empire or character | 2026-12-24 | `07 D337` |
| The peoples' head pieces and skins | Hood, crown, ears, folds, ridge and mane as in their drafts; all five get skin with patterns, pores and marks like the Nimlow's. All of it is in the peoples' files (`06 §8`), and nothing draws it yet; the owner has approved all five skins, and the Kettock's cracked patches in different sizes over the body (2026-12-24) | 2026-12-24 | `07 D340` |
| The peoples' other head pieces and marks | Approved ("Build it"); the Nimlow's three new hoods are drawn, approved ("Yes, all three", 00:22 ET, 2026-12-25) and in its files. Seven more are drawn and approved ("Yes, all seven", 01:20 ET, 2026-12-25) and in their peoples' files, each after its shape tests: the Farrivane's swept-back, short and tall crowns, the Kettock's bristle ridge and ear tufts, the Athmere's short and ringed folds. The ear tufts' hairs start inside the ear since later that morning: before, half of them ended bluntly on its front, by up to 1.6 mm. The Brammond's cropped, braided and beaded manes are approved too ("Yes, all three", 12:42 ET, 2026-12-25) and in its files. Nothing draws any of them in the game yet, the marks' switches included. How all fifteen marks look switched off is approved too ("Yes, build them", 19:05 ET, 2026-12-25), and they are in the files (`06 §8`); with every mark on nothing changes. Their names for the player are settled ("Yes, keep them", 23:09 ET, 2026-12-25). A character the game makes up will wear the approved piece 2 times in 5 and the others for the rest, 1 Athmere in 10 goes without folds, and each mark shows on 4 in 5; it comes from the character alone and means nothing (the spec session's call, 2026-12-25; built, on screen once the game draws these heads). One piece on the head: the Nimlow's hood with a plain, scalloped, notched or ringed edge; the Farrivane's crown full, swept back, short or in one tall row; the Kettock's head bare, with a short bristle ridge or with ear tufts, and its ears always; the Athmere's folds long, short, ringed or none (the slits it breathes through always stay); the Brammond's mane loose, cropped, braided or beaded, and its ridge always. Marks, each on or off: tide lines, spots, a pale throat; bars, eye rings, a bright throat; dust bands, an eye stripe, cracked patches; stained slit edges, a brow line, pale freckles; frosted tips, a pale ridge, scars across the ridge. A mixed person wears at most one piece, from any people, and marks fade with that people's share | 2026-12-24 | the owner, 22:29 ET, on track SP's table |
| Head pieces on mixed bodies | The Nimlow's hood and the Athmere's folds broke into steps on mixed bodies: the hood's rim tore and stood off the brow, the folds cracked at the back of the head. Mended, and held by a test (`06 §8`); on their own people nothing moved. The Farrivane's tall crown had one feather whose root stood 0.6 mm out of the skin at 60% human; it starts at least 2.9 mm deep now. The Brammond's four manes had bent tips and folded braid ends; they are mended too, and beads that sat beside their locks moved onto them, by up to 5.1 mm. **Known and left as they are,** in the grey shapes: at 60% human the detailed folds ripple faintly beside the ribs, the top three throat ribs shrink to stubs, and the human ear shows through the simple folds. | 2026-12-25 | the spec session, on before-and-after sheets |
| Genemodding scoped | A gene pool per species in an empire, the persona's genome, the Biological path with the Worldseed | 2026-11-23 | `07 D286` |
| Institutions replace traditions | Policy trees gated by administrative capacity; the third civic slot opens at 8 institutions held (I1) | 2026-11-23 (I1 built 2026-12-01) | `07 D282` |
| M15 calls | Authoritarian–Egalitarian driven by lived conditions; government ethics change only by reform (embrace); about 30 civics; about 12 persona origins; drift monthly, never daily | 2026-11-29 | `07 D301` calls 1–5 |
| Pole mapping | The old poles map onto Authoritarian–Egalitarian by meaning; low tax and private robots move to the owners class | 2026-11-29 | `07 D301` call 6 |

## Not yet built or still open

- **The peoples** (`07 D285`): the texts of SP1c's home Concord sites and event chains. The `§14` calls went to the owner as questions 1–6 of 2026-12-04, and she took all the recommendations that evening: the heirs are story plus one event, and an AI humanity is off by default in a Sandbox with a check box (both built in SP1e, `07 D328`); the humanoid look is in both modes; portraits come from the 3D creator, with the drawn bust until then (human characters have theirs since 2026-12-24). The portrait and ship set picked in the creator are saved, but no picture follows from them yet. The bodies are picked (`07 D333`) and their grey shapes approved, three of the five with four digits a hand (`07 D335`, 2026-12-24); their colours are picked, three for each people (`07 D337`), and their skins' patterns and pores are being made. A people the player makes can mix its body from them on New Game's page (`07 D336`); the people file keeps the mix, a save does not yet, and in play no picture shows it. **What a player sees today** (read in the code, 2026-12-24): the five peoples' bodies show only on New Game's *Body* page, where they are mixed. Generated faces in play are for humans only; every other people keeps the drawn bust, and their portraits come later. Hers to write: the five peoples' histories and governments, six event chains, five home-site threads, the stateless people's story, the mode names.
- **Extreme faces on the Athmere's head:** with many of the head, jaw, chin and mouth sliders at their ends at once the narrow head folds at the mouth, chin and throat, and a small spike of skin stands out below the ear; jowls alone at their lowest crumple the throat. A player can't reach it yet, because a face is drawn from a look only for humans (`person::leader`). The branch that opens the creator to the peoples mends it or gives it a row in Known faults. The throat slits had their own fault, mended on 2026-12-26: pieces of the two top ones came out at the chin on most starting faces, so those two are a little shorter and all front ends lie deeper under the skin.
- **Civics:** none of the 30 has a unique rule yet (`07 D301` M15c).
- **Origins:** the names and prose are drafts for the owner to rewrite.
- **Lore:** the owner's final texts for the codex.
- **DX1:** salvage sites with a condition, layered digs beyond archaeology, and planet condition ratings. **PX1:** all of it.
- **Genemodding:** GM2 to GM4 (`07 D286`); see [Pops and society](Design-Pops-and-society#genemodding).
- **Synthetic and Biological ascension paths** (`07 D283`).

## Discrepancies noted

- **Whether the three-era backstory is adopted.** `docs/17 §3.4` call 9 offered "A (recommended): three eras (Elders, Concord, Successors) plus one dormant remnant power", B one precursor empire, C two eras with no dormant power. The owner's recorded answer (`docs/17 §0` row 9 and `07 D230`) is "The fallen precursors are an offshoot of the storyline precursor (the dormant power is a Concord offshoot)". The answer confirms a dormant power descended from the Concord but does not say whether the Elders layer stands.

## Sources

- 01 §3 Empires and species, 01 §4.2 Interstellar exploration, 01 §9 Civilisational progression (§9.3)
- 17 Civilisations, discovery and terraforming: §0 the owner's calls, §3 proposals
- 19 Factions and characters (§1, §3.2)
- 20 Tech hooks
- 07 decisions: `D45`, `D85`, `D86`, `D97`, `D99`, `D139`, `D214`, `D216`, `D219`, `D230`, `D278`, `D282`, `D283`, `D285`, `D286`, `D301`
- 34 Origins
- `data/content/species.json`, `genes.json`, `exploration.json` (`origins`), `narrative.json` (`codex`, `precursor`)
- DESIGN.md (Peoples row, open questions, change log), 00 status (M15a–M15d, D282 I1)

## Related pages

- [Overview](Overview)
- [Progression](Design-Progression)
- [Factions and characters](Design-Factions-and-characters)
- [Starts and exploration](Design-Starts-and-exploration)
- [Precursors and the Expanse](Design-Precursors-and-the-expanse)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Pops and society](Design-Pops-and-society)
- [Megastructures](Design-Megastructures)
- [Events and crises](Design-Events-and-crises)
- [Ground combat](Design-Ground-combat)
- [Flight view](Design-Flight-view)
- [Modding and data](Design-Modding-and-data)


---

# Factions and characters

**Status:** built, as of 2026-12-21. The persona's character and personal fleet (M12a, 2026-11-15), service, people and legacy (M12b, 2026-11-16), the four faction slices FC1 to FC4 (2026-11-19 to 11-22), the Employee modes (M16, 2026-11-21), the persona as force multiplier (M12c phase 2, 2026-11-28, with CW5c's weapon skills and talents, 2026-12-08), the twelve placeholder backgrounds (M15d, 2026-12-01), the persona's people (SP1d, 2026-12-05), longer lives and ruler cloning (GM-L, 2026-12-14), the 3D character creator (CC1 to CC4, 2026-12-08 to 12-15), the life path with its screens (OR1 and OR3, 2026-12-21, save 92), and the three persona gaps (survey charts; fuel, repairs and readiness at foreign ports; an Assign key for hired officers; save 97) are merged. Its 32 story events (OR2, 2026-12-22) are built on `track-ev-story` and wait for their gate. The ethics rename, drift and civics (M15a to M15c) are on [Civilisations and species](Design-Civilisations-and-species).

The player is a **persona**: one character with a personal fleet who can trade, fight for hire, serve an AI empire, or rule an empire as deeply as she chooses, delegating as it grows. Around her, every empire has **political parties** built from what its pops believe and how they earn their living, and **named notables** (rulers, heirs, councillors, admirals, governors, magnates) who lead those parties, scheme, marry and rebel. The persona's personal acts (a quest done, a campaign funded, a marriage, an assassination) move macro politics, and party politics in turn decide who holds posts, who goes to war and who secedes.

## How it works

### The persona: frameworks and kits

One persona entity, three frameworks, seven starting kits (`01 §19`, `07 D31`, `D44`, `D218`). Modes are kits and UI emphasis, not separate rule sets. While the persona leads a free company with no colony, the rail hides Empire, Research, Diplomacy and Leaders (`07 D133`).

| Framework | Kits | The persona is | Commands allowed |
|---|---|---|---|
| Empire | Empire | the ruler of empire 0 | everything |
| Independent | Trader, Mercenary, Settler; pirate as a path | a captain under a one-row free company with no colonies and a personal purse | own fleets and holdings, market trades, contracts |
| Employee | Commander, Leader, Scientist | a post in an AI-run empire 0 (`AI_RUN`) | the post's own fleet, colony or ship, and `Captain` acts; empire-wide orders are refused with `NotYourPost` |

**Start.** Persona games pre-run the galaxy AI-only for 10 years of a 300-year game, stretched with the game's length (15 years at Normal's 450; deterministic, behind a progress bar), so the home empire has FTL and neighbours; Empire mode starts at year 0.

| Kit | Starting state |
|---|---|
| Trader | 2,000 plain credits and one Freighter (civilian hull, 120 alloys, cargo 150) |
| Mercenary | 1,000 credits and 2 corvettes |
| Settler | 1,000 credits, one colony ship with its cargo, one corvette (`07 D44`), and survey charts of the three nearest unclaimed systems with a world to settle (2026-12-21) |
| Commander | Ensign in an AI-run empire 0, with 2 corvettes (`persona.json` `kits`) |
| Leader | governor of one colony of an AI-run empire 0 |
| Scientist | captain of a new science ship at the capital (`07 D218`, the owner's call 1) |

**Transitions** happen only through play (`07 D218` call 4): Independent → Empire by founding a colony (the free company becomes an empire with a ledger and the Empire-mode screens open); Employee → Empire at High Command or Ruler (the AI ruler is dismissed and `AI_RUN` clears); Empire → Employee through the removal setting or by abdication (`Captain::Abdicate`).

### Trading, contracts and reputation (M12a)

- **Trading:** buy at `price × 1.05`, sell at `price × 0.95 × (1 − tariff)`, the external terms of `01 §7.7`; the market's empire keeps the tariff. Buys are capped at 0.2 × stock per 30 days. The Captain's Trade card has a row a good with the ports under it, trades a lot, ten lots or as much as fits, and says before a click what a cargo costs a tonne, where it moves the price and for how long, and how much may still be bought this month. An empire's ports in a system share one price for a captain, and a cargo moves it: buying a fiftieth of what they hold doubles it, selling as much halves it, and half of that is gone in two weeks. What a taken delivery asks for moves nothing. Ports that hold 90 days of what they use ask and pay twice the usual price at most, and up to four times with less in store (`07 D341`); the captain's own buying can still push it above that. The ports' own prices, which the empires trade at, answer only through the market rules, within 10 days. Delivery contracts pay `0.3 × price × amount` on top of the sale; goods bought at the contract's own market while it runs don't count.
- **Contracts** are generated on the issuer's planning day, at most 6 open per empire:

| Contract | Pays |
|---|---|
| Bounty (a pirate fleet in sensor cover) | 300 + its power |
| Escort (a spoke with piracy > 0.3) | 200 + 2 per day of the course + one raider's power (about 165) |
| Delivery (a market short within 180 days; 60 days of its demand) | the bonus above |

Each stays open 180 days. Taking one needs reputation ≥ 0 with the issuer. Completion is detected from events the sim already emits; deadlines sit on the timer heap. A contract taken and left to expire costs −5 reputation. The Contracts card shows the ones taken first, then quests, war work, escorts, bounties, and the deliveries by their pay (`view::explore::board`). Survey contracts were cut (`07 D133`).
- **The escort** (`sim::convoy`, 43, 2026-12-23): the issuer's freighter waits in port, sails with the captain, is attacked once between 25% and 75% of the way by raiders of at most 60% of the captain's power, and the pay comes when it docks. It needs an armed fleet. An empire posts one only for a course of one tank (36 days). The fleet fills its tank before it leaves, for what its money buys, at a price the key names; while it escorts, it stays in a fight to half its hull on any stance, and the stance's hover says so. Lost, or not docked 180 days after it was taken, it fails.
- **War work** (`sim::warwork`, 44, 2026-12-23): an empire at war also offers a Blockade (600), a Raid (up to 750, by the tonne, and the goods) and a Defend (450, and 450 more after a fight there) to an armed captain with a reputation of 0 or more. Its enemies fight the captain on sight and close their ports until the contract ends. The captain works for one side at a time and has one war contract at a time. After a win, or a Raid that paid, its employer pauses for 360 days. A Raid can be ended early from outside the system. An enemy that sees a hold or a raid sends its idle fleets within 30 days once they have 80% of the strength there, and peace pays the share done. Rules: `01 §19`.
- **Easier contracts** (`sim::easier`, 2026-12-23): a new captain with armed ships has one easier escort and one easier bounty at a time, beside the six, until 25 renown above what the life path gave. With no weak pirates in sight, a lone raider is placed for the bounty. It can't jump away once the captain has beaten it. An ordinary bounty's pirates can't either, if the captain's fleet is at least as strong as they are when they flee. Numbers and limits: `01 §19`.
- **Reputation** per empire runs −100..100, drifting 1 per 30 days toward 0: +5 per contract (+20 for war work), +1 a month in a post, −5 for war work against it and −20 for a Raid's first goods, −8 for a demand and −4 for a threat to a fleet in real space, −15 for smuggling caught, −20 for a betrayal, −30 for an operation exposed. At ≤ −30 the persona is an **outlaw** there (patrols engage, no docking); at ≥ 30 **trusted** (shipyard access, gear, commissions, −5% prices); at ≥ 60 **favoured** (holdings in their space).
- **Fuel, repairs and readiness at foreign ports** (the owner, 2026-12-21; `01 §19`): a port that trades with the persona sells its own fleet a full tank at the port's fuel price and spread, and repairs by the day for the alloys they take plus 50% labour. It also keeps the fleet's guns ready by the day, for 0.4 of the armed ships' monthly upkeep a point; without that an idle free captain's guns are useless within a year. `Query::Port` gives the three bills with their terms. AI empires don't use it.
- **Holdings** are persona-owned starbase rows; built: 90 days to build, a 500-unit Warehouse, a Trade Post without tariff, raids on undefended holdings. Leasing, the other modules and the tier-3 upgrade are not built (`07 D133`).

### The personal fleet (M12a, `01 §19.1`, `07 D44`)

- **The persona always has a personal fleet,** in every framework; in Empire mode it is the ruler's own fleet, formed by the two starting corvettes. Its size is capped at `4 + renown / 50` ships.
- **Per-ship fitting**, for its ships only: weapon groups, hull mods, one officer per ship (assigned by its captain in every framework; an employee may post only its own officers to its own ships), d-mods (lasting damage on salvaged or badly repaired hulls), and s-mods (hull mods built in by a story point at no slot cost). Navies use designs, so per-ship state stays bounded.
- **Templates:** a fitted ship can be saved as a template, which becomes an empire design without its officer, d-mods and s-mods.
- **Attention:** `5 + Governance rank + institution trees opened (at most 3)` colonies (`07 D282`). Each ungoverned colony beyond attention costs −2 stability on every ungoverned colony and +2 administrative capacity used. A colony under a governor does not count. The player is never forced to delegate.
- **Physical presence:** at a colony without a governor, changing its designation, starting a megastructure or terraforming, founding its starbase or upgrading it past size 4, and resolving its situations need the personal fleet in the system. A governed colony's governor does these remotely.
- **Colonisation needs a world:** a persona's empire with no colony cannot order colony ships or found starbases. The first world comes from the Settler kit, from conquest, or with a fief or a throne.

### The character (M12a, `01 §19.2`, `07 D47`)

Skills reach three **scopes**: personal (the persona and its flagship), squad (the personal fleet) and empire (whatever the persona runs or holds a post in). Every effect is a modifier row with its tooltip.

**Progression is a hybrid.** Each skill grows by use, with ranks 1, 2 and 3 at 100, 400 and 1,200 XP of its own activity. The persona also gains levels 1–20 from all XP together, level n at `150 × n²` total. Each level gives one skill point (buys the next rank of any skill) and one story point. Rank 3 is **elite** and also costs a story point.

| Aptitude | Skill | Grows by | Rank effects (1 / 2 / 3; elite adds the last clause) |
|---|---|---|---|
| Command | Tactics | a battle the personal fleet fights, 20 XP | squad damage +0.5 / 1 / 2.5%; elite: a weapon status the fleet lands has a 30% chance of one more stack |
| Command | Logistics | a day the personal fleet sails in hyperspace, 0.25 XP | hyperspace fuel burn −10 / 20 / 30% |
| Command | Coordination | a battle with ≥ 3 ships, 20 XP | empire fleet capacity +2 / 4 / 6 |
| Command | Inspiration | a victory, 25 XP | empire army strength +5 / 10 / 15%; elite: companions' loyalty never falls below 30 |
| Piloting | Gunnery | a victory, 25 XP | squad damage +0.5 / 1 / 1.5%; elite: +0.03 on the damage multiplier against the layer a weapon type is strong on (`docs/24 §5.5`) |
| Piloting | Helm | a day the personal fleet fights, 1 XP, at most 20 a battle | squad evasion +0.5 / 1 / 3%, speed +1 / 2 / 6% |
| Piloting | Damage Control | a refit of a personal ship, 30 XP | the personal fleet's repair +25 / 50 / 75% |
| Piloting | Boarding | a stash or lost cargo the personal fleet claims, 20 XP; 40 where it finds a ship | capture +5 / 10 / 15%, which nothing reads yet; the game says so beside the number |
| Administration | Governance | 3 XP a month for each ungoverned colony; 30 for any assignment met | attention +1 / 2 / 3 (§19.1); at a governor post's colony, stability +2 / 4 / 6 |
| Administration | Industry | a construction completed, 15 XP; ships, armies, refits and implementations left out | empire build speed +5 / 10 / 15% |
| Administration | Bureaucracy | an edict issued, 30 XP | administrative capacity +10 / 20 / 30; civil upkeep per pop −5 / 10 / 15% |
| Administration | Planning | a colony, habitat or starbase founded, 100 XP; one founding counts once | pop growth +5 / 10 / 15%; the pops a colony ship takes −5 / 10 / 15% |
| Trade & Intrigue | Haggling | the value the persona trades (1 XP per 20 plain credits, at most 15 a trade) | the buy and sell spread −1 / 2 / 3 points; tariffs paid −10 / 20 / 30%; elite: buy caps raised from 0.2 to 0.3 × stock |
| Trade & Intrigue | Rhetoric | a contract completed, 50 XP | AI opinion of the persona +2 / 4 / 5; personal relation gains +10 / 20 / 30% |
| Trade & Intrigue | Smuggling | trades with the transponder off where outlaw or banned, as Haggling | sensor profile −1 / 2 / 3 cells; the chance of being caught falls with rank |
| Trade & Intrigue | Espionage | operations, 50 XP, half if exposed | ranks open the operations and show plots earlier (`07 D219`); intel radius +2 / 4 / 6 cells, which nothing reads yet |
| Exploration | Navigation | a day the personal fleet sails past charted space: 1 XP in the fringe, 2 in the deep, 3 in the abyss | hyperspace incidents −10 / 20 / 30%, for the fleet the persona is aboard; deep attrition −20 / 40 / 60%, which nothing reads yet |
| Exploration | Survey | a body the personal fleet surveys, 3 XP; a deep survey, 20 | the personal fleet's sensor radius +1 / 2 / 3 cells |
| Exploration | Salvage | a cache resolved, 40 XP; a stash or lost cargo claimed, 20 | loot +25 / 50 / 75%: alloys brought out of wreckage by the fleet it sails with |
| Exploration | Research | a cache resolved, 40 XP | empire research +3 / 6 / 9% in each field |

Ranks also come from points, from the life path's practice and from a people's traits. Track C scopes the skills that nothing reads (the owner, 2026-12-21).

**What the persona does and what its empire does.** The fleet's skills count what the personal fleet does with the persona aboard. Industry, Bureaucracy and Planning count what the empire does while the persona rules it, or its free company does. In an employer's empire they grow by nothing, except Industry by the constructions in a colony whose governor the persona is. XP is counted when the thing happens (a voyage's days at its next event or its end), so real time and turns give the same. The amounts follow a rule fixed before they were counted in real games (`07 D347`).

The effects and the XP above are what content and code hold; `01 §19.2` lists the effects that were designed and are not built. Damage, evasion and speed are M12c's retuned values (see the force-multiplier subsection below).

**Story points** come one per level and one per 5 caches resolved. Built uses: make a skill elite; recruit a companion, or deal with a notable, above the persona's renown; build in an s-mod; +20 stability on one colony for a year; halve a construction's remaining time. Designed and not built: surviving a death roll, recovering a lost ship, evading an encounter, an event option's best outcome, an AI deal at score ≥ −20.

**Gear**, twelve items in three slots (`persona.json` `gear`): Implant (neural link +1 officer slot; combat cortex squad damage +1%; reflex booster squad evasion +1%; longevity graft +15 years), Kit (survey rig +1 detection radius; trader's ledger spread −1 point; boarding kit capture +5%; salvage tools loot +25%), Regalia (signet renown gain +25%; commission seal contract pay +20%; crown of office stability +3 where the persona rules; merchant charter tariff −10%). They cost 400 to 1,500 plain credits where the persona is trusted. Nothing reads capture yet, so the boarding kit does nothing.

### The persona as force multiplier (M12c, `07 D295`)

Track M's probe found that the persona's combat skills had acted on empire-wide `ship.*` keys that no code read. The owner set the persona's edge on 2026-11-28 (`07 D295`):

| Call | What the owner set |
|---|---|
| Win rate | at equal tech and hull budget, the persona's fleet wins about 55% of battles at mid level (level 10) and 70% late (level 20), in the resolver and the tactical engine alike |
| Scope | combat skills, gear and implants act on the persona's own fleet only (squad scope, read only for the personal fleet with the persona aboard) |
| Talents | four picks, one at each of levels 5, 10, 15 and 20, from twelve talents (three offered a level) |
| Late edge | at late level a light economy and diplomacy edge of +8% output and +15 AI opinion |

M12c phase 2 built it (track M, merged 2026-11-28, save v51). Gunnery, Helm, the combat cortex and the reflex booster act through `persona.damage`, `persona.evasion` and `persona.speed`, read in both combat engines (`00-status`). The probe (`tools persona`) measured mid 55.5% (resolver) and 56.5% (tactical), late 67.5% and 73.8%, late output +8.7% and late opinion +15.8 (`00-status`). After CW5c the personal fleet wins 59.0% (tactical) and 60.3% (resolver) at mid level and 72.3% and 74.3% late (its judge, merged 2026-12-08). Measured again on 2026-12-23 at 4,000 seeds a duel: 58.3% and 61.0% at mid level, 72.3% and 74.0% late, where a fleet without the persona wins 52.8% and 53.0%. Between 2026-12-07 and then the probe's resolver column was wrong: it never engaged the personal fleet, which RS3a had made a condition for fighting there.

**Talents** (`01 §19.2`, `persona.json` `talents`; the war column replaced by CW5c, `docs/24 §5.5`), modifier rows on the persona's empire, shown in the captain screen with their stacks:

| Level | War | Economy | Diplomacy |
|---|---|---|---|
| 5 | Breaker's Eye: weapon statuses' chance +4% | Steward: job output +2% | Envoy: AI opinion +2 |
| 10 | Point Discipline: squad point defence +5% | Quartermaster: build speed +5% | Patron: relation gains +10% |
| 15 | Torpedo Run: explosive hits on overloaded targets +5%, squad speed +3% | Magnate: job output +3% | Statesman: AI opinion +3 |
| 20 | Gun Captain of the Line: the flagship's largest weapon +5% damage | Sovereign: job output +3% | Peacemaker: AI opinion +3 |

A successor loses the picks and picks again as its levels allow (`01 §19.2`).

**The seven `ship.*` keys galaxy-wide** (track M, 2026-11-28, the spec session's call): `ship.*.damage`, `ship.accuracy`, `ship.evasion`, `ship.speed`, `ship.shields`, `ship.armour` and `ship.hull` are read by both engines for every empire, from 46 techs (52 rows), Martial Code, the Soldiers row and six +5% traits. With both empires' factors at 1 the persona duels are exactly phase 2's; at empire 0's opening factors they read mid 53.5% and 56.3%, late 66% and 70.3% (`07 D295`). The combat rework's weapon skills and talents were tuned toward these targets (`07 D298`, CW5c).

### The character creator (CC1 to CC4)

The persona has a live 3D body, made in New Game and changed later from Captain, Self. Eight tabs: Past, Body, Face, Skin, Hair, Attire, Cybernetics, Identity. A look is 128 bytes; byte 123 is the brows' own colour (0 as the hair, and always 0 until the creator offers the choice; people the game makes up use it), byte 124 is deep old age and thin hair at the front (0 likewise; from sixty on, for the same people), and 125 to 127 are kept for a made people's recipe, the shares of the peoples it is mixed from (0 none; nothing writes them yet). There are presets, a share code, and Randomise with a lock for each group. The Face tab starts from one of 20 faces, shown as portraits, with twelve sliders in Simple or 53 by part of the face in Detailed, and an Undo for face changes. Attire holds 22 garments; Cybernetics holds 8 parts in 3 slots; worn gear shows on the body. The figure stands in a portrait's light, its exposure set for the look's own skin tone; Low and the browser leave out the shadow, and wear a lighter cut of the hair and smaller skin maps (512 px for 2048). Since 2026-12-23 every character has a finer head, corrected skin and hair made of locks, and since 2026-12-24 a face mixed from scanned shapes with bone and age under it, saved ones included (the owner's one-time exception; docs/23 §7), and an eye colour of seven. The faces the game makes up follow the given name nine times in ten where the name reads as a woman's or a man's, and are free where it reads as neither (the owner, 2026-12-24); the name decides nothing else. The look is 128 bytes in the save and has no effect on the rules ([Presentation and UI](Design-Presentation-and-ui)).

### The life path (`docs/34`, the owner's calls of 2026-12-21)

A persona's past is picked in four steps: birth, upbringing, career and turning point, 26 choices in all. The simulation is OR1 (save 92) and the screens OR3: New Game's *Persona* mode, the creator's Past tab, and the Your Story card on the first day of play, which the pause menu opens again.

- **What each step decides:** birth, where home is; upbringing, who the persona knows; career, the kit; the turning point, what is unsettled when play begins.
- **What a choice gives:** a skill, practice, gear, credits, renown, a companion, a contact, a rival, reputation or a debt. Every path is worth 12 points on one price list, which datacheck enforces.
- **Home:** at the end of the pre-run every port is scored from the picks. The home is drawn among those the birth describes, a better score more likely, and two others are offered for 30 days (`Captain::Home`). The Port means an empire's largest port outside its capital's system; Ship-Born fits any port (docs/34 §2.3).
- **Ties:** a contact's relation settles at 30 and a rival's at −30, where any other fades to 0. A debt is paid monthly, or at once (`Captain::Repay`); after three missed payments the creditor becomes the rival.
- **Age:** the persona is 30 when play begins, whatever the pre-run took.
- **Persona traits** (`docs/34 §10`, approved by the owner 2026-12-22): sixteen, up to three a persona, at most 2 points together (a bad one adds a point to spend), for life. They are picked on the creator's Past tab, or drawn by Random Path. They take the place of the four birthrights.

### The persona's people and birthrights (SP1d, `07 D285 §6`)

The persona belongs to its empire's people, to any other people in the galaxy, or to one made for it alone (see [Civilisations and species](Design-Civilisations-and-species)). Its lifespan and its traits' skill XP come from that people. The four placeholder birthrights left new games with OR3 (`docs/34 §8`) and stay in the games that began with them: Highborn (AI opinion +2), Spacer-Born (squad speed +3%), Hardy Constitution (+5 years) and Renowned Line (renown gain +5%).

### Persona origins (M15d, `07 D301` call 4; retired from new games by the life path)

The life path took their place in new games with OR3; the content stays for the saves that use them.

The owner called for about 12 persona origins on 2026-11-29, each a start template, a story event chain and a modifier (`07 D301` call 4). M15d built them (track M, merged 2026-12-01, save v57). In code they are "backgrounds"; the UI calls them "Origin".

- **All 12 are placeholders** (`placeholder: true` in `persona.json` `backgrounds`): their names, effects and stories are the owner's to rename and write. Each row sets credits, gear, skills raised to a rank (1–3), modifier rows and its story's first event (`07 D301`).
- **The twelve:** Concord Archivist (society research +5%, Research 1), Exiled Heir (influence +0.5, the Signet, Rhetoric 1), War Veteran (persona damage +5%, Tactics 1), Smuggler's Child (persona tariff −5%, Smuggling 1), Frontier Born (pop growth +5%, Planning 1), Guild Factor (trade value +5%, the Trader's Ledger, Haggling 1), Ship-Born (hyperspace burn −5%, Navigation 1), Precursor Heir (anomaly chance +10%, Salvage 1), Academy Graduate (skill gain +5%, Coordination 1), Cult Survivor (stability +1, Inspiration 1), Corporate Scion (1,500 credits, build speed +3%, Industry 1), Lost Colonist (survey speed +10%, the Survey Rig, Survey 1).
- **Stories:** two placeholder events each (`origin_<id>`, `origin_<id>_2` in `events/people.json`). The first offers unity or credits and fires the second, a small reward, a year later.
- **Start:** the first event fires 30 days after the player takes the persona: day 30 in the Empire framework, 30 days after the pre-run for a kit. The modifier rows carry the source `PERSONA` and show in every breakdown.
- **The picker** (`Query::Origins`, an Origin row on New Game from 2026-12-01) left with OR3; the Standard/Sol row keeps the name Start.

**Renown** grows with victories (+power / 100), contracts (+5) and discoveries (+10 a cache). It gates the personal fleet's size, which companions will join, and the offers below.

### Paths to power (M12b, FC3, M16)

| Path | Rule |
|---|---|
| Own colony | the Settler kit or conquest; a holding grown into one is not built (`07 D133`) |
| Commission | at reputation ≥ 30, paid `50 + 0.5 × renown` credits a month from the employer's ledger; the employer's enemies become the persona's; ends below 30, when the employer holds no colony, or by command (`07 D138`) |
| Vassal fief | at renown ≥ 300 and reputation ≥ 50, the empire grants its least-populated starbase system (never the capital); its colonies become the persona's under the liege's guarantee; 10% of the persona's 30-day income a month; independence by revolt (a war), buy-out (1,000 influence) or the liege holding no colony (`07 D138`) |
| Posts | in an empire that accepts foreigners (`empire.foreigners` ≥ 1: democratic +1, the Open Harbour civic +1, open immigration +1, closed −1): governor (+2 stability per Governance rank), admiral (+2 fleet capacity per Coordination rank), minister (+3% research per Research rank), councillor (oligarchies); each with a reputation and renown threshold and a salary; +1 reputation a month while held (`07 D139`). Minister and admiral posts need the coalition's consent (support-weighted coalition approval ≥ 40, `07 D217`) |
| Elections | every 5 years; score `renown + 5 × reputation + credits / 100`, won at 800. Inside a party, the score becomes a personal vote `min(score / 800, 1) × 0.5` added to the party's campaign term (`07 D217`) |
| The throne | the empire's colonies pass to the persona's empire, its fleets are rebuilt on copies of their designs, its leaders join (the ruler leaves), its treasury moves across, its wars end in white peace (`07 D139`) |

FC2 built the AI's levy on the persona's fief as `Command::Levy`, taking 10% of the persona's credits once per war of the liege, in place of the first design's "joining a campaign with the personal fleet" (DESIGN, FC2 calls).

### The Employee framework (M16, `07 D218`)

- **Ranks by favour:** 0 / 100 / 300 / 700 / 1,500 / 3,000 favour gives Ensign, Lieutenant, Captain, Commodore, Admiral, High Command. For the Commander and Scientist they cap the fleet at 2 / 4 / 8 / 16 / 32 / all ships. For the Leader they set the post: Governor, then governor of 2 / 4 / 8 colonies (standing in for a sector governor, since no sector system exists), Minister, Ruler. The Scientist holds the Minister post at Admiral.
- **Favour:** an assignment +20 to +60 on completion, −30 on failure, −10 per 30 days ignored; × 1.5 when it serves a governing coalition's mandate and × 0.5 against one; promotion speed × (1 + patron relation / 200) within ±50%. No other decay (call 3). `Query::Favour` gives the breakdown. The same ranks apply to a commission in a foreign empire.
- **The flagship** (`07 D329`, `01 §19`): a superior assigns a Commander's or Scientist's ship, and from Captain they may ask for another. Everyone else with a fleet picks their own. The line and its key stand on the fleet's card on Fleets (`23 §8`).
- **A new rank brings one ship,** once in a life, paid for in goods by the empire, a tenth of the price a month at most, and there after four years with the rest as the empire's debt: a destroyer (Lieutenant, Captain), a cruiser (Commodore), a capital ship (Admiral, High Command). It joins on the monthly planning day at one of the empire's starbases. A Scientist gets it as an escort.
- **A lost fleet** starts again once in a life, with one ship at the capital on the next planning day. The empire pays for it afterwards. A debt held up for two years by one good is paid in others.
- **Assignments** come from empire 0's plan, at most one at a time: Commander patrol, escort, blockade, defend (each names a system); Leader build X or raise stability; Scientist survey, research, excavate. The Service card names each one's system, building, technology or site (TU2).
- Empire 0 plans on the first day of the month with no AI planner. The persona has its own purse under `AI_RUN`, paid a salary from the day play begins: the post's (a Commander an Admiral's 40 a month, a Leader a Governor's 30), or 20 for a Scientist.
- **The removal setting** (off by default; `docs/19` call 4): a coup or deposition against the persona succeeds as against an AI ruler. The persona is demoted with chance `(r + 100) / 200`, clamped to [0, 1], where `r` is its mean relation with empire 0's posted notables before the coup; demoted means Commodore (Commander) or Minister (Leader); otherwise it is exiled as a Mercenary inside empire 0's row. The setting never applies to an empire the persona founded; the Empire kit's starting empire does not count as founded (`07 D217` call 3).

### People (M12b, FC2)

- **Companions:** sixteen authored (five officers, four governors, four admirals, three scientists; six romanceable), each with a level, traits, a personality, a renown gate, a price, and likes and dislikes among event tags. Loyalty starts at 60 and moves by the tags of the persona's acts (contract, failed, victory, outlaw, trade, war, service, rule, cache). At 0 a companion leaves, an officer taking their ship. Recruited at the gate's renown or below it for a story point (`07 D140`).
- **Officers:** a leader class assigned to ships of the personal fleet; 2 slots plus `persona.officers`; each officer's skill adds 2% to the personal fleet's damage. A companion admiral in a colony's system adds 5% per skill point to the brigades' blows there (`07 D140`).
- **Relations** with foreign leaders met, at most 200 rows, drifting 1 a month toward 0; +5 per completed contract (the issuer's ruler), +1 per 20 credits of a gift (at most 25 a gift), multiplied by Rhetoric. The ruler's relation × 0.25 is an opinion term of its empire toward the persona's (`07 D142`). **Contacts** are notables at relation ≥ 30; their empire's contracts pay +20% and are listed first (`07 D216`).
- **Trainable hires:** a leader hired by the persona's empire picks one of its class's two traits at hire; the **academy** at a persona starbase of size ≥ 3 adds a chosen trait in 90 days for 100 credits × level (`07 D143`). A trait learned in post works there from that day.
- **Marriage:** to a romanceable companion at loyalty ≥ 70, or (FC2) to an unmarried notable at relation ≥ 50 with a dowry paid into the notable's purse. A wedding gives +10 relation with every living member of the spouse's family, once. A child comes every 5–10 years while the spouse lives and comes of age at 16 as a leader with one inherited trait and a class chosen by the player (`07 D141`, `D216`).
- **Legacy:** the persona is mortal by default (an immortal new-game setting exists), starting at 30 with a lifespan rolled in 110–130 years, moved by its people's difference from 120. Life Extension (society tier 2) adds 30 years, and five later techs 75 more (GM-L, merged 2026-12-14). On death, Cloning (society tier 3) continues as a clone aged 25 with 75% of each skill's XP, once per 50 years; otherwise the designated heir (a child, companion or leader) continues with the fleet, holdings and fiefs, half the renown and a third of each skill's XP; elite ranks bought with story points are lost (`07 D144`).

### Leaders (M11, `01 §9.7`, `07 D85`, `D86`)

Classes: Ruler, Governor, Scientist, Admiral, Expedition Leader, Officer (M12b) and Magnate (FC2). There is no General. A pool of 3 candidates per class per empire, levels 1–3, aged 25–45, lifespans 110–130, refreshed yearly. Hire 50 × level credits; upkeep 2 × the hiring level a month (levels gained by use cost nothing), +10% each beyond the cap of 6 (the ruler counts; magnates, who draw no wage, do not). XP 1 a day while assigned; level L → L+1 at 360 × L. Old age from 100 with a yearly 2% chance of an early death. A leader's people, techs and genes move both ages. **A ruler can be cloned** (GM-L, `leader.cloning` from Immortality Protocols): the clone is 25 with 75% of the XP, once per 50 years an empire; an assassinated ruler is not. Traits are modifier rows that follow the leader's post (for example Governor Educator `pop.skill_gain` +25%, Administrator +3 stability). When a colony goes to another empire or is lost, its governor's post and effects end that day, and a lost station's commander steps down; both are free for a new post. A death fires an event whose `successor` option hires the best candidate into the post. AI empires never hire leaders; generated unpaid notables fill their heir and council seats up to 8 (cap 12) (DESIGN, FC2 calls).

**Where a post shows** (track U, 2026-12-24). A fleet, a colony and a starbase each show who holds their post on one plate: the face, the name, the class and the level. Pointing at it lists what that leader changes there, each with its terms: the traits (a governor's times what strengthens governors, as Planetary Governors do), a scientist's speed on projects, a commander's share of the sections. For a ruler's own empire a governor also means that orders there need no visit and the colony takes no attention. An empty post says what it goes without. A click opens the list of hired leaders who can take it, with where each serves now; a refused one is grey and says why. The orders are `LeaderAssign` and `StationCommander`, so they apply on the next tick in RTS and at the start of the next turn in TB. Builders and colony ships show no empty plate. In an empire the AI runs the list stays shut.

**Where else faces stand** (track U, 2026-12-24). A captain's story event that names a person of the path (rival, mentor, contact, creditor) shows them at the right of its picture, while they are still what the path made of them (`view::explore::persona::tied`). The Leaders page has the empire's ruler at its side, no larger than a portrait is drawn (256 pixels), with their level and traits under it and, on the hover, what each changes. **A player who rules is that ruler** (`view::person::seat`): the Ruler leader in the seat shows the character's own name and face everywhere, has no key aimed at oneself, and has a card only where the window has no room for the portrait; the simulation refuses those orders too (known fault 77). While they rule, the candidates leave out other Rulers, who would have no post to take. Notables, and on Captain the leaders met and the hostages held, are rows with a face, a name, what is known of them and their keys. A people with no heads of its own yet keeps the bust in rows and on Leaders, and the plain picture in stories; so do companions until their own looks are in.

### Macro layer: parties, blocs and classes (FC1, `01 §9.4`, `07 D214`)

FC1 replaced M15's faction sketch. Numbers live in `government.json` `politics`.

- **Blocs.** Each cohort drifts monthly (0.1 of the way) toward the material bloc of the jobs its stratum works on its colony: **Mining, Logistics, Researchers, Bureaucracy, Soldiers**. Its unemployed share drifts back to **unaffiliated**; jobs with no bloc keep pops unaffiliated.
- **Wealth class** (the owner's addition, `07 D241`): a colony's private wealth is held 5 / 25 / 70% by workers, specialists and rulers, at a 5% return a month against wages of 2 / 4 / 6 a pop. The owner share is `return / (return + wage)`; the rest is wage-earner.
- **Parties.** A party is an ethic pole plus a base, a bloc or a class (8 poles × 7 bases). Unaffiliated pops count through their class. A cohort's weight is `count × voteWeight`. Up to six cells with ≥ 10% of the empire's weight become parties; a party dissolves after 12 months under 5%.
- **Who counts** (by authority):

| Authority | voteWeight | Elections | Agitation rate | Suppression price × |
|---|---|---|---|---|
| Democratic | 1 per pop | every 5 years | 0.5 | 2.0 |
| Oligarchic | strata 0.25 / 1 / 4 × (1 + wealth per pop / 100) | every 10 years | 0.75 | 1.0 |
| Autocratic | strata 0 / 0.25 / 1, plus members' clout (FC2) | none | 1.0 | 0.75 |

- **Demands.** Each party has its base's demands (2 to 5) and its pole's (2 or 3), less any on the same policy: predicates over policies, edicts and empire stats. Its base's first demand weighs 2. Demands on automation and robots count only once the empire holds machines. Class demands touch rents and returns: owners want taxation ≤ Standard, no Levy for 10 years, free trade; wage-earners want living standard ≥ Standard, unemployment < 5%, the Levy used or taxation ≥ High.
- **Approval** moves a quarter of the way each month toward `20 + 60 × demands met`, +10 in the coalition, −15 suppressed, +5 promoted, plus the leader terms below.
- **Effects.** Members' happiness ± (approval − 50) / 5. Influence `3 × support × max(0, approval − 50) / 50` per 30 days.
- **Elections:** vote share `support × (0.8 + approval / 250) × (1 + campaign) × leader charisma`; the largest parties form a coalition of half the vote. Each coalition party's core demand is a **mandate**: +5 approval and +25 influence if met at term end, −10 if missed. The persona stays head of state; the coalition's largest party's leader becomes **chancellor** (+2 clout).
- **Levers:** suppress or promote (20 or 10 influence a year per percent of support, × the authority multiplier); embrace (one ethic point toward the party's pole for 100 influence, with a reform-style cooldown); concede a demand by changing the policy. The AI concedes one demand a plan to its most-supported agitating party, and suppresses only when it cannot concede.
- **Agitation.** Under 30 approval for 24 months, a party agitates: a `faction_agitation_<base>` situation with stage effects at 25 and 50 (for example Mining: miner output −25% at 50), progressing `(30 − approval) / 3 × rate` a month. FC4 adds a stage at 75 that starts the party leader's plot.

### Micro layer: notables (FC2, `07 D216`)

- **The roster:** 8–12 unique people per empire, recomputed on its politics day: the ruler, the heir, up to 5 council seats (the highest-clout hired leaders), the two largest fleets' admirals, governors of the three largest colonies, 1–3 magnates, and each party's leader.
- **Magnates** are a leader class with no post and no wage: mining baron (Mining), merchant prince (Logistics), shipyard dynasty (Soldiers). Their wealth is read as a share of their home colony's private wealth.
- **Columns:** two of 16 personality traits (Ambitious, Loyal, Greedy, Honourable, Zealous, Cautious, Vengeful, Pragmatic, Charismatic, Corrupt, Reformer, Traditionalist, Brave, Paranoid, Generous, Schemer), a pole and a bloc, an ambition with a target and a deadline, wealth, clout, loyalty, up to 4 bonds (friend, rival, spouse, patron, client), and a family (the house, for everyone: leaders of one people who share a family name; an authored character has none).
- **Clout** = posts (ruler 5, heir 2, council 2, admiral and governor 1) + wealth / 1,000 + the admiral's fleet-power share × 10.
- **Ambitions**, stepped every 90 ± 30 days on a seeded timer: win a post, get rich, pass a demand, ruin a rival (FC2), plus become ruler, avenge a death, gain a fief (FC4). One step per fire: a met ambition gives +10 relation to whoever helped; a blocked one adds a rival bond (or, for a Schemer, Vengeful or Ambitious notable under 40 loyalty, a plot); otherwise lobby, seek a post, offer the persona a quest, or save.
- **The persona's actions** (`Captain::` commands): converse (same system, or a post in their empire; reveals traits, and ambition at Rhetoric 1), gift, personal quest (relation ≥ 0; success gives relation, a favour owed and party approval), call in a favour (−3..+3 per relation), patronage (relation ≥ 30; a client bond), recruit (their loyalty < 40, relation ≥ 30, renown ≥ clout × 10), marriage, betray (−50 relation with them and their family, −20 reputation with their empire). A notable whose clout × 10 exceeds the persona's renown will not deal personally without a post, a contact or a story point.

### The bridge: leaders, campaigns and conflict (FC3, `07 D217`, `D271`)

- **Party leaders** change only at the yearly **party congress** or on the leader's death or departure. Leader terms on approval: trait modifiers (Charismatic +5, Corrupt −5), the leader's opinion of the ruler `(loyalty − 50) / 5` (±10), Charismatic × 1.1 vote share, Zealous core demand weight 3, Pragmatic 3 of 4 demands counts as all. A leaderless party takes −10 approval for a year.
- **Campaigns:** `campaign = 0.1 × ln(1 + spend / 500)`, where spend is the term's patronage paid to the party's leader and members plus 5% of each member magnate's wealth on election day.
- **The persona and parties:** join (with a post, fief or commission there, or in its own empire; other parties' leaders lose 10 relation); lead at congress when its clout (renown / 10 + posts + fiefs + credits / 1,000) exceeds the leader's, then naming the mandate and taking the party's unmet demands as quests; found (renown ≥ 300, in an empire that accepts foreigners or its own; starts at ≥ 5% support; dissolves after 24 months under 5%).
- **Endings at 100**, after FC1's step and `07 D271`'s ladder (a 20-year grace in which an ending takes only FC1's step; the FC3 step needs a second ending within 10 years of the first):

| Authority | First step (FC1) | Escalation (FC3) |
|---|---|---|
| Democratic | snap election | if still under 30 approval, colonies where the party holds the majority and stability is under 30 secede |
| Oligarchic | party forced into the coalition, −10 stability for a year | the council deposes the ruler when ≥ 3 councillors are members or rivals of the ruler; otherwise secession |
| Autocratic | Planetary Unrest on the party's majority colonies | a coup that succeeds when aligned admirals command ≥ 50% of fleet power; otherwise civil war |

- **Secession and civil war:** a rebel empire takes one of 8 reserved rebel rows (beyond the cap, a 10-year autonomy modifier: +10 stability, market accessibility −0.2). Colonies transfer one a day; fleets of party admirals under 30 loyalty are rebuilt for the rebels. The war's goals are **reunify** and **independence**. A war of independence with no change for 3 years ends in the rebels' white peace. A rising never takes the parent's capital. Against the persona, a coup or deposition becomes a civil war unless the removal setting applies; the persona's personal fleet is always loyal.
- **Succession wars** (AI autocracies): the heir takes the throne, and a claimant (family, or a rival of the heir) with clout ≥ the heir's may press a claim as a civil war.
- **War-hawk weight:** `hawk = Σ coalition vote share × pole sign × 0.25`, × 0.5 / 1 / 1.5 by authority (Militarist +1, Pacifist −1). The AI declares war at power ratio `war / (1 + hawk)`. Brakes: every non-Militarist party loses 1 approval per 10 war exhaustion; a mostly Pacifist democratic coalition offers white peace at exhaustion 50.

### Intrigue and lords (FC4, `07 D219`)

- **Plots** ride the plotter's ambition step: coup and impeachment against the ruler, assassination of a notable, secession for the plotter's party. Progress per step `10 + 2 × clout + Σ allies' clout`, × 1.5 Schemer, × 0.5 Cautious. Discovery 5% per step, +10% under a Paranoid ruler, +5% per 25 progress. At 100 a plot fires FC3's ending. The player sees plots from progress `75 − 25 × Espionage rank` in empires where it has a foothold.
- **Plots against the persona** (the owner's rule): progress × 0.5; at 100 a kill roll of `35% − 5% × Espionage rank`; a kill runs the clone or heir path; a failed kill exposes the plot.
- **Operations**, one live at a time per actor, for the persona and for AI empires (owner's call 1B):

| Kind | Espionage rank | Effect |
|---|---|---|
| Expose a plot | 1 | it fails; +1 favour with the target |
| Blackmail | 1 | a favour owed by force, −30 relation |
| Sabotage | 1 | −25% job output at a colony for 90 days; one at a time per colony, then 90 days' immunity |
| Rig | 2 | the party's next vote share × 1.1 |
| Steal tech | 2 | 50% of the tech's cost |
| Hostage | 2 | a notable held for ransom, a favour or release |
| Assassinate | 3 | the target dies; its kin may seek vengeance |

Success is the kind's base + 10% per rank − 10% against a Paranoid target; exposure `30% − 5% × rank`, rolled whether or not it succeeded. An exposed persona loses 30 reputation with the target's empire. AI empires run sabotage, steal tech, rig and assassinate (never the persona), with a rank from their era; the player's defences lower success by 5% per Espionage rank and 10% under a Paranoid ruler. Hostages can also be captured in battle (50%) when the personal fleet destroys a notable admiral's fleet. There are no duels.
- **The Feudal civic and lords:** autocratic or Feudal empires grant governor notables and magnates one fief each, up to one per 8 colonies (at most 3), never the capital. A lord keeps 0.9 of the fief's tax (owes 10%), holds a **house guard** of 2 corvettes that counts on its side in a coup, pays a levy of its wealth at war, and may defect with the fief to a stronger rival at loyalty under 20. Under autocracy or Feudal, a house's head is its highest-clout member, who inherits a dead notable's party, half the wealth, rival bonds and fief.
- **Ideology spread:** a party at ≥ 60% approval for 12 months pushes its pole by 1% a month (cap 3% per pole) into the cohorts of empires with a commercial pact with its own, shown in `Query::Politics`.

### How the two layers connect

| Persona act | Macro result |
|---|---|
| A notable's quest completed | +approval for their party (shown in the tooltip) |
| Patronage paid | a client bond, campaign spend in elections |
| Joining, leading or founding a party | the persona's personal vote and mandates |
| Marriage into a family | +10 relation with every living member |
| Exposing a plot | the plot fails; −15 approval for the plotters' party, +10 loyalty for the target's |
| Serving the coalition's mandates (Employee) | favour × 1.5 |
| Operations (rig, sabotage, assassinate) | election swings, output loss, deaths that start vengeance |

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Player character and modes | One persona in three frameworks; Independent in MVP, Employee in 1.0 | 2026-11-02 | `07 D31` |
| One game | Fleet and empire in one game; delegation by soft penalty and presence; first world from a holding or Settler kit; per-ship fitting with templates | 2026-11-12 | `07 D44` |
| The character | Skills by use plus points, story points at three scopes, gear, renown; every path to power; companions, relations, trainable hires; heir, life extension, cloning, marriage | 2026-11-13 | `07 D47` |
| Factions | Ethic pole + material bloc + leader alignment; five blocs; who counts by government; persona stays head of state with an optional removal setting; elections 5 / 10 years; 8–12 notables per species list plus the owner's authored ones; family tracking for all, formal houses under autocracy or Feudal; dark actions; NPC-driven wars; at most 8 rebel empires; marriage with notables | 2026-11-18 | `07 D241` |
| Ownership axis | A wealth class (owner or wage-earner) beside the blocs | 2026-11-18 | `07 D241` |
| Escalation ladder | A 20-year grace and a 10-year ladder before coups and civil wars; rebels' white peace after 3 stalled years | 2026-11-20 | `07 D271` |
| Employee modes | A Scientist kit; removal by a reputation-scaled chance of demotion or exile; no favour decay; abdication | 2026-11-21 | `07 D218` |
| Intrigue | AI empires run operations; plots can kill the persona at lower odds; no duels (replaces `docs/19 §4.5`'s duels); hostages by operation and capture; ideology spread now; lore hooks now | 2026-11-21 | `07 D219` |
| Lord's tax | A lord owes 10% of the fief's tax | 2026-11-21 | `07 D219` (spec call A) |
| Fanatic parties | Left to 1.x (no effect specified) | 2026-11-20 | `07 D217` call 7 |
| Persona mortality | Mortal by default, with an immortal setting (replaces `01 §19`'s "exempt from the yearly death roll by default") | 2026-11-13 | `07 D47`, `D144` |
| Persona as force multiplier | About 55% wins at mid level and 70% late at equal tech; combat skills, gear and implants on the persona's own fleet only; four talent picks at levels 5, 10, 15 and 20; +8% output and +15 opinion late | 2026-11-28 | `07 D295` |
| Persona's hero brigade | To be built with GR3 of the 3D ground work: strength from skills, gear and boons, present on its hex, a death roll saved by a story point; companions lead brigades as heroes | 2026-11-28 | `07 D294` G3D-7 |
| Persona origins | About 12, each a start template, a story event chain and a modifier (to be replaced by the life path) | 2026-11-29 | `07 D301` call 4 |
| The life path | Four steps in the character creator; the career sets the kit; the game picks the home and offers two others; birthrights give way to persona traits | 2026-12-21 | `docs/34 §8` |
| Persona gaps | The Settler starts with charts; ports that trade with the persona sell fuel and repairs, and readiness for a price; hired officers get an Assign key | 2026-12-21 | `docs/DESIGN.md`, 13:33 and 18:12 ET |
| Longer lives | Leaders and personas roll 110–130 years; old age from 100; rulers can be cloned | 2026-12-09, built 12-14 | `docs/DESIGN.md`, GM-L |
| Starting government | New players, Sol starts included, default to Democratic with Meritocracy and Parliamentary System (was Autocratic with Martial Code); Parliamentary System holds the player to democracy, so leaving it takes about 400 influence and 10 years; the empire creator starts under any authority | 2026-12-05 | `07 D36` (amended), the owner |

## Not yet built or still open

- **Fanatic parties** are left to 1.x.
- **The life path's words.** Its names and prose, its 32 story events among them (OR2, `docs/34 §7.7`), are drafts for her to rewrite, and the twelve backgrounds are placeholders (`07 D301`).
- **Keys that nothing reads:** `persona.capture`, `persona.intel` and `persona.attrition` (Boarding, part of Espionage and of Navigation, the Boarding Kit). These are known gaps. Track C plans them with the specialist ships (`docs/40 §3`; `docs/DESIGN.md`, 2026-12-21 18:12 and 18:32).
- **The genome of the persona** (`07 D286`, GM3).
- The "precursor tech's insight later" of the Concord Archivist and Precursor Heir is not described as built in `07 D301`.
- **The owner's 20–30 authored characters:** the hooks exist; no characters ship until she writes them.
- **Not built inside the shipped slices:** holdings leasing, other modules and the tier-3 holding upgrade (`07 D133`); the persona's own brigade with a death roll (`07 D145`; decided for GR3 by `07 D294` G3D-7, see [Ground exploration in 3D](Design-Ground-exploration)); lending a house guard by a favour; replacing a destroyed guard (`07 D219` calls 24–25); a defection test (`07 D219`).

## Discrepancies noted

- **M12c's late economy and opinion edge.** The phase 2 merge record gives late output +8.7% and opinion +15.8 (`00-status`, 2026-11-28); `07 D295`'s re-measure after the `ship.*` wiring gives +7.2% and +12.5 (medians of 8) and calls the difference seed noise, since the wiring does not touch the economy.

## Sources

- 01 §19 Player character and modes (with §19.1 and §19.2), 01 §9 Civilisational progression (§9.4, §9.7)
- 19 Factions and characters: §3 macro layer, §4 micro layer, §5 the bridge
- Research: Starsector and Mount & Blade
- 05 M12a, M12b and the 1.0 table
- 07 decisions: `D31`, `D44`, `D47`, `D85`, `D86`, `D130`–`D145`, `D214`, `D216`, `D217`, `D218`, `D219`, `D241`, `D271`, `D294`, `D295`, `D298`, `D301`
- 23 The UI/UX pass (§8, the Origin picker)
- 34 Origins: the life path and the empire origins
- 24 The combat rework (§5.5, the persona's weapon skills)
- `data/content/persona.json` (`kits`, `skills`, `gear`, `talents`, `backgrounds`, `birthrights`, `traits`, `path`, `legacy`), `government.json` (`politics`), `narrative.json` (leaders, notables)
- DESIGN.md (FC2–FC4 autonomous calls, change log)
- 00-status.md (merge records for M12b, FC1–FC4, M16)

## Related pages

- [Overview](Overview)
- [Progression](Design-Progression)
- [Civilisations and species](Design-Civilisations-and-species)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Events and crises](Design-Events-and-crises)
- [AI and victory](Design-Ai-and-victory)
- [Ships and fleets](Design-Ships-and-fleets)
- [Starbases](Design-Starbases)
- [Trade and logistics](Design-Trade-and-logistics)
- [Flight view](Design-Flight-view)
- [Ground combat](Design-Ground-combat)
- [Ground exploration in 3D](Design-Ground-exploration)
- [Pops and society](Design-Pops-and-society)


---

# Diplomacy and war

**Status:** in progress, as of 2026-12-21. Built: M10 (opinion, treaties, claims, wars, peace, the war AI), M17b's embargo, M18a (defensive pacts, alliances, migration treaties, calls to war), M18b (vassals), M18c (federations), the war preview (RB1-ui, 2026-12-05), first contacts that move opinion (EV4, 2026-12-15), partisans in conquered colonies (GC2, 2026-12-16), and the Incursion's truce, pleas and wartime federations (IN1f, 2026-12-17). Not built: M18d (federation laws) and M18e (intel) (`07 D279`).

Diplomacy is how empires, and the persona, deal with each other: an opinion that every party can read term by term, treaties that link trade networks and research, claims and wars over systems, and peace terms that move colonies. Wars are paid for by the economy and bounded by exhaustion, so no war runs forever. Allies join each other's wars, vassals serve on negotiable terms, and federations vote by fleet, diplomatic and economic weight.

## How it works

### Contact first

Diplomacy needs comms. Sensing an unknown empire's ship or starbase starts a 60-day contact project per empire pair; its completion opens comms both ways and fires `on_contact` for both sides, whose events have choices since EV4 (M11, `07 D85`; [Events and crises](Design-Events-and-crises)).

### Opinion (built, M10)

`opinion(A→B)` lies in [−1000, 1000] and is the sum of named terms. It is computed when read (an AI plan, `Query::Opinion`), never stored or decayed by a daily pass (`07 D111`).

| Term | Value |
|---|---|
| Ethics alignment | 60 × the dot product of the two empires' ethics points |
| Border friction | −20 per own system with one of the other's within 6 cells, down to −100 |
| Non-aggression pact | +20 while it holds |
| Commercial pact | +30 |
| Research agreement | +15 |
| Open borders | +10 |
| Defensive pact | +40 (M18a, `07 D279` rule 1) |
| Alliance | +50 (M18a) |
| Migration treaty | +10 (M18a) |
| Policies | what the other's policies mean to its ethics (SY1b, `07 D289`) |
| First contact | what the contact's events gave, fading; a hostile one costs at most 10 (EV4) |
| Rivalry | −100 toward the declarer |
| Guarantee | +30 from the guaranteed toward the guarantor |
| Trust | +1 per 30 days since the oldest unbroken treaty, up to +100 |
| Insulted | −50, recovering by 1 per 30 days |
| At war | −50 |
| Cancelled treaty | −30 for 120 months |
| The Lance | −100 with every knowing empire (`07 D80`); the Lance was removed in O1 on 2026-11-27, and its standing rows run out (`07 D277 §8`) |
| Stormcaller fired | −40 with every empire in contact (`07 D277 §23`) |
| Lux Separatio fired | −80, and war with the owners cut off (`07 D277 §25`) |
| Degenerative Collapse fired | −200, and every treaty with the firer ends (`07 D277 §25`) |
| Common enemy (M20e) | +50 each way while one crisis targeted both empires this year (`07 D287`, DESIGN 2026-11-28); not for the Incursion |
| Fought the Incursion together (IN3) | +10 for each year both fought it, −5 for each year either did not, down to 0 (`07 D287`) |
| Vassal terms (M18b) | "Terms" −10 per tax step, −10 per levy step, −15 for no diplomacy; "Terms imposed" −50 over 10 years (`07 D279`) |
| Embargo (M17b) | −50 with the target, −10 with its partners |
| Caught smuggling (M17d) | −15 for a year |
| Refused a call to war (M18a) | −50 for a defensive call, −10 for an offensive one, for 120 months |
| Left the federation (M18c) | −50 for 120 months |
| Caught spying (FC4) | −30, decaying by months |
| Ruler's relation with the persona | × 0.25 (`07 D142`) |

Attitude buckets: hostile < −200, unfriendly < −50, neutral, friendly > 50, cordial > 200 (`01 §11.1`).

### Treaties and actions

**Built in M10** (`01 §11.2`, `07 D111`): non-aggression pact; commercial pact; research agreement (+10% research on all three fields for both); open borders; declare rivalry (+1 influence per 30 days for the declarer); insult; guarantee independence (the guarantor joins a war on the guaranteed); declare war. Treaties are ledger bits per other empire.

- **Commercial pact:** opens the trade network between the parties; each side's tariff comes from its own trade policy. Pact imports need credits: an empire with no credits imports nothing across a pact (`07 D111`). A pact supplies a deficit only when no domestic source in reach covers it, and pact imports over 30 days stay under 0.25 of the importer's 30-day income (`07 D236`).
- **Closed borders:** a fleet may not be ordered into a foreign system without open borders or a war (`Reason::Closed`). Hyperspace between systems stays open. Cancelling open borders sends the other's fleets inside home.
- **Allied Hyperspace Locks:** a fleet may cross between its own Hyperspace Lock and that of an ally (`07 D327`) or an empire it holds open borders with (`07 D114`).
- **War closes migration** between the belligerents (`border` 0).
- **Embargo** (M17b, `07 D275` call 6): closes a commercial pact for 5 years and bars a new one; −50 opinion with the target and −10 with its partners. The AI embargoes its rivals.

**Built in M18a** (`07 D279`, merged 2026-11-23):

| Treaty | Rule |
|---|---|
| Defensive pact | the defender calls its partners to war; AI acceptance needs a shared rival, or a threat of at least `defenceNeed` 1 (the strongest bordering empire's fleet power over the pair's) |
| Alliance | a defensive pact that also calls the partner to offensive wars, shares sensor cover and opens borders; needs a defensive pact (read on the pair's trust clock) for 5 years and opinion ≥ 100; breaking it costs −200 with the partner and "Treaty breaker" −50 with every empire that met both |
| Migration treaty | `border` reads 1 between the two empires, so pops move as within one empire; AI acceptance from pop pressure (unemployed share) |

**Calls to war** (the owner's answer 1): a defender calls its defensive-pact partners and allies; an attacker calls its allies. Refusing a defensive call costs −50 opinion with the caller; refusing an offensive call costs −10. An AI answers at the declaration; the player answers in the diplomacy screen within 30 days, and an unanswered player call joins a defensive war and refuses an offensive one. Only the war's two leads call, so one declaration cannot chain across the galaxy. A partner tied to both leads answers the defender.

### AI acceptance and proposals

The acceptance score is `opinion / 10 + Σ dealValue × personalityWeights − trustRisk`; the AI accepts above 0, and the UI shows the breakdown with no hidden rolls (`01 §11.2`). Deal values 2 / 3 / 2 / 1; risk 2 for open borders and 10 when the proposer broke a treaty with it; the defensive pact's content value −3 and the alliance's −2 (`07 D111`, `D279`).

The AI's diplomacy advisor runs on its planning day (`07 D116`): peace first (status quo, then white peace, when its own acceptance is above 0); one treaty a plan from those its personality values most; one rival, the contact it likes least once under −50; war by its personality's power ratio. **Commercial pacts:** the AI proposes one only from year 25 of a 300-year game (paced by the game's length, `07 D322`), only when both sides hold at least 2 trade hubs and meet the budget's reserve (`07 D242`), and accepts one only from its reserve (`07 D237`).

### Claims and war (built, M10)

- **Claims** cost `50 + 25 × claimsHeld` influence, halved on systems within 4 cells of an own system. They lapse at peace (`07 D112`).
- **Declaring war** needs comms, no NAP, no truce, and for conquest a claim on the target. The target's guarantors (and from M18a its pact partners and allies, by their answers) join; treaties across the sides end.
- **War goals:** conquer claims and humiliate (MVP); independence for civil wars (FC3, [Factions and characters](Design-Factions-and-characters)). Liberate, vassalise and disarm are built (M18b, merged 2026-11-24).
- **Occupation is conquest during a war:** invasion and capture transfer a colony, and the war records each colony taken with its owner before. A colony retaken by its owner ends its occupation.
- **Partisans** (GC2, merged 2026-12-16, `07 D323`): a colony taken in a war starts a Resistance situation while that war lasts. A garrison holds it down. At 100 partisans rise, sized against the colony's defence, and if they win the battle the colony returns to its former owner ([Ground combat](Design-Ground-combat)).
- **The preview** (RB1-ui, 2026-12-05, `07 D316`): before the player declares war, claims, joins a war or ends a treaty, the Diplomacy screen shows who would join each side, the fleet power on both, and the opinion cost.
- **Starbase capture:** a starbase at hull 0 in a battle with an empire at war with its owner passes to that empire (the starbase, its system and its starbase colony), at 10% hull, once no armed ship hostile to the captor still fights in that battle (`07 D113`, `D149`). Other colonies in the system still need an invasion ([Ground combat](Design-Ground-combat)). Since ST1 (merged 2026-11-24), every fleet of the old owner in the system takes the emergency jump to its nearest own system on the same tick (`diplomacy::retreat_from`, `07 D284` call 3; [Starbases](Design-Starbases)).
- **Great works follow capture** (O5, 2026-11-29): works go with their colony row on capture or at peace; a captured Grandia work sleeps for 1,800 days. At war, an armed fleet may raze a hostile work in 90 days once its owner's starbase in that system is gone (`RazeWork`), and a Concord Waygate is closed to anyone at war with its holder (`07 D277 §26`; [Megastructures](Design-Megastructures)).
- **Stellar Denial** (`07 D325`, 2026-12-22): at war, an empire with the technology may lay charges in a system it holds. What an enemy takes there loses its districts, buildings, sections and stations; homes, farms, power and clinics stay, and no one dies. A place handed over by peace, revolt or a defecting lord keeps its works. The loser pays −25 opinion with every contact for 60 months and −5 stability for 360 days, once a system. The militarist and machine AIs use it where they are outgunned 3 to 1 and the starbase is failing. That is rare: in 16 default games of 300 years, none did.
- **The Lance:** a strike on an empire's fleet or starbase while not at war with it declared war on it, to humiliate (`07 D115`). The Lance was removed in O1 (2026-11-27, `07 D277 §8`); of the strategic weapons that replace it, firing the Lux Separatio means war with the owners it cuts off (`07 D277 §25`).
- **War-time route refresh** (the owner's call, merged 2026-11-30): a war declared or joined while fleets fly hyperspace routes planned at peace reruns `hyper::refresh` for the new side's fleets in hyperspace, so routes that cross on a cell-day intercept instead of passing through each other. One side is refreshed, since an intercept is found from either route; the cost falls on the war's first day (`00-status.md`, DESIGN 2026-11-30).

**War score** per side, computed when read, within 0–100: +10 per occupied claim, +2 per battle won (up to 30), and 40 × the enemy ships destroyed over its ships at the start (up to 40) (`07 D112`).

**War exhaustion** per side, accrued daily only while a war stands, capped at 100:

```
+0.5 per 30 days
+ 20 × ships lost / ships at the start       (at each battle's end)
+ 30 per 30 days × pops occupied / total pops
```

The player at 100 takes −10 happiness until peace. **Both sides at 100 end the war in the status quo**, which bounds a war at about 17 years when nothing else ends it; on the host, no war lasted past 16.7 years (`07 D112`, `05 M10`). From FC3, every non-Militarist party loses 1 approval per 10 exhaustion, and a mostly Pacifist democratic coalition offers white peace at 50.

**Peace terms:**

| Term | Effect |
|---|---|
| Status quo | each occupied colony in a system the holder claimed stays; the rest return |
| White peace | everything returns |
| Surrender | the offering side also hands over every system the other side claims of it |
| Ally | only in a Machine Uprising: white peace plus a defensive pact (M20d, merged 2026-11-28; `07 D287`, DESIGN 2026-11-27) |

A 10-year truce follows. The receiver's acceptance is `own exhaustion − other's + other's score − own score`, plus 0 / 0 / 100 for the three terms; an exhausted side accepts any (`07 D112`).

### An empire without a planet (built)

An empire that loses its last planet has a year of 360 days to settle or retake one, and falls if it doesn't (`07 D349`; `rebels::lost`, `hopeless`, `fall`; `conflict.homeYears`). Starbases are no planets.

| Question | Rule |
|---|---|
| When does the year start? | On the day the last planet goes. If a war or its own rebels may still give one back, at the end of that war |
| What ends it? | Any planet of its own, settled or retaken |
| What happens after it? | Wars, treaties, federation and vassalage end with nobody to blame; vassals go free; leaders leave; fleets disband |
| Who gets the starbases? | The empire with the most people in the same system. The others are abandoned, and their systems are free to claim |
| Rebels? | The same year; their starbases go to the parent. Rebels without even a starbase end at once |
| Who is left out? | Pirates, the crisis powers and a captain's free company |
| The player's empire? | It never falls. The top bar shows the days left, and the notice stays until there is a planet |

The Log has a line when an empire loses its last planet, when it has one again and when it falls. Diplomacy keeps a fallen empire on the list as Fallen, with nothing to propose. A captain in its service keeps ship and purse; any ship owed is lost.

The first colony ship of an empire without a planet isn't held back for food or consumer goods, since it makes neither. The money must still be there.

### A lost capital (built)

An empire whose capital is lost for good gets a new one the same day: its most populous other planet (`07 D351`; `rebels::seat`). If a war or its own rebels may still give the capital back, it waits for the end of that war. An empire without a planet gets the next one it settles or retakes. An old capital retaken later is an ordinary planet.

The new capital does all the old one did for the empire: the treasury, a trade hub, putting new technology into use, and the larger fleet at its starbase. Ships sent home go there, and a computer empire gathers its transports there. It never joins a rising. What belongs to the homeworld stays there, such as its habitability of 100.

The player's empire gets a New Capital notice in the top bar and may choose another planet once, with Make Capital on that planet's page or Keep as Capital on the present one's (`MoveCapital`). The capital's page always says why it is the capital.

### The AI at war (built)

- **War target:** after the First Jump and at peace, the weakest contact it outguns by its personality's ratio (`ai.json` `war`: militarist 1.0, expansionist 1.5, industrialist 2.0, trader and scholar 3.0), under +50 opinion, with no NAP or truce. It claims the target's two systems nearest its capital while a claim's influence stays in reserve, and declares to conquer once it holds a claim (`07 D116`). It never picks the Recusants, nor an empire it keeps the Incursion's truce with. FC3 divides the ratio by `1 + hawk` from the governing coalition's war-hawk weight; a `war` of 0 still never declares. A target's defensive-pact partners, levied vassals and federation fellows count in its strength.
- **War orders:** at war the navy budget is half as much again (`07 D290`); the strongest idle fleet attacks the enemy system nearest the capital, a claimed one first, once its power is twice what stands there.
- **Invasions** go through ground combat's front: transports load `force_needed × 1.5` and invade the enemy colony needing least force that is reachable and uncontested (`07 D116`).
- **The navy** is sized by a budget of upkeep a month, saves for cruisers and larger hulls, and gathers weak fleets into its strongest when it has too many (`07 D290`, H2d; [AI and victory](Design-Ai-and-victory)).

At M10's merge the first war came in years 10.5, 2.7 and 35.5 on seeds 1–3 (`05 M10`).

**Great works at war** (O6a, merged 2026-11-30): a militarist AI at war fires a charged Stormcaller or Lux Separatio at the enemy region with the most trade; an idle armed fleet standing at an enemy's gate work or Grandia work razes it; and an AI keeps its Waygates shut to its rivals (`07 D277 §28`; [Megastructures](Design-Megastructures)).

**Coalitions (designed, not built).** The owner's call of 2026-11-29 (`07 D303` AS-5): an aggressive empire will draw pacts and coalitions against it, through an aggression record weighed by each observer's relations, while a peacefully expanding one will not; it is built in the AI strength programme's AS3 ([AI and victory](Design-Ai-and-victory)).

### Vassals (built, M18b; merged 2026-11-24)

**M18b, vassalage** (`07 D279`; +713 lines of Rust, save v42, `00-status.md`):
- A vassal contract has four terms: **tax** (0, 5, 10, 15 or 25% of the vassal's monthly surplus), **levies** (none; defensive; all), **diplomacy rights** (full, or none: treaties only with its liege and the liege's federation) and the **subject type**.
- **Treaties the terms end carry no blame** (the owner's call, merged 2026-12-03, `07 D279`): when terms without diplomacy end a vassal's treaties with others, no broken-treaty or treaty-breaker opinion is booked against it; a treaty it ends by its own choice still costs it.

| Subject type | Tax | Levies | Diplomacy | Perk |
|---|---|---|---|---|
| Protectorate | 0% | none | none | techs its liege knows cost it 25% less |
| Tributary | 15% | none | full | none; buys peace with credits |
| Vassal | 10% | all | none | its fleet power counts toward its liege's in AI threat estimates (the persona's fief terms, `07 D138`) |

- A vassal cannot declare war except for independence; the liege may not declare on it; an attack on a vassal calls its liege, whose refusal frees it. Each term harsher than none costs the vassal's opinion of its liege ("Terms" −10 per tax step, −10 per levy step, −15 for no diplomacy).
- **Renegotiation:** either side proposes new terms once per 10 years per pair, accepted by score; a liege may instead impose them for 100 influence and "Terms imposed" −50 opinion decaying over 10 years (the owner's answer, A).
- **Offers:** an AI with ≥ 3× a bordering empire's fleet power offers the subject type worth most to itself whose acceptance score is above 0; the player offers and receives offers the same way.
- **War goals:** vassalise (surrender makes the loser a Vassal), liberate (frees a vassal of the target), disarm (disbands the loser's fleets above half its pre-war power); vassalise costs influence like a claim.
- **Independence:** a vassal whose fleet power exceeds its liege's ÷ 1.5 and whose opinion is under −50 declares a war of independence; or buys out for 1,000 influence; or goes free when its liege is destroyed, refuses its defence or becomes a vassal itself.
- Domination victory counts vassals' pops (M18b as built, `07 D279`; [AI and victory](Design-Ai-and-victory)).
- **The tax's base.** A vassal's tax is a share of its surplus: its 30-day income less its committed upkeep, so a vassal at a loss pays nothing (the owner, 2026-12-03, `07 D308`). Federation dues and the lords' keep are levied on taxes, issuance and stations (income rows 0–3), not on sales turnover (`07 D290 §13`).
- **The Incursion's plea** (IN3, 2026-12-17): an empire left with half or less of the colonies it held when the Incursion began may plead to become a free AI empire's subject ([Events and crises](Design-Events-and-crises)).

### Federations (built, M18c; merged 2026-11-24)

**M18c, federations** (`07 D279`; +705 lines of Rust, save v44, `00-status.md`): founded by two empires holding an alliance, or by a pair that fought the Incursion together to 100 on that opinion row (IN3); others join by the president's invitation and a weighted vote; up to 6 members. The president rotates every 10 years to the member with the highest contribution over the term. A member's vote weight is `(fleet_i ÷ Σfleet + dipl_i ÷ Σdipl + econ_i ÷ Σecon) ÷ 3`, where diplomatic weight is `1 + treaties held + Σ max(0, opinion of it) ÷ 100` and economic weight the monthly credit income. More than half the total weight carries a vote. Wars, laws, invitations and expulsions vote this way; an attacked member calls every member. As built (`07 D279`, M18c's build calls): AI members vote at the motion and the player's vote waits 30 days (unanswered is no); only the president moves; a carried war binds every member; dues are 2% of income from the founding; a fallen member or a foreign liege's subject leaves at no cost, and under two members the federation ends. The federation is a section of the diplomacy screen. The AI proposes founding to an ally of 10 years' trust; a president moves to expel the member it likes least once under −50, else invites the defensive partner it likes most; a target's federation members count in its strength (`07 D279`, M18c call 7).

### Designed, not built: M18d–e (`07 D279`)

M18d was placed after track C's navy scale-up (`07 D290`) and H2 (DESIGN, 2026-11-25). Neither phase is on a track as of 2026-12-21.

**M18d, laws** (about 600 lines), each voted once per law per 10 years:

| Law | Effect |
|---|---|
| Centralisation | Loose / Federal / Union: dues ceiling 2 / 5 / 10%, leaving costs −50 / −100 / −200 opinion; at Union no treaties outside the federation and the president may declare a defensive war without a vote |
| Free trade | no tariffs between members; their hubs link as pact trees do |
| Shared sensors | every member sees what every member senses |
| Common migration | a migration treaty between every pair |
| Shared research pool | a tech any member knows costs each other member 25% less |
| Common currency (Federal) | the members' price indices merge; imports between members pay at ratio 1 |
| Shared fleet (Federal) | dues and ship donations fund a fleet owned by the president's empire, commanded in every federation war, passed on rotation, returned to donors on repeal |

**M18e, intel** (about 300 lines), for the player only (the AI reads the truth): level 0 unknown, 1 contact (name, capital, colony count, fleet strength as a band), 2 relations (any treaty other than rivalry, a vassal tie, or a foothold: exact fleet power, economy and tech counts, treaties), 3 deep (alliance, federation, liege–vassal, or Espionage rank 3 with a foothold: parties, plots, planning-day intent). Espionage adds one level from rank 2 with a foothold.

### RTS and TB

Every act is a command applied on the next tick or turn. An AI answers a proposal at once; its offers and peace terms wait for the player in the diplomacy screen. AI proposals, calls, votes and renegotiations run on planning days; tax, dues and the federation treasury on the economic day. In TB the player's 30-day answer windows span turns, and the turn report lists treaties, calls, votes and payments (`05 M10`, `07 D279` rule 16).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| War consequence preview | Before declaring, the Diplomacy screen shows read-only who would join each side and the opinion cost (`Query::Consequence`); the opinion of you is listed by line; the AI's own war choice is unchanged | 2026-12-05 | `07 D316`, question 43 |
| Opinion and treaties as built | Opinion computed when read with named terms; treaties as ledger bits; pact imports need credits; closed borders | 2026-11-14 | `07 D111` |
| Wars | Wars as rows; score and exhaustion computed per `01 §11.3`; both sides at 100 end in the status quo; 10-year truce | 2026-11-14 | `07 D112` |
| Starbase capture | A starbase at hull 0 passes to the hostile empire at 10% hull (`D113`), once no armed hostile ship still fights there (`D149`) | 2026-11-14, 2026-11-16 | `07 D113`, `D149` |
| Allied Hyperspace Locks | Read as open borders until alliances; since 2026-12-22 allies share them too | 2026-11-14 | `07 D114`, `D327` |
| AI commercial pacts | From year 25, with 2 hubs and the reserve met on both sides (replaces `07 D116`'s "no commercial pact of its own") | 2026-11-18 | `07 D242` |
| Pact trade protects the importer | Domestic sources first; pact imports capped at 0.25 of 30-day income | 2026-11-17 | `07 D236` |
| Embargo | Closes a pact for 5 years, bars a new one; −50 / −10 opinion | 2026-11-21 | `07 D275` call 6 |
| Alliances and calls | Alliances join offensive wars too; refusing an offensive call −10, a defensive one −50 | 2026-11-22 | `07 D279` answer 1 |
| Vassal terms | Negotiable (tax, levies, diplomacy, subject type); offers by the strong; three subject types; propose or impose | 2026-11-22 | `07 D279` answers 2–3, vassal choices A and A |
| Federations | Shared fleet as a policy funded by dues and donations; votes by fleet, diplomatic and economic shares (replaces `01 §11.4`'s "weights by fleet power"); the larger law set | 2026-11-22 | `07 D279` answers 4–6 |
| Intel | For the player only | 2026-11-22 | `07 D279` answer 7 |
| War-hawk weight | A governing coalition's Militarist or Pacifist lean scales the AI's war ratio | 2026-11-20 | `07 D217` |
| Starbase defeat | Capture stays; every fleet of the losing empire in the system retreats at capture (built in ST1, merged 2026-11-24) | 2026-11-23 | `07 D284` call 3 |
| M18c's build calls | AI members vote at the motion, the player's vote waits 30 days; the fleet share reads military ships; 2% dues from the founding; a carried war binds every member; the federation as a section of the diplomacy screen | 2026-11-24 | `07 D279` M18c calls 1–9, DESIGN |
| Dues base | Federation dues and the lords' keep levied on taxes, issuance and stations (income rows 0–3) | 2026-11-25 | `07 D290 §13`, `D279` |
| Vassal tax base | A share of the vassal's surplus, not of its gross taxes | 2026-12-03 | `07 D308` |
| Machine Uprising peace | A fourth peace term, Ally (white peace plus a defensive pact) | 2026-11-27 | `07 D287`, DESIGN |
| Great works and capture | Works follow their colony on capture; `RazeWork`; Waygates closed at war | 2026-11-29 | `07 D277 §26` |
| War-time route refresh | A war declared or joined refreshes the new side's hyperspace routes, so crossing routes intercept | 2026-11-30 | the owner, DESIGN 2026-11-30 |
| Partisans | Only in colonies taken in a war, while it lasts; a rising is sized against the colony's defence | 2026-12-15 | `07 D323` |
| The Incursion's truce | An AI starts no war, claim or federation war on an empire that fought the Incursion beside it | 2026-12-17 | `07 D287` |
| An empire without a planet | A year to find a new home, then it falls; the player's never does | 2026-12-25 | `07 D349` |
| A lost capital | The most populous other planet takes its place at once; the player may choose another | 2026-12-25 | `07 D351` |
| Coalitions | Aggression draws pacts and coalitions; peaceful growth does not (designed, AS3) | 2026-11-29 | `07 D303` AS-5 |

## Not yet built or still open

- **M18d–e:** federation laws and intel.
- **`tools det`'s scripted federation war** (`05 M18`'s acceptance; not in `tools` as of 2026-12-21).
- **Defensive pact, alliance and federation bench rows:** a declaration with a full federation on each side, and the AI plan max with alliances, vassals and federations formed, within 5% of main (`07 D279`); not in at M18c's merge.
- **Coalitions and the aggression record** (`07 D303` AS-5, `docs/25 §3.5`) are designed for AS3, with a save bump; not built ([AI and victory](Design-Ai-and-victory)).
- **The Stormcaller's casus belli** is not built (`07 D277 §23`, O3-b).
- **Espionage beyond FC4's operations** is M18e's intel.
- **The AI's own war-joining** (RB1 and RB1-lite: a front budget and the dogpile rule of `07 D316`) is built on parked branches and not merged; the AI's war choice is as described above (28 AI robustness).
- **Refugees from the crisis** (an idea of 2026-12-26, **not designed**): an empire that lost everything to the crisis settles far away from it, for example in a friend's space. Under today's rule all fourteen such empires in 24 games fell, and in the trials with more time or materials the crisis took the new planet again nearly every time (`07 D349`).

## Sources

- 01 §11 Diplomacy and war, 01 §4.2 Interstellar exploration (first contact)
- 05 M10, 05 1.0 milestones (M18)
- 07 decisions: `D80`, `D85`, `D110`–`D116`, `D142`, `D149`, `D217`, `D219`, `D235`–`D237`, `D242`, `D275`, `D277` (§8, §23, §25, §26, §28), `D279`, `D284`, `D287`, `D290` (§13), `D303`, `D308`, `D316`, `D322`, `D323`
- 19 Factions and characters (§6 war load)
- 25 AI strength (§3.5 coalitions)
- DESIGN.md (M10 autonomous calls, change log: M18c's calls, the tribute base, the war-time route refresh)
- 00-status.md (merge records for M10, M17b, M18a, M18b, M18c, ST1, M20d, O5, O6a and the war-time route refresh)

## Related pages

- [Overview](Overview)
- [Factions and characters](Design-Factions-and-characters)
- [AI and victory](Design-Ai-and-victory)
- [Combat](Design-Combat)
- [Ground combat](Design-Ground-combat)
- [Starbases](Design-Starbases)
- [Megastructures](Design-Megastructures)
- [Trade and logistics](Design-Trade-and-logistics)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Pops and society](Design-Pops-and-society)
- [Events and crises](Design-Events-and-crises)


---

# Events and crises

**Status:** built, as of 2026-12-21, apart from the lists under "Not yet built". The events engine, situations, archaeology, first contact and the precursor chain date from M3, M6 and M11; track EV's EV0 to EV4 (2026-12-05 to 2026-12-15) added keyed random draws, AI empires that answer events, digs with their own chapters, 32 discovery events and first contacts with choices. The game has 229 events and six situations beside Faction Agitation (FC1). M20's crises (`07 D287`) are built: the marauders with a second rising, the Recusants as an empire of their own (PR1b, 2026-12-05), and an endgame crisis in three variants. The Incursion was reworked in IN1c and IN1f (2026-12-17, shipped in 0.3.0 and 0.3.1).

Events are the narrative glue of the game: anomalies, digs, first contacts, leader deaths, era transitions and hyperspace incidents all run through one data-driven grammar of triggers, conditions, options and effects. Situations are progress bars a player steers with an approach and a price. Crises are galaxy-scale threats that arrive with the later eras and test every empire at once. The rule throughout is that only a real choice interrupts the player, and nothing tests which clock (real time or turns) is running.

## How it works

### The event grammar (built)

Events are data (`01 §12.1`; schema in `06-data-schemas.md`). Each has:

| Part | Content |
|---|---|
| Trigger | what can fire it; no clock-specific triggers exist |
| Scope | empire, planet (colony), fleet, leader, system, hex, persona |
| Conditions | an expression tree |
| Timing | mean time to happen (MTTH) in days, or a fixed probability |
| Text and options | 1–4 options, each with conditions, costs and effects; how the texts are written is `docs/37` (the 159 events of 2026-12-21 were rewritten to it, and the owner's 24 background stories were left to her) |

**Triggers built** (13, `crates/data/src/events.rs`): `on_survey`, `on_project_complete` (M3); `on_hex_survey` (M6); `on_colonize`, `on_tech`, `on_era`, `on_contact`, `on_leader_death`, `on_battle_end` (for each empire side) and `on_daily_mtth` (M7, M11); `on_hyperspace` (F1); `on_conquer` (GC2); `on_fired` for chained events (`07 D85`). No event in the content uses `on_colonize` or `on_battle_end`.

**Conditions built:** `all`, `any`, `not`, `flag`, `projectKind`, `stat`, `random`, `feature`, `star`, `dig`, `bodyClass`, `path` and `tie` (OR2: a choice of the persona's life path, and a person of it who is still there), and the `hex.*` stat keys. Stats read from existing state include `empire.colonies`, `empire.systems`, `empire.contacts`, `empire.pacts`, `empire.era`, `empire.ktype`, `empire.structures`, `empire.hubs` and `empire.clues`, the scope body's `body.rings`, `body.moons` and `body.capital`, the galaxy's age in `game.years`, and `has` for a tradition tree, perk or civic (`07 D278 §4`).

**Effects built:** `ledger`, `purse`, `persona` (OR2: XP, renown, standing, relations, the rivalry and the debt), `stock`, `modifier`, `flag`, `event` (start another), `reveal`, `hex`, `situation`, `leader` (xp, trait, loyalty, successor), `clue`, `opinion`, `tech` (progress or a grant), `fleet` (fuel, hull, readiness, survey, ambush), `partisans` and `secede` (GC2 and the Long Truce), `tribute` for the crisis tribute event, and `weighted` (one of several by weight). There is no effect that spawns a fleet, changes ethics or kills a leader. `datacheck` refuses an `opinion` effect outside −10 to +25 (EV4).

**Events that wait for the right place or time** (2026-12-23). The two ring events need a giant drawn with rings, and the retrograde moon a giant with a moon. Only one giant in ten has rings, so the shepherd moons carry weight 10: an empire that surveys 100 systems meets them in about one game in five. The records of the lost colony turn up on solid worlds. A founding day, the founders' kin and the ridge walkers come to colonies and never to a homeworld, and a trade fair waits until the empire has the hyperspace drive. A pilgrim convoy and the lost colony need 10 years of the galaxy's history, the hermit 30 and the old buoy 40. A captain's years before the start count, so these come sooner there.

**Words explained** (2026-12-23). An event whose text uses one of the game's own words (hex, precursor, haven, issuance) says what it means in small type under the text, in its window and in the Log. The planet page's line about its hexes and the Empire screen's Energy Issuance row give the same meanings on a hover.

**MTTH.** Rolled daily per scope with `p_day = 1 − 2^(−1 / mtthDays)`. As built, the roll is a seed hash of the event, the scope and the day, so no random stream moves and only a hit evaluates the conditions; MTTH events take empire and colony scopes only (`07 D85`). Since EV0 (2026-12-05) the roll costs O(events) a day.

**Popups and timeouts.** Only events with a real choice interrupt; everything else goes to the notification feed. While one waits, the map under its window can be dragged and zoomed but takes no clicks and no fleet orders; the panels work as usual (2026-12-25). An answer closes its window at once, the game paused or not, and the next event opens. The answer itself waits in the queue for the next day, and if it is taken back or refused the window comes up again, after any other event being read, refused with the reason. Hidden events (no popup) drive flavour outcomes; each is one line of the Log, and like every event that is over, it opens there to its place (a link to the map), its text and what it changed, a loss and a gain each in its colour (a gamble shows the branch it took). RTS and TB alike; the turn report keeps the line alone. A save keeps the Log's last 60 lines as they were worded that day. In TB, choices appear in the turn report. In both modes an option's effects apply on the tick after it is chosen, and an unanswered event takes its default option after `timeoutDays` (`01 §12.1`, `§15`). Event options whose conditions fail show greyed with their reason (M-QA2, `00-status`). A button gives credits and goods as the rest of the game shows them (120 internal credits read "12M"); the lone Trader, who is paid in plain credits, sees plain credits. An effect that lasts reads with its length ("+5 Stability for 6 Months", or "for Good"), and the button's hover shows where that figure stands now, with its breakdown. An AI empire answers its events at once (EV0).

**Content.** 229 events in `data/content/events/`: 77 in `people.json`, 33 in `story.json` (32 of the persona's life, and the founders' heirs), 38 anomaly events, 38 hyperspace events, 29 archaeology events, 12 events of hex features and 2 era events. EV1 to EV4 wrote most of what came after the MVP's 40. `datacheck` refuses an MTTH event without days or with the wrong scope, an `on_fired` event nothing fires, an unknown situation, and missing strings (`05 M11`). The 1.0 plan is 300 events (`05` M22).

**`on_tech` events.** One event uses the trigger. `07 D278 §7` plans about a dozen with choices: an AI-rights chain after Sapient AI, a containment failure, a precursor signal answered.

### Anomalies (built)

A body survey rolls an anomaly at p 0.18 (× 1.5 in a system with a research-related modifier). Anomaly level 1–10 is weighted toward low early; the ship's scientist runs a research project of `20 × level / (1 + 0.1 × skill)` days, whose completion fires a weighted event from that anomaly's pool: a small resource, a deposit reveal, a tech boost, a chain start, a special project. Some anomalies are limited to a body class (EV3). There is no failure outcome; bad outcomes exist but are rare and event-driven, not a dice fail (`01 §4.2`).

### Archaeology (built, M11)

- Surveying a site's body gives the empire chapter 1 as a project.
- A science ship digs each chapter for `30 × difficulty / (1 + 0.15 × skill)` days (300-year base, paced by the game's length), then rolls `d10 + skill ≥ difficulty` as a seed hash. A failure digs the chapter again with no reward; a success fires its chapter event and opens the next.
- The last chapter marks the site dug for that empire and pays a relic, tech or event chain (`01 §4.2`).
- **As built** (`07 D86`): 3 chapters at difficulty 4, so a skill-3 scientist digs 3 × 83 = 249 days in a 300-year game, the roll always passing.
- **Each site has its own story** (EV2, merged 2026-12-09, `00490b7c`): eight digs (Terraced City, Drowned City, Lost Colony Ship, Last Observatory, War Grave, Fossil Reef, Smuggler's Vault, Cloud Station), each limited to the body classes it fits, and five kinds of ruins found by hex surveys, each with its own chapters. The town, the canals and the barrows need a world people could live on; barren, molten, toxic and frozen worlds have the crashed lander and, since 2026-12-22, a shelter cut into the rock.
- **A dig keeps its story** once chapter 1 is done, though the world is terraformed or burnt barren before the next. The project's `level` byte holds both: the chapter in the low three bits, the dig's place in `digs` + 1 in the high five (`view::explore::dig`). The high bits are 0 before that and in saves from before 2026-12-22; such a dig is drawn from the world's class as before, and is kept from its next finished chapter.
- A dug site sets a flag that gates techs such as Xeno-archaeology (`07 D278 §4`).

### The persona's story (built, OR2)

The life path's 26 choices bring 32 events of their own (`events/story.json`, `docs/34 §7.7`). The career's comes a month into play, the upbringing's after a year, the turning point's in years 2 and 4, and news from the persona's birthplace in year 3. They name the people the path gave, and one whose person is gone doesn't come. Fourteen options show only to a persona who made another particular choice. The texts are drafts for the owner.

### First contact (built, M11 and EV4)

The sensor recovery pass starts a 60-day contact project for each empire whose ships or starbases an empire newly sees. The project's timer opens comms both ways (the flag diplomacy reads), ends the other side's project, and fires `on_contact` for both (`07 D85`). A free captain's company is the exception: `people::contact_done` fires no `on_contact` for it, and `persona::known_at` opens comms with its home port's empire at the start and when another home is taken. Since EV4 (merged 2026-12-15, `03741b89`) contacts bring events with choices, reactions by the other empire's personality and later encounters. They move opinion both ways; a hostile first contact costs at most 10 (the owner, 2026-12-14). The tech hook `universal_translators` will remove "the language delay on first contact" (`docs/20`). First contact and three species met gate Xeno-linguistics and Comparative Xenology (`07 D278 §4`).

### The precursor chain (built, M11)

A precursor site is a 180-day project (300-year base) like a chapter, and its event gives a clue. Every opened deep cache also gives a clue. The sixth clue reveals the precursor home system (the lowest system id among the six precursor sites), surveys it in full and fires `precursor_home` (`07 D85`, `D86`). The chain is the first act of the Concord's story. PR6a and PR6b (2026-12-07 and 2026-12-09) built the codex: 48 fragments in three threads, found at 13 kinds of site ([Precursors and the Expanse](Design-Precursors-and-the-expanse)).

### Hyperspace incidents (built, F1)

F1 shipped 8 incident events on the `on_hyperspace` trigger; the file now holds 38 events, 33 of them on that trigger. The owner ruled (2026-11-14) that the flight view is physical, with no incident dice: `signal` sites placed per (seed, cell) carry the incident events when the piloted fleet flies to them, and hostile groups are placed per (seed, cell, month) by depth. Simulated travel rolls (DESIGN pillar row; `07 D123`–`D125`). The rules are on [Flight view](Design-Flight-view).

### Situations (built)

A situation is a progress bar 0–100 with stages at 25, 50, 75 and 100, an **approach** chosen by the player that changes the per-30-day delta (applied daily) and the stage effects, and an outcome at 100 or at 0 (`01 §12.2`).

**As built** (`07 D85`, `D86`): a daily watch tests each situation's start over its scopes and keeps an arming row while the start holds; after its days the situation starts. A running situation moves `(base + approach) / 30` a day, pays the approach's cost daily, holds the approach's modifier rows, fires each stage once, and ends at 100 (its `up` event) or 0 (its `down` event). The scale of the three M11 situations starts at 20 with a base of +2 a month. A colony lost to another empire ends its situation.

| Situation | Starts when | Approaches (per month) | Outcome |
|---|---|---|---|
| Planetary Unrest | stability < 25 for 30 days | ignore +3; concede −6 with +5 happiness; suppress −4 for 2 influence a month | stage 50 protests; at 100 a revolt (−5 happiness and −5 stability on the colony for a year); at 0 calm (+5 stability for 6 months) |
| Economic Recession | credits < 0 for 180 days | ride out +2; austerity −5 with −5% job output; stimulus −3 for 3 influence a month | at 100 a crash: −10% job output for a year |
| Resistance (GC2, 2026-12-16, `07 D323`) | a colony is held by conquest; the scale starts at 30 with a base of +6 | garrison rule 0; amnesty −4 with +5 happiness for 2 influence a month; crackdown −7 with −5 happiness for 10 credits a month | stage 60 sabotage; at 100 partisans rise; at 0 the resistance ends ([Ground combat](Design-Ground-combat)) |
| The Land Question | the Old Leases origin; starts at 50 | pay the rent, buy them out or tax the rent | at 0 the leases are bought out; at 100 the rent is taxed |
| The Long Truce | the Long Truce origin; starts at 50, falls while stability is above 55 | two flags, joint councils or one flag | at 0 the truce is sealed; at 100 up to half the colonies may leave |
| Pirate Haven | piracy > 0.7 for 360 days | ignore +2; patrols −4 for 15 credits a month; bounties −6 for 2 influence a month | at 100 a lair: +20% piracy growth for two years |

The default approach is the one that worsens. The AI's situations advisor picks, on each planning day, the most negative delta it can carry: an influence cost while six months of it still leave a starbase claim's bill, a credit cost within its margin (`07 D86`). Resolving a situation at an ungoverned colony needs the persona's fleet in orbit ([Factions and characters](Design-Factions-and-characters)).

**Faction Agitation** (FC1, `07 D214`): a party under 30 approval for 24 months starts a `faction_agitation_<base>` situation with stage effects per base at 25 and 50 (for example Mining: miner output −25% at 50), progressing `(30 − approval) / 3 × rate` a month; FC4 adds a stage at 75 that starts the party leader's plot. Its endings at 100 are the faction system's ([Factions and characters](Design-Factions-and-characters)).

**Named and not built** (`01 §12.2`): Expedition Mystery, Succession Crisis (autocracy on ruler death), Plague. The 1.0 plan is 10 situations in all (`05` M22).

### Era transitions

Reaching an era pays unity and fires a flavour event (`01 §9.6`; [Progression](Design-Progression)). The galactic era, the highest over all empires, drives crisis eligibility. Era IV (Apex: 20 colonies and a tier-5 tech, or a finished megastructure) was built in M20a (`07 D287` call 2).

### Crises

| Crisis | Trigger | Shape | Status |
|---|---|---|---|
| Pirates | always on | emergent, local: regional piracy levels, raiders, bases, loot pools | built (M5, M8c; [Trade and logistics](Design-Trade-and-logistics)) |
| Marauders | the first year-end at galactic Era III, mid-game crises on; a second rising, the Marauders' Return, once a game | a seat at the farthest pirate pocket that raids and demands tribute | built (M20b, 2026-11-25; endings GP6 and the second rising GP5, 2026-12-16) |
| The Recusants | galactic Era IV, 10% a year; any empire at Type II; Lux Separatio fired; their seal broken | a sealed domain whose people wake as an empire at peace, and fight whoever crosses one of three lines | built (M20c, 2026-11-26; reworked in PR1a and PR1b, 2026-12-05) |
| Endgame crisis | the first year-end at or after the crisis year (200 in a 300-year game, 300 at the Normal 450; Off) with galactic Era III, once a game | one of three by weighted draw: Extradimensional Incursion, the Ravening, Machine Uprising; a stage every 5 years (300-year base) to 5 | built (M20d-1 and M20d-2, 2026-11-28; the Incursion reworked in IN1c and IN1f, 2026-12-17) |

**Paced times** (`07 D322`): stage lengths, the crisis year, how long a tribute answer holds and how long the reward lasts stretch with the game's length. Raid intervals, wave intervals and the 30 days without a crisis fleet that count as a defeat stay in real days. Years on this page are the 300-year base unless they say otherwise.

M20's plan is `07 D287` (track M's draft, revised to the owner's ten calls of 2026-11-24 and her answers of 2026-11-25), about 2,450 lines in five phases. `01 §12.3`'s endgame row describes the crisis as built.

### The crisis framework (built, M20a)

Built by track M, merged 2026-11-25 (`bbb1a3a`, save v45, +743 lines of Rust).
- **The pirate row.** The marauders and the endgame crisis share the pirate row, as the deep factions do (`07 D287` call 1). The Recusants shared it until PR1b gave them an empire row of their own; the Uprising uses one of FC3's rebel rows. A fleet column `crisis` tells crisis fleets from ordinary pirates (1 marauders, 2 the Recusants, 3 the endgame), so the plain pirates' despawn, merge, bounty and raid code skips them.
- **Timing.** A yearly `crisis_check` starts crises; a monthly director per live crisis picks targets and sends waves. Nothing runs per tick.
- **Tribute is an event,** and since PR1b only the marauders ask it. The `crisis_tribute` event asks an empire to pay or be raided, and each answer is remembered for 5 years. As of 2026-11-26 the demand is 15% of 12 months of taxes plus issuance, the same base as a vassal's tribute (DESIGN change log). The director answers for AI empires by comparing the crisis's fleet power with theirs. A payer is spared the director's targeting, but its fleets still fight any crisis fleet they meet, since the pirate row stays hostile to all (accepted by the owner 2026-11-25).
- **Defeat and reward** (call 9): every empire that made at least 10% of the kills takes the full `crisisDefeated` +500 score, with no split; every survivor gets a 20-year modifier.
- **The waiting hooks** are wired: the score term (`07 D98`), `existential_risk_management` as `empire.crisisDamage`, the lore condition `crisis` (`07 D219`), the crisis music and a `DevCommand::Crisis` for tests.
- **Settings:** the crisis year (at 2/3 of the game's length by default, or Off), the mid-game crises on or off, the Marauders' Return (Auto, On or Off), and a forced endgame variant.

### Marauders (built, M20b)

Merged 2026-11-25 (`0808d15`, save v46). At the first year-end with galactic Era III, the marauders take a size-4 pirate base at the pirate pocket farthest from every home. Every 18 ± 6 months a raid leaves for the most populous colony within 20 cells whose empire's tribute does not hold, worth 0.5 × that empire's fleet power × 1.25 per stage. Every empire they have raided is asked for tribute. When the seat falls that rising ends at once with its reward (`07 D287` call 3). From M20d-1 (2026-11-28), returning raids merge into one host at the seat, and a raid sends the host topped up only by its shortfall, which bounded the marauder fleets that had piled up (DESIGN change log, 2026-11-27).

**Ending a rising (GP6, merged 2026-12-16, `34dd1140`; `07 D322`).** Before GP6 a rising never ended: the seat's fall was its only end, and no AI attacked an unowned system. Now an AI the marauders raided sends its strongest idle fleet with the fuel at the seat when that fleet outguns what stands there by `precursor.hunt` (1.5), and the seat falls through the defeat with its reward. A rising held at stage 5 for `disperseStages` (8) stage-lengths breaks up instead, with no reward and its seat abandoned. The Recusants' subject rule no longer ends the marauders.

**The second rising (GP5 and GP5b, merged 2026-12-16, `da3a1168`; `07 D322`, `docs/33 §10`).** With the Marauders' Return on (Auto: games of 600 years or more), once a game, at the first year-end with 0.40 of the game gone, a real empire at Type I and the endgame not begun, the marauders take a new seat at stage 2 (a first rising still live is raised to stage 2 instead). The owner's "Scale it to the mid-game": the seat holds a garrison of `riseGuard` (0.30) × the strongest empire's fleet power, fixed at seating and refilled each year-end, which never raids, and the raided mask and the marauders' tribute rows clear, so only empires it raids anew can strike it. One AI fleet rarely outguns that garrison, so a raided AI gathers its idle fleets at its strongest fleet's system and strikes together. Beating it pays the reward; a rising still live when the endgame begins folds unpaid. In the judged runs at 600 it lived a median 92 years and cost the field a median 0.44 of the strongest AI's fleet power.

### The Recusants (built, M20c; reworked in PR1a and PR1b)

M20c (2026-11-26, `30b8b88`) built a sealed system that woke, asked tribute and attacked refusers. PR1a and PR1b (merged 2026-12-05, `50697389`) replaced that with the precursor design (`07 D280 §14`).
- **The domain.** Generation seals 3 to 5 systems by galaxy size (3 up to Medium), farthest from every home: no colony, survey or founding there.
- **Waking.** A 10% yearly roll from galactic Era IV; or at once when any empire reaches Type II, Lux Separatio is fired, a fleet that would engage enters the domain, or a `BreakSeal` order is held for 90 days.
- **Awake** they are an empire on their own row, at peace with everyone, asking no tribute. They hold a size-6 seat with a tier-3 station and Precursor-lineage fleets worth 1.5 × the strongest empire's fleet power, reinforced by 0.1 × that power a year up to 3 ×.
- **Three lines.** They go to war with an empire that breaks their seal, fires Lux Separatio or restores a stage of the Crossing. Their idle fleets then attack that empire's nearest starbase within 30 cells. They take no worlds, and join no one else's wars.
- **Defeat.** Their seat falls or they are made a subject. Their fleets and starbases then go, the domain opens for good, and the seat stays as a dig site with its own codex set.

The story and the other precursor powers are on [Precursors and the Expanse](Design-Precursors-and-the-expanse).

### The endgame crisis (built, M20d)

**M20d-1**, merged 2026-11-28 (`877b8f5`, no save bump, +713 lines of Rust): the start, the draw, the Incursion, the Ravening and escalation.
- **The draw** weighs the Incursion 1, the Ravening 1 and the Uprising by AI exposure (call 5). A forced variant in settings overrides it.
- **Extradimensional Incursion:** a portal (a size-4 pirate base) at an unclaimed system at least 20 cells from every home. Its fleets fly Automata hulls; a crisis fleet over a colony at defence 0 takes it with no army landed. Its waves were replaced by a monthly refill in IN1c (below).
- **The Ravening** (the owner's rule for call 7): a species drawn from the species rows gets the crisis-only trait Eternal Hunger (pop growth +50%, mortality +25%) and enters at a hive at the rim farthest from the homes. Its fleets devour 25% of a colony's pops per 30 days; under 1 pop the colony becomes theirs with 3 of their pops and their structures, and feeds a wave of 0.05 × the strongest empire's fleet power. Empires retake such colonies by invasion.
- **Escalation** (call 8): a stage every 5 years to 5, and a new portal or hive at stages 3 and 5. For the Ravening, wave power × 1.25 and a month off the 12-month interval (to 6 months) each stage; the Incursion's strength does not rise with stages.
- **Wave size** (the Ravening). A wave month tops the crisis's fleets up to the entries' wave power, so waves never pile up. Waves scale to the strongest single empire's fleet power, not the galaxy's sum, and endgame ships stop at `endgame.maxShips` 1,000 (`07 D290 §14`), after D290's navies had multiplied the waves to 11,177 ships at year 275.

**M20d-2**, merged 2026-11-28 (`e9b87b9`, no save bump, +465 lines of Rust): the Machine Uprising (the owner's rule for call 6, built after the synthetics scope, `07 D289`).
- **Exposure** is the `aiRisk` weight of the risky AI techs an empire knows and its finished AI works, cut by `empire.aiExposure` rows (Citizenship −0.5, `universal_rights` −0.5; Servitude +0.5). The variant weighs 0.25 × the summed exposure of the empires that could rise.
- **The rising:** the most exposed empire with exposure at least 3 and colonies with synthetics loses min(15%, 3% × exposure) of its colonies, those with synthetics first and never the capital, and that share of its warships, to a machine faction on one of FC3's dormant rebel rows. It spreads to the next exposed empire at each stage.
- **Endings:** reintegration (the machine row's surrender), alliance (a fourth peace term, an independence peace plus a defensive pact) or neutrality (white peace). The Uprising pays no `crisisDefeated` score, since its fleets are not crisis-tagged.

### The Incursion rework (built, IN1c and IN1f)

In an all-AI galaxy M20d's Incursion ended every AI empire. The owner's design of 2026-12-16 (`07 D287`) has the AI hold out while the player closes the portals, and her calls of 2026-12-16 and 2026-12-17 shaped it (DESIGN change log). Built on track T in stages, each judged on fresh seeds by a hashed judge (`docs/judges/in1*-judge.py`).

**IN1c**, merged 2026-12-17 (`073082cc`), with IN1 and IN1b under it:
- **AIs answer sieges** on their own colonies (`ai::crisis`).
- **The refill:** each month the Incursion tops its fleets up toward its fleet power at onset, a share that decays from 100% to 40% over six months; stages and new entries no longer raise it. It tops up at most four fleets an entry.
- **Bombardment** in every war scales with the orbiting fleet power against the colony's defence (`hulls.json` `bombardPower` 0.1).
- Its judge failed the hold-out bar narrowly (median 3 AIs holding a colony at year 300 against 5); the owner merged it as an improvement ("IN1c now, IN1d if it passes").

**IN1f**, merged 2026-12-17 (`0c84412d`, save 90), with IN1d, IN1e, IN2 and IN3 under it:
- **Salvage (IN2):** each battle won against Incursion hulls has a 25% chance of a part, mid tier 6 to high tier 7 by stage, as ten found techs.
- **The fellows (IN3):** +10 opinion a year for each pair that both fought the Incursion, −5 in a year either does not (civics opposed or unfriendly excluded); a weakened empire may plead for a protectorate; federations form in wartime.
- **What counts as fighting it (IN1e):** a year in which an empire's colonies were besieged counts, not only its fleets' battles (the owner: "Besieged counts too").
- **Sweeps (IN1e, IN1f):** idle AI fleets sweep Incursion fleets in their own systems or within `ai.json` `crisis.sweepCells` (10), but never a fleet in a portal's system: the portals stay the player's.
- **The truce (IN1d, IN1f):** while the Incursion lives, two empires keep a truce if their boon is above 0 or both fought it this year. The sim refuses an AI's war, claim or federation war on such a pair, and a structure's sever declares no war on one; peace acceptance counts `narrative.json` `endgame.truceValue` (50) (the owner: "Truce + your stage").
- **The judge** (`in1f-judge.py`, seeds 4096–4111): the median seed keeps 6 AIs holding a colony at year 300, the boon reaches 400 by year 250, every weakened AI is in a federation or a subject, no AI sortie goes to a portal and no war begins between fellows. Its two failed bars were dropped by the owner on 2026-12-17: war-years halved ("Fellows only": the truce stays between fellows, so wars between other pairs go on) and survival at year 600 ("Accept it": with no player the war is endless until the portals fall).
- **RTS and TB** alike: the AI's sweeps run in its periodic plan; the truce is checked when a command is validated.

### Crisis UI and AI response (built, M20e)

Merged 2026-11-29 (`dbe31cf7`, +451 lines of Rust). A red "Crisis (n)" alert in the top bar opens a panel listing each crisis's stage, fleets, next wave, the player's tribute to the marauders and the Recusants' three lines with peace or war, with every number's breakdown through `Query::Crisis`. The map rings each crisis's seats and entries and, once sensed, the sealed system. Notices mark a start, each stage, a fall and a defeat, in the feed and in TB's turn report; a start, a fall or a defeat pauses the RTS clock under a "Crisis pause" setting, on by default. Against a machine row the peace buttons read "neutrality" and "reintegration". Empires targeted by the same crisis in a year get a common-enemy opinion row of +50 each way (call 10), except in the Incursion, where the fellows' row takes its place (IN3). M20's closing run on seeds 1–3 to year 201 started the endgame in year 200 on all three (`00-status`).

**Ties to other designs:**
- The owner's precursor design (`07 D280`, 2026-11-22) makes the Extradimensional Incursion the Otherworlders, a crisis that also comes with each restored stage of the Crossing and besieges the Threshold, and decides the victory's ending. That is PR8, not built ([Precursors and the Expanse](Design-Precursors-and-the-expanse)).
- The Expanse (`07 D281`) adds a planned crisis that starts in one empire, the Manifestation, designed and not built.
- Risky tech is approved (`07 D230` call 8); the Uprising draws on it.
- `01 §9.3` names an ethics drift toward Devout after a recent crisis; `government.json` `drift` has no such condition, so it is not built.

### RTS and TB

Events, situations and their stages run on daily systems and heap timers in both modes. In RTS a choice can pause the game; in TB choices collect in the turn report and apply on the first tick of the next turn. No event trigger, modifier or rule may test which clock is active (`01 §15`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Narrative content as data | Leaders, situations, archaeology, contact days and the precursor chain in `narrative.json`; events in `events/*.json` | 2026-11-14 | `07 D85` |
| MTTH rolls | A seed hash per event, scope and day; empire and colony scopes only | 2026-11-14 | `07 D85` |
| Situations | Watched daily with arming rows; the default approach worsens; the AI picks the fastest-falling approach it can afford | 2026-11-14 | `07 D85`, `D86` |
| First contact | Starts in the sensor recovery pass, 60 days per pair; comms open both ways | 2026-11-14 | `07 D85` |
| Archaeology as built | 3 chapters at difficulty 4 (`01 §4.2`'s design was 3–6 chapters at difficulty 2–6) | 2026-11-14 | `07 D85`, `D86` |
| Precursor clues | From the six precursor sites and every opened deep cache | 2026-11-14 | `07 D85` |
| Unrest revolt | Costs its colony happiness and stability, not empire influence | 2026-11-14 | `07 D86` |
| Hyperspace incidents | The flight view is physical with no incident dice; simulated travel rolls | 2026-11-14 | DESIGN pillar row, `07 D123`–`D125` |
| Faction Agitation | A situation per agitating party, with stages by base | 2026-11-19 | `07 D214` |
| Plot stage | Agitation's stage 75 starts the party leader's plot | 2026-11-21 | `07 D219` |
| Dormant power | The fallen precursors are an offshoot of the storyline precursor | 2026-11-16 | `07 D230` call 9 |
| Tech events and the `tech` effect | About a dozen `on_tech` events; the `tech` effect pays insight | 2026-11-21 | `07 D278 §5`, `§7` |
| Crises on the pirate row | Marauders and endgame share the pirate row with a fleet crisis tag (the Recusants too, until PR1b); tribute is an event, not a subject type | 2026-11-24 | `07 D287` call 1 |
| Marauders and remnant | Marauders at the farthest pocket from Era III; the remnant in a sealed system, waking at 10% a year from Era IV or on entry | 2026-11-24 | `07 D287` calls 3, 4 |
| Endgame draw and escalation | Weighted draw (Incursion 1, the Ravening 1, Uprising by exposure); a stage every 5 years to 5 | 2026-11-24 | `07 D287` calls 5, 8 |
| Machine Uprising and the Ravening | The owner's own rules: exposure-driven risings capped at 15% with three peaceful endings; a devouring species with Eternal Hunger | 2026-11-24 | `07 D287` calls 6, 7 |
| Crisis reward | Each contributor of at least 10% of kills takes the full +500; survivors get a 20-year modifier | 2026-11-25 | `07 D287` call 9 |
| Tribute while hostile | Paying stops the targeting; chance encounters still fight | 2026-11-25 | `07 D287` |
| Endgame wave scale | Waves follow the strongest empire's fleet power; endgame ships capped at 1,000 | 2026-11-28 | `07 D290 §14` |
| Crisis UI | Panel with breakdowns, map marks, a "Crisis pause" setting, a common-enemy row of +50 | 2026-11-28 | `07 D287` M20e |
| Precursor powers | The Recusants ask nothing unless a line is crossed (built in PR1b); the Incursion is to become the Otherworlders (PR8, not built) | 2026-11-22 | `07 D280 §14` |
| Hostile first contact | Costs at most 10 opinion each way | 2026-12-14 | the owner, DESIGN |
| Marauders' endings and return | A rising ends by its seat or by dispersal; a second rising scaled to the mid-game | 2026-12-16 | `07 D322` |
| The AI against the Incursion | AIs hold out while the player closes the portals; a truce and the fellows' stage ("Truce + your stage") | 2026-12-16 | `07 D287`, DESIGN |
| A besieged year | Counts as having fought the Incursion ("Besieged counts too") | 2026-12-17 | `07 D287`, DESIGN |
| IN1f's bars | Survival at year 600 dropped ("Accept it"); the truce stays between fellows ("Fellows only") | 2026-12-17 | `07 D287`, DESIGN |

## Not yet built or still open

- **M20's bench box** in `05 M20` is still unticked: the AI plan reads over its line on main (GitHub issue #3).
- **The Incursion with no player:** the AIs hold out to year 300 on the median seed but fall by year 600; the owner accepted this on 2026-12-17. Wars between empires that did not fight the Incursion together go on as before.
- **The Otherworlders** (PR8) as the cause behind the Incursion, and **the Manifestation** (`07 D281` X4). See [Precursors and the Expanse](Design-Precursors-and-the-expanse).
- **The Ravening as a player origin** is tabled (`07 D287` call 7).
- **A synthetic-rights civic**, named as a gap in `07 D287` (the rights grades came with SY1b, `07 D289`); the sources read do not say whether the civic was built.
- **The `on_tech` content** of `07 D278 §7`, beyond one event.
- **Situations named for later:** Expedition Mystery and Plague. **Succession Crisis** is named in `01 §12.2` as a situation; FC3 built AI succession wars as civil wars instead (`07 D217`), and no source says whether the situation will still exist.
- **Fleet, leader and system scopes for MTTH events** (built: empire and colony only).
- **1.0 content:** 300 events and 10 situations (`05` M22); 229 and 7 are in.

## Discrepancies noted

- **The Incursion.** `07 D280 §14` makes the Extradimensional Incursion the Otherworlders, tied to the Crossing and the Threshold. The game and `01 §12.3` have a portal crisis on Automata hulls until PR8 is built.

## Sources

- 01 §12 Events, situations, crises, 01 §4.2 Interstellar exploration, 01 §15
- 05 M11, 05 1.0 milestones
- 05 M20 (its boxes)
- 07 decisions: `D85`, `D86`, `D98`, `D123`–`D125`, `D214`, `D217`, `D219`, `D230`, `D278`, `D280`, `D281`, `D287`, `D289`, `D290`, `D322`, `D323`
- 17 Civilisations, discovery and terraforming (§3.3, §3.4)
- 20 Tech hooks
- DESIGN.md (M11 autonomous calls, the flight-view pillar row)
- 00-status.md (M3, M6, M-QA2, M20a–M20e, EV0–EV4, PR1, GP5, GP6, IN1c and IN1f records)

## Related pages

- [Overview](Overview)
- [Precursors and the Expanse](Design-Precursors-and-the-expanse)
- [Starts and exploration](Design-Starts-and-exploration)
- [Civilisations and species](Design-Civilisations-and-species)
- [Factions and characters](Design-Factions-and-characters)
- [Progression](Design-Progression)
- [Flight view](Design-Flight-view)
- [Trade and logistics](Design-Trade-and-logistics)
- [AI and victory](Design-Ai-and-victory)
- [Time and modes](Design-Time-and-modes)
- [Modding and data](Design-Modding-and-data)


---

# Precursors and the Expanse

**Status:** in progress, as of 2026-12-21. The three precursor powers, the codex and the Threshold victory (`07 D280`) are built: PR1 and PR2 (2026-12-05), PR6a (2026-12-07), PR3 and PR4a (2026-12-08), PR6b and PR4b (2026-12-09) and PR7a, the AI (2026-12-15). Not built: PR7b, PR8 (the Otherworlders) and the Expanse (`07 D281`, X1 to X5).

This page covers the game's endgame story structure. Three precursor powers stand between an Ascendant empire and the Threshold victory: the Recusants (the Concord remnant), the Automata and the Crossing (the Elder work). Opening the Crossing's last stage, the Threshold (the door), is the victory. Beside them sit two threats that are not precursor powers: the Otherworlders, an endgame crisis whose defeat decides which ending the victory gets, and the Expanse, a psionic realm whose beings can break into an empire that leans on psionic energy. The story behind all of it is the owner's, kept in the lore bible (`docs/21`).

## How it works

### Names

`07 D280`'s rules use placeholder names. The owner's final names (`docs/21 §11`, 2026-11-23) are what the game shows: **the Recusants** for the remnant, **the Crossing** for the Elder work with its stages the Source, the Stillness, the Record and **the Threshold** (the door), and **the First Foundry** for the Automata's core. Content ids stay neutral (`concord_waygate`, `concord_lighthouse`, `automata_foundry`, `foundry_core`, `elder_work`). In `07 D281`, only the Expanse, the Psionic Singularity and Psionic Calibration are the owner's names; "the Manifestation" is a label made from her verb (`D281 §1`). This page uses the owner's names, with the rules' names where a decision is quoted.

### The three precursor powers

| Power | On the map | Acts | Defeated when |
|---|---|---|---|
| The Recusants | a sealed domain of 3 to 5 systems, placed at generation farthest from every home | wake when their seal is broken, any empire reaches Type II, Lux Separatio is fired, or by the clock (galactic Era IV, 10% a year) | their seat falls, or they are made a subject |
| The Automata | today's encounters and guards, with the First Foundry in the abyss | passive until the deep is settled, then raids that grow with what has been built there | the First Foundry is destroyed or captured |
| The Crossing | one Grandia-scale ruin in the abyss, in every galaxy; it defends itself | never leaves its site; a stronger guard at each stage | its last stage, the Threshold, is opened |

(`07 D280 §1`–`§4`.) The Elders and the old Concord are dead and count only as history.

**Defeat is a fact of the world.** Once any empire, AI included, defeats the remnant or the Automata, that power is defeated for every empire (`D280 §1`).

**The Recusants awake** want to be left alone (built in PR1b). They fight whoever crosses one of three lines: restoring a stage of the Crossing, firing Lux Separatio, or breaking their seal or entering their domain. Otherwise they can be talked to and traded with (`D280 §14`). They join no federation and no one else's wars. How they wake and fight is on [Events and crises](Design-Events-and-crises).

**The Automata's trail.** Each lesser Foundry taken gives a clue, and the clues reveal the First Foundry's cell. Captured, it is a fifth restore-only work, the great yard for Automata-lineage hulls (`D280 §3`). In the lore, the Automata carried out the Severance and still enforce it, which is why building into the deep draws them (`D280 §14`).

### The Crossing's four stages (built, PR3)

| Stage | It is | In play (`07 D280 §4`) |
|---|---|---|
| 1, the Source | a source of energy | 130,000 energy a month, landed at a market at its own cell |
| 2, the Stillness | an engine over hyperspace | within 20 cells the deep and the abyss calm, and currents favour its holder |
| 3, the Record | an archive | insight in the precursor techs and tier 6–7 techs; the Elder piece of the Severance's truth |
| 4, the Threshold | the door | the project below, and the victory |

Each stage has its own guard, each 1.5 × the last, and each of the three restorations costs 10,000 alloys, 1,500 components and 150 exotic matter over 900 days (300-year base). Stages 1 to 3 are open to any empire that holds the work and beats the guards. The guards and the stage effects are placeholder numbers. An unfinished Crossing never counts among the five Grandia works that make an empire Ascendant (`D280 §4`).

### The Threshold and the victory (built, PR4a and PR4b)

An empire may open the Threshold only while all five conditions hold (`07 D280 §5`; `score::door`):

1. it is Ascendant (Type III and five finished Grandia works, `D277 §11`);
2. the Recusants are defeated;
3. the Automata are defeated;
4. every other civilisation that reached Ascendancy is beaten: gone, a subject, without a finished Grandia work, or surrendered in a war;
5. it holds the Crossing with stages 1 to 3 restored.

`OpenThreshold` starts the project from the works panel, one in the galaxy at a time. It takes 450,000 research in a research slot, 1,800 days (both 300-year base, paced by the game's length) and a bill of 40,000 alloys, 5,000 components and 500 exotic matter, and raises energy use by pops while it runs. It pauses while a condition fails, checked each month. Finished, it wins the game as "Through the Threshold", victory kind 3 ([AI and victory](Design-Ai-and-victory)). Its numbers and its closing text are placeholders (`megastructures.json` `threshold`).

**Lux Separatio** is the rediscovery of the weapon used in the Severance. Its tech (`galactic_denial`) needs six precursor clues. Fired while the Recusants sleep, it wakes them; fired while they are awake, it is an act of war (`D280 §6`).

### The Otherworlders and the two endings (PR8, not built)

The Otherworlders are `01 §12.3`'s Extradimensional Incursion, given a name and a cause: the door exists to escape them. Today the Incursion is a portal crisis with no tie to the Crossing. The rules below are the design. They are a crisis, not a precursor power, so the door's five conditions do not ask for their defeat (`07 D280 §14`).

- Whether they exist in a given galaxy is set at generation or by a game setting.
- When they exist, each restored Elder work stage brings a stronger incursion near it, starting the door brings the full invasion for as long as the door takes (the door's project is a siege), and the ordinary crisis year (200 in a 300-year game) brings them if nobody has touched the Elder work.
- A modified Lux Separatio defeats them outright. An empire in high standing with the remnant can win its consent to that one firing, once.
- **The two endings:** if the Otherworlders are defeated outright, or never came, the door stays open permanently; if not, it shuts behind the winner. Each ending has its own closing text, which is the owner's.

### How the story is found (built, PR6a and PR6b)

The story runs in three threads, one for each power. A thread's fragments are also its clue trail (`07 D280 §8`):

| Thread | Carried by | Ends at |
|---|---|---|
| Concord | the six precursor sites, beacon wrecks, Waygates, Lighthouses | the sealed domain |
| Automata | caches, derelicts, the lesser Foundries | the First Foundry |
| Elder | Magna and Grandia ruins, abyss anomalies | the Crossing |

The codex holds 48 fragments, found at 13 kinds of site. Each end site unlocks its whole set: the Recusants' seat as a dig, the First Foundry on its defeat, the Crossing at its third stage. The Severance's entry is told from whichever of the three end pieces an empire holds. Each power's account is partial, so only an empire that has faced all three can put the truth together. The fragment texts are the kept drafts of `docs/21`, with plain words where a bracket stood (`docs/21 §11`).

### The Expanse (X1 to X5, not built)

The Expanse is a third realm with beings of its own, separate from the Otherworlders' mirrored universe (`07 D281`, replacing `D280 §7` and `§15`).

| Part | Rule (`07 D281 §2`–`§9`) |
|---|---|
| Psionic energy | a stock in one empire pool with a cap, not a market commodity; made by pops in a psionic job (placeholder: Adepts in a Conclave); the Psionic Singularity (a Grandia work) is the largest source; settled once a month per empire on its own day |
| Access | `psionic_theory` (tier 3) reveals the Expanse; three special projects open steps 1 to 4; a finished Psionic Singularity opens step 5. This chain replaces `01 §9.8`'s psionic path |
| Utilization | reliance, 0 to 100: 10 for each of seven switched uses, up to 20 for the psionic share of the navy's weapons and up to 10 for the psionic share of the brigades (weaponry counts double) |
| Brown-out | a dry pool switches uses off until the spend fits the income, which is a forced step down |
| Wards | a standing order, three grades behind mitigation techs, paid in pool energy, that cuts the yearly chance |
| Expeditions | staged journeys into the Expanse led by a leader or the persona: they pay insight, halve the chance for ten years, weaken the coming Manifestation, or call it through on a chosen day |

**The meter** (`07 D281 §7`):

| Step | Utilization | Yield ceiling, every job | Happiness | Party approval | Chance of the Manifestation, a year |
|---|---|---|---|---|---|
| 1 | 1–19 | 5% | +2 | +5 | 0.25% |
| 2 | 20–39 | 10% | +4 | +10 | 0.5% |
| 3 | 40–59 | 20% | +6 | +15 | 1% |
| 4 | 60–79 | 30% | +8 | +20 | 2% |
| 5 | 80–100 | 40% | +10 | +25 | 4% |

The step sets the ceiling; the share of it an empire gets follows its psionic energy income per pop. Each step dropped brings a withdrawal of party approval −10, happiness −5 and output −5% on every job, fading evenly over five years. Wards, expeditions and techs can cut the chance to a quarter of the step's figure and no lower (`D281 §7`, `§8`).

**The Manifestation** comes through at the greatest source (the Psionic Singularity's world if it stands, else the colony with the most psionic jobs). Its waves march on the host's capital, and once the capital falls they turn on other empires. The host lives on, crippled, with its pool emptied. Closing the breach (clearing its system and retaking its colony) ends the chance for that empire for good and leaves a "still point", a source that needs no workers. Psionic weapons do half damage to the beings, and 1.25 × with Psionic Calibration, a tech that appears once the Expanse's beings have come (`D281 §6`, `§9`).

### Build phases

| Phase | Builds | State on 2026-12-21 |
|---|---|---|
| PR1 The Recusants | the sealed domain, `BreakSeal`, the wake triggers, the empire row, the three lines, the seat's fall | built, 2026-12-05 (`50697389`) |
| PR2 The Automata as a power | pressure and raids, the First Foundry, Foundry clues, the fifth restore-only work | built, 2026-12-05 (`50697389`) |
| PR3 The Crossing | four stages with guards, the stage effects, `OpenThreshold` | built, 2026-12-08 (`ce789a72`, save 81) |
| PR4 The Threshold and the victory | PR4a: the five conditions, the victory, the end card. PR4b: the project | built, 2026-12-08 (`ce789a72`) and 2026-12-09 (`bd0fae10`) |
| PR5 The Singularity's situation | replaced by X1–X5 | dropped |
| PR6 The threads | PR6a: the site registry and codex. PR6b: 48 fragments, the end sites, the Severance's entry | built, 2026-12-07 (`e8879ec2`) and 2026-12-09 (`d1e30bb3`) |
| PR7 The AI | PR7a: raids answered, the First Foundry hunted, and once Ascendant the Crossing, the seal and the Threshold | PR7a built, 2026-12-15 (`758172ff`); PR7b not built |
| PR8 The Otherworlders | the setting, stage and door triggers, the siege, the modified weapon, the consent, the two endings | not built |
| PR9 The Expanse | replaced by X1–X5 | dropped |
| X1 The pool and the meter | `psionics.json`, the pool, the seven uses, utilization, steps, withdrawal, brown-out, the three projects | not built |
| X2 Weaponry | the psionic weapon family and brigade kind | not built |
| X3 Wards and expeditions | wards, the yearly roll with its floor, expeditions, calling through | not built |
| X4 The Manifestation | the faction, breach, waves, the capital's fall, the closing and the still point | not built |
| X5 AI, UI and tools | the AI, the Expanse screen, map marks, notices, bench and `datacheck` rules | not built |

(`07 D280 §9`, `§14`, `§15`; `07 D281 §14`.) PR8 is estimated at about 650 lines of Rust and X1 to X5 at about 2,800.

**The precursor AI (PR7a).** An AI crosses none of the Recusants' lines until it is Ascendant. Idle fleets answer raids on its deep holdings at 1.2 × the raid's power, and attack the First Foundry's guard at 1.5 × its power once the Foundry is found (`ai.json` `precursor`). Once Ascendant it clears the Crossing's guards and restores it, wakes the Recusants at their seat, and opens the Threshold when it may.

### The lore bible (`docs/21`)

`docs/21-lore-bible.md` holds the story that `D280`'s rules tell. The owner sets the premises; the passages and fragments were drafted on them in the lore session (2026-11-22 and 23) for her to keep, edit or strike. The lore is hers (`docs/17` call 11), and most of the file is draft text she has not yet rewritten. This wiki does not reproduce it. It is organised as follows:

| Section | Content |
|---|---|
| §1 The owner's premises | her answers, verbatim, in twelve rounds (2026-11-22 and 23) |
| §2 The order of events | the session's reading of the premises, in twelve steps, for her to correct |
| §3 Passages | thirteen short passages (3.1 to 3.13), each with a status mark: *draft*, *kept*, *edited* or *struck*; all thirteen are marked *kept* |
| §4–§5 | the session's proposal for which end site holds which piece of the Severance, and a list of what in the drafts is the session's rather than hers |
| §6–§8 The three threads | fragments for the Concord thread (twenty), the Automata thread (sixteen) and the Elder thread (twelve), each with its own status line (all *kept* on 2026-11-23), a list of the session's additions and the bracketed placeholders still to fill |
| §9–§10 | the Severance's codex entry and the closing texts |
| §11 Names | the names that are hers and final, and those still placeholders |
| §12 After the species design | what `07 D285` (five core peoples and humanity) changed in the file and what she has to rewrite |

**The outline, in brief** (`docs/21 §2`): the Elders built the door to escape the Otherworlders. Long after, the Concord, a galaxy-spanning polity, broke apart in civil war, and the Otherworlders invaded it. A last alliance reached for the door; a minority who warned against it sealed themselves away (the remnant). The roads were cut in the Severance, which the Automata carried out and still enforce. Close to a million years later, the present peoples include descendants of stranded Concord members, and humanity, which arose alone.

**Still the owner's to write:**
- `D280 §12`: what lies past the door; the Recusants' voice; the Threshold's closing text; and a pass over the codex, whose kept drafts are in the game with plain words where a bracket stood (`docs/21 §11`).
- `D281 §15`: the names of the Manifestation, the seven uses, the Conclave and Adepts, the wards, the projects, the still point, the beings, the weapons and the brigade; the text of the projects, the expedition stages and the Manifestation; passage 3.11's line about "the Singularity".
- DESIGN.md's open questions: the rest of the lore and the names, the session's starting values (`D280 §11`, `D281 §12`), five readings of her words (`D281 §13`), a species or origin head start and whether an AI may call the Manifestation through (`D281 §16`).

### What is built (as of 2026-12-21)

| Piece | Status | Source |
|---|---|---|
| The precursor chain (six sites, six clues, a home system) | built in M11, 2026-11-14 | `07 D85`, `00-status` |
| Automata encounters, deep caches, Precursor and Automata hull lineages | built before `D280` | `07 D280` "What exists" |
| Five restore-only works: Concord Waygate, Concord Lighthouse, Automata Foundry (`D277` O5, 2026-11-29), the First Foundry (PR2) and the Crossing (PR3) | built; the last two stand once in every galaxy | `megastructures.json` |
| The Ascendant state, its column and notices | built in O5, 2026-11-29; read by the Threshold since PR4a | `score.rs` |
| The Psionic Singularity as a work, and in the Grandia ruin pool | O4a merged 2026-11-28; ruin pool 2026-11-29 | `00-status` |
| The three powers, the codex, the Threshold victory and the precursor AI | built in PR1 to PR4, PR6 and PR7a (above) | `00-status` |
| The Extradimensional Incursion as an endgame crisis | M20d-1, 2026-11-28; reworked in IN1c and IN1f, 2026-12-17 | `07 D287`, [Events and crises](Design-Events-and-crises) |
| `psionic_theory`, `memetic_engineering`, `planetary_consciousness` as ordinary techs | in `techs.json` | `data/content/techs.json` |
| The Otherworlders' rules, the two endings, the psionic pool | not built | PR8, X1–X5 |

`D280`, `docs/21` and `D281` reached main as docs on 2026-11-30 (`ae7f6fbb`, `f5422be3`; daily 2026-11-30).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Three precursor powers | The remnant, the Automata and the Elder work count toward the victory | 2026-11-22 | `07 D280 §1` |
| Defeat as a fact of the world | One defeat counts for every empire | 2026-11-22 | `07 D280 §1` |
| The Elder work | Four stages (energy, engine, archive, door), a guard at each | 2026-11-22 | `07 D280 §4` |
| The door | The last act of Ascendancy, under five conditions | 2026-11-22 | `07 D280 §5` |
| Lux Separatio | Joins the precursor chain; wakes the remnant; an act of war against it awake | 2026-11-22 | `07 D280 §6` |
| Three threads | One thread per power; the Severance's cause one piece from each | 2026-11-22 | `07 D280 §8` |
| The Otherworlders | The Extradimensional Incursion, named; present in some galaxies only; decide the ending | 2026-11-22 | `07 D280 §14` |
| The remnant awake | Left alone unless one of three lines is crossed | 2026-11-22 | `07 D280 §14` |
| The Expanse | A pool, seven uses, a five-step meter, wards, expeditions and the Manifestation | 2026-11-22 and 23 | `07 D281` |
| Names | The Grandia work keeps "Psionic Singularity"; the event is the Manifestation | 2026-11-23 | `07 D281 §1` |
| PR1 split | PR1a and PR1b against M20c's built remnant | 2026-12-01 | DESIGN change log |
| The precursor AI | Crosses no line until it is Ascendant | 2026-12-15 | `00-status` (PR7a) |

## Not yet built or still open

- PR7b, PR8 and X1 to X5. None is on `main` or placed among the milestones in `05` as of 2026-12-21.
- The Threshold's numbers and closing text, the Crossing's guards and stage effects, the domain's size and the seal's 90 days are placeholders (`_ph` in the content).
- Open in `D280 §13` and `§15`: whether the remnant ever expands; whether an AI may break the seal early; what lies past the door; the chance of the Otherworlders existing; every number in `§11`.
- Open in `D281 §16`: an origin head start; rites and covenants; whether a second Manifestation strengthens the first; every number in `§12`.
- `01 §14`'s Ascension victory beside the Threshold (`D277`'s open line, restated in `D280 §13` and `D281 §16`).
- The lore and names listed above.

## Discrepancies noted

- **The Incursion.** `D280 §14` makes the Otherworlders the Extradimensional Incursion; the game and `01 §12.3` have a portal crisis on Automata hulls until PR8 is built.
- **The Crossing's name in the game.** Its name string is still "The Elder Work", and its description says no ruin of it lies in the galaxy yet, which has been untrue since PR3 (`strings/en.json` `structure.elder_work`).

## Sources

- 07 Decisions: D277, D280, D281, D285, D287
- 21 Lore bible (structure only)
- 17 Civilisations, discovery and terraforming (§3.4, call 11)
- 01 §12.3 Crises, 01 §9.8 Megastructures and ascension
- DESIGN.md (pillars "Precursor powers and the endgame" and "The Expanse and psionics"; open questions; change log of 2026-11-29 and 2026-12-01)
- 00 Status (O4a, O5, M20c, M20d-1, PR1 to PR7a merges)
- Daily summary 2026-11-30
- `data/content/techs.json`, `data/content/megastructures.json`

## Related pages

- [Events and crises](Design-Events-and-crises)
- [Megastructures](Design-Megastructures)
- [Civilisations and species](Design-Civilisations-and-species)
- [AI and victory](Design-Ai-and-victory)
- [Progression](Design-Progression)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)


---

# AI empires and victory

**Status:** built, with an AI strength programme in progress, as of 2026-12-21. AI empires (M9, with M10's war AI, the `07 D237` budget, the works advisor, `07 D290`'s navy, and since then crew, terraforming, genes, sieges, precursors and H2d's fleets) are built. So are four victories: score, domination, economic, and Through the Threshold (PR4a and PR4b, 2026-12-08 and 2026-12-09). The ascension victory is not. Of the AI strength programme (`07 D302`, `D303`, `docs/25`), AS0 is built and AS1 to AS6 are not. Of the AI robustness pass (`docs/28`, `07 D316`), RB0, RB2, the war preview (RB1-ui) and the sparring bot (RB3a) are merged; RB1's AI half is parked and RB3b is not built. The AI's monthly plan costs more than its CPU line allows (GitHub issue #3).

AI empires play the same game as the player: the same rules, the same command API, the same markets, so their economies are real and can be traded with, blockaded or starved. Each has a personality that weights what it builds, researches, signs and attacks, and it plans once a month on its own staggered day. A game ends at the end year with the highest score, or earlier by domination, economic dominance or opening the Threshold; endless mode removes the end year.

## How it works

### What the AI is (built, `01 §13`)

- **Same rules, same commands.** The AI issues the same `Command`s as the player, including market trades and trade policies; its plan is validated like any player's (`01 §13`, `07 D218` call 9). In Era I every AI exploits its home system (stations, domes, habitats) and researches the Hyperspace Drive before anything interstellar.
- **Cadence.** Each AI empire runs its planner once every 30 days on its own planning day and a cheap reactive layer every day; its markets, growth and research resolve daily like everyone's. The reactive layer walks only the contested set: an AI's unarmed fleet idle in a contested system leaves for home, one caught in hyperspace makes the emergency jump of any fleet leaving a battle (the persona's own ship stays, since its battle is the player's), and armed fleets fight or disengage by the combat rules (`07 D55`). Each plan is timed against a CPU tripwire of 330 µs × calibration (250 until 2026-12-24, `07 D346`), judged on the dearest empire's mean over 12 real planning days (`07 D308`, `docs/08`; [Architecture and performance](Design-Architecture-and-performance)). It is inside that line: 322 to 327 µs against 390 to 395 on the test host (2026-12-24).
- **No special treatment.** The AI takes the same colony founding gate and civil upkeep as the player, and the same mitigations; only the persona's skills are the player's (the spec session's reading of `07 D273`, DESIGN).

### Personalities

Personalities are data: they set utility weights and diplomatic weights. `data/content/ai.json` holds five, plus one for the Machine Uprising's empires, which never declare war:

| Personality | War power ratio (`07 D116`) | Navy budget | Notes |
|---|---|---|---|
| Expansionist | 1.5 | × 0.9 | |
| Industrialist | 2.0 | × 1.0 | full automation |
| Militarist | 1.0 | × 1.4 | one capital in five a super-capital |
| Trader | 3.0 | × 0.8 | immigration Open |
| Scholar | 3.0 | × 0.8 | robots owned socially, citizenship for machines |

Isolationist and Nativist-Purifier are named in the design and are not in the content.

**Policies by personality** (`ai.json` `policies`): the Trader's immigration is Open, each sets its automation, robot ownership and machine rights, and the rest stay at the defaults; none changes the commerce policy. Taxation moves one step up on a planning day with a deficit, above Standard only while the colonies' stability, weighted by pops, holds 50 (`07 D290 §13`). It moves one step down with a surplus, credits above 12 months of expenses and vitality < 0.95.

### The AI economy (built, `07 D237`)

One budget per AI empire, kept in the sim, refreshed before each plan and saved:
- a forecast of recurring income, committed upkeep (builds and colonies in flight and their sprawl step), and a margin against a reserve of 3 months of upkeep (`reserveMonths`);
- the supply balance for food, energy, alloys, rare metals and goods;
- every commitment priced by its marginal recurring cost;
- a **recovery order** (RB2, 2026-12-05) for a plan in debt or over its income, one step a plan: cancel its own unstarted orders, retire idle warships over the navy budget, forbid imports it does not need (never of a good a job there uses now, `07 D332`), sell stock above 360 days of demand, raise taxation;
- a **priority ladder:** restore the reserve by selling surplus; after 3 plans in deficit, shed the building with the least output value per upkeep, never the last working producer of a good in use; fix forecast shortages at the colony with the most idle pops; then grow within the headroom (colonies, upgrades, military, pacts).

**Expansion pace:** a colony ship is built only while the empire's colonies (starbases aside) plus colony ships in flight stay under 8 plus its pops over 40 (`07 D237`, the spec session's call). It is ordered at the starbase with the most alloys among those with no ship in progress, a free slot and the whole bill in their 90-day forecast. Up to eight are asked (`ai.json` `caps.tries`; `07 D352`). The colony founding gate of `07 D273` (pops ≥ `colonyStep × m(m + 1) / 2`, m the planetary colonies past 10) applies too. AI empires score colony sites by supply resilience (`07 D274`). The first colony ship of an empire without a planet skips the budget's food and consumer goods test; the money test stays (`07 D349`).

**Beacon roads** (2026-12-22, `docs/42 §4.1`): on its planning day an AI empire links its nearest two trade hubs that no standing corridor joins, one road at a time, when it knows Beacon Engineering, its income covers its costs, it makes alloys and components itself, and its stock covers twice the bill. A broken road is ordered again the same way (01 §2.1).

### What the player sees the AI do

| Area | Behaviour | Source |
|---|---|---|
| Diplomacy | one treaty a plan, peace first, one rival, commercial pacts from year 25 (300-year base) with 2 hubs and the reserve met | `07 D116`, `D242`; [Diplomacy and war](Design-Diplomacy-and-war) |
| War | declares on the weakest contact it outguns by its ratio ÷ (1 + the coalition's war-hawk weight); attacks at twice the power standing; invades on ground combat's front; keeps the Incursion's truce with empires that fought it too | `07 D116`, `D217` |
| Traditions | adopts or takes a perk in the personality's tree order when unity covers the cost | `07 D55` |
| Research | six goals from need and personality, which the engine's walk works toward (T3, built 2026-11-24) | `07 D278` |
| Great works | once a year, one work at a time within the month's margin: the Kardashev gate's work first, then a beacon while a starbase is in a pirated region, then a kind it holds none of, then its personality's need (M19c) | `07 D278 §15` call 8, `D277` (advisor row 7), `D283` call 5 |
| Situations | picks the fastest-falling approach it can afford | `07 D86` |
| Politics | concedes one demand a plan to its most-supported agitating party; suppresses only when it cannot concede | `07 D214` |
| Operations | sabotage, steal tech, rig, assassinate against rivals and the player's empire (never the persona), one live at a time | `07 D219` |
| Trade | embargoes its rivals; keeps up to two trade fleets; runs up to two smuggling routes into rivals that ban a good it makes in surplus | `00-status` (M17b, M17d) |
| Leaders | never hires leaders; generated unpaid notables fill its heir and council seats (8, cap 12) | DESIGN (FC2 calls) |
| Contracts | its planning day issues the persona's contracts | `01 §13`, `§19` |
| Stations | one order a plan at its largest starbases: the station tier their size allows, else a section in its warships' leading lineage, weapon and defence by turns, within the month's margin (ST1, merged 2026-11-24) | `07 D284`, `00-status` |
| Navy | a navy budget of 6 / 12 / 20 / 26% of income by era, weighted to capitals; fleets spread across starbases by capacity; fuel planned for its targets | `07 D290`, `D299`; [Ships and fleets](Design-Ships-and-fleets) |
| Fleets (H2d, 2026-12-17) | saves for a cruiser or larger instead of falling back to a smaller hull; aims for at most 1 + its power ÷ (8 × its best capital design's) fleets, moving its weakest idle fleet to its strongest, one a plan; keeps up to three picket frigates a region and collects waiting frigates with its carriers | `07 D288 §5` |
| Crew | pays off contract crew in peace; short of crew, builds or upgrades a naval school, and hires at its capital when its defence is at stake | `07 D320` |
| War work (2026-12-24) | when a captain holds a system against it for a war contract, or raids it, and it can see that system, sends its idle war fleets within 30 days, nearest first, once together they have 80% of the strength there; a computer empire's own blockades and raids get no such answer | `crates/ai/src/answer.rs`; 44 |
| Crises | pools up to 4 fleets to 1.25 × the besiegers at its own colonies; sweeps Incursion fleets within 10 cells, never at a portal; a raided AI strikes the marauders' seat at 1.5 × what stands there | `07 D287`, `D322`; [Events and crises](Design-Events-and-crises) |
| Precursors (PR7a, 2026-12-15) | answers raids on its deep holdings, hunts the First Foundry; once Ascendant, takes the Crossing, wakes the Recusants and opens the Threshold | `07 D280`; [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| Terraforming (TF1c, 2026-12-09) | one project at a time, on the world its people would gain most from | `00-status` |
| Genes (GM1, 2026-12-09) | one gene project at a time, the best-scoring trait its pool may take | `07 D286` |
| Job priorities | none: the AI keeps every job at normal priority; a probe found priorities could help in 6.2% of short cases, so `07 D308` dropped them | `07 D307`, `D308` |

### Difficulty (built, `07 D55`)

`GameSettings.difficulty` applies one row of `government.json` to the AI empires at the start, as modifier rows:

| Level | Effect on AI empires |
|---|---|
| Gentle | −25% job output |
| Steady (default) | none |
| Hard | +10% output, +10% research |
| Ruthless | +25% output, +10% research |

The AI reads every empire's true fleet power and position at every level (`07 D279` answer 7); it scouts and colonises by its own surveys. `07 D303` has the AI plan from its own sensors, with the full map at Ruthless and above, in the rework below. An AI-run empire 0 under the Employee kits gets no difficulty rows (`07 D218` call 10).

### The AI strength programme (`docs/25`)

The owner's question (2026-11-29): "difficulty modes in games like this tend to consist of giving the AI extra resources - I wonder how robust we can make our AI before having to resort to that" (`07 D302`). Her three calls: competence first, scope a strength programme now, and sliders for precise difficulty. She answered the scope's eleven calls the same day (`07 D303`, `docs/25 §9`). The programme has seven milestones, about 7.3k lines (`docs/25 §7`):

| Milestone | Contents | State as of 2026-12-21 |
|---|---|---|
| AS0 | The arena, the reason codes, the audit | built, merged 2026-12-01 |
| AS1 | Honest information and the square-law strength model | not built |
| AS2 | The war planner (objective, staging, retreat, reach, reserve) | not built |
| AS3 | Diplomacy: the aggression record, the threat term, coalitions | not built |
| AS4 | Exploit bots and their fixes | not built |
| AS5 | Coherence and the economy | not built; part of its economy work was done under `07 D308` and RB2 |
| AS6 | The difficulty rework | not built |

AS1 to AS6 follow CW6 of the combat rework (call AS-10), in that order (`07 D303`; `docs/25 §7.1`). CW6 merged on 2026-12-15, so nothing holds AS1 back; it is on no track as of 2026-12-21. Every milestone after AS0 is kept only on a measured win in the arena (`docs/25 §7`).

**The arena (AS0, built).** `tools arena` plays a candidate AI against the baseline in mirrored seat halves over deterministic seeds (`07 D303`, AS0 as built). A game is scored by a composite share: 0.5 pops, 0.25 tech cost and 0.25 Kardashev rating, with no fleet power and the dead ranked last (call AS-1). A change is kept on a pentanomial sequential test on mirrored pairs (ε = 0.05, α = β = 0.05, at most 600 pairs), plus a held-out check from seed 5001, the balance boxes, det and the bench lines (call AS-2). Each plan addition must carry a matching cut or wait for PERF-2, and the `07 D55` tripwire stays (call AS-3). AS0 is det-neutral: the goldens did not move.

**The reason codes (AS0, built).** 44 codes (32 at AS0's merge), kept for 360 days at runtime (not saved or hashed) and answered by `Query::AiWhy` (`07 D303`, AS0 as built). Track U's "Why?" links read them (`docs/25 §10`).

**The loss audit (AS0, built).** `tools arena --audit` probes battle outcomes, war targets, dry fleets, idle credits, stalled builds and conquests (`docs/25 §2`). Its baseline findings (64 seeds to y150, on main of 2026-12-01) rank the upgrades (`07 D303`, AS0 as built):
- War is passive: the navy sits idle in 92% of empire-months at war, and battles fought with a quarter of the side's navy or less are 59% of battles.
- Declarations dog-pile: 163 of 276 are on an empire already at war.
- Growth stalls: constructions are stalled in 20% of monthly samples, and 2 of 64 empires reach Kardashev Type II by y300 (the baseline, before K-pace: 10 of 64 on K-pace's 8 seeds).
- AI seats sit over the admin cap in 57% of empire-months.

### The upgrade list (AS1 to AS5, designed)

Designed and not built as of 2026-12-21 (`07 D303`, 2026-11-29; `docs/25 §3`). The upgrades are ranked by expected strength per microsecond of plan CPU:

| Upgrade | Milestone |
|---|---|
| Honest information: the AI plans from its own visibility, except at Ruthless and above or with the full-map toggle (call AS-8) | AS1 |
| Square-law fleet strength with matchups: six incremental columns, Lanchester prediction, real starbase strength (call AS-4) | AS1 |
| Concentration and staging; a war objective; retreat, regroup and repair; fuel reach; a defence reserve, in a war planner run on the plan day + 15 at war or in build-up | AS2 |
| War timing and opportunism; a threat map computed in the plan | AS2 |
| Coalitions against aggressors (below); context deal values and grievance memory | AS3 |
| Posture and tier-aware research; idle assets; great works and Kardashev timing | AS5 |

**Coalitions (AS3).** The owner's own rule (call AS-5): "we don't want an empire that is peacefully expanding and growing to be hated by other relatively peaceful empires, but an *aggressive* empire should draw pacts and coalitions against it." As scoped (`07 D303`, `docs/25 §3.5`):
- each empire keeps an aggression record (offensive wars, conquests, broken treaties, threats and demands, claims) with a half-life of 20 years;
- each observer applies `−150 × a × s × ρ × τ`, where a is how aggressive the empire is, s its relative score, ρ the observer's relations and τ its temperament;
- a small lead term of −10 applies past 2× the second's score;
- pacts form against an empire at threat ≤ −50, and coalition wars at ≤ −100 while it is engaged elsewhere;
- the rule covers every empire, the player included. The weights, the half-life and the lead term are proposals.

### Exploit bots (AS4, designed)

Designed and not built as of 2026-12-21 (`07 D303`; `docs/25 §4`). Eight scripted players in `tools`, each probing one weakness: B1 Bait, B2 Rear raid, B3 Peace cycling, B4 Hidden navy, B5 Ratio edge, B6 Market squeeze, B7 Starbase sponge, B8 Fuel trap. Their yields table is rerun before each AS milestone merges (`docs/25 §10`).

### The difficulty rework (AS6, designed)

Designed and not built as of 2026-12-21 (`07 D302` calls 1 and 3, `D303` calls 6–9 and 11, 2026-11-29; `docs/25 §5`). Below the default the AI will play worse rather than lose resources: a narrower search, reactions slowed by the world's own timestamps, named habits per empire and hashed noise among its top three choices (call AS-7). Steady and Hard play at full strength with no edge. Six presets (call AS-6):

| Preset | Competence | Aggression | Opportunism | Edge | Full map |
|---|---|---|---|---|---|
| Gentle | 35 | −1 | 0 | none (today's −25% output goes) | off |
| Fair (new) | 70 | 0 | 0.5 | none | off |
| Steady (default) | 100 | 0 | 1 | none | off |
| Hard | 100 | +1 | 2 | none (today's +10% / +10% goes) | off |
| Ruthless | 100 | +1 | 2 | +25% resource gain, +10% research (today's, call AS-8) | on |
| Merciless (new) | 100 | +2 | 2 | +50% resource gain, +25% research, +25% build speed, −20% upkeep, +15% growth, +25% influence and unity | on |

The values are `docs/25 §5.3`'s. The owner confirmed the top tier's numbers ("Yes, as proposed", `07 D303` call 6) and the names Fair and Merciless (2026-12-05, `07 D318`); the arena's ladder sets the final numbers. Hard's aggression +1 means war ratios × 0.85 (`docs/25 §5.3`).

**Sliders** (call AS-11): one competence slider with an Advanced fold for its three parts (candidates weighed, reaction delay, mistake rate); aggression and opportunism; six edge sliders on existing modifier keys (resource gain, research speed, build speed, upkeep, growth, influence and unity) plus a full-map toggle; and world pressure (crisis strength and timing, pirate and marauder intensity). They live in the new-game settings and the save header. Each is checked by the arena's ladder to move strength the right way (`docs/25 §5.5`). Old saves migrate to the preset of the same name, with Gentle's and Hard's old rows removed and a notice shown once (call AS-9).

### The economy AI (D308)

The owner's direction of 2026-12-01 (`07 D308`): "need to tune economy AI so it balances energy construction, materials/goods production, and trading. Needs to proactively tune job priorities in response to projected shortages, and possibly have some predictive calculation (ideally without adding too much overhead)." The reason was AS0's audit: stalled constructions, reserve selling at 25–46% of all reasons, and Type II at 2 of 64 empires. What came of it:

| Piece | Result |
|---|---|
| K-pace, the merge that broke the Type II pace | found and fixed, merged 2026-12-02 |
| A forecast of shortages 6–12 months ahead | dropped: right 5.5% of the time against the 50% set beforehand; most shortages were lasting, not new |
| Job priorities for what is short | dropped: they could help in 6.2% of short cases |
| The AI's price fix (jobs' daily figures were read at a thirtieth) | merged 2026-12-03 |
| The Vault fix (batteries hoarded into cells) and the governors' stock-cover rule | merged 2026-12-03 |
| The budget fixes: landed imports count as supply, a vassal's tax comes from its surplus | merged 2026-12-04 |
| R2, upkeep orders wait below the cash reserve | merged 2026-12-04, switched off (`economy.json` `upkeepWaits`) |
| RB2, budgets in the black | merged 2026-12-05 |
| The churn guard: an AI does not sell within 30 days what its own market buys bought | merged 2026-12-05 (save 74) |

Type II's pace is now set by the research rate (`07 D321`, 2026-12-14).

### Victory (built, M14; the Threshold in PR4)

The game ends at the end year or earlier by a victory. The end year is the game's length: 450 at Normal, the New Game default, from 200 to 800 across the presets (`07 D322`). Year counts below are the 300-year base and stretch with the length. Victories are checked yearly; a won game marks the winner and opens the end screen with the scoreboard, Continue playing, Main menu and New game, and the sim runs on if the player continues (`07 D98`). **Endless mode** (end year 0) disables the end year.

**Score**, kept yearly and shown in the top bar and on the end screen (`01 §14`, `07 D98`):

```
score = 0.5 × pops
      + 2 × colonies                       (starbase colonies aside)
      + 0.02 × researched techs' base cost
      + 0.001 × cumulative trade value
      + 10 × finished institution trees
      + fleetPower / 100
      + eraBonus                           (0 / 50 / 150 / 400)
      + 500 × crises defeated              (since M20)
```

| Victory | Rule | Status |
|---|---|---|
| Score | the highest score at the end year | built |
| Domination | one empire holding 60% of the colonised planets' pops, its vassals' pops counted (M18b, `07 D279`) | built |
| Economic | 50% of galactic cross-empire trade tonnage through the empire's hubs (source or destination market a hub or one of its spokes), judged monthly in months with at least 30 tons moving, for 20 consecutive years (`07 D146`) | built |
| Through the Threshold | an Ascendant empire opens the Crossing's last stage, once the Recusants, the Automata and every rival Ascendant are beaten and it holds the Crossing at its third stage (`07 D280 §5`; [Precursors and the Expanse](Design-Precursors-and-the-expanse)) | built (PR4a, 2026-12-08; PR4b, 2026-12-09) |
| Ascension | complete an ascension path and build its capstone megastructure | designed; waits for the ascension paths ([Progression](Design-Progression)) |

**Balance targets** that bear on the AI (`01 §18`): by year 50 at least one commercial pact in the galaxy and at least one war; by year 100 galactic Era III and ≥ 2 hubs in the median empire; by year 200 no empire eliminated by economics alone and ≥ 1 empire knowing every MVP tier-3 tech. `tools balance` judges them on seeds 1–3 (`07 D147`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| AI behaviour in M9 | Traditions in personality order; the Trader's immigration Open; difficulty as modifier rows without Ruthless's free hub and full map; the reactive layer on the contested set | 2026-11-13 | `07 D55` |
| AI plan tripwire | Judged on the dearest empire's mean of 12 real planning days, each the median of nine timings (`07 D308`, 2026-12-03; one tick before that, `07 D110`); build loops capped at 8 tries a plan | 2026-11-14, 2026-12-03 | `07 D110`, `07 D308` |
| AI plan tripwire, the line | 330 µs × calibration, 250 before; the plans stay on the simulation's own core | 2026-12-24 | `07 D346` |
| AI war and navy | Diplomacy advisor, war by power ratio, war orders, invasions through ground combat | 2026-11-14 | `07 D116` |
| AI economic model | One budget per AI empire in the sim with a priority ladder (replaces the separate colony-ship, warship and credits guards) | 2026-11-17 | `07 D237` |
| AI commercial pacts | From year 25 with 2 hubs and the reserve met on both sides (replaces `07 D116`'s "no commercial pact of its own") | 2026-11-18 | `07 D242` |
| Empire size | Founding gate and civil upkeep paced by pops, for every empire alike | 2026-11-21 | `07 D273` |
| AI and the great works | The AI builds the great works as part of development, triggered by having the resources | 2026-11-23 | `07 D278 §15` call 8 |
| AI operations | AI empires run operations against rivals and the player | 2026-11-21 | `07 D219` call 1 |
| AI megastructure advisor | The great work its personality needs, one at a time, within its margin (built in M19c, 2026-11-23, folded into T2's `ai::works`) | 2026-11-23 | `07 D283` call 5, `D277` |
| Scores and victories | Score kept yearly; domination and end-year score built; economic victory after M10 | 2026-11-14 | `07 D98` |
| Economic victory | Monthly windows, a 30-ton floor, 20-year streak | 2026-11-16 | `07 D146` |
| The Threshold victory | Five conditions, then a research project of 1,800 days that pauses while one fails | 2026-11-22 | `07 D280 §5` |
| Ascension capstones | New capstone structures, designed with the paths later | 2026-11-23 | `07 D283` call 3 |
| Budgets in the black | A recovery order for AI budgets over their income | 2026-12-03 | `07 D316` RB-5 |
| AI navy scale-up | Hundreds of capitals per major AI empire by the late game; navy share of income by era | 2026-11-25 | `07 D290` |
| Competence-first difficulty | Lower levels play worse; default and Hard at full strength with no bonus; only the top tiers get a resource edge; an AI strength programme; sliders | 2026-11-29 | `07 D302` |
| The AI strength programme's calls | Composite arena win, SPRT keep rule, pay-as-you-go CPU, square-law strength, coalitions drawn by aggression, six presets with Merciless, competence by search, lag, habits and noise, Ruthless kept with the full map, old saves to the same-named preset, AS0 first and AS1–AS6 after CW6, competence and six edge sliders | 2026-11-29 | `07 D303`, `docs/25 §9` |
| The economy AI | A forecast once per plan was to drive job priorities, construction and trade; the forecast and the priorities failed their tests and were dropped | 2026-12-01 to 2026-12-03 | `07 D308` |

## Not yet built or still open

- **The ascension victory** and its capstones, after the ascension paths.
- **The AI strength programme, AS1 to AS6** (honest information and the strength model, the war planner, coalitions, exploit bots, coherence, the difficulty rework with six presets and sliders): designed (`07 D302`, `D303`, `docs/25`), not built and on no track as of 2026-12-21.
- **R2's cash reserve** is in the code with its switch off.
- **The AI robustness pass** (`docs/28`): RB1's AI half (the war target by consequence, the front budget, the dogpile rule) is parked on `track-m-rb1` and `track-m-rb1lite`; RB3b, the playtest protocol with its flag key, is not built.
- **Ruthless's full map.** Kept by `07 D303` call 8 as the exception when AS1 gives the other levels honest information.
- **The open proposals of `docs/25 §9`:** the aggression record's weights, its 20-year half-life and the lead term of −10 await tuning or the owner (`07 D303` call 5).
- **Stale text to fold:** `07 D146` still says only a player with commercial pacts can win economically, written before `07 D242` let AIs propose pacts.

## Discrepancies noted

- **What the AI may know.** `07 D55` says "the AI reads only its own visibility"; `07 D279` answer 7 says "the AI keeps reading the truth". The code follows `D279`: `Plan::powers` and the threat scan read every fleet. `07 D303` call 8 settles the design going forward (`docs/25 §3.1`, AS1).

## Sources

- 01 §13 AI empires, 01 §14 Victory, 01 §18
- 05 M14, 05 M10
- 07 decisions: `D55`, `D86`, `D98`, `D110`, `D116`, `D146`, `D147`, `D214`, `D217`, `D218`, `D219`, `D237`, `D242`, `D273`, `D274`, `D278`, `D279`, `D283`, `D284`, `D277`, `D290`, `D280`, `D287`, `D288`, `D299`, `D302`, `D303`, `D307`, `D308`, `D316`, `D318`, `D320`–`D322`
- 28 The AI robustness pass
- 25 The AI strength programme: §1 the arena, §2 the audit, §3 the upgrade list, §4 exploit bots, §5 difficulty, §7 milestones, §9 the owner's calls, §10 the spec session's calls
- Daily summary 2026-12-01 (K-pace, D308's placement)
- `data/content/ai.json` (the personality list)
- DESIGN.md (autonomous calls, change log)
- 00-status.md (M14, M17b, M17d records)

## Related pages

- [Overview](Overview)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Progression](Design-Progression)
- [Factions and characters](Design-Factions-and-characters)
- [Events and crises](Design-Events-and-crises)
- [Economy and resources](Design-Economy-and-resources)
- [Trade and logistics](Design-Trade-and-logistics)
- [Megastructures](Design-Megastructures)
- [Architecture and performance](Design-Architecture-and-performance)
- [Roadmap and status](Design-Roadmap-and-status)


---

# Architecture and performance

**Status:** built, as of 2026-12-21. The engine was built in M0–M2 and reworked in P1 (performance) and P2 (saves and registries); `sim::par` merged 2026-11-18 with no parallel caller in the simulation yet. The dispatch rework PERF-D merged on 2026-11-27; R1 moved the renderer from `glow` to `wgpu` on 2026-11-28 (`07 D296`); PERF-2 merged on 2026-12-07. The save stands at version 102. Over their lines when last measured: Huge at year 300, and CPU while idle and at speed 3.

The game is one deterministic Rust simulation that serves both clocks (real time with pause, and turn-based), runs natively and in a browser from the same code, and saves in well under a second. CPU cost is the first design constraint: the whole economy resolves every tick at 1/30 of its 30-day rates, so no tick carries a month's work, and a paused game steps nothing. For the player this means a large late game that stays fast, saves that replay exactly, and turn-based and real-time play that give identical results.

## How it works

### Principles

From `02 §1`:

1. **The sim is a pure library crate.** `sim` has no I/O, no clocks, no randomness except its own streams, and is `#![forbid(unsafe_code)]`. Threads are allowed only through `sim::par` (see "Multi-core" below; `07 D240`). It exports `World::new(seed, settings)`, `World::step(&mut self, commands)`, `serialize`, `deserialize`, `hash` and read-only queries. Everything else is a client of that API.
2. **Commands in, snapshots out.** State changes only through serialisable commands applied at tick boundaries. The UI never mutates sim state.
3. **Struct-of-arrays columns.** Entities live in `Vec` columns indexed by small integer ids, with no per-entity heap objects.
4. **Daily, incremental, flat.** Everything resolves every tick at 1/30 of its per-30-day rate. Timers live in a heap, reactive work in flag sets, totals in incremental aggregates. AI planning is the one periodic job, staggered across the month.
5. **Fixed system order.** Systems run in a declared order.
6. **Data-driven content.** Content is JSON validated by `serde` and `schemars` and interned to indices at load (see [Modding and data](Design-Modding-and-data)).
7. **Minimal code.** Hand-rolled where a crate would add more surface than it removes; crates where they remove real work.

### Crates

The workspace `Cargo.toml` declares `members = ["crates/*"]` and excludes `crates/lint-fixture` (a crate that must fail clippy; only the GitHub workflow, now switched off, linted it). The workspace has **nine member crates**:

| Crate | Depends on | Must not depend on | Contents |
|---|---|---|---|
| `sim` | `data`, `view`, `tactics` | `std::time`, I/O, `rand`, any UI or graphics crate; threads outside `sim::par` | world, tables, systems, commands, event engine, trade dispatcher, combat, galaxy generation, serialize, hash |
| `ai` | `sim`, `data`, `view` | UI, graphics | advisors, planners, personalities; emits commands |
| `tactics` | `serde`, `schemars`, `postcard`, `libm` | every game crate, `std::time`, threads, I/O | the tactical battle engine: a battle as a pure function of setup, seed and input log (added in C1) |
| `data` | `tactics`, `serde`, `schemars` | `sim` | content JSON, schema types, registry loader and interning, derived tables |
| `view` | `data`, `tactics` | `sim` internals | the `SimView` snapshot layout, the `Command` and `TickEvent` enums, the `table!` macro, the hash and the UI-visible tables |
| `render` | `wgpu` and `egui-wgpu` (since R1, 2026-11-28), `view` | `sim` | galaxy and system renderers, instanced pipelines, viewport, the HDR, bloom and 3D mesh passes of R1, the sky and the 3D characters |
| `ui` | `egui`, `view`, `data`, `tactics`, `render`, `kira`, `symphonia` | `sim` | screens, store, tooltips, the colony's hex board, the battle and flight views, audio |
| `app` | all but `tools` | none | the `eframe` shell (native and web), sim thread and web stepper, saves, settings, PWA assets |
| `tools` | all but `app` | none | headless runner, `bench`, `datacheck`, `det`, `gate`, `replay`, balance, arena, sprites, smoke; it links `ui` and `render` for the checks and rows that need them |

Boundaries are enforced by `Cargo.toml` dependencies and by clippy `disallowed_types` and `disallowed_methods` in `sim` and `ai` (`02 §2`). `sim`, `ai`, `view` and `data` are `#![forbid(unsafe_code)]` (`02 §6.1`).

### The deterministic simulation

**World and tables.** `World` holds the seed, the tick (tick 0 is day 1 of year 1), immutable settings, the RNG streams and every table (`02 §3.1`). Tables are declared with the `table!` macro, which expands to struct-of-arrays columns with an `alive` bit vector, a generation per slot and a free list. Ids are `#[repr(transparent)]` newtypes over `u16` or `u32`; `Id::NONE` is `u16::MAX`. Writes set the table's dirty bit. Parent and child access (ships of a fleet, cohorts of a colony) uses a CSR index rebuilt lazily when the child table is dirty (`02 §3.2`). Since P2, registry-backed columns (commodities, jobs, districts, strata, policies) are `Row` columns as wide as the content's counts, not the caps (`07 D50`).

**Step.** Each tick runs the AI planning day for the empire whose day it is (its commands apply on the next tick), applies pending and external commands, runs the daily list, runs the yearly list every 360 ticks, advances the 30-day rings and drains events (`02 §3.3`). The daily list is 28 systems in a fixed order, from `commands`, `timers` and `fleet_movement` through the economy (`jobs`, `production`, `trade_dispatch`, `markets`, `shortages`, `ledger`, `pop_growth`, `happiness`) to `stats` and `cleanup` (`02 §3.4`). "Month" has no simulation meaning: the UI reads 30-day rolling sums, and a turn-based turn is 30 daily steps.

**Due-work structures** (`02 §3.5`):

| Structure | What it holds | Effect |
|---|---|---|
| Timer heap | `BinaryHeap<Reverse<(tick, TimerId)>>`, `TimerId` packing a kind and an id; 26 kinds (`TimerKind`, `crates/sim/src/due.rs`), among them constructions, arrivals, event timeouts, expeditions, governor re-evaluations, leader deaths and corridor drift | daily cost proportional to events due; cancellation is lazy through a `timer_gen` column |
| Flag sets | `in_transit`, `surveying`, `threatened`, `contested`, `sensor_dirty`, `invaded`, `jobs_dirty`, `shortage`, `below_target`, `above_target` and others | systems iterate only flagged items, in id order |
| Incremental aggregates | colony housing, jobs, Quality of Life, defence; empire sprawl, fleet power, freight capacity | updated on every write path; a debug and `--verify` full recompute asserts equality. Upkeep totals are kept in steps of 1/1024 credit, so they never drift from a recount (2026-12-23) |
| Rolling rings | 30-slot rings per series, slot-major with a running sum; market inbound rings of 64 slots | every 30-day figure is an O(1) read; the daily clear is one contiguous pass |

**Commands.** `Command` and `TickEvent` live in `view`, so `sim`, `ai`, `ui` and the replay file share one definition, serialised with `postcard` (`02 §3.7`). Every command applies at a tick boundary, so real time and turn-based behave alike. Invalid commands produce a rejection event.

**Snapshots.** `SimView` holds `Arc`s of the same tables the sim holds, grouped by change rate; panels compare `Arc` pointers to skip work. Publishes are limited to 20 a second at most and come about every two ticks (`02 §7.1`). The web build publishes the same way, from the same `Driver` (`02 §7.3`).

**Modifiers.** A modifier is `(scope, key, value, op, source, expires)`. The effective value is `base × Π(1 + mul) + Σ add`, held in a cache refolded only for dirty keys. Sources are kept so every tooltip shows the full stack (`02 §5`, `07 D36`).

**Determinism rules** (`02 §6.1`, `CLAUDE.md`). Banned in `sim` and `ai` by clippy: `std::time`, `std::fs`, `std::net`, `rand`, `HashMap` and `HashSet` iteration, `sort_unstable*`, `mul_add`, the `std` transcendental float methods (`powf`, `exp`, `ln`, `sin`, `cos`, `atan2` and the rest; `libm` is used through `fmath.rs`), and `f32::min`/`max` on possibly-NaN inputs. Sorts end with an id tiebreak. A value held between 0 and a limit that is itself worked out goes through `fmath::upto`, because `clamp` stops the game when rounding leaves the limit under 0. No fast-math or `+fma` flags are enabled. All randomness comes from PCG32 streams, one per subsystem, seeded as `splitmix64(seed ^ stream_id)`, saved with the world (`02 §6.2`). Combat draws per unit from `(seed, unit, tick)`.

**Hash and goldens.** `hash(&World)` is FNV-1a over every table's live columns, ledger scalars and rings, with NaN canonicalised (`02 §6.3`). Golden hashes for 3 seeds are committed and change only in a `sim-change:` commit.

### Threading model

| Platform | Model |
|---|---|
| Native | Two threads. The sim thread owns `World`, runs the time controller and publishes a snapshot only when something changed, every two ticks but never faster than 50 ms or slower than 500 ms. The UI thread renders and sends commands over a channel. The sim thread parks when paused, so a paused game steps nothing (`02 §7.1`). The UI's own idle cost is under "Idle cost" below. |
| Web (wasm32) | One thread. Each frame the stepper runs ticks until the speed target is met or 8 ms is spent; a 1 Hz hidden-tab timer runs with 200 ms; a Web Lock avoids Chrome's Energy Saver freeze. Web Workers with shared memory are not used (`02 §7.2`, `§8`). |

Both clocks are one `Driver` (`crates/app/src/driver.rs`). Player commands in both modes go through `pending_commands` at `World.tick`, so they are saved while paused and revocable until the next tick (`02 §8`).

**AI planning** runs once every 30 days per AI empire, AI index `e` of `N` planning on day `floor(e × 30 / N)`. The plan reads the world at the start of its tick and its commands apply on the next tick. No thread is used: when `07 D55` was decided (2026-11-13) a plan cost 15–50 µs at Medium year 150, below a pool's round trip. Budgets are counted in candidate evaluations, never in time, so a plan is lockstep-safe (`02 §9`). Plans have grown since: the dearest empire's average plan read 322 to 327 µs on 2026-12-24, with joint-12, and about a fifth less in a comparison on the second host on 2026-12-26 (`docs/08 §1`). That is still about what a worker's copy of the world and the hand-off cost, so the plans stay on the simulation's own core (`07 D346`).

### The renderer (R1)

M0 measured both backends and chose `glow` (`07 D19`, `03 §3`). R1 (track U, merged 2026-11-28, `07 D296`, `07 D231` #4) replaced it: `wgpu` through `egui-wgpu`, with WebGPU on the web and WebGL2 as the fallback, HDR targets, bloom and tone mapping, PBR glTF meshes, instancing and the 3D camera. `glow` was removed once parity was shown, within 1.3/255 mean pixel difference apart from bloom (`02 §11.1`, `crates/render/Cargo.toml`, `00-status`). Its measured costs were accepted (DESIGN, 2026-11-28):

| Measure | `glow` | `wgpu` (R1) |
|---|---|---|
| Empty shell working set | 71 MB | 117 MB; the line raised from ≤ 100 MB to ≤ 128 MB |
| Start | 0.33 s | 0.77–0.80 s |
| GPU frame at 1440p on the GTX 1060 | none recorded here | 0.72–2.04 ms over all scenes |
| Web y150 throughput, wasm-to-native ratio | 77–78% | 70% (196 ticks/s), from WebGL2's frame cost on the page's one thread; carried with the `D291` web debt (`08 §1`) |

The GPU rows and the look are on [Presentation and UI](Design-Presentation-and-ui).

**Large textures (TX0, `docs/39`).** As of 2026-12-22 the packing, the renderer's half and loading by need (ships, a colony board's ground, people's garments) are built: `tools textures` turns master images on the test host into compressed files a quarter of the size on the card, and `assets/textures/materials.json` lists the materials. No model uses them yet. The game loads only the sizes the screen can show, off the main thread and each into card memory of its own. When the budget is full it drops what is off screen, then shrinks what is on screen, the smallest first (built 2026-12-23). The budgets are 512 MB on Low and in the browser, 1 GB on Standard, 2 GB on High, and what the card has free on Very High. The models, their own small pictures and what the card draws for itself come out of the same figure, and a picture that many models wear is on the card once. Each file is compared with a list built into the game before it is used, so a damaged one or one from another version never shows; the model keeps its own small pictures, and Settings says how the pack is (built 2026-12-23).

### Multi-core (`sim::par`)

The history, in order:

1. Through M8c, an optional native `parallel` feature ran some loops on `rayon`.
2. P1 removed `rayon`, the `parallel` feature and `tools-par`: a `rayon` region cost 35–180 µs against the economy's 10–50 µs regions. A spin pool with a throttle was built, measured (4–5 ms spikes when a worker was descheduled on the loaded host) and dropped. The economy runs on one thread (`07 D51`).
3. On 2026-11-18 the owner asked for core offloading as a capability that changes speed only, never results (`07 D239`), and approved track P's scope (`07 D169`, `D240`).
4. `sim::par` merged on 2026-11-18 (P-par-0): a map over items whose results the caller applies in item order, `rayon` on native only. `det` hashes the goldens alike on pools of 1, 2, 3 and 8 threads, through `tools --threads N` and `--min-items N`, and the test `threads_change_nothing` (`00-status`). The module is `crates/sim/src/par.rs`.
5. Phase 1 (production and markets per colony) was exact but slower at Huge (a year 4.16 → 4.47 s at six threads), so it was reverted and the work stops there (`07 D261`, `00-status`). The war-storm bench found no worthwhile parallel pass either (`00-status`, P-WS).
6. As of 2026-12-21 the only references to `sim::par` outside the module are in `tools`, the app's smoke test and the det test, which set the pool; no simulation system calls it (checked by search of `crates/`). `07 D300` (2026-11-28) held threads through `sim::par` in reserve for PERF-2, "since they cut wall time, not CPU"; PERF-2 did not use them.

The rules that keep results identical (`07 D169`): fixed partitions by id range; per-item writes only, with no atomics or shared accumulators; sums in the serial order; creation and removal applied serially in id order; no RNG in a parallel body.

### Saves and replay

| Aspect | Rule | Source |
|---|---|---|
| Format | `postcard` serialisation of header, tables and rings; columns written as raw bytes | `02 §13` |
| Compression | `zstd` level 3 natively; pure-Rust `miniz_oxide` deflate on the web | `02 §13` |
| Storage | native data directory with an autosave ring of 5; web IndexedDB with `navigator.storage.persist()`, plus export and import | `02 §13` |
| Tables by name | every table dump names its table and columns (generated by `table!` and `group!`); restore matches by name; a column the save predates takes its default or the value in `serialize::DEFAULTS` (the migration as data); a table the save predates starts empty | `07 D50` |
| Registry widths | a row saved narrower than the content is widened with defaults; a wider row refuses the load | `07 D50` |
| Mods | the header carries each enabled mod's id, version and content hash in load order; a different set warns | `07 D52` |
| Version | 13 at P2's foundation, 59 on 2026-12-01, 94 on 2026-12-21, 98 on 2026-12-22, 99 to 101 on 2026-12-23, 102 on 2026-12-24. A save from version 28 or later loads (`OLDEST` in `crates/sim/src/serialize/older.rs`; `tests/det/save-v28.bin` proves it) | `02 §13` |

**Replay.** Each save carries the player's `(apply_tick, Command)` log. AI commands are not logged, because the AI re-plans deterministically. `tools replay` recreates the world and compares yearly hashes (`02 §14`).

**Tests** (`02 §14`): unit tests per system on tiny worlds; market invariants as `proptest` properties; the RTS-against-TB parity test (360 ticks against 12 turns, identical hash); save, load and replay hash checks; smoke tests native and web (new game, year 1 at speed 5, save, reload, end a turn, turn report).

### The CPU budget

Reference machine: the test host, a virtual machine with 8 logical cores of a Ryzen 5 5500 and 20 GB, Windows Server 2025, release build (`07 D32`, `08 §1`). "Web" is the same machine in Chrome, single-threaded.

**Design budgets** (`08 §1`):

| Situation | Native | Web |
|---|---|---|
| Paused, no input, sound off | 0% CPU (no wake-ups; under 50 ms in 60 s) | 0% |
| Paused, no input, with music | ≤ 1% of one core, 600 ms in 60 s | no line of its own |
| Speed 3 (4 ticks/s), Medium, year 150 | ≤ 3% of one core | ≤ 8% |
| The same in an open star system and on a colony's board | ≤ 15% of one core | not set |
| Speed 5 throughput, Medium year 150 | ≥ 1,500 ticks/s | ≥ 300 ticks/s |
| Daily tick, Medium year 150, whole economy included | ≤ 0.3 ms median, p99 ≤ 3× | ≤ 1.2 ms |
| Economy per tick (≈ 320 markets, ≈ 1,500 cohorts) | ≤ 0.15 ms | ≤ 0.6 ms |
| AI planning, one empire | ≤ 1 ms | ≤ 3 ms |
| Worst single tick, Huge (1,000 systems, 24 empires) year 300 | ≤ 12 ms and a game year ≤ 3 s, judged at the design scale (≈ 450–1,000 colonies) | ≤ 15 ms |
| Owner's ceiling: one late-game year at speed 5 on the stress profile | ≤ 15 s | none |
| Map frame CPU, Huge, all layers | ≤ 1.5 ms | ≤ 4 ms |
| UI frame, busiest screen | ≤ 2 ms | ≤ 5 ms |
| Tactical step, 100 against 100 ships, 30 Hz | ≤ 0.5 ms | ≤ 1.5 ms |
| Large-action step, 2,000 ships, 30 Hz | ≤ 1.5 ms | ≤ 4 ms |
| Ground battle day (91 hexes, 20 brigades) | ≤ 25 µs | none |
| Flight view frame data | ≤ 0.3 ms | none |
| Empty shell resident memory | ≤ 128 MB working set, raised from 100 MB for R1's `wgpu` shell (DESIGN, 2026-11-28) | none |
| Resident memory, Huge year 300 | ≤ 150 MB | ≤ 250 MB |
| Save, Huge | ≤ 300 ms | ≤ 1 s |
| Cold start to main menu | ≤ 1 s; the very first, while the graphics driver builds the game's programs, aims under 5 s: about 1.9 s on the GTX 1060, 15.4 s before (2026-12-24, corrected the day after). In the menu and after a click there, at most 33 ms of work in a frame on the dev PC and 50 on the GTX 1060: 22 to 32 ms on the dev PC but for one click of 1,401 (known fault 79); the GTX 1060 is still to be timed | ≤ 3 s after download |

The GPU rows are on [Presentation and UI](Design-Presentation-and-ui).

**Re-baselined bench lines.** Since P1, the economy row, the full tick and M9's year-150 rows take as their 1× line the single-thread median of three host runs plus 10% (the throughput floor: the median over 1.1). CI fails at 2× (below half for throughput) when the workflow runs; the bench tool applies the same rule on the host. Host background load is accepted and judged on medians (`07 D51`). The lines recorded in `08 §1`, at calibration 1.0:

| Row | Original line | Lines since (decision) |
|---|---|---|
| Economy systems, 320 colonies | 120 µs | 311 (`D51`), 392 (`D57`) |
| Full daily tick of that world | 300 µs | 574 (`D51`), 780 (`D57`) |
| Dispatcher, steady state | 80 µs (M5) | 115 (`D54`), 195 (`D57`) |
| Dispatcher, worst case | 600 µs fixed | 441 (`D57`) |
| M9 Medium year 150 tick | 300 µs | 882 (`D51`), 986 (`D82`), 1,145 (`D57`), 1,345 (`D105`), 1,546 (`D108`), 1,505 (`D151`); per colony 5.09 µs (M-BASE, `D57`), then 6.77 µs (`D291`) |
| M9 speed-5 throughput floor | 1,500 ticks/s | 1,063, 944, 794, 722, 630, 628 ticks/s (same decisions); 193,000 ticks × colonies a second (M-BASE), then 143,600 (`D291`) |
| Web throughput on M9's world (uncalibrated) | 300 ticks/s | 228 ticks/s (`D291`) |

Since M-BASE (2026-11-20) the year-150 pair is stated per colony (`08 §1`). The `D291` lines (2026-11-26) are a deliberate debt: P-DELIV's piracy fix lets about twice the freight land at year 150, and the owner chose to merge with new lines and win the cost back in PERF-D (`07 D291`, `08 §1`).

The AI plan's CI tripwire is 330 µs × calibration (`07 D346`, the owner, 2026-12-24); it was 250 (`07 D55`). It was judged on the heaviest empire's median of nine timings (`07 D110`); since 2026-11-29 the row reads its max as the median of three passes, because one pass scattered ±20% (track M's option a, DESIGN). Since 2026-12-03 the row times a year of real planning days and judges the dearest empire's mean of its 12 warm plans, with a 3% margin between trees in one session; what the game pays on a plan's first run is printed and not judged (`07 D308`). The row was over the old line from the systems of December on: 401.5 µs against 291 on 2026-12-17, 422.6 µs with the carrier rework (H2d) in, 463 to 479 against about 297 on the morning of 2026-12-24, 323 to 329 against 291 to 305 with joint-9 later that day, and 322 to 327 against 296 to 300 with joint-12 that night. Against the new line, 390 to 395 on that host, the last reading holds. The year-150 day is inside its line again with joint-12: 6.64 to 6.70 µs a colony against 6.77 (`08 §1`).

### Idle cost

A paused, idle game steps nothing and draws no frame (the test `app::frames`), with one exception of the owner's (2026-12-21): the worlds of an open system or the planet screen keep turning, for 2 to 30 frames a second, not on Low or under *Reduced Motion* (PD1; its row in `08 §1`). The main menu, which is no paused game, is the owner's other exception (MB1, 2026-12-21): until a game has been on screen, its galaxy moves at 30 frames a second, and holds still at Low, under *Reduced motion* and while minimised. It used 5.7 to 6.4% of one core on the dev PC (`08 §1`). The CPU lines of the paused game are met since 2026-12-26: about 440 ms over 60 seconds with music, 1 ms with the sound off; it was 1,858 ms the day before. At year 150 and speed 3 the native game uses 3.3% of a core on the galaxy map, still over the 3% line, 9.9% in a star system and 12.8% on a colony's board, under their 15% (`08`, `03 §3`).

### PERF-D and PERF-2

**PERF-D** (the dispatch rework, track P, `07 D291`; the owner's call of 2026-11-26) was to win back D291's cost: the year-150 row under the old 5.09 µs a colony and the web build at 300 ticks/s or more, at D291's trade volume.
- Steps 1–2 (merged 2026-11-27): the flow-row index by open addressing, spawn's one-pass sector targets and the hub-field search's cell mask; exact, det unchanged. They merged by exception to the bench rule, since the -Bench failed only main's own rows (DESIGN).
- Step 3, pooling (merged 2026-11-27, a `sim-change`): freight from another hub is pooled by hub and drawn from that hub's cheapest spoke first; 11–12% less a ship call. Bench9 read 6.68 µs a colony against the 6.77 line (`00-status`). See [Trade and logistics](Design-Trade-and-logistics).
- Result: PERF-D reached the `D291` line, not the original 5.09 µs a colony or wasm ≥ 300 (`07 D300`). The owner treated it as done on 2026-11-27 (DESIGN change log).

**PERF-2** (`07 D300`, the owner's call of 2026-11-28) merged on 2026-12-07 (`eaacab6a`). What it did:
- An exact shortcut in the trade dispatcher (steps 1 and 2b-A) and batched joins when ships are added. The world hash did not change.
- The year-150 daily tick fell from 3,908.7 to 3,319.6 µs, 15% down and under its line, at 296 ticks a second. The crisis director's month fell from 250.8 to 129.7 µs.
- Two further dispatcher steps were tried and dropped: one was exact but slower, the other saved under 20 µs.
- The year-150 line stays per colony (`DESIGN` change log, 2026-12-07).

It did not reach the original lines (5.09 µs a colony, wasm at 300 ticks/s). `07 D300`'s other half, a whole-workspace pass to shorten the code, has no record of being done.

**Huge.** The latest reading is over the line: 3.70 s a year and a 16.80 ms worst tick at speed 5 on the second test host, on a world of 1,457 colonies and 6,934 ships (2026-12-08). `07 D239` judges the Huge target at the design scale (≈ 450–1,000 colonies at year 300); the AI-only run of about 3,000 colonies is a tracked stress benchmark, not a gate. On 2026-11-22 the owner accepted the design-scale baseline of about 3.0 s a year and a 9.7 ms worst day (731 colonies) after a bisect and a profile found no cut worth 0.2 s a year or 1.5 ms (`05 M14`). The web line was measured at 409 ticks/s against 300 then (`05 M14`).

**The war storm.** The stress run forces wars on a Huge year-300 world. On 2026-12-17 it took 14.25 s for the year against the 15 s ceiling, with a worst day of 60.7 ms (combat 33.9 of it) and a median day of 37.6 ms, on 12,103 ships. The owner set the worst day's line at 75 ms that day (GitHub issue 2).

**Scaling targets** (`08 §6`): Medium 400 systems, 8 AIs, daily tick ≤ 0.3 ms, AI plan ≤ 1 ms; Large 700 systems, 16 AIs, ≤ 0.6 ms, ≤ 1.5 ms; Huge 1,000 systems, 24 AIs, ≤ 1.0 ms, ≤ 2 ms. "If a milestone misses a budget by more than 2× after algorithmic work, the fix is an algorithm, an incremental update or a stagger, never a smaller galaxy." The stress profile for the 1.0 bench is Huge, 24 empires, ≈ 1,200 colonies, ≈ 6,000 cohorts, ≈ 40,000 ships in ≈ 2,500 fleets, 20 commodities and 600 events, at ≤ 15 s a game year (`08 §6`).

### Techniques and banned patterns

Techniques (`08 §3`): daily resolution; the event heap for timers; flag sets instead of scans; struct-of-arrays columns; incremental aggregates; the dirty-key modifier cache; routes computed once at order time; bounded solvers (the trade solve capped at 6 sources per deficit, AI candidate lists capped in data); cohorts instead of individual pops; lazy generation of surfaces and anomalies; the sim decoupled from rendering; instanced map draws uploaded on change; interned strings and text formatted on change.

Banned (`08 §4`, `CLAUDE.md`):

- A system that iterates a whole table every tick to check a per-entity timer or state.
- Monthly work for all empires on one tick.
- Recomputing an aggregate that an incremental update could maintain.
- Pathfinding inside a per-tick loop.
- Nested loops over two entity tables without an index.
- Per-entity `Box`, `Rc`, `Vec` or `String` in sim tables.
- `HashMap` iteration in the sim.
- `std::time`, I/O and `rand::thread_rng` in the sim; threads outside `sim::par`.
- UI code that formats strings or sorts rows every frame.
- Repainting while paused with no input, but for an open system's turning worlds (PD1); polling timers in the UI loop.

### Benches and the remote gate

**The gate** is `tools gate`, eleven steps: format, clippy, `structure` (no new circle of modules, no file over its line cap), `datacheck`, the example mod's check, shaders, models, `nextest`, the workspace build, `det` and the web build. The web build may be skipped when a branch changes only docs, tools or tests.

**The remote gate.** Tests and benches run on the two test hosts, not the dev box: plain gates on the second test host, benches on the test host (`07 D32`, `CLAUDE.md`). `scripts/gate-remote.ps1` mirrors the working tree with robocopy, runs `tools gate` there over WinRM and streams the log to `target/gate-remote.log`. Only that log claims a criterion or supplies a bench row.

| Switch | Effect |
|---|---|
| `-Bench` | also runs `tools bench`, then `tools smoke` (native and web) and `tools balance`, failing on a smoke failure or an expansion box (`07 D86`, `D170`) |
| `-Track <name>` | mirrors into a folder on the host, so concurrent tracks gate apart. One build runs per host at a time, held by a host-wide mutex |
| `-Quick` | the checks, tests and `det` only; never a merge gate |

Files whose content changed are written with the host's clock so cargo cannot reuse a stale artifact (`07 D107`). `scripts/host-run.ps1` runs ad-hoc host jobs under the same mutex.

**Measurement** (`08 §5`): `tools bench` runs the reference seeds after a calibration loop and prints every row against its 1× line, failing at 2×; `tools huge` measures Huge year 300 (`--colonies N` caps colonies for the design-scale row, `07 D263`); `tools bench --stress` runs the war storm on a cached Huge year-300 world (`07 D262`); one criterion bench (`crates/sim/benches/step.rs`); Tracy behind the `profiling` feature and puffin on F12; an idle test, run by hand, of the CPU over 60 paused seconds. GPU rows come from `space-sim --gpu-bench` and no gate enforces them (`08 §1`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Rust, daily tick | The economy resolves every tick at 1/30 of 30-day rates; AI planning is the only staggered periodic job | 2026-11-01 | `00-status` pass 6 |
| Backend measured | `glow` chosen over `wgpu` by the M0 measurement (later reversed for the presentation pass, see [Presentation and UI](Design-Presentation-and-ui)) | 2026-11-01 | `07 D19`, `03 §3` |
| `wgpu` | `wgpu` for the presentation pass | 2026-11-16 | `07 D231` |
| Testing host | Gates and benches run on the test host through `gate-remote.ps1` over WinRM | 2026-11-02 | `07 D32` |
| Architecture for performance and modding | Performance from architecture; per-colony markets kept; AI planning off the tick (M9); three concurrent tracks after M8c, each in its own worktree and host folder | 2026-11-13 | `07 D49` |
| Saves by name | Tables and columns restore by name, `serialize::DEFAULTS` as the migration list, save v13; only the previous version loads until 1.0 | 2026-11-13 | `07 D50` |
| P1 scope | Exact single-thread rework; snapping and lazy settling dropped; `rayon` and the spin pool dropped; bench lines re-baselined to host medians plus 10%, CI at 2×; 15 s per late-game year stays the hard guard. Replaced the earlier native `parallel` feature of `02 §6.4` | 2026-11-13 | `07 D51` |
| AI planning inline | Plans run between ticks with no thread; 250 µs tripwire, 330 since 2026-12-24 | 2026-11-13, 2026-12-24 | `07 D55`, `D346` |
| Huge judged at the design scale | 3 s a year and 12 ms worst tick at ≈ 450–1,000 colonies; the 3,000-colony run is a stress benchmark. Replaced the earlier ≤ 4 ms and ≤ 2 s Huge lines (`D234` before it) | 2026-11-18 | `07 D239`, `D263` |
| Core offloading | Threads only through `sim::par` (fixed partitions, ordered merges); det must hash the same single- and multi-threaded; the native client is the real target and the web stays single-threaded; a Cores setting (Auto, 1, or 2 up to cores − 1, capped at 8; Auto = min(cores − 1, 6) at 4+ cores) | 2026-11-18 | `07 D240` |
| Phase 1 reverted | Production and markets in parallel were slower at Huge; the harness stays with no caller; the Cores setting waits for a pass that pays | 2026-11-18 | `07 D261`, `DESIGN.md` change log |
| Huge baseline accepted | About 3.0 s a year and a 9.7 ms worst day at 731 colonies | 2026-11-22 | `05 M14` |
| D291's CPU lines | Merge the piracy fix with new year-150 lines (6.77 µs a colony, 143,600 ticks × colonies, wasm 228 ticks/s) as a deliberate debt; win it back in PERF-D | 2026-11-26 | `07 D291`, `08 §1` |
| Track U and R1 | The UI/UX pass moved ahead of the MVP on track U, starting with A1 and R1 (`wgpu` replaces `glow`) | 2026-11-28 | `07 D296` |
| R1's costs accepted | The shell line raised to ≤ 128 MB working set; the GTX 1060's frame line stays at 1440p; `wgpu`'s automatic backend pick | 2026-11-28 | DESIGN, `07 D231` |
| PERF-2 | A second performance pass plus a code-shortening pass, after the systems are final (at least after D290b), aimed at the original lines | 2026-11-28; merged 2026-12-07, the code-shortening pass not done | `07 D300` |
| AI-plan row | The max read as the median of three passes; since 2026-12-03 the dearest empire's average over a year of planning days | 2026-11-29, 2026-12-03 | DESIGN (track M), `07 D308` |
| War storm's worst day | A line of 75 ms, the year still 15 s | 2026-12-17 | GitHub issue 2 |
| Texture memory | Low and browser 512 MB, Standard 1 GB, High 2 GB, Very High as high as it can go | 2026-12-21 | `DESIGN` change log |

## Not yet built or still open

- **The code-shortening pass** (`07 D300`) has no record of being done.
- **Rows over their lines:** the AI plan (issue 3), Huge at year 300, idle CPU and speed-3 CPU. The original year-150 line (5.09 µs a colony) and the web build at 300 ticks/s are not met.
- **The Cores setting** (`07 D240`) is not built; it waits for a parallel pass that pays (`07 D261`). No simulation system calls `sim::par`.
- **Further parallel phases** (jobs, growth and happiness; the migration refreshes; per-empire dispatch) are scoped in `07 D169` and not built.
- **Threaded web build:** out of scope; it would need COOP/COEP, `SharedArrayBuffer` and a nightly `-Zbuild-std` build (`07 D169`).
- **The stress profile assertion** at ≤ 15 s per year is M23's (`08 §6`).
- **Other platforms' determinism:** the GitHub workflow that compared Linux, macOS and wasm32 has been switched off since 2026-11-17 (`03 §8`), so only Windows is checked.
- **Multiplayer:** lockstep multiplayer is post-1.0 (`SPEC.md §4`).

## Sources

- SPEC.md, scope tiers
- CLAUDE.md
- 02 Architecture: crate layout, simulation core, determinism, threading, time controllers, save and load, replay and testing
- 03 Tech stack: tools crate, CI
- 04 Blockers and risks
- 05 Milestones (P1, P2, M14)
- 08 CPU budget: budgets, banned patterns, measurement, scaling targets
- 07 Decisions: `D19`, `D32`, `D49`, `D50`, `D51`, `D55`, `D57`, `D110`, `D169`, `D231`, `D239`, `D240`, `D261`, `D263`, `D291`, `D296`, `D300`
- 03 Tech stack §3 (the backend, re-measured for R1)
- 18 Presentation and UI and 23 The UI/UX pass (R1)
- 00 Status
- DESIGN tracker
- `Cargo.toml`, `crates/sim/src/par.rs`, `crates/render/Cargo.toml`, `scripts/gate-remote.ps1`

## Related pages

- [Performance: goals, decisions and caveats](Engineering-Performance)
- [Testing and benchmarking](Engineering-Testing-and-benchmarking)
- [Overview](Overview)
- [Time and modes](Design-Time-and-modes)
- [Modding and data](Design-Modding-and-data)
- [Presentation and UI](Design-Presentation-and-ui)
- [Roadmap and status](Design-Roadmap-and-status)
- [Economy and resources](Design-Economy-and-resources)
- [Trade and logistics](Design-Trade-and-logistics)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [AI and victory](Design-Ai-and-victory)
- [Combat](Design-Combat)


---

# Modding and data

**Status:** built, as of 2026-12-21. Data registries and saves by name in P2 step 1, the mod system and schema validation in P2 step 3, web zip import in M13; the launcher's Mods screen on 2026-12-07; the great works' registry cap raised to 128 in D277 O1 (2026-11-27); species skins as data in U1 (2026-11-28); WebAssembly code mods are designed for 1.0.

All game content (commodities, jobs, buildings, techs, hulls, events, AI weights and the rest) is JSON validated against schemas and interned to dense indices at load, so the engine names almost no content in code. A mod is a folder of JSON that adds, replaces, patches or removes records by id; the merged set is validated as one, and saves record which mods were loaded. The goal, set by the owner, is a game as moddable as its reference games, with less code and no lost function (`07 D49`).

## How it works

### Content as JSON

- Content lives in `data/content/`, one file per kind (`02 §15`, `06`). The files on disk on 2026-12-21: `ai.json`, `battle_fx.json`, `bodies.json`, `bodyplans.json`, `buildings.json`, `colonies.json`, `commodities.json`, `constructions.json`, `districts.json`, `economy.json`, `exploration.json`, `galaxy.json`, `genes.json`, `government.json`, `hulls.json`, `institutions.json`, `jobs.json`, `megastructures.json`, `narrative.json`, `persona.json`, `policies.json`, `species.json`, `starbases.json`, `stars.json`, `strata.json`, `surface.json`, `techs.json`, `tutorial.json`, `weapons.json`, plus the `events/` and `strings/` folders. `institutions.json` replaced `traditions.json` on 2026-12-01, when D282 I1 turned the traditions into twelve institution trees (`07 D282`).
- Presentation data outside `data/content/`: `assets/ui/skins.json`, the species skins (U1, merged 2026-11-28, with a contrast check in `datacheck`; `00-status`), and `assets/models/models.json`, the glTF model manifest that `tools models` checks in the gate (A1, merged 2026-11-28). A mod cannot patch these: `data::mods::layer` takes only the files under `data/content/`.
- `data/pace.json`, beside `data/content/`, gives each time key its class, so a longer game paces it (`07 D322`, `docs/33`). `datacheck` refuses a time key without a class.
- Ids are `snake_case` strings unique within their kind. Cross-references use ids and resolve to indices at load (`06`).
- **All rates in content are per 30 days** (outputs, inputs, upkeep, baskets, decay). The registry divides them by 30 when it builds the daily tables (`06`).
- Every numeric modifier goes through the modifier system with a key from the key registry (`06 §10`). Text lives in `strings/en.json` keyed `kind.id.field`, with placeholders `{planet}`, `{empire}`, `{leader}`, `{n}` (`06 §13`).
- Content is embedded in the binary (`02 §15`).
- `commodities.json` holds 17 commodities (the E1 resource model; see [Economy and resources](Design-Economy-and-resources)).

### Schemas and validation

- `serde` structs with `schemars` derives in the `data` crate are the single source of truth. `tools datacheck` emits `data/schema/*.schema.json`, which give editor autocompletion and serve as the modders' documentation (`03 §7`, `07 D53`).
- **`data::schema`** is a small validator in `data` (about 150 lines) covering only the keywords schemars emits. It runs first in `Content::parse`, so every load is checked the same way: base or modded, native or web, the app, the tests and datacheck. The `jsonschema` crate was rejected because it would have checked datacheck only and pulled a large dependency tree into `tools` (`07 D53`).
- Twenty single-field rules moved from hand-written checks onto `#[schemars(..)]` attributes: weights, build days, speeds and sizes, elasticity, the trade band and days, rings, the surface's ring counts, starbase sizes, survey levels, tech tiers, weapon-slot counts and the stance registry's size. `check` keeps references and cross-field and cross-file rules (`07 D53`).
- **Errors** name the file, the path with the record's id, and the mods that touched the file (`07 D53`).

**What `datacheck` enforces** (`06 §16`, abridged):

| Area | Rule |
|---|---|
| References | unknown modifier keys, unknown ids in any reference, duplicate ids fail |
| Registries | every registry between 1 and its cap; each commodity role on exactly one commodity; one crew job; one `constructions.json` row per construction kind |
| Starting layout | every starting district on an eligible hex, adjacency 0, every district served |
| Techs | every tech reachable from tier 0 |
| Economy | a commodity with a consumer but no producer is an error |
| Events | events without a trigger, options without effects and without `defaultOption`, missing strings fail |
| Stars | a star's light far from the rule for its real luminosity warns (the only warning) |
| AI | exactly five personalities |

### Registries with caps

The hard-coded kinds became data registries (`12 §3`, `07 D50`): commodities, strata, job kinds, construction kinds, building kinds, district kinds, hull classes, fleet stances, modifier keys, deep factions and gear. At load each registry assigns dense indices in load order; the sim uses the indices and content refers by string id. Rules with behaviour attach to kinds through flags in the data (for example a construction kind's `drawsFrom`), not through `match` on a constant.

**Caps** are validation limits checked by `datacheck` (`07 D50`):

| Registry | Cap |
|---|---|
| Commodities | 32 |
| Strata | 8 |
| Jobs | 32 (the fill's job mask is a `u32`) |
| Districts | 16 (a colony kind's district mask is a `u16`) |
| Policies | 16 |
| Buildings | 126 (the hexes' building bit) |
| Hulls and stances | 255 |
| Great works (`megastructures.json`) | 128, doubled from 64 by the owner's call in `07 D277` and built in D277 O1 on 2026-11-27 (`data::structures::STRUCTURES`; the new-game switch per work became a `u128`, which old save headers still decode) |
| Institution trees | 16, room for mods' trees without a save bump (`Ledgers::inst_held` is `[u16; 16]`; the spec session's call, 2026-12-01) |
| Persona backgrounds, birthrights and traits | 250 each (M15d, 2026-12-01; traits 2026-12-22) |
| Techs | 512 (`07 D278`) |

Table rows are as wide as the content's counts, not the caps: the first build sized rows to the caps and the economy row rose 13–15% on the host, so a registry-backed column became a `Row<T, W>` whose width is fixed per world (`07 D50`).

**Content that fills engine roles** (`06`, `07 D50`, `D54`):

- a commodity's `role` (`food`, `goods`, `luxury`, `fuel`, `alloy`, `energy`, `battery`, `cell`), each role on exactly one commodity;
- a job's `crew: true` (the one starbase crew job);
- `strata.json`, lowest stratum first, each `{ id, income, happinessWeight, extraLuxury?, basket }`;
- `constructions.json`, one row per engine construction kind (`ship`, `station`, `found`, `upgrade`, `district`, `building`, `habitat`, `clear`, `army`, `corridor`, `structure`, `outpost`, `restore`, `tier`, `section`, `implement`, `refit`) with `drawsFrom`, `yardRate`, `yardSlot`, `demandFloor`, `lapsesOnConquest`;
- each `colonies.json` kind's `role` (`surface`, `domed`, `habitat`, `starbase`), a designation's `home: true`, `economy.json`'s `governor.freightBuilding`, `qolBuilding` and `capacity`;
- `ai.json`'s producer table, warship order and input, admin buildings, idle stance and pact settings, checked by `ai::parse`.

What still names ids in code: the dev staging helpers for the bench and the screenshots, and tests (`07 D54`).

### The event and effect grammar

Events are compiled at load into an enum tree interpreted over `(world, scope)`, with no closures or boxed trait objects per event; trigger buckets index events by trigger kind (`02 §10`). The grammar (`06 §11`):

- **Triggers** (13, `crates/data/src/events.rs`): `on_survey`, `on_project_complete`, `on_colonize`, `on_hex_survey`, `on_daily_mtth` (with `mtthDays`, rolled with `p_day = 1 − 2^(−1/mtthDays)`), `on_contact`, `on_tech`, `on_era`, `on_leader_death`, `on_battle_end`, `on_hyperspace`, `on_conquer`, `on_fired`. No trigger may depend on which clock is active.
- **Conditions**, as built: `all`, `any`, `not`, `flag`, `projectKind`, `stat` comparisons, `feature`, `random`, `star`, `dig`, `bodyClass`, `path` and `tie`. There are no scope switches and no Rust predicates.
- **Words explained:** an event may list the game's own words its text uses in `terms`; the string `term.<id>` gives each one's meaning, and `datacheck` refuses a missing one.
- **Effects**, as built: `ledger`, `purse`, `stock`, `modifier`, `flag`, `event` (with `delayDays`), `situation`, `partisans`, `secede`, `leader`, `clue`, `fleet`, `reveal`, `tech`, `tribute`, `hex`, `opinion` and `weighted` branches.

Events with options interrupt unless hidden; turn-based mode defers them to the turn report. Unanswered events take their default option after `timeoutDays` in both clocks (`02 §10`). Situations, leaders and archaeology are data in `narrative.json` (`06 §12`, `07 D85`, `D97`); species are in `species.json`.

### Folder mods with patches

**Layout** (`12 §2`):

```
mods/<id>/mod.json           { id, name, version, gameVersion, dependsOn[], loadAfter[], files[] }
mods/<id>/content/...        same tree as data/content/
mods/<id>/strings/<lang>.json
mods/<id>/assets/
mods/<id>/CREDITS.md
```

`files` lists the mod's files explicitly; it is not a glob. The same manifest reads from a folder and from a web zip, and the content hash is over exactly those files (`07 D52`).

**Operations per record, keyed by `id`** (`12 §2`, `06 §14`):

| Record in the mod | Effect |
|---|---|
| A new id | adds a record |
| `"$replace": true` | replaces the record |
| Any other object for an existing id | merge patch with RFC 7386 semantics: `null` removes a field, arrays replace |
| `"$remove": true` | deletes the record; refused while any file still names the id as a string value |

Records keyed by `id` merge in any array of records, not only at a file's top level, so a mod adds a hull inside `hulls.json`'s `hulls` without restating the file. An array without ids replaces. The `$remove` check is textual, so an unrelated field holding the same string also counts (`07 D52`).

**Load order** is resolved from the dependencies, then `loadAfter`, then the mod id. It is a pure function of the enabled set, so every machine merges identically (`12 §2`).

**Layering, not a second loader.** `data::mods::layer` merges a mod's JSON into the base files' JSON in load order before parsing, so the sim, the schemas and `check` see one content set (`07 D52`).

**One installed set per process.** `data::base()` returns the embedded files with the installed mods, installed before anything reads the content. The native app takes `--mod <dir>` (repeatable) and the `mods` folder beside the saves. The front screen's Mods screen switches each folder entry on or off for the next start (`mods_off=` in `settings.txt`; the launcher, 2026-12-07). `ai.json` is among the layered files, so a mod can retune the AI (`07 D52`).

**Web.** The web build imports a mod as a zip through a file picker. `Mod::from_zip` reads a zipped mod folder as the folder, with the same hash. Zips are stored in IndexedDB as `mod:<id>` and installed at the next start, because the content is fixed per process (`07 D95`, `05 M13`). A failed load names the mod difference (`05 M13`).

**Assets.** The sprite manifest maps hull, station and structure ids to atlas rectangles, so a mod adds a sprite by adding a row (`07 D76`). A body class names its planet look and atmosphere in `bodies.json`, so a mod's class picks a look (`07 D83`).

**Tooling.** `tools mod new <id>` scaffolds a mod. `tools mod check <dir>` layers the mod and the sibling folders it depends on, runs datacheck, plays a Tiny game for 400 days, saves, checks the header's mod list, reloads with the same hash and plays 100 more days. The gate runs it on `mods/example` (`07 D52`). Mods carry their own `CREDITS.md`, and the credits screen lists each installed mod's file (`12 §2`).

**The example mod.** `mods/example` ("Example: the spice trade", version 0.1.0) patches `commodities.json`, `strata.json`, `jobs.json`, `hulls.json`, `events/anomalies.json` and `techs.json` and adds strings. Its commodity appears in the markets matrix with no panel code (`07 D54`).

**Generic panels.** The screens build their rows from the registries (the markets matrix over the commodities, research over the techs, buildings, jobs and designs over their content), and `ui::rows` is the shared row list, so a new content kind appears without new panel code (`07 D54`).

### Saves keyed by name

- Every table dump names its table and each column, generated by `table!` and `group!`. Restore finds both by name (`07 D50`).
- A column the save predates takes its type's default, or the value `serialize::DEFAULTS` lists for it: the migration as data. A table the save predates starts empty.
- A registry row saved narrower than the content (the content gained entries) is widened with defaults. A row wider than the content refuses the load. This is why a save made with a mod's extra commodity is refused once the mod is removed (`05 M13`).
- A save carries the events' names since save 101, so an event added anywhere in the list, or by a mod, leaves older saves right. Other lists still take new rows at the end; `06 §15` says which list a save keeps by its place.
- The save header carries `(id, version, content hash)` per enabled mod in load order (save version 16). A load with a different set warns in the status line with both differences and loads anyway (`07 D52`).
- Old saves were pruned for MVP: the v2–v11 migration chain, its fixtures and the repairs only it called were deleted (`07 D50`). The rule was then that only the previous version loads; restoring by name made more affordable, and today **a save from version 28 on loads** (`OLDEST` in `crates/sim/src/serialize/older.rs`, proven by `tests/det/save-v28.bin`). From 1.0, every release keeps its migrations for good (`12 §1`).
- The save version is 107 since 2026-12-24. It moves with each merge that adds saved state; most new columns take their default and need no code. Version 58 (D282 I1) converts a save's adopted M7 traditions to the new institutions on load (`07 D282`).

### Renamed ids (`07 D318`)

On 2026-12-05 the owner replaced about 40 names taken from reference games, and their ids, before any save or outside mod existed. Content order is unchanged, so no save bump; there is no alias table. The convention behind the new names is in `07 D318`.

| Kind | Old id | New id | Old name | New name |
|---|---|---|---|---|
| civic | `agrarian_idyll` | `yeoman_worlds` | Agrarian Idyll | Yeoman Worlds |
| civic | `aristocratic_elite` | `old_families` | Aristocratic Elite | Old Families |
| civic | `beacon_of_liberty` | `open_society` | Beacon of Liberty | Open Society |
| civic | `citizen_service` | `service_franchise` | Citizen Service | Service Franchise |
| civic | `distinguished_admiralty` | `admiralty_board` | Distinguished Admiralty | Admiralty Board |
| civic | `efficient_bureaucracy` | `lean_ministries` | Efficient Bureaucracy | Lean Ministries |
| civic | `exalted_priesthood` | `priestly_estate` | Exalted Priesthood | Priestly Estate |
| civic | `functional_architecture` | `compact_building` | Functional Architecture | Compact Building |
| civic | `idealistic_foundation` | `founders_ideals` | Idealistic Foundation | Founders' Ideals |
| civic | `inward_perfection` | `hermit_state` | Inward Perfection | Hermit State |
| civic | `masterful_crafters` | `artisan_halls` | Masterful Crafters | Artisan Halls |
| civic | `nationalistic_zeal` | `flag_and_drum` | Nationalistic Zeal | Flag and Drum |
| civic | `free_haven` | `open_harbour` | Free Haven | Open Harbour |
| civic | `pleasure_seekers` | `festival_culture` | Pleasure Seekers | Festival Culture |
| civic | `byzantine_bureaucracy` | `rites_and_offices` | Byzantine Bureaucracy | Rites and Offices |
| civic | `shadow_council` | `inner_circle` | Shadow Council | Inner Circle |
| civic | `warrior_culture` | `martial_code` | Warrior Culture | Martial Code |
| laurel (`institutions.json` `ascension`) | `technological_ascendancy` | `age_of_inquiry` | Technological Ascendancy | Age of Inquiry |
| laurel | `interstellar_dominion` | `long_reach` | Interstellar Dominion | Long Reach |
| laurel | `one_vision` | `common_purpose` | One Vision | Common Purpose |
| ethic | `xenophile` | `cosmopolitan` | Xenophile | Cosmopolitan |
| ethic | `xenophobe` | `nativist` | Xenophobe | Nativist |
| ethic | `materialist` | `rationalist` | Materialist | Rationalist |
| ethic | `spiritualist` | `devout` | Spiritualist | Devout |
| starbase size | `starhold` | `keep` | Starhold | Keep |
| building | `holo_theatre` | `light_theatre` | Holo-Theatre | Light Theatre |
| designation | `forge` | `foundry` | Forge World | Foundry World |
| designation | `agri` | `farm` | Agri World | Farm World |
| species trait | `rapid_breeders` | `prolific` | Rapid Breeders | Prolific |
| component | `particle_lance` | `particle_beam` | Particle Lance | Particle Beam |
| tech | `battlenet_command` | `battlespace_command` | Battlenet Command | Battlespace Command |
| tech | `living_metal` | `programmable_matter` | Living Metal | Programmable Matter |
| tech category | `voidcraft` | `spacecraft` | Voidcraft | Spacecraft |
| tech category | `field_manipulation` | `field_physics` | Field Manipulation | Field Physics |
| leader background | `void_born` (and the events `origin_void_born`, `origin_void_born_2`) | `ship_born` (`origin_ship_born`, `origin_ship_born_2`) | Void-Born | Ship-Born |
| difficulty | `cadet`, `captain`, `admiral`, `grand_admiral` | `gentle`, `steady`, `hard`, `ruthless` | Cadet, Captain, Admiral, Grand Admiral | Gentle, Steady, Hard, Ruthless |

Modifier keys built from these ids follow them: `research.speed.voidcraft` is now `research.speed.spacecraft`, and `research.speed.field_manipulation` is now `research.speed.field_physics`. The war goal End Threat (`diplo::END_THREAT`, index 5) is Disarm (`diplo::DISARM`). Its content key is still `goal.5.name`.

### WebAssembly code mods (designed, 1.0)

- **MVP:** everything moddable is data plus the event and effect grammar: events, conditions, effects, modifiers, AI weights (`12 §1`).
- **1.0:** sandboxed, deterministic WebAssembly code mods with fuel metering, hooked at fixed points (the planning day, events, UI panels), the same on native and web (`12 §1`, `07 D49`).

### Ground content and its editor (designed, not built)

The 3D ground work's data path is designed and not built (`07 D294`, the owner's calls of 2026-11-28); the owner placed the work after release (`DESIGN` change log, 2026-12-04). G3D-9 A: Blender for meshes and set pieces and an in-game `egui` developer editor for rules, placement and previews, both writing `datacheck`-validated, mod-patchable JSON. G3D-10 A: ground presentation files stay outside the content hash, so changing them does not change a save's mod hash. See [Ground exploration in 3D](Design-Ground-exploration).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Load order | A save's load sets up the hyperspace grid before structures are indexed, as a new world does, so late saves with cell works load and raid pressure is recounted on the real depth field | 2026-12-05 | `DESIGN.md` 2026-12-05, track M |
| Mod format | Folders with patches: a manifest with load order; add, replace, merge-patch or remove by id; strings and assets by path; the merged set validated; mod hashes in saves | 2026-11-13 | `07 D49`, `12 §1` |
| Code mods | Data and the grammar in MVP; sandboxed deterministic WebAssembly in 1.0. Replaced `SPEC.md §4`'s placement of scripted mods (WASM or Lua) in post-1.0 | 2026-11-13 | `07 D49` |
| Core kinds | Data registries with caps (commodities up to 32, strata up to 8) | 2026-11-13 | `07 D49` |
| Old saves | Pruned until 1.0 (the previous version only; since relaxed to version 28 and later); from 1.0 every release keeps its migrations | 2026-11-13 | `07 D49`, `12 §1` |
| Rows as wide as the content | Caps are validation limits; table rows follow the content's counts, since cap-wide rows cost the economy row 13–15%. Replaced `12 §1`'s "arrays sized to the cap" | 2026-11-13 | `07 D50` |
| Saves by name | Tables and columns restore by name; `serialize::DEFAULTS` is the migration list; save version 13 | 2026-11-13 | `07 D50` |
| Layering | A mod's JSON merges into the base JSON before parsing; ids merge in any array; `files` listed, not globbed; one installed set per process; mod list in the save header (v16) | 2026-11-14 | `07 D52` |
| `$remove` | Built as `"$remove": true`. Replaced `06 §14`'s earlier `"$delete": true` | 2026-11-14 | `06 §14`, `07 D52` |
| Schema validation | A small in-tree validator run on every load; twenty single-field rules moved onto the types | 2026-11-14 | `07 D53` |
| Hot reload and coverage | Cut | 2026-11-14 | `07 D54` |
| Web zip import | Moved from P2 to M13; built with IndexedDB storage and install at next start | 2026-11-14 | `07 D54`, `D95` |
| Great works cap | "Double the registry cap and start with 64": the works registry holds up to 128 | 2026-11-22 (the owner); built 2026-11-27 | `07 D277` |
| Ground editor and hash | Hybrid Blender plus in-game editor writing mod-patchable JSON; ground presentation files outside the content hash | 2026-11-28 | `07 D294` G3D-9, G3D-10 |

## Not yet built or still open

- **WebAssembly code mods** with fuel metering and fixed hooks (1.0, `12 §1`).
- **Multiplayer's refusal** to start with a different mod set (1.0, `12 §2`).
- **Hot reload** of content in dev builds: cut (`07 D54`).
- **What is left of M21** ("pack manifest, load order, override rules, in-game pack manager, mod validation UI", `05`'s 1.0 table): the native Mods screen switches mods on and off and says which cannot load (2026-12-07). Installing or removing a mod there, and changing the load order by hand, are not built.
- **A mods list on the web:** the browser imports a zip and keeps it; no screen there lists or removes one.
- **Content still named in code:** the dev staging helpers for the bench and screenshots, and tests (`07 D54`).
- **Species and empire skins.** Species skins exist as data in `assets/ui/skins.json` since U1 (2026-11-28). Panel frames as moddable data, from the presentation pass, are not recorded as built in the sources read (see [Presentation and UI](Design-Presentation-and-ui)).

## Discrepancies noted

- **M21's scope against P2.** The 1.0 table in `05` describes M21 "Modding data packs" as "pack manifest, load order, override rules, in-game pack manager, mod validation UI" at 1.2k lines, while `07 D52` records the manifest, load order and override rules as built in P2. It is not recorded whether M21 is reduced to what is left.
- **Which saves load.** `07 D49` and `D50` keep only the previous save version until 1.0. The code loads version 28 and later. No decision found records the wider rule.

## Sources

- SPEC.md, scope tiers
- 02 Architecture: content pipeline, save and load, event engine
- 03 Tech stack: content tooling
- 05 Milestones (P2, M13, the 1.0 table)
- 06 Data schemas: modifier keys, event, pack manifest
- 12 Modding: the owner's calls, the mod system, registries, simplicity
- 07 Decisions: `D49`, `D50`, `D52`, `D53`, `D54`, `D76`, `D83`, `D95`, `D277`, `D278`, `D282`, `D294`
- DESIGN tracker; 00 Status (U1, A1, M15d, D282 I1); daily summaries
- `data/content/`, `data/schema/`, `mods/example/mod.json`, `assets/ui/skins.json`, `assets/models/models.json`, `crates/data/src/structures.rs`

## Related pages

- [Overview](Overview)
- [Ground exploration in 3D](Design-Ground-exploration)
- [Architecture and performance](Design-Architecture-and-performance)
- [Presentation and UI](Design-Presentation-and-ui)
- [Roadmap and status](Design-Roadmap-and-status)
- [Economy and resources](Design-Economy-and-resources)
- [Events and crises](Design-Events-and-crises)
- [Ships and fleets](Design-Ships-and-fleets)
- [AI and victory](Design-Ai-and-victory)


---

# Presentation and UI

**Status:** mostly built, as of 2026-12-21 (version 0.3.4). The look of the first builds (G1 to G4) has been replaced step by step since 2026-11-28 by track U and the tracks beside it. `docs/23` is the living record: its status table lists each phase, and its §8 describes what each merge built.

- **Built:** the `wgpu` renderer, the Astrolabe look, the five layers, every console in the new language, live stars and skies, 3D hyperspace and real space, battles in 3D, colonies as 3D hexes, the character creator for the persona, the tutorial, the 32-track soundtrack and the main menu's theme.
- **Not built:** rendered backdrops and illustrated events (UF4), a UI sound kit (UF5), most of learnability (UL), the scripted first hour (U3), and live portraits. The full list is under "Not yet built or still open".
- **In work, not on `main`:** nebulae (PD2), painted hulls and people's new clothes (TX1, TX3) (`DESIGN.md`).

The presentation is everything the player sees and hears: the galaxy and system maps, ships, planets and surfaces, the egui screens, sound and music. The G1–G4 look paid for quality offline or once (Blender-rendered lit sprites, GPU-generated planets baked on first view), so each frame cost a few texture fetches per pixel. Lit 3D models, bloom and live stars were added on top of it. A paused, idle game draws nothing. On 2026-11-16 the owner asked for a more immersive, release-like look in the spirit of the reference games, spending performance headroom (`07 D231`). On 2026-11-28 she moved that pass ahead of the MVP onto its own track U, with the Astrolabe look over the command deck (`07 D296`). On 2026-11-29 she set its game-feel direction, "imagery and material over ornament" (`07 D304`).

## How it works

### Renderer and backend

- **Shell.** `eframe` provides the window, input, graphics context and frame loop on native and web (`02 §11.1`).
- **Backend.** `wgpu` through `egui-wgpu`, with a WebGL2 fallback, since R1 (track U, merged 2026-11-28): HDR targets, bloom and tone mapping, PBR glTF meshes, instancing and a 3D camera. R1 matched the `glow` look within 1.3/255 mean pixel difference apart from bloom; GPU frames at 1440p on the GTX 1060 measured 0.72–2.04 ms; the shell uses a 117 MB working set and starts in 0.77–0.80 s (the line raised to ≤ 128 MB); +1,533 Rust lines, and 675 lines of WGSL against 451 of GLSL (`00-status`, 2026-11-28). Before R1 the backend was `glow` (OpenGL 3.3 / WebGL2), chosen by the M0 measurement: 76 MB resident and a 0.30 s cold start, against 165–215 MB and 0.78–1.26 s for `wgpu`, which also failed the idle test then (`03 §3`); the owner reversed that choice for the presentation pass (`07 D231` #4).
- **The `Backend` trait** in `render` began with six calls (`upload_instances`, `draw_layer`, `upload_texture`, `set_viewport`, `begin`, `end`). G1 added `bake_background` (`07 D42`) and G3 added `bake_planet` (`07 D83`), so a backend is still one file. It has grown since with R1's meshes, models and 3D camera and CC1's characters, to 14 calls (`render::backend`).
- **WebGL2 limits.** All pipelines use only vertex and instance buffers, uniforms of 16 KiB or less and textures, the intersection of OpenGL 3.3 and WebGL2 (`02 §11.2`, `10 §5`).
- **Repaint on demand.** The UI requests a frame when a new snapshot arrives, on input, and during animations; otherwise no frames are produced. A paused game with no pointer movement renders nothing (`02 §11.1`), proved by `app::frames` (`00-status`, G1), but for the turning worlds of an open system or the planet screen (PD1, the owner's exception, 2026-12-21; `docs/08`).
- **Shaders.** Under G1 the GLSL sources lived in `crates/render/src/shaders` and `tools shaders` validated them for `#version 330 core` and `300 es` (`07 D42`). Since R1 the shaders are WGSL (`crates/render/src/shaders`), and `tools shaders` validates each one, for WebGL2 as well.

### Graphics by element

| Element | As built | Source |
|---|---|---|
| Galaxy background | G1: fBm nebula and star field baked once per galaxy on the GPU into a tileable texture; parallax 0.3 px per world unit of camera travel. Since UF2b (2026-12-01) the galaxy layer also draws a painted galaxy baked once per world from the systems' own density (see "The galaxy's look" below). A system's own view shows the real stars around it instead, by their distance and brightness (SP2, 2026-12-16). The painting's own field stars are soft dots of many sizes since PD2 (2026-12-21) | `07 D42`, `D306` |
| Stars | **In a system** (and in real space): a turning sphere with its surface, limb and corona, coloured by its temperature; binaries, neutron stars, pulsars and black holes have their own looks (AN2 and AN2b, 2026-12-09). Low keeps a flat disc. **On the galaxy map:** a limb-darkened disc with a glow and corona, in its real colour (AN3). Its glow is `30 + 26 × (blue − ½ red)` pixels, held to 24–56, and home systems are larger. The living sky (AN5) adds eclipses, flares, novae and distant supernovae, except on Low and under *Reduced Motion*. The corona turns only on High | `07 D42`, `docs/23 §8` |
| Territory | The centroid dual of a Delaunay triangulation over the systems plus unowned fill points; borders drawn from an edge distance in the fragment shader; re-meshed only when a claim the player sees changes | `07 D42` |
| Hyperspace layer | One texel per cell on a `TEX` quad, re-uploaded when the month or a corridor changes: clouds violet, storms amber, corridors cyan, the deep darker; fleet routes as lines. The flight view draws hyperspace as a 3D place of its own (`docs/42`, 2026-12-22; see [Flight view](Design-Flight-view)) | `02 §11.2` |
| Ships, stations, structures | Blender Cycles renders each design from straight above into albedo and normal-with-emissive atlases; the shader lights the quad from the system's star, in the star's colour (from the upper left on the galaxy map). Two instances per ship: a `GLYPH` (the class arrowhead below 18 px on screen) and the lit `SPRITE`; LOD decided in the shader. 150 sprites in six lineages. Since then a ship is a lit 3D model on the Fleets and Designer consoles (R3a), in the flight view (HS1), in real space (RS3a) and in battles (BS1); 18 hulls, six classes in three shapes, with a part on each mount of the fitting. Since 2026-12-22 warships are models in the system view too, on Standard and High, at small heights off the plane (`docs/41 §3`), and since 2026-12-23 the 16 civil ships and the Void Leviathan are models of their own in all these places. Starbases, habitats and small stations are turning models in the system view and in real space since then too, with a bright and a dark side and lit windows (`docs/41 §9`). The galaxy map keeps the sprites, and so does the system view on Low and in the browser; a starbase in battle is still a sprite | `07 D76`, `00-status` (G2), `docs/23 §8` |
| Planets | A procedural equirectangular texture per body, baked on the GPU on first view from its seed and class, drawn as a lit rotating sphere with a Fresnel atmosphere rim. Sixteen looks (continental, ocean, tropical, arid, desert, savanna, alpine, tundra, arctic, barren, molten, toxic, frozen, gas giant, ice giant, asteroid). Since AN1 (2026-12-09) a world turns by its own day and tilt: a 24-hour day takes 24 s, others 12 to 240 s, and a locked world does not turn. Low does not turn | `07 D83`, `docs/23 §8` |
| Planet cache | 48 worlds, each two maps with their mip chains: the ground at 256×128 and the surface (slopes, clouds, settlement) at 128×64, 10 MB in all; LRU by last view; one close-up pair at 1024×512 (5.3 MB) for the planet screen or the world the system view is about, not on Low; PD3 (merged 2026-12-23): 2048×1024 for a world with heights, 28 MB with them, made in strips over seventeen paints | `07 D83`; PD1, `23 §8` |
| Sol | The 15 named major bodies use NASA, JPL and USGS public-domain maps at 512×256 WebP (0.17 MB); close up, twelve have them at 1024×512, four with real heights, and Earth its night lights; near by, Earth's ground, heights and city lights (GEBCO and NASA, 2026-12-24) and Mars' measured heights (MOLA, 2026-12-24) at 2048×1024 (3.8 MB in all). One thing on Earth is imagined, the Sahara of 2177: a painted patch (33 KB) laid over the map at every size, approved by the owner on 2026-12-25 | `07 D41`, `D83`; PD1 |
| Hex surface | One egui textured mesh: 12 terrains and 10 features rendered by Blender into one 1024×416 atlas (40 KB lossy WebP); hidden hexes as flat fog. Since HX1 (2026-12-09) the board is drawn in 3D, as lit prisms with relief (HX2a) and district and feature models (HX2b, 2026-12-17). A surface colony on Standard and High is one textured landscape since 2026-12-23, with textured cities, shadows and shade since 2026-12-24 (TX2, `docs/38`). The flat board is what Low and *Reduced Motion* draw, and the player can switch to it | `07 D84`, `docs/23 §8` |
| Magna Opera Astralia | Builders for the Matrioshka Brain, Dyson Sphere, Ringworld, Sun Dredge and Nicoll-Dyson Lance; drawn around the star, 110 units across | `07 D84` |
| Motion | Hyperspace storms blend toward next month by the month's fraction; fleets trail six days of route in hyperspace and the last quarter of an in-system leg; a jump in or out gets a 1.6 s glint | `07 D87` |
| Battles | In 3D since 2026-12-15 (BS1 to BS5, track HS): lit hull models with three levels of detail, sprites and marks when a ship is under 8 px; chase, orbit and director cameras; weapon effects from `battle_fx.json`; shield hits, break-up and wrecks; point lights by preset (8, 16 or 32). Each side has one colour, blue and red by default (VX, 2026-12-16). C1 drew instanced shapes first | `00-status` (C1, BS), `docs/23 §8` |

**Post-processing.** The G1–G4 look had none: glow was drawn into the sprites and the star shader with additive blending, with no bloom pass and no off-screen framebuffer (`07 D37`, `10 §2`). R1 added HDR targets, bloom and tone mapping (`00-status`, 2026-11-28), as `07 D231` #5 decided. Low has no bloom.

**Presets.** Low, Standard and High (`10 §2`, `00-status` G1). The animation clock advances at 30 frames a second only while the map shows and the game runs. High animates throughout (the corona); Standard animates in the system view and during a jump's glint, and its galaxy map moves only when it is redrawn anyway; Low never animates (`07 D87`). Standard and High draw the system view, the battle and the galaxy map at four samples a pixel for smooth edges, High hyperspace too (Smooth Edges in Settings, on by default; `docs/41 §5`). A Very High preset is planned and not built.

**Asset budget.** The first line, ≤ 3 MB for the download, held through G4 (2.22 MB, `07 D88`) and no longer holds. `07 D231` #8 set ≤ 25 MB for the web's first download, with larger files streamed and cached. On 2026-12-21 the folders hold: soundtrack 113 MB (streamed on the web), models 103 MB (2026-12-24: 24 of it the civil ships, 32 the starbases, habitat and small station, 10.5 the PC's cities, districts and special buildings, 4.9 the browser's; the starbases and the PC's cities aren't in the browser's build), the web's lighter hulls 22 MB, characters 50 MB since the generated portraits and the peoples' bodies (2026-12-24; the browser fetches 18 MB of them, after the front menu shows), sprites 2 MB (`03 §10`). Only the 2× sprite atlases ship, and the UI box-filters lower sizes at load (`07 D84`).

**GPU budgets** (`10 §3`, `08 §1`), measured on the host's GTX 1060 3 GB through the game's own `--gpu-bench`. The first figures are G1 to G4's, under `glow`; from R1 on they are for the whole frame with bloom, under `wgpu`. `08 §1` has every row:

| Row | Budget native / web | Measured (host GTX 1060) |
|---|---|---|
| Map frame, Huge, all layers, 1080p | ≤ 2 ms / ≤ 4 ms | 0.329 ms p50 (G1); 0.431 ms with G4's weather in the shader; 0.802 ms (R1); 0.994 ms, and 1.350 ms at 1440p, with the living sky (2026-12-15) |
| System view, 30 bodies and 40 ships, 1080p | ≤ 2 ms / ≤ 4 ms | 0.066 ms (G1); 0.147 ms with G3's lit spheres and sprites; 0.544 ms with PD1 (2026-12-21, the whole frame; main 0.533) |
| Same at 4K (2 pixels per point) | ≤ 2 ms | map 0.952 ms p50, system 0.213 ms; map 2.965 ms and system 1.977 ms on 2026-12-15. The map is over this line, which was set for a faster card |
| Battle frame, 2,000 ships with effects, 1080p | ≤ 4 ms / ≤ 8 ms | 0.071 ms p50 (C2); 0.075 ms as sprites (G2); 0.425 ms (R1). Since battles became 3D, `08 §1` has a small action only: 12 ships a side, 0.61 and 0.62 ms (2026-12-22) |
| Texture memory | ≤ 64 MB | 50.5 MB at 1080p, 62.4 MB at 4K (PD1, everything High holds at once) |
| First planet view | ≤ 5 ms per body / ≤ 15 ms | 0.34–1.40 ms over the 16 looks (G3); a close-up pair 2.6 ms (PD1); PD3's finer pair is made in strips over seventeen paints, one a frame, the longest 3.7 ms on the GTX 1060 |
| Map frame CPU, Huge | ≤ 1.5 ms / ≤ 4 ms | not restated |
| UI frame, busiest screen | ≤ 2 ms / ≤ 5 ms | not restated |

Smooth edges (2026-12-24) came after these figures. On the GTX 1060 at 1440p on Standard they add 0.4 ms on the galaxy map, 0.7 to 0.8 in the opening view of a system with 69 fleets, 1.0 to 1.2 with a world close, and 0.5 in a battle (`08 §1`, `docs/41 §5`).

The 64 MB texture line above is replaced. On 2026-12-21 the owner set budgets by preset: "Low/browser at 512 MB, Standard to 1 GB, High at 2 GB, Very High as high as it can go" (`DESIGN.md`, change log). The texture pack keeps to them since 2026-12-23, and since 2026-12-25 the civil ships and the colony ground name its files, though it can't be downloaded yet; Very High is not in the game.

Web GPU rows are not measured (`08 §1`).

### Audio

- **Engine:** `kira` 0.12 on both targets; on the web it drives Web Audio through `cpal`. Natively the soundtrack is read four seconds at a time (`ui::audio::tape`), and a new default device is followed as soon as Windows names it, within ten seconds at most. It starts on the first click or key, meeting the browser's gesture gate. Vorbis in Ogg (`07 D88`).
- **Buses:** interface, effects, ambience and music under the master, each a slider on a 40 dB taper, plus a mute. Each sound plays at most every 70 ms. A paused, idle game queues nothing; the audio thread keeps the music going (`07 D88`).
- **Cues:** clicks; settings and planet view open and close; a rejected command errs; completions chime; research, eras, colonies and events notify; stalls, lost fleets, recessions, intercepts and conquests warn; the player's fleets jumping whoosh; weapon fire, hits and explosions in battle (`07 D88`).
- **Effects:** 19 CC0 effects (Kenney packs and OpenGameArt), mono, 32 kHz, 157 KB (`07 D88`).
- **Music as built (track MU, 0.3.3):** a 32-track soundtrack, about 3 h: 20 peace tracks and 12 war tracks, 25 by Scott Buckley (CC-BY 4.0) and 7 by vitalezzz (CC0), chosen by the owner (`docs/research/2026-12-04-soundtrack.md`, `07 D238`). `assets/audio/music.json` lists each track's pool, eras or tags and credit line; `tools datacheck` checks the files, the credits and the pools. Stereo Ogg Vorbis q2, loudness-matched to -16 LUFS (`scripts/encode-soundtrack.ps1`), 117.2 MB in `assets/audio/soundtrack/`, plain git files.
  - **Pools:** an era plays the peace pool, its era's tracks drawn sooner; the player at war or a crisis in reach plays the war pool's W and C tracks; a battle on screen for 2 s plays its B tracks, and 10 s after it closes the interrupted track resumes where it was (within 5 minutes).
  - **Order:** a weighted shuffled bag per pool, each track once per bag, never the same track twice in a row. Silence between tracks, 30–120 s in peace and 5–20 s at war, with the ambience bus under it. A declared war fades the peace track out over 3 s; a peace lets the war track finish, or fades it over 8 s if more than 90 s are left.
  - **Delivery:** native streams each file from `soundtrack/` beside the executable (`scripts/stage.ps1` ships it). Since 2026-12-25 threads open the sound device, decode the effects and open each track's file, so no frame waits for the disk: a track starts when its file is open, and one that is slow leaves the game without music meanwhile (tests `a_slow_file_holds_nothing_up`, `a_failed_file_starts_nothing_twice`); the web plays each track through the browser's own `<audio>` element, fetched when it starts (W2); the initial download is unchanged and the service worker leaves the tracks alone.
  - **Main menu theme (0.3.4, owner 2026-12-21):** an orchestral version of "First Light Particles" by Yoiyami (CC0 original; the version made with Suno, under its terms). It plays its opening once, then loops from 41.7 s to 127.65 s, sample-exact natively and with a short gap in a browser. "Hymn to the Dawn" is a peace track only.
  - **The living main menu (MB1, owner 2026-12-21):** until a game has been on screen, the menu stands over a made-up spiral galaxy that turns once in 15 minutes (200 seconds until the owner's word of 2026-12-25, "a lot more slowly and subtly"), its stars pulsing and novas flaring, at 30 frames a second (`docs/23 §8`, cost in `docs/08`). It is a map of its own, so the player's fogged one is never shown through it; *Reduced motion* and Low hold a still. The whole menu fits at 1280 by 720 and at 800 by 600 points, and the pause menu has the same layout. On a first start, or the first after an update, the graphics driver builds the game's programs behind the menu; if that takes more than a second, a line at the lower left counts them: "Preparing Graphics: 12 of 68" (2026-12-24).
  - **Fallback:** where no track can play (no folder, a failed fetch), the procedural synthesis (`ui::audio::Synth`) plays the mood as before, one log line is written a session, and a track is tried again every 30 s, never a frame at a time (test `missing_soundtrack_folder`). The three era beds are gone (-759 KB).
  - **Credits:** every credit line on the credits screen and in `assets/audio/CREDITS.md`; the music player shows the track and artist, with Previous, Play or Pause, Next and the list, in the pause menu and in Settings during a game, never on the main menu (the owner, 2026-12-21); a picked track plays to its end whatever the mood.
  - **RTS and TB** alike; pause does not stop the music, and an idle paused game wakes once per track change.
- **New Game and Your Story (OR3, owner 2026-12-21, `docs/34 §7.5`):** New Game opens on Sol with Humanity (2026-12-25; *Standard* is one click away) and on its mode, *Empire* (with an origin for the civilisation) or *Persona* (with the life path in one line and its story). A persona's game shows the Your Story card on its first day, with the home's score line by line, the people the path brought and two other homes; the pause menu opens it again.
- **The ship designer's larger view (owner 2026-12-21):** a click on the ship, or its key, opens it over the whole console, to turn, zoom to 2× and move, with its livery along the foot (`docs/23 §8`).
- **The fleet order cards (owner 2026-12-21):** under a selected system or world, a card a fleet with what it does, the orders it is for, and the rest behind More. A key that can't be used says why in the sim's own words. Fleets in other systems fold behind one line (`docs/23 §8`).
- **The starbase's build list (owner 2026-12-21):** four bars in place of about 80 unexplained keys ([Starbases](Design-Starbases), `docs/23 §8`). In a window under 900 points tall the colony list folds to its head while a starbase of yours is selected; a click on the head opens or folds it at any size.
- **The starbases' pictures (owner 2026-12-22; built 2026-12-23, not in the browser):** a starbase's row in the colony list, its next size in the build list, its panel and the banner of its own window (2026-12-24) show the 3D model of that very base, at its size and with its built sections. The panel's model and the banner's turn while the game runs and hold still while it is paused (`docs/23 §8`).
- **The worlds' pictures (owner 2026-12-23: "Also planet and starbase icons need to be the actual 3D model in minature"; built 2026-12-24, not judged by her yet):** a planet, moon or belt is a small still of its own globe in a system's Bodies list, the colony list, a selected world's heading and real space's card (`docs/41 §9`).
- **Music direction (owner, 2026-11-17, 2026-12-03):** by mood, leaning orchestral, as a full Stellaris-like soundtrack with RimWorld-style war and peace selection (`07 D238`).

### The egui UI

- **Architecture.** One `UiStore` holds the latest `SimView`, selection, open screens, pending turn-based commands and per-panel caches keyed by snapshot version, so a frame with an unchanged snapshot touches no sim data. Large tables use `egui_extras::TableBuilder` with uniform-height rows, which skips rows off screen. Tooltips are one overlay fed by the query channel. Screens are tabs in a left rail; a console opens as a sheet over the galaxy's painting, blurred (`02 §11.5`). The report under the screens is one line of fixed height, and its list opens upward over them, so no event changes the map's size (2026-12-22, `docs/23 §8`).
- **Theme.** egui theme through tokens, with Chakra Petch (OFL) as the display face (G1, `00-status`). The tokens gained a spacing scale (2, 4, 8, 16), icon sizes (14, 18, 24) and two commodity tints (`07 D182`). U1 added the Astrolabe tokens and Cinzel, now used for the title, the small section marks and the layer ring's numerals; UF1 made IBM Plex Sans the interface face, with tabular digits (`docs/23 §2`, `§8`).
- **Icons.** One atlas rasterised by `resvg` at start: 14 game-icons.net glyphs (CC BY 3.0, credited) and 33 of the project's own (CC0), 47 in all (`07 D180`). Each commodity names its glyph in `commodities.json` (`icon`), so mods name one too (`07 D181`).
- **Interaction rules.** Numbers carry a tooltip with their modifier-stack breakdown. Keyboard (`01 §16`): Space pauses in real time and ends the turn in turns, 1–5 set the speed, F1–F5 (6–0 on the web) go to the five layers, and Esc steps back or up a layer. These keys are rebindable on the settings screen and saved with the settings (`07 D154`). F12 is the developer overlay.
- **Notices** (load, save, import) show as 6-second toasts wrapped to the window (`07 D106`); since VU4 (2026-12-16) each is a headline from the strings with a sentence of detail, on a raised plate with a close key, and it stands clear of the order tray in a battle. The top bar's buttons wrap to a row of their own at narrow widths (`07 D109`); since VT5 (2026-12-15) the bar holds one row down to 800 points wide, in real time and in turns. Empty states were added in M14's UI pass (`07 D153`). An action that cannot be taken is greyed out with the reason (`docs/release/0.1.0-notes.md`).
- **For players whom movement or flashes trouble:** *Reduced Motion*, and since 2026-12-24 *Soft Lightning*, which makes hyperspace's storms glow and fade instead of flash.
- **Settings** are saved per user as `key=value` lines: `settings.txt` beside the saves natively, half a second after the last change and at quit (2026-12-25); `localStorage` on the web, at once (`07 D88`).

### Screens

From `01 §16`, with the milestone that built each where the sources record it:

| Screen | Contents | Built |
|---|---|---|
| Main menu | Continue, Save, Load, New Game, Export and Import Save, Mods, the briefing and goals again, Settings, Credits, Quit, the version and What's New; centred in the window since 0.3.4. It stays up, with the game paused, until an Export has its file or a save is read; while the game waits for a file, a line says for what (2026-12-25, `docs/23 §8`) | M14 front end (`07 D97`), UF1 |
| Galaxy map | systems, the hyperspace layer, territories, fleets and routes; one switched layer, Trade (flows, hubs, piracy, blockades, shortages, goods in transit), and one star group picked out | M1, G1, M8c, ST3 |
| System view | bodies and moons in orbit rings, stations, habitats and domes, fleets, starbase; the primary screen of Era I | M1 onward |
| Planet view | the surface in hexes; tabs Overview, Build, Market, Expedition, Ground (while a battle runs there), Terraforming | M4a, M4b, M6, GC1, TF1c |
| Empire | the banner; the ledger (30-day rolling income and expense), jobs, government and civics, policies, edicts, parties, eras, megastructures, the codex | M4b, M7, U2a |
| Markets | commodities × markets matrix: stock, inbound, price, 30-day trend; flows; shortages; freight utilisation | M5 |
| Research | three rooms: Research (the tree, the Kardashev header, the slots, goals, search and filters), Institutions, Genetics | T4 (2026-11-24), VS4 |
| Institutions | the policy trees and the laurels, a room of Research; it replaced the Traditions screen (`07 D282`) | M7, then `D282` |
| Ship designer | the hull as a 3D model with a larger view, its slots, stats, auto-design, shape and paint | M8, R3a, R3b |
| Fleet manager | fleets, composition, stance, orders, upgrade, fuel, readiness, supply | M8 |
| Diplomacy | empires, opinion breakdown, treaties, claims, war status | M10 |
| Log | events waiting for an answer, the news with filters and events that open to their text, projects (anomalies, archaeology, expeditions); situations are on Leaders | M3, M11 |
| Leaders | leaders, candidates, notables, situations | M11 (`DESIGN.md`) |
| Captain (every mode) | tabs Self (skills, talents, gear, appearance), Business (purse, cargo, contracts, holdings, reputation), Service (rank, assignments, posts), People (companions, relations, family) | M12a; rank and assignments M16; the tabs, track U |
| Battle screen | play, watch, simulate, auto-resolve | C1, C2 |
| Flight view | the persona's fleet in hyperspace and in real space | F1, RS1 to RS3b (see [Flight view](Design-Flight-view)) |
| Outliner | planets with alerts, fleets, construction | M4a |
| Notifications | feed with filters; event popups with options | M3 |
| Turn report (TB) | playback scrubber, digest, pending choices | M13 |
| Settings | graphics, audio, autosave, automation defaults, keybinds | G4, M14 |
| Tutorial | a three-page briefing and first goals for every kit, and guided first steps: a card and a ring on one real control at a time (`docs/35`, `docs/23` TU1 and TU2). The persona kits' steps are played from start to end by tests. When the science ship is lost, the first colony ship turns back, is lost or has no free world to go to, or a Trader doesn't reach the other port, the guide goes back to that step and says what to do (2026-12-25). When a Trader's map shows no other port, it leads the ship from star to star until one is found (2026-12-26) | TU1, TU2 |
| Game end | scoreboard and victories | M14 |

### The immersive presentation pass (`07 D231`, partly superseded)

The owner's request (2026-11-16): something more immersive, similar to the reference games, spending performance gains on higher-quality, more release-like UX/UI with a strong sci-fi feel (`18`). Her calls (`07 D231`, `18 §0`):

| # | Call | The owner's answer |
|---|---|---|
| 1 | World view | A 3D camera with seamless zoom over the 2D sim |
| 2 | Ships | High-detail 2D sprites in battles, with 3D models on the map |
| 3 | Planets | Full 3D |
| 4 | Backend | `wgpu` (reverses M0's `glow`) |
| 5 | Post-processing | Glow (bloom) on by default (reverses `D37`'s "none") |
| 6 | GPU target | 60 fps at 1440p on the GTX 1060 3 GB |
| 7 | Characters | Animated portraits rendered from 3D, with a plugin hook for live 3D characters |
| 8 | Download | The web streams HD packs |
| 9 | Design language | Command deck |
| 10 | Skins | Frames as moddable data |
| 11 | UI technology | Keep `egui` with a skin layer |
| 12 | Layout | "Rails and outliner" for the empire (28 px status strip, 44 px icon rail with the signal rail, collapsible outliner on the right, selection dossier at bottom-left); the captain's console (ledger header, four mode tabs, dense sortable tables, an inspector, a course strip); type: Chakra Petch for display, IBM Plex Sans and Condensed for body, Plex Mono for numbers; motion: finite pulses that settle, nothing animating while paused and idle; an Okabe–Ito-based status palette with sign and icon redundancy; species skins pass a contrast check in `datacheck` |
| 13 | Timing | Finish the MVP, then the presentation pass |
| 14 | Where | Everything on the test VM (the test host, the GTX 1060 3 GB) |
| 15 | Install | Blender 5.2.3 LTS on the test VM: done 2026-11-16, library capped at 40 GB |

The "command deck" language (`18 §3.5`): dark, slightly translucent glass panels over a blurred backdrop, thin luminous edges and cut corners, two accent colours per empire, panels sliding in under 150 ms, numbers that tick when they change. Readability stays first: UI scale, text size and colour-blind palettes stay, and the 1.0 accessibility pass keeps its place. The proposal drops the 3 MB web budget for a first download of ≤ 25 MB plus streamed HD packs; native ships everything (`18 §3.4`). As built, the left rail is 128 px wide with names beside its icons, there is no signal rail, and numbers use IBM Plex Sans, whose digits line up (Plex Mono was not added). Call 2 has moved on too: battles draw 3D models, and the galaxy map keeps sprites. `docs/18`'s head says how each call came out.

`docs/18 §4` proposed seven milestones (R1–R4, U1, U2, A1) for after the MVP. On 2026-11-28 `07 D296` replaced that order and timing with track U's (below): call 13 ("finish the MVP, then the presentation pass") is reversed, and call 7 (portraits rendered offline from busts) and `docs/18`'s R4 are superseded by the live 3D character creator (CC). The other calls stand (`docs/23 §1`). Nothing in the pass changes the simulation's determinism or CPU budgets, apart from two small sim pieces named in `docs/23` (the persona's in-system position, which is built, and the AI's reason codes, which are not) (`docs/23` intro).

### Track U: the UI/UX pass (`07 D296`)

On 2026-11-28 the owner moved the UI/UX pass ahead of the MVP, building on the engine findings of `docs/22`. She gave six goals: a sleek, thematic look with an elegant flourish; "easy to learn, hard to master"; Starsector's hyperspace-to-real-space flow with fleets to interact with; seamless switching between the individual, faction, fleet, colony and empire layers; 3D that shows the player's choices; and a strong character creator (`docs/23` intro). Her four calls, each as recommended (`07 D296`, `docs/23 §0`):

| # | Call | The owner's answer |
|---|---|---|
| U-1 | Timing | A new track U starts at once in its own worktree beside tracks P, M and C (reverses `D231` #13) |
| U-2 | Real space | The flight view continues inside a system: the persona's fleet flies among 3D bodies and stations; other fleets are drawn at deterministic positions and are hailed, docked with, followed, attacked, scanned and salvaged through commands; only the persona's fleet gets an in-system position |
| U-3 | Character creator | One live, rigged 3D persona per body plan, serving the creator, live portraits, generated characters and GR3's ground heroes (supersedes `D231` #7 and `docs/18` R4) |
| U-4 | Flourish | Astrolabe over the command deck: engraved graduated rules, ring dials, one gilt accent that never carries status, Latin section marks over plain titles (plain English since VX6, 2026-12-16), Cinzel for marks only, orrery transitions with *Reduced motion* |

The spec session's designs for learnability (`docs/23 §3`), the layers (`§5`) and visible choices (`§6`) were to be built as written unless the owner overturned them (`07 D296`). The layers are built; of learnability and visible choices, only parts are (below, and `docs/23 §3` and `§6`).

**The Astrolabe look** (`docs/23 §2`). The command deck gives the base: dark translucent glass, luminous edges, cut corners. The Astrolabe adds engraved rules with graduation ticks, ring dials for the key figures in a banner (progress is shown on bars), and one warm gilt accent spent on titles, the selected item's frame, milestones, great works and the layer ring. Status stays on the Okabe–Ito palette with sign and icon redundancy. Each console has a small mark above its title, in plain English since VX6 (the owner, 2026-12-16: "don't latinize everything"): State, Trade, Science, Navy, Shipyard, Foreign Affairs, Court, Personal, Records. The title is the larger one. Latin stays in the game's title, the Great Works' scales, and the Praetorium, Tabularium and Lux Separatio. Layer switches turn concentric rings into alignment in ≤ 300 ms, then stop; *Reduced motion* replaces them with a 100 ms fade. Species skins vary the engraving, the gilt's hue and the corner cut, never positions, sizes, type, status colours or icon shapes, and `datacheck` checks each skin's contrast.

**Three depths on every surface** (`docs/23 §3.1`). This is the design; pinned tooltips, codex links, opening the detail with Alt and a remembered depth are not built:

| Depth | What it shows |
|---|---|
| Glance | one number, a status colour and icon, a ring dial (the default) |
| Detail | the modifier-stack breakdown, nested tooltips that can be pinned, codex links (on hover or with Alt) |
| Mastery | the dense table, the planner, overrides and automation rules (one click) |

**Not built** (milestone UL, `docs/23 §3.2` and `§3.3`): the "why?" answers through reason codes in the monthly AI plan and a *Why?* link, the advisor (`advisor.json`), codex pages for terms, the command palette (Ctrl+K), and the guided first hour (U3). **Built:** the tutorial (TU1, 2026-12-08), a short briefing and a list of first goals for each start, which can be skipped and shown again from the menu; in faction mode, 19 guided steps on the real controls before those goals (TU2); price and build previews before an order; and the story's codex on the Empire console.

**Hyperspace to real space** (milestone RS; built, RS1 to RS3b, 2026-12-04 to 2026-12-07; `docs/23 §4`). The flight view continues from hyperspace into the system: a skippable emergence of 1.2 s with no loading screen, then the system in 3D at a compressed scale, flown with F1's controls, and a departure back into hyperspace (the Jump key, or the system's edge). Other fleets are placed by a pure function, `view::realspace::pos`, evaluated only for fleets in the persona's system; the sim never moves them in space. The persona's fleet has a saved in-system position set by `PilotTo`. The interactions (hail, dock, follow, attack, scan, salvage, visit) are all commands, the same in RTS, TB and replays. Ambient freighters drawn from real shipments are not built, nor is RS4, a fuller news trigger for Hail. See [Flight view](Design-Flight-view).

**Layers as lenses on one world** (`docs/23 §5`). Five layers (Individual, Fleet, Colony, Faction, Empire) each choose a HUD room and a camera target on one continuous camera; the world never swaps out. A five-segment astrolabe ring sits at the top left, with keys F1–F5 natively and 6–0 on the web (rebindable); `Esc` goes up a layer. The selection carries between layers, and each layer keeps its last screen. R2 built the ring and the carried selection over the existing screens on 2026-11-29; the Faction layer still uses Leaders and Diplomacy, as no politics room is built (`docs/23 §5`).

**The character creator** (milestone CC; the humanoid is built, the rest designed; `docs/23 §7`). Built by 2026-12-24: body and face sliders with presets, twenty starting faces with bone and age under the skin, 53 face sliders and Undo, a figure that grows sharper while it holds still, skin tone and marks, fourteen hair styles made of single hairs, 22 garments in three layers that fit over each other at every body shape, cybernetics and the worn gear, name and pronouns, a share code, generated faces for the human characters the game makes up, shown as still portraits, and a persona's life path on a Past tab (`docs/34 §4`), chosen one step at a time before the game and read only in it. Still to come: the species plans, expression, voice and portraits that move. The design: One skinned base mesh per body plan, for humans and the seven core species, with face and body morphs (about 40 face sliders), skin, hair and crests, paint, cybernetics, three attire layers, M12a's gear shown live, an expression idle, barks with a pitch control, and free pronouns. No option is locked to a gender. Portraits render live from the same character and hold still while paused and idle. Companions, leaders and generated characters come from the same system. Human bases come from MakeHuman's CC0 assets, approved by the owner on 2026-11-30 (`07 D304`).

**Track U's milestone order as planned on 2026-11-28** (`docs/23 §8`, ≈ 16.5k lines plus assets): A1 with R1 → U1 → R2 → UF → UL → RS → R3 → CC → U2 → U3. UF was placed after R2 by `07 D304`. `docs/22`'s ground milestones GR0–GR3 follow R2 in the queue, with GR3 after CC so the ground heroes reuse the creator's rig (see [Ground exploration in 3D](Design-Ground-exploration)). In fact RS and CC became tracks of their own, and U2 began on 2026-12-03, after R3b; `docs/23`'s status table says what each phase has built.

| # | Milestone | Contents | Est. LOC |
|---|---|---|---|
| A1 | Asset pipeline | Blender scripts on the host, glTF export, model checks | ≈ 0.5k (scripts) |
| R1 | Renderer foundation | `wgpu` behind the `Backend` trait, WebGL2 fallback, 3D camera, glTF, PBR, instancing, HDR, bloom, tone mapping | ≈ 2.5k |
| U1 | Design system and the Astrolabe | skin layer, tokens, Cinzel marks, ring dials, engraved rules, orrery transitions, species skins | ≈ 1.7k |
| R2 | 2.5D galaxy, system and the layers | tilt and orbit camera, seamless zoom, nebula and hyperspace layers, 3D planets, the layer ring | ≈ 2.4k |
| UF | Game feel | UF1–UF5 (below) | UF1 ≈ 0.5k, UF2 ≈ 0.9k, UF3 ≈ 0.8k |
| UL | Learnability | the depths, pinnable tooltips, codex links, command palette, advisor, *Why?* links | ≈ 1.0k |
| RS | Real space | emergence and departure, in-system flight, `realspace::pos`, `PilotTo`, sightings, interactions, ambient freighters | ≈ 1.8k + 0.4k sim |
| R3 | Ship models | hardpoints from the fitting, visible mods, liveries, damage states; R3a (`07 D311`) and R3b (`07 D312`) are built, and so are the parts on a hull's mounts and break-up in battle (track HS, 2026-12-15); visible hull mods are not | ≈ 1.8k (+ assets) |
| CC | The character creator | `docs/23 §7`, the heraldry creator, generated characters | ≈ 2.2k (+ assets) |
| U2 | Screen-by-screen pass | every screen in the new language, the consoles, the signal rail, dense tables | ≈ 2.0k |
| U3 | The guided first hour | a scenario and goal ladder | ≈ 0.6k (+ content) |

### Game feel: "imagery and material over ornament" (`07 D304`)

On 2026-11-29 the owner told track U that the UI "still looks more like an executable/program than a game", and set the direction "imagery and material over ornament". Track U's diagnosis and plan are in `docs/research/2026-11-29-game-feel-ui.md`. It proposed milestone UF, which builds the kit that U2 later applies to every screen (`07 D304`):

| Part | Contents | Status as of 2026-12-21 |
|---|---|---|
| UF1 | developer readouts behind an F12 overlay; file commands behind an Esc pause menu; IBM Plex bundled; large numerals in the top bar; the rail with full names; a main menu staged over the galaxy | built, merged 2026-11-30 |
| UF2 | the project's own widgets and panel material; consoles as windows of the material | built, merged 2026-11-30 |
| UF2b | the galaxy as an artist's impression (`07 D306`) | built, merged 2026-12-01 |
| UF2c | dimmer stars and luminous dust (`07 D310`) | built, merged 2026-12-01 |
| UF3 | a hero on the consoles, the outliner as cards (`07 D309`) | built, merged 2026-12-01; since the look pass the hero column is on Markets, Diplomacy and Leaders, and other consoles have a banner or no picture |
| UF4 | Blender-rendered backdrops and illustrated event windows | not built |
| UF5 | a UI sound kit | not built; U1's detent and chime and G4's effects are what plays |

The owner's answers relayed by track U: "Yes, download Plex" (IBM Plex Sans Regular, Medium and Condensed Regular, OFL); "Yep" to more game-icons.net glyphs (CC BY 3.0, credited) fetched as UF needs them; UF4's pictures are Blender renders on the host, with commissioned art later (2026-11-30, `07 D304`).

### The galaxy's look (`07 D306`, `D310`)

**An artist's impression** (`07 D306`, 2026-11-30). The owner asked for "an artistic impression of the Milky Way (and other galaxies) in the UI", with a reference image used as a mood reference only (its source and licence are unknown, so nothing from it ships). The galaxy layer's background becomes a painted galaxy that must match where the systems actually are, so it is rendered, not a fixed picture: a warm cream-to-gold bulge and bar, blue-white arms, darker dust lanes on each arm's inner edge, pink star-forming knots and bright field stars, with each galaxy shape getting its own impression. Track U amended the method: `ui` and `render` cannot reach `sim::galaxy`, so the bake reads density from the system positions the view already has, at two scales (`07 D306`).

**As built in UF2b** (merged 2026-12-01; `docs/23 §8`). `render::galaxy::painting` bakes a 512² picture once per world from the systems' positions, never again during play. The fine scale is 1.3 × the median nearest-neighbour distance and the broad scale 3 × that. The painting lies flat on the galactic plane under the systems and lanes, tilts with the camera, dims under the trade layer, and stays out of the system view. Boxed down to 128², it also sits behind each console under a veil. Cost on the host's GTX 1060: Huge map frame 0.913 ms p50 at 1080p against 0.753 without it, 1.3 MB more texture memory. The follow-ups (merged 2026-12-01) shrank and dimmed stars where they crowd at galaxy zoom, and veil the painting toward a generic disc outside the systems the player knows, re-veiled on the CPU only when the known count changes.

**Dimmer stars, luminous dust** (`07 D310`, 2026-12-01). The owner: "the stars in the galaxy view need to be less bright and the shape of the galaxy needs to be more defined by the luminous space dust." Of three options she chose A (20:55 ET): zoomed out, the stars shrink to faint points and the painting brightens, so the bulge, arms and dust lanes carry the shape; zoomed in, the stars return to their old brightness. UF2c built it (merged 2026-12-01): once a star's neighbours sit under 40 px apart on screen, it fades toward a third of its size and 0.4 of its light, fully reached at 6 px; the painting bakes at a flat 1.6× gain with its colour cap raised from 0.65 to 1.0. Huge map frame on the GTX 1060: 0.865 / 1.302 / 2.854 ms at 1080p / 1440p / 4K, against 0.906 / 1.321 / 3.035 before (`docs/23 §8`, `00-status`). That brighter paint washed out the systems on the core; since 2026-12-22 the map's core levels off before white (`docs/23 §8`).

### UF3's layout (`07 D309`)

The owner took the recommended option on each of three layout calls on 2026-12-01 (`07 D309`):

1. A console's hero sits **top right**, the text flowing beside it. On 2026-12-03 the owner changed this for the Empire console: its planet goes inside a banner (PL1b, merged 2026-12-03). The Captain and Fleets consoles have a banner too.
2. The outliner's cards are **compact (56 px)**: a planet thumbnail, the name, a subtitle in the owner's colour, a pops badge and three icon-and-number stats.
3. The **round time control replaces** the top bar's speed buttons, which were to go in U2c. That part is not built: the round control stands at the map's lower right and the top bar keeps its own. TB shows End Turn with the turn number; RTS shows pause and speed pips.

UF3 merged on 2026-12-01 (`docs/23 §8`), and the look pass changed its heroes. Today the capital's world stands in the Empire banner, and ringed in gilt beside Markets; the Fleets banner shows the chosen fleet's lead ship (the persona's flagship for its own fleet) as the lists' still picture of its 3D model, on the banner's own sky (2026-12-24; it was a model that turned on High); Diplomacy and Leaders have an emblem plate, and the Captain their portrait, or a bust while they have no look; Research, the Designer and the Log have none. The hero column shows only where a sheet has 1,000 points of width (VT1). A hero re-uploads only when its subject changes, turns only on High while the game runs, and cost 0.046 ms at 1080p on the GTX 1060 (2026-12-01). The outliner's cards show stability, housing and Quality of Life, each with its modifier key.

### Ships as 3D models (`07 D311`, `D312`)

On 2026-12-01 the owner asked for the ship as a 3D model in the Fleets hero and the ship designer, and took option A: the first slice of R3 now, with sprites kept on the map and in battles until R3 proper. (Battles have drawn 3D models since 2026-12-15; the map still draws sprites. The models shown today are track HS's 18 hulls made with Meshy, in place of track U's own.) **R3a** (built 2026-12-02, `docs/23 §8`) has six original models, one per size class, from the `hull` generator in `assets/blender/gltf_export.py`; the generator and `assets/models/models.json` are the source and the `.glb` files are committed. The Fleets hero turned the flagship on High until 2026-12-24 and is a still picture since; the designer leads with the chosen hull at 480 × 280 points, turned by dragging. On the GTX 1060 the supercapital costs 0.049 ms in the hero and 0.066 ms in the designer at 1080p (0.073 and 0.226 ms at 4K). The web bundle grew by 1.64 MB gzip (1.15 MB brotli).

**R3b** (`07 D312`, the owner's request of 2026-12-02; built 2026-12-03, save v62): three hull shapes per class (Line, Lance and Wedge, 18 models) and paint per design (primary, secondary, pattern), edited in the designer and free, the same in RTS and TB.
- **What paint covers.** The plating takes the paint, the dark panels take it darker (one factor, `shade` in `hulls.json`), the seams stay bare metal, and the engine glow and the bridge and bay lights keep their own light. The palette is data (`paints` in `hulls.json`), and patterns come from the place on the model, so nothing is baked. The second colour, the one a pattern lays down, is drawn 2.2 times brighter than its palette value so that it stands out from the dark plating (the owner, 2026-12-21, for all ships). Pale and dark paints alike keep their hue at that strength, so it has no cap.
- **Who gets what.** Old saves load as the Line in the empire's livery. AI designs get a look from their lineage and species. The player's auto designs take the look of her newest own design of the hull, and ships already built keep theirs. Refits and templates copy the look.
- **The owner's calls on the shapes (2026-12-02).** On the model sheet she asked for work on the Lance (stacked turrets and an armoured bow); the other shapes stood. On the redrawn Lance she asked for the classes to be varied, since all six shared one outline; on the varied ones, for the hangar bay lights to be moved where the side hulls don't hide them. On the painted ships she chose a darker shade of the ship's colour for the dark panels, which had stayed bare metal.
- **Cost.** On the GTX 1060 at 1080p, over two runs in opposite orders, the painted supercapital takes 0.05 to 0.11 ms in the hero and 0.07 to 0.18 ms in the designer, the low figure for whichever shape ran first (2026-12-03, `07 D312`). A1's 400-model probe is 10.6 to 13.2% slower than before R3b, inside its limit, with no control run.
- **Size.** The web build grew by 0.94 MB gzip (0.61 MB brotli) over R3a's, main's other growth since then included.

### Track U as built, with dates

| Merge | What it built | Date |
|---|---|---|
| R1 and A1 | `wgpu` with the WebGL2 fallback, HDR, bloom, PBR glTF, instancing, 3D camera; the Blender → glTF scripts and `tools models` | 2026-11-28 |
| U1 | the Astrolabe theme layer: gilt and Cinzel marks (Latin until VX6), ring dials, engraved rules, orrery transitions with *Reduced motion*, species skins in `skins.json` with the contrast check | 2026-11-28 |
| R2 part A | the five layers as lenses: the layer ring, F1–F5, carried selection, per-layer state | 2026-11-29 |
| R2 part B, slice 1 | the 2.5D camera (tilt to 55° and yaw) and the seamless zoom from galaxy into a system | 2026-11-29 |
| R2 part B, slice 2 | the cross-fade at the seam, the parallax nebula and hyperspace layers, bodies turned in 3D | 2026-11-29 |
| UF1 | F12 developer overlay, pause menu, IBM Plex, the staged front end | 2026-11-30 |
| UF2 | the panel material, plate buttons, consoles as material windows | 2026-11-30 |
| UF2b | the painted galaxy (`07 D306`) | 2026-12-01 |
| D307 controls | job-priority pickers, the "Offices unstaffed" and "Research idle" chips, the Origin picker | 2026-12-01 |
| UF2b follow-ups | stars fade where they crowd; the painting veiled outside known space | 2026-12-01 |
| UF3 | heroes, outliner cards, the titled sheet, the round time control (`07 D309`) | 2026-12-01 |
| UF2c | dimmer stars, luminous dust (`07 D310`) | 2026-12-01 |
| R3a | ships as lit 3D models in the Fleets hero and the designer (`07 D311`) | 2026-12-02 |
| R3b | three hull shapes per class, and paint per design (`07 D312`) | 2026-12-03 |
| U2a and the UI polish | the Markets table, the Empire ledger and planet Overview as cards; the system view's world cards (PL1a) and the Empire banner (PL1b) | 2026-12-03 |
| RS1 to RS3b | real space (track RS) | 2026-12-04 to 12-07 |
| HS1 to HS3 | hyperspace in 3D (track HS) | 2026-12-04, 12-08 |
| U2b and the look pass | the remaining consoles, the type scale, names from the strings, the control skin, the screens' reworks (UG1 to VK2) | 2026-12-04 to 12-07 |
| TU1 | the tutorial (track EV) | 2026-12-08 |
| TU2 | the guided first steps (track EV): faction mode's, then the persona kits' | 2026-12-21, 2026-12-22 |
| CC1 to CC4 | the character creator (track CC) | 2026-12-08 to 12-15 |
| AN1 to AN5, HX1 | turning worlds, live and odd stars, real star colours, the living sky; the colony's hexes in 3D (track AN) | 2026-12-09 |
| VR1 to VP1 | the picture-slot cards, one kit for controls, one voice for words and figures | 2026-12-09 |
| VQ1 to VT5 | the narrow window, calendar years, the rough screens | 2026-12-14, 12-15 |
| BS1 to BS5 | battles in 3D (track HS) | 2026-12-15 |
| VU1 to VY | the battle screen, the layout pass, battle readability, plain section marks | 2026-12-16 |
| SP1, SP2 | each system's own sky of real stars (track AN) | 2026-12-16 |
| HX2a, HX2b | relief, district and feature models on the colony's board | 2026-12-16, 12-17 |
| Soundtrack | 32 tracks, menu music, the music player (track MU, 0.3.3) | 2026-12-18 |
| Main menu theme | the looped theme and the centred menu (0.3.4) | 2026-12-21 |
| The 1280 pass | no word cut or broken on a console from 800 points up, and a top bar that holds still (`docs/23`, `track-u-1280`) | 2026-12-23 |
| The Codex card | the Codex on the Empire console with headings, titles and counts; a colony's buildings three across at 1440 (`docs/23`) | merged 2026-12-24 |

Sources: `git log main` merge commits and `00-status`. Up to R3b every merge passed a plain gate on the test hosts, and all but R3b left det unchanged, being presentation only; R3b adds the designs' look to the saved and hashed state, and its goldens are re-blessed.

![The Empire console in U1's Astrolabe look](img/screens-u1-after-astrolabe-empire.png)
*U1 (2026-11-28): the Empire console with its Latin mark, engraved rules and gilt selection.*

![The front menu staged over the tilted galaxy](img/screens-uf1-front-menu.png)
*UF1 (2026-11-30): the front menu on a glass plate over the paused, tilted galaxy.*

![The Sol-start Milky Way painting, tilted](img/screens-uf2b-milky-way-medium-tilt.png)
*UF2b (2026-12-01): the Sol-start Milky Way at Medium as an artist's impression, tilted.*

![The Huge spiral galaxy after UF2c](img/screens-d310-spiral-4-huge.png)
*UF2c (2026-12-01): the Huge four-arm spiral at galaxy zoom, its shape carried by the dust (`07 D310`).*

![The Empire console with its hero](img/screens-uf3-console-empire.png)
*UF3 (2026-12-01): the Empire console with the capital's world as its hero, top right.*

![The outliner cards and the round time control](img/screens-uf3-map-outliner-dial.png)
*UF3 (2026-12-01): the outliner's 56 px cards and the round time control at the map's lower right.*

![The ship designer with a capital ship's 3D model](img/screens-r3a-designer.png)
*R3a (2026-12-02): the ship designer, led by the chosen hull as a lit 3D model.*

![The ship designer with a painted frigate Wedge and the style, pattern and colour pickers](img/screens-r3b-designer-frigate.png)
*R3b (2026-12-02): a painted frigate Wedge in the designer, with the style, pattern and colour pickers beside it.*

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| UI framework | egui, to be polished into a high-quality, easy-to-navigate interface | 2026-11-01; restated 2026-11-13 | `07 D2` |
| Art direction | Pre-rendered 3D sprites from scripted Blender, flat vector UI, procedural nebula and planet shaders, aiming at Starsector's look diversity (`D231` and `D311` since moved ships to 3D models) | 2026-11-01; restated 2026-11-13 | `07 D8` |
| Map presentation | Top-down in strategic mode, plus a Starsector-style flight view for travel | 2026-11-13 | `07 D3` |
| Backend | `glow`, by the M0 measurement; `wgpu` removed 2026-11-02. Reversed by `D231` #4; `wgpu` since R1 (2026-11-28) | 2026-11-01 | `07 D19`, `03 §3` |
| Ship lighting | Rendered once from above into atlases, lit by the shader from the system's star | 2026-11-05 | `07 D37` |
| The star's colour on ships | Ships, stations and works take their own star's light, from its side and in its colour, models and sprites alike; battles too. Hyperspace has no star and keeps its own light | 2026-12-23 (the owner) | `docs/41 §4` |
| Planets | Procedural GPU textures on first view, lit rotating spheres; Sol's bodies use fixed public-domain textures | 2026-11-11 | `07 D37`, `D41` |
| Planets close up (PD1) | Relief, a drifting cloud layer, scattering air, sea glint, town lights by population, rings (Sol's as measured, one other giant in ten), larger real maps for Sol; the worlds turn on while paused (the owner's exception) | 2026-12-21 | `23 §8` |
| Shores and background stars (PD2) | Coasts no longer follow the map's axes, on worlds with a generated sea only; the galaxy's background stars are soft and uneven, the brightest up to a black hole ring's light (the owner's pick, "B, livelier") | 2026-12-21 | `23 §8` |
| Real globes (PD3) | Every world a mesh on Standard and High, with relief at its edge, clouds as a shell and maps of 2048×1024 near by; Saturn's rings at the brightness Hubble measured; Mars, the Moon and Mercury in their published colours. Up close the light stands 56 degrees off the line of sight (the owner, 2026-12-23: "56 degrees"), so the night side shows its cities. Low and the browser keep flat discs, lit at 42 | 2026-12-23 | `23 §8` |
| The map's core | A softer glow, and a limit on the map's paint as a whole, so the systems on it show in every galaxy shape; a bar, as the Milky Way has, is painted gold as old stars; every name has a soft plate as strong as the sky behind it is bright, and none on dark sky; where two names would cross (2026-12-24), the less important waits for a closer zoom or the pointer; the main menu's galaxy keeps the full glow (the owner: "A, softer glow", then "Bring back some gold") | 2026-12-22 | `23 §8` |
| Post-processing | None for the look of G1 to G4. Reversed by `D231` #5; bloom and tone mapping since R1 | 2026-11-11 | `07 D37` |
| Art timing | A G-track of four milestones interleaved with the sim; G1 after M8 | 2026-11-08 | `07 D37` |
| GPU budgets | Four GPU rows in `08 §1`, measured on the host's GTX 1060 | 2026-11-11 | `07 D37` |
| Music (first call) | A CC0 bed where one fits, procedural synthesis where none does; a commission or licensed score is a 1.0 call | 2026-11-11 | `07 D37` |
| Planet cache size | 128 KB per layer (256×128 with mips) instead of `10 §2`'s 256 KB per body, to stay under 64 MB; since PD1 160 KB for a world's two maps, 48 of them | 2026-11-14; 2026-12-21 | `07 D83`; PD1 |
| Two atlases | Normal map carries emissive strength in blue; two atlases from three maps, two fetches per pixel | 2026-11-14 | `07 D76` |
| Asset budget room | Only the 2× atlases ship; the normal atlas at 1×; the albedo atlas as lossy WebP | 2026-11-14 | `07 D84`, `D88` |
| Immersive presentation | The fifteen calls of `18 §0`, reversing the `glow` choice and `D37`'s "none" for the coming presentation pass | 2026-11-16 | `07 D231` |
| Music by mood | Leaning orchestral; replaces the soft piano bed; procedural synthesis stays as fallback. Replaces `D37`'s per-era CC0 beds | 2026-11-17 | `07 D238` |
| Track U | The UI/UX pass moves ahead of the MVP on its own track; real-space flight; a live 3D character creator; the Astrolabe look over the command deck. Reverses `D231` #13 and supersedes #7 | 2026-11-28 | `07 D296` |
| Game feel | "Imagery and material over ornament"; milestone UF (UF1–UF5) after R2; IBM Plex; Blender pictures for UF4; MakeHuman (CC0) for the creator | 2026-11-29; answers 2026-11-30 | `07 D304` |
| The galaxy's look | An artist's impression rendered once per world from the galaxy's own density, for every shape | 2026-11-30 | `07 D306` |
| UF3 and U2's layout | Hero top right; compact 56 px outliner cards; the round time control replaces the speed buttons (in U2c, not built) | 2026-12-01 | `07 D309` |
| UI polish | System view first; the Empire console's planet inside a banner; the ledger as in the first mockup | 2026-12-03 | `07 D309`, `docs/23 §8` |
| Galaxy view brightness | Option A: faint stars at galaxy zoom, the painting brightened so the dust carries the shape; stars as before zoomed in | 2026-12-01 | `07 D310` |
| The galaxy map close in | Banks of gas with height, torn rims and gaps on Standard and High in place of the painting's blur; the golden middle browner, with folds; Low and the browser only grow fainter | 2026-12-25 | `docs/23 §UF2b` |
| Ships as 3D models | Option A: a first R3 slice (R3a), one model per size class in the Fleets hero and the designer; sprites elsewhere until R3 proper (3D since in flight, real space, battles and, for warships, the system view) | 2026-12-01 | `07 D311` |
| Hull shapes and paint | Line, Lance and Wedge per class and paint per design, as R3b right after R3a (placed by the spec session) | 2026-12-02 | `07 D312` |

## Not yet built or still open

- **Game feel:** UF4 (Blender backdrops and illustrated event windows) and UF5 (a UI sound kit).
- **Learnability (UL) and the guided first hour (U3):** see "Three depths" above. TU1 covers the first goals and TU2 the guided first steps in both modes.
- **Left from U2 and the polish:** U2c, which was to drop the top bar's speed buttons; the signal rail; a politics room for the Faction layer; PL2 as a milestone.
- **Small faults listed on 2026-12-16 and not rechecked here:** half-empty screens and stand-in art. Those at 800 points wide were rechecked and mended on 2026-12-25, and the letters on a district being built gave way to its symbol the same day.
- **Ships:** hull mods that show, escorts in their clamps, a livery for the persona's own fleet, and models on the galaxy map (`docs/23 §6`).
- **The creator:** CC5 to CC7 (idles and expression, portraits that move, and the other species' bodies), and the heraldry creator. Every character gets a generated face from the creator as the portrait (the owner, 2026-12-04 and again 2026-12-24). Human characters of twenty or more have theirs since 2026-12-24, on the desktop; the drawn bust stays for the other peoples, for companions not hired yet and in the browser.
- **Flight and hyperspace:** `docs/42`'s rules and the rest of its scene, RS4 and ambient freighters.
- **Stars and planets:** the opening film (a draft plan, 45), and Sol's real star catalogue (SP3, held). Nebulae and the backdrop (PD2) are in work.
- **Approved on 2026-12-21, not on `main`:** the full-size painted textures (the texture pack's first files are listed since 2026-12-25 and not published), TX3's remade clothes, and a Very High preset (`DESIGN.md`).
- **R2's deferred pieces:** warming a layer's assets on hover, and notices with a jump button (`docs/23 §5`).
- **Later calls** (`docs/23 §11`): interdicting ambient shipments, piloting the player's other fleets in real space, boarding, voice beyond barks, and whether *Faction* also means the persona's house.
- **Web GPU rows** are not measured (`08 §1`).
- **Species art:** the portrait of every people but the human one is a placeholder bust; the portrait ids are a hook left by M14 (`05 M14`).
- **Free-text names:** an empire's names come from each species' list. The persona's name can be typed in the creator (CC2b, 2026-12-15).
- **Accessibility pass:** 1.0, in M23 (`05`).
- **Owner review:** the `07` call sets still open for review include `D42` (G1's calls) (`DESIGN.md`).

## Discrepancies noted

- **What "0.2" means.** `18 §3.6`'s call 13 described "finish the MVP as built (an internal 0.1); then a presentation pass (0.2, the milestones below)". Release 0.2.0 was deployed on 2026-11-23 with gameplay features and none of R1–U2 (`docs/release/0.2.0-notes.md`, `00-status`). `07 D296` reversed call 13 on 2026-11-28, so the pass no longer waits for the MVP.
- **Shot folders.** The UF2b follow-ups' shots are in `docs/screens/uf2c/`, while UF2c's own shots are in `docs/screens/d310/` (`docs/23 §8`).

## Sources

- 01 Game design: UI screens
- 02 Architecture: rendering and UI
- 03 Tech stack: graphics and UI stack, assets
- 05 Milestones (G1–G4, M14)
- 08 CPU budget: budgets
- 10 Graphics scoping: approach, budgets, milestone track
- 18 Presentation and UI: the owner's calls, milestones
- 23 The UI/UX pass: §0 the owner's calls, §2 the look, §5 layers, §8 milestones and as-built notes
- Research: game feel
- 07 Decisions: `D2`, `D3`, `D8`, `D19`, `D37`, `D41`, `D42`, `D76`, `D83`, `D84`, `D87`, `D88`, `D97`, `D106`, `D153`, `D154`, `D180`–`D182`, `D231`, `D238`, `D296`, `D304`, `D306`, `D309`, `D310`
- Daily summary 2026-12-01
- Screenshots: `docs/screens/u1`, `uf1`, `uf2`, `uf2b`, `uf2c`, `uf3`, `d307`, `d310`, `sc1`
- 00 Status
- DESIGN tracker
- Release notes 0.1.0, 0.2.0

## Related pages

- [Art and graphics techniques](Engineering-Art-and-graphics-techniques)
- [Overview](Overview)
- [Architecture and performance](Design-Architecture-and-performance)
- [Modding and data](Design-Modding-and-data)
- [Roadmap and status](Design-Roadmap-and-status)
- [Flight view](Design-Flight-view)
- [Ground exploration in 3D](Design-Ground-exploration)
- [Factions and characters](Design-Factions-and-characters)
- [Combat](Design-Combat)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Time and modes](Design-Time-and-modes)


---

# Ground exploration in 3D

**Status:** designed, not built, as of 2026-12-21. Scoped in `docs/22` (merged 2026-11-28) and decided by the owner's calls in `07 D294` (2026-11-28). The owner placed it after release on 2026-12-04, and folded surface exploration (PX1) into it on 2026-12-17 (`DESIGN` change log). None of the ground milestones GR0–GR6 is built. Two things they build on are: R1's `wgpu` renderer (2026-11-28) and the character creator's rig (December 2026).

The planet screen's own hexes are already drawn in 3D, as a board of lit prisms with relief and district models (HX1 and HX2, December 2026). That is a different view, covered in [Colonies and surfaces](Design-Colonies-and-surfaces).

Ground exploration and interaction in 3D is the owner's planned expansion after release (DESIGN change log, 2026-11-28 and 2026-12-04). It will add a 3D view of a colony's surface on top of the existing hex sim: the terrain shaped by the hexes, settlements and features, the daily ground front animated, the persona and companions as hero units, and later surface exploration and in-person battles. The view reads the sim through `SimView` and the query channel and changes it only through commands, so it adds no sim systems and no per-tick work (`docs/22 §5`). The persona's hero brigade (GR3) is the one sim rule it brings (`07 D294` G3D-7). [Ground combat](Design-Ground-combat) describes the built hex front that the view will present.

## How it works

### The renderer: the project's own `wgpu` (G3D-1)

The owner chose option A: extend R1's own `wgpu` renderer with a ground view, with no game engine (`07 D294` G3D-1). The scope compared three options (`docs/22 §1`):

| Option | What it is | Why it was or was not taken |
|---|---|---|
| A, taken | R1's backend extended with a ground scene, drawn as a paint callback inside an `egui` panel into its own HDR target | no engine, no version lockstep, no second app loop; every pass knows the idle rule and the budget rows; about 1.5k lines more than Bevy for the same look |
| B | Bevy as the app shell, the UI under `bevy_egui` | the most ready-made passes; ≈ 4–6k lines of migration and a breaking Bevy release about every four months |
| C | Bevy offscreen on a device shared with eframe | the smallest glue and the most fragile (version lockstep, two loops on one web thread) |

Staying on `glow` was listed only for completeness: it would reach roughly a 2012-era look and contradicts `07 D231` #4 (`docs/22 §1`). The ground pieces will be modules, not crates: rendering in `render` behind a `ground` feature, the editor in `ui` behind the dev build, the schemas in `data` (`docs/22 §6`).

### What "interaction in 3D" means (G3D-2)

The owner answered "1 and 2 (for ground combat), eventually 3" (`07 D294` G3D-2):

- **A, a 3D diorama over the hex sim** (GR1–GR4): a strategic camera, today's orders given in 3D, the daily front, exploration and the persona animated.
- **B, in-person real-time battles** for ground combat (GR5), Mount & Blade style, on the `tactics` pattern: one deterministic run, play, watch or simulate, the outcome entering the sim as one command (`docs/22 §7`).
- **C, third-person free roam** on the surface, as a later goal. The scope called it "a second game" and did not recommend it; no milestone is sketched for it (`docs/22 §9`).

### The graphics target (G3D-3)

The owner chose her mid-2010s bar as the Standard preset and the 2017–2020 ceiling as a native High preset later (`07 D294` G3D-3). Neither tier needs ray tracing; the GTX 1060 3 GB has no RT support and WebGPU has none either (`docs/22 §2.1`).

| | Standard: the 2014–2016 floor | High: the 2017–2020 ceiling (adds) |
|---|---|---|
| Lighting | PBR; one sun with 3 cascades at 1536²; PCF; IBL from the sky; baked probe GI per colony | 4 cascades at 2048²; contact shadows; parallax-corrected probes; auto-exposure |
| Ambient occlusion | SSAO at half resolution | GTAO with a bent-normal term |
| Anti-aliasing | SMAA (FXAA at Low) | TAA, with a spatial upscale at Low |
| Atmosphere and fog | analytic sky and height fog | froxel volumetric fog with light shafts |
| Reflections | probes only | SSR on water and glossy surfaces |
| GPU frame at 1440p on the GTX 1060 (planned) | ≈ 9 ms | ≈ 12 ms |
| Web | the whole floor runs on WebGPU at 1080p | froxel fog and contact shadows stay native |

Source: `docs/22 §2.4`. The High items come in GR6 (≈ 0.9k lines) once the floor is verified.

**The art direction** (`docs/22 §2.2`): stylised PBR over procedural terrain, with light, fog and atmosphere doing the work. Each world's sky, fog, haze and sun colour come from its planet class and its star. The hex grid shows as a faint holographic projection on the terrain. Vegetation is sparse instanced alien flora. Brigades are kits in their lineage's armour animated by vertex-animation textures (VAT); only heroes are full skinned characters.

**Terrain** (`docs/22 §2.3`): the G3 planet noise evaluated at a higher frequency for a patch around the colony, shaped by the hex terrain (mountains lift, ocean sinks, craters stamp a bowl). At about 600 m per hex, a 91-hex surface is about 6.5 km across, in one 2048² heightfield at about 4 m per texel. The terrain is cosmetic: heights live on the GPU, never in the sim, and outcomes read only the hex's `terrain` and `feature` fields. Its ground materials are planned in `docs/38`, shared with the colony's 3D board. A later real-time battle that needs line of sight will get a CPU, `libm`-deterministic height function in `tactics`.

### The web tier (G3D-4, G3D-5, G3D-6)

- **Fallback (G3D-4 A):** the 3D ground view will need WebGPU. On WebGL2 browsers the game runs on R1's WebGL2 fallback and the planet screen keeps the existing 2D Ground and surface tabs, so no gameplay is lost; a notice in the Ground tab explains why (`07 D294`, `docs/22 §3.6`).
- **Frame policy (G3D-5 A, taken by the spec session on the recommendation):** on the web the sim keeps its 8 ms slice; the renderer drops resolution to 0.75, then caps at 30 fps while the ground view is open at speed 4 and above (`07 D294`, `docs/22 §5.2`).
- **Assets (G3D-6 A, taken by the spec session on the recommendation):** ≤ 5 MB of ground assets in the 25 MB first download (terrain materials at 512², an impostor atlas, one brigade kit per lineage, the persona's base body; terrain itself is procedural, 0 bytes) and ≤ 40 MB in a streamed Ground HD pack (`07 D294`, `docs/22 §3.5`). Natively everything ships in the install.
- **Constraints:** the web build stays single-threaded, so the renderer, the UI and the sim stepper share one thread; it stays wasm32 (Memory64 is not in Safari), with a budget of ≤ 1 GB of wasm heap with the view open; textures ship as KTX2 in BC7 for desktop and ASTC for mobile; the ground view keeps to ≤ 40 pipelines, all created behind its loading screen (`docs/22 §3.2`–`§3.4`).

### The gameplay hooks the view serves

| Hook | What the view will show | Source |
|---|---|---|
| The hex surface | terrain shaped by hex; hidden hexes under low fog that lifts when surveyed; districts as instanced building clusters by count and level; buildings as landmarks; hazards as set pieces. Hover and click a hex for today's tooltips and commands | `docs/22 §4.1`, `01 §5` |
| Ground combat as a daily front | the front as a glowing line; brigades standing on their hexes; each day's exchange animated across the day; orbital support and bombardment. In RTS a day's animation plays over its wall time and collapses to the result at high speed; in TB the turn plays back as a skippable replay | `docs/22 §4.2`, `docs/15` |
| The persona as a ground unit | the persona and companions as skinned hero characters with species and visible gear, on the hex where they fight | `docs/22 §4.3` |
| Surface exploration (with PX1) | teams or the persona moving hex to hex on timers, reveal sweeps, dig-stage dioramas, danger markers into the front | `docs/22 §4.4`, `docs/17 §3.7` |

**The persona's hero brigade (G3D-7 A).** It will be built with GR3: strength from skills, gear and boons; present on its hex; a death roll saved by a story point (M12b's deferral). Companions lead brigades as heroes (`07 D294`). This is the ground side of the owner's direction that, at equal tech, the persona is a stronger unit in ground combat than anyone else's (DESIGN change log, 2026-11-28; see [Factions and characters](Design-Factions-and-characters)).

**Characters.** `docs/22 §4.3` expected R4's offline portraits to widen to live characters. `07 D296` (U-3) then replaced R4 with a live, rigged 3D persona per body plan that also serves GR3's heroes, so GR3 reuses the rig of the character creator, which is built (CC1 to CC4; `docs/23 §7`, `§8`; see [Presentation and UI](Design-Presentation-and-ui)).

### The editor (G3D-9) and the save hash (G3D-10)

- **Editor (G3D-9 A, the hybrid):** Blender authors meshes, kit pieces, set pieces, impostors and VAT bakes, with export scripts writing glTF and a JSON sidecar of anchors; an in-game `egui` dev editor authors biome and terrain rules, scatter, kit growth, set-piece placement and sky, and previews a sandbox colony, a front by day and a site by stage. Both write `datacheck`-validated JSON that mods can patch. About 1.0k Rust plus about 0.3k Python, phased with GR1–GR4 (`07 D294`, `docs/22 §6.2`). Editor undo is the file on disk.
- **Save hash (G3D-10 A):** the ground presentation files (`ground_biomes.json`, `ground_kits.json`, `ground_sites.json` and the shared `fx.json`) stay outside the content hash that saves and multiplayer compare, so a cosmetic mod never desyncs a game (`07 D294`, `docs/22 §6.2`).

### Budgets

The governing rule: the ground view adds no sim systems and no per-tick work (`docs/22 §5`). The rows proposed for `08 §1` (`docs/22 §5.1`):

| Row | Native | Web |
|---|---|---|
| GPU frame, Standard, 1440p (91 hexes, 40 districts, 20 brigades, a front, orbital fire) | ≤ 9 ms (High ≤ 12 ms, a line only from GR6) | — |
| Same scene, Web Standard, 1080p, Chrome on WebGPU | — | ≤ 16 ms |
| Same scene at Low, 1080p, integrated graphics | ≤ 33 ms | ≤ 33 ms |
| CPU per frame (culling, instances, draw encoding) | ≤ 1.5 ms | ≤ 3 ms |
| Scene rebuild after a snapshot changes the colony's rows | ≤ 0.5 ms | ≤ 1.5 ms |
| Terrain generation on first view (GPU) | ≤ 30 ms | ≤ 80 ms |
| Probe GI bake on first view | ≤ 50 ms total | ≤ 120 ms total |
| Opening the ground view | ≤ 1 s | ≤ 3 s |
| GPU memory with the view open | the preset's texture budget plus 512 MB (`docs/39 §1`) | ≤ 768 MB |
| Resident memory added | ≤ +250 MB | wasm heap ≤ 1 GB total |
| Sim tick cost | 0 | 0 |
| Paused, no input, view open | 0 frames | 0 frames |

Scene limits that keep the Standard frame near 9 ms: ≤ 1.5 M visible triangles, ≤ 1,500 draws after instancing, ≤ 32 shadowed or clustered lights, ≤ 10 skinned characters, crowds on VAT (`docs/22 §5.1`). These rows are a plan to measure, not measurements.

### Milestones

All come after R1 (`docs/22 §7`). The timing call (G3D-8 A) placed them after R1, as the expansion following the presentation pass (`07 D294`). On 2026-12-04 the owner moved them after release.

| # | Milestone | Contents | Est. LOC |
|---|---|---|---|
| GR0 | Probe | the floor's passes on R1's backend at 1440p (DX12, Vulkan and Chrome on WebGPU), pipeline-creation time in Chrome, GPU memory; a go/no-go per pass | ≈ 0.3k |
| GR1 | Terrain and sky | GPU heightfield shaped by hex, quadtree LOD, triplanar materials, water, atmosphere, fog, cascaded shadows, SMAA, the holographic hex overlay, an orbit camera with hex picking, the planet screen's "3D" toggle, the editor's biome panel and sandbox | ≈ 2.2k |
| GR2 | Settlements and features | district and building kits, scatter and foliage, decals, set pieces, LODs and impostors, night lights, SSAO, the probe bake, HD-pack streaming | ≈ 1.6k (+ assets) |
| GR3 | Ground war and heroes | VAT brigades, the front animated, orbital effects, skinned heroes, GPU particles, the Ground tab's controls as a HUD; G3D-7's sim rule (≈ +0.3k sim) | ≈ 1.35k (+ assets) |
| GR4 | Exploration | with PX1 (≈ 2.0k sim): teams moving hex to hex, reveal sweeps, dig dioramas, danger markers | ≈ 0.95k |
| GR5 | In-person battles | a real-time ground battle on the `tactics` pattern, with a CPU height function for line of sight | ≈ 4k engine + 0.8k view |
| GR6 | The High ceiling | TAA with a spatial upscale, GTAO, froxel fog, SSR, contact shadows, auto-exposure | ≈ 0.9k |

GR0–GR4 total about 6.4k lines on top of R1's 2.5k, plus about 0.3k of Blender export scripts. Each milestone's acceptance is its budget rows on the host, the idle frame test, the asset sizes and screenshots for the owner (`docs/22 §7`). Each piece lands with the first milestone that needs it: tile streaming, a material-graph editor, a generic scene graph, ragdolls and physics are refused until a call needs them (`docs/22 §6.3`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| G3D-1 Renderer | A: extend R1's own `wgpu` renderer; no engine | 2026-11-28 | `07 D294` |
| G3D-2 Interaction | A and B, eventually C: the 3D diorama (GR1–GR4), then in-person real-time ground battles (GR5), with free roam as a later goal | 2026-11-28 | `07 D294` |
| G3D-3 Graphics | A: the mid-2010s floor as Standard (≈ 9 ms at 1440p on the GTX 1060), the 2017–2020 ceiling as native High later (GR6) | 2026-11-28 | `07 D294` |
| G3D-4 Web fallback | A: the 3D view needs WebGPU; WebGL2 browsers keep the 2D Ground and surface tabs | 2026-11-28 | `07 D294` |
| G3D-5 Web frame policy | A: the sim keeps its 8 ms slice; the renderer drops resolution, then caps at 30 fps at speed 4+ (the spec session, on the recommendation) | 2026-11-28 | `07 D294` |
| G3D-6 Ground assets | A: ≤ 5 MB in the 25 MB first download, ≤ 40 MB in a streamed Ground HD pack (the spec session, on the recommendation) | 2026-11-28 | `07 D294` |
| G3D-7 Persona brigade | A: the hero brigade built with GR3; companions lead brigades as heroes | 2026-11-28 | `07 D294` |
| G3D-8 When | A: after R1, as the expansion following the presentation pass; moved to after release | 2026-11-28, 2026-12-04 | `07 D294`, `DESIGN` change log |
| Surface exploration | Folded into the 3D ground work instead of a flat version first | 2026-12-17 | `DESIGN` change log |
| G3D-9 Editor | A: the hybrid, Blender plus an in-game `egui` dev editor, both writing validated, mod-patchable JSON | 2026-11-28 | `07 D294` |
| G3D-10 Save hash | A: ground presentation files outside the content hash | 2026-11-28 | `07 D294` |
| Ground heroes' rig | GR3's heroes reuse the character creator's rig; GR3 after CC | 2026-11-28 | `07 D296`, `docs/23 §8` |

## Not yet built or still open

- **Every ground milestone** (GR0–GR6) is unbuilt as of 2026-12-21.
- **The ground materials** are approved from a sample (the owner, 2026-12-21) and not yet built (`docs/38 §8`).
- **GR4** brings PX1, the surface exploration sim (`docs/17 §3.7`), with it (the owner, 2026-12-17).
- **Free roam** (G3D-2 C) is a later goal with no milestone or scope.
- **The budget rows** are planned, not measured; GR0 will fill them in, including whether `wgpu` exposes WebGPU's compatibility mode (`docs/22 §3.1`, `§7`).
- **A runtime animation crate** (for example `ozz-animation-rs`) is to be evaluated in GR3 (`docs/22 §6.1`).
- **Integrated-GPU hardware** for the Low row is the owner's call (`docs/22 §5.1`).
- **The asset volume** (eight species' hero bodies, three lineages of brigade kits, district kits per species set, set pieces) is the long pole (`docs/22 §8`).

## Discrepancies noted

- **Free roam.** `docs/22 §9` calls G3D-2's option C "a second game; not recommended", and `§6.1` ties tile streaming to it; the owner chose it as an eventual goal (`07 D294`). No later source sizes it.

## Sources

- 22 Ground exploration and interaction in 3D: §1 renderer options, §2 graphics target, §3 web tier, §4 hooks, §5 budgets, §7 milestones, §9 the owner's calls
- 23 The UI/UX pass (§7 the character creator, §8 track U's order)
- 07 Decisions: `D89`–`D92`, `D231`, `D294`, `D296`
- 15 Ground combat
- 38 Ground and district textures (the ground materials, and §7 what this view reuses)
- 00 Status (R1's merge, 2026-11-28)
- DESIGN tracker (change log, 2026-11-28; G3D-5 and G3D-6 as autonomous rows)

## Related pages

- [Ground combat](Design-Ground-combat)
- [Presentation and UI](Design-Presentation-and-ui)
- [Factions and characters](Design-Factions-and-characters)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Architecture and performance](Design-Architecture-and-performance)
- [Modding and data](Design-Modding-and-data)


---

# Roadmap and status

**Status:** in progress, checked 2026-12-21. Every MVP milestone is built, and M14 (MVP release 0.1) has two open boxes. Most of 1.0 is built too: in December the combat rework, star types, terraforming's projects, crew, the Incursion rework, game lengths, the precursor threads, the 3D battles, colonies and character creator, and the soundtrack were merged. The latest private release is 0.3.2 (2026-12-17); `main` is at 0.3.4, save version 99.

This page is the build plan of Magna Dominia Astralia: what belongs to the MVP, 1.0 and later; every milestone with one line and its state; how the work is split across concurrent tracks; and what has been released and where. The game is built milestone by milestone by implementer sessions working from the spec, each milestone gated on the test host before the spec session merges it into `main`.

## How it works

### Scope tiers

`SPEC.md §4` defines the tiers and lists their contents:

| Tier | Definition | State |
|---|---|---|
| **MVP** | A complete, winnable vertical slice an outside tester can play for 2–3 hours, natively or in a browser | Built; first released as 0.1.0 on 2026-11-19 |
| **1.0** | The full feature set | In work: the tables below |
| **Post-1.0** | Out of scope, but the architecture must not preclude it | Lockstep multiplayer, a mobile layout, a Steam release of the native build, ground exploration in 3D (the owner, 2026-12-04) |

Decisions that moved the first specification's tiers and numbers:

- **Commodities:** 17, from E1's resource model (`07 D73`; `D4` deferred the count to E1).
- **Techs:** an open tree of 415 techs in eight tiers (`07 D278`, `05 T`).
- **Megastructures:** three scales in MVP, four today (Prima, Maiora, Magna and Grandia Opera Astralia, `07 D277`) (`07 D70`), built in S1 and S2.
- **Combat:** one deterministic tactical engine (play, watch, simulate) with a calibrated resolver, in place of abstract combat alone (`07 D48`, C1, C2).
- **Code mods:** sandboxed WebAssembly in 1.0, not post-1.0 (`07 D49`).
- **Built ahead of their 1.0 slot:** factions as FC1–FC4 (replacing M15's factions), employee modes (M16), trade fleets, subsidies, the Galactic Exchange and smuggling (M17), pacts, vassals and federations (M18a–c), gateway trade and the AI's great-work advisor (M19a, M19c), ethics drift, civics and persona origins (M15a–d, `07 D301`), crises (M20a–e) and robots and synthetics (SY1).
- **Presentation before the MVP:** on 2026-11-28 the owner moved the UI/UX pass ahead of the MVP on a new track U, which reverses `07 D231` call 13 (`07 D296`).

### Milestones

States follow `DESIGN.md`'s key: **built** (merged into `main` and verified), **in progress** (on a track, or partly merged), **designed** (specified, not started). Dates are merge or delivery dates from `00-status`.

**MVP and its additions** (the order in `05` and `00-status`):

| Milestone | One line | State |
|---|---|---|
| M0 | Workspace, pipeline, gate, backend measured (`glow`) | built 2026-11-01 |
| M1 | Galaxy generation and the map | built 2026-11-02 |
| M2 | Time, commands, saves: the simulation engine | built 2026-11-02 |
| M3 | Interstellar exploration and events v0 | built 2026-11-02 |
| M4a | Hex surfaces and colonies | built 2026-11-02 |
| M4b | Pops, the daily economy and the ledger | built 2026-11-03 |
| M5 | Markets, trade network, piracy | built 2026-11-03 (verified 2026-11-04) |
| M6 | Expeditions and features | built 2026-11-05 |
| M7 | Technology, traditions, modifiers, eras, policies | built 2026-11-06 |
| M8 | Ships, combat, starbases, armies | built 2026-11-08 |
| M8b | Starbases as colonies, eight sizes, physical logistics (`07 D39`) | built 2026-11-09 (verified 2026-11-11) |
| G1 | Look and pipeline: theme, icons, star shader, nebula, territory | built 2026-11-12 |
| M8c | Hyperspace: no lanes, the weather grid, corridors, deep space (`07 D43`) | built 2026-11-13 |
| C1 | Small fleet actions on the tactical engine | built 2026-11-13 |
| C2 | Large fleet actions in squadrons | built 2026-11-13 |
| M9 | AI empires and headless balance | built 2026-11-13 |
| P1 | Economy speed-up, exact single-thread rework (`07 D51`) | built 2026-11-14 |
| H1 | Hull catalogue (64 military hulls) and fleet hierarchy | built 2026-11-14 |
| P2 | Moddability and simplicity: registries, saves by name, mod system | built 2026-11-14 |
| S1 | Kilo- and megastructures, ruins | built 2026-11-14 |
| G2 | Ships and stations as lit Blender sprites | built 2026-11-14 |
| S2 | Gigastructures | built 2026-11-14 |
| G3 | Planets and surfaces | built 2026-11-14 |
| G4 | Motion and sound | built 2026-11-14 |
| M11 | Leaders, situations, archaeology, first contact, MVP events | built 2026-11-14 |
| M13 | Turn-based polish and parity | built 2026-11-14 |
| E1 | The resource model, 17 commodities | built 2026-11-14 |
| GC1 | Ground combat on the hex surface | built 2026-11-14 |
| M10 | Diplomacy and war | built 2026-11-14 |
| F1 | The flight view | built 2026-11-15 |
| M12a | Persona: framework, character, personal fleet | built 2026-11-15 |
| M12b | Persona: service, people and legacy | built 2026-11-16 |
| HP1 | Huge-scale economy performance (staggers, dispatch by per-hub source order) | built 2026-11-17 |
| M12c | Persona phase 2: the persona as force multiplier (own-fleet combat keys in both engines, twelve talents with four picks, economy and opinion edge; `07 D295`) | built 2026-11-28 (phase 2; the sources read do not describe a phase 1) |
| M14 | MVP release 0.1 (released, with two boxes open): front end, UI pass, audio, packaging, balance and performance passes, smoke | in progress: balance, budget and smoke boxes ticked; external testers and the production web deploy open (unchanged as of 2026-12-21) |

**Reworks and additions placed after the MVP list** (merge dates from `git log main` and `00-status`):

| Milestone | One line | State |
|---|---|---|
| T1 | Tech tree rework: schema and content, an open tree of 399 techs (`07 D278`) | built 2026-11-23 |
| T2 | Tech mechanics: rating, latch, age gates, diffusion, insight, reverse engineering, the keys' consumers | merged in slices 2026-11-23 and 2026-11-24; `05`'s T2 box stays open for three items left out (`07 D278 §15`) |
| T3 | The AI researches by goals from need and personality | built 2026-11-24 |
| T4 | The tech tree view, Reverse engineer, the Kardashev type events | built 2026-11-24, merged 2026-11-25 |
| T5a | Six trade and intrigue keys, two bench rows, the pace line | built 2026-11-25 |
| T5b | The Dyson rework: a basic Swarm at start, six sections, Sphere, Aperture (`07 D278 §16`) | merged 2026-11-26 |
| T5c | Type I and II gates at 178 and 222 techs, the AI's Collider floor, the knowledge lines (`07 D293`) | merged 2026-11-27 |
| P-CMD | The ship index stays valid across fleet changes; the AI's idle-merge chain fix (`07 D276`) | built 2026-11-23 |
| ST1 | Starbase stations of sections (`07 D284`; save v43) | built 2026-11-24 |
| P-DELIV | Piracy at scale: trade defence by starbase size, beacons, cargo loss 0.02, the AI's answer (`07 D291`) | built 2026-11-26 |
| PERF-D | Dispatch rework: flow-row index, spawn and hub-field search, freight pooled by hub | steps 1–3 built 2026-11-27 |
| O1–O6b | Great works (Opera Astralia, `07 D277`): O1 the model 2026-11-27; O2 22 Prima and Maiora works 2026-11-27; O3 2026-11-28; O4a the works and Dark Matter 2026-11-28; O4b Lux Separatio and Degenerative Collapse 2026-11-28; O5 restoration, capture, Waygates, the Foundry 2026-11-29; O6a the AI side and O6b the UI side 2026-11-30 | built |
| D290 | AI navy scale-up (yard slots, era navy shares, halved capital upkeep, endgame waves; save v52) | built 2026-11-28 |
| D290b | Gas limits navies (refiner sizing, operational burn; `07 D299`; save v53) | built 2026-11-29 |
| D290c | Fuel for fuel-less empires: a minimum defence and fuel through trade | built 2026-11-30 |
| CW0 | Combat rework probes (`tools cw0`, the `tools tiers` skeleton; `docs/24`) | built 2026-11-28 |
| CW1 | The combat damage model: three damage types, armour by hit size, the resolver retuned (`07 D297`, `D298`) | built 2026-11-30 |
| CW2 | Statuses and synergy | built 2026-12-02 (save v61) |
| CW3a–c, CW4a–b | The weapon roster, its tier curve | built 2026-12-04 (saves 67 on) |
| CW5a, CW5c | In-place refits (save 75); the persona's weapon skills | built 2026-12-05 and 2026-12-08 |
| CW6, CW7, CW8 | The resolver's structure, range closing and armour; the accuracy fix; the regression limit at 23 / 22 points | built 2026-12-15. CW9 and CW10 failed their judges and are not merged; three matchups are carried (GitHub issue 1) |
| HB1 | Hull balance by cause: carriers' wings, durability factors for 30 hulls | built 2026-12-17 |
| H2a | Escort groundwork: clamps, `escortCap`, represented-ship counts (`07 D288`; save v55) | built 2026-11-30 |
| H2b | Escorts in combat: the resolver's escort layer, the tactical expand and fold-back | built 2026-12-01 |
| H2c | AI carriers, the Integrated Escorts research, `Ships::refit` (save v59) | built 2026-12-01 |
| H2d, H2e-1 | The AI's capital lean and consolidation; a design carries its escort design (save 91) | built 2026-12-17 |
| H2e-2 | The escort picker in the designer, the figures in the fleet manager | built 2026-12-24 (`track-u-escorts`) |
| D305 | The galaxy's shape: a measured Milky Way for Sol starts, sharper spiral arms | built 2026-11-30; Elliptical central density 2026-12-01 |
| D307 | Job priorities set by the player (four levels, empire-wide with colony overrides; save v56), then the UI controls on track U | built 2026-12-01 (both) |
| D282 I1+I3 | Institutions replace traditions: twelve trees, capacity breakpoints, the office rule (save v58) | built 2026-12-01; I2a built 2026-12-02 (save v60); I2b 2026-12-04 (save v66); I4 and I5 designed |
| AS0 | The AI strength programme's arena, reason codes and baseline audit (`docs/25`, `07 D302`, `D303`) | built 2026-12-01 |
| B' | `det`'s scripted player with staffed offices; its tier-3 deadline back to 60 years | built 2026-12-01 |
| K-pace | Type II restored for AI empires (the first step of `07 D308`) | built 2026-12-02; the AI-planning row is over its limit and carried on the owner's answer (310.6 µs against 300 and 323.7 against 286; no known fix) |
| Gate speed-ups | Gate profile, warm the second test host targets, `-Quick`, one build per host | built 2026-11-29 |

**Presentation pass** (track U, `07 D296`, order in `docs/23 §8`):

| Milestone | One line | State |
|---|---|---|
| R1, A1 | `wgpu` renderer with the WebGL2 fallback, HDR, bloom, PBR glTF; the Blender asset pipeline | built 2026-11-28 |
| U1 | The Astrolabe theme layer | built 2026-11-28 |
| R2 | The five layers as lenses on one camera (part A); the 2.5D camera and seamless zoom (part B slice 1); layer cross-fade and parallax (slice 2) | built 2026-11-29 (all three) |
| UF1 | Game feel: F12 developer overlay, pause menu, IBM Plex type, the staged front end (`07 D304`) | built 2026-11-30 |
| UF2 | The Astrolabe's own widgets and panel material | built 2026-11-30 |
| UF2b | The galaxy as an artist's impression (`07 D306`), with follow-ups the same day | built 2026-12-01 |
| UF3 | A hero on every console, outliner cards, the round time control (`07 D309`) | built 2026-12-01 |
| UF2c | Stars faint at galaxy zoom, the shape carried by luminous dust (`07 D310`) | built 2026-12-01 |
| R3a | Ships as lit 3D models in the Fleets hero and the ship designer (`07 D311`) | built 2026-12-02 |
| R3b | Hull shapes (Line, Lance, Wedge) and paint per design (`07 D312`) | built 2026-12-03 (save v62) |
| U2a, U2b, PL1a, PL1b | The consoles as cards and tables; the polished system view and Empire banner | built 2026-12-03 and 2026-12-04 |
| The look pass and rough screens (UG, UH, UI, VH to VY) | One kit of controls, one voice for text, dates and figures, windows down to 800 points wide, the battle HUD | built 2026-12-04 to 2026-12-16 |
| RS1, RS2, RS3 | Real space inside a system: the persona's position, the flight view, orders and 3D hulls | built 2026-12-04 to 2026-12-07 |
| HS1–HS3, BS0, the dressed fleet | 3D hyperspace; battles in 3D; Meshy hulls, the full set natively and a light set on the web | built 2026-12-04, 2026-12-08, 2026-12-15 |
| HX1, HX2a, HX2b | The colony's hexes as a 3D board, its relief, its district and feature models | built 2026-12-09, 2026-12-16, 2026-12-17 |
| AN1–AN5, SP1, SP2 | Turning bodies, living and odd stars; each system's night sky as a physical star field | built 2026-12-09 to 2026-12-16 |
| CC1–CC4 | The live 3D character creator: body, hair, skin, marks, 22 garments, cybernetics, gear | built 2026-12-08 to 2026-12-15 |
| CC4b | Clothes that fit over each other at every body shape | built 2026-12-21 |
| Sound | A 32-track soundtrack and a music player (2026-12-18); the main menu theme (2026-12-21) | built |
| MB1 | The living main menu | built 2026-12-21 |
| The build panel | The starbase's build list in four groups | built, 2026-12-22 |
| The fleet order cards | A card a fleet under the selected place, its main orders first | built, 2026-12-22 |
| The larger ship view | The designer's ship over the whole console, with zoom | built, 2026-12-22 |
| PD1, PD2 | Planet detail; nebulae and the backdrop | PD1 merged 2026-12-21; PD2's shores and background stars merged 2026-12-22, its nebulae designed |
| PD3 | Worlds as real globes; rocky worlds with real shape and published colours; the night side with its town lights (`docs/41`) | built 2026-12-23 |
| TX0–TX3 | High-quality textures and their memory budgets (`DESIGN.md`, 2026-12-21) | started 2026-12-21; the loading, the budget, the pack's checks, the colony board's cities, its landscape and ground, and the new head merged 2026-12-22 and 23, each ground feature drawn once and all seven districts textured 2026-12-24; the pack is still empty |
| Hyperspace as its own place | Its own scene, slower days while it is open, the ways in from the map (`docs/42`) | built 2026-12-22; its new rules designed |
| 3D warships in the system view | The first step of a world wholly in 3D (`docs/41`) | built 2026-12-22 |
| Civil ships and small groups | A model for every civil ship; the player's own fleets as up to four hulls in the system view (`docs/41`) | built 2026-12-23 |
| Turning starbases | Starbases, habitats and small stations as 3D models in the system view, the starbase panel, the lists and a base's own window (`docs/41 §9`) | built 2026-12-24 |
| The twenty faces | Starting faces mixed from scanned shapes, bone and age, 53 face sliders and Undo; skin close up; a sharper still picture | built 2026-12-24 |
| Hair made of strands | Fourteen hair styles of single hairs, over the clothes on every body; eyes that can close, though nothing blinks yet | built 2026-12-24 |
| The star's light on ships | In the system view and in battle, in the star's own colour (`docs/41 §4`) | built 2026-12-23 |
| The event line | The report under the map is one line of fixed height; its list opens over the map (`docs/23 §8`) | built 2026-12-23 |
| Narrow windows | Task groups, Markets, the Designer and three more screens down to 800 points; every screen at 1280 | built 2026-12-23 |
| Smooth edges | Four samples a pixel in the system view, battles and the galaxy map, on Standard and High; hyperspace follows with its new clouds (`docs/41 §5`) | built 2026-12-24 |
| The top row | Menu stays on the top bar's first row at every width; no name covers the map's keys | built 2026-12-24 |
| The Codex and flagship cards | The Codex card has headings; a colony's buildings stand three across at 1440 | built 2026-12-24 |
| UL, U3 | The rest of track U's order (`docs/23 §8`) | not recorded as built under these names |

**1.0 milestones** (`05`, 1.0 table):

| Milestone | One line | State |
|---|---|---|
| M15 | Factions replaced by FC1–FC4 (`docs/19 §9`, `07 D214`); the rest rebuilt as ethics, drift, civics and persona origins (`07 D301`) | built: M15a (the Authoritarian–Egalitarian rename) 2026-11-29, M15b (ethics drift, reform cost by lean; save v54) 2026-11-30, M15c (30 civics) 2026-11-30, M15d (twelve placeholder persona origins; save v57) 2026-12-01 |
| FC1 | Parties, blocs and wealth classes | built 2026-11-19 |
| FC2 | Notables | built 2026-11-20 |
| FC3 | Patron notable, coalition consent, civil-war sides | built 2026-11-20 |
| FC4 | Intrigue and lords | built 2026-11-22 |
| M16 | Persona: employee modes (commander and leader kits, ranks by favour) | built 2026-11-21 |
| M17 | Trade fleets, subsidies and embargo, Galactic Exchange, smuggling (M17a–d, `07 D275`) | built: M17a and M17b 2026-11-22, M17c and M17d 2026-11-23 |
| M18 | Pacts, vassals, federations, laws, intel in five phases (`07 D279`) | in progress: M18a (pacts) built 2026-11-23, M18b (vassals) and M18c (federations; save v44) built 2026-11-24; M18d (laws) and M18e (intel) designed |
| M19 | Gateway trade links and the AI's megastructure advisor (`07 D283`) | in progress: M19a (gateway trade) and M19c (the AI builds the great work its personality needs) built 2026-11-23; M19b (ascension paths) designed and moved to a later milestone (`05`, 1.0 table) |
| M20 | Crises: marauders, the Recusants, endgame crisis in 3 variants with escalation (`07 D287`) | built: M20a (framework) and M20b (marauders) 2026-11-25, M20c (the remnant) 2026-11-26, M20d-1 (the Incursion, the Ravening, escalation) and M20d-2 (the Machine Uprising) 2026-11-28, M20e (crisis UI and AI response) 2026-11-29 |
| SY1 | Robots, synthetics and machine rights (`07 D289`) | built: SY1a (robots) 2026-11-26, SY1b (synthetics) 2026-11-27 |
| M21 | Modding data packs: pack manager, validation UI (see [Modding and data](Design-Modding-and-data)) | partly built: the manifest, load order and merge rules (P2) and the Mods list with switches (2026-12-07) |
| M22 | Full content: techs, institution trees, 300 events, situations, species packs, portraits, music | in progress: 415 techs, 229 of 300 events, 6 of 10 situations, the soundtrack |
| M23 | 1.0 release: balance, performance (stress year ≤ 15 s), accessibility, itch.io and Steam-ready build | designed |

**Systems added since the MVP list** (merge dates from `git log main`):

| Work | One line | State |
|---|---|---|
| RB0, RB2, RB3a | The AI robustness pass (`docs/28`, `07 D316`): the probe suite, solvency with its churn guard, the sparring bot | built 2026-12-04 to 2026-12-07; RB1's treaty weights missed their judge and are parked, its previews for the player are built |
| RR1, RR2 | One research pool over six slots; knowledge and implementation (`07 D314`, `docs/26`) | built 2026-12-03 and 2026-12-05 (save 73); RR3 designed |
| SC1, SC2 | The scale of money and people (`07 D313`, `docs/27`) | built 2026-12-03; SC3 and SC4 designed |
| SP1a, SP1b, SP1d | The peoples, the species creator, the persona's own people (`07 D285`) | built 2026-12-04 and 2026-12-05 (save 76); SP1c, the home sites and the places for the event chains, built after them, its texts the owner's |
| SP1 (specialist ships) | The Tug tows, the Explorer scouts, Raiders leave wreckage (`docs/40`, `07 D324`) | built 2026-12-21 (save 96) |
| SP2 (the Salvage Ship) | More wreckage where its side holds the field, collected unasked; a lost ship raised one time in four (`docs/40 §2.1`, `07 D342`) | built 2026-12-24 (save 106); its use by AI empires failed its judge (`07 D343`); Boarding and SP3 onward designed |
| GM1, GM-L | The gene pool; leader lifespans and ruler cloning (`07 D286`) | built 2026-12-09 (save 82) and 2026-12-14 (save 85); the rest designed |
| Q1–Q3 | Quality of Life in place of amenities (`07 D317`) | built 2026-12-05 to 2026-12-07 |
| D319 | Replace and upgrade a building in place | built 2026-12-07 to 2026-12-14 |
| TF1a, TF1b, TF1c | Terraforming: world measures, projects, the tab and the AI (`07 D283`) | built 2026-12-04 to 2026-12-14; TF1d designed |
| ST0–ST3, ST5, GC | Real star types and the galactic centre (`docs/29`, `docs/30`) | built 2026-12-09 (save 83) and 2026-12-14 |
| CR0–CR6 | Crew, and four military great works (`docs/32`, `07 D320`) | built 2026-12-13 (save 84) and 2026-12-15 (save 87) |
| GP0–GP6 | Game lengths from 200 to 800 years; the marauders' mid-game return (`docs/33`, `07 D322`) | built 2026-12-14 to 2026-12-16 |
| GC2 | Partisans in conquered colonies (`07 D323`) | built 2026-12-16 (save 88) |
| IN1–IN3 | The Incursion rework: siege answers, decay, salvage, truces (`07 D287`) | built 2026-12-17 (save 90) |
| PR1–PR4, PR6, PR7a | The precursor powers, the Crossing and the Threshold victory, the site threads and codex (`07 D280`) | built 2026-12-05 to 2026-12-15; the rest designed |
| EV0–EV4, TU1, TU2 | Events, archaeology, first-contact encounters; the briefing and first goals; the guided first steps | built 2026-12-05 to 2026-12-21; the persona kits' steps built 2026-12-22 and 23 |
| OR1 to OR6 | The persona's life path and its 32 events; eight empire origins; their screens; AI Origins, on by default in New Game, and the balance checks (`docs/34`) | built 2026-12-21 to 12-23 (saves 92 to 94 and 99); OR2 merged 2026-12-23; the five-year worth check measured 2026-12-25: The Counting House misses, 18 of 21 starts not settled (`docs/34 §7.6`); of the traits four pass, two stand at their line and six don't show in trading (`docs/34 §10.3`) |
| PERF-2, PERF-2b | The performance pass (`07 D300`): the M9 day 15% faster | built 2026-12-07 |
| Exact ledger totals | Upkeep totals kept exactly; freight capacity follows a starbase at once | built 2026-12-23 |
| SP1c, SP1e | The five peoples' home sites, buried until their texts are written; the heirs' event; a human computer empire in a Sandbox (`07 D328`) | built 2026-12-23 |
| The flagship | The player picks the persona's ship, a new rank brings one, a lost fleet starts again; the heaviest warship leads a fleet (`07 D329`, `D330`) | built 2026-12-23 (save 100) |
| Stellar Denial, debt and readiness | Charges that wreck a system's works as an enemy takes it (`07 D325`); debt wears down fleets (`07 D326`) | built 2026-12-23 (save 100) |
| A rare crash | A rounding error in a planet's free jobs could stop the game, in releases 0.3.0 to 0.3.2 too (known fault 65, closed) | mended 2026-12-24 |
| Shared Locks, freight insurance | Allies share Hyperspace Locks (`07 D327`); insurance pays for the freighter | built 2026-12-23 |
| First contracts, happiness | Easier bounties and escorts for a new captain; happiness in whole points | built 2026-12-23 |
| Events by name in saves | Waiting events in saves from 0.3.0 to 0.3.2 load as the right ones | built 2026-12-23 (save 101) |
| Wild space | Finds off the beacon roads, and raiders there from the fifth year (`docs/42`) | built 2026-12-23 |
| Finds near home | A computer empire's science ship picks up lost cargo or a dead beacon near its own systems, one in five years at most (`docs/42`) | built 2026-12-24 |
| Fuel for every fleet | Ports keep a reserve; computer empires in debt keep the refineries their fleets need (`07 D331`, `D332`) | built 2026-12-23 |
| Escort contracts | A freighter to sail beside, one attack on the way, pay when it docks (`docs/43`) | built 2026-12-24 (save 102) |
| War work | An empire at war hires an armed captain for a Blockade, a Raid or a Defend; its enemies answer. The judge's floor of 300 credits a year was missed, so the pay isn't settled. A Raid that pays by the tonne is on `track-st-raid`, judged 2026-12-25. The letter of marque is set aside (`docs/44`) | built 2026-12-24 |
| Sol's small moons | Fourteen more moons at Sol to visit and settle, 21 in all; two hold a deposit. Older saves keep their seven | built 2026-12-24 |
| Fewer incidents for every fleet | Eleven technologies, the Storm Pilots and the Psionic Singularity lower the odds of a hyperspace incident for all of an empire's fleets, by 1 to 6% each; Navigation still for the persona's fleet only (`07 D334`; known fault 38, closed) | built 2026-12-24 (save 103) |
| Worlds' pictures | A small picture of its own globe for every planet, moon and belt in the lists (`docs/41 §9`) | built 2026-12-24 |
| Names over a bright sky | A soft dark plate behind a system's name where the galaxy behind it is bright | built 2026-12-24 |
| Each screen's own place | A screen of the rail opens where you left it; the Log could open empty (known fault 68, closed) | built 2026-12-24 |
| Trade routes, faster | Only the part of a hub's route field behind a changed road is searched again; the same routes | built 2026-12-24 |
| The peoples' bodies | The body list of the five peoples is data, and so are their skins and first head pieces; only New Game's Body page shows any of it (`07 D333`, `D336`) | built 2026-12-24 |
| Starbases in battle | A 3D model that fights: its turrets turn and fire, its shield lights up where it is hit, and it burns and breaks in two (`docs/41`) | built 2026-12-25 |
| Portraits where people serve | Faces on fleets, colonies and starbases, in story windows, for the player's own ruler and for people they know | built 2026-12-25 |
| A faster first start | The main menu no longer waits while the graphics driver prepares the game | built 2026-12-25 |
| Saving in the background | Saves and settings are written beside the picture, and the main menu reads music and saves the same way; not in the web version | built 2026-12-25 |
| Events that hold the map still | While an event waits for an answer, the map behind it takes no clicks and gives no orders; an answered event closes at once, also while paused | built 2026-12-25 |
| The galaxy in depth | On Standard and High the galaxy map has thick, glowing arms when it tilts; Low and the browser keep the flat painting (`docs/41`) | built 2026-12-25 |
| The galaxy close in | On Standard and High the map's gas comes apart into fine clouds as you zoom in (`docs/23 §UF2b`) | approved 2026-12-25, on `track-an-near` |
| Cities in sunlight | Textured cities, mines and farms on the colony board, with a sun that follows the globe, its shadows and a night with lit windows on Standard and High (`docs/38 §8.4`, `§9.7`) | built 2026-12-24 |
| Fleets with weight | In hyperspace ships turn, lean, speed up and brake like heavy craft, escorts each on their own line; up to 12 ships stand for a fleet (`docs/42 §3.4`) | built 2026-12-24 |
| One set of samples | The 3D views share their smooth-edge samples; after a tour of all views the game holds 914 MB of graphics memory instead of 1,428, and 1,171 if the character creator opens straight after a battle (`08 §1`) | built 2026-12-24 |
| Clouds with depth | Hyperspace's clouds as a moving volume on Standard and High, with storms lit from inside and forked lightning; a Soft Lightning setting. Low and the browser keep painted layers (`docs/42 §3.3`) | built 2026-12-24 |
| Fleets that meet | In hyperspace one passes over the other head-on, and at an angle they swing out and pass side by side (`docs/42`) | built 2026-12-24, side by side approved 2026-12-25 |
| Mars and Sol's distances | Mars from NASA's measured heights; the panels of Sol's planets give their measured distances, while the map keeps its orbits evenly spaced | built 2026-12-24 |
| Names that wait | Where two star names would cross, the less important one waits for a closer zoom or the pointer (`docs/23 §8`) | built 2026-12-24 |
| Contracts in the Log | The Log names the contract, the empire and the pay | built 2026-12-24 |
| Events that fit | Events keep to places and times that suit them, and explain the game's own words | built 2026-12-24 |
| Research estimates | A technology's days left stay true after a gift of research | built 2026-12-24 |
| No technology twice | A technology that finished on an empire's planning day could be researched and paid for again (known fault 63, closed) | built 2026-12-24 |
| Portraits | Human characters of twenty or more show a generated face wherever they appear; the browser and the other peoples keep the drawn bust (`docs/23`) | built 2026-12-24 |
| Ships in the lists | Small still pictures of each ship's own model in the designer, the Fleets console, the outliner and the Captain page; in the browser only warships have one (`docs/41 §9`) | built 2026-12-24 |
| Engine plumes | Glowing 3D flames that follow the thrust, on Standard and High; in hyperspace long, tapering ones up to the ship's own length, so a fleet reads from far away (`docs/42`) | built 2026-12-24 |
| Four districts | Industrial, generator, gas and crystal districts as textured models, on colonies in the open air (`docs/38 §9`) | built 2026-12-24 |
| Special buildings | Models of their own for 41 kinds of building in three ages (`docs/38 §10`) | built 2026-12-24, each on a saved place (save 107) |
| A sharper Earth | Heights and city lights twice as fine, close up on Standard and High | built 2026-12-24 |
| A body for your own people | New Game mixes one from the five peoples and humans; the figure is grey, and nothing in play shows it (`07 D336`) | the page built 2026-12-24 |
| Trading that pays its way | A captain's cargo moves the price, and an empire's ports in a system share one. A docked Trader could make hundreds of millions without flying (known fault 50, closed; `07 D339`) | built 2026-12-24 (save 105) |
| Leaders keep their people | A leader who joined another empire, by an offer, by defecting or with their whole empire, took that empire's names and years of life (known fault 64, closed); those who changed sides in an older save stay as they are | built 2026-12-24 |
| Families are of one people | Leaders of different peoples whose family names had the same number in their lists counted as kin: they could inherit, claim a throne or seek vengeance for a stranger (known fault 66, closed) | built 2026-12-24 |
| Beacon roads | The player orders and rebuilds them from a starbase; computer empires link their busiest hubs and mend broken roads (`docs/42`) | built 2026-12-22 and 23 |
| The persona's gaps | Fuel, repairs and readiness at foreign ports, survey charts for the Settler, Assign for hired officers | built 2026-12-22 (save 97) |
| Growing settlements | Cities, mines and farms by size and age on the colony board (`docs/38 §9`) | built 2026-12-22 (save 98) |
| Persona traits | Sixteen, up to three a persona (`docs/34 §10`) | built 2026-12-22 |
| X1–X5 | The Expanse and psionics (`07 D281`) | designed |
| AS1–AS5 | The AI strength programme after its arena (`docs/25`, `07 D302`, `D303`) | designed |
| GR0–GR3 | Ground exploration in 3D (`docs/22`, `07 D294`) | designed; after release (the owner, 2026-12-04) |
| Core offloading | Parallel passes through `sim::par` beyond the harness, and the Cores setting (`07 D240`, `D261`) | designed |

### Tracks

From 2026-11-13 the work runs as concurrent tracks, each an implementer session in its own git worktree and its own host folder (`scripts/gate-remote.ps1 -Track <name>`), with benches locked (`07 D49`). The spec session verifies each milestone with its own host run and merges it into `main` itself, never pushing (`07 D49`).

What each track is working on today is on [Status at a glance](Status#tracks). The areas: C has combat, hulls and fleets; T research, game length and the crises; U the interface; AN bodies, stars and the colony board; HS ships and battles in 3D; RS real space and textures; CC the character creator; EV events and the tutorial; ST star types and origins; M and P the economy and the AI's performance; and TF, GM, PR, SP and CR each built the system they are named for. Until 2026-12-03 there were five: P, M, C, T and U.

Rules the tracks share: each track has its own range of decision ids (for example track P's D150–D169, then D260–D279; `07 D169`, `D260`); one build runs per host at a time, under a host-wide mutex that every gate, bench and host-run holds for its whole run (the spec session, 2026-11-29, `scripts/gate-remote.ps1`); `gate-remote -Bench` also runs smoke and balance, so no track merges an expansion regression (`07 D86`). A second host has been in use since 2026-11-25; plain gates have gone to it since 2026-12-21, and benches to the first host. Track T's `-Quick` line for the repository's `CLAUDE.md` waits for the owner, since that file is hers (`DESIGN.md`, 2026-11-29).

### Releases

| Release | What happened | Source |
|---|---|---|
| **0.1.0 prepared** | 2026-11-19: the version in Cargo, `scripts/package.ps1` building the Windows zip (8.0 MB, with CREDITS, CHANGELOG, licences and THIRD-PARTY for 528 crates) and the web zip (5.8 MB) on the host; not published | `07 D263`, `00-status` |
| **0.1.0 published privately** | 2026-11-19, on the owner's go: tag `v0.1.0` at `3c9094a`; a GitHub release in the private repository with the Windows zip (8.1 MB) and the web zip (5.9 MB), MIT `LICENSE` in both; the web build deployed to the tester room (sereneblossom.gay/tester, invite code only) | `00-status`, `07 D264` |
| **0.1.0 rebuilt in place** | 2026-11-20: no testers yet, so 0.1.0 was rebuilt from `main` with the same version rather than cut as 0.1.1; the tag moved, the zips were replaced and the tester room redeployed. Saves from the 19 November build load in it | `DESIGN.md`, `docs/release/0.1.0-notes.md` |
| **0.2.0 deployed** | 2026-11-23, on the owner's yes: annotated tag `v0.2.0` on `3230cac` (main `275247d` plus the version bump, so without M17b, M17c, M18a, T1 or M17d); the private GitHub release with Windows, web and Linux zips; the tester room updated. Notes approved 2026-11-22. Saves from 0.1.0 load in it | `00-status`, `docs/release/0.2.0-notes.md` |
| **0.3.0** | 2026-12-17: the private GitHub release, after its release gate. The web build did not go to the tester room | `00-status`, `CHANGELOG.md` |
| **0.3.1** | 2026-12-17: the Incursion rework, hull balance and AI navies | `CHANGELOG.md` |
| **0.3.2** | 2026-12-17: the logo on the window, the installer and the shortcuts. The latest release | `CHANGELOG.md`, the GitHub releases |
| **0.3.3** | 2026-12-18: the soundtrack; built on the owner's word without a gate, not published | `00-status` |
| **0.3.4** | 2026-12-21: `main` today; its gate also covers 0.3.3. Not packaged | `00-status` |

**0.1.0's content** (`docs/release/0.1.0-notes.md`): galaxies Tiny to Huge with up to 24 AI empires and a Sol start; hex colonies; pops by species and stratum; physical markets, hubs, freight and piracy; ship design, fleets, a resolver with an optional tactical view, armies and invasions; wars, treaties and commercial pacts; politics and notables (from the 2026-11-20 rebuild); domination and end-year score victories; saves, autosaves, export and import; mods over the JSON content.

**0.2.0's additions** (`docs/release/0.2.0-notes.md`): rebellion and civil war; the Commander and Leader starts in an AI-run empire; intrigue and lords; trade fleets with insurance; colony pacing with civil upkeep; food supply and food buffers; AI improvements; trade routing speed-ups. Known issue: Huge at the design scale runs about 3.0 s a game year with 99 days in 100 under 9.4 ms. Until 1.0, a new minor version may break saves.

### Distribution

| Aspect | Current rule | Source |
|---|---|---|
| Target platforms | Native primary, though the web is the goal; since 2026-11-18 the native client is the real target and the web build an optimisation showcase that stays single-threaded | `07 D18`, `D240` |
| Storefront | The sereneblossom.gay storefront | `07 D9` |
| Repository | Private GitHub repository `magna-dominia-astralia` (renamed on 2026-11-24 from `magnum-dominium-astrale`) | `07 D10`, `DESIGN.md` |
| Testing room | The web build in the invite-only tester room at sereneblossom.gay/tester | `00-status` |
| Windows | x64 zip and a per-user Inno Setup installer from `scripts/package.ps1` on the host (since 2026-12-07); unsigned, so SmartScreen asks once | `07 D270`, `03 §9` |
| Linux | x86-64 zip from the release workflow, with `libasound2-dev`; built, not tested | `07 D270` |
| macOS | Out of the release matrix for 0.1.x: it needs a Mac to test and sign | `07 D270` |
| Web | `trunk build --release`; PWA manifest and a network-first offline service worker; IndexedDB saves | `03 §9`, `07 D152` |
| Licence | MIT for the code; assets keep their own licences (CC0 and those in `CREDITS.md`) | `07 D264` |
| Later channels | itch.io as a 1.0 addition; Steam post-1.0 | `03 §9`, `SPEC.md §4` |
| Version shown | `CARGO_PKG_VERSION` in the main menu; saves record it | `03 §9` |

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Spec confirmed for M0 | The owner confirmed D18-A and D8-A and accepted every other recommended option | 2026-11-01 | `07` top, `00-status` |
| Name | Magnum Dominium Astrale (`D1`), then renamed Magna Dominia Astralia | 2026-11-13; renamed 2026-11-16 | `07 D1`, `D233`, `DESIGN.md` |
| Distribution | The sereneblossom.gay storefront. Replaced `D9`'s first recommendation (GitHub Releases plus Cloudflare Pages) | 2026-11-13 | `07 D9` |
| Concurrent tracks | P, M and C after M8c, each in its own worktree; the spec session merges, never pushes | 2026-11-13 | `07 D49` |
| Build then test | The owner tests at the end; implementer sessions do not block on per-milestone play-tests | 2026-11-03 onward | `00-status` passes ("the owner tests at the end") |
| Autonomous MVP drive | The spec session drives toward the MVP in a loop, logging every ambiguous call in `DESIGN.md` for review | 2026-11-14 | `DESIGN.md` |
| Presentation timing | Finish the MVP, then the presentation pass | 2026-11-16 | `07 D231` call 13 |
| Huge judged at the design scale | 3 s a year and 12 ms at ≈ 450–1,000 colonies | 2026-11-18 | `07 D239` |
| Licence | MIT | 2026-11-19 | `07 D264` |
| 0.1.0 in place | Rebuilt as 0.1.0 rather than 0.1.1 while no testers exist | 2026-11-19 | `DESIGN.md` |
| Release workflow | Windows only from the host's `package.ps1`; macOS out for 0.1.x; Linux fixed and shipped untested; a real Windows installer "at some point" | 2026-11-20 | `07 D270` |
| Tech tree rework | Open tree of about 400 techs, built by track T in T1–T5 | 2026-11-21 | `07 D278` |
| UI pass moved up | A new track U builds the UI/UX pass ahead of the MVP, reversing `D231` call 13 | 2026-11-28 | `07 D296` |
| Combat rework order | CW0 → CW1 → H2 → CW2–CW6 on track C after D290 | 2026-11-28 | `07 D298` |
| PERF-2 timing | A performance and code-shortening pass waits until the systems are final | 2026-11-28 | `07 D300` |
| AI strength | Competence-first difficulty; the AI strength programme scoped in `docs/25`, built after CW6 with AS0 on the first free track | 2026-11-29 | `07 D302`, `D303` |
| Economy AI | Track P after AS0 and D307, with K-pace first; AS5's economy part moved ahead of CW6 | 2026-12-01 | `07 D308` |
| Research rework | Disciplines, six slots, knowledge and implementation, to track T; scoped in `docs/26` with the owner's four calls (merge `52a98f8c`) | 2026-12-02 | `07 D314` |

## Not yet built or still open

- **M14's open boxes:** three external testers completing a game to year 100 without a blocking bug, at least one on the web; the web build deployed to production, and save export and import checked on Chrome, Firefox and Safari (owner-manual) (`05 M14`).
- **Storefront mechanics** (builds, licence keys, web hosting) for `D9`, and **code signing**, which costs money (`07 D270`): the owner's calls.
- **macOS build:** out until there is a Mac to test and sign on (`07 D270`).
- **Designed 1.0 milestones:** M18d (federation laws), M18e (intel), M19b (ascension paths), M21 to M23.
- **Parts of started systems:** every row above marked designed or in progress.
- **Carried bench rows:** the war-storm day (GitHub issue 2) and the AI plan row (issue 3). [Performance](Engineering-Performance) has the figures.

## Discrepancies noted

- **0.1.0's platforms.** `00-status` records the 2026-11-19 publication with the Windows and web zips only ("No Linux build yet (the host's WSL has no Rust toolchain)"), while `docs/release/0.1.0-notes.md` lists a Linux zip "built by GitHub Actions and not tested". The notes also describe a 2026-11-20 in-place rebuild, and `07 D270` (2026-11-20) fixed the Linux workflow, so the Linux zip may date from the rebuild; the sources do not say.
- **What "0.2" means.** `18 §3.6` still describes the presentation pass as "0.2, the milestones below" under the owner's 2026-11-16 timing call (`07 D231` call 13). Release 0.2.0 shipped gameplay work and none of the presentation milestones, and `07 D296` (2026-11-28) reversed call 13, moving the pass ahead of the MVP on track U.
- **M12c's phases.** The merge of 2026-11-28 is named "M12c phase 2", and `05` has no M12c section; the sources read do not say what phase 1 was or whether it was merged.

## Sources

- SPEC.md, scope tiers
- CHANGELOG.md, README.md
- 05 Milestones, 1.0 milestones
- 00 Status
- DESIGN tracker
- 03 Tech stack: CI, distribution
- 18 Presentation and UI: milestones
- 07 Decisions: `D1`, `D9`, `D10`, `D18`, `D49`, `D70`, `D73`, `D231`, `D233`, `D239`, `D240`, `D263`, `D264`, `D270`, `D275`, `D277`, `D278`, `D279`, `D280`–`D310`, `D313`, `D314`
- 22 Ground 3D scope, 23 UX pass, 24 Combat rework, 25 AI strength
- Daily summary 2026-11-30, 2026-12-01
- `git log --first-parent main` (merge commits since 2026-11-23), `git tag`, the GitHub releases
- Release notes 0.1.0, 0.2.0; `docs/release/README.txt`
- `scripts/gate-remote.ps1`

## Related pages

- [Status at a glance](Status)
- [Overview](Overview)
- [Architecture and performance](Design-Architecture-and-performance)
- [Modding and data](Design-Modding-and-data)
- [Presentation and UI](Design-Presentation-and-ui)
- [Time and modes](Design-Time-and-modes)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Starbases](Design-Starbases)
- [Megastructures](Design-Megastructures)
- [Progression](Design-Progression)
- [Factions and characters](Design-Factions-and-characters)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Trade and logistics](Design-Trade-and-logistics)
- [Events and crises](Design-Events-and-crises)
- [AI and victory](Design-Ai-and-victory)
