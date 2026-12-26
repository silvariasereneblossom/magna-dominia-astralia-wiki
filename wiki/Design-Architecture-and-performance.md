# Architecture and performance

**Status:** built, as of 2026-12-21. The engine was built in M0–M2 and reworked in P1 (performance) and P2 (saves and registries); `sim::par` merged 2026-11-18 with no parallel caller in the simulation yet. The dispatch rework PERF-D merged on 2026-11-27; R1 moved the renderer from `glow` to `wgpu` on 2026-11-28 (`07 D296`); PERF-2 merged on 2026-12-07. The save stands at version 102. Over their lines when last measured: Huge at year 300, and CPU while idle and at speed 3.

The game is one deterministic Rust simulation that serves both clocks (real time with pause, and turn-based), runs natively and in a browser from the same code, and saves in well under a second. CPU cost is the first design constraint: the whole economy resolves every tick at 1/30 of its 30-day rates, so no tick carries a month's work, and a paused game steps nothing. For the player this means a large late game that stays fast, saves that replay exactly, and turn-based and real-time play that give identical results.

## How it works

### Principles

From `02 §1`:

1. **The sim is a pure library crate.** `sim` has no I/O, no clocks, no randomness except its own streams, and is `#![forbid(unsafe_code)]`. Threads are allowed only through `sim::par` (see "Multi-core" below; `07 D240`). It exports `World::new(seed, settings)`, `World::step(&mut self, commands)`, `serialize`, `deserialize`, `hash` and read-only queries. Everything else is a client of that API.
2. **Commands in, snapshots out.** State changes only through serialisable commands applied at tick boundaries. The UI never mutates sim state.
3. **Struct-of-arrays columns.** Entities live in `Vec` columns indexed by small integer ids, with no per-entity heap objects.
4. **Daily, incremental, flat.** Everything resolves every tick at 1/30 of its per-30-day rate. Timers live in a heap, reactive work in flag sets, totals in incremental aggregates. AI planning is the one periodic job, staggered across the month.
5. **Fixed system order.** Systems run in a declared order.
6. **Data-driven content.** Content is JSON validated by `serde` and `schemars` and interned to indices at load (see [Modding and data](Design-Modding-and-data)).
7. **Minimal code.** Hand-rolled where a crate would add more surface than it removes; crates where they remove real work.

### Crates

The workspace `Cargo.toml` declares `members = ["crates/*"]` and excludes `crates/lint-fixture` (a crate that must fail clippy; only the GitHub workflow, now switched off, linted it). The workspace has **nine member crates**:

| Crate | Depends on | Must not depend on | Contents |
|---|---|---|---|
| `sim` | `data`, `view`, `tactics` | `std::time`, I/O, `rand`, any UI or graphics crate; threads outside `sim::par` | world, tables, systems, commands, event engine, trade dispatcher, combat, galaxy generation, serialize, hash |
| `ai` | `sim`, `data`, `view` | UI, graphics | advisors, planners, personalities; emits commands |
| `tactics` | `serde`, `schemars`, `postcard`, `libm` | every game crate, `std::time`, threads, I/O | the tactical battle engine: a battle as a pure function of setup, seed and input log (added in C1) |
| `data` | `tactics`, `serde`, `schemars` | `sim` | content JSON, schema types, registry loader and interning, derived tables |
| `view` | `data`, `tactics` | `sim` internals | the `SimView` snapshot layout, the `Command` and `TickEvent` enums, the `table!` macro, the hash and the UI-visible tables |
| `render` | `wgpu` and `egui-wgpu` (since R1, 2026-11-28), `view` | `sim` | galaxy and system renderers, instanced pipelines, viewport, the HDR, bloom and 3D mesh passes of R1, the sky and the 3D characters |
| `ui` | `egui`, `view`, `data`, `tactics`, `render`, `kira`, `symphonia` | `sim` | screens, store, tooltips, the colony's hex board, the battle and flight views, audio |
| `app` | all but `tools` | none | the `eframe` shell (native and web), sim thread and web stepper, saves, settings, PWA assets |
| `tools` | all but `app` | none | headless runner, `bench`, `datacheck`, `det`, `gate`, `replay`, balance, arena, sprites, smoke; it links `ui` and `render` for the checks and rows that need them |

Boundaries are enforced by `Cargo.toml` dependencies and by clippy `disallowed_types` and `disallowed_methods` in `sim` and `ai` (`02 §2`). `sim`, `ai`, `view` and `data` are `#![forbid(unsafe_code)]` (`02 §6.1`).

