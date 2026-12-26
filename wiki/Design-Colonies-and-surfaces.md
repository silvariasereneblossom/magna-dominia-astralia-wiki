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
