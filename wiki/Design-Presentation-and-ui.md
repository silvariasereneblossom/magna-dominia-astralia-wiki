# Presentation and UI

**Status:** mostly built, as of 2026-12-21 (version 0.3.4). The look of the first builds (G1 to G4) has been replaced step by step since 2026-11-28 by track U and the tracks beside it. `docs/23` is the living record: its status table lists each phase, and its §8 describes what each merge built.

- **Built:** the `wgpu` renderer, the Astrolabe look, the five layers, every console in the new language, live stars and skies, 3D hyperspace and real space, battles in 3D, colonies as 3D hexes, the character creator for the persona, the tutorial, the 32-track soundtrack and the main menu's theme.
- **Not built:** rendered backdrops and illustrated events (UF4), a UI sound kit (UF5), most of learnability (UL), the scripted first hour (U3), and live portraits. The full list is under "Not yet built or still open".
- **In work, not on `main`:** nebulae (PD2), painted hulls and people's new clothes (TX1, TX3) (`DESIGN.md`).

The presentation is everything the player sees and hears: the galaxy and system maps, ships, planets and surfaces, the egui screens, sound and music. The G1–G4 look paid for quality offline or once (Blender-rendered lit sprites, GPU-generated planets baked on first view), so each frame cost a few texture fetches per pixel. Lit 3D models, bloom and live stars were added on top of it. A paused, idle game draws nothing. On 2026-11-16 the owner asked for a more immersive, release-like look in the spirit of the reference games, spending performance headroom (`07 D231`). On 2026-11-28 she moved that pass ahead of the MVP onto its own track U, with the Astrolabe look over the command deck (`07 D296`). On 2026-11-29 she set its game-feel direction, "imagery and material over ornament" (`07 D304`).

## How it works

### Renderer and backend

