# Testing and benchmarking

**Status:** current as of 2026-12-21, read from the scripts, the workflow files and `crates/tools/src`. The GitHub workflow that ran these checks (`ci.yml`) is switched off and last ran on 2026-11-17, so the gate on a test host is what checks a merge.

Every claim that a milestone works, and every performance figure, comes from an automated run on a test host: the **remote gate**. Since 2026-11-25 there are two hosts, the test host (the test host) and the second test host (the second test host); timed rows come only from the test host. The gate proves the code is correct and deterministic; the bench, smoke and balance runs that follow it prove it is fast enough, starts and plays, and still produces a healthy game. A track's work merges to `main` only on a passing run, and the run's result is written into `00-status`. What the figures mean is on [Performance: goals, decisions and caveats](Engineering-Performance).

## The rules

- **Tests and benches run on the host, not on the development PC** (the owner's rule, 2026-11-02; `07 D32`; `CLAUDE.md`). A local `cargo gate` is only a smoke check.
- **Only the remote log claims a criterion or supplies a bench row** (`CLAUDE.md`). The log is `target/gate-remote.log`.
- **A smoke check on the development PC runs through `scripts/devpc-run.ps1`:** hidden, on a few cores, with a memory cap (the owner, 2026-12-05), and silent (the owner, 2026-12-22): a run with `--shots`, `--smoke`, `--measure` or `--load` never makes a sound, and neither does any game started with `MDA_MUTE` set, which the script does. A game started by hand for a test on that PC needs `MDA_MUTE=1`.
- **A run on the development PC doesn't touch its graphics card** unless it was started with `-Card` (2026-12-23). `cargo nextest run --workspace` includes tests that draw, and two such runs drew on the card while the owner had a game open. Without the switch those tests skip, and the log names them before its last line. With it, an open game is no obstacle; the script watches memory instead (the owner, 2026-12-23: "no hard blocks, just watch resources"). It refuses to start with under 5 GB free on the card or 12 GB in the PC, looks again every 10 seconds, and stops the run under 2 GB or 10 GB. `scripts/card-room.ps1` holds those lines, and its `-Test` checks them. A timing run also needs a quiet card, under 10% busy, or its numbers are wrong; the script doesn't check that. A run started some other way, without the script, still draws.
- **Every render test is a program of its own.** `cargo nextest` runs them that way, and so does the gate. `cargo test` runs them as threads of one program, and there a test that ends while another opens the card could leave the whole program standing for good (known fault 96). Such a program may use no processor time or keep one core busy, and it never fails by itself: give every such run a time limit.
- **On a test host a render test has to draw.** The tests skip where there is no graphics card, and a skipped one counts as passed. `scripts/gate-remote.ps1` therefore sets `MDA_DRAW=must`, and a test that finds no card fails the gate.
- **No track merges an expansion regression** (`07 D86`): a `-Bench` run fails if the smoke run or a judged balance box fails.
- **Golden hashes change only in a `sim-change:` commit** (`02 §6.3`), and the merge record lists the new hashes.

## The layers

| Layer | Command | What it proves | Where it runs |
|---|---|---|---|
| Format and lints | `cargo fmt --all --check`; `cargo clippy --workspace --all-targets -- -D warnings` | style; the determinism bans (`std::time`, I/O, `rand`, `HashMap` iteration, unstable sorts, `std` float functions) hold in `sim` and `ai` | gate |
| Lint fixture | clippy on `crates/lint-fixture`, which must **fail** | the bans are live, not silently disabled | only in `ci.yml`, so not today |
| Content | `tools datacheck`; `tools mod check mods/example`; `tools shaders`; `tools models` | the content JSON, the example mod, the shaders and the 3D models are valid | gate |
| Tests | `cargo nextest run --workspace` | per-system behaviour on small worlds; 829 tests at the gate of 2026-12-21 | gate |
| Determinism | `tools det` | the same seed gives the same world, through a save and through a replay | gate |
| Builds | `cargo build --release`; `trunk build --release` | the native and web builds compile | gate |
| Bench | `tools bench` | every budget row is inside 2× its line | `-Bench` |
| Smoke | `tools smoke` | the release app starts, plays, saves and reloads, natively and in a browser | `-Bench` |
| Balance | `tools balance` | AI-only games still expand and stay fed, within the judged boxes | `-Bench` |
| Scale | `tools huge`; `tools bench --stress` | the Huge year-300 rows and the war storm | host, on request; not in the gate |

### Tests

Integration tests live in `crates/sim/tests/`, one file per area (`economy`, `colony`, `military`, `diplomacy`, `hyper`, `starbase`, `politics`, `rebels`, `tactical`, `det`, `loadstep` and others), with more in `crates/app/tests/` (`engine`, `frames`, `guide`, `idle`). `guide` plays faction mode's guided first steps through the window's own input, pressing only what the guide marks (`docs/35 §8`). Market invariants are `proptest` properties, with their saved failing cases in `economy.proptest-regressions` (`02 §14`). The idle test opens a window and is run by hand; it asks for under 50 ms of CPU over 60 paused seconds, which the `wgpu` build misses (`08 §5`, [Performance](Engineering-Performance)). The parity test runs 360 real-time ticks against 12 turns and requires the same hash (`02 §14`).

### Determinism (`tools det`)

For each of three golden seeds, `det` runs the world twice, saves and reloads it, and requires every hash to equal the committed golden. For seed 1 it also replays the command log and requires the replay to match the live run. It then runs the battle fixture and compares its per-tick loss log with `tests/det/battle-log.txt`. The scripted legs play a player's commands through a save, a load and a replay, and a refused command of a script's own fails its leg (one upgrade retry is allowed). The scripted war must recruit 4 armies on tick 890, put at least 2 aboard by tick 1062, land and take a colony. Its line prints how many were aboard (4 on 2026-12-02) and how many were still building, and it loads a save made while the ground battle runs (`07 D307`, amended 2026-12-02). The test `threads_change_nothing` hashes each golden alike on pools of 1, 2, 3 and 8 threads (`07 D261`). The same determinism test can run compiled to WebAssembly in headless Chromium, but only `ci.yml` runs it, so the web's hash is not checked today.

### The gate (`tools gate`)

`tools gate` runs eleven steps in order and stops after the first that fails (nextest still runs every test, since 2026-12-23): format, clippy, `structure` (no new circle of modules, no file over its line cap), `datacheck`, the example mod's check, shaders, `tools models`, nextest, the workspace build, `det` and the web build. The web build is skipped when every path the branch changes is under `docs/`, `crates/tools/` or a tests folder, or is a `.md` file (the owner, 2026-12-05); the gate prints the skip. `cargo gate` is its alias. It prints each step's wall time as a table at the end, pass or fail (`crates/tools/src/main.rs`).

- **The speed test** (2026-12-25). `empty_world_throughput_at_speed_5` runs alone, and its verdict is a line and a row of the gate's table: "judged", "TOO SLOW" or "not judged". On a test host "not judged" fails too, with "a free host was not free": look for what else ran there, then run the gate again. The lines and their reasons are in `08 §5`. Until then it timed 200,000 ticks by the clock beside other tests, and failed when the host was busy.
- **Build profiles** (the owner's call, 2026-11-28). A plain gate builds the workspace, `det` and the web build with the `gate` profile: `release` with thin LTO and 16 codegen units (`Cargo.toml`), for which `det` hashes the same as under `release`. With `--release`, which `gate-remote.ps1 -Bench` passes, they keep `release`, so the timed rows and the smoke run reuse that build.
- **One build.** The workspace is built once and `det` runs from that build's own `tools` binary. `cargo run -p tools` had resolved other features and built `tools` a second time (6m17 plus 4m10 on the second test host; commit `830972cf`).
- **Files to split.** Next, as one task once the graphics branches of 2026-12-22 are in: `crates/app/src/shots.rs` (2,458 lines on 2026-12-22, cap 2,550), `crates/app/src/gpu_bench.rs` (2,572, cap 2,900), `crates/render/src/backend_wgpu.rs` (2,233, cap 3,000), `crates/render/src/galaxy.rs` (2,143, cap 2,400) and `crates/ui/src/map.rs` (2,984, cap 3,250). `crates/sim/tests/military.rs` (2,601, cap 2,750) splits at its next big addition. All grew before `tools structure` landed, and their caps leave room only for the branches then in line. `crates/tools/long-files.txt` lists every file over 2,000 lines. *Begun on 2026-12-24 with `track-an-volume`:* saving and reading the settings left `ui/src/lib.rs` for `settings.rs`, the names of worlds left `map.rs` for `map/names.rs`, and hyperspace's pictures and tests left the two bench files for `gpu_bench/hyperspace.rs` and `bench/hyperspace.rs`. No cap was raised.
- **`--quick`** runs the eight checks (format to nextest) and then `det`, with no app or web build. It prints "NEVER a merge gate" at the start and the end.

## The remote gate

`scripts/gate-remote.ps1` is the only route to a claimed result. The rules below are read from its comment header and code as of 2026-12-21.

### The two hosts

| Host | Short name | Role | Thin pool it writes to |
|---|---|---|---|
| the test host | the test host | the quiet box and the script's default; `-Bench` and all timed rows run only here | the first host's storage pool |
| the second test host | the second test host | added by the owner on 2026-11-25 (`07 D32`); 6 cores and 16 GB; plain gates (`CLAUDE.md`), within the limits below | its own storage pool |

Runs go to the test host by default. With `-ComputerName auto`, a plain gate takes the first free host, the second test host first, though the script's header says not to use `auto` until the second test host has a faster disk. A host is free when it answers, its build lock is free and its pool is under the start line (below). While both are busy the script waits, checking every 30 seconds. `-Bench` always runs on the test host, so timed rows stay on one machine. The log's first line names the host.

**The lighter load on the second test host** (the owner, by 2026-12-02; `07 D32`). This spares the second test host, because its disk was saturated. The rule was that every run goes to the test host and only overflow to the second test host, until it has a faster disk. `CLAUDE.md` now sends plain gates to the second test host again, and they run there (829 tests on 2026-12-21). What still holds:

- Benches, calibrations and all timed rows go to the test host.
- **Mind the daily scan.** Windows Defender scans the test host every day, set for 05:00 ET plus a random delay, and keeps one of its eight cores busy for almost an hour: 05:22 to 06:16 on 2026-12-24, and from 05:22 again on 12-25. A timing that runs beside it doesn't count for fine differences.
- the second test host takes one job at a time, in a track's existing warm target where there is one. `host-run.ps1` may run there within that. No script checks that the target is warm. `fmt-remote.ps1` still runs there by default (rustfmt only, no build).
- A run on the second test host is capped at 8,192 MB, because the machine has 15.9 GB of RAM. `host-run.ps1` and `gate-remote.ps1` refuse a larger `-MB` there before they copy anything. More is the owner's to agree: the track tells the spec session how much it needs and why, and the spec session asks the owner. Once that is agreed, the run passes `-AllowMB` along with the larger `-MB`. The other host has no such guard.

### Steps

1. **Mirror.** `robocopy /MIR` copies the working tree into `<dir>.src`, leaving out `target`, `dist`, `.git`, `node_modules` and logs. The `.src` folder keeps the sources' modification times, so only changed files cross the network (track T, 2026-11-28).
2. **Lock.** The run waits up to 6 hours for the host-wide mutex `Global\space-sim-bench`, then writes a running marker in a folder on the host. While the run is queued, a tag file in a folder on the host names its track and the process ids at both ends; if the local side goes away, the remote half gives up within about a minute (`07 D32`, 2026-12-02). The host removes the tag file once it has the lock, and the local side's next update, which finds no file, is its last (`07 D107`, amended 2026-12-03). `host-run.ps1` queues the same way, for up to 4 hours; `measure-remote.ps1` does not yet (known gap). An empty `wsmprovhost` with no tag file is a dead client's shell, not a waiter; WinRM closes it after its idle timeout.
3. **Update the build tree.** Once it holds the lock, the host compares the hash of each mirrored file with the build tree's copy and writes only the files that differ. A fresh write takes the host's clock time, so cargo cannot reuse an artifact built from older code (`07 D107`, amended 2026-12-02). Comparing content also repairs a tree left behind by a run that died between the mirror and this step. Files the mirror no longer has are purged from the build tree. Unchanged files keep their times, so a warm target is not rebuilt. If any of this fails, the run stops before it builds.
4. **Run.** Over WinRM, the host runs `tools gate` (plain), `tools gate --release` (`-Bench`) or `tools gate --quick` (`-Quick`). With `-Bench` it then runs `tools bench`, `tools smoke` and `tools balance`, all release builds; each of the three runs whatever the one before exited with, and any failure fails the run (2026-12-07). The session's memory is capped at `-MB`: 10,240 by default on the test host and 8,192 on the second test host (`07 D107`, amended 2026-12-03). **Where to look for the peak:** in `target/gate-remote.log`, the line `gate-remote: peak memory N MB of the M MB cap` just before `GATE EXIT`, and the `peak memory so far` lines at each step's start and each build's end. The test link's figure is the one after the `Finished` line under `cargo nextest`. Full-width cold test builds have peaked at 6,745 MB and over 10,240 MB on the test host (2026-12-03), so the gate on a host now builds the tests with 4 jobs (`GATE_TEST_JOBS`, set by `gate-remote.ps1`; a local `cargo gate` is unchanged). Report your peak with the gate. If a gate fails with LNK1102, os error 1455 or another allocation error and its peak is near the cap, suspect the cap before the code. A rerun in the same target is warm and keeps the crates that finished.
5. **Log.** Output streams to `target/gate-remote.log`, and the script exits with the remote status. A passing run ends `GATE EXIT 0`.

| Switch | Effect |
|---|---|
| `-ComputerName <host>`, or `auto` | the test host by default; a named host pins the run there; `auto` picks the host as above |
| `-Bench` | runs on the test host with the `release` profile and adds the bench, smoke and balance runs |
| `-Quick` | format, clippy, `structure`, `datacheck`, the other content checks, nextest and `det` only; the log carries a "QUICK gate ... NEVER a merge gate" banner; not allowed with `-Bench` |
| `-Track <name>` | mirrors into a folder on the host, so concurrent tracks do not overwrite each other (2026-11-13) |

### One build per host

Every gate, bench and `host-run.ps1` run holds the host-wide mutex for its whole run, so runs on one host queue (the spec session, 2026-11-29). This replaced the owner's cap of two gates at once (2026-11-22), because two cold builds do not fit in the second test host's 16 GB. A `-Bench` run also waits, after taking the lock, until no other track's running marker younger than 3 hours is live (the spec session, 2026-11-28: track M's gate half had once built beside another track's timed rows).

### The pool guard

The test hosts' disks sit in overcommitted storage pools (the spec session's rule, `DESIGN.md` change log, 2026-11-22). Per host:

| Pool use | Effect |
|---|---|
| under 83% | a run may start |
| under 81% | a run may start while another run is live on that host |
| at or over the start line | the run waits, checking every minute, for at most 6 hours, then exits 1 |
| over 88% during a run | the run's process tree is killed (checked about once a minute) |

One point of the first host's storage pool is 3.64 GB. Trim is on in Windows and on the test host's virtual disk, and on 2026-12-23 `C:` held 253.9 GB beside 255.2 GB in the pool. Windows' own retrim of the test host's `C:` fails every time, with "Incorrect function" (0x80070001): from 2026-10-20, where the log begins, to 2026-12-22 23:26 ET. The cause is unknown and nothing was changed; it is on the spec session's list for the owner.

### Targets

- **the second test host keeps each track's target warm** between runs (the owner's call, 2026-11-28; the second test host's disk is outside the first host's storage pool). Before a gate or a host run there, `scripts/clear-targets.ps1` clears the run's own target when it holds over 60 GB, and, while `C:` has under 25 GB free, the least recently used other track target (a gate's or a host run's, by the newest entry in the folder), never one whose run has a live marker (`docs/03 §6`). It does this although the lighter-load rule says no target clears: it keeps the disk from filling.
- **On the test host every plain or `-Quick` gate builds in one shared warm target**, a folder on the host (the owner, 2026-12-05). It is kept between runs, and cleared before a gate only when it holds over 60 GB or the pool has reached 83%. A host run's own target there is cleared before it builds when it holds over 60 GB (2026-12-21).
- **A `-Bench` run keeps its own target** and clears it afterwards.

