# Track AN, 2026-12-16: SP1 merged; SP2 built, shown to the owner, measured, trimmed and gated (20:18 ET on 12-15 to 11:23 ET on 12-16)

Track AN: the stars, the bodies' rotation, the living sky, the odd stars and the colony's hexes in 3D. Earlier logs: [2026-12-15](Sessions-Logs-2026-12-15-track-an), [2026-12-09](Sessions-Logs-2026-12-09-track-an), [2026-12-08](Sessions-Logs-2026-12-08-track-an).

## Decisions and requests

- **The spec session, 12-15 evening:** SP1's plain gate with trunk on the test host after track U's VU bench, main merged fresh; then the test host to track C for GC2.
- **The spec session, 00:44 ET:** SP1 is merged as `0e21d6bc`, the mirror matching with 0 differences. "Next: SP2's judges hashed first, from your sourced table and my 19:37 calls, then its code on the dev PC by the slot rule. Hosts tomorrow."
- **The spec session, 01:53 ET, on SP2's judges as hashed:** all three changes from the 12-09 plan approved: the Sun at 4.86 on Pecaut and Mamajek's scale; High drawing Standard's sky (logged as a review item against the plan); A, F, G and K judged against Bovy 2017 and O, B and M reported only.
- **The spec session, 02:05 ET:** measure the two other seats and make one owner sheet; "nothing goes on a host until she picks."
- **The spec session, 02:16 ET:** "she needs to see the exposure in the view. Draw the same sheet at white 0 and white 2 … Don't change the committed anchor."
- **The owner, 02:25 ET, through the spec session (logged `adecec44`):** "White at magnitude 2", and the seat "B: the Sun's height". The spec session: set both, commit, re-hash the judges for what they change; "start no new runs: it's past 02:30"; the two-tree comparison and the the test host sitting go after the restart.
- **The spec session, 05:13 ET:** judge 5 is reported as its tests only, the 60 s idle measure marked as not made; the console session is not used.
- **The spec session, 06:56 ET, on judge 4's miss:** "option 1, the starless second bake at Standard and High under the plain background shader. The texture memory is fine … If it still misses, report it with the figures; don't move the line."
- **AN's own:**
  - The exposure step keeps magnitude −1.5 as a figure of its own: with white at 2 nearly every sky holds a star past white, so the step cannot follow the anchor.
  - The sky's stars go in a layer of their own drawn by the background's layer, since the bodies' list is re-uploaded every frame while a rift shows.
  - The tile's stars are masked from the bake's alpha, not by a second baked texture: no memory, and every other view's background is byte for byte what it was.
  - The sky's seed is a hash of the systems' places, since `view` carries no galaxy seed and `view` may not change.
  - The timing row measures the fullest sky of a Medium world, not the first home system, whose 243 stars understated the cost.

## Done

- **SP1's gate:** `GATE EXIT 0` on `f2d409f6` (main `9e3cf1f5` merged), the test host, 00:12 to 00:42 ET, 1,570 s: 789 of 789 tests, det unchanged, trunk built. the test host handed to track C at 00:44.
- **SP2's judges:** `sp2-judge.md`, SHA-256 `2702f982…55bf93`, 00:51 ET, before any code. Two more tables read on their pages for them: Pecaut and Mamajek 2013's dwarfs to M9V, and Bovy 2017's Table 1.
- **SP2's judges, second version:** SHA-256 `c95e858e…c29e9b6`, 02:29 ET, with both of the owner's calls in its header; the first kept beside it.
- **SP2's code,** `track-an-sp2`: `17614ad7` (the sky), `e338093a` (the seat as a parameter, the shots and the spread), `8b105f9f` (the owner's calls). Dev PC, CPUs 6-11, hidden: format, datacheck, clippy on `render`, `app`, `ui` and `tools`, `render` 31 of 31, `ui` map 1 of 1, `tools psf` 4 of 4, `app` frames 12 of 12 (02:20 to 02:23 ET on the final tree). `tools shaders`: `map.wgsl` 12 entry points valid, WebGL2 too.
- **Two owner sheets** in the notes (`sp2-shots/owner`): the observer's seat (A, D, B) and the exposure's anchor (white at −1.5, 0 and 2), each tile with what stands out on screen. The figures are in `docs/23 §8`.

## Slips

- The sync script stamped modification times on the worktree's own 869 files, not the build copy's, at 01:00 and 01:16 ET. No content changed.
- The first shots had no baked background under them; re-made at 02:03.
- At 02:16 a run's watcher was stopped with its hidden build still going; two builds then shared one target folder and a link failed. That crate's incremental cache was cleared and the steps re-run one at a time. No result came from the collided run.

