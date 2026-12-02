# Performance: goals, decisions and caveats

**Status:** current as of 2026-12-02 (main at `a7c6b758`). Figures are host bench rows quoted from `00-status`, `07` and the `DESIGN.md` change log, each with its date; none was re-measured for this page. A second performance pass (PERF-2, `07 D300`) is decided and not started.

CPU cost is the project's first engineering constraint (`SPEC.md`, `08`). This page states what the goals are, where the measurements stand against them, which design decisions produced the measurements, which attempts did not pay, and how far the comparison with the reference games can be trusted. The full budget table and the engine's structure are on [Architecture and performance](Design-Architecture-and-performance); how the numbers are produced is on [Testing and benchmarking](Engineering-Testing-and-benchmarking).

## Goals

The governing statement is `08`'s opening: the game must stay cheap on the CPU at every point of a 300-year game on a Huge galaxy, "in a way that Stellaris and older RimWorld-style tick loops do not". Four goals follow from it.

| Goal | Line | Source |
|---|---|---|
| A paused game costs nothing | 0% CPU, no wake-ups; under 50 ms of CPU over 60 paused seconds | `08 §1`, `§5` |
| Normal play is a rounding error | speed 3 at Medium year 150 takes ≤ 3% of one core natively, ≤ 8% on the web | `08 §1` |
| The late game stays fast on the largest map | Huge year 300 at the design scale (≈ 450–1,000 colonies): one game year ≤ 3 s, worst tick ≤ 12 ms | `07 D234`, `D239` |
| Headroom for far more content than the MVP ships | the stress profile (Huge, ≈ 1,200 colonies, ≈ 6,000 cohorts, ≈ 40,000 ships, 20 commodities, crises active): one game year ≤ 15 s | `08 §6` (the owner's ceiling) |

Two rules govern how the goals are held:

- **A miss is fixed in the algorithm, never in the map.** "If a milestone misses a budget by more than 2× after algorithmic work, the fix is an algorithm, an incremental update or a stagger, never a smaller galaxy" (`08 §6`).
- **Content may spend the headroom; the architecture may not** (`08 §6`). A feature that adds per-tick work is judged on its cost per colony, so a larger world is told apart from a slower simulation (`DESIGN.md` change log, 2026-11-20 and 2026-11-24).

The reference machine is the test host: a virtual machine with 8 logical cores of a Ryzen 5 5500 and 20 GB, Windows Server 2025, release build. `08 §1` treats it as close to the 2020 laptop CPU the budgets were written for.

## Where the measurements stand

| Row | Goal or line | Latest recorded | Record |
|---|---|---|---|
| Medium year 150, daily tick | 300 µs as designed; 5.09 µs a colony from 2026-11-20; 6.77 µs a colony from 2026-11-26 (`07 D291`) | 2026-11-24: 5.10 µs a colony (1,766 µs on 288 colonies at calibration 1.20). 2026-11-28: 6.79 µs a colony against the 6.77 line. 2026-12-01: 3,549.9 µs on 386 colonies against a 3,274 µs line, 9.2 against 8.05 µs a colony, accepted as world size | `00-status`; `07 D300`; `DESIGN.md` change log, 2026-12-01 (D282) |
| Medium year 150, speed-5 throughput | ≥ 1,500 ticks/s as designed; 143,600 ticks × colonies a second from 2026-11-26 | 622 ticks/s (2026-11-23); 366 ticks/s against 363 (2026-11-28); 318 against 323 (2026-11-29, D290b) | `00-status`; `07 D300`; `07 D290` |
| Web throughput on that world | ≥ 300 ticks/s; 228 ticks/s from 2026-11-26 as a deliberate debt (`07 D291`) | 349 to 412 ticks/s (2026-11-24, before D291); 196 ticks/s (2026-11-28, R1 on WebGL2); 298 ticks/s (2026-11-28, `07 D300`); 270 ticks/s (2026-11-29, D290b) | `00-status`; `08 §1`; `07 D290`, `D300` |
| AI plan, heaviest empire | ≤ 1 ms budget; 250 µs × calibration CI tripwire, judged on the median of three passes since 2026-11-29 | 218 µs max against 300 (2026-11-28); 177.6 µs p50 / 203.1 µs max against 301, slowest single plan 416.9 µs (2026-12-01, H2c's re-run on main `659e419c`) | `07 D300`; `DESIGN.md` change log, 2026-12-01 |
| Trade dispatcher | steady 195 µs line; worst case 441 µs line | 133.2 µs; 76.8 µs (2026-11-23); steady 154.0 µs against 238 (2026-11-29, D290b) | `00-status`; `07 D290` |
| Huge year 300, design scale | ≤ 3 s a year | 3.14 s a year at 746 colonies, accepted by the owner's "profile first, then accept" (2026-11-24) | `DESIGN.md` change log, 2026-11-24 |
| Huge year 300, worst day | ≤ 12 ms; 9.7 ms accepted baseline | 12.81 ms, open (track P, P-PROF4; 2026-11-24) | `00-status`, 2026-11-24 |
| Huge year 275 with the endgame crisis and D290's navies (seed 1 census) | 15 s guard | 4.65 s a year over years 250–275, worst tick 13.35 ms (2026-11-28, `501db67`); about 4.7 s a year (2026-11-28, `07 D300`); after D290b's fuel burns, 5.57 s a year over years 250–275 and a 19.09 ms worst tick (2026-11-29) | `07 D290`, `D300` |
| Huge AI-only stress run (≈ 3,000 colonies) | tracked, not a gate | 6.09 s a year, 23.4 ms worst tick (2026-11-18) | `07 D239` |
| War storm on Huge year 300 | 15 s a year; 12 ms worst tick | 12.34 s a year at about 10% of systems contested; on a 2,400-colony world at 30% contested, about 15.3 s a year and a 75–80 ms worst tick (2026-11-21); 10.36 s a year with escorts in the resolver (2026-12-01, H2c's re-run) | `07 D262`, `00-status`; `DESIGN.md` change log, 2026-11-21 and 2026-12-01 |

Read plainly:

- **The Medium tick is about ten times its original 300 µs budget** (as of 2026-12-01). The world it measures is also larger than the one the budget assumed: `08 §6` planned ≈ 180 colonies on Medium at year 300, and the bench world held 386 at year 150 on 2026-12-01. Cost per colony was near 5 µs until 2026-11-24; `07 D291`'s piracy fix of 2026-11-26 let about twice the freight land and raised it to about 6.8 µs, and the line was moved to match as a deliberate debt.
- **The original throughput goal of 1,500 ticks/s is not met.** At 366 ticks/s (2026-11-28) a Medium game year (360 ticks) takes about 1 s at full speed.
- **The web floor is held at 228 ticks/s, under the 300 target,** until PERF-2 wins the dispatch cost back (`07 D291`, `D300`).
- **Huge at the design scale sits 5% over its 3 s line and is accepted there; the worst day is over its 12 ms budget and open.**
- **The stress ceiling is not yet asserted.** The 1.0 stress profile belongs to M23. The nearest runs sit at or just over 15 s a year, with worst ticks several times the 12 ms budget.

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
| H2b: escorts in a carrier's clamps counted as represented ships, not stored ones | 78% fewer stored ships in a big war (2026-12-01) | `docs/daily/2026-12-01.md`; `07 D288 §11` |

### The navy scale-up and its cost (`07 D290`)

The owner asked on 2026-11-25 for "hundreds of capital ships per empire at late game" (`07 D290`). The plan estimated +0.3–0.8 s on the peaceful Huge year for idle navies. The final census on Huge seed 1 (`501db67`, 2026-11-28) read an Era IV capital median of 89, 4.65 s a year over years 250–275 and a 13.35 ms worst tick, below main's 5.32 s and 22.48 ms on the same host. The `-Bench` of 2026-11-28 put the navy planner's share of an AI plan at 29.3 µs p50 / 41.1 µs max. D290b's fuel burns (`07 D299`, 2026-11-29) made fuel a hauled commodity: the dispatcher's time over the year-end year rose from 1,003 to 1,889 ms, and the Huge year 250–275 rose from 5.02 to 5.57 s. That cost is recorded as a PERF-2 item, not fixed in D290b.

### Attempts that did not pay

These are recorded so they are not tried again without new evidence.

| Attempt | Result | Source |
|---|---|---|
| `rayon` on the economy's loops | a parallel region cost 35–180 µs against 10–50 µs of work; removed in P1 | `07 D51` |
| A spin pool with a throttle | 4–5 ms spikes when a worker was descheduled on the loaded host; dropped | `07 D51` |
| Production and markets per colony through `sim::par` | exact, but a Huge year went from 4.16 to 4.47 s at six threads; reverted | `07 D261` |
| A parallel pass for the war storm | combat is not a candidate; none found | `07 D262` |
| Trade-dispatch cut C7 | saved nothing | `07 D276` |
| Snapping and lazy settling | dropped from P1's scope by the owner | `07 D51` |

`sim::par` stays in the tree with no caller, and the simulation runs on one thread.

### How the lines moved

The bench lines are not the original budgets. Since P1 a row's 1× line is the single-thread median of three host runs plus 10%, and CI fails at 2× (`07 D51`). The Medium year-150 line went from 300 µs through 882, 986, 1,145, 1,345, 1,546 and 1,505 µs as systems were added (`08 §1`). The Huge target went from under 2 s a year (`08 §2`, `§6`) to 3 s and 12 ms (`07 D234`), then to "judged at the design scale" (`07 D239`). On 2026-11-20 the year-150 pair was restated per colony: 5.09 µs a colony and 193,000 ticks × colonies a second (M-BASE, `07 D57`). On 2026-11-26 the owner moved them to 6.77 µs a colony and 143,600, and the wasm floor from 300 to 228 ticks/s, to merge `07 D291`'s piracy fix and win the cost back later (`08 §1`). Each change was an owner call or a recorded decision; the record of what was given up is in those decisions.

### PERF-2 (`07 D300`)

PERF-2 is designed and not started as of 2026-12-02. The owner decided on 2026-11-28 that a second performance pass waits until the systems are final, at least after D290b, and widened it to a code-shortening pass (`07 D300`). It has two halves:

1. **Performance.** A fresh per-span profile on the host (Medium year 150; Huge year 275 with the endgame and D290's navies). The likely levers named are trade dispatch driven by change instead of re-planned daily, piracy losses applied by region, the AI's heavy plans spread across the month, and Huge late-game fleet movement and supply. Targets: under 5.09 µs a colony, wasm ≥ 300 ticks/s, and a Huge year-275 year well under the 15 s guard. Threads through `sim::par` (`07 D240`) are held in reserve, since they cut wall time, not CPU.
2. **Code shortening.** A whole-workspace pass for duplicated logic, dead paths and one-call-site abstractions, keeping every behaviour, determinism, moddability and extension points, with lines of code reported by crate.

Items already carried to it include D290b's fuel hauling, the Huge route plan's search cost on `07 D305`'s map, and the M9 daily-tick misses that several merges accepted (`DESIGN.md` change log, 2026-11-29 to 2026-12-01).

## Caveats compared to reference games

`08 §2` sets the project against two measured figures from Stellaris's developers: on a Huge galaxy, version 3.14 needed 30.52 s per game year at the start and 44.63 s later, and 4.3 started at 11.54 s per year (Dev Diary #410, 2026-02-05; `docs/research/2026-11-01-rust-ecosystem.md §13`). Against the accepted 3.14 s a year, that is roughly 3.7 times faster than Stellaris 4.3's opening and 10 to 14 times faster than 3.14. The comparison is indicative only, for the reasons below.

1. **Different hardware.** The Stellaris figures come from Paradox's test machine, an Intel i9-14900K with 32 GB and an RTX 3060 (Dev Diary #410, found by the owner 2026-11-30). The project's figures come from one VM on a Ryzen 5 5500, roughly 1.5× slower single-threaded (an estimate, about 1.4–1.7×), so the multipliers above understate the project's lead. Scaled by that estimate, the worst war storm (42.5 ms measured) comes to about 27 ms against 4.3's 32.1 ms opening. No run compares both games on one machine.
2. **A headless row against a running game.** The Huge row is `tools huge`: the simulation alone, with no renderer or UI. The research note does not record how the Stellaris figures were taken. The project's own in-app rows (the smoke run at speed 5) exist only for the Medium world.
3. **Opposite ends of the game.** The Stellaris 4.3 figure is its opening year; the project's row is year 300. That favours the project, but the two late games do not hold the same things.
4. **Less military load in the measured world.** `08 §2` cites over 24,000 ships in late Stellaris saves. The design-scale row is an AI-only game, and AI-only runs "divert little to military" (`07 D239`). When fleets and battles are forced, cost rises steeply: about 12 to 15 s a year, with worst ticks of 75–80 ms.
5. **Less content.** The project is at its MVP. Each system added so far raised the tick (300 µs to 3,549.9 µs at Medium on 2026-12-01, on a larger world), and Stellaris's developers note that better AI "tends to consume" performance gains (Dev Diary #385). The gap will narrow as content lands; the stress profile is the test of how much.
6. **The "heavily modded Stellaris" ceiling rests on an assumption.** `08 §6` takes a heavily modded game as 4–5 times vanilla's entity work. That ratio is not measured.
7. **Speed bought with granularity.** Pops are fractional cohorts, not individuals; pop growth and jobs run on a per-colony stagger; the trade solve considers at most 6 sources per deficit. These are design choices that a per-pop simulation does not make, so the two games do not compute the same thing.
8. **One thread.** The simulation uses a single core and, on current evidence, gains nothing from more. A game that threads its tick may close the gap on machines with many cores.
9. **Dated figures.** The Stellaris numbers are from February 2026 and the RimWorld notes from 2025 and October 2026; later patches may differ. They are quoted from the project's research note and were not re-checked for this page.
10. **RimWorld is not a numeric comparison.** It appears in `08` only as a source of anti-patterns (work not spread across ticks, batched pathfinding). No RimWorld figure is set against a project figure.
11. **The other reference games have no performance figures.** Starsector and Civilization, the other sources named in `SPEC.md §3`, are design references. Nothing recorded compares their speed.

## Discrepancies noted

- **The Huge target inside `08`.** `08 §2` says "under 2 s per year"; `08 §6` says "≥ 500 ticks/s, i.e. under 1 s per game year" and, in the stress paragraph, "Huge y300 ≤ 2 s per year"; `07 D234` and `D239` set 3 s and 12 ms. `08` has not been folded.
- **Design-scale colony counts.** `08 §6` gives ≈ 450 colonies for Huge at year 300; `07 D239` judges the row at ≈ 450–1,000; the row is held at about 750.
- **Ship counts at Huge.** `08 §2` gives "≈ 10,000 ships at year 300" as the Huge reference, while the `08 §6` table gives ≈ 800 fleets and the stress profile ≈ 40,000 ships.
- **The worst-day line.** The owner's accepted baseline is a 9.7 ms worst day; the budget is ≤ 12 ms; the latest reading is 12.81 ms. `00-status` measures it against 9.7 and does not say whether the 12 ms budget is the gate.
- **The current Medium line.** `08 §1`'s last table states the line per colony (6.77 µs, `07 D291`); `00-status` quotes absolute lines such as 3,008 µs (2026-11-29) and 3,274 µs (2026-12-01), which are that rate times the bench world's colonies and the run's calibration. The constant `Y150_US_PER_COLONY` in `crates/tools/src/main.rs` is the authority.
- **The `08 §1` table row for speed-5 throughput** still reads "≥ 1,500 ticks/s" natively, while the enforced floor is 143,600 ticks × colonies a second (`08 §1`'s D291 table).

## Sources

- SPEC.md
- 08 CPU budget: budgets, measurement, scaling targets
- 02 Architecture
- 07 Decisions: `D51`, `D55`, `D57`, `D234`, `D239`, `D240`, `D261`, `D262`, `D263`, `D264`, `D276`, `D288`, `D290`, `D291`, `D299`, `D300`
- 00 Status (merge records of 2026-11-22 to 2026-12-01)
- Daily summary 2026-12-01
- DESIGN tracker (change log)
- Research: Rust ecosystem, §13

## Related pages

- [Testing and benchmarking](Engineering-Testing-and-benchmarking)
- [Architecture and performance](Design-Architecture-and-performance)
- [Roadmap and status](Design-Roadmap-and-status)
- [Pops and society](Design-Pops-and-society)
- [Trade and logistics](Design-Trade-and-logistics)
- [Home](Home)
