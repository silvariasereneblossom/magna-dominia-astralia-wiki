# Track AN, 2026-12-08: `--load`, and the living sky's CPU cost measured (00:01 to 11:28 ET)

Track AN: the stars, the bodies' rotation, the living sky, the odd stars and the colony's hexes in 3D. Earlier logs: [2026-12-07](Sessions-Logs-2026-12-07-track-an), 2026-12-05.

## Decisions and requests

- **The owner, 00:01 ET, in the spec session**, asked about the living sky's CPU cost on Standard: "Keep on Standard, measure". The spec session's reading: the gate tip lands as it stands (the sky steps with the map's own repaints); then the smooth sky, ten repaints a second, is measured as a visible release run on a test host, never on the owner's PC; a small cost re-bases `docs/08`, a large one goes back to her.
- **The owner, about 08:10 ET:** "I'll connect by RDP" (her own account on the test host; the console session there belongs to another account and another project and was not used) and "Yes, add --load". **About 08:56 ET:** "Yes, go ahead" to one-shot scheduled tasks under her account on the test host, each removed after its run. **About 09:15 ET:** "Yes, take screenshots" (two pictures of her session per run, deleted with the scratch folder once the report is written).
- **AN's own:**
  - `--load <file>` opens the save in place of the main menu, and leaves the menu up with a notice when the file cannot load.
  - The saves for the runs were grown on the dev PC slot by a throwaway test in the build copy, so the test host built only the three games.
  - After the first batch's pictures, the year-150 runs were dropped from the other two batches (below), and one paused run and one Low run were added.

## Findings

- **The speed-3 idle check has measured the main menu since M14.** The app opens at the menu, a front screen pauses the game, and `app/tests/idle.rs` launched with `--speed 3` alone.
- **The sky as built costs nothing that can be measured; ten repaints a second costs about 5.3% of one core.** New Medium game, Standard, speed 3, CPU over 60 s, three runs each on the test host: main 4,672 / 3,328 / 3,094 ms; the gate tip 3,797 / 3,938 / 3,953 ms; the gate tip with ten repaints a second 7,438 / 7,031 / 7,078 ms.
- **The whole app is far over its lines on main:** 5.2 to 7.8% of one core at speed 3 against the 1% check, and 359 ms a minute paused in the game against the 50 ms rule. Neither is the sky's.
- **Year 150 was not measured.** A world grown with the AI playing every empire opens on a battle of the player's, and the app stops the clock for it.
- **The game opened as a 1,280 x 800 window, not full-screen,** in the 2,560 x 1,440 RDP session, though the saved display setting there is borderless. Not explained.

## Status changes

- **`track-an-gate` = `8bb8c5ec`:** `--load` added as its own commit on the gate tip. Smoke on the dev PC slot (hidden, CPUs 12 to 17): clippy with warnings as errors clean; 121 of 121 tests in `ui`, `render`, `app`, `data`, `view` and `tools`. Entry 24 in the the test host queue; the gate has not run.
- **`track-an-idle` = `3657636e`, not for a merge yet:** `idle.rs` rewritten to open games with `--load` (a new Medium world against 1%, year 150 against 3%). It compiles; the checks themselves have not been run by hand, and their thresholds are not re-based.
- **`track-an-sky10` = `53258112`:** the ten-a-second line, measurement only.
- **The measurement ran 11:06 to 11:25 ET** in the owner's RDP session on the test host: 15 runs in three batches, one scheduled task each, all removed. Her game settings and saves there were copied aside and put back; the scratch folder and every picture are deleted. the test host went to track EV at 11:28 ET.

## Open items

- The owner's call on a smooth sky on Standard, now with figures: the steps as built at no cost, ten a second at about 5.3% of a core, or a rate between (four a second is about 1.3% by estimate).
- How the check gets a running year-150 game: a launch option that resolves the player's battles by themselves (AN's pick), or growing the world on until no battle is pending.
- The whole app's cost at speed 3 and when paused, on main: whose it is to find is the spec session's call.
- The gate at entry 24, then HX1's as-built notes with the reference card's figure, and the first moving captures of the sky and the odd stars.

## After the report: the owner's three calls, and `--auto-resolve` (11:30 to 12:16 ET)

