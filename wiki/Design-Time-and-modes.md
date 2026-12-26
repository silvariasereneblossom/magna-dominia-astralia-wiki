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

**In the hyperspace view** (`docs/42 §3.2`, the owner, 2026-12-22: "A seventh") every speed passes days at a seventh of its usual rate while the 3D view is open. Pausing or changing speed there keeps the part of the day still to come, and an order shortens it to a usual day at most. Only the app's driver knows; the simulation's days are the same.

**Crisis pause** (`07 D287` call 3, M20e, merged 2026-11-28). A crisis's start, the fall of one of its seats, portals or hives, and its defeat pause the RTS clock. A stage step only notifies. Before M20e no major event paused the game except the flight view's "Pause on Incident", so this is its own Settings toggle, "Crisis Pause", on by default. TB never pauses for it.

### The round time control

UF3 (`07 D309`, the owner's call of 2026-12-01, merged 2026-12-01) added a round time control at the map's lower right (`docs/23 §8`). In RTS it holds pause and five speed pips; in TB it holds End Turn with the turn number. The owner chose that it replaces the top bar's speed buttons. Those buttons still stand: the milestone that was to remove them, U2c, was never built, and later passes reworked them. Otherwise both clocks show the same layout.

### The turn-based clock (TB)

A turn runs in four phases:

1. **Planning** (simulation halted). The player issues commands; they are queued, shown as pending, and can be revoked at no cost (the × on each row of the report strip's list, while no tick runs). Pending commands are part of the save.
2. **End Turn.** The batch is locked and tagged with the tick it applies on, tick 1 of the turn. Movement orders are continuous once issued.
3. **Resolution.** One `step()` call a day of the turn. With the hyperspace view on a fleet, the days that fleet spends in hyperspace play one at a time, seven seconds each, until they end or the player skips (`docs/42 §3.2`). Reactions during resolution come only from standing orders (fleet stance, market policies, auto-build), never from new input. AI planners run on their planning days inside the resolution, as in RTS.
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
