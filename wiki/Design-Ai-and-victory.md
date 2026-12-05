# AI empires and victory

**Status:** built, with an AI strength programme in progress, as of 2026-12-04. AI empires (M9, with M10's war AI, the `07 D237` budget, M19c's works advisor of 2026-11-23 and `07 D290`'s navy budget) and the score, domination (counting vassals since M18b, 2026-11-24) and economic victories (M14) are built; the ascension victory and the score's crisis term are not. Of the AI strength programme (`07 D302`, `D303`, `docs/25`), AS0 (the arena, reason codes and baseline audit) merged on 2026-12-01; AS1 to AS6, including the difficulty rework, are not built. The economy AI of `07 D308` is partly built: the AI budget fixes and R2's cash reserve (switched off) merged on 2026-12-04. Of the AI robustness pass (`docs/28`, `07 D316`, 2026-12-03), RB0, the probe suite, merged on 2026-12-04: `tools probe --shadow` (the planning-day figures beside a filled twin, so a 30-day ring misread shows as a 29/30 error), `ai::rule` ablation through `tools arena --ablate`, and metamorphic tests; RB1 to RB3 are not built.

AI empires play the same game as the player: the same rules, the same command API, the same markets, so their economies are real and can be traded with, blockaded or starved. Each has a personality that weights what it builds, researches, signs and attacks, and it plans once a month on its own staggered day. A game ends at the end year with the highest score, or earlier by domination, economic dominance or (when built) ascension; endless mode removes the end year.

## How it works

### What the AI is (built, `01 §13`)

- **Same rules, same commands.** The AI issues the same `Command`s as the player, including market trades and trade policies; its plan is validated like any player's (`01 §13`, `07 D218` call 9). In Era I every AI exploits its home system (stations, domes, habitats) and researches the Hyperspace Drive before anything interstellar.
- **Cadence.** Each AI empire runs its planner once every 30 days on its own planning day and a cheap reactive layer every day; its markets, growth and research resolve daily like everyone's. The reactive layer walks only the contested set: an AI's unarmed fleet idle in a contested system leaves for home, and armed fleets fight or disengage by the combat rules (`07 D55`). Each plan is timed against a CPU tripwire (250 µs × calibration, judged on each empire's median of nine timings, `07 D110`; [Architecture and performance](Design-Architecture-and-performance)).
- **No special treatment.** The AI takes the same colony founding gate and civil upkeep as the player, and the same mitigations; only the persona's skills are the player's (the spec session's reading of `07 D273`, DESIGN).

### Personalities

Personalities are data: they set utility weights and diplomatic weights. Built content (`data/content/ai.json`) holds five:

| Personality | War power ratio (`07 D116`) | Notes |
|---|---|---|
| Expansionist | 1.5 | |
| Industrialist | 2.0 | |
| Militarist | 1.0 | taxation one step up at war |
| Trader | 3.0 | immigration Open |
| Scholar | 3.0 | |

`01 §13` also lists Isolationist for the MVP and Xenophobe-Purifier for 1.0.

**Policies by personality** (`01 §13`, `07 D55`): Xenophile immigration Open and refugees Accept, Xenophobe Closed and Refuse, Trader Open, the others at the defaults; no personality changes the commerce policy. Taxation moves one step up on a planning day with a ledger deficit and one step down with a surplus above 12 months of upkeep and vitality < 0.95.

### The AI economy (built, `07 D237`)

One budget per AI empire, kept in the sim, refreshed before each plan and saved:
- a forecast of recurring income, committed upkeep (builds and colonies in flight and their sprawl step), and a margin against a reserve of 3 months of upkeep (`reserveMonths`);
- the supply balance for food, energy, alloys, rare metals and goods;
- every commitment priced by its marginal recurring cost;
- a **priority ladder:** restore the reserve by selling surplus; after 3 plans in deficit, shed the building with the least output value per upkeep; fix forecast shortages at the colony with the most idle pops; then grow within the headroom (colonies, upgrades, military, pacts).

**Expansion pace:** a colony ship is built only while the empire's colonies (starbases aside) plus colony ships in flight stay under 8 plus its pops over 40 (`07 D237`, the spec session's call). The colony founding gate of `07 D273` (pops ≥ `colonyStep × m(m + 1) / 2`, m the planetary colonies past 10) applies too. AI empires score colony sites by supply resilience (`07 D274`).

### What the player sees the AI do

| Area | Behaviour | Source |
|---|---|---|
| Diplomacy | one treaty a plan, peace first, one rival, commercial pacts from year 25 with 2 hubs and the reserve met | `07 D116`, `D242`; [Diplomacy and war](Design-Diplomacy-and-war) |
| War | declares on the weakest contact it outguns by its ratio ÷ (1 + the coalition's war-hawk weight); attacks at twice the power standing; invades on ground combat's front | `07 D116`, `D217` |
| Traditions | adopts or takes a perk in the personality's tree order when unity covers the cost | `07 D55` |
| Research | six goals from need and personality, which the engine's walk works toward (T3, built 2026-11-24) | `07 D278` |
| Great works | once a year, one work at a time within the month's margin: the Kardashev gate's work first, then a beacon while a starbase is in a pirated region, then a kind it holds none of, then its personality's need (M19c) | `07 D278 §15` call 8, `D277` (advisor row 7), `D283` call 5 |
| Situations | picks the fastest-falling approach it can afford | `07 D86` |
| Politics | concedes one demand a plan to its most-supported agitating party; suppresses only when it cannot concede | `07 D214` |
| Operations | sabotage, steal tech, rig, assassinate against rivals and the player's empire (never the persona), one live at a time | `07 D219` |
| Trade | embargoes its rivals; runs up to two smuggling routes into rivals that ban a good it makes in surplus | `00-status` (M17b, M17d) |
| Leaders | never hires leaders; generated unpaid notables fill its heir and council seats (8, cap 12) | DESIGN (FC2 calls) |
| Contracts | its planning day issues the persona's contracts | `01 §13`, `§19` |
| Stations | one order a plan at its largest starbases: the station tier their size allows, else a section in its warships' leading lineage, weapon and defence by turns, within the month's margin (ST1, merged 2026-11-24) | `07 D284`, `00-status` |
| Navy | a navy budget of 6 / 12 / 20 / 26% of income by era, weighted to capitals; fleets spread across starbases by capacity; fuel planned for its targets | `07 D290`, `D299`; [Ships and fleets](Design-Ships-and-fleets) |
| Job priorities | none: the AI keeps every job at normal priority; `07 D308` is to set them for what is already short | `07 D307` (amended 2026-12-01), DESIGN |

### Difficulty (built, `07 D55`)

`GameSettings.difficulty` applies one row of `government.json` to the AI empires at the start, as modifier rows:

| Level | Effect on AI empires |
|---|---|
| Cadet | −25% job output |
| Captain (default) | none |
| Admiral | +10% output, +10% research |
| Grand Admiral | +25% output, +10% research |

`01 §13` also gives Grand Admiral +1 free hub and full map visibility; neither is built, and the AI reads only its own visibility (`07 D55`). `07 D303` call 8 drops the free hub and keeps the full map for the rework below. An AI-run empire 0 under the Employee kits gets no difficulty rows (`07 D218` call 10).

### The AI strength programme (`docs/25`)

The owner's question (2026-11-29): "difficulty modes in games like this tend to consist of giving the AI extra resources - I wonder how robust we can make our AI before having to resort to that" (`07 D302`). Her three calls: competence first, scope a strength programme now, and sliders for precise difficulty. She answered the scope's eleven calls the same day (`07 D303`, `docs/25 §9`). The programme has seven milestones, about 7.3k lines (`docs/25 §7`):

| Milestone | Contents | State as of 2026-12-02 |
|---|---|---|
| AS0 | The arena, the reason codes, the audit | built, merged 2026-12-01 |
| AS1 | Honest information and the square-law strength model | not built |
| AS2 | The war planner (objective, staging, retreat, reach, reserve) | not built |
| AS3 | Diplomacy: the aggression record, the threat term, coalitions | not built |
| AS4 | Exploit bots and their fixes | not built |
| AS5 | Coherence and the economy | not built; its economy part moved ahead as `07 D308` |
| AS6 | The difficulty rework | not built |

AS1 to AS6 follow CW6 of the combat rework (call AS-10), in that order (`07 D303`; `docs/25 §7.1`). Every milestone after AS0 is kept only on a measured win in the arena (`docs/25 §7`).

**The arena (AS0, built).** `tools arena` plays a candidate AI against the baseline in mirrored seat halves over deterministic seeds (`07 D303`, AS0 as built). A game is scored by a composite share: 0.5 pops, 0.25 tech cost and 0.25 Kardashev rating, with no fleet power and the dead ranked last (call AS-1). A change is kept on a pentanomial sequential test on mirrored pairs (ε = 0.05, α = β = 0.05, at most 600 pairs), plus a held-out check from seed 5001, the balance boxes, det and the bench lines (call AS-2). Each plan addition must carry a matching cut or wait for PERF-2, and the `07 D55` tripwire stays (call AS-3). AS0 is det-neutral: the goldens did not move.

**The reason codes (AS0, built).** 32 codes noted at 45 decision sites, kept for 360 days at runtime (not saved or hashed) and answered by `Query::AiWhy` (`07 D303`, AS0 as built). Track U's "Why?" links read them (`docs/25 §10`).

**The loss audit (AS0, built).** `tools arena --audit` probes battle outcomes, war targets, dry fleets, idle credits, stalled builds and conquests (`docs/25 §2`). Its baseline findings (64 seeds to y150) rank the upgrades (`07 D303`, AS0 as built):
- War is passive: the navy sits idle in 92% of empire-months at war, and battles fought with a quarter of the side's navy or less are 59% of battles.
- Declarations dog-pile: 163 of 276 are on an empire already at war.
- Growth stalls: constructions are stalled in 20% of monthly samples, and 2 of 64 empires reach Kardashev Type II by y300 (the baseline, before K-pace: 10 of 64 on K-pace's 8 seeds).
- AI seats sit over the admin cap in 57% of empire-months.

### The upgrade list (AS1 to AS5, designed)

Designed and not built as of 2026-12-02 (`07 D303`, 2026-11-29; `docs/25 §3`). The upgrades are ranked by expected strength per microsecond of plan CPU:

| Upgrade | Milestone |
|---|---|
| Honest information: the AI plans from its own visibility, except at Grand Admiral and above or with the full-map toggle (call AS-8) | AS1 |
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

Designed and not built as of 2026-12-02 (`07 D303`; `docs/25 §4`). Eight scripted players in `tools`, each probing one weakness: B1 Bait, B2 Rear raid, B3 Peace cycling, B4 Hidden navy, B5 Ratio edge, B6 Market squeeze, B7 Starbase sponge, B8 Fuel trap. Their yields table is rerun before each AS milestone merges (`docs/25 §10`).

### The difficulty rework (AS6, designed)

Designed and not built as of 2026-12-02 (`07 D302` calls 1 and 3, `D303` calls 6–9 and 11, 2026-11-29; `docs/25 §5`). Below the default the AI will play worse rather than lose resources: a narrower search, reactions slowed by the world's own timestamps, named habits per empire and hashed noise among its top three choices (call AS-7). Captain and Admiral play at full strength with no edge. Six presets (call AS-6):

| Preset | Competence | Aggression | Opportunism | Edge | Full map |
|---|---|---|---|---|---|
| Cadet | 35 | −1 | 0 | none (today's −25% output goes) | off |
| Lieutenant (new) | 70 | 0 | 0.5 | none | off |
| Captain (default) | 100 | 0 | 1 | none | off |
| Admiral (Hard) | 100 | +1 | 2 | none (today's +10% / +10% goes) | off |
| Grand Admiral | 100 | +1 | 2 | +25% resource gain, +10% research (today's, call AS-8) | on |
| High Admiral (new) | 100 | +2 | 2 | +50% resource gain, +25% research, +25% build speed, −20% upkeep, +15% growth, +25% influence and unity | on |

The values are `docs/25 §5.3`'s. The owner confirmed High Admiral's name and numbers ("Yes, as proposed", `07 D303` call 6); the arena's ladder sets the final numbers. Admiral's aggression +1 means war ratios × 0.85 (`docs/25 §5.3`).

**Sliders** (call AS-11): one competence slider with an Advanced fold for its three parts (candidates weighed, reaction delay, mistake rate); aggression and opportunism; six edge sliders on existing modifier keys (resource gain, research speed, build speed, upkeep, growth, influence and unity) plus a full-map toggle; and world pressure (crisis strength and timing, pirate and marauder intensity). They live in the new-game settings and the save header. Each is checked by the arena's ladder to move strength the right way (`docs/25 §5.5`). Old saves migrate to the preset of the same name, with Cadet's and Admiral's old rows removed and a notice shown once (call AS-9).

### The economy AI (D308, designed)

Designed and not built as of 2026-12-02 (`07 D308`, the owner's direction of 2026-12-01). Her words: "need to tune economy AI so it balances energy construction, materials/goods production, and trading. Needs to proactively tune job priorities in response to projected shortages, and possibly have some predictive calculation (ideally without adding too much overhead)." The reason is AS0's audit: stalled constructions, "sell: credits under the reserve" at 25–46% of all reasons, Kardashev Type II at 2 of 64 empires, and AI empires over the admin cap. The spec session's reading, to review:
- **A forecast once per AI plan,** projecting every commodity's net flow over 6–12 months from totals the economy already keeps, with no per-tick work.
- **Three levers:** job priorities through `07 D307`'s command, construction weighted by projected deficits (energy works against materials, goods and alloys), and trade (buy ahead of a gap, sell a surplus, a cash reserve sized from the forecast).
- **Guardrails:** hysteresis, a cap on priority commands per plan, and reason codes for each lever.
- **Acceptance:** an arena win against the current AI, the 8-seed balance (Type II back inside `07 D278 §1`'s window, fewer stalled constructions, less reserve selling), and the AI-plan row inside its tripwire.

It runs on track P as AS5's economy part, ahead of AS1 to AS6. Its first step, K-pace, finding which merge broke the Type II pace, merged on 2026-12-02: the AI-planning row is over its limit and carried on the owner's answer (310.6 µs against 300 and 323.7 against 286; no known fix). D308's step 0 (a missing input ordered after a refused food producer) was tried and dropped the same day, and its forecast failed its own test on 2026-12-02 (right 5.5% of the time against the 50% set beforehand) and was dropped. Most shortages it found were lasting, not new. The AI's price fix (what new jobs make and draw was read at a thirtieth) merged on 2026-12-03, on the owner's accepting that it missed its AI-planning time rule. The owner then chose D308's next form: job priorities for what is already short, coupled with building a cash reserve. A read-only probe comes first. Her energy call ("Fold into D308") stays open for later. The probe stopped the job priorities half (they could help in 6.2% of short cases), because most short jobs are full or missing. She then chose R2 for the reserve: below it, an AI's other upkeep orders wait too, while supply and food never wait. A read-only look asks why AIs don't build more workplaces. None of it is built as of 2026-12-03.

### Victory (built, M14)

The game ends at the end year (default 300) or earlier by a victory. Victories are checked yearly; a won game marks the winner and opens the end screen with the scoreboard, Continue playing, Main menu and New game, and the sim runs on if the player continues (`07 D98`). **Endless mode** (end year 0) disables the end year.

**Score**, kept yearly and shown in the top bar and on the end screen (`01 §14`, `07 D98`):

```
score = 0.5 × pops
      + 2 × colonies                       (starbase colonies aside)
      + 0.02 × researched techs' base cost
      + 0.001 × cumulative trade value
      + 10 × completed tradition trees     (adopted with every perk)
      + fleetPower / 100
      + eraBonus                           (0 / 50 / 150 / 400)
      + 500 × crises defeated              (waits for the crises)
```

| Victory | Rule | Status |
|---|---|---|
| Score | the highest score at the end year | built |
| Domination | one empire holding 60% of the colonised planets' pops, its vassals' pops counted (M18b, `07 D279`) | built |
| Economic | 50% of galactic cross-empire trade tonnage through the empire's hubs (source or destination market a hub or one of its spokes), judged monthly in months with at least 30 tons moving, for 20 consecutive years (`07 D146`) | built |
| Ascension | complete an ascension path and build its capstone megastructure | designed; waits for the ascension paths ([Progression](Design-Progression)) |

**Balance targets** that bear on the AI (`01 §18`): by year 50 at least one commercial pact in the galaxy and at least one war; by year 100 galactic Era III and ≥ 2 hubs in the median empire; by year 200 no empire eliminated by economics alone and ≥ 1 empire knowing every MVP tier-3 tech. `tools balance` judges them on seeds 1–3 (`07 D147`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| AI behaviour in M9 | Traditions in personality order; the Trader's immigration Open; difficulty as modifier rows without Grand Admiral's free hub and full map; the reactive layer on the contested set | 2026-11-13 | `07 D55` |
| AI plan tripwire | Judged on the dearest empire's mean of 12 real planning days, each the median of nine timings (`07 D308`, 2026-12-03; one tick before that, `07 D110`); build loops capped at 8 tries a plan | 2026-11-14, 2026-12-03 | `07 D110`, `07 D308` |
| AI war and navy | Diplomacy advisor, war by power ratio, war orders, invasions through ground combat | 2026-11-14 | `07 D116` |
| AI economic model | One budget per AI empire in the sim with a priority ladder (replaces the separate colony-ship, warship and credits guards) | 2026-11-17 | `07 D237` |
| AI commercial pacts | From year 25 with 2 hubs and the reserve met on both sides (replaces `07 D116`'s "no commercial pact of its own") | 2026-11-18 | `07 D242` |
| Empire size | Founding gate and civil upkeep paced by pops, for every empire alike | 2026-11-21 | `07 D273` |
| AI and the great works | The AI builds the great works as part of development, triggered by having the resources | 2026-11-23 | `07 D278 §15` call 8 |
| AI operations | AI empires run operations against rivals and the player | 2026-11-21 | `07 D219` call 1 |
| AI megastructure advisor | The great work its personality needs, one at a time, within its margin (built in M19c, 2026-11-23, folded into T2's `ai::works`) | 2026-11-23 | `07 D283` call 5, `D277` |
| Scores and victories | Score kept yearly; domination and end-year score built; economic victory after M10 | 2026-11-14 | `07 D98` |
| Economic victory | Monthly windows, a 30-ton floor, 20-year streak | 2026-11-16 | `07 D146` |
| Ascension capstones | New capstone structures, designed with the paths later | 2026-11-23 | `07 D283` call 3 |
| AI navy scale-up | Hundreds of capitals per major AI empire by the late game; navy share of income by era | 2026-11-25 | `07 D290` |
| Competence-first difficulty | Lower levels play worse; default and Hard at full strength with no bonus; only the top tiers get a resource edge; an AI strength programme; sliders | 2026-11-29 | `07 D302` |
| The AI strength programme's calls | Composite arena win, SPRT keep rule, pay-as-you-go CPU, square-law strength, coalitions drawn by aggression, six presets with High Admiral, competence by search, lag, habits and noise, Grand Admiral kept with the full map, old saves to the same-named preset, AS0 first and AS1–AS6 after CW6, competence and six edge sliders | 2026-11-29 | `07 D303`, `docs/25 §9` |
| The economy AI | A forecast once per plan drives job priorities, construction and trade, ahead of projected shortages | 2026-12-01 | `07 D308` |

## Not yet built or still open

- **The rest of the works advisor.** M19c built the advisor by need (`07 D283`); `07 D277`'s O6 will add the rest of its §13 (the best energy work by output over bill, storage, deficits, weapons by personality).
- **The ascension victory** and its capstones, after the ascension paths.
- **The crisis score term**, after M20.
- **The AI strength programme, AS1 to AS6** (honest information and the strength model, the war planner, coalitions, exploit bots, coherence, the difficulty rework with six presets and sliders): designed (`07 D302`, `D303`, `docs/25`), not built as of 2026-12-02; scheduled after the combat rework's CW6.
- **The economy AI** (`07 D308`): its forecast test failed (above); R2's cash reserve merged on 2026-12-04 with its switch off; RB2, the solvency step, merged on 2026-12-05 (question 29, A), keeping AI budgets in the black with a recovery order. Its churn guard followed the same day: an AI no longer sells within 30 days what its own market buys bought, while its governors' stock purchases stay sellable.
- **The AI robustness pass** (`docs/28`), as of 2026-12-04: RB0 (the probe suite) is queued for the test host; RB1 (war-joining) is parked for a read-only probe of its growth cost (question 36, A); RB3a's sparring bot keeps its bar of top two in 16 of 32 (question 27, A).
- **Grand Admiral's full map.** Kept by `07 D303` call 8 and to be built in AS1 (`docs/25 §5.3`); not built. Its "+1 free hub" from `01 §13` is dropped (`07 D303` call 8).
- **The open proposals of `docs/25 §9`:** the aggression record's weights, its 20-year half-life and the lead term of −10 await tuning or the owner (`07 D303` call 5).
- **Stale text to fold:** `07 D146` still says only a player with commercial pacts can win economically, written before `07 D242` let AIs propose pacts.

## Discrepancies noted

- **Personalities.** `01 §13`: "Personalities (data): Expansionist, Industrialist, Militarist, Isolationist, Trader, Scholar, Xenophobe-Purifier (1.0)." `data/content/ai.json` holds five: expansionist, industrialist, militarist, trader, scholar. No decision found removes Isolationist or defers it.
- **What the AI may know.** `01 §13`: "AI never gets information it should not have except at Grand Admiral (sees full map)", and `07 D55`: "the AI reads only its own visibility". `07 D279` answer 7 (2026-11-22): "Intel is the player's only (A): the AI keeps reading the truth", and rule 15 ends "The AI reads the truth." The sources do not say whether the AI's exact reading of foreign fleet power, economy and tech counts is meant to override `01 §13`'s rule, or whether `01 §13` covers map visibility only. `07 D303` call 8 (2026-11-29) settles the design going forward: every level plays from its own visibility except Grand Admiral and above or the full-map toggle (`docs/25 §3.1`, built in AS1). Until AS1 is built, the as-built behaviour is `07 D279`'s.
- **`01 §13`'s difficulty text.** `01 §13` still lists today's difficulty with Grand Admiral's "+1 free hub", which `07 D303` call 8 drops; `07 D303` lists `01 §13` among the docs to bring in line when AS6 is built.

## Sources

- 01 §13 AI empires, 01 §14 Victory, 01 §18
- 05 M14, 05 M10
- 07 decisions: `D55`, `D86`, `D98`, `D110`, `D116`, `D146`, `D147`, `D214`, `D217`, `D218`, `D219`, `D237`, `D242`, `D273`, `D274`, `D278`, `D279`, `D283`, `D284`, `D277`, `D290`, `D299`, `D302`, `D303`, `D307`, `D308`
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
