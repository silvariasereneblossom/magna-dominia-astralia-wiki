# Track AN, 2026-12-09: the sky stack gated and merged, its cost measured against main, and a star pass planned (19:37 ET on 12-08 to 18:23 ET on 12-09)

Track AN: the stars, the bodies' rotation, the living sky, the odd stars and the colony's hexes in 3D. Earlier logs: [2026-12-08](Sessions-Logs-2026-12-08-track-an), [2026-12-07](Sessions-Logs-2026-12-07-track-an), 2026-12-05.

## Decisions and requests

- **The owner, 00:42 ET, through the spec session:** plan a physical star-rendering pass in three parts (a point-spread texture, brightness from luminosity and distance, real catalogue stars around Sol). "Send me the plan before building anything." No downloads.
- **The owner, 00:55 ET, through the spec session:** exposure at the eye's limit, magnitude 6.5, about 9,000 stars. The game is "Sold, or may be", so the catalogue sky around Sol holds until ESA answers a written request or she takes advice. "Don't download HYG."
- **The spec session's calls on the star pass, logged for her review:** the sky's stars stay fixed under a pan, with the baked tile's own stars off in these views at Standard and High; view-only seeded heights for the game's systems; the galaxy map untouched; the seeded field judged by reproducing the real count (about 9,000 brighter than 6.5 at Sol's place, within 15%), its figures sourced and tabled before any code; the aperture is hers to pick from a sheet of three once the first images exist.
- **The owner, 17:41 ET, through the spec session:** the sky stack merges with its map row over the judge track AN had set (below). The spec session: "The +7.5% map-row miss is recorded as hers." The follow-up is to split the cost by part and trim what can be trimmed.
- **AN's own, in the merge with the star types (track ST, save 83):** `spin.json`'s `o_b` row split into `o` and `b`, an `m_flare` row added, `binary` taken out of the odd stars (no class is a pair until ST4). ST's rows in `stars.json` kept whole with AN3's real colours on `a`, `f`, `g`, `k`, `m` and `m_flare`. O stars are drawn at 40,000 K, the packing's ceiling, against ST's 41,400 K.

## Findings

- **The sky stack is not free on the reference card.** A control run of main (`d1ad4778`) in the same sitting as the branch (`8a98e1e5`), GTX 1060 3 GB, timing CLEAN, p50 at 1440p: the map frame 1.339 ms on main and 1.440 ms on the branch; bloom off 0.925 and 1.024; the system view 0.835 and 0.934. Real space, the battle and A1's probe repeat within 0 to 2%. Every row is inside `docs/08`'s lines.
- **AN5's own judge was missed, and AN's first gate report did not say so.** `docs/23 §8` set the map row within 5% of its last figure; it is 8.6% over at 1080p, 7.5% at 1440p and 6.3% at 4K. The report said every row was inside its line, which was true of the 2 ms line only. AN found the judge's line while correcting the docs and told the spec session at 16:47 ET.
- **The cost claims in `docs/23 §8` came from the dev PC's card.** "None in the pixel stage" and the live star at 0.002 ms were smoke figures on a much faster card, where 0.10 ms of the 1060's is under the noise. Corrected in `6b101c3d`.
- **The cost is not split by part.** Candidates: the shared quad shader's size (six more flat `vec4f` on every quad, `quad_fs` twice as long), AN3's lifted colours widening a map star's glow, the map star's vertex work, the live star's pixels, the planets' axes. Real space draws the same shader and the same star and did not move, which argues against the first.
- **An F star filling half the panel** is 1.829 ms at 1440p, 0.895 ms over the ordinary system view frame; the dev PC's card read that gap as 0.08 ms.
- **HX1** passes its judge (0.506 ms at 1440p against 0.6) and misses its guard (0.3), so the bevel cut is HX2's first commit.
- **The gate's bench and balance failures were main's own:** five sim rows over and one balance box (seed 1, 11.5 against 12), the same as track ST's gate showed. The branch has no difference from main in `sim`, `ai`, `view` or `data`.
- **Licences for a catalogue sky:** ESA's pages put Gaia and Hipparcos data under CC BY-NC 3.0 IGO, with commercial use by request; HYG and AT-HYG are CC BY-SA 4.0 from their author; CNS5 is CC BY 4.0; the Yale Bright Star Catalogue states none.
- **the test host's RDP sessions may have drawn in software on 12-08:** the hardware-graphics policy was unset. The spec session set it on the owner's word, from her next sign-in. `sky-measure\report2.md` keeps the caveat.

## Status changes

- **The sky stack is on main as `2bb11831`** (the spec session's merge, 2026-12-09): AN1 to AN3, the living sky, the odd stars, HX1, `--load` and `--auto-resolve`. The tree gated was `a336fd76`.
- **Gates on the test host:** run 1 (14:05 ET, `1030c78b`) stopped at `cargo fmt`, which the dev PC smoke did not run; run 2 (14:13 to about 15:07 ET, `8a98e1e5`, `-Bench`) passed every gate step, 718 of 718 tests, det at main's goldens; the `-Quick` re-gate after main's R3e and TF1c1 (17:58 to 18:18 ET, `a336fd76`) passed, 722 of 722, det at main's goldens.
- **The dev PC smoke now starts with `cargo fmt --all --check`.**
- **Until ST4:** classes other than o, b, a, f, g, k, m and m_flare draw as the flat disc; the pair of stars and the eclipses are dormant.
- **The star pass is planned, not built:** `star-pass-plan.md` in the notes. SP1 (the point-spread texture) and SP2 (brightness) go ahead after the sky stack, each with its judges fixed first; SP3 (Sol's catalogue sky) is held. A draft request to ESA is in the notes for the owner to send herself.

## Open items

- The cost split and the trims: a brief is with the spec session (`sky-cost-split-brief.md`); nothing is built.
- The F star's granules from track HS's noise texture, with shots.
- HX2, opening with the bevel cut; then HX3.
- ST4 with track ST: real colours and looks for the new classes, the pair and the eclipses tied to companions, `spin.json` against `stars.json`'s figures.
- The owner's: the ESA request; the aperture, from SP1's sheet; the system view's axis; the opening's script; whether to delete a 3.1 MB PDF a research fetch saved by accident.
- First moving captures of the living sky and the odd stars.
