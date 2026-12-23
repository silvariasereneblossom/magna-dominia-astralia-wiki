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
