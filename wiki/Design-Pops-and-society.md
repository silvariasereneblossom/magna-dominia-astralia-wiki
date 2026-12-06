# Pops and society

**Status:** built, as of 2026-12-02. Cohorts, jobs, happiness, migration, skill and taxation in M4b (`07 D24`, `D26`–`D28`); the per-colony stagger in HP1; halt growth in M-DEFICIT; civil upkeep with `07 D273`; party politics on cohorts in FC1; robots and synthetics in SY1 (`07 D289`; SY1a merged 2026-11-26, SY1b 2026-11-27); Stellaris's eight ethics and ethics drift in M15a and M15b (`07 D301`; merged 2026-11-29 and 2026-11-30); player-set job priorities (`07 D307`; merged 2026-12-01). Genemodding (`07 D286`, GM1–GM4) is designed and not built.

Population is held as fractional cohorts per colony, species and stratum rather than as individual pops. Cohorts are born and die as two separate flows, fill jobs by stratum, consume a basket that responds to prices, grow happier or unhappier toward a target, learn skill by working, migrate by gravity across hyperspace, and earn income that the state taxes and that builds the colony's private wealth. Two machine strata, robots and synthetics, work beside them. These are the levers through which the player's policies reach output, growth and stability.

## How it works

### Cohorts and strata