### The deterministic simulation

**World and tables.** `World` holds the seed, the tick (tick 0 is day 1 of year 1), immutable settings, the RNG streams and every table (`02 §3.1`). Tables are declared with the `table!` macro, which expands to struct-of-arrays columns with an `alive` bit vector, a generation per slot and a free list. Ids are `#[repr(transparent)]` newtypes over `u16` or `u32`; `Id::NONE` is `u16::MAX`. Writes set the table's dirty bit. Parent and child access (ships of a fleet, cohorts of a colony) uses a CSR index rebuilt lazily when the child table is dirty (`02 §3.2`). Since P2, registry-backed columns (commodities, jobs, districts, strata, policies) are `Row` columns as wide as the content's counts, not the caps (`07 D50`).

**Step.** Each tick runs the AI planning day for the empire whose day it is (its commands apply on the next tick), applies pending and external commands, runs the daily list, runs the yearly list every 360 ticks, advances the 30-day rings and drains events (`02 §3.3`). The daily list is 28 systems in a fixed order, from `commands`, `timers` and `fleet_movement` through the economy (`jobs`, `production`, `trade_dispatch`, `markets`, `shortages`, `ledger`, `pop_growth`, `happiness`) to `stats` and `cleanup` (`02 §3.4`). "Month" has no simulation meaning: the UI reads 30-day rolling sums, and a turn-based turn is 30 daily steps.

**Due-work structures** (`02 §3.5`):

| Structure | What it holds | Effect |
|---|---|---|
| Timer heap | `BinaryHeap<Reverse<(tick, TimerId)>>`, `TimerId` packing a kind and an id; 26 kinds (`TimerKind`, `crates/sim/src/due.rs`), among them constructions, arrivals, event timeouts, expeditions, governor re-evaluations, leader deaths and corridor drift | daily cost proportional to events due; cancellation is lazy through a `timer_gen` column |
| Flag sets | `in_transit`, `surveying`, `threatened`, `contested`, `sensor_dirty`, `invaded`, `jobs_dirty`, `shortage`, `below_target`, `above_target` and others | systems iterate only flagged items, in id order |
| Incremental aggregates | colony housing, jobs, Quality of Life, defence; empire sprawl, fleet power, freight capacity | updated on every write path; a debug and `--verify` full recompute asserts equality. Upkeep totals are kept in steps of 1/1024 credit, so they never drift from a recount (2026-12-23) |
| Rolling rings | 30-slot rings per series, slot-major with a running sum; market inbound rings of 64 slots | every 30-day figure is an O(1) read; the daily clear is one contiguous pass |

**Commands.** `Command` and `TickEvent` live in `view`, so `sim`, `ai`, `ui` and the replay file share one definition, serialised with `postcard` (`02 §3.7`). Every command applies at a tick boundary, so real time and turn-based behave alike. Invalid commands produce a rejection event.

**Snapshots.** `SimView` holds `Arc`s of the same tables the sim holds, grouped by change rate; panels compare `Arc` pointers to skip work. Publishes are limited to 20 a second at most and come about every two ticks (`02 §7.1`). The web build publishes the same way, from the same `Driver` (`02 §7.3`).

**Modifiers.** A modifier is `(scope, key, value, op, source, expires)`. The effective value is `base × Π(1 + mul) + Σ add`, held in a cache refolded only for dirty keys. Sources are kept so every tooltip shows the full stack (`02 §5`, `07 D36`).

**Determinism rules** (`02 §6.1`, `CLAUDE.md`). Banned in `sim` and `ai` by clippy: `std::time`, `std::fs`, `std::net`, `rand`, `HashMap` and `HashSet` iteration, `sort_unstable*`, `mul_add`, the `std` transcendental float methods (`powf`, `exp`, `ln`, `sin`, `cos`, `atan2` and the rest; `libm` is used through `fmath.rs`), and `f32::min`/`max` on possibly-NaN inputs. Sorts end with an id tiebreak. A value held between 0 and a limit that is itself worked out goes through `fmath::upto`, because `clamp` stops the game when rounding leaves the limit under 0. No fast-math or `+fma` flags are enabled. All randomness comes from PCG32 streams, one per subsystem, seeded as `splitmix64(seed ^ stream_id)`, saved with the world (`02 §6.2`). Combat draws per unit from `(seed, unit, tick)`.

**Hash and goldens.** `hash(&World)` is FNV-1a over every table's live columns, ledger scalars and rings, with NaN canonicalised (`02 §6.3`). Golden hashes for 3 seeds are committed and change only in a `sim-change:` commit.

