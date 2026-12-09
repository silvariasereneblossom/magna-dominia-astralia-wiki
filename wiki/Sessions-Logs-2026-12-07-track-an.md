# Track AN, 2026-12-07: back after the usage stop; the stack made ready; HX1 written (16:34 to 17:54 ET)

Track AN: the stars, the bodies' rotation, the living sky, the odd stars and the colony's hexes in 3D. Earlier logs: 2026-12-05, 2026-12-04.

## Decisions and requests

- **The owner, 2026-12-05, 12:10 ET, in track U's session:** "Can the hexes be rendered in 3D as well?" Her five answers on the plan (through the spec session, 2026-12-05) were AN's picks: 3D with a Flat switch, models by the project's Blender scripts, restrained relief, a camera that turns freely, the Build tab first.
- **The spec session, 17:10 ET:** HX1 is planned before code and starts from main; ST4 waits until track ST's stack is on main. **17:12 ET:** HX1's plan is OK'd; its row and HX2's are one row under the 0.6 ms line, with a guard: HX1's prisms alone at or under 0.3 ms p50 at 1440p on the reference card, and a miss reported before HX2 starts.
- **Track HS, 17:20 ET:** the board's mesh slots are `backend::SURFACE_SLOT` = 768, 64 of them, clear of the hulls that grow from 256. No HS branch adds the two plane functions.
- **Track U, 17:20 and 17:21 ET:** the Flat / 3D switch and the call in `planet.rs` are U's from the start, written on AN's HX1 tip once U's own stack (which rewrites much of `planet.rs`) is on main. The board's signature is as U asked: `surface3d::show(ui, gpu, &mut board, content, &view.surfaces.hexes, off, n, &opts) -> surface::Response`, with `Board` a `Default` value that fills itself at its first `show`. Low and *Reduced motion* fall back to the flat board, on the switch's side.
- **AN's own, while building:**
  - A terrain's height is in its mesh (12 prisms and a grey slab for a hidden hex), so every instance keeps a uniform scale, which the 3D path requires.
  - Each prism wears its own tile cut from the atlas the flat widget ships; no new art and no new texture file.
  - Heights are capped at 0.55 of a hex size by `datacheck`: taller, a top could cover its neighbour's middle at the camera's steepest tilt and the pick would miss it.
  - The pick tries the tallest tops first, since the pointer's ray meets them first, then falls back to the hex whose foot it lands in.
  - `surface.rs` is not edited, so its 12 lines of cube rounding are redone in `surface3d.rs`, and the judge "agrees with the flat widget's pick top-down" is tested by the same centres and the same layout formula, not by calling the flat widget's private function.

## Status changes

- **AN2b's docs committed** on `track-an-2b` (`8fe6fe97`), after the tuned disc's picture from the game matched the offline copy of its arithmetic.
- **The AN stack is ready for one gate:** `track-an-2b` = AN1 to AN3, AN5 and AN2b with main `5337d25f` merged (no conflict), tip `ece63f0b`; entry 24 in the spec session's the test host queue, with `-Bench`. Smoke on the lent dev PC (hidden, CPUs 12 to 17): shaders valid, also as WebGL2; clippy with warnings as errors clean; 45 of 45 tests in `ui` and `render`; `datacheck` 0 errors. The gate has not run.
- **HX1's code committed** on `track-an-hx1` (`ca82b745`, from main `5337d25f`): `ui/src/surface3d.rs`, `assets/surface/relief.json`, `Viewport::to_px_at` and `to_world_at`, a `datacheck` row, a bench row and the board as headless pictures. 711 lines added in all, 542 of them the board's file with its tests; the plan said about 340. Smoke, hidden on CPUs 12 to 17: clippy clean; 43 of 43 tests in `ui` and `render` (five new); `datacheck` 0 errors; shaders unchanged and valid.
- **A smoke figure for the new row, on the dev PC's card, not a bench row:** "colony surface, 91 hexes in 3D" 0.033 ms at 1080p, 0.050 ms at 1440p, 0.102 ms at 4K (p50). By AN's usual factor for the reference card that is about 0.33 ms at 1440p: inside the 0.6 ms line and at the edge of the 0.3 ms guard. The spec session has been told.

