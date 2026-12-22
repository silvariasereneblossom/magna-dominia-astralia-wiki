# Ground exploration in 3D

**Status:** designed, not built, as of 2026-12-21. Scoped in `docs/22` (merged 2026-11-28) and decided by the owner's calls in `07 D294` (2026-11-28). The owner placed it after release on 2026-12-04, and folded surface exploration (PX1) into it on 2026-12-17 (`DESIGN` change log). None of the ground milestones GR0–GR6 is built. Two things they build on are: R1's `wgpu` renderer (2026-11-28) and the character creator's rig (December 2026).

The planet screen's own hexes are already drawn in 3D, as a board of lit prisms with relief and district models (HX1 and HX2, December 2026). That is a different view, covered in [Colonies and surfaces](Design-Colonies-and-surfaces).

Ground exploration and interaction in 3D is the owner's planned expansion after release (DESIGN change log, 2026-11-28 and 2026-12-04). It will add a 3D view of a colony's surface on top of the existing hex sim: the terrain shaped by the hexes, settlements and features, the daily ground front animated, the persona and companions as hero units, and later surface exploration and in-person battles. The view reads the sim through `SimView` and the query channel and changes it only through commands, so it adds no sim systems and no per-tick work (`docs/22 §5`). The persona's hero brigade (GR3) is the one sim rule it brings (`07 D294` G3D-7). [Ground combat](Design-Ground-combat) describes the built hex front that the view will present.

## How it works

### The renderer: the project's own `wgpu` (G3D-1)

The owner chose option A: extend R1's own `wgpu` renderer with a ground view, with no game engine (`07 D294` G3D-1). The scope compared three options (`docs/22 §1`):

| Option | What it is | Why it was or was not taken |
|---|---|---|
| A, taken | R1's backend extended with a ground scene, drawn as a paint callback inside an `egui` panel into its own HDR target | no engine, no version lockstep, no second app loop; every pass knows the idle rule and the budget rows; about 1.5k lines more than Bevy for the same look |
| B | Bevy as the app shell, the UI under `bevy_egui` | the most ready-made passes; ≈ 4–6k lines of migration and a breaking Bevy release about every four months |
| C | Bevy offscreen on a device shared with eframe | the smallest glue and the most fragile (version lockstep, two loops on one web thread) |

Staying on `glow` was listed only for completeness: it would reach roughly a 2012-era look and contradicts `07 D231` #4 (`docs/22 §1`). The ground pieces will be modules, not crates: rendering in `render` behind a `ground` feature, the editor in `ui` behind the dev build, the schemas in `data` (`docs/22 §6`).

### What "interaction in 3D" means (G3D-2)

The owner answered "1 and 2 (for ground combat), eventually 3" (`07 D294` G3D-2):

- **A, a 3D diorama over the hex sim** (GR1–GR4): a strategic camera, today's orders given in 3D, the daily front, exploration and the persona animated.
- **B, in-person real-time battles** for ground combat (GR5), Mount & Blade style, on the `tactics` pattern: one deterministic run, play, watch or simulate, the outcome entering the sim as one command (`docs/22 §7`).
- **C, third-person free roam** on the surface, as a later goal. The scope called it "a second game" and did not recommend it; no milestone is sketched for it (`docs/22 §9`).

### The graphics target (G3D-3)

The owner chose her mid-2010s bar as the Standard preset and the 2017–2020 ceiling as a native High preset later (`07 D294` G3D-3). Neither tier needs ray tracing; the GTX 1060 3 GB has no RT support and WebGPU has none either (`docs/22 §2.1`).

| | Standard: the 2014–2016 floor | High: the 2017–2020 ceiling (adds) |
|---|---|---|
| Lighting | PBR; one sun with 3 cascades at 1536²; PCF; IBL from the sky; baked probe GI per colony | 4 cascades at 2048²; contact shadows; parallax-corrected probes; auto-exposure |
| Ambient occlusion | SSAO at half resolution | GTAO with a bent-normal term |
| Anti-aliasing | SMAA (FXAA at Low) | TAA, with a spatial upscale at Low |
| Atmosphere and fog | analytic sky and height fog | froxel volumetric fog with light shafts |
| Reflections | probes only | SSR on water and glossy surfaces |
| GPU frame at 1440p on the GTX 1060 (planned) | ≈ 9 ms | ≈ 12 ms |
| Web | the whole floor runs on WebGPU at 1080p | froxel fog and contact shadows stay native |