- **Shell.** `eframe` provides the window, input, graphics context and frame loop on native and web (`02 §11.1`).
- **Backend.** `wgpu` through `egui-wgpu`, with a WebGL2 fallback, since R1 (track U, merged 2026-11-28): HDR targets, bloom and tone mapping, PBR glTF meshes, instancing and a 3D camera. R1 matched the `glow` look within 1.3/255 mean pixel difference apart from bloom; GPU frames at 1440p on the GTX 1060 measured 0.72–2.04 ms; the shell uses a 117 MB working set and starts in 0.77–0.80 s (the line raised to ≤ 128 MB); +1,533 Rust lines, and 675 lines of WGSL against 451 of GLSL (`00-status`, 2026-11-28). Before R1 the backend was `glow` (OpenGL 3.3 / WebGL2), chosen by the M0 measurement: 76 MB resident and a 0.30 s cold start, against 165–215 MB and 0.78–1.26 s for `wgpu`, which also failed the idle test then (`03 §3`); the owner reversed that choice for the presentation pass (`07 D231` #4).
- **The `Backend` trait** in `render` began with six calls (`upload_instances`, `draw_layer`, `upload_texture`, `set_viewport`, `begin`, `end`). G1 added `bake_background` (`07 D42`) and G3 added `bake_planet` (`07 D83`), so a backend is still one file. It has grown since with R1's meshes, models and 3D camera and CC1's characters, to 14 calls (`render::backend`).
- **WebGL2 limits.** All pipelines use only vertex and instance buffers, uniforms of 16 KiB or less and textures, the intersection of OpenGL 3.3 and WebGL2 (`02 §11.2`, `10 §5`).
- **Repaint on demand.** The UI requests a frame when a new snapshot arrives, on input, and during animations; otherwise no frames are produced. A paused game with no pointer movement renders nothing (`02 §11.1`), proved by `app::frames` (`00-status`, G1), but for the turning worlds of an open system or the planet screen (PD1, the owner's exception, 2026-12-21; `docs/08`).
- **Shaders.** Under G1 the GLSL sources lived in `crates/render/src/shaders` and `tools shaders` validated them for `#version 330 core` and `300 es` (`07 D42`). Since R1 the shaders are WGSL (`crates/render/src/shaders`), and `tools shaders` validates each one, for WebGL2 as well.

### Graphics by element

| Element | As built | Source |
|---|---|---|
| Galaxy background | G1: fBm nebula and star field baked once per galaxy on the GPU into a tileable texture; parallax 0.3 px per world unit of camera travel. Since UF2b (2026-12-01) the galaxy layer also draws a painted galaxy baked once per world from the systems' own density (see "The galaxy's look" below). A system's own view shows the real stars around it instead, by their distance and brightness (SP2, 2026-12-16). The painting's own field stars are soft dots of many sizes since PD2 (2026-12-21) | `07 D42`, `D306` |
| Stars | **In a system** (and in real space): a turning sphere with its surface, limb and corona, coloured by its temperature; binaries, neutron stars, pulsars and black holes have their own looks (AN2 and AN2b, 2026-12-09). Low keeps a flat disc. **On the galaxy map:** a limb-darkened disc with a glow and corona, in its real colour (AN3). Its glow is `30 + 26 × (blue − ½ red)` pixels, held to 24–56, and home systems are larger. The living sky (AN5) adds eclipses, flares, novae and distant supernovae, except on Low and under *Reduced Motion*. The corona turns only on High | `07 D42`, `docs/23 §8` |
| Territory | The centroid dual of a Delaunay triangulation over the systems plus unowned fill points; borders drawn from an edge distance in the fragment shader; re-meshed only when a claim the player sees changes | `07 D42` |
| Hyperspace layer | One texel per cell on a `TEX` quad, re-uploaded when the month or a corridor changes: clouds violet, storms amber, corridors cyan, the deep darker; fleet routes as lines. The flight view draws hyperspace as a 3D place of its own (`docs/42`, 2026-12-22; see [Flight view](Design-Flight-view)) | `02 §11.2` |
| Ships, stations, structures | Blender Cycles renders each design from straight above into albedo and normal-with-emissive atlases; the shader lights the quad from the system's star, in the star's colour (from the upper left on the galaxy map). Two instances per ship: a `GLYPH` (the class arrowhead below 18 px on screen) and the lit `SPRITE`; LOD decided in the shader. 150 sprites in six lineages. Since then a ship is a lit 3D model on the Fleets and Designer consoles (R3a), in the flight view (HS1), in real space (RS3a) and in battles (BS1); 18 hulls, six classes in three shapes, with a part on each mount of the fitting. Since 2026-12-22 warships are models in the system view too, on Standard and High, at small heights off the plane (`docs/41 §3`), and since 2026-12-23 the 16 civil ships and the Void Leviathan are models of their own in all these places. Starbases, habitats and small stations are turning models in the system view and in real space since then too, with a bright and a dark side and lit windows (`docs/41 §9`). The galaxy map keeps the sprites, and so does the system view on Low and in the browser; a starbase in battle is still a sprite | `07 D76`, `00-status` (G2), `docs/23 §8` |
| Planets | A procedural equirectangular texture per body, baked on the GPU on first view from its seed and class, drawn as a lit rotating sphere with a Fresnel atmosphere rim. Sixteen looks (continental, ocean, tropical, arid, desert, savanna, alpine, tundra, arctic, barren, molten, toxic, frozen, gas giant, ice giant, asteroid). Since AN1 (2026-12-09) a world turns by its own day and tilt: a 24-hour day takes 24 s, others 12 to 240 s, and a locked world does not turn. Low does not turn | `07 D83`, `docs/23 §8` |
| Planet cache | 48 worlds, each two maps with their mip chains: the ground at 256×128 and the surface (slopes, clouds, settlement) at 128×64, 10 MB in all; LRU by last view; one close-up pair at 1024×512 (5.3 MB) for the planet screen or the world the system view is about, not on Low; PD3 (merged 2026-12-23): 2048×1024 for a world with heights, 28 MB with them, made in strips over seventeen paints | `07 D83`; PD1, `23 §8` |
| Sol | The 15 named major bodies use NASA, JPL and USGS public-domain maps at 512×256 WebP (0.17 MB); close up, twelve have them at 1024×512, four with real heights, and Earth its night lights; near by, Earth's ground, heights and city lights (GEBCO and NASA, 2026-12-24) and Mars' measured heights (MOLA, 2026-12-24) at 2048×1024 (3.8 MB in all). One thing on Earth is imagined, the Sahara of 2177: a painted patch (33 KB) laid over the map at every size, approved by the owner on 2026-12-25 | `07 D41`, `D83`; PD1 |
| Hex surface | One egui textured mesh: 12 terrains and 10 features rendered by Blender into one 1024×416 atlas (40 KB lossy WebP); hidden hexes as flat fog. Since HX1 (2026-12-09) the board is drawn in 3D, as lit prisms with relief (HX2a) and district and feature models (HX2b, 2026-12-17). A surface colony on Standard and High is one textured landscape since 2026-12-23, with textured cities, shadows and shade since 2026-12-24 (TX2, `docs/38`). The flat board is what Low and *Reduced Motion* draw, and the player can switch to it | `07 D84`, `docs/23 §8` |
| Magna Opera Astralia | Builders for the Matrioshka Brain, Dyson Sphere, Ringworld, Sun Dredge and Nicoll-Dyson Lance; drawn around the star, 110 units across | `07 D84` |
| Motion | Hyperspace storms blend toward next month by the month's fraction; fleets trail six days of route in hyperspace and the last quarter of an in-system leg; a jump in or out gets a 1.6 s glint | `07 D87` |
| Battles | In 3D since 2026-12-15 (BS1 to BS5, track HS): lit hull models with three levels of detail, sprites and marks when a ship is under 8 px; chase, orbit and director cameras; weapon effects from `battle_fx.json`; shield hits, break-up and wrecks; point lights by preset (8, 16 or 32). Each side has one colour, blue and red by default (VX, 2026-12-16). C1 drew instanced shapes first | `00-status` (C1, BS), `docs/23 §8` |

**Post-processing.** The G1–G4 look had none: glow was drawn into the sprites and the star shader with additive blending, with no bloom pass and no off-screen framebuffer (`07 D37`, `10 §2`). R1 added HDR targets, bloom and tone mapping (`00-status`, 2026-11-28), as `07 D231` #5 decided. Low has no bloom.

**Presets.** Low, Standard and High (`10 §2`, `00-status` G1). The animation clock advances at 30 frames a second only while the map shows and the game runs. High animates throughout (the corona); Standard animates in the system view and during a jump's glint, and its galaxy map moves only when it is redrawn anyway; Low never animates (`07 D87`). Standard and High draw the system view, the battle and the galaxy map at four samples a pixel for smooth edges, High hyperspace too (Smooth Edges in Settings, on by default; `docs/41 §5`). A Very High preset is planned and not built.

**Asset budget.** The first line, ≤ 3 MB for the download, held through G4 (2.22 MB, `07 D88`) and no longer holds. `07 D231` #8 set ≤ 25 MB for the web's first download, with larger files streamed and cached. On 2026-12-21 the folders hold: soundtrack 113 MB (streamed on the web), models 103 MB (2026-12-24: 24 of it the civil ships, 32 the starbases, habitat and small station, 10.5 the PC's cities, districts and special buildings, 4.9 the browser's; the starbases and the PC's cities aren't in the browser's build), the web's lighter hulls 22 MB, characters 50 MB since the generated portraits and the peoples' bodies (2026-12-24; the browser fetches 18 MB of them, after the front menu shows), sprites 2 MB (`03 §10`). Only the 2× sprite atlases ship, and the UI box-filters lower sizes at load (`07 D84`).

**GPU budgets** (`10 §3`, `08 §1`), measured on the host's GTX 1060 3 GB through the game's own `--gpu-bench`. The first figures are G1 to G4's, under `glow`; from R1 on they are for the whole frame with bloom, under `wgpu`. `08 §1` has every row:

| Row | Budget native / web | Measured (host GTX 1060) |
|---|---|---|
| Map frame, Huge, all layers, 1080p | ≤ 2 ms / ≤ 4 ms | 0.329 ms p50 (G1); 0.431 ms with G4's weather in the shader; 0.802 ms (R1); 0.994 ms, and 1.350 ms at 1440p, with the living sky (2026-12-15) |
| System view, 30 bodies and 40 ships, 1080p | ≤ 2 ms / ≤ 4 ms | 0.066 ms (G1); 0.147 ms with G3's lit spheres and sprites; 0.544 ms with PD1 (2026-12-21, the whole frame; main 0.533) |
| Same at 4K (2 pixels per point) | ≤ 2 ms | map 0.952 ms p50, system 0.213 ms; map 2.965 ms and system 1.977 ms on 2026-12-15. The map is over this line, which was set for a faster card |
| Battle frame, 2,000 ships with effects, 1080p | ≤ 4 ms / ≤ 8 ms | 0.071 ms p50 (C2); 0.075 ms as sprites (G2); 0.425 ms (R1). Since battles became 3D, `08 §1` has a small action only: 12 ships a side, 0.61 and 0.62 ms (2026-12-22) |
| Texture memory | ≤ 64 MB | 50.5 MB at 1080p, 62.4 MB at 4K (PD1, everything High holds at once) |
| First planet view | ≤ 5 ms per body / ≤ 15 ms | 0.34–1.40 ms over the 16 looks (G3); a close-up pair 2.6 ms (PD1); PD3's finer pair is made in strips over seventeen paints, one a frame, the longest 3.7 ms on the GTX 1060 |
| Map frame CPU, Huge | ≤ 1.5 ms / ≤ 4 ms | not restated |
| UI frame, busiest screen | ≤ 2 ms / ≤ 5 ms | not restated |

Smooth edges (2026-12-24) came after these figures. On the GTX 1060 at 1440p on Standard they add 0.4 ms on the galaxy map, 0.7 to 0.8 in the opening view of a system with 69 fleets, 1.0 to 1.2 with a world close, and 0.5 in a battle (`08 §1`, `docs/41 §5`).

The 64 MB texture line above is replaced. On 2026-12-21 the owner set budgets by preset: "Low/browser at 512 MB, Standard to 1 GB, High at 2 GB, Very High as high as it can go" (`DESIGN.md`, change log). The texture pack keeps to them since 2026-12-23, and since 2026-12-25 the civil ships and the colony ground name its files, though it can't be downloaded yet; Very High is not in the game.

Web GPU rows are not measured (`08 §1`).

### Audio

- **Engine:** `kira` 0.12 on both targets; on the web it drives Web Audio through `cpal`. Natively the soundtrack is read four seconds at a time (`ui::audio::tape`), and a new default device is followed as soon as Windows names it, within ten seconds at most. It starts on the first click or key, meeting the browser's gesture gate. Vorbis in Ogg (`07 D88`).
- **Buses:** interface, effects, ambience and music under the master, each a slider on a 40 dB taper, plus a mute. Each sound plays at most every 70 ms. A paused, idle game queues nothing; the audio thread keeps the music going (`07 D88`).
- **Cues:** clicks; settings and planet view open and close; a rejected command errs; completions chime; research, eras, colonies and events notify; stalls, lost fleets, recessions, intercepts and conquests warn; the player's fleets jumping whoosh; weapon fire, hits and explosions in battle (`07 D88`).
- **Effects:** 19 CC0 effects (Kenney packs and OpenGameArt), mono, 32 kHz, 157 KB (`07 D88`).
- **Music as built (track MU, 0.3.3):** a 32-track soundtrack, about 3 h: 20 peace tracks and 12 war tracks, 25 by Scott Buckley (CC-BY 4.0) and 7 by vitalezzz (CC0), chosen by the owner (`docs/research/2026-12-04-soundtrack.md`, `07 D238`). `assets/audio/music.json` lists each track's pool, eras or tags and credit line; `tools datacheck` checks the files, the credits and the pools. Stereo Ogg Vorbis q2, loudness-matched to -16 LUFS (`scripts/encode-soundtrack.ps1`), 117.2 MB in `assets/audio/soundtrack/`, plain git files.
  - **Pools:** an era plays the peace pool, its era's tracks drawn sooner; the player at war or a crisis in reach plays the war pool's W and C tracks; a battle on screen for 2 s plays its B tracks, and 10 s after it closes the interrupted track resumes where it was (within 5 minutes).
  - **Order:** a weighted shuffled bag per pool, each track once per bag, never the same track twice in a row. Silence between tracks, 30–120 s in peace and 5–20 s at war, with the ambience bus under it. A declared war fades the peace track out over 3 s; a peace lets the war track finish, or fades it over 8 s if more than 90 s are left.
  - **Delivery:** native streams each file from `soundtrack/` beside the executable (`scripts/stage.ps1` ships it). Since 2026-12-25 threads open the sound device, decode the effects and open each track's file, so no frame waits for the disk: a track starts when its file is open, and one that is slow leaves the game without music meanwhile (tests `a_slow_file_holds_nothing_up`, `a_failed_file_starts_nothing_twice`); the web plays each track through the browser's own `<audio>` element, fetched when it starts (W2); the initial download is unchanged and the service worker leaves the tracks alone.
  - **Main menu theme (0.3.4, owner 2026-12-21):** an orchestral version of "First Light Particles" by Yoiyami (CC0 original; the version made with Suno, under its terms). It plays its opening once, then loops from 41.7 s to 127.65 s, sample-exact natively and with a short gap in a browser. "Hymn to the Dawn" is a peace track only.
  - **The living main menu (MB1, owner 2026-12-21):** until a game has been on screen, the menu stands over a made-up spiral galaxy that turns once in 15 minutes (200 seconds until the owner's word of 2026-12-25, "a lot more slowly and subtly"), its stars pulsing and novas flaring, at 30 frames a second (`docs/23 §8`, cost in `docs/08`). It is a map of its own, so the player's fogged one is never shown through it; *Reduced motion* and Low hold a still. The whole menu fits at 1280 by 720 and at 800 by 600 points, and the pause menu has the same layout. On a first start, or the first after an update, the graphics driver builds the game's programs behind the menu; if that takes more than a second, a line at the lower left counts them: "Preparing Graphics: 12 of 68" (2026-12-24).
  - **Fallback:** where no track can play (no folder, a failed fetch), the procedural synthesis (`ui::audio::Synth`) plays the mood as before, one log line is written a session, and a track is tried again every 30 s, never a frame at a time (test `missing_soundtrack_folder`). The three era beds are gone (-759 KB).
  - **Credits:** every credit line on the credits screen and in `assets/audio/CREDITS.md`; the music player shows the track and artist, with Previous, Play or Pause, Next and the list, in the pause menu and in Settings during a game, never on the main menu (the owner, 2026-12-21); a picked track plays to its end whatever the mood.
  - **RTS and TB** alike; pause does not stop the music, and an idle paused game wakes once per track change.
- **New Game and Your Story (OR3, owner 2026-12-21, `docs/34 §7.5`):** New Game opens on Sol with Humanity (2026-12-25; *Standard* is one click away) and on its mode, *Empire* (with an origin for the civilisation) or *Persona* (with the life path in one line and its story). A persona's game shows the Your Story card on its first day, with the home's score line by line, the people the path brought and two other homes; the pause menu opens it again.
- **The ship designer's larger view (owner 2026-12-21):** a click on the ship, or its key, opens it over the whole console, to turn, zoom to 2× and move, with its livery along the foot (`docs/23 §8`).
- **The fleet order cards (owner 2026-12-21):** under a selected system or world, a card a fleet with what it does, the orders it is for, and the rest behind More. A key that can't be used says why in the sim's own words. Fleets in other systems fold behind one line (`docs/23 §8`).
- **The starbase's build list (owner 2026-12-21):** four bars in place of about 80 unexplained keys ([Starbases](Design-Starbases), `docs/23 §8`). In a window under 900 points tall the colony list folds to its head while a starbase of yours is selected; a click on the head opens or folds it at any size.
- **The starbases' pictures (owner 2026-12-22; built 2026-12-23, not in the browser):** a starbase's row in the colony list, its next size in the build list, its panel and the banner of its own window (2026-12-24) show the 3D model of that very base, at its size and with its built sections. The panel's model and the banner's turn while the game runs and hold still while it is paused (`docs/23 §8`).
- **The worlds' pictures (owner 2026-12-23: "Also planet and starbase icons need to be the actual 3D model in minature"; built 2026-12-24, not judged by her yet):** a planet, moon or belt is a small still of its own globe in a system's Bodies list, the colony list, a selected world's heading and real space's card (`docs/41 §9`).
- **Music direction (owner, 2026-11-17, 2026-12-03):** by mood, leaning orchestral, as a full Stellaris-like soundtrack with RimWorld-style war and peace selection (`07 D238`).

### The egui UI

- **Architecture.** One `UiStore` holds the latest `SimView`, selection, open screens, pending turn-based commands and per-panel caches keyed by snapshot version, so a frame with an unchanged snapshot touches no sim data. Large tables use `egui_extras::TableBuilder` with uniform-height rows, which skips rows off screen. Tooltips are one overlay fed by the query channel. Screens are tabs in a left rail; a console opens as a sheet over the galaxy's painting, blurred (`02 §11.5`). The report under the screens is one line of fixed height, and its list opens upward over them, so no event changes the map's size (2026-12-22, `docs/23 §8`).
- **Theme.** egui theme through tokens, with Chakra Petch (OFL) as the display face (G1, `00-status`). The tokens gained a spacing scale (2, 4, 8, 16), icon sizes (14, 18, 24) and two commodity tints (`07 D182`). U1 added the Astrolabe tokens and Cinzel, now used for the title, the small section marks and the layer ring's numerals; UF1 made IBM Plex Sans the interface face, with tabular digits (`docs/23 §2`, `§8`).
- **Icons.** One atlas rasterised by `resvg` at start: 14 game-icons.net glyphs (CC BY 3.0, credited) and 33 of the project's own (CC0), 47 in all (`07 D180`). Each commodity names its glyph in `commodities.json` (`icon`), so mods name one too (`07 D181`).
- **Interaction rules.** Numbers carry a tooltip with their modifier-stack breakdown. Keyboard (`01 §16`): Space pauses in real time and ends the turn in turns, 1–5 set the speed, F1–F5 (6–0 on the web) go to the five layers, and Esc steps back or up a layer. These keys are rebindable on the settings screen and saved with the settings (`07 D154`). F12 is the developer overlay.
- **Notices** (load, save, import) show as 6-second toasts wrapped to the window (`07 D106`); since VU4 (2026-12-16) each is a headline from the strings with a sentence of detail, on a raised plate with a close key, and it stands clear of the order tray in a battle. The top bar's buttons wrap to a row of their own at narrow widths (`07 D109`); since VT5 (2026-12-15) the bar holds one row down to 800 points wide, in real time and in turns. Empty states were added in M14's UI pass (`07 D153`). An action that cannot be taken is greyed out with the reason (`docs/release/0.1.0-notes.md`).
- **For players whom movement or flashes trouble:** *Reduced Motion*, and since 2026-12-24 *Soft Lightning*, which makes hyperspace's storms glow and fade instead of flash.
- **Settings** are saved per user as `key=value` lines: `settings.txt` beside the saves natively, half a second after the last change and at quit (2026-12-25); `localStorage` on the web, at once (`07 D88`).

### Screens

From `01 §16`, with the milestone that built each where the sources record it:

| Screen | Contents | Built |
|---|---|---|
| Main menu | Continue, Save, Load, New Game, Export and Import Save, Mods, the briefing and goals again, Settings, Credits, Quit, the version and What's New; centred in the window since 0.3.4. It stays up, with the game paused, until an Export has its file or a save is read; while the game waits for a file, a line says for what (2026-12-25, `docs/23 §8`) | M14 front end (`07 D97`), UF1 |
| Galaxy map | systems, the hyperspace layer, territories, fleets and routes; one switched layer, Trade (flows, hubs, piracy, blockades, shortages, goods in transit), and one star group picked out | M1, G1, M8c, ST3 |
| System view | bodies and moons in orbit rings, stations, habitats and domes, fleets, starbase; the primary screen of Era I | M1 onward |
| Planet view | the surface in hexes; tabs Overview, Build, Market, Expedition, Ground (while a battle runs there), Terraforming | M4a, M4b, M6, GC1, TF1c |
| Empire | the banner; the ledger (30-day rolling income and expense), jobs, government and civics, policies, edicts, parties, eras, megastructures, the codex | M4b, M7, U2a |
| Markets | commodities × markets matrix: stock, inbound, price, 30-day trend; flows; shortages; freight utilisation | M5 |
| Research | three rooms: Research (the tree, the Kardashev header, the slots, goals, search and filters), Institutions, Genetics | T4 (2026-11-24), VS4 |
| Institutions | the policy trees and the laurels, a room of Research; it replaced the Traditions screen (`07 D282`) | M7, then `D282` |
| Ship designer | the hull as a 3D model with a larger view, its slots, stats, auto-design, shape and paint | M8, R3a, R3b |
| Fleet manager | fleets, composition, stance, orders, upgrade, fuel, readiness, supply | M8 |
| Diplomacy | empires, opinion breakdown, treaties, claims, war status | M10 |
| Log | events waiting for an answer, the news with filters and events that open to their text, projects (anomalies, archaeology, expeditions); situations are on Leaders | M3, M11 |
| Leaders | leaders, candidates, notables, situations | M11 (`DESIGN.md`) |
| Captain (every mode) | tabs Self (skills, talents, gear, appearance), Business (purse, cargo, contracts, holdings, reputation), Service (rank, assignments, posts), People (companions, relations, family) | M12a; rank and assignments M16; the tabs, track U |
| Battle screen | play, watch, simulate, auto-resolve | C1, C2 |
| Flight view | the persona's fleet in hyperspace and in real space | F1, RS1 to RS3b (see [Flight view](Design-Flight-view)) |
| Outliner | planets with alerts, fleets, construction | M4a |
| Notifications | feed with filters; event popups with options | M3 |
| Turn report (TB) | playback scrubber, digest, pending choices | M13 |
| Settings | graphics, audio, autosave, automation defaults, keybinds | G4, M14 |
| Tutorial | a three-page briefing and first goals for every kit, and guided first steps: a card and a ring on one real control at a time (`docs/35`, `docs/23` TU1 and TU2). The persona kits' steps are played from start to end by tests. When the science ship is lost, the first colony ship turns back, is lost or has no free world to go to, or a Trader doesn't reach the other port, the guide goes back to that step and says what to do (2026-12-25). When a Trader's map shows no other port, it leads the ship from star to star until one is found (2026-12-26) | TU1, TU2 |
| Game end | scoreboard and victories | M14 |

### The immersive presentation pass (`07 D231`, partly superseded)

The owner's request (2026-11-16): something more immersive, similar to the reference games, spending performance gains on higher-quality, more release-like UX/UI with a strong sci-fi feel (`18`). Her calls (`07 D231`, `18 §0`):

| # | Call | The owner's answer |
|---|---|---|
| 1 | World view | A 3D camera with seamless zoom over the 2D sim |
| 2 | Ships | High-detail 2D sprites in battles, with 3D models on the map |
| 3 | Planets | Full 3D |
| 4 | Backend | `wgpu` (reverses M0's `glow`) |
| 5 | Post-processing | Glow (bloom) on by default (reverses `D37`'s "none") |
| 6 | GPU target | 60 fps at 1440p on the GTX 1060 3 GB |
| 7 | Characters | Animated portraits rendered from 3D, with a plugin hook for live 3D characters |
| 8 | Download | The web streams HD packs |
| 9 | Design language | Command deck |
| 10 | Skins | Frames as moddable data |
| 11 | UI technology | Keep `egui` with a skin layer |
| 12 | Layout | "Rails and outliner" for the empire (28 px status strip, 44 px icon rail with the signal rail, collapsible outliner on the right, selection dossier at bottom-left); the captain's console (ledger header, four mode tabs, dense sortable tables, an inspector, a course strip); type: Chakra Petch for display, IBM Plex Sans and Condensed for body, Plex Mono for numbers; motion: finite pulses that settle, nothing animating while paused and idle; an Okabe–Ito-based status palette with sign and icon redundancy; species skins pass a contrast check in `datacheck` |
| 13 | Timing | Finish the MVP, then the presentation pass |
| 14 | Where | Everything on the test VM (the test host, the GTX 1060 3 GB) |
| 15 | Install | Blender 5.2.3 LTS on the test VM: done 2026-11-16, library capped at 40 GB |

The "command deck" language (`18 §3.5`): dark, slightly translucent glass panels over a blurred backdrop, thin luminous edges and cut corners, two accent colours per empire, panels sliding in under 150 ms, numbers that tick when they change. Readability stays first: UI scale, text size and colour-blind palettes stay, and the 1.0 accessibility pass keeps its place. The proposal drops the 3 MB web budget for a first download of ≤ 25 MB plus streamed HD packs; native ships everything (`18 §3.4`). As built, the left rail is 128 px wide with names beside its icons, there is no signal rail, and numbers use IBM Plex Sans, whose digits line up (Plex Mono was not added). Call 2 has moved on too: battles draw 3D models, and the galaxy map keeps sprites. `docs/18`'s head says how each call came out.

`docs/18 §4` proposed seven milestones (R1–R4, U1, U2, A1) for after the MVP. On 2026-11-28 `07 D296` replaced that order and timing with track U's (below): call 13 ("finish the MVP, then the presentation pass") is reversed, and call 7 (portraits rendered offline from busts) and `docs/18`'s R4 are superseded by the live 3D character creator (CC). The other calls stand (`docs/23 §1`). Nothing in the pass changes the simulation's determinism or CPU budgets, apart from two small sim pieces named in `docs/23` (the persona's in-system position, which is built, and the AI's reason codes, which are not) (`docs/23` intro).

### Track U: the UI/UX pass (`07 D296`)

On 2026-11-28 the owner moved the UI/UX pass ahead of the MVP, building on the engine findings of `docs/22`. She gave six goals: a sleek, thematic look with an elegant flourish; "easy to learn, hard to master"; Starsector's hyperspace-to-real-space flow with fleets to interact with; seamless switching between the individual, faction, fleet, colony and empire layers; 3D that shows the player's choices; and a strong character creator (`docs/23` intro). Her four calls, each as recommended (`07 D296`, `docs/23 §0`):

| # | Call | The owner's answer |
|---|---|---|
| U-1 | Timing | A new track U starts at once in its own worktree beside tracks P, M and C (reverses `D231` #13) |
| U-2 | Real space | The flight view continues inside a system: the persona's fleet flies among 3D bodies and stations; other fleets are drawn at deterministic positions and are hailed, docked with, followed, attacked, scanned and salvaged through commands; only the persona's fleet gets an in-system position |
| U-3 | Character creator | One live, rigged 3D persona per body plan, serving the creator, live portraits, generated characters and GR3's ground heroes (supersedes `D231` #7 and `docs/18` R4) |
| U-4 | Flourish | Astrolabe over the command deck: engraved graduated rules, ring dials, one gilt accent that never carries status, Latin section marks over plain titles (plain English since VX6, 2026-12-16), Cinzel for marks only, orrery transitions with *Reduced motion* |

The spec session's designs for learnability (`docs/23 §3`), the layers (`§5`) and visible choices (`§6`) were to be built as written unless the owner overturned them (`07 D296`). The layers are built; of learnability and visible choices, only parts are (below, and `docs/23 §3` and `§6`).

**The Astrolabe look** (`docs/23 §2`). The command deck gives the base: dark translucent glass, luminous edges, cut corners. The Astrolabe adds engraved rules with graduation ticks, ring dials for the key figures in a banner (progress is shown on bars), and one warm gilt accent spent on titles, the selected item's frame, milestones, great works and the layer ring. Status stays on the Okabe–Ito palette with sign and icon redundancy. Each console has a small mark above its title, in plain English since VX6 (the owner, 2026-12-16: "don't latinize everything"): State, Trade, Science, Navy, Shipyard, Foreign Affairs, Court, Personal, Records. The title is the larger one. Latin stays in the game's title, the Great Works' scales, and the Praetorium, Tabularium and Lux Separatio. Layer switches turn concentric rings into alignment in ≤ 300 ms, then stop; *Reduced motion* replaces them with a 100 ms fade. Species skins vary the engraving, the gilt's hue and the corner cut, never positions, sizes, type, status colours or icon shapes, and `datacheck` checks each skin's contrast.

**Three depths on every surface** (`docs/23 §3.1`). This is the design; pinned tooltips, codex links, opening the detail with Alt and a remembered depth are not built:

| Depth | What it shows |
|---|---|
| Glance | one number, a status colour and icon, a ring dial (the default) |
| Detail | the modifier-stack breakdown, nested tooltips that can be pinned, codex links (on hover or with Alt) |
| Mastery | the dense table, the planner, overrides and automation rules (one click) |

**Not built** (milestone UL, `docs/23 §3.2` and `§3.3`): the "why?" answers through reason codes in the monthly AI plan and a *Why?* link, the advisor (`advisor.json`), codex pages for terms, the command palette (Ctrl+K), and the guided first hour (U3). **Built:** the tutorial (TU1, 2026-12-08), a short briefing and a list of first goals for each start, which can be skipped and shown again from the menu; in faction mode, 19 guided steps on the real controls before those goals (TU2); price and build previews before an order; and the story's codex on the Empire console.

**Hyperspace to real space** (milestone RS; built, RS1 to RS3b, 2026-12-04 to 2026-12-07; `docs/23 §4`). The flight view continues from hyperspace into the system: a skippable emergence of 1.2 s with no loading screen, then the system in 3D at a compressed scale, flown with F1's controls, and a departure back into hyperspace (the Jump key, or the system's edge). Other fleets are placed by a pure function, `view::realspace::pos`, evaluated only for fleets in the persona's system; the sim never moves them in space. The persona's fleet has a saved in-system position set by `PilotTo`. The interactions (hail, dock, follow, attack, scan, salvage, visit) are all commands, the same in RTS, TB and replays. Ambient freighters drawn from real shipments are not built, nor is RS4, a fuller news trigger for Hail. See [Flight view](Design-Flight-view).

**Layers as lenses on one world** (`docs/23 §5`). Five layers (Individual, Fleet, Colony, Faction, Empire) each choose a HUD room and a camera target on one continuous camera; the world never swaps out. A five-segment astrolabe ring sits at the top left, with keys F1–F5 natively and 6–0 on the web (rebindable); `Esc` goes up a layer. The selection carries between layers, and each layer keeps its last screen. R2 built the ring and the carried selection over the existing screens on 2026-11-29; the Faction layer still uses Leaders and Diplomacy, as no politics room is built (`docs/23 §5`).

**The character creator** (milestone CC; the humanoid is built, the rest designed; `docs/23 §7`). Built by 2026-12-24: body and face sliders with presets, twenty starting faces with bone and age under the skin, 53 face sliders and Undo, a figure that grows sharper while it holds still, skin tone and marks, fourteen hair styles made of single hairs, 22 garments in three layers that fit over each other at every body shape, cybernetics and the worn gear, name and pronouns, a share code, generated faces for the human characters the game makes up, shown as still portraits, and a persona's life path on a Past tab (`docs/34 §4`), chosen one step at a time before the game and read only in it. Still to come: the species plans, expression, voice and portraits that move. The design: One skinned base mesh per body plan, for humans and the seven core species, with face and body morphs (about 40 face sliders), skin, hair and crests, paint, cybernetics, three attire layers, M12a's gear shown live, an expression idle, barks with a pitch control, and free pronouns. No option is locked to a gender. Portraits render live from the same character and hold still while paused and idle. Companions, leaders and generated characters come from the same system. Human bases come from MakeHuman's CC0 assets, approved by the owner on 2026-11-30 (`07 D304`).

**Track U's milestone order as planned on 2026-11-28** (`docs/23 §8`, ≈ 16.5k lines plus assets): A1 with R1 → U1 → R2 → UF → UL → RS → R3 → CC → U2 → U3. UF was placed after R2 by `07 D304`. `docs/22`'s ground milestones GR0–GR3 follow R2 in the queue, with GR3 after CC so the ground heroes reuse the creator's rig (see [Ground exploration in 3D](Design-Ground-exploration)). In fact RS and CC became tracks of their own, and U2 began on 2026-12-03, after R3b; `docs/23`'s status table says what each phase has built.

| # | Milestone | Contents | Est. LOC |
|---|---|---|---|
| A1 | Asset pipeline | Blender scripts on the host, glTF export, model checks | ≈ 0.5k (scripts) |
| R1 | Renderer foundation | `wgpu` behind the `Backend` trait, WebGL2 fallback, 3D camera, glTF, PBR, instancing, HDR, bloom, tone mapping | ≈ 2.5k |
| U1 | Design system and the Astrolabe | skin layer, tokens, Cinzel marks, ring dials, engraved rules, orrery transitions, species skins | ≈ 1.7k |
| R2 | 2.5D galaxy, system and the layers | tilt and orbit camera, seamless zoom, nebula and hyperspace layers, 3D planets, the layer ring | ≈ 2.4k |
| UF | Game feel | UF1–UF5 (below) | UF1 ≈ 0.5k, UF2 ≈ 0.9k, UF3 ≈ 0.8k |
| UL | Learnability | the depths, pinnable tooltips, codex links, command palette, advisor, *Why?* links | ≈ 1.0k |
| RS | Real space | emergence and departure, in-system flight, `realspace::pos`, `PilotTo`, sightings, interactions, ambient freighters | ≈ 1.8k + 0.4k sim |
| R3 | Ship models | hardpoints from the fitting, visible mods, liveries, damage states; R3a (`07 D311`) and R3b (`07 D312`) are built, and so are the parts on a hull's mounts and break-up in battle (track HS, 2026-12-15); visible hull mods are not | ≈ 1.8k (+ assets) |
| CC | The character creator | `docs/23 §7`, the heraldry creator, generated characters | ≈ 2.2k (+ assets) |
| U2 | Screen-by-screen pass | every screen in the new language, the consoles, the signal rail, dense tables | ≈ 2.0k |
| U3 | The guided first hour | a scenario and goal ladder | ≈ 0.6k (+ content) |

### Game feel: "imagery and material over ornament" (`07 D304`)

On 2026-11-29 the owner told track U that the UI "still looks more like an executable/program than a game", and set the direction "imagery and material over ornament". Track U's diagnosis and plan are in `docs/research/2026-11-29-game-feel-ui.md`. It proposed milestone UF, which builds the kit that U2 later applies to every screen (`07 D304`):

| Part | Contents | Status as of 2026-12-21 |
|---|---|---|
| UF1 | developer readouts behind an F12 overlay; file commands behind an Esc pause menu; IBM Plex bundled; large numerals in the top bar; the rail with full names; a main menu staged over the galaxy | built, merged 2026-11-30 |
| UF2 | the project's own widgets and panel material; consoles as windows of the material | built, merged 2026-11-30 |
| UF2b | the galaxy as an artist's impression (`07 D306`) | built, merged 2026-12-01 |
| UF2c | dimmer stars and luminous dust (`07 D310`) | built, merged 2026-12-01 |
| UF3 | a hero on the consoles, the outliner as cards (`07 D309`) | built, merged 2026-12-01; since the look pass the hero column is on Markets, Diplomacy and Leaders, and other consoles have a banner or no picture |
| UF4 | Blender-rendered backdrops and illustrated event windows | not built |
| UF5 | a UI sound kit | not built; U1's detent and chime and G4's effects are what plays |

The owner's answers relayed by track U: "Yes, download Plex" (IBM Plex Sans Regular, Medium and Condensed Regular, OFL); "Yep" to more game-icons.net glyphs (CC BY 3.0, credited) fetched as UF needs them; UF4's pictures are Blender renders on the host, with commissioned art later (2026-11-30, `07 D304`).

### The galaxy's look (`07 D306`, `D310`)

**An artist's impression** (`07 D306`, 2026-11-30). The owner asked for "an artistic impression of the Milky Way (and other galaxies) in the UI", with a reference image used as a mood reference only (its source and licence are unknown, so nothing from it ships). The galaxy layer's background becomes a painted galaxy that must match where the systems actually are, so it is rendered, not a fixed picture: a warm cream-to-gold bulge and bar, blue-white arms, darker dust lanes on each arm's inner edge, pink star-forming knots and bright field stars, with each galaxy shape getting its own impression. Track U amended the method: `ui` and `render` cannot reach `sim::galaxy`, so the bake reads density from the system positions the view already has, at two scales (`07 D306`).

**As built in UF2b** (merged 2026-12-01; `docs/23 §8`). `render::galaxy::painting` bakes a 512² picture once per world from the systems' positions, never again during play. The fine scale is 1.3 × the median nearest-neighbour distance and the broad scale 3 × that. The painting lies flat on the galactic plane under the systems and lanes, tilts with the camera, dims under the trade layer, and stays out of the system view. Boxed down to 128², it also sits behind each console under a veil. Cost on the host's GTX 1060: Huge map frame 0.913 ms p50 at 1080p against 0.753 without it, 1.3 MB more texture memory. The follow-ups (merged 2026-12-01) shrank and dimmed stars where they crowd at galaxy zoom, and veil the painting toward a generic disc outside the systems the player knows, re-veiled on the CPU only when the known count changes.

**Dimmer stars, luminous dust** (`07 D310`, 2026-12-01). The owner: "the stars in the galaxy view need to be less bright and the shape of the galaxy needs to be more defined by the luminous space dust." Of three options she chose A (20:55 ET): zoomed out, the stars shrink to faint points and the painting brightens, so the bulge, arms and dust lanes carry the shape; zoomed in, the stars return to their old brightness. UF2c built it (merged 2026-12-01): once a star's neighbours sit under 40 px apart on screen, it fades toward a third of its size and 0.4 of its light, fully reached at 6 px; the painting bakes at a flat 1.6× gain with its colour cap raised from 0.65 to 1.0. Huge map frame on the GTX 1060: 0.865 / 1.302 / 2.854 ms at 1080p / 1440p / 4K, against 0.906 / 1.321 / 3.035 before (`docs/23 §8`, `00-status`). That brighter paint washed out the systems on the core; since 2026-12-22 the map's core levels off before white (`docs/23 §8`).

### UF3's layout (`07 D309`)

The owner took the recommended option on each of three layout calls on 2026-12-01 (`07 D309`):

1. A console's hero sits **top right**, the text flowing beside it. On 2026-12-03 the owner changed this for the Empire console: its planet goes inside a banner (PL1b, merged 2026-12-03). The Captain and Fleets consoles have a banner too.
2. The outliner's cards are **compact (56 px)**: a planet thumbnail, the name, a subtitle in the owner's colour, a pops badge and three icon-and-number stats.
3. The **round time control replaces** the top bar's speed buttons, which were to go in U2c. That part is not built: the round control stands at the map's lower right and the top bar keeps its own. TB shows End Turn with the turn number; RTS shows pause and speed pips.

UF3 merged on 2026-12-01 (`docs/23 §8`), and the look pass changed its heroes. Today the capital's world stands in the Empire banner, and ringed in gilt beside Markets; the Fleets banner shows the chosen fleet's lead ship (the persona's flagship for its own fleet) as the lists' still picture of its 3D model, on the banner's own sky (2026-12-24; it was a model that turned on High); Diplomacy and Leaders have an emblem plate, and the Captain their portrait, or a bust while they have no look; Research, the Designer and the Log have none. The hero column shows only where a sheet has 1,000 points of width (VT1). A hero re-uploads only when its subject changes, turns only on High while the game runs, and cost 0.046 ms at 1080p on the GTX 1060 (2026-12-01). The outliner's cards show stability, housing and Quality of Life, each with its modifier key.

### Ships as 3D models (`07 D311`, `D312`)

On 2026-12-01 the owner asked for the ship as a 3D model in the Fleets hero and the ship designer, and took option A: the first slice of R3 now, with sprites kept on the map and in battles until R3 proper. (Battles have drawn 3D models since 2026-12-15; the map still draws sprites. The models shown today are track HS's 18 hulls made with Meshy, in place of track U's own.) **R3a** (built 2026-12-02, `docs/23 §8`) has six original models, one per size class, from the `hull` generator in `assets/blender/gltf_export.py`; the generator and `assets/models/models.json` are the source and the `.glb` files are committed. The Fleets hero turned the flagship on High until 2026-12-24 and is a still picture since; the designer leads with the chosen hull at 480 × 280 points, turned by dragging. On the GTX 1060 the supercapital costs 0.049 ms in the hero and 0.066 ms in the designer at 1080p (0.073 and 0.226 ms at 4K). The web bundle grew by 1.64 MB gzip (1.15 MB brotli).

**R3b** (`07 D312`, the owner's request of 2026-12-02; built 2026-12-03, save v62): three hull shapes per class (Line, Lance and Wedge, 18 models) and paint per design (primary, secondary, pattern), edited in the designer and free, the same in RTS and TB.
- **What paint covers.** The plating takes the paint, the dark panels take it darker (one factor, `shade` in `hulls.json`), the seams stay bare metal, and the engine glow and the bridge and bay lights keep their own light. The palette is data (`paints` in `hulls.json`), and patterns come from the place on the model, so nothing is baked. The second colour, the one a pattern lays down, is drawn 2.2 times brighter than its palette value so that it stands out from the dark plating (the owner, 2026-12-21, for all ships). Pale and dark paints alike keep their hue at that strength, so it has no cap.
- **Who gets what.** Old saves load as the Line in the empire's livery. AI designs get a look from their lineage and species. The player's auto designs take the look of her newest own design of the hull, and ships already built keep theirs. Refits and templates copy the look.
- **The owner's calls on the shapes (2026-12-02).** On the model sheet she asked for work on the Lance (stacked turrets and an armoured bow); the other shapes stood. On the redrawn Lance she asked for the classes to be varied, since all six shared one outline; on the varied ones, for the hangar bay lights to be moved where the side hulls don't hide them. On the painted ships she chose a darker shade of the ship's colour for the dark panels, which had stayed bare metal.
- **Cost.** On the GTX 1060 at 1080p, over two runs in opposite orders, the painted supercapital takes 0.05 to 0.11 ms in the hero and 0.07 to 0.18 ms in the designer, the low figure for whichever shape ran first (2026-12-03, `07 D312`). A1's 400-model probe is 10.6 to 13.2% slower than before R3b, inside its limit, with no control run.
- **Size.** The web build grew by 0.94 MB gzip (0.61 MB brotli) over R3a's, main's other growth since then included.

### Track U as built, with dates

| Merge | What it built | Date |
|---|---|---|
| R1 and A1 | `wgpu` with the WebGL2 fallback, HDR, bloom, PBR glTF, instancing, 3D camera; the Blender → glTF scripts and `tools models` | 2026-11-28 |
| U1 | the Astrolabe theme layer: gilt and Cinzel marks (Latin until VX6), ring dials, engraved rules, orrery transitions with *Reduced motion*, species skins in `skins.json` with the contrast check | 2026-11-28 |
| R2 part A | the five layers as lenses: the layer ring, F1–F5, carried selection, per-layer state | 2026-11-29 |
| R2 part B, slice 1 | the 2.5D camera (tilt to 55° and yaw) and the seamless zoom from galaxy into a system | 2026-11-29 |
| R2 part B, slice 2 | the cross-fade at the seam, the parallax nebula and hyperspace layers, bodies turned in 3D | 2026-11-29 |
| UF1 | F12 developer overlay, pause menu, IBM Plex, the staged front end | 2026-11-30 |
| UF2 | the panel material, plate buttons, consoles as material windows | 2026-11-30 |
| UF2b | the painted galaxy (`07 D306`) | 2026-12-01 |
| D307 controls | job-priority pickers, the "Offices unstaffed" and "Research idle" chips, the Origin picker | 2026-12-01 |
| UF2b follow-ups | stars fade where they crowd; the painting veiled outside known space | 2026-12-01 |
| UF3 | heroes, outliner cards, the titled sheet, the round time control (`07 D309`) | 2026-12-01 |
| UF2c | dimmer stars, luminous dust (`07 D310`) | 2026-12-01 |
| R3a | ships as lit 3D models in the Fleets hero and the designer (`07 D311`) | 2026-12-02 |
| R3b | three hull shapes per class, and paint per design (`07 D312`) | 2026-12-03 |
| U2a and the UI polish | the Markets table, the Empire ledger and planet Overview as cards; the system view's world cards (PL1a) and the Empire banner (PL1b) | 2026-12-03 |
| RS1 to RS3b | real space (track RS) | 2026-12-04 to 12-07 |
| HS1 to HS3 | hyperspace in 3D (track HS) | 2026-12-04, 12-08 |
| U2b and the look pass | the remaining consoles, the type scale, names from the strings, the control skin, the screens' reworks (UG1 to VK2) | 2026-12-04 to 12-07 |
| TU1 | the tutorial (track EV) | 2026-12-08 |
| TU2 | the guided first steps (track EV): faction mode's, then the persona kits' | 2026-12-21, 2026-12-22 |
| CC1 to CC4 | the character creator (track CC) | 2026-12-08 to 12-15 |
| AN1 to AN5, HX1 | turning worlds, live and odd stars, real star colours, the living sky; the colony's hexes in 3D (track AN) | 2026-12-09 |
| VR1 to VP1 | the picture-slot cards, one kit for controls, one voice for words and figures | 2026-12-09 |
| VQ1 to VT5 | the narrow window, calendar years, the rough screens | 2026-12-14, 12-15 |
| BS1 to BS5 | battles in 3D (track HS) | 2026-12-15 |
| VU1 to VY | the battle screen, the layout pass, battle readability, plain section marks | 2026-12-16 |
| SP1, SP2 | each system's own sky of real stars (track AN) | 2026-12-16 |
| HX2a, HX2b | relief, district and feature models on the colony's board | 2026-12-16, 12-17 |
| Soundtrack | 32 tracks, menu music, the music player (track MU, 0.3.3) | 2026-12-18 |
| Main menu theme | the looped theme and the centred menu (0.3.4) | 2026-12-21 |
| The 1280 pass | no word cut or broken on a console from 800 points up, and a top bar that holds still (`docs/23`, `track-u-1280`) | 2026-12-23 |
| The Codex card | the Codex on the Empire console with headings, titles and counts; a colony's buildings three across at 1440 (`docs/23`) | merged 2026-12-24 |

Sources: `git log main` merge commits and `00-status`. Up to R3b every merge passed a plain gate on the test hosts, and all but R3b left det unchanged, being presentation only; R3b adds the designs' look to the saved and hashed state, and its goldens are re-blessed.

![The Empire console in U1's Astrolabe look](img/screens-u1-after-astrolabe-empire.png)
*U1 (2026-11-28): the Empire console with its Latin mark, engraved rules and gilt selection.*

![The front menu staged over the tilted galaxy](img/screens-uf1-front-menu.png)
*UF1 (2026-11-30): the front menu on a glass plate over the paused, tilted galaxy.*

![The Sol-start Milky Way painting, tilted](img/screens-uf2b-milky-way-medium-tilt.png)
*UF2b (2026-12-01): the Sol-start Milky Way at Medium as an artist's impression, tilted.*

![The Huge spiral galaxy after UF2c](img/screens-d310-spiral-4-huge.png)
*UF2c (2026-12-01): the Huge four-arm spiral at galaxy zoom, its shape carried by the dust (`07 D310`).*

![The Empire console with its hero](img/screens-uf3-console-empire.png)
*UF3 (2026-12-01): the Empire console with the capital's world as its hero, top right.*

![The outliner cards and the round time control](img/screens-uf3-map-outliner-dial.png)
*UF3 (2026-12-01): the outliner's 56 px cards and the round time control at the map's lower right.*

![The ship designer with a capital ship's 3D model](img/screens-r3a-designer.png)
*R3a (2026-12-02): the ship designer, led by the chosen hull as a lit 3D model.*

![The ship designer with a painted frigate Wedge and the style, pattern and colour pickers](img/screens-r3b-designer-frigate.png)
*R3b (2026-12-02): a painted frigate Wedge in the designer, with the style, pattern and colour pickers beside it.*

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| UI framework | egui, to be polished into a high-quality, easy-to-navigate interface | 2026-11-01; restated 2026-11-13 | `07 D2` |
| Art direction | Pre-rendered 3D sprites from scripted Blender, flat vector UI, procedural nebula and planet shaders, aiming at Starsector's look diversity (`D231` and `D311` since moved ships to 3D models) | 2026-11-01; restated 2026-11-13 | `07 D8` |
| Map presentation | Top-down in strategic mode, plus a Starsector-style flight view for travel | 2026-11-13 | `07 D3` |
| Backend | `glow`, by the M0 measurement; `wgpu` removed 2026-11-02. Reversed by `D231` #4; `wgpu` since R1 (2026-11-28) | 2026-11-01 | `07 D19`, `03 §3` |
| Ship lighting | Rendered once from above into atlases, lit by the shader from the system's star | 2026-11-05 | `07 D37` |
| The star's colour on ships | Ships, stations and works take their own star's light, from its side and in its colour, models and sprites alike; battles too. Hyperspace has no star and keeps its own light | 2026-12-23 (the owner) | `docs/41 §4` |
| Planets | Procedural GPU textures on first view, lit rotating spheres; Sol's bodies use fixed public-domain textures | 2026-11-11 | `07 D37`, `D41` |
| Planets close up (PD1) | Relief, a drifting cloud layer, scattering air, sea glint, town lights by population, rings (Sol's as measured, one other giant in ten), larger real maps for Sol; the worlds turn on while paused (the owner's exception) | 2026-12-21 | `23 §8` |
| Shores and background stars (PD2) | Coasts no longer follow the map's axes, on worlds with a generated sea only; the galaxy's background stars are soft and uneven, the brightest up to a black hole ring's light (the owner's pick, "B, livelier") | 2026-12-21 | `23 §8` |
| Real globes (PD3) | Every world a mesh on Standard and High, with relief at its edge, clouds as a shell and maps of 2048×1024 near by; Saturn's rings at the brightness Hubble measured; Mars, the Moon and Mercury in their published colours. Up close the light stands 56 degrees off the line of sight (the owner, 2026-12-23: "56 degrees"), so the night side shows its cities. Low and the browser keep flat discs, lit at 42 | 2026-12-23 | `23 §8` |
| The map's core | A softer glow, and a limit on the map's paint as a whole, so the systems on it show in every galaxy shape; a bar, as the Milky Way has, is painted gold as old stars; every name has a soft plate as strong as the sky behind it is bright, and none on dark sky; where two names would cross (2026-12-24), the less important waits for a closer zoom or the pointer; the main menu's galaxy keeps the full glow (the owner: "A, softer glow", then "Bring back some gold") | 2026-12-22 | `23 §8` |
| Post-processing | None for the look of G1 to G4. Reversed by `D231` #5; bloom and tone mapping since R1 | 2026-11-11 | `07 D37` |
| Art timing | A G-track of four milestones interleaved with the sim; G1 after M8 | 2026-11-08 | `07 D37` |
| GPU budgets | Four GPU rows in `08 §1`, measured on the host's GTX 1060 | 2026-11-11 | `07 D37` |
| Music (first call) | A CC0 bed where one fits, procedural synthesis where none does; a commission or licensed score is a 1.0 call | 2026-11-11 | `07 D37` |
| Planet cache size | 128 KB per layer (256×128 with mips) instead of `10 §2`'s 256 KB per body, to stay under 64 MB; since PD1 160 KB for a world's two maps, 48 of them | 2026-11-14; 2026-12-21 | `07 D83`; PD1 |
| Two atlases | Normal map carries emissive strength in blue; two atlases from three maps, two fetches per pixel | 2026-11-14 | `07 D76` |
| Asset budget room | Only the 2× atlases ship; the normal atlas at 1×; the albedo atlas as lossy WebP | 2026-11-14 | `07 D84`, `D88` |
| Immersive presentation | The fifteen calls of `18 §0`, reversing the `glow` choice and `D37`'s "none" for the coming presentation pass | 2026-11-16 | `07 D231` |
| Music by mood | Leaning orchestral; replaces the soft piano bed; procedural synthesis stays as fallback. Replaces `D37`'s per-era CC0 beds | 2026-11-17 | `07 D238` |
| Track U | The UI/UX pass moves ahead of the MVP on its own track; real-space flight; a live 3D character creator; the Astrolabe look over the command deck. Reverses `D231` #13 and supersedes #7 | 2026-11-28 | `07 D296` |
| Game feel | "Imagery and material over ornament"; milestone UF (UF1–UF5) after R2; IBM Plex; Blender pictures for UF4; MakeHuman (CC0) for the creator | 2026-11-29; answers 2026-11-30 | `07 D304` |
| The galaxy's look | An artist's impression rendered once per world from the galaxy's own density, for every shape | 2026-11-30 | `07 D306` |
| UF3 and U2's layout | Hero top right; compact 56 px outliner cards; the round time control replaces the speed buttons (in U2c, not built) | 2026-12-01 | `07 D309` |
| UI polish | System view first; the Empire console's planet inside a banner; the ledger as in the first mockup | 2026-12-03 | `07 D309`, `docs/23 §8` |
| Galaxy view brightness | Option A: faint stars at galaxy zoom, the painting brightened so the dust carries the shape; stars as before zoomed in | 2026-12-01 | `07 D310` |
| The galaxy map close in | Banks of gas with height, torn rims and gaps on Standard and High in place of the painting's blur; the golden middle browner, with folds; Low and the browser only grow fainter | 2026-12-25 | `docs/23 §UF2b` |
| Ships as 3D models | Option A: a first R3 slice (R3a), one model per size class in the Fleets hero and the designer; sprites elsewhere until R3 proper (3D since in flight, real space, battles and, for warships, the system view) | 2026-12-01 | `07 D311` |
| Hull shapes and paint | Line, Lance and Wedge per class and paint per design, as R3b right after R3a (placed by the spec session) | 2026-12-02 | `07 D312` |

## Not yet built or still open

- **Game feel:** UF4 (Blender backdrops and illustrated event windows) and UF5 (a UI sound kit).
- **Learnability (UL) and the guided first hour (U3):** see "Three depths" above. TU1 covers the first goals and TU2 the guided first steps in both modes.
- **Left from U2 and the polish:** U2c, which was to drop the top bar's speed buttons; the signal rail; a politics room for the Faction layer; PL2 as a milestone.
- **Small faults listed on 2026-12-16 and not rechecked here:** half-empty screens and stand-in art. Those at 800 points wide were rechecked and mended on 2026-12-25, and the letters on a district being built gave way to its symbol the same day.
- **Ships:** hull mods that show, escorts in their clamps, a livery for the persona's own fleet, and models on the galaxy map (`docs/23 §6`).
- **The creator:** CC5 to CC7 (idles and expression, portraits that move, and the other species' bodies), and the heraldry creator. Every character gets a generated face from the creator as the portrait (the owner, 2026-12-04 and again 2026-12-24). Human characters of twenty or more have theirs since 2026-12-24, on the desktop; the drawn bust stays for the other peoples, for companions not hired yet and in the browser.
- **Flight and hyperspace:** `docs/42`'s rules and the rest of its scene, RS4 and ambient freighters.
- **Stars and planets:** the opening film (a draft plan, 45), and Sol's real star catalogue (SP3, held). Nebulae and the backdrop (PD2) are in work.
- **Approved on 2026-12-21, not on `main`:** the full-size painted textures (the texture pack's first files are listed since 2026-12-25 and not published), TX3's remade clothes, and a Very High preset (`DESIGN.md`).
- **R2's deferred pieces:** warming a layer's assets on hover, and notices with a jump button (`docs/23 §5`).
- **Later calls** (`docs/23 §11`): interdicting ambient shipments, piloting the player's other fleets in real space, boarding, voice beyond barks, and whether *Faction* also means the persona's house.
- **Web GPU rows** are not measured (`08 §1`).
- **Species art:** the portrait of every people but the human one is a placeholder bust; the portrait ids are a hook left by M14 (`05 M14`).
- **Free-text names:** an empire's names come from each species' list. The persona's name can be typed in the creator (CC2b, 2026-12-15).
- **Accessibility pass:** 1.0, in M23 (`05`).
- **Owner review:** the `07` call sets still open for review include `D42` (G1's calls) (`DESIGN.md`).

## Discrepancies noted

- **What "0.2" means.** `18 §3.6`'s call 13 described "finish the MVP as built (an internal 0.1); then a presentation pass (0.2, the milestones below)". Release 0.2.0 was deployed on 2026-11-23 with gameplay features and none of R1–U2 (`docs/release/0.2.0-notes.md`, `00-status`). `07 D296` reversed call 13 on 2026-11-28, so the pass no longer waits for the MVP.
- **Shot folders.** The UF2b follow-ups' shots are in `docs/screens/uf2c/`, while UF2c's own shots are in `docs/screens/d310/` (`docs/23 §8`).

## Sources

- 01 Game design: UI screens
- 02 Architecture: rendering and UI
- 03 Tech stack: graphics and UI stack, assets
- 05 Milestones (G1–G4, M14)
- 08 CPU budget: budgets
- 10 Graphics scoping: approach, budgets, milestone track
- 18 Presentation and UI: the owner's calls, milestones
- 23 The UI/UX pass: §0 the owner's calls, §2 the look, §5 layers, §8 milestones and as-built notes
- Research: game feel
- 07 Decisions: `D2`, `D3`, `D8`, `D19`, `D37`, `D41`, `D42`, `D76`, `D83`, `D84`, `D87`, `D88`, `D97`, `D106`, `D153`, `D154`, `D180`–`D182`, `D231`, `D238`, `D296`, `D304`, `D306`, `D309`, `D310`
- Daily summary 2026-12-01
- Screenshots: `docs/screens/u1`, `uf1`, `uf2`, `uf2b`, `uf2c`, `uf3`, `d307`, `d310`, `sc1`
- 00 Status
- DESIGN tracker
- Release notes 0.1.0, 0.2.0

## Related pages

- [Art and graphics techniques](Engineering-Art-and-graphics-techniques)
- [Overview](Overview)
- [Architecture and performance](Design-Architecture-and-performance)
- [Modding and data](Design-Modding-and-data)
- [Roadmap and status](Design-Roadmap-and-status)
- [Flight view](Design-Flight-view)
- [Ground exploration in 3D](Design-Ground-exploration)
- [Factions and characters](Design-Factions-and-characters)
- [Combat](Design-Combat)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Time and modes](Design-Time-and-modes)
