# Track AN, 2026-12-15: the sky's cost split by part, and the map row trimmed back (18:23 ET on 12-09 to 13:46 ET on 12-15)

Track AN: the stars, the bodies' rotation, the living sky, the odd stars and the colony's hexes in 3D. Earlier logs: [2026-12-09](Sessions-Logs-2026-12-09-track-an), [2026-12-08](Sessions-Logs-2026-12-08-track-an), [2026-12-07](Sessions-Logs-2026-12-07-track-an).

## Decisions and requests

- **The owner, 17:41 ET on 12-09, through the spec session:** the sky stack merges with its map row 7.5% over the judge track AN had set, the miss recorded as hers; the follow-up is to split the cost by part and trim what can be trimmed. The spec session: "Brief me before code."
- **The owner, 23:31 ET on 12-09, through the spec session:** every track holds at 90% of the weekly usage, until the reset at 12:00 ET on 12-14. The split's run waited through it.
- **The spec session on the split:** go as briefed, the measurement branch never merged. It asked for today's main as the control; track AN answered that today's main contains the sky stack and cannot be the control without it, and the spec session agreed: "you're right; I missed that B is the control."
- **The spec session after the split (10:28 ET on 12-15):** "The 1440p reading stands; no re-run needed. Yes, start the map trim." The system view's star trim "changes what's drawn, so it waits for the owner with shots later."
- **The spec session after the trim (13:45 ET on 12-15):** "Both misses are recorded as misses, but neither blocks." No re-cut judge. Write the docs and run a plain gate with trunk on the second test host, main merged fresh.
- **AN's own:**
  - The measurement branch was cut from the gated tree `8a98e1e5`, not from the day's main, so it differs from the control `d1ad4778` by the sky stack alone.
  - The trim keeps one instance buffer a layer and draws it as runs in order, so nothing drawn changes; its judge was written and hashed before any code.
  - The before state of the trim (main plus frame hashes printed after the timed rows) stands for main in the measurement, on the spec session's word.

## Findings

- **The map's 0.09 ms was the shared quad shader, not the stars.** With the map's stars put back to the plain shape with no sky, then to main's colours and sizes, the row did not move (1.438 ms each way against a control of 1.346, GTX 1060, 1440p). The living sky and AN3's colours each cost under 0.02 ms. Track AN had guessed the colours.
- **The system view's 0.09 ms is the live star's pixels:** +0.084 ms; the planets' axes under 0.02 ms.
- **Trim 1 brings the map row back:** 1.350 ms against the day's main at 1.462 and `d1ad4778` at 1.345, +0.3% on the control. Frames are equal by hash before and after on the host's card (16 of 16), and on the dev PC's card for the trim's first base (15 of 15); see the correction below.
- **Every row with quads gains a little from the trim**, the battle among them (−2.2%), which is why a "within 2%" line on the battle failed on the better side.
- **Three faults in AN's own judges, all reported:** "the parts sum to the whole" in the split's brief could not fail, the parts being steps of one chain; the trim's battle line forbade an improvement; and a check of main against `d1ad4778` on untouched rows could not hold once other tracks had changed those rows.
- **Main is dearer than `d1ad4778` on rows the sky does not touch:** real space +21.9% and the battle +15.0% at 1440p on 12-15. The spec session: expected, from track HS's dressed hulls, whose cost the owner accepted.
- **Bench runs of the newer trees were timed DIRTY** on the test host on 12-15 (the Windows System process, 6 to 13 s a run); the runs of `d1ad4778` were CLEAN. The dirty runs repeat within 0.7% and match 12-09's CLEAN figures within 0.3%.
- **A correction, found 18:44 ET on 12-15: two dev PC hash results were void.** Trim 1's smoke on the merged tree and trim 2's smoke each built two source copies (`local-build\an-src-t0`, then `an-src-t1` or `an-src-t2`) into one kept target folder. For the second copy `cargo run -p app` compiled nothing and ran the first copy's program, so "16 of 16 equal" compared main with itself, and trim 2's "the row did not move on the dev PC" likewise. It showed when SP1's base printed SP1's own new bench row. What stands: trim 1's first smoke (its app was compiled; 15 of 15) and every host run (one tree at a time; their rows and hashes differ by tree). From now on each tree has its own target folder.
- **The first row of a bench run moves by itself:** the map at 1080p read 0.926 then 0.958 in one tree's two runs, and 1.072 then 0.979 in another's. Judged rows are at 1440p.
- **Trim 2 step 1 missed and is not merged (15:16 to 16:37 ET on the test host; `track-an-trim2` `68b2e3b5`).** The live star's per-star values worked out once a vertex: the system view read 0.908 ms against main's 0.905 and `d1ad4778`'s 0.839 at 1440p, +8.2% where its judge allowed 5%, and both system view frames differed from main's by hash on the GTX 1060 (the dev PC's "equal" is void, see the correction below; the size not measured). The spec session, 16:50 ET: not merged, step 2 shelved, no sitting to size the difference. Recorded in `docs/23 §8`.

## Status changes

- **`track-an-split` = `de01ccb5`**, measurement only, merged nowhere: five bench rows on the gated tree. Ran on the test host on 12-15, 09:58 to 10:26 ET.
- **`track-an-trim1`**: the bench's frame hashes (`46d8927f`), the trim (`cb422b01`), merged with main and documented. Smoke-checked hidden on the dev PC (fmt, `tools shaders`, clippy on `render`, `app` and `ui`, `render`'s tests) and measured on the test host on 12-15, 12:08 to 12:58 ET. Its gate on the second test host has not run.
- **`docs/23 §8` and `docs/08`** carry the split's figures and the trim's as built.

