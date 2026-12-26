# Performance: goals, decisions and caveats

**Status:** current as of 2026-12-21. Figures are test-host rows quoted from `00-status`, `07`, the `DESIGN.md` change log and the GitHub issues, each with its date; none was re-measured for this page. The second performance pass (PERF-2, `07 D300`) merged on 2026-12-07. Over their lines when last measured: the AI plan (issue 3), Huge at year 300, and CPU while idle and at speed 3. The war storm's worst day has been inside its line since 2026-12-17, when the line moved to 75 ms; its issue 2 is still open.

CPU cost is the project's first engineering constraint (`SPEC.md`, `08`). This page states what the goals are, where the measurements stand against them, which design decisions produced the measurements, which attempts did not pay, and how far the comparison with the reference games can be trusted. The full budget table and the engine's structure are on [Architecture and performance](Design-Architecture-and-performance); how the numbers are produced is on [Testing and benchmarking](Engineering-Testing-and-benchmarking).

## Goals

The governing statement is `08`'s opening: the game must stay cheap on the CPU at every point of a game on a Huge galaxy, "in a way that Stellaris and older RimWorld-style tick loops do not". Four goals follow from it.

| Goal | Line | Source |
|---|---|---|
| A paused game costs nothing, but for the turning worlds of an open system or the planet screen (the owner's exception, PD1, 2026-12-21) | 0% CPU, no wake-ups; under 50 ms of CPU over 60 paused seconds with the sound off, at most 600 ms with music (the owner, 2026-12-25) | `08 §1`, `§5` |
| Normal play is a rounding error | speed 3 at Medium year 150 takes ≤ 3% of one core natively, ≤ 8% on the web; in an open star system and on a colony's board ≤ 15% (the owner, 2026-12-25) | `08 §1` |
| The late game stays fast on the largest map | Huge year 300 at the design scale (≈ 450–1,000 colonies): one game year ≤ 3 s, worst tick ≤ 12 ms | `07 D234`, `D239` |
| Headroom for far more content than the MVP ships | the stress profile (Huge, ≈ 1,200 colonies, ≈ 6,000 cohorts, ≈ 40,000 ships, 20 commodities, crises active): one game year ≤ 15 s | `08 §6` (the owner's ceiling) |

Two rules govern how the goals are held:

- **A miss is fixed in the algorithm, never in the map.** "If a milestone misses a budget by more than 2× after algorithmic work, the fix is an algorithm, an incremental update or a stagger, never a smaller galaxy" (`08 §6`).
- **Content may spend the headroom; the architecture may not** (`08 §6`). A feature that adds per-tick work is judged on its cost per colony, so a larger world is told apart from a slower simulation (`DESIGN.md` change log, 2026-11-20 and 2026-11-24).

The reference machine is the test host: a virtual machine with 8 logical cores of a Ryzen 5 5500 and 20 GB, Windows Server 2025, release build. `08 §1` treats it as close to the 2020 laptop CPU the budgets were written for.

## Where the measurements stand

| Row | Goal or line | Latest recorded | Record |
|---|---|---|---|
| Medium year 150, daily tick | 300 µs as designed; 6.77 µs a colony since 2026-11-26 (`07 D291`) | 5.73 to 5.89 µs a colony on the second test host (2026-12-26, three runs), 5.97 to 6.10 without that day's four changes. On the first: 6.64 to 6.70 with joint-12 (2026-12-24), just inside the line; 7.0 to 7.2 with joint-9. Between the two the trade dispatch lost 5 to 8% of the day on three saved worlds (the second test host). Earlier that day: 8.15 to 8.31 with the finds near home, 9.10 to 9.32 without them in the same sitting. Before: 6.3 to 7.4 on 2026-12-13 to 12-16. 2026-12-07, with PERF-2: 3,319.6 µs, under its line; main without it read 3,908.7 µs in the same session (−15%). Before: 5.10 µs a colony on 2026-11-24, 6.79 on 2026-11-28, 9.2 on 2026-12-01 (against 8.05 at that run's calibration) | `00-status`; `07 D300` |
| Medium year 150, speed-5 throughput | ≥ 1,500 ticks/s as designed; 143,600 ticks × colonies a second from 2026-11-26 | 622 ticks/s (2026-11-23); 366 ticks/s against 363 (2026-11-28); 318 against 323 (2026-11-29, D290b); 296 (2026-12-07, PERF-2); 287 to 294 with the finds near home and 256 to 263 without them, against about 335; 345 to 353 with joint-12 against 350 to 355 (2026-12-24) | `00-status`; `07 D300`; `07 D290` |
| Web throughput on that world | ≥ 300 ticks/s; 228 ticks/s from 2026-11-26 as a deliberate debt (`07 D291`) | 349 to 412 ticks/s (2026-11-24, before D291); 196 ticks/s (2026-11-28, R1 on WebGL2); 298 ticks/s (2026-11-28, `07 D300`); 270 ticks/s (2026-11-29, D290b) | `00-status`; `08 §1`; `07 D290`, `D300` |
| AI plan, dearest empire | ≤ 1 ms budget; 330 µs × calibration line since 2026-12-24 (`07 D346`), 250 before; judged since 2026-12-03 on the empire's average over a year of planning days (`07 D308`) | 322 to 327 µs with joint-12, inside the line's 390 to 395 on that host and over the old line's 296 to 300; 323 to 329 with joint-9 (2026-12-24). Earlier that day: 463 to 479 with the finds near home and 401 to 410 without them, against about 297; 401.5 µs against 291 (2026-12-17); 422.6 µs with the carrier rework, H2d. Before: 218 µs max (2026-11-28), 203.1 µs max (2026-12-01), both on the older measure | `07 D346`, `D300`; GitHub issue 3; `DESIGN.md` change log |
| Trade dispatcher | steady 195 µs line; worst case 441 µs line | 133.2 µs; 76.8 µs (2026-11-23); steady 154.0 µs against 238 (2026-11-29, D290b); steady 123.5 µs and worst case 90 (2026-12-24, joint-11), where the same main without its faster dispatch reads 128.4 and 90 | `00-status`; `07 D290` |
| Huge year 300, design scale | ≤ 3 s a year | **Over:** 3.70 s at speed 5 on 1,457 colonies and 6,934 ships, on the second test host (2026-12-08); 4.30 s on 2026-12-05 and 2.98 s on 2026-11-28. An earlier 3.14 s at 746 colonies was accepted by the owner's "profile first, then accept" (2026-11-24) | `DESIGN.md` change log, 2026-11-24, 2026-12-05 and 2026-12-08 |
| Huge year 300, worst day | ≤ 12 ms; 9.7 ms accepted baseline (2026-11-22) | **Over:** 16.80 ms (2026-12-08); 16.86 ms (2026-12-05); 10.06 ms (2026-11-28) | `DESIGN.md` change log |
| Huge year 275 with the endgame crisis and D290's navies (seed 1 census) | 15 s guard | 4.65 s a year over years 250–275, worst tick 13.35 ms (2026-11-28, `501db67`); about 4.7 s a year (2026-11-28, `07 D300`); after D290b's fuel burns, 5.57 s a year over years 250–275 and a 19.09 ms worst tick (2026-11-29) | `07 D290`, `D300` |
| Huge AI-only stress run (≈ 3,000 colonies) | tracked, not a gate | 6.09 s a year, 23.4 ms worst tick (2026-11-18) | `07 D239` |
| War storm on Huge year 300 | 15 s a year; worst day 75 ms since 2026-12-17 (the owner; 12 ms before) | 14.25 s a year, worst day 60.7 ms (combat 33.9, dispatch 12.2), median day 37.6 ms, on 12,103 ships in 948 fleets (the test host, 2026-12-17); 13.69 s with H2d. On the second test host: 7.29 s and 36.90 ms (2026-12-08). Earlier: 12.34 s at about 10% of systems contested; about 15.3 s and 75–80 ms at 30% (2026-11-21) | GitHub issue 2; `07 D262`; `DESIGN.md` change log |
| Idle, paused, 60 seconds | at most 600 ms of CPU with music, 50 ms with the sound off | Met: 435 and 439 ms on the galaxy map, 428 and 449 with every panel closed, 1 ms with the sound off (2026-12-26, the branch `track-c-costs` on `main` at `4ccb638f4`, release, two runs a case on the second test host, a window of 1024 by 768, Standard). On 2026-12-25 it was 1,858 ms, 1,258 of them for unpacking the music. No frame is drawn, but for the turning worlds of an open system (PD1) and the day of a colony's board (TX2), which on 2026-12-25 took 2,714 and 6,888 ms in all. The living main menu (MB1, 2026-12-21), before a game, is a separate row of `08 §1` with no line set | `DESIGN.md` change log |
| Speed 3 at Medium year 150 | ≤ 3% of a core; ≤ 15% in a star system and on a colony's board | **Over on the galaxy map:** 3.3%, Fleets 3.1% and Markets 3.3% (2026-12-26, the branch `track-c-costs` on `main` at `4ccb638f4`, release, two runs a case on the second test host, a window of 1024 by 768, Standard). The system view 9.9% and a colony's board 12.8% are under their line. `main` at `4ccb638f4` beside it: 6.1% on the map, 12.4 and 15.5% | `DESIGN.md` change log |

Read plainly:

- **The Medium tick is about eleven times its original 300 µs budget** (3,319.6 µs on 2026-12-07) and under the line that replaced it. The world it measures is also larger than the one the budget assumed: `08 §6` planned ≈ 180 colonies on Medium at year 300, and the bench world holds about 400 at year 150. `07 D291`'s piracy fix of 2026-11-26 let about twice the freight land, and the line was moved to match as a deliberate debt.
- **The original throughput goal of 1,500 ticks/s is not met.** At 296 ticks/s (2026-12-07) a Medium game year (360 ticks) takes about 1.2 s at full speed.
- **The web floor is held at 228 ticks/s, under the 300 target.** PERF-2 did not win the rest of the dispatch cost back (`07 D291`, `D300`).
- **Huge is over both its lines:** 3.70 s a year against 3, and a 16.80 ms worst day against 12, on a world above the design scale's top (1,457 colonies against 1,000).
- **The war storm is inside its lines:** 14.25 s against 15 for the year, and 60.7 ms against 75 for the worst day. No gate runs it.
- **Speed 3 is still over its line on the galaxy map and the full panels**, by 0.1 to 0.3 points (2026-12-26). A paused game, the system view and a colony's board are under theirs. The music is read four seconds at a time since then, and each new state is drawn once.

## Design decisions that produced the numbers

### Structural decisions (in the architecture from the start)

| Decision | What it removes | Source |
|---|---|---|
| The economy resolves every tick at 1/30 of its 30-day rates | the monthly spike: no tick carries a month's work | `08 §3`, `02 §3.3` |
| Timers in a binary heap; reactive work in flag sets | per-entity polling: daily cost follows events due, not entity count | `02 §3.5` |
| Incremental aggregates, checked against a full recompute in debug and `--verify` runs | monthly rebuilds of totals | `02 §5` |
| Modifiers refolded only for dirty keys | modifier re-application, named by Stellaris's developers as a top cost | `02 §5`, `08 §2` |
| Pops as cohorts per (colony, species, stratum) | per-pop production: about 900 rows where individuals would be about 90,000 | `08 §3`, `01 §6` |
| Struct-of-arrays columns with `u16`/`u32` ids; no per-entity heap objects | pointer chasing and allocation in the tick | `02 §3.2` |
| Routes computed once at order time; bounded solvers (trade capped at 6 sources per deficit, AI candidate lists capped in data) | pathfinding storms; worst cases that grow faster than entity count | `08 §3` |
| Surfaces and anomalies generated on first touch | cost for unexplored space | `08 §3` |
| The sim on its own thread, snapshots at most every 50 ms, repaint on demand | frame-bound simulation speed and idle CPU | `02 §7` |
| Rust, no managed runtime | garbage-collection pauses | `08 §2` |

### Measured decisions (made after profiling)

| Decision | Measured effect | Source |
|---|---|---|
| Pop growth and jobs staggered per colony; dispatch by per-hub source order (HP1) | Huge year 300 from 4.06 to 2.52 s a year; worst tick from 16 to 11.2 ms | `DESIGN.md` change log, 2026-11-17 |
| The ship index kept valid across fleet changes (P-CMD) | index rebuilds from about 81,000 a year to about 17; war storm 12.52 → 12.34 s a year | `00-status`, `07 D276` |
| Allied sensor cover read through a mask, not rescanned (M18a) | avoided doubling the sensor pass (845 against 420.6 ms a year on the storm row) | `DESIGN.md` change log, 2026-11-22 |
| AI plans run inline between ticks, budgeted in candidate evaluations | a plan costs 15–50 µs, below a thread pool's round trip | `07 D55` |
| The design-scale Huge row held at about 750 colonies by a cap in `tools` | the row measures the simulation, not how far a peaceful AI game happens to expand | `DESIGN.md` change log, 2026-11-24 |
| Per-dispatch Hyperspace Lock flags and an Exchange-leg cache | exact; built alongside the cap fix, with no separate before-and-after figure recorded | `00-status`, 2026-11-24 |
| D291's exact hoists: the route memo kept on the world as scratch, each empire's Gateway flags taken once a dispatch | `route` 422 → 371 µs a day, about 1.5% of the tick (2026-11-26) | `07 D291` |
| PERF-D steps 1–2 (track P): the flow-row index by open addressing, one-pass sector targets for spawns, a cell mask on the hub-field search | exact; merged 2026-11-27 | `00-status`; `DESIGN.md` change log, 2026-11-27 |
| PERF-D step 3 (a `sim-change`): freight from another hub pooled by hub and drawn from that hub's cheapest spoke first | 11–12% less a ship call; with steps 1–2 it reached `D291`'s 6.77 µs line, not the original 5.09 µs or wasm ≥ 300 (2026-11-27) | `00-status`; `07 D291`, `D300` |
| The AI's producer sites bounded at 64 a plan (food free), the rest deferred to the next plan | the AI-plan row from about 922 to 169 µs, eight-seed balance passing (2026-11-27) | `DESIGN.md` change log, 2026-11-27; `07 D264` |
| The endgame crisis adds a wave's ships with one refleet a fleet, not one a ship | the director's month 2,486.7 → 179.1 µs against a 240 µs line, same outcomes (2026-11-28) | `07 D290` |
| The AI-plan row judged on the median of three passes; one constructions pass in `navy_bills`; fewer refused office tries | most of the row's drop is the three-pass median; empire 5's slowest plan stayed about 270 µs (2026-11-29) | `00-status`, 2026-11-29 |
| PERF-2: an exact shortcut in the dispatcher and batched joins in `add_ships` | exact (the world hash is unchanged); the Medium tick 3,908.7 → 3,319.6 µs, the crisis director's month 250.8 → 129.7 µs (2026-12-07) | `00-status`; `DESIGN.md` change log |
| H2b: escorts in a carrier's clamps counted as represented ships, not stored ones | 78% fewer stored ships in a big war (2026-12-01) | `docs/daily/2026-12-01.md`; `07 D288 §11` |
| A hull's fuel upkeep stored at load; the route search's open cells in short lists by cost; a list of jobs per stratum; supply ranges kept while a road wears | exact; 40 refits in a day 70.6 → 60.6 µs, a Huge route 160 → 135 µs (288 → 280 with 22 beacon roads), the Medium day -3.4% (2026-12-26, the second test host) | `08 §1` |

### The navy scale-up and its cost (`07 D290`)

The owner asked on 2026-11-25 for "hundreds of capital ships per empire at late game" (`07 D290`). The plan estimated +0.3–0.8 s on the peaceful Huge year for idle navies. The final census on Huge seed 1 (`501db67`, 2026-11-28) read an Era IV capital median of 89, 4.65 s a year over years 250–275 and a 13.35 ms worst tick, below main's 5.32 s and 22.48 ms on the same host. The `-Bench` of 2026-11-28 put the navy planner's share of an AI plan at 29.3 µs p50 / 41.1 µs max. D290b's fuel burns (`07 D299`, 2026-11-29) made fuel a hauled commodity: the dispatcher's time over the year-end year rose from 1,003 to 1,889 ms, and the Huge year 250–275 rose from 5.02 to 5.57 s. That cost was left to PERF-2, not fixed in D290b.

### Attempts that did not pay

These are recorded so they are not tried again without new evidence.

| Attempt | Result | Source |
|---|---|---|
| `rayon` on the economy's loops | a parallel region cost 35–180 µs against 10–50 µs of work; removed in P1 | `07 D51` |
| A spin pool with a throttle | 4–5 ms spikes when a worker was descheduled on the loaded host; dropped | `07 D51` |
| Production and markets per colony through `sim::par` | exact, but a Huge year went from 4.16 to 4.47 s at six threads; reverted | `07 D261` |
| A parallel pass for the war storm | combat is not a candidate; none found | `07 D262` |
| Trade-dispatch cut C7 | saved nothing | `07 D276` |
| PERF-2b's steps B and C in the dispatcher | B was exact but slower; C saved under 20 µs; both dropped (2026-12-07) | `DESIGN.md` change log |
| Pirates' check in one pass; slots for the migration refresh; a map of bits in the route search | no gain; about 5 µs a day; 4.9% on a route with roads for about 40 lines, and still over its line (2026-12-26) | `08 §1` |
| Snapping and lazy settling | dropped from P1's scope by the owner | `07 D51` |

`sim::par` stays in the tree with no caller, and the simulation runs on one thread.

### How the lines moved

The bench lines are not the original budgets. Since P1 a row's 1× line is the single-thread median of three host runs plus 10%, and the bench fails at 2× (`07 D51`). The Medium year-150 line went from 300 µs through 882, 986, 1,145, 1,345, 1,546 and 1,505 µs as systems were added (`08 §1`). The Huge target went from under 2 s a year (`08 §2`, `§6`) to 3 s and 12 ms (`07 D234`), then to "judged at the design scale" (`07 D239`). On 2026-11-20 the year-150 pair was restated per colony: 5.09 µs a colony and 193,000 ticks × colonies a second (M-BASE, `07 D57`). On 2026-11-26 the owner moved them to 6.77 µs a colony and 143,600, and the wasm floor from 300 to 228 ticks/s, to merge `07 D291`'s piracy fix and win the cost back later (`08 §1`). Each change was an owner call or a recorded decision; the record of what was given up is in those decisions.

### PERF-2 (`07 D300`)

The owner decided on 2026-11-28 on a second performance pass, widened to a code-shortening pass (`07 D300`). The performance half merged on 2026-12-07 (`eaacab6a`), with the results in the tables above.

- **Kept:** the dispatcher shortcut, the batched joins, and a bench fix so the crisis rows are timed on a world with spare table rows. The changes are hash-identical.
- **Changed in the bench:** the row "daily tick with all 8 AIs planning" became the worst real day, since the schedule never puts two of 30 or fewer AIs on one day (the owner, 2026-12-04). The eight plans' combined cost is still printed.
- **Decided:** the year-150 line stays per colony, not per market or route (2026-12-07).
- **Not reached:** the original targets, under 5.09 µs a colony, wasm ≥ 300 ticks/s, and Huge under its lines. Threads through `sim::par` were not used.
- **Not done, as far as any record shows:** the code-shortening half, a whole-workspace pass for duplicated logic, dead paths and one-call-site abstractions.

## Caveats compared to reference games

`08 §2` sets the project against two measured figures from Stellaris's developers: on a Huge galaxy, version 3.14 needed 30.52 s per game year at the start and 44.63 s later, and 4.3 started at 11.54 s per year (Dev Diary #410, 2026-02-05; `docs/research/2026-11-01-rust-ecosystem.md §13`). Against the 3.14 s a year accepted on 2026-11-24, that is roughly 3.7 times faster than Stellaris 4.3's opening and 10 to 14 times faster than 3.14; against the 3.70 s of 2026-12-08, about 3.1 times and 8 to 12 times. The comparison is indicative only, for the reasons below.

1. **Different hardware.** The Stellaris figures come from Paradox's test machine, an Intel i9-14900K with 32 GB and an RTX 3060 (Dev Diary #410, found by the owner 2026-11-30). The project's figures come from one VM on a Ryzen 5 5500, roughly 1.5× slower single-threaded (an estimate, about 1.4–1.7×), so the multipliers above understate the project's lead. Scaled by that estimate, the worst war storm (42.5 ms measured) comes to about 27 ms against 4.3's 32.1 ms opening. No run compares both games on one machine.
2. **A headless row against a running game.** The Huge row is `tools huge`: the simulation alone, with no renderer or UI. The research note does not record how the Stellaris figures were taken. The project's own in-app rows (the smoke run at speed 5) exist only for the Medium world.
3. **Opposite ends of the game.** The Stellaris 4.3 figure is its opening year; the project's row is year 300. That favours the project, but the two late games do not hold the same things.
4. **Less military load in the measured world.** `08 §2` cites over 24,000 ships in late Stellaris saves. The design-scale row is an AI-only game, and AI-only runs "divert little to military" (`07 D239`). When fleets and battles are forced, cost rises steeply: about 14 s a year, with a worst day of 60.7 ms (2026-12-17).
5. **Less content.** The project is younger. Each system added so far raised the tick (300 µs as planned to 3,319.6 µs at Medium on 2026-12-07, on a larger world), and Stellaris's developers note that better AI "tends to consume" performance gains (Dev Diary #385). The gap will narrow as content lands; the stress profile is the test of how much.
6. **The "heavily modded Stellaris" ceiling rests on an assumption.** `08 §6` takes a heavily modded game as 4–5 times vanilla's entity work. That ratio is not measured.
7. **Speed bought with granularity.** Pops are fractional cohorts, not individuals; pop growth and jobs run on a per-colony stagger; the trade solve considers at most 6 sources per deficit. These are design choices that a per-pop simulation does not make, so the two games do not compute the same thing.
8. **One thread.** The simulation uses a single core and, on current evidence, gains nothing from more. A game that threads its tick may close the gap on machines with many cores.
9. **Dated figures.** The Stellaris numbers are from February 2026 and the RimWorld notes from 2025 and October 2026; later patches may differ. They are quoted from the project's research note and were not re-checked for this page.
10. **RimWorld is not a numeric comparison.** It appears in `08` only as a source of anti-patterns (work not spread across ticks, batched pathfinding). No RimWorld figure is set against a project figure.
11. **The other reference games have no performance figures.** Starsector and Civilization, the other sources named in `SPEC.md §3`, are design references. Nothing recorded compares their speed.

## Discrepancies noted

- **Design-scale colony counts.** `08 §6` gives ≈ 450 colonies for Huge at year 300; `07 D239` judges the row at ≈ 450–1,000; the latest reading's world held 1,457.
- **Ship counts at Huge.** `08 §2` gives "≈ 10,000 ships at year 300" as the Huge reference, while the `08 §6` table gives ≈ 800 fleets and the stress profile ≈ 40,000 ships.
- **The worst-day line.** The owner accepted a 9.7 ms worst day as the baseline on 2026-11-22; the budget is ≤ 12 ms; the latest reading is 16.80 ms. No record says what is to be done about it.
- **The current Medium line.** `08 §1`'s last table states the line per colony (6.77 µs, `07 D291`); `00-status` quotes absolute lines such as 3,008 µs (2026-11-29) and 3,274 µs (2026-12-01), which are that rate times the bench world's colonies and the run's calibration. The constant `Y150_US_PER_COLONY` in `crates/tools/src/bench.rs` is the authority.

## Sources

- SPEC.md
- 08 CPU budget: budgets, measurement, scaling targets
- 02 Architecture
- 07 Decisions: `D51`, `D55`, `D57`, `D234`, `D239`, `D240`, `D261`, `D262`, `D263`, `D264`, `D276`, `D288`, `D290`, `D291`, `D299`, `D300`
- 00 Status (merge records of 2026-11-22 to 2026-12-17)
- Daily summary 2026-12-01
- DESIGN tracker (change log)
- Research: Rust ecosystem, §13

## Related pages

- [Testing and benchmarking](Engineering-Testing-and-benchmarking)
- [Art and graphics techniques](Engineering-Art-and-graphics-techniques)
- [Architecture and performance](Design-Architecture-and-performance)
- [Roadmap and status](Design-Roadmap-and-status)
- [Pops and society](Design-Pops-and-society)
- [Trade and logistics](Design-Trade-and-logistics)
- [Home](Home)
