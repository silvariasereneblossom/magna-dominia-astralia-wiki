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