## Later on 12-15: the opening's draft, the owner's answers, SP1

- **The owner's answers, through the spec session.** 17:54 ET: the request to ESA, "Not now" (SP3 stays held); the opening, "Draft one for me". 17:56 ET: the system view's axis, "A: north up, real tilt", as built; the three stray PDFs, "Delete all three" (the spec session deleted them). 18:39 ET, from SP1's sheet: the aperture, "A: four vanes"; the anchor, "White at magnitude -1.5".
- **The opening's draft existed.** Track AN told the spec session at 16:50 ET that it had no plan for the opening; it had searched only its own notes folder. `track-an-op0-storyboard.md` (12-04) is the draft; it now opens with a half-page outline and its "Needs" column is brought up to main.
- **SP1 built** on `track-an-sp1`: `tools psf`, `assets/sky/psf.json` and `psf.png`, the sky star as shape 17 with its own pipeline, a sheet for the owner, two bench rows. `docs/23 §8` has it as built with its judges. The 12-09 plan's premise on exposure was wrong (a star at the limit at one display step); the judges were re-fixed before code.
- **HX2's bevel cut** was committed on `track-an-hx2` (`f80259d6`) and its dev PC run stopped unmeasured when the spec session dropped it.
- **SP1's host sitting, 19:45 to 20:18 ET on the test host:** the ladder of 12 stars costs +0.001 ms at 1440p on the GTX 1060 (the judge: 0.05); the 16 frame hashes equal main's; no existing row above main's. Every SP1 judge now passes; its gate has not run.
- **SP2's figures sourced before code** (`sp2-population-table.md` in track AN's notes; reading only): one luminosity function (Just et al. 2015, Table 2), colours from Pecaut and Mamajek 2013, Bessell and Brett 1988 as van Belle et al. 2021 reproduce it, and Currie et al. 2010. The spec session's calls, 19:38 ET: giants at 150 pc, supergiants at 45 pc, dust at 1.0 mag/kpc with no Local Bubble, and the unsourced class-share judge replaced by the counts brighter than 5 and than 3. A scratch count gives 9,218 stars brighter than 6.5 against the real 9,100.
- **One dev PC run died without a trace** at 17:50 ET mid-compile (no exit line, no process left); the re-run completed. Cause not found.

## Open items

- The trim's plain gate with trunk on the second test host, then its merge.
- The live star's own pixels in the system view (still about 8% over `d1ad4778`): shelved by the spec session on 12-15 after trim 2 step 1 missed.
- The F star's granules from track HS's noise texture, with shots.
- SP1's plain gate with trunk, after track U's turn on the test host; then SP2 with its judges hashed first. SP3 held: the owner's "Not now" on the ESA request.
- ST4 with track ST. HX2's bevel cut is dropped (the spec session, 16:56 ET on 12-15): the board's row follows pixels, not triangles.
- Main's colony board row, over its 0.6 ms line since CC3 merged (0.512 ms to 0.651 ms at 1440p): track CC's to fix inside CC4.
- The owner's: her rewrite of the opening's script and its four questions (`track-an-op0-storyboard.md`). Answered on 12-15: the ESA request, the aperture, the anchor, the axis, the PDFs.