## Open items

- The AN stack's gate (entry 24), then the test host to the next track in the queue.
- HX1 cannot be seen in the game until track U's call-site commit, which waits on U's stack landing; until then its pictures are headless. Its docs (`docs/23 §8` as built, `docs/08`'s new row) go in with the call site and the shots.
- The first moving captures of the living sky and the odd stars for the owner, after the gate, now that off-screen shots are on main.

## The evening: the board in the game, and the sky's repaint taken back (21:27 to 23:37 ET)

- **Track U's stack landed on main**, so the order agreed for the board's call site ran: AN merged main into HX1, track U cut `track-u-hx1-call` from it, and the Flat / 3D switch, a reset key and every mark over the board (`surface::marks`, shared by the flat board and the 3D one) are U's. The board was seen in the game for the first time in U's off-screen shots.
- **Track U asked for `Board::ring`** (the outline of a hex's top on screen, for the zone, lit, target and hover rings on a tilted board). Added, with the note that a taller hex in front can stand over part of a lower hex's ring; a hex's middle is never covered.
- **Two fixes from U's first shots:** the board now fills and centres its panel by what the tilted camera sees of its edge (it had fitted the ground plan and sat low, a quarter of the panel empty above it), and a hidden hex's slab is a lighter slate (it read as a black hole).
- **The spec session, 22:05 ET:** U's call site rides in AN's gate, stacked on `track-an-gate`, so the board lands visible. **22:36 ET:** HX1's judge is the 0.6 ms line; the 0.3 ms guard only governs whether HX2 may start, and over it the bevel cut is HX2's first commit, measured, with both figures reported. No cut before the gate.
- **The sky's repaint on Standard, taken back before the gate.** The stacked smoke ran the `app` tests for the first time and `a_running_game_animates_only_what_shows` failed: AN5's ten repaints a second on Standard against "nothing animates at Standard". AN changed the test (the spec session accepted it, 23:22 ET), then read `docs/08`'s speed-3 row (3% of a core with about two repaints a second) and the by-hand check in `app/tests/idle.rs` against it and raised both. Track U withdrew its agreement of 2026-12-05 and proposed that the sky move on only when the map is drawn anyway. **AN took that as the landing default:** the sky asks for no repaint of its own; High's thirty a second carries it smoothly; Standard steps with the snapshots; the frames test is main's again. A smooth sky on Standard is the owner's call after a measurement on a visible release run; she has been asked and has not answered.
- **AN's smokes now run the `app`, `data`, `view` and `tools` tests as well** (the spec session's word). Every count reported before this evening ("45 of 45" to "52 of 52") was `ui` and `render` only.

## Status at 23:37 ET

- **One gate tip for all of it: `84d0a368` on `track-an-gate`** = AN1 to AN3, AN5, AN2b, HX1, track U's call site (`86f3dd35`) and main `6e0360eb`. Entry 24 in the the test host queue, one `-Bench` turn. Not pushed; the gate has not run.
- Smoke on the lent dev PC (hidden, CPUs 12 to 17): shaders valid, also as WebGL2; clippy with warnings as errors clean; 120 of 120 tests in `ui`, `render`, `app`, `data`, `view` and `tools` (3 skipped, the by-hand ones that open a window); `datacheck` 0 errors.
- Smoke figures on the dev PC's card, not bench rows (p50 at 1440p): the map frame 0.200 ms, the system view 0.130, an F star filling half the panel 0.210, real space 0.124, the colony surface in 3D 0.057.
- One commit on the branch, `74e84203`, carries a wrong message (it added an assertion its message says it removed; the next commit removes it and says so).

## Open items

- The gate at entry 24; then HX1's as-built block in `docs/23 §8` and its row in `docs/08` with the reference card's figure.
- The owner's call on the sky at Standard: steps at no cost (as built), ten frames a second after a measurement, or High only.
- The first moving captures of the living sky and the odd stars for the owner, after the gate.