Source: `docs/22 §2.4`. The High items come in GR6 (≈ 0.9k lines) once the floor is verified.

**The art direction** (`docs/22 §2.2`): stylised PBR over procedural terrain, with light, fog and atmosphere doing the work. Each world's sky, fog, haze and sun colour come from its planet class and its star. The hex grid shows as a faint holographic projection on the terrain. Vegetation is sparse instanced alien flora. Brigades are kits in their lineage's armour animated by vertex-animation textures (VAT); only heroes are full skinned characters.

**Terrain** (`docs/22 §2.3`): the G3 planet noise evaluated at a higher frequency for a patch around the colony, shaped by the hex terrain (mountains lift, ocean sinks, craters stamp a bowl). At about 600 m per hex, a 91-hex surface is about 6.5 km across, in one 2048² heightfield at about 4 m per texel. The terrain is cosmetic: heights live on the GPU, never in the sim, and outcomes read only the hex's `terrain` and `feature` fields. Its ground materials are planned in `docs/38`, shared with the colony's 3D board. A later real-time battle that needs line of sight will get a CPU, `libm`-deterministic height function in `tactics`.

### The web tier (G3D-4, G3D-5, G3D-6)

- **Fallback (G3D-4 A):** the 3D ground view will need WebGPU. On WebGL2 browsers the game runs on R1's WebGL2 fallback and the planet screen keeps the existing 2D Ground and surface tabs, so no gameplay is lost; a notice in the Ground tab explains why (`07 D294`, `docs/22 §3.6`).
- **Frame policy (G3D-5 A, taken by the spec session on the recommendation):** on the web the sim keeps its 8 ms slice; the renderer drops resolution to 0.75, then caps at 30 fps while the ground view is open at speed 4 and above (`07 D294`, `docs/22 §5.2`).
- **Assets (G3D-6 A, taken by the spec session on the recommendation):** ≤ 5 MB of ground assets in the 25 MB first download (terrain materials at 512², an impostor atlas, one brigade kit per lineage, the persona's base body; terrain itself is procedural, 0 bytes) and ≤ 40 MB in a streamed Ground HD pack (`07 D294`, `docs/22 §3.5`). Natively everything ships in the install.
- **Constraints:** the web build stays single-threaded, so the renderer, the UI and the sim stepper share one thread; it stays wasm32 (Memory64 is not in Safari), with a budget of ≤ 1 GB of wasm heap with the view open; textures ship as KTX2 in BC7 for desktop and ASTC for mobile; the ground view keeps to ≤ 40 pipelines, all created behind its loading screen (`docs/22 §3.2`–`§3.4`).

### The gameplay hooks the view serves

| Hook | What the view will show | Source |
|---|---|---|
| The hex surface | terrain shaped by hex; hidden hexes under low fog that lifts when surveyed; districts as instanced building clusters by count and level; buildings as landmarks; hazards as set pieces. Hover and click a hex for today's tooltips and commands | `docs/22 §4.1`, `01 §5` |
| Ground combat as a daily front | the front as a glowing line; brigades standing on their hexes; each day's exchange animated across the day; orbital support and bombardment. In RTS a day's animation plays over its wall time and collapses to the result at high speed; in TB the turn plays back as a skippable replay | `docs/22 §4.2`, `docs/15` |
| The persona as a ground unit | the persona and companions as skinned hero characters with species and visible gear, on the hex where they fight | `docs/22 §4.3` |
| Surface exploration (with PX1) | teams or the persona moving hex to hex on timers, reveal sweeps, dig-stage dioramas, danger markers into the front | `docs/22 §4.4`, `docs/17 §3.7` |

**The persona's hero brigade (G3D-7 A).** It will be built with GR3: strength from skills, gear and boons; present on its hex; a death roll saved by a story point (M12b's deferral). Companions lead brigades as heroes (`07 D294`). This is the ground side of the owner's direction that, at equal tech, the persona is a stronger unit in ground combat than anyone else's (DESIGN change log, 2026-11-28; see [Factions and characters](Design-Factions-and-characters)).

**Characters.** `docs/22 §4.3` expected R4's offline portraits to widen to live characters. `07 D296` (U-3) then replaced R4 with a live, rigged 3D persona per body plan that also serves GR3's heroes, so GR3 reuses the rig of the character creator, which is built (CC1 to CC4; `docs/23 §7`, `§8`; see [Presentation and UI](Design-Presentation-and-ui)).

### The editor (G3D-9) and the save hash (G3D-10)