### Threading model

| Platform | Model |
|---|---|
| Native | Two threads. The sim thread owns `World`, runs the time controller and publishes a snapshot only when something changed, every two ticks but never faster than 50 ms or slower than 500 ms. The UI thread renders and sends commands over a channel. The sim thread parks when paused, so a paused game steps nothing (`02 §7.1`). The UI's own idle cost is under "Idle cost" below. |
| Web (wasm32) | One thread. Each frame the stepper runs ticks until the speed target is met or 8 ms is spent; a 1 Hz hidden-tab timer runs with 200 ms; a Web Lock avoids Chrome's Energy Saver freeze. Web Workers with shared memory are not used (`02 §7.2`, `§8`). |

Both clocks are one `Driver` (`crates/app/src/driver.rs`). Player commands in both modes go through `pending_commands` at `World.tick`, so they are saved while paused and revocable until the next tick (`02 §8`).

**AI planning** runs once every 30 days per AI empire, AI index `e` of `N` planning on day `floor(e × 30 / N)`. The plan reads the world at the start of its tick and its commands apply on the next tick. No thread is used: when `07 D55` was decided (2026-11-13) a plan cost 15–50 µs at Medium year 150, below a pool's round trip. Budgets are counted in candidate evaluations, never in time, so a plan is lockstep-safe (`02 §9`). Plans have grown since: the dearest empire's average plan read 322 to 327 µs on 2026-12-24, with joint-12, and about a fifth less in a comparison on the second host on 2026-12-26 (`docs/08 §1`). That is still about what a worker's copy of the world and the hand-off cost, so the plans stay on the simulation's own core (`07 D346`).

### The renderer (R1)