A cohort is `{ planet, species, stratum, count: float, happiness: 0–100, skill: 0–1, ethics: float[8] }`. The organic strata are **worker**, **specialist** and **ruler**; SY1 appended **robot** and **synthetic** as indices 3 and 4 of `strata.json` (`07 D289`; see [Robots and synthetics](#robots-and-synthetics-built)). A slave stratum is named for 1.0 in `01 §6.1` and is not built. A planet typically has 3–9 cohorts. A cohort's ethics vector is set at creation as `0.7 × empireVec + 0.3 × speciesVec` and then drifts monthly (M15b; see [Ethics on cohorts](#ethics-on-cohorts)). Cohorts that exist at game start have skill 0.5. When pops join a cohort (births, promotion, migration) its happiness, skill and ethics become the count-weighted means. No per-pop entity exists anywhere (`07 D14`: fractional cohorts).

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
- `pop.growth` modifiers (Rapid Breeders) multiply fertility; `pop.mortality` modifiers (Clinic, Medic: −5% each) multiply mortality.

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
- **The AI sets no priorities** as of 2026-12-02 (the spec session's call, 2026-12-01): every AI empire keeps the content defaults. A rule raising government jobs over 0.95 of the admin capacity was built and dropped; it starved producer jobs and raised the AI-plan row to 407 µs against its 315 µs tripwire. When the AI changes priorities is `07 D308`'s forecast (track P), not built.
- **The controls:** a picker on each planet Jobs row (the colony override; "Empire's" clears it) and a collapsed "Job priorities" grid on the Empire screen, government jobs first. An "Offices unstaffed (N)" top-bar chip shows while sprawl is over the admin cap and government jobs stand open (`07 D307`, `docs/23 §8`).
- **RTS and TB:** identical.

| Mechanic | Rule (per 30 days, applied daily) |
|---|---|
| Promotion | `min(freeWorkers, 0.1 × openSpecialistJobs) × (0.5 + skill)` pops move from the worker cohort to the specialist cohort (same species); ruler promotion likewise from specialists |
| Demotion | specialists unemployed for 180 days move back |
| Unemployed | still consume |

Job outputs scale with designation (+15%), stability, skill, adjacency and service, vitality, species traits, techs, buildings and edicts. The job table itself is on [Economy and resources](Design-Economy-and-resources).

### Consumption basket

| Stratum | Food | Consumer goods | Luxuries |
|---|---|---|---|
| Worker | 1.0 | 0.25 | 0 |
| Specialist | 1.0 | 0.5 | 0 (0.25 under Comfortable) |
| Ruler | 1.0 | 1.0 | 0.5 |

Per pop per 30 days. The **living standard** policy scales goods and luxuries (Austere 0.6× and no luxuries, Standard 1×, Comfortable 1.4× with specialists gaining 0.25 luxuries) and trades consumption for happiness (−10 / 0 / +10). Food never scales.

**Price elasticity** (`07 D24`). Demand is `basket × livingStandard × priceFactor_c`, with `priceFactor_c = clamp(1 − elasticity_c × (price_c / basePrice_c − 1), 0.5, 1.25)`. Elasticity: food 0, goods 0.5, luxuries 1.0, everything else 0. Pops buy less of what is expensive before it runs short; the scaling costs happiness as `priceStrain`.

### Happiness and stability

```
ethicsMatch     = 5 × Σ_{p ∈ empire poles} points_p × (cohort[p] − cohort[opposite(p)])     // −15..+15; +10.5 at game start
happinessTarget = 50
          + livingStandardMod
          + ethicsMatch
          + amenitiesMod           // clamp((amenities − 0.5 × pops) × 2, −20, +10)
          − shortagePenalty        // food 25×(1−foodSat); goods 20×(1−goodsSat); luxuries 10×(1−luxSat) for strata with luxuries
          − habitabilityPenalty    // (80 − hab)/4 when hab < 80
          − unemploymentPenalty    // 10 if the cohort has ≥ 0.5 unemployed pops
          − crowdingPenalty        // 15 × max(0, crowding − 1)
          − priceStrain            // Σ over goods and luxuries of 5 × max(0, 1 − priceFactor_c); at most 5
          − taxStrain              // 20 × max(0, taxRate − fairTax)
          + prosperity             // min(5, wealth / (20 × pops))
          + eventMods + party approval
happiness += (happinessTarget − happiness) × 0.1 per day
stabilityTarget = weighted mean happiness (ruler ×2, specialist ×1.5, worker ×1) + fortressBonus + modifiers − 20 × piracyOfSystem
stability += (stabilityTarget − stability) × 0.1 per day
```

`foodSat`, `goodsSat` and `luxSat` are 30-day rolling means of daily satisfaction.

| Stability | Effect |
|---|---|
| < 10 | revolt risk |
| < 25 | −25% output; the unrest situation starts |
| > 60 | +5% output |
| > 80 | +10% output |

As built in M11, an unrest revolt costs its colony happiness and stability, not empire influence (`07 D86`). FC1's party approval moves members' happiness by ± (approval − 50) / 5 (`01 §9.4`).

### Migration (`07 D24`, `D26`)

```
border(s, d) = 1     same empire, or a migration treaty (1.0)
             = 0.5   d's immigration is Open
             = 0.25  d's immigration is Selective and the cohort's skill ≥ 0.6 or its species already lives on d; else 0
             = 0     d is Closed, s's emigration is Closed, or s and d are at war
standardPull = clamp(0.5 + 0.5 × livingStandard_d / livingStandard_s, 0.5, 1.5)
attract(d, stratum) = freeJobs_stratum(d) × (0.5 + hab_d/200) × (1 + happiness_d/100) × clamp(1.5 − crowding_d, 0, 1)
                      × border(s, d) × standardPull / (1 + cells(s, d) / 2)²
leavers per 30 days = (0.002 × count + 0.02 × (unemployed + (happiness < 30 ? count : 0))) × (displaced ? 5 : 1)
```

- Every colony recomputes, on its 30-day governor timer, the three most attractive destinations per stratum among the colonies of any empire within 16 cells across open hyperspace, and caches them.
- A cohort whose best cached destination beats its own colony's `attract` by 1.2× sends its leavers in one packet to the best of them, and none while the packet would be under 0.01 pops (`minPacket`, `07 D242`).
- **Displaced** cohorts (colony starving, under bombardment, conquered within 5 years, or stability < 20) leave at ×5, move at a threshold of 1.0, and read the destination's refugee policy (Accept 1, Refuse 0) instead of its immigration policy.
- Policies: immigration Open / Selective / Closed (default Selective), emigration Free / Closed, refugees Accept / Refuse, each with a 1-year lock. Sedentary halves `leavers`.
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
| Prosperity perk Guilds | a skill modifier (`01 §6.8`) |
| Synthetics (SY1b) | synthetic cohorts start at 0.75 (`machines.synthSkill`), then learn by the organic rule |
| 1.0: Athenaeum | empire `pop.skill_gain` +25% |

Whatever the modifiers, the factor is 1.0 at skill 0.5, so the opening is unchanged.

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
- **Private wealth** is spent on private construction on zoned hexes ([Colonies and surfaces](Design-Colonies-and-surfaces#placement-adjacency-and-service-07-d29)), paying each day's draw and any credits in the bill. The **Levy** edict seizes 50% of every colony's wealth for 100 influence and −10 happiness empire-wide for a year. Conquest destroys half of a colony's wealth.
- **Tolerance** (`tax.tolerance`): Fiscal Administration (society tier 1, +0.05), Automated Audit (tier 3, +0.05), the Corporate Charter civic (+0.05, trade value +5%), the Prosperity perk Fair Levies (+0.05). With all four, Punitive settles at vitality 0.85 instead of 0.65.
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
| Ruler trait `centralizer` | colonyPops −0.10, popUpkeep −0.10 |
| Persona `planning` ranks 1/2/3 | colonyPops −0.05 / −0.10 / −0.15 |
| Persona `bureaucracy` ranks 1/2/3 | popUpkeep −0.05 / −0.10 / −0.15 |

The AI takes the same rules with no handicap; only the persona's skills are the player's (DESIGN, 2026-11-21).

### Ethics on cohorts

Cohorts carry an 8-vector, two poles per axis, each axis summing to 1, over Stellaris's eight ethics (`07 D230` call 1) on four axes: Authoritarian–Egalitarian (renamed from Collectivist–Individualist in M15a, merged 2026-11-29, `07 D301` call 6), Militarist–Pacifist, Materialist–Spiritualist, Xenophile–Xenophobe. The vector feeds `ethicsMatch` in happiness. FC1's monthly politics day also moves each cohort toward the material bloc of the jobs it works (Mining, Logistics, Researchers, Bureaucracy, Soldiers), its unemployed share back to unaffiliated; that is bloc membership, separate from ethics (`01 §9.4`; details on [Factions and characters](Design-Factions-and-characters)).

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

- **Politics:** demand rows that count only for empires holding machines. Materialist wants rights not Outlawed and Spiritualist Outlawed or Servitude; after M15a, Authoritarian demands state robots, Egalitarian social robots, and the owners class private robots (`07 D301` M15a). Labour maps to FC1's wage-earners class and Rentiers to owners (DESIGN, 2026-11-26).
- **Opinion:** Citizenship +5 with Materialist and Xenophile empires; Outlawed −10 with Materialist ones; Labour Protection +5 with Egalitarian ones (after M15a).
- **The AI** takes a grade by personality (industrialist and militarist Servitude, expansionist and trader Limited rights, scholar Citizenship); a Spiritualist-ruled AI takes Outlawed; an Egalitarian-ruled AI owns its robots socially and never automates fully, and an Authoritarian-ruled one owns them by the state (`07 D301` M15a). Any AI leaves Full Automation once idle workers pass 10% of its workers.
- **M20's Machine Uprising** draws its colonies from `pops::synth_colonies`: colonies with at least 1 synthetic pop, highest synthetic share first, never the capital, at most 15% of the empire's colonies; robots never rise ([Events and crises](Design-Events-and-crises)).
- **The Synthetic ascension path** (`07 D289 §6`, three projects converting organics into synthetics) is designed and not built; it comes with the ascension paths' milestone after SY1.
- **RTS and TB:** assembly, wear and reverting run daily inside the pops step; the grades, `UpgradeRobots` and `Resettle` are commands; both modes alike.

### Genemodding (designed)

Genemodding is designed and not built (`07 D286`, the owner's gene-pool model and nine calls, 2026-11-23; phases GM1–GM4, no track assigned as of 2026-12-02). The owner replaced a sub-species draft with a pool modelled on RimWorld's genetics, "except less restrictive". Every name is a placeholder.

- **The gene pool.** Each species in an empire will have one pool: its founding traits at 100% plus up to eight genes (traits from the species trait list, every trait eligible). Each gene has a **share**, the fraction of that species' pops in the empire who carry it, and its effect scales with the share; at 99.5% it is fixed at 100%. Carriers are not split into separate cohorts, so genemodding never adds a cohort. A gene, or a founding trait, can be bred out the same way (`07 D286 §2`).
- **Propagation** ("with births and with research"), settled once a month per empire: `share += (1 − share) × (births × reach + edit)`, where `reach` is 0.25 + 0.15 per Genetics Lab (at most 1.0) and `edit` is 0 / 0.01 / 0.025 for funding Off / Standard / Intensive. Funding costs 0.05 or 0.15 society research per pop of the species per 30 days. Immigrants dilute the share with their source pool's (`§3`).
- **Cost.** Inserting a gene is a special project of at least 120 days costing `400 × |cost| × (1 + 0.012 × techsKnown) × 1.5^over` society research, where `over` is how far complexity (the sum of positive trait costs) exceeds the baseline (species points 2, plus the negative traits' costs, plus techs). Negative traits raise the baseline, and removing one is priced as inserting a positive (`§4`).
- **Upkeep.** Traits carry their own upkeep in food, goods, luxuries, energy (a new `pop.energy` basket line) or credits, scaled by the share; founding traits are proposed upkeep-free so openings do not move (`§5`).
- **Access.** A new tech, `genome_mapping` (society · biology · tier 3), opens the pool, 2 genes and the Genetics Lab (two Geneticist jobs, 3 society research each); later biology techs raise the cap to 4, 6 and 8 and the baseline (`§6`).
- **Risk and politics.** A pool over its baseline rolls once a year at 1% per point over (the owner halved the proposed 2%) for an Unstable Genome entering at 10%. A **genetic stance** policy (Banned, Therapeutic by default, Directed, Unbound; 5-year lock) sets what is allowed, and Spiritualist, Materialist and Egalitarian parties gain demands on it (`§7`).
- **The persona's genome** follows the same baseline and cost rule: a gene takes hold at 100% after a procedure at a colony with a Genetics Lab (90 days of convalescence, 10% rejection); 1, 2 and 3 genes by tech plus one from the path; children inherit the genome and clones keep it; eight persona-only traits (`§8`).
- **The Biological path** is three special projects (Directed Evolution, Clade Mastery, Perfected Form), as the psionic path is, with no ascension-perk slot. Its capstone is the **Worldseed**, a new Grandia work that makes barren rocky worlds in its radius (6, 10, 14 cells by stage) settle as surface colonies for the builder's species. Biological combines with Psionic; Synthetic excludes it (`§9`; [Megastructures](Design-Megastructures)).
- **Where effects land:** as empire modifier rows scaled by `share × the species' share of the empire's pops`, as founding traits are today; habitability traits are kept per species (call 7). The AI scores every eligible trait against its needs (call 9).

| Phase | Contents | Est. LOC |
|---|---|---|
| GM1 Gene pools | the `genepools` table, insertion and removal, the monthly settlement, funding, effect rows, upkeep keys, habitability traits, the pool screen | ≈ 800 |
| GM2 Risk and politics | instability, the stance policy, the demands, the opinion term | ≈ 300 |
| GM3 The persona | the persona genome, the procedure, rejection, inheritance, clones, designed children | ≈ 350 |
| GM4 The path | three projects, path traits, the Worldseed; built with M19b | ≈ 600 |
| AI | across the phases | ≈ 400 |

The total is about 2,450 lines of Rust. Order: GM1 → GM2 → GM3 after T1, then GM4 with M19b once the Psionic (`07 D281`) and Synthetic (`07 D289`) scopes are folded (`07 D286 §14`). `07 D285 §13` asks GM1 to fold the trait vector for every people, so pops living outside their founding empire carry their traits.

### RTS and TB

Every rule above runs inside the daily tick (or its 5-day stagger) and every player lever (policies, Resettle, HaltGrowth, the Levy) is a Command applied at a tick boundary, so both modes behave alike; TB resolves the same days over a turn.

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Quality of Life | Amenities become Quality of Life: a floor of 0.5 a pop, then Comfortable, Good and Excellent tiers needing 0.5·pops + c·pops^1.2 (c 0.10/0.25/0.50), giving happiness +3/+6/+10, output +2/+5/+8% and migration pull ×1.10/1.20/1.35; governors and the AI build for the next tier | 2026-12-05 | `07 D317`, the owner |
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
| Genemodding | A gene pool per species in an empire (shares rising with births and research, cost climbing over the baseline, per-trait upkeep), the persona's genome, a genetic stance policy, the Biological path and the Worldseed | 2026-11-23 | `07 D286` |
| Robots and synthetics | Two machine strata keyed by maker; the Assembly Plant building only for open jobs; four machine-rights grades; automation and robot-ownership policies (the owner's own rules); the Uprising drawn from colonies with synthetics | 2026-11-25 (built 2026-11-26/27) | `07 D289` |
| M15 ethics and drift | Authoritarian–Egalitarian by lived conditions, the old poles mapped by meaning, drift monthly per empire | 2026-11-29 (built 2026-11-29/30) | `07 D301` |
| Job priorities | Player-set priorities, empire-wide with colony overrides, four levels, every job normal by default; the AI keeps the defaults until `D308` | 2026-11-30 (built 2026-12-01) | `07 D307` |

## Not yet built or still open

- **Genemodding** (`07 D286`, GM1–GM4): no track assigned. Open for the owner (`§16`): three readings of her words (energy carried by per-trait upkeep; every trait eligible with no hard complexity cap; founding traits free of upkeep), and the names.
- **Robots and synthetics, the rest:** the Synthetic ascension path (`07 D289 §6`); whether it combines with Psionic, whether Citizenship's synthetics may lead parties or stand in elections, and the names, all the owner's (`§12`).
- **The AI's use of job priorities** waits for `07 D308`'s forecast (track P).
- **Wages** (jobs paying credits per pop, floating with vacancies) and **age bins** per cohort, deferred to 1.0 (`07 D24`).
- A slave stratum, migration treaties, and migration routed through the inbound ring instead of same-day arrival (1.0).
- A per-colony tax override (1.0).
- 1.0 skill hook: the Athenaeum (the ascension paths left M19 for a later milestone, `07 D283`).

## Discrepancies noted

- **Update cadence.** `01 §6.2`, `§6.5`, `§6.6` and `§6.8` describe births, deaths, happiness, stability, migration and skill as daily ("daily, at 1/30 of these rates"; "happiness += ... each day"); `07 D175` and `00-status` (HP1, merged 2026-11-17) say "Pop growth and happiness run per colony every 5 days; jobs stay daily". The later decision is taken as current; `01 §6` has not been updated.
- **Migrant split.** Within `01 §6.6`, the `leavers` line's comment says "per cohort, split across the cached destinations by attract", while the prose below says a cohort "sends its leavers in one packet to the best of them" (`07 D242`). The prose and `07 D242` are taken as current.
- **Faction term.** `01 §6.5` lists "eventMods (+ factionMod, 1.0)" as a 1.0 term, while `01 §9.4` says "FC1 replaced this sketch" with members' happiness changing by ± (approval − 50) / 5, and `00-status` records FC1 merged into `main` on 2026-11-19.
- **Job priority levels.** `01 §6.3` still reads "player-adjustable −1/0/+1, default from designation", while `07 D307` built four levels (0 off to 3 high, every job's default 2) merged on 2026-12-01 per `00-status`.
- **Machine strata in `01`.** `01 §6.1` still lists "(1.0: slave, robot)" and says ethics drift is 1.0, while `00-status` records SY1a and SY1b (robot and synthetic strata) merged on 2026-11-26 and 2026-11-27 and M15b (drift) on 2026-11-30.
- **The Robots and synthetics pillar.** `docs/DESIGN.md`'s Pillars row gives the status "designed (`D289` …); `05 SY1` … on track M between M20c and M20d", while `07 D289`'s "Built: SY1a / SY1b" blocks and `00-status` record both phases built and merged (2026-11-26, 2026-11-27).

## Sources

- 01 §6 Pops, strata, jobs: §6.2, §6.3, §6.4, §6.5, §6.6, §6.8
- 01 §7.9 Taxation, private wealth and vitality, §7.3 Jobs
- 01 §9.3 Ethics and drift, §9.4 Factions, §9.5 Government, civics, policies, edicts
- 07 decisions: `D14`, `D24`, `D26`, `D27`, `D28`, `D33`, `D86`, `D175`, `D214`, `D230`, `D241`, `D242`, `D264`, `D266`, `D273`, `D285`, `D286`, `D289`, `D301`, `D307`, `D308`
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
