# Track AN, 2026-12-17: HX2b exported, shown, measured, gated and merged; the F star's granules tried and shelved (20:42 ET on 12-16 to 08:10 ET on 12-17)

Track AN: the stars, the bodies' rotation, the living sky, the odd stars and the colony's hexes in 3D. Earlier logs: [2026-12-16](Sessions-Logs-2026-12-16-track-an), [2026-12-15](Sessions-Logs-2026-12-15-track-an), [2026-12-09](Sessions-Logs-2026-12-09-track-an).

## Decisions and requests

- **The spec session, 12-16 evening:** HX2b's models exported on the test host and shown to the owner in the lit board before any sitting.
- **The owner, through the spec session, on the first sheet:** "Bigger first, next build." The models were grown by 15% (height held to half a hex) and the palette made stronger; re-exported 23:47 ET.
- **The owner, through the spec session, 00:53 ET, on the second sheet:** "Good enough, measure." The spec session: the colony board's lighting becomes a later piece of its own; HX2b's sitting and gate after the morning's resume; "Tonight, if you like, start the F star's granules on the dev PC, slot 6-11, code only. Stop all dev PC runs by 03:45."
- **The spec session, 07:04 ET:** the test host for HX2b's sitting and a plain gate with trunk, main `2a199d59` merged first.
- **The spec session, 07:59 ET:** HX2b merged as `4494cd4e`; its docs on a small docs branch; the granules shelved unless a cheaper form is seen.

## What was done

- **HX2b** (`8aca5e95`, then `62a11bbe` with main): seven districts, ten features and a scaffold from `colony` in the Blender script, exported on the test host (21:51 ET, then 23:47 ET grown): 18 nodes, 32 to 300 triangles, 2,810 in all, 211 KB. Dev PC (23:05 ET to 00:35 ET): checks pass, the surface tests 10 of 10, every bench frame equal main's but the board's. **the test host, 07:05 to 07:28 ET:** the board with every shown hex wearing a model 0.524 ms at 1440p against 0.6, a pass; the relief alone 0.513 and the prisms alone 0.463 in the same runs. **Gate** `GATE EXIT 0` on `62a11bbe`, 07:28 to 07:58 ET, 813 of 813 tests.
- **The F star's granules from HS2's noise texture** (`dee59454` on `track-an-granules`, not for merge): judges hashed first (`granules-judge.md`, SHA-256 `d5e1cb4a…6fe332`, 00:55 ET). The granules sampled the noise on the star's three planes in place of the 8-point lattice, their contrast kept by a test on the texture's own figures. Dev PC, an A-B with the same bench textures on both trees (01:46 to 02:11 ET): **dearer, not cheaper**: the F star filling half the panel 0.521 ms against main's 0.228 at 1440p on the RTX 5070 Ti, and about +0.13 ms on every frame with a live star. Judge 1 (lower than main on the 1060) would miss, so no host time and no owner sheet. **Shelved.**
- **A side finding:** main's system-view bench scenes carry no noise texture, though the game's system view uploads one. It changes nothing today: main with the texture added draws all 22 bench frames equal to main's by hash, the system-view rows within 0.001 ms on the dev PC (2026-12-17 01:46 to 02:11 ET). It would matter only to a shader that samples the noise in those scenes, as the shelved granules did. (Corrected 08:10 ET: this line first said the bench's planets read a blank, which was inferred, not measured.)

## Open

- The colony board's lighting: a piece of its own, to be briefed.
- Still waiting from before: HX3; ST4 with track ST; the opening animation after the owner rewrites its script; SP3, held; judge 5's idle minute for SP2 in a visible session.

## Related pages

- [Status](Status)
- Sessions index
