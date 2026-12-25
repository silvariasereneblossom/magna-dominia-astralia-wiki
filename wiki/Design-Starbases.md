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
