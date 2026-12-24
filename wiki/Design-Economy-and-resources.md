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
