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