M0 measured both backends and chose `glow` (`07 D19`, `03 §3`). R1 (track U, merged 2026-11-28, `07 D296`, `07 D231` #4) replaced it: `wgpu` through `egui-wgpu`, with WebGPU on the web and WebGL2 as the fallback, HDR targets, bloom and tone mapping, PBR glTF meshes, instancing and the 3D camera. `glow` was removed once parity was shown, within 1.3/255 mean pixel difference apart from bloom (`02 §11.1`, `crates/render/Cargo.toml`, `00-status`). Its measured costs were accepted (DESIGN, 2026-11-28):

| Measure | `glow` | `wgpu` (R1) |
|---|---|---|
| Empty shell working set | 71 MB | 117 MB; the line raised from ≤ 100 MB to ≤ 128 MB |
| Start | 0.33 s | 0.77–0.80 s |
| GPU frame at 1440p on the GTX 1060 | none recorded here | 0.72–2.04 ms over all scenes |
| Web y150 throughput, wasm-to-native ratio | 77–78% | 70% (196 ticks/s), from WebGL2's frame cost on the page's one thread; carried with the `D291` web debt (`08 §1`) |

The GPU rows and the look are on [Presentation and UI](Design-Presentation-and-ui).

**Large textures (TX0, `docs/39`).** As of 2026-12-22 the packing, the renderer's half and loading by need (ships, a colony board's ground, people's garments) are built: `tools textures` turns master images on the test host into compressed files a quarter of the size on the card, and `assets/textures/materials.json` lists the materials. No model uses them yet. The game loads only the sizes the screen can show, off the main thread and each into card memory of its own. When the budget is full it drops what is off screen, then shrinks what is on screen, the smallest first (built 2026-12-23). The budgets are 512 MB on Low and in the browser, 1 GB on Standard, 2 GB on High, and what the card has free on Very High. The models, their own small pictures and what the card draws for itself come out of the same figure, and a picture that many models wear is on the card once. Each file is compared with a list built into the game before it is used, so a damaged one or one from another version never shows; the model keeps its own small pictures, and Settings says how the pack is (built 2026-12-23).

### Multi-core (`sim::par`)

The history, in order:

1. Through M8c, an optional native `parallel` feature ran some loops on `rayon`.
2. P1 removed `rayon`, the `parallel` feature and `tools-par`: a `rayon` region cost 35–180 µs against the economy's 10–50 µs regions. A spin pool with a throttle was built, measured (4–5 ms spikes when a worker was descheduled on the loaded host) and dropped. The economy runs on one thread (`07 D51`).
3. On 2026-11-18 the owner asked for core offloading as a capability that changes speed only, never results (`07 D239`), and approved track P's scope (`07 D169`, `D240`).
4. `sim::par` merged on 2026-11-18 (P-par-0): a map over items whose results the caller applies in item order, `rayon` on native only. `det` hashes the goldens alike on pools of 1, 2, 3 and 8 threads, through `tools --threads N` and `--min-items N`, and the test `threads_change_nothing` (`00-status`). The module is `crates/sim/src/par.rs`.
5. Phase 1 (production and markets per colony) was exact but slower at Huge (a year 4.16 → 4.47 s at six threads), so it was reverted and the work stops there (`07 D261`, `00-status`). The war-storm bench found no worthwhile parallel pass either (`00-status`, P-WS).
6. As of 2026-12-21 the only references to `sim::par` outside the module are in `tools`, the app's smoke test and the det test, which set the pool; no simulation system calls it (checked by search of `crates/`). `07 D300` (2026-11-28) held threads through `sim::par` in reserve for PERF-2, "since they cut wall time, not CPU"; PERF-2 did not use them.

The rules that keep results identical (`07 D169`): fixed partitions by id range; per-item writes only, with no atomics or shared accumulators; sums in the serial order; creation and removal applied serially in id order; no RNG in a parallel body.

### Saves and replay

| Aspect | Rule | Source |
|---|---|---|
| Format | `postcard` serialisation of header, tables and rings; columns written as raw bytes | `02 §13` |
| Compression | `zstd` level 3 natively; pure-Rust `miniz_oxide` deflate on the web | `02 §13` |
| Storage | native data directory with an autosave ring of 5; web IndexedDB with `navigator.storage.persist()`, plus export and import | `02 §13` |
| Tables by name | every table dump names its table and columns (generated by `table!` and `group!`); restore matches by name; a column the save predates takes its default or the value in `serialize::DEFAULTS` (the migration as data); a table the save predates starts empty | `07 D50` |
| Registry widths | a row saved narrower than the content is widened with defaults; a wider row refuses the load | `07 D50` |
| Mods | the header carries each enabled mod's id, version and content hash in load order; a different set warns | `07 D52` |
| Version | 13 at P2's foundation, 59 on 2026-12-01, 94 on 2026-12-21, 98 on 2026-12-22, 99 to 101 on 2026-12-23, 102 on 2026-12-24. A save from version 28 or later loads (`OLDEST` in `crates/sim/src/serialize/older.rs`; `tests/det/save-v28.bin` proves it) | `02 §13` |

**Replay.** Each save carries the player's `(apply_tick, Command)` log. AI commands are not logged, because the AI re-plans deterministically. `tools replay` recreates the world and compares yearly hashes (`02 §14`).

**Tests** (`02 §14`): unit tests per system on tiny worlds; market invariants as `proptest` properties; the RTS-against-TB parity test (360 ticks against 12 turns, identical hash); save, load and replay hash checks; smoke tests native and web (new game, year 1 at speed 5, save, reload, end a turn, turn report).

### The CPU budget

Reference machine: the test host, a virtual machine with 8 logical cores of a Ryzen 5 5500 and 20 GB, Windows Server 2025, release build (`07 D32`, `08 §1`). "Web" is the same machine in Chrome, single-threaded.

**Design budgets** (`08 §1`):

| Situation | Native | Web |
|---|---|---|
| Paused, no input, sound off | 0% CPU (no wake-ups; under 50 ms in 60 s) | 0% |
| Paused, no input, with music | ≤ 1% of one core, 600 ms in 60 s | no line of its own |
| Speed 3 (4 ticks/s), Medium, year 150 | ≤ 3% of one core | ≤ 8% |
| The same in an open star system and on a colony's board | ≤ 15% of one core | not set |
| Speed 5 throughput, Medium year 150 | ≥ 1,500 ticks/s | ≥ 300 ticks/s |
| Daily tick, Medium year 150, whole economy included | ≤ 0.3 ms median, p99 ≤ 3× | ≤ 1.2 ms |
| Economy per tick (≈ 320 markets, ≈ 1,500 cohorts) | ≤ 0.15 ms | ≤ 0.6 ms |
| AI planning, one empire | ≤ 1 ms | ≤ 3 ms |
| Worst single tick, Huge (1,000 systems, 24 empires) year 300 | ≤ 12 ms and a game year ≤ 3 s, judged at the design scale (≈ 450–1,000 colonies) | ≤ 15 ms |
| Owner's ceiling: one late-game year at speed 5 on the stress profile | ≤ 15 s | none |
| Map frame CPU, Huge, all layers | ≤ 1.5 ms | ≤ 4 ms |
| UI frame, busiest screen | ≤ 2 ms | ≤ 5 ms |
| Tactical step, 100 against 100 ships, 30 Hz | ≤ 0.5 ms | ≤ 1.5 ms |
| Large-action step, 2,000 ships, 30 Hz | ≤ 1.5 ms | ≤ 4 ms |
| Ground battle day (91 hexes, 20 brigades) | ≤ 25 µs | none |
| Flight view frame data | ≤ 0.3 ms | none |
| Empty shell resident memory | ≤ 128 MB working set, raised from 100 MB for R1's `wgpu` shell (DESIGN, 2026-11-28) | none |
| Resident memory, Huge year 300 | ≤ 150 MB | ≤ 250 MB |
| Save, Huge | ≤ 300 ms | ≤ 1 s |
| Cold start to main menu | ≤ 1 s; the very first, while the graphics driver builds the game's programs, aims under 5 s: about 1.9 s on the GTX 1060, 15.4 s before (2026-12-24, corrected the day after). In the menu and after a click there, at most 33 ms of work in a frame on the dev PC and 50 on the GTX 1060: 22 to 32 ms on the dev PC but for one click of 1,401 (known fault 79); the GTX 1060 is still to be timed | ≤ 3 s after download |

The GPU rows are on [Presentation and UI](Design-Presentation-and-ui).

**Re-baselined bench lines.** Since P1, the economy row, the full tick and M9's year-150 rows take as their 1× line the single-thread median of three host runs plus 10% (the throughput floor: the median over 1.1). CI fails at 2× (below half for throughput) when the workflow runs; the bench tool applies the same rule on the host. Host background load is accepted and judged on medians (`07 D51`). The lines recorded in `08 §1`, at calibration 1.0:

| Row | Original line | Lines since (decision) |
|---|---|---|
| Economy systems, 320 colonies | 120 µs | 311 (`D51`), 392 (`D57`) |
| Full daily tick of that world | 300 µs | 574 (`D51`), 780 (`D57`) |
| Dispatcher, steady state | 80 µs (M5) | 115 (`D54`), 195 (`D57`) |
| Dispatcher, worst case | 600 µs fixed | 441 (`D57`) |
| M9 Medium year 150 tick | 300 µs | 882 (`D51`), 986 (`D82`), 1,145 (`D57`), 1,345 (`D105`), 1,546 (`D108`), 1,505 (`D151`); per colony 5.09 µs (M-BASE, `D57`), then 6.77 µs (`D291`) |
| M9 speed-5 throughput floor | 1,500 ticks/s | 1,063, 944, 794, 722, 630, 628 ticks/s (same decisions); 193,000 ticks × colonies a second (M-BASE), then 143,600 (`D291`) |
| Web throughput on M9's world (uncalibrated) | 300 ticks/s | 228 ticks/s (`D291`) |

Since M-BASE (2026-11-20) the year-150 pair is stated per colony (`08 §1`). The `D291` lines (2026-11-26) are a deliberate debt: P-DELIV's piracy fix lets about twice the freight land at year 150, and the owner chose to merge with new lines and win the cost back in PERF-D (`07 D291`, `08 §1`).

The AI plan's CI tripwire is 330 µs × calibration (`07 D346`, the owner, 2026-12-24); it was 250 (`07 D55`). It was judged on the heaviest empire's median of nine timings (`07 D110`); since 2026-11-29 the row reads its max as the median of three passes, because one pass scattered ±20% (track M's option a, DESIGN). Since 2026-12-03 the row times a year of real planning days and judges the dearest empire's mean of its 12 warm plans, with a 3% margin between trees in one session; what the game pays on a plan's first run is printed and not judged (`07 D308`). The row was over the old line from the systems of December on: 401.5 µs against 291 on 2026-12-17, 422.6 µs with the carrier rework (H2d) in, 463 to 479 against about 297 on the morning of 2026-12-24, 323 to 329 against 291 to 305 with joint-9 later that day, and 322 to 327 against 296 to 300 with joint-12 that night. Against the new line, 390 to 395 on that host, the last reading holds. The year-150 day is inside its line again with joint-12: 6.64 to 6.70 µs a colony against 6.77 (`08 §1`).

### Idle cost

A paused, idle game steps nothing and draws no frame (the test `app::frames`), with one exception of the owner's (2026-12-21): the worlds of an open system or the planet screen keep turning, for 2 to 30 frames a second, not on Low or under *Reduced Motion* (PD1; its row in `08 §1`). The main menu, which is no paused game, is the owner's other exception (MB1, 2026-12-21): until a game has been on screen, its galaxy moves at 30 frames a second, and holds still at Low, under *Reduced motion* and while minimised. It used 5.7 to 6.4% of one core on the dev PC (`08 §1`). The CPU lines of the paused game are met since 2026-12-26: about 440 ms over 60 seconds with music, 1 ms with the sound off; it was 1,858 ms the day before. At year 150 and speed 3 the native game uses 3.3% of a core on the galaxy map, still over the 3% line, 9.9% in a star system and 12.8% on a colony's board, under their 15% (`08`, `03 §3`).

### PERF-D and PERF-2

**PERF-D** (the dispatch rework, track P, `07 D291`; the owner's call of 2026-11-26) was to win back D291's cost: the year-150 row under the old 5.09 µs a colony and the web build at 300 ticks/s or more, at D291's trade volume.
- Steps 1–2 (merged 2026-11-27): the flow-row index by open addressing, spawn's one-pass sector targets and the hub-field search's cell mask; exact, det unchanged. They merged by exception to the bench rule, since the -Bench failed only main's own rows (DESIGN).
- Step 3, pooling (merged 2026-11-27, a `sim-change`): freight from another hub is pooled by hub and drawn from that hub's cheapest spoke first; 11–12% less a ship call. Bench9 read 6.68 µs a colony against the 6.77 line (`00-status`). See [Trade and logistics](Design-Trade-and-logistics).
- Result: PERF-D reached the `D291` line, not the original 5.09 µs a colony or wasm ≥ 300 (`07 D300`). The owner treated it as done on 2026-11-27 (DESIGN change log).

**PERF-2** (`07 D300`, the owner's call of 2026-11-28) merged on 2026-12-07 (`eaacab6a`). What it did:
- An exact shortcut in the trade dispatcher (steps 1 and 2b-A) and batched joins when ships are added. The world hash did not change.
- The year-150 daily tick fell from 3,908.7 to 3,319.6 µs, 15% down and under its line, at 296 ticks a second. The crisis director's month fell from 250.8 to 129.7 µs.
- Two further dispatcher steps were tried and dropped: one was exact but slower, the other saved under 20 µs.
- The year-150 line stays per colony (`DESIGN` change log, 2026-12-07).

It did not reach the original lines (5.09 µs a colony, wasm at 300 ticks/s). `07 D300`'s other half, a whole-workspace pass to shorten the code, has no record of being done.

**Huge.** The latest reading is over the line: 3.70 s a year and a 16.80 ms worst tick at speed 5 on the second test host, on a world of 1,457 colonies and 6,934 ships (2026-12-08). `07 D239` judges the Huge target at the design scale (≈ 450–1,000 colonies at year 300); the AI-only run of about 3,000 colonies is a tracked stress benchmark, not a gate. On 2026-11-22 the owner accepted the design-scale baseline of about 3.0 s a year and a 9.7 ms worst day (731 colonies) after a bisect and a profile found no cut worth 0.2 s a year or 1.5 ms (`05 M14`). The web line was measured at 409 ticks/s against 300 then (`05 M14`).

**The war storm.** The stress run forces wars on a Huge year-300 world. On 2026-12-17 it took 14.25 s for the year against the 15 s ceiling, with a worst day of 60.7 ms (combat 33.9 of it) and a median day of 37.6 ms, on 12,103 ships. The owner set the worst day's line at 75 ms that day (GitHub issue 2).

**Scaling targets** (`08 §6`): Medium 400 systems, 8 AIs, daily tick ≤ 0.3 ms, AI plan ≤ 1 ms; Large 700 systems, 16 AIs, ≤ 0.6 ms, ≤ 1.5 ms; Huge 1,000 systems, 24 AIs, ≤ 1.0 ms, ≤ 2 ms. "If a milestone misses a budget by more than 2× after algorithmic work, the fix is an algorithm, an incremental update or a stagger, never a smaller galaxy." The stress profile for the 1.0 bench is Huge, 24 empires, ≈ 1,200 colonies, ≈ 6,000 cohorts, ≈ 40,000 ships in ≈ 2,500 fleets, 20 commodities and 600 events, at ≤ 15 s a game year (`08 §6`).

### Techniques and banned patterns

Techniques (`08 §3`): daily resolution; the event heap for timers; flag sets instead of scans; struct-of-arrays columns; incremental aggregates; the dirty-key modifier cache; routes computed once at order time; bounded solvers (the trade solve capped at 6 sources per deficit, AI candidate lists capped in data); cohorts instead of individual pops; lazy generation of surfaces and anomalies; the sim decoupled from rendering; instanced map draws uploaded on change; interned strings and text formatted on change.

Banned (`08 §4`, `CLAUDE.md`):

- A system that iterates a whole table every tick to check a per-entity timer or state.
- Monthly work for all empires on one tick.
- Recomputing an aggregate that an incremental update could maintain.
- Pathfinding inside a per-tick loop.
- Nested loops over two entity tables without an index.
- Per-entity `Box`, `Rc`, `Vec` or `String` in sim tables.
- `HashMap` iteration in the sim.
- `std::time`, I/O and `rand::thread_rng` in the sim; threads outside `sim::par`.
- UI code that formats strings or sorts rows every frame.
- Repainting while paused with no input, but for an open system's turning worlds (PD1); polling timers in the UI loop.

### Benches and the remote gate

**The gate** is `tools gate`, eleven steps: format, clippy, `structure` (no new circle of modules, no file over its line cap), `datacheck`, the example mod's check, shaders, models, `nextest`, the workspace build, `det` and the web build. The web build may be skipped when a branch changes only docs, tools or tests.

**The remote gate.** Tests and benches run on the two test hosts, not the dev box: plain gates on the second test host, benches on the test host (`07 D32`, `CLAUDE.md`). `scripts/gate-remote.ps1` mirrors the working tree with robocopy, runs `tools gate` there over WinRM and streams the log to `target/gate-remote.log`. Only that log claims a criterion or supplies a bench row.

| Switch | Effect |
|---|---|
| `-Bench` | also runs `tools bench`, then `tools smoke` (native and web) and `tools balance`, failing on a smoke failure or an expansion box (`07 D86`, `D170`) |
| `-Track <name>` | mirrors into a folder on the host, so concurrent tracks gate apart. One build runs per host at a time, held by a host-wide mutex |
| `-Quick` | the checks, tests and `det` only; never a merge gate |

Files whose content changed are written with the host's clock so cargo cannot reuse a stale artifact (`07 D107`). `scripts/host-run.ps1` runs ad-hoc host jobs under the same mutex.

**Measurement** (`08 §5`): `tools bench` runs the reference seeds after a calibration loop and prints every row against its 1× line, failing at 2×; `tools huge` measures Huge year 300 (`--colonies N` caps colonies for the design-scale row, `07 D263`); `tools bench --stress` runs the war storm on a cached Huge year-300 world (`07 D262`); one criterion bench (`crates/sim/benches/step.rs`); Tracy behind the `profiling` feature and puffin on F12; an idle test, run by hand, of the CPU over 60 paused seconds. GPU rows come from `space-sim --gpu-bench` and no gate enforces them (`08 §1`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Rust, daily tick | The economy resolves every tick at 1/30 of 30-day rates; AI planning is the only staggered periodic job | 2026-11-01 | `00-status` pass 6 |
| Backend measured | `glow` chosen over `wgpu` by the M0 measurement (later reversed for the presentation pass, see [Presentation and UI](Design-Presentation-and-ui)) | 2026-11-01 | `07 D19`, `03 §3` |
| `wgpu` | `wgpu` for the presentation pass | 2026-11-16 | `07 D231` |
| Testing host | Gates and benches run on the test host through `gate-remote.ps1` over WinRM | 2026-11-02 | `07 D32` |
| Architecture for performance and modding | Performance from architecture; per-colony markets kept; AI planning off the tick (M9); three concurrent tracks after M8c, each in its own worktree and host folder | 2026-11-13 | `07 D49` |
| Saves by name | Tables and columns restore by name, `serialize::DEFAULTS` as the migration list, save v13; only the previous version loads until 1.0 | 2026-11-13 | `07 D50` |
| P1 scope | Exact single-thread rework; snapping and lazy settling dropped; `rayon` and the spin pool dropped; bench lines re-baselined to host medians plus 10%, CI at 2×; 15 s per late-game year stays the hard guard. Replaced the earlier native `parallel` feature of `02 §6.4` | 2026-11-13 | `07 D51` |
| AI planning inline | Plans run between ticks with no thread; 250 µs tripwire, 330 since 2026-12-24 | 2026-11-13, 2026-12-24 | `07 D55`, `D346` |
| Huge judged at the design scale | 3 s a year and 12 ms worst tick at ≈ 450–1,000 colonies; the 3,000-colony run is a stress benchmark. Replaced the earlier ≤ 4 ms and ≤ 2 s Huge lines (`D234` before it) | 2026-11-18 | `07 D239`, `D263` |
| Core offloading | Threads only through `sim::par` (fixed partitions, ordered merges); det must hash the same single- and multi-threaded; the native client is the real target and the web stays single-threaded; a Cores setting (Auto, 1, or 2 up to cores − 1, capped at 8; Auto = min(cores − 1, 6) at 4+ cores) | 2026-11-18 | `07 D240` |
| Phase 1 reverted | Production and markets in parallel were slower at Huge; the harness stays with no caller; the Cores setting waits for a pass that pays | 2026-11-18 | `07 D261`, `DESIGN.md` change log |
| Huge baseline accepted | About 3.0 s a year and a 9.7 ms worst day at 731 colonies | 2026-11-22 | `05 M14` |
| D291's CPU lines | Merge the piracy fix with new year-150 lines (6.77 µs a colony, 143,600 ticks × colonies, wasm 228 ticks/s) as a deliberate debt; win it back in PERF-D | 2026-11-26 | `07 D291`, `08 §1` |
| Track U and R1 | The UI/UX pass moved ahead of the MVP on track U, starting with A1 and R1 (`wgpu` replaces `glow`) | 2026-11-28 | `07 D296` |
| R1's costs accepted | The shell line raised to ≤ 128 MB working set; the GTX 1060's frame line stays at 1440p; `wgpu`'s automatic backend pick | 2026-11-28 | DESIGN, `07 D231` |
| PERF-2 | A second performance pass plus a code-shortening pass, after the systems are final (at least after D290b), aimed at the original lines | 2026-11-28; merged 2026-12-07, the code-shortening pass not done | `07 D300` |
| AI-plan row | The max read as the median of three passes; since 2026-12-03 the dearest empire's average over a year of planning days | 2026-11-29, 2026-12-03 | DESIGN (track M), `07 D308` |
| War storm's worst day | A line of 75 ms, the year still 15 s | 2026-12-17 | GitHub issue 2 |
| Texture memory | Low and browser 512 MB, Standard 1 GB, High 2 GB, Very High as high as it can go | 2026-12-21 | `DESIGN` change log |

## Not yet built or still open

- **The code-shortening pass** (`07 D300`) has no record of being done.
- **Rows over their lines:** the AI plan (issue 3), Huge at year 300, idle CPU and speed-3 CPU. The original year-150 line (5.09 µs a colony) and the web build at 300 ticks/s are not met.
- **The Cores setting** (`07 D240`) is not built; it waits for a parallel pass that pays (`07 D261`). No simulation system calls `sim::par`.
- **Further parallel phases** (jobs, growth and happiness; the migration refreshes; per-empire dispatch) are scoped in `07 D169` and not built.
- **Threaded web build:** out of scope; it would need COOP/COEP, `SharedArrayBuffer` and a nightly `-Zbuild-std` build (`07 D169`).
- **The stress profile assertion** at ≤ 15 s per year is M23's (`08 §6`).
- **Other platforms' determinism:** the GitHub workflow that compared Linux, macOS and wasm32 has been switched off since 2026-11-17 (`03 §8`), so only Windows is checked.
- **Multiplayer:** lockstep multiplayer is post-1.0 (`SPEC.md §4`).

## Sources

- SPEC.md, scope tiers
- CLAUDE.md
- 02 Architecture: crate layout, simulation core, determinism, threading, time controllers, save and load, replay and testing
- 03 Tech stack: tools crate, CI
- 04 Blockers and risks
- 05 Milestones (P1, P2, M14)
- 08 CPU budget: budgets, banned patterns, measurement, scaling targets
- 07 Decisions: `D19`, `D32`, `D49`, `D50`, `D51`, `D55`, `D57`, `D110`, `D169`, `D231`, `D239`, `D240`, `D261`, `D263`, `D291`, `D296`, `D300`
- 03 Tech stack §3 (the backend, re-measured for R1)
- 18 Presentation and UI and 23 The UI/UX pass (R1)
- 00 Status
- DESIGN tracker
- `Cargo.toml`, `crates/sim/src/par.rs`, `crates/render/Cargo.toml`, `scripts/gate-remote.ps1`

## Related pages

- [Performance: goals, decisions and caveats](Engineering-Performance)
- [Testing and benchmarking](Engineering-Testing-and-benchmarking)
- [Overview](Overview)
- [Time and modes](Design-Time-and-modes)
- [Modding and data](Design-Modding-and-data)
- [Presentation and UI](Design-Presentation-and-ui)
- [Roadmap and status](Design-Roadmap-and-status)
- [Economy and resources](Design-Economy-and-resources)
- [Trade and logistics](Design-Trade-and-logistics)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [AI and victory](Design-Ai-and-victory)
- [Combat](Design-Combat)
