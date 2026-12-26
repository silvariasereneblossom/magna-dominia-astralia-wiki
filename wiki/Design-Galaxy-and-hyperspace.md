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
