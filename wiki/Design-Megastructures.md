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