- **The owner, 11:30 ET, through the spec session:** the sky, "Stepped only" (the gate tip lands as built; the ten-a-second branch stays a measurement and is merged nowhere); year 150, "Auto-resolve option"; the idle cost, "Investigate first" (the perf session takes main's paused and running cost; the rewritten check's thresholds stay as they are until then). The window that opened at 1,280 x 800 went to track T, which found the cause: the game asked for 1,280 x 800 straight after going full-screen.
- **`--auto-resolve` committed on `track-an-gate` (`ee39a6e1`)**, beside `--load`: the player's waiting battle gets no prompt and takes the prompt's fourth way at once, the same command the Auto-Resolve button sends, so the clock is not stopped for it. RTS and TB alike; no sim change. Smoke on the dev PC slot (hidden, CPUs 12 to 17): clippy with warnings as errors clean; 122 of 122 tests in the six crates, the new one `driver::tests::auto_resolve_answers_a_waiting_battle_and_the_clock_runs_on`.
- **`track-an-idle` = `89f1c6c1`**, on the new gate tip: the speed-3 checks start with `--auto-resolve`. That last change has not been compiled.
- **A correction to the report, made in it:** the battle prompt was seen in one of the four year-150 runs and inferred for the other three, whose pictures AN deleted unopened; and the gate tip's 1,219 ms with no `--speed` is not a pair for main's 359 ms plain pause (another save, another screen, another build).
- **From the perf session:** no run had sound, since the audio starts on the first input and none went into the session.
- **The next visible run, planned and not arranged:** year 150 at speed 3 with `--auto-resolve` on main and the gate tip, a plain pause on the new game for both, the battle prompt up for both, and track T's borderless check (the window's rectangle with no arguments and with `--window`), with every picture opened before it is deleted.

## The second visible run (15:34 to 18:05 ET)

- **Arranged by the spec session with the owner for the evening** ("Connected, I'm off it", 17:23 ET, relayed), at the test host's slot 11e. 28 runs in her RDP session, 17:26 to 18:02 ET, in three batches, one scheduled task each, all removed; her game folder copied aside and put back, equal by hash; the scratch folder on the test host deleted. All 56 pictures were opened before they were deleted. The report is `track-an/sky-measure/report2.md` in the spec session's notes folder.
- **Three release builds on one base,** main `66f617d6` with track T's borderless fix, each with the perf session's frame log (`MDA_FRAME_LOG`), `--load` and `--auto-resolve`: main as it is, the perf session's two fixes (`f61f2f90`), and this branch's stack. Measurement branches `track-an-m-log`, `track-an-fix-log` and `track-an-gate-log`, merged nowhere. Not today's main: TF1b is not in them (the spec session agreed, 17:16 ET).
- **Year 150 at speed 3 is over `docs/08 §1`'s 3% row in all nine runs,** 7.6% to 17.1% of one core (main 9.5%, 13.4%, 7.6%; the fixes 14.4%, 12.1%, 17.1%; this stack 9.1%, 7.9%, 7.7%). The first measurement of that row on a running game; `--auto-resolve` kept the clock running.
- **The sky costs nothing measurable.** This stack against main at speed 3: median 3,828 ms against 4,141 on the new game, 4,766 against 5,672 at year 150.
- **The perf session's fixes are not cheaper on screen and are the dearest at year 150.** Their extra frames are asked for by egui's `scroll_area.rs:1611`. The spec session held the fixes' gate (11c) on this.
- **A paused game draws no frame and still uses 141 to 1,375 ms a minute** (the check's rule is 50 ms). Cause not known.
- **The headless repaint loop does not show on screen:** main draws 240 to 420 frames a minute at speed 3.
- **Track T's fix holds:** no arguments gives a window of `0,0 2560x1440`.
- **`--load` conflicts with main since TU1** (the tutorial's state rides in a save: `saves::Loaded`, a fifth field). Re-fitted on the measurement branches (`eada0299`); entry 24's merge of main takes the same fix. The merged tree passed the dev PC smoke before the run: clippy clean, 129 of 129 tests, 3 skipped.
- **Not shown:** whose the paused cost is; why main's year-150 runs spread from 4.5 to 8.0 s with the same frame count; anything with TF1b. The three 1,280 x 800 runs do not tie back to the morning, since the window opened beneath another window of the owner's.