### Ad hoc runs

`scripts/host-run.ps1` runs any one tool or build under the same mutex, on the test host by default or on the second test host, in the track's own scratch folder a folder on the host, with the run's memory (8,192 MB by default) and time (5,400 s by default) capped in a job object. It mirrors and updates that tree as the gate does (steps 1 and 3 above; 2026-12-02). It writes a running marker so gates count it (2026-11-24). With `-Timing` (on by default for `tools huge` and `tools bench`) it waits up to 15 minutes for a quiet host and reports `timing: CLEAN` or `timing: DIRTY` with the other processes' CPU seconds. Since 2026-12-01 it exits 1 when the host never answered or a step never reported its exit (commit `fd447ab1`).

## The bench

`tools bench` prints the `08 §1` rows as a table and exits non-zero if any row is over its limit.

- **Calibration.** Before measuring, the bench hashes 64 MiB with FNV-1a and times it. The reference is 60 ms. The scale is that time over 60 ms, never below 1.0; every line is multiplied by the scale, so a busy or slower machine is given proportionally more room. Recent host runs read 1.19 to 1.27.
- **Rows.** Empty tick (p50 and p99 over 200 samples of 1,000 ticks); 20 science ships exploring; galaxy generation at Medium and Huge (median of five); the economy systems and the full tick of a 320-colony world; the trade dispatcher, steady and worst case; Medium year 150 (tick, throughput, the heaviest AI plan, the navy planner's share of a plan); the ground battle day, tactical and large-action steps, route search, flight view data, and modifier refold. Rows added since 2026-11-24 include the endgame crisis director's month (M20d), the great works at 400 works and the weather raster with 8 storms (O6b, timed 2026-11-30: 513.1 µs against 584.6 and 0.532 ms against 2.55), and the resolver's calibration matchups (`DESIGN.md` change log, 2026-11-28 to 2026-11-30).
- **The AI-plan row** times AI planning the way the game runs it (the owner's call, 2026-12-02, `07 D308`). The year-150 world runs one more year, and every AI empire's plan is timed on each of its 12 planning days, after its budget refresh. The row judges the dearest empire's average plan against 330 µs × calibration (250 until 2026-12-24, `07 D346`). It prints the slowest single plan, the slowest plan of a `works` month and the first-run cost beside it, for reading and not for judging. Before that, the row timed one tick with stale budgets, and it missed both the dear plans and the cheap ones. `tools aiplan` times each step of each empire's plan on the same days for diagnosis. A branch is judged against main in the same session, with a 3% margin (three CLEAN sessions, 2026-12-03). Only the warm plans are judged: **a pass on this row is not a pass on what the game pays on a first run**. In those sessions the first runs' mean was 300 to 385 µs, against a line then of 297 to 299.
- **Lines.** Each row has a 1× line and fails at 2×. Budget rows use the `08 §1` budget. The economy, full tick, dispatcher and year-150 rows use measured lines: the single-thread median of host runs plus a margin (`07 D51`). The lines are constants in `crates/tools/src/bench.rs` (for example `ECON_LINE_US` 392, `FULL_LINE_US` 780, `DISPATCH_LINE_US` 195). Since `07 D291` (2026-11-26) the year-150 pair is set per colony: `Y150_US_PER_COLONY` 6.77 µs and `Y150_TICKS_COLONIES` 143,600 ticks × colonies a second. Since 2026-11-30 the Huge route-plan row's line scales with the route's length (200 µs × cells / 53), because `07 D305`'s Milky Way map lengthened the bench's route from 53 to 65 cells.
- **Pairs.** A branch is judged against `main` in the same session. A run whose calibration is more than 10% off its pair's is void and is re-run once (2026-12-08).
- **Rows over their lines** on 2026-12-24: the worst planning day, a route plan with 22 beacon roads, the day 40 refits are finished and the gene pools' settlement. See `08 §1` and [Performance](Engineering-Performance).
- **Re-baselining.** A line is raised only by a recorded decision, when the world the row measures has grown and the cost per colony is flat (`DESIGN.md` change log, 2026-11-20). A merge whose total rose is judged per colony.

**Hull balance.** `tools calibrate` counts how many of its class's standard ship ten of each warship hull match at each tier, against the owner's 8 to 12 (`07 D350`), and names the hulls that miss. It's a report and fails nothing until the hulls' strengths are set. Run it after any change to guns, hulls, ship technologies or automatic fitting. `tools bench` had a hull row until 2026-12-25; ten ships a side take minutes, and the row timed nothing.

**Smoke.** `tools smoke` drives the release app through its own actions: new game, year 1 at speed 5, save, relaunch, load, switch to turn-based, end a turn, and check the turn report shows. It runs natively and in headless Chrome against the gate's `dist`, and prints two throughput rows, the year at speed 5 natively and in WebAssembly (`07 D170`).

**Balance.** `tools balance` runs AI-only games, by default 3 seeds for 100 years, writes per-year CSVs and judges boxes drawn from `01 §18`, such as the First Jump by year 3 and colonies outside home by years 20 and 50; the other targets print as probes (`07 D147`). Some boxes are judged on an eight-seed mean (`DESIGN.md` change log, 2026-11-24).

**Judges for a change to the computer empires.** A change that moves how AI empires play is tried on throwaway seeds, then judged once on fresh ones, with and without the change (often 24 games of 300 years each way). The limits stand in a script whose hash is noted before the first judged game. Before that hash, every line gets its false-alarm rate, and none may stand over 10% (the spec session, 2026-12-25, `07 D344`):
- **How:** take pairs of earlier games of the same seed, with and without some change. Draw as many pairs as the judge will play, with repeats, and swap the two games of a pair at random, so that no effect is left. Run the judge on 2,000 such draws and count how often each line fails. Write the figure beside the line.
- **A line over 10%** measures luck. Word it "not more beyond chance, and never over" a hard limit, and set that limit where luck rarely reaches it.
- **Draw the trial's own pairs too,** without the swap. That tells how likely the change is to pass, and whether the judged run is worth its hours.

**Merging on a failed bench row.** Several merges since 2026-11-27 went in on a `-Bench` that exited 1 only on rows main already misses (the M9 daily tick, the planning-day row, the hull balance), each recorded by the spec session as an exception in the `DESIGN.md` change log (for example PERF-D steps 1–2 on 2026-11-27, D290c on 2026-11-30, D282 on 2026-12-01). The `07 D86` rule on smoke and balance boxes is unchanged.

**Arena (`tools arena`).** Added with AS0, the first milestone of the AI strength programme, merged 2026-12-01 (`docs/25 §1`, `07 D302`, `D303`). It plays AI variants seat against seat in mirrored pairs (seeds from 1001; a held-out set from 5001) and gives a verdict by a sequential probability ratio test (SPRT). `--audit` runs the loss audit with outcome codes, in chunks joined by `--merge` so a long audit releases the host between chunks. `--noise` and `--fpr` run a noisy A/A comparison; the measured false "better" rate was 4.81% against α 5% (`00-status`, 2026-12-01). The arena is not part of the gate or of `-Bench`.

**Scale runs.** `tools huge` runs Huge to year 300 (`--colonies N` holds the world at the design scale, `07 D263`). `tools bench --stress` runs the war storm on a Huge year-300 world cached on the host (`07 D262`). Both report against lines but are not part of the gate.

## GitHub Actions

**None of these checks a merge today** (the repository's settings and logs, 2026-12-21). `ci.yml` is switched off and last ran on 2026-11-17. The repository has no Cloudflare secrets, so nothing is deployed by it. `nightly.yml` was switched off on 2026-12-21 at the owner's word, and balance runs on the test host. From mid-November it had shown green while its build failed without the ALSA library, because the pipe into `tee` hid the failure. Both faults are fixed in the file, but it has not been run since. `release.yml` works, for Linux only. The table says what each file does when it runs.

| Workflow | Trigger | What it runs |
|---|---|---|
| `ci.yml`, native job (off) | push to `main` and pull requests, except changes only to `docs/**` and `*.md`; manual | format, clippy, the lint fixture, `datacheck`, nextest, `det`, release build, bench (table in the job summary), binary size ≤ 15 MB, `cargo deny` on Linux. Linux only on push and pull request; Linux, Windows and macOS when started by hand |
| `ci.yml`, wasm job (off) | same | `trunk build --release`, size ≤ 8 MB raw and ≤ 2.5 MB brotli (the wasm is well past both now), the determinism test in headless Chromium, then a Cloudflare Pages deploy on pushes to `main` |
| `nightly.yml` (off) | 03:17 UTC daily; manual | `tools balance --years 200` on 3 seeds, with the table in the job summary and the CSVs uploaded |
| `release.yml` | tags `v*` | a Linux release build staged with licence files and attached to a GitHub Release; it passed for 0.2.0 and 0.3.0 to 0.3.2. The Windows installer and the web zip are built with `scripts/package.ps1`. Both run `scripts/clean-check.ps1`, which fails a release that holds the build machine's paths or names (in the workflow not yet run) |
| `sync-wiki.yml` | pushes to `main` touching `docs/wiki/**` | mirrors this wiki to the GitHub Wiki, and a scrubbed copy to a public repository |

## How a result is recorded

A track gates its own branch with `-Track <name>`: a plain gate for correctness (on the second test host, or the test host), and a `-Bench` on the test host when the change can move timed rows. When two tracks land close together, the merge records cite the second lander's plain gate on the combined tree with an earlier `-Bench` of the same code (the "second-lander rule" in `00-status`). The spec session verifies the log, merges, and adds a line to `00-status` naming the commit, the test count, `GATE EXIT 0`, any re-blessed golden hashes, the save version, the headline bench rows and the lines of code added. Design consequences go to the `DESIGN.md` change log.

## Not yet built or still open

- **A working GitHub workflow.** `ci.yml` is off, and its Playwright step was only a placeholder; the browser smoke runs on the host through `tools smoke`.
- **Other platforms.** Linux, macOS and wasm32 determinism is not checked by anything today. Windows is, in every gate.
- **GPU rows.** Frame times and memory by backend come from `space-sim --gpu-bench` on the host's GTX 1060 and are not enforced anywhere (`08 §1`). They leave out the interface; `--gpu-bench-whole <folder>` times whole frames with it, in hyperspace and in a full home system, and saves a picture of each (2026-12-22). **Compare its rows only at the same clock (2026-12-23).** The GTX 1060 lowers its clock under a light load, and the same scene has read two to three times as long from one run to the next. On the first run with the clock logged, the home system took 1.23 ms at 1911 MHz and 1.86 ms at 1227 MHz. So the test draws each row's own frame over and over for 3 seconds before timing it, and prints the clock the row began and ended at. A row more than 3% below the run's highest clock is timed again, twice at the most; `*` marks such a row, so use the one without it. **These rows say what the card can do at its high clock, not what a player's frame takes.** In play a light scene may run at the low clock and take longer: the lowest tilt over the home system took 1.36 ms at 1898 MHz and 2.04 ms at 1227 MHz, both far under 16.7 ms. The clock comes from `nvidia-smi`; on other cards the column says "not known". It has two processor columns: the interface's own work, and the same with what it sends to the card counted, which is the one to judge a frame by. The small 3D rows depend on their order: the same hull reads about twice as high run last as run first, so don't compare shapes by position (2026-12-03, `08 §1`, `07 D312`). **Four character rows draw a test mannequin, not a person** (found 2026-12-22, when every row was pictured): both "hero (200 pt)" rows, "creator, full view" and "ten characters". The figures of 2026-12-04 for them (0.711 ms, 0.738 ms) are the mannequin's. The rows with hair and with full dress draw the real body.
- **The stress assertion.** The war storm reports against its lines (15 s a year, 75 ms worst day since 2026-12-17) and is not in the gate.
- **Profilers.** Tracy is behind the app's `profiling` feature, and puffin opens on F12. There is one criterion bench, `crates/sim/benches/step.rs`.
- **Other tools.** `tools` also has `run`, `replay`, `soak`, `loadcheck`, `stuck`, `supply`, `fieldcost`, `roads` (the AI empires' beacon roads by year, and the share of fleet travel on them), `pacts`, `ai`, `calibrate`, `icons`, `sprites`, `gptick`, `refused`, `probe`, `stars`, `lives`, `origins`, `gc2`, `psf` and `sky` subcommands, and, added since 2026-11-24, `persona` (M12c's force-multiplier probe), `cw0` and `tiers` (the combat rework's engine and tier-ladder measurements, `docs/24 §7.1`), `aiplan` (per-step AI-plan timings), `galaxy` (the generated systems as a PNG, `07 D305`), `empire` (one empire's year) and `wartime` (the wars, falls, charges and debts of AI games as raw rows, read by `docs/judges/track-c-denial-judge.py` and `track-c-debt-judge.py`). They are diagnostics outside the gate and are not described here.
- **Gates pinned to a busy host** dropped their remote connection after about 30 minutes (the daily summary of 2026-11-30). No record of a fix was found; a track whose gate drops tells the spec session.

## Discrepancies noted

- **Gate steps.** `CLAUDE.md` lists eight steps; `tools gate` runs eleven (the example mod's check, shaders and `tools models` were added).
- **What `-Quick` runs.** The header of `gate-remote.ps1` says fmt, clippy, structure, datacheck, nextest and det; `tools gate --quick` also runs the example mod's check, `tools shaders` and `tools models`.
- **The two-gate cap in `host-run.ps1`.** Its header still names it; one build per host replaced the cap on 2026-11-29.
- **the second test host's role.** `CLAUDE.md` sends plain gates to the second test host. The headers of `gate-remote.ps1` and `host-run.ps1` still call it overflow only (`07 D32`, 2026-12-02), and the scripts default to the test host.

## Sources

- CLAUDE.md
- 03 Tech stack: tools crate, CI
- 08 CPU budget: measurement
- 02 Architecture: determinism, replay and testing
- 07 Decisions: `D32`, `D51`, `D86`, `D107`, `D147`, `D170`, `D261`, `D262`, `D263`, `D291`, `D302`, `D303`, `D305`
- 25 The AI strength programme: the arena
- 00 Status; DESIGN tracker (change log); daily summary 2026-11-30
- `scripts/gate-remote.ps1`, `scripts/host-run.ps1`, `Cargo.toml` (`[profile.gate]`), `crates/tools/src/main.rs`, `crates/tools/src/bench.rs`, `crates/tools/src/arena.rs`, `crates/tools/src/smoke.rs`, `.github/workflows/ci.yml`, `nightly.yml`, `release.yml`

## Related pages

- [Art and graphics techniques](Engineering-Art-and-graphics-techniques)
- [Performance: goals, decisions and caveats](Engineering-Performance)
- [Architecture and performance](Design-Architecture-and-performance)
- [Roadmap and status](Design-Roadmap-and-status)
- [Modding and data](Design-Modding-and-data)
- [Home](Home)