- **Editor (G3D-9 A, the hybrid):** Blender authors meshes, kit pieces, set pieces, impostors and VAT bakes, with export scripts writing glTF and a JSON sidecar of anchors; an in-game `egui` dev editor authors biome and terrain rules, scatter, kit growth, set-piece placement and sky, and previews a sandbox colony, a front by day and a site by stage. Both write `datacheck`-validated JSON that mods can patch. About 1.0k Rust plus about 0.3k Python, phased with GR1–GR4 (`07 D294`, `docs/22 §6.2`). Editor undo is the file on disk.
- **Save hash (G3D-10 A):** the ground presentation files (`ground_biomes.json`, `ground_kits.json`, `ground_sites.json` and the shared `fx.json`) stay outside the content hash that saves and multiplayer compare, so a cosmetic mod never desyncs a game (`07 D294`, `docs/22 §6.2`).

### Budgets

The governing rule: the ground view adds no sim systems and no per-tick work (`docs/22 §5`). The rows proposed for `08 §1` (`docs/22 §5.1`):

| Row | Native | Web |
|---|---|---|
| GPU frame, Standard, 1440p (91 hexes, 40 districts, 20 brigades, a front, orbital fire) | ≤ 9 ms (High ≤ 12 ms, a line only from GR6) | — |
| Same scene, Web Standard, 1080p, Chrome on WebGPU | — | ≤ 16 ms |
| Same scene at Low, 1080p, integrated graphics | ≤ 33 ms | ≤ 33 ms |
| CPU per frame (culling, instances, draw encoding) | ≤ 1.5 ms | ≤ 3 ms |
| Scene rebuild after a snapshot changes the colony's rows | ≤ 0.5 ms | ≤ 1.5 ms |
| Terrain generation on first view (GPU) | ≤ 30 ms | ≤ 80 ms |
| Probe GI bake on first view | ≤ 50 ms total | ≤ 120 ms total |
| Opening the ground view | ≤ 1 s | ≤ 3 s |
| GPU memory with the view open | the preset's texture budget plus 512 MB (`docs/39 §1`) | ≤ 768 MB |
| Resident memory added | ≤ +250 MB | wasm heap ≤ 1 GB total |
| Sim tick cost | 0 | 0 |
| Paused, no input, view open | 0 frames | 0 frames |

Scene limits that keep the Standard frame near 9 ms: ≤ 1.5 M visible triangles, ≤ 1,500 draws after instancing, ≤ 32 shadowed or clustered lights, ≤ 10 skinned characters, crowds on VAT (`docs/22 §5.1`). These rows are a plan to measure, not measurements.

### Milestones

All come after R1 (`docs/22 §7`). The timing call (G3D-8 A) placed them after R1, as the expansion following the presentation pass (`07 D294`). On 2026-12-04 the owner moved them after release.

| # | Milestone | Contents | Est. LOC |
|---|---|---|---|
| GR0 | Probe | the floor's passes on R1's backend at 1440p (DX12, Vulkan and Chrome on WebGPU), pipeline-creation time in Chrome, GPU memory; a go/no-go per pass | ≈ 0.3k |
| GR1 | Terrain and sky | GPU heightfield shaped by hex, quadtree LOD, triplanar materials, water, atmosphere, fog, cascaded shadows, SMAA, the holographic hex overlay, an orbit camera with hex picking, the planet screen's "3D" toggle, the editor's biome panel and sandbox | ≈ 2.2k |
| GR2 | Settlements and features | district and building kits, scatter and foliage, decals, set pieces, LODs and impostors, night lights, SSAO, the probe bake, HD-pack streaming | ≈ 1.6k (+ assets) |
| GR3 | Ground war and heroes | VAT brigades, the front animated, orbital effects, skinned heroes, GPU particles, the Ground tab's controls as a HUD; G3D-7's sim rule (≈ +0.3k sim) | ≈ 1.35k (+ assets) |
| GR4 | Exploration | with PX1 (≈ 2.0k sim): teams moving hex to hex, reveal sweeps, dig dioramas, danger markers | ≈ 0.95k |
| GR5 | In-person battles | a real-time ground battle on the `tactics` pattern, with a CPU height function for line of sight | ≈ 4k engine + 0.8k view |
| GR6 | The High ceiling | TAA with a spatial upscale, GTAO, froxel fog, SSR, contact shadows, auto-exposure | ≈ 0.9k |