## Later on 12-16 (11:23 to 17:15 ET): SP2 merged, seen in the real views, and SP2b

- **The spec session, 11:24 ET:** SP2 is merged as `b3f95ea9`. Then the real-view shots for the owner, HX2 with its judges re-read, the F star's granules while HX2 waits; High stays at Standard's sky; the idle measure waits for a visible session the owner sets up.
- **Shots through the real UI** (hidden, 11:26 to 11:49 ET; main `e9daf1b1` before SP2 against `fe82e2f9` with it, each tree its own copy and target; 2,880 × 1,620, so 1.5 pixels a point): real space draws the sky; nothing fights the star, the orbits or the cards; the galaxy map, the planet screens and the UI shot are the same files before and after. The system view is far quieter than before.
- **The owner: "Make it fuller."** A sheet of the same views at white 3, white 4 and a limit of 7.5 (12:04 to 12:32 ET; one copy of main with one figure edited in the copy per variant). **The owner: "A: white at 3."**
- **SP2b** (`fa258e8a`; the judges' third version, SHA-256 `93058375…bb86218`, 14:21 ET): dev PC checks pass, 19 of 22 bench frames equal main's, the three that draw a sky differing. the test host, 16:20 to 16:44 ET: Sol's-place sky +0.085 ms at 1440p against 0.10; the list 0.964 ms; one battle row +2.1% against the morning's SP2 runs on a 2% line, inside that row's own swing across the day's runs (2.354 to 2.440 ms on trees that draw it alike). Gate: `GATE EXIT 0` on `c7b24529`, 16:44 to 17:14 ET.
- **AN's own slip:** my star count cannot tell stars from UI text in real-UI shots, so the real-view sheets carry no counts.
- **HX2:** judges hashed at 17:22 ET (`da1fa7c3…`); split into HX2a and HX2b on the spec session's word. **HX2a** (`77cb820d` on `track-an-hx2a`): the relief built in code, drawn before the prisms. Dev PC 17:28 to 18:16 ET: checks pass, the surface tests 9 of 9, every other frame and sheet equal main's; +0.006 ms over the prisms on the RTX 5070 Ti at 1440p. Its sheet went to the owner: "Good, measure and merge". the test host, 20:00 to 20:15 ET: the board 0.520 and 0.523 ms at 1440p against 0.6, the prisms alone 0.469 and 0.471 (+0.052). Gate `GATE EXIT 0` on `6b960316`, 20:15 to 20:42 ET. **HX2b**, code only (`4d790fa4` on `track-an-hx2b`): the Blender builder for the seven districts, ten features and scaffolding; not exported.
- **AN's own:** this session moved from Fable 5.2 to Opus 5.5 at 17:21 ET (the owner's switch after the usage limit).

## Open

- **The tree with the owner's calls was checked after the restart** (`53cedb38`, main `f75191a1` merged; dev PC, 04:17 to 05:11 ET): clippy and the tests pass (`render` 32 of 32, `app` frames 12 of 12); against main, each tree in its own copy and target, 17 of 18 bench frames, all nine sheets and Low's system shot are equal, and the one frame that differs is SP1's ladder, by the anchor. The six judge shots are in the notes (`sp2-shots/white2`).
- **The the test host sitting, 06:07 to 06:54 ET:** judges 3, 7 and 8 pass; **judge 4 missed**, Sol's-place sky +0.140 ms at 1440p against 0.10. From three resolutions the cost was 0.04 ms plus 0.027 ms a megapixel: the mask shader for the tile's stars, not the stars. the test host went to track C; no gate.
- **The trim** (`bed3fe79`): the background baked a second time without stars, drawn under a sky by the plain shader; `bake.wgsl` main's again. Dev PC, 06:57 to 07:49 ET: the checks pass and the hashes hold as before. **Second sitting, 10:37 to 10:52 ET: +0.035 ms, a pass**, the same at every resolution. **Gate:** `GATE EXIT 0` on `c9a2d2b5`, 10:52 to 11:22 ET.
- **Not made:** judge 5's 60 s idle measure.
- **Not measured:** SP2 on any host (judge 4's GPU rows, at the anchor chosen; judge 5's idle minute; judge 3's bytes on a second machine; judge 8 on the test host), and the hash comparison against main (Low's shots, every bench frame and sheet).
- the test host's mirror a folder on the host is left for the next sitting.
- Still waiting from before: HX2's relief shapes and HX3; the F star's granules; ST4 with track ST; the opening animation after the owner rewrites its script; SP3, held.

## Related pages

- [Status](Status)
- Sessions index