GR0–GR4 total about 6.4k lines on top of R1's 2.5k, plus about 0.3k of Blender export scripts. Each milestone's acceptance is its budget rows on the host, the idle frame test, the asset sizes and screenshots for the owner (`docs/22 §7`). Each piece lands with the first milestone that needs it: tile streaming, a material-graph editor, a generic scene graph, ragdolls and physics are refused until a call needs them (`docs/22 §6.3`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| G3D-1 Renderer | A: extend R1's own `wgpu` renderer; no engine | 2026-11-28 | `07 D294` |
| G3D-2 Interaction | A and B, eventually C: the 3D diorama (GR1–GR4), then in-person real-time ground battles (GR5), with free roam as a later goal | 2026-11-28 | `07 D294` |
| G3D-3 Graphics | A: the mid-2010s floor as Standard (≈ 9 ms at 1440p on the GTX 1060), the 2017–2020 ceiling as native High later (GR6) | 2026-11-28 | `07 D294` |
| G3D-4 Web fallback | A: the 3D view needs WebGPU; WebGL2 browsers keep the 2D Ground and surface tabs | 2026-11-28 | `07 D294` |
| G3D-5 Web frame policy | A: the sim keeps its 8 ms slice; the renderer drops resolution, then caps at 30 fps at speed 4+ (the spec session, on the recommendation) | 2026-11-28 | `07 D294` |
| G3D-6 Ground assets | A: ≤ 5 MB in the 25 MB first download, ≤ 40 MB in a streamed Ground HD pack (the spec session, on the recommendation) | 2026-11-28 | `07 D294` |
| G3D-7 Persona brigade | A: the hero brigade built with GR3; companions lead brigades as heroes | 2026-11-28 | `07 D294` |
| G3D-8 When | A: after R1, as the expansion following the presentation pass; moved to after release | 2026-11-28, 2026-12-04 | `07 D294`, `DESIGN` change log |
| Surface exploration | Folded into the 3D ground work instead of a flat version first | 2026-12-17 | `DESIGN` change log |
| G3D-9 Editor | A: the hybrid, Blender plus an in-game `egui` dev editor, both writing validated, mod-patchable JSON | 2026-11-28 | `07 D294` |
| G3D-10 Save hash | A: ground presentation files outside the content hash | 2026-11-28 | `07 D294` |
| Ground heroes' rig | GR3's heroes reuse the character creator's rig; GR3 after CC | 2026-11-28 | `07 D296`, `docs/23 §8` |

## Not yet built or still open

- **Every ground milestone** (GR0–GR6) is unbuilt as of 2026-12-21.
- **The ground materials** are approved from a sample (the owner, 2026-12-21) and not yet built (`docs/38 §8`).
- **GR4** brings PX1, the surface exploration sim (`docs/17 §3.7`), with it (the owner, 2026-12-17).
- **Free roam** (G3D-2 C) is a later goal with no milestone or scope.
- **The budget rows** are planned, not measured; GR0 will fill them in, including whether `wgpu` exposes WebGPU's compatibility mode (`docs/22 §3.1`, `§7`).
- **A runtime animation crate** (for example `ozz-animation-rs`) is to be evaluated in GR3 (`docs/22 §6.1`).
- **Integrated-GPU hardware** for the Low row is the owner's call (`docs/22 §5.1`).
- **The asset volume** (eight species' hero bodies, three lineages of brigade kits, district kits per species set, set pieces) is the long pole (`docs/22 §8`).

## Discrepancies noted

- **Free roam.** `docs/22 §9` calls G3D-2's option C "a second game; not recommended", and `§6.1` ties tile streaming to it; the owner chose it as an eventual goal (`07 D294`). No later source sizes it.

## Sources

- 22 Ground exploration and interaction in 3D: §1 renderer options, §2 graphics target, §3 web tier, §4 hooks, §5 budgets, §7 milestones, §9 the owner's calls
- 23 The UI/UX pass (§7 the character creator, §8 track U's order)
- 07 Decisions: `D89`–`D92`, `D231`, `D294`, `D296`
- 15 Ground combat
- 38 Ground and district textures (the ground materials, and §7 what this view reuses)
- 00 Status (R1's merge, 2026-11-28)
- DESIGN tracker (change log, 2026-11-28; G3D-5 and G3D-6 as autonomous rows)

## Related pages

- [Ground combat](Design-Ground-combat)
- [Presentation and UI](Design-Presentation-and-ui)
- [Factions and characters](Design-Factions-and-characters)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Architecture and performance](Design-Architecture-and-performance)
- [Modding and data](Design-Modding-and-data)
