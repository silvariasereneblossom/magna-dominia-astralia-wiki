# Art and graphics techniques

**Status:** current as of 2026-12-22, 18:06 ET. Each technique says whether it is in `main` (the shared version the game is built from), on a branch (built, not merged), or only planned

How the game's pictures and sound are made: what each technique is for, how it works, where its code is, what it costs, and what was tried and dropped. It is written for someone new to the project. The rules and full detail stay in the numbered documents, which each section links to. Some of those documents, or their newest versions, are so far only on a branch, and the section says so.

## Read this first

**Magna Dominia Astralia** is a space strategy game written in Rust, for desktop computers and the browser. It has its own renderer, and nearly all its art is made by scripts, so a picture can be made again when a rule changes.

| Word | Meaning here |
|---|---|
| Low, Standard, High | The three graphics presets. The browser mostly gets what Low gets |
| ms | Milliseconds of the graphics card's time for one frame. At 60 frames a second, everything in a frame has to fit in 16.6 ms |
| GTX 1060 | The 3 GB card in the test host. The game is meant to reach 60 frames a second on it at 1440p on Standard, so its figures are the ones that count |
| RTX 5070 Ti | The card in the development PC, several times faster. Good for comparing two versions, not for judging the limit |
| Triangles | The flat pieces a 3D model is built from |
| LOD0, LOD1, LOD2 | A model's levels of detail: the full one, and two lighter ones for when it is small on screen |
| Texture, map | A picture wrapped on a model. One holds colour, another fakes relief (a normal map), another says how rough or metallic it is, another what glows |
| Shader | A small program the graphics card runs for each corner or pixel |
| Baked | Worked out once and stored, so drawing it later is cheap |

Times are the middle value of many frames (p50) unless a section says otherwise. They come from different scenes and builds, so don't add them up or compare them across sections.

## At a glance

| Technique | State | Cost on the GTX 1060, 1440p |
|---|---|---|
| [The renderer](#the-renderer) | In `main` | galaxy map 1.12 ms, system view 0.82 ms (2026-11-28) |
| [Ship models from the kit](#ship-models-from-the-kit) | In `main` | a small battle, 1.04 ms |
| [Meshy bases](#meshy-bases-for-the-hulls) | In `main` | part of the battle figure |
| [Ship colours and fine plating](#ship-colours-and-fine-plating) | In `main` | not measured alone |
| [Painted hulls](#painted-hulls) | On a branch, not in the game | up to about 0.1 ms more than today's hulls |
| [Texture packing and loading](#texture-packing-and-loading) | Packing in `main`; loading on a branch; the rest planned | 0.1 to 0.34 s to load one ship, without stopping the game |
| [Ships and stations as sprites](#ships-and-stations-as-sprites) | In `main` | 0.075 ms for 2,000 ships at 1080p (older renderer) |
| [Stations and great works in 3D](#stations-and-great-works-in-3d) | Planned; some models on a branch | not measured |
| [The body](#the-body) | In `main`; a finer head on a branch | full figure, dressed: 1.14 ms |
| [Skin](#skin) | In `main`; a rebuilt one on a branch | branch: face close up 5.18 ms, target 3.0 |
| [Hair](#hair) | In `main`; rebuilt styles on a branch | figure with long hair 0.98 ms; branch 2.01 ms |
| [Clothes and how they fit](#clothes-and-how-they-fit) | In `main` | in the figure above |
| [Portrait light](#portrait-light) | On a branch | in the branch's face figure |
| [The colony board](#the-colony-board) | In `main` | 0.52 ms |
| [Ground textures](#ground-textures) | Planned; a sample approved | sample 1.85 to 2.36 ms, target 2.0 |
| [Towns, mines and farms](#towns-mines-and-farms) | On a branch | 0.61 to 0.65 ms, 1.38 at full zoom |
| [Stars](#stars) | In `main` | system view 0.91 ms; one star filling half the view 1.79 ms |
| [The night sky](#the-night-sky) | In `main` | 0.085 ms more |
| [The Milky Way on the galaxy map](#the-milky-way-on-the-galaxy-map) | In `main`; a softer, golden middle on a branch | map 1.32 ms; branch 1.56 ms |
| [Planets](#planets) | In `main`; better coasts on a branch | one world filling the view 1.50 ms |
| [Hyperspace in layers](#hyperspace-in-layers) | In `main` | 3.97 to 4.88 ms |
| [Hyperspace's clouds as a volume](#hyperspaces-clouds-as-a-volume) | On a branch | 9.10 to 10.10 ms |
| [Ships' motion in hyperspace](#ships-motion-in-hyperspace) | Gliding in `main`; the rest on a branch | not measured |
| [Pictures without a window](#pictures-without-a-window) | In `main` | none in play |
| [Timing the graphics card](#timing-the-graphics-card) | In `main` | none in play |
| [Films](#films) | From numbered pictures in `main`; straight to video on a branch | none in play |
| [The soundtrack and its loop](#the-soundtrack-and-its-loop) | In `main` | no graphics cost; processor cost not measured |

## The renderer

**In `main`.**

- **For:** drawing everything in the world. The interface's panels and text are drawn by a library, `egui`.
- **How it works:** the game talks to the card through `wgpu`, which works on Windows, Linux, macOS and in browsers. A view is drawn into an image that can hold light brighter than white. Bright parts then get a soft glow (bloom), and a last step (tone mapping) brings the result down to what a screen can show. Colours below 80% brightness are left alone, so the map's colours stay as chosen.
- **Where:** `crates/render/src/backend_wgpu.rs`, and the shaders in `crates/render/src/shaders/` (`map.wgsl` for the maps, stars and planets, `pbr.wgsl` for lit models, `post.wgsl` for glow and tone mapping).
- **Cost:** GTX 1060, 1440p, Standard, 2026-11-28: galaxy map 1.121 ms, system view 0.818 ms, without the interface.
- **Dropped:** the first renderer, on OpenGL through `glow`. It was replaced on 2026-11-28 because the glow, the lit models and the tilted camera needed more than it offered. The price was about 17 MB more memory at the main menu.
- **Limits:**
  - Older browsers allow only 15 values between two stages of a shader. `tools shaders` translates every shader for them and fails if one won't go.
  - A shader mustn't leave a pixel early before its last slope calculation (`dpdx`, `dpdy`, `textureSample`). On an AMD card this made edge pixels flicker, and the NVIDIA cards didn't show it.
  - One heavy effect in a shared shader can slow everything else that uses it. Stars, planets and sky stars have their own for that reason.
- **More:** 02 Architecture §11, 08 CPU budget §1.

## Ships

### Ship models from the kit

**In `main`.**

- **For:** ships as lit 3D models in battles, the ship designer, the fleet screens, hyperspace, and the system view on Standard and High.
- **How it works:** a script runs Blender without a window. It builds each hull, adds small parts from a kit (vents, plates, masts, windows), and writes one file with three levels of detail. There are 18 hulls: six sizes in three styles. All of the catalogue's ships share them. Each hull has marked points called sockets, and the game puts a gun, a missile bay or a cover plate on each. In a battle the game picks the level by the ship's size on screen, with a small margin so it doesn't flicker between two.
- **Where:** `assets/blender/gltf_export.py` builds them, `assets/models/models.json` lists them with their limits, and `crates/ui/src/hull3d.rs` draws them. `scripts/blender-remote.ps1` runs the export and `tools models` checks the result. Lighter copies for the browser are in `assets/hulls-web/`.
- **Size:** at full detail a fighter has about 4,300 triangles, a cruiser 24,700 and the largest hull 47,500. All 18 take 28 MB, and the browser's set 22 MB.
- **Cost:** a battle of 12 ships a side with the closest ones in view, GTX 1060, 2026-12-22: 0.61 ms at 1080p, 1.04 ms at 1440p, 2.26 ms at 4K, and 314 MB of the card's memory.
- **Dropped:** guns modelled as part of the hull. They couldn't show what the player had fitted, so sockets replaced them.
- **Limits:** only the designer shows the exact weapon fitted. Battles show a part of the right kind, and the turrets don't turn.
- **More:** 31 Ship detail. Its table of battle limits proposes full detail for at most the 16 nearest ships, and the code has no such cap.

### Meshy bases for the hulls

**In `main`.** All 18 hulls use one.

- **For:** better outlines than the script's own boxy bodies.
- **How it works:** Meshy is a service that makes 3D shapes with AI. The project made one shape per hull with it and uses the shape only. The export script throws away Meshy's textures, cleans and smooths the shape, turns it to face forward and scales it. Then it adds the game's own plating, windows, paint areas, engine flames and sockets.
- **Where:** `dress_body` in `assets/blender/gltf_export.py`. The hulls marked `"plan": "dress"` in `assets/models/models.json` use it.
- **Licence:** made on a paid plan in December 2026, as `CREDITS.md` states.
- **Cost:** when they first went in (2026-12-09) they had about twice the triangles of the hulls before them. That is why the browser has a lighter set.
- **Dropped:** Meshy's own textures. The windows were painted on and didn't glow, the owner's colours couldn't be applied, some hulls had made-up lettering, and the files were too big.
- **Limits:** the original shapes aren't in the repository, so the hulls can't be exported again from the repository alone. Their surfaces are slightly lumpy, which shows in reflections.
- **Next:** the [painted hulls](#painted-hulls) replace these bodies. The plan for the rest of the world's models needs none from Meshy (41 The world in 3D §2).

### Ship colours and fine plating

**In `main`.**

- **For:** painting any ship in its owner's two colours and pattern, and giving hulls a fine surface up close.
- **How it works:** one channel of each hull's texture marks what can be painted: plates fully, dark panels half, bare metal not at all. The shader mixes in the colours and one of the patterns as it draws, so no ship needs a texture for each colour. Fine plating comes from sheets the game makes when it starts, laid on the hull from three directions so there are no stretched areas.
- **Where:** `paint` in `crates/render/src/shaders/pbr.wgsl`, `colour` in `crates/ui/src/hull3d.rs`, and `crates/render/src/detail.rs` for the sheets.
- **Cost:** not measured alone. 31 Ship detail estimates the plating at under 0.1 ms at 1440p.
- **Fixed on 2026-12-21:** relief read left as right, so raised plates could look sunken, on ships, clothes and skin alike. A test now holds the direction.
- **Limits:** Low leaves out the sheet of large panels. Only the smooth set of sheets is used on hulls so far.

### Painted hulls

**On a branch (`track-hs-tx1`), and not in the game.** Of the 18 hulls, three are painted and approved (the first style's cruiser, destroyer and frigate), one is modelled in plain grey (the wedge cruiser), and 14 are not begun (track HS, 2026-12-22, 18:05 ET).

- **For:** sharp ships in one style, with rivets, seams, worn edges and heat stains.
- **How it works:** each hull is rebuilt by script from a shared kit of parts, keeping today's outline and proportions. The script lays its surface out flat, then paints four maps: colour, relief, surface and glow. The masters are 4096 pixels wide. Wear follows real edges, streaks run back from vents, and metal discolours toward the engines.
- **Where:** the style guide and the method are `docs/36-textures.md` on that branch. The scripts that make the ships are not in the repository yet. They are to go under `assets/blender/ships/`.
- **Cost:** two ships filling the view, GTX 1060, 1440p, 2026-12-22: about 0.1 ms more than today's at worst (destroyers, 1.14 to 1.18 ms before, 1.27 to 1.28 after). The cost is in memory: with all three, the battle takes 872 MB on Standard against 314, before packing.
- **Dropped:** laying out the old hulls' textures again to sharpen them, because every one of those hulls is being replaced.
- **Limits:** edges thinner than a pixel sparkle as a ship turns, so plate edges were widened, and a ship is checked turning as well as still. Only one painted hull can go in until the game can drop textures it no longer needs (see the next section).

### Texture packing and loading

**The packing tool is in `main`. Loading is on a branch (`track-rs-tx0-p3-main`). The rest is planned.** No texture has gone through it into the game yet.

- **For:** large, sharp textures without filling the card's memory.
- **How it works:** `tools textures` turns the painter's PNG files into a compressed form the card reads directly, at one byte a pixel instead of four. Each file holds every smaller size too, smallest first, so the game reads only as far as the size it needs. On the branch, a background thread loads the size that fits how large a ship is on screen. Until it arrives, the ship wears the small textures in its own model file.
- **Where:** `crates/tools/src/textures.rs` and `crates/render/src/texture.rs` in `main`. The loader is `crates/render/src/pack.rs` on the branch.
- **Memory limits:** Low and the browser 512 MB, Standard 1 GB, High 2 GB. A fourth preset, Very High, is planned.
- **Cost:** loading the cruiser on the GTX 1060, 2026-12-22: 0.30 to 0.34 seconds at 4096 (65 MB) and about 0.1 at 2048 (17 MB). The longest frame while it loads was 7.8 ms.
- **Dropped:** two simpler ways of copying textures to the card. Each held up frames for 30 to 52 ms.
- **Limits:** nothing is ever dropped from memory yet, so only one hull may use it. The browser can't load packed files yet.
- **More:** 39 The texture system. The branch has a newer version of it.

### Ships and stations as sprites

**In `main`.** A sprite is a flat picture that stands in for a model.

- **For:** things drawn small or in great numbers: fleets on the galaxy map, stations, civil ships, distant ships in battle, and all ships in the system view on Low and in the browser.
- **How it works:** Blender renders each design from above three ways: its colour, which way each part faces, and what glows. The game uses the last two to light the flat picture from the nearby star, so it brightens on the correct side.
- **Where:** `assets/blender/sprites.py`, `tools sprites` (`crates/tools/src/sprites.rs`), `crates/ui/src/sprites.rs` and `assets/sprites/`.
- **Cost:** 2,000 ships at 1080p on the GTX 1060: 0.075 ms, measured on the renderer before this one.
- **Limits:** a sprite can't tilt with the camera or show its side. The owner's rule is that everything in the world becomes a real 3D object, and warships in the system view were the first step (41 The world in 3D).

### Stations and great works in 3D

**Planned. Some models are on a branch, and nothing is in the game.** Starbases, stations and habitats are sprites today, and most of the 70 great works are only a ring marker.

- **How it will work:** one kit of parts, shared with the painted hulls, and five families for the great works. A work is its family's body plus the part that says what it is. A starbase will turn slowly, and its icon will be a picture of that very base.
- **Where it stands:** a habitat, a small station and five asteroids are modelled on `track-gx-space` (`assets/blender/space/`). The starbase has been drawn by the game's renderer from a test file, in all eight sizes. The first great works round a star are being modelled.
- **Cost:** not measured.
- **More:** 41 The world in 3D.

## People

The character creator draws one human figure, live. All of its art comes from two scripts and MakeHuman's free base.

### The body

**In `main`.** A finer head is on a branch (`track-cc-head`), and 25 more face sliders are a trial on `track-cc-faces`.

- **For:** one body that every look is made from.
- **How it works:** a script takes the base mesh, skeleton and shape changes that MakeHuman released into the public domain (CC0). It simplifies the mesh and stores 71 shape changes, each a list of how far every point moves. The creator's 37 sliders blend them. The blending happens on the processor, and only when something changes.
- **Where:** `assets/blender/character_export.py`, `crates/render/src/character.rs`, `crates/ui/src/creator.rs`, `assets/characters/`.
- **Cost:** drawing the dressed figure, GTX 1060, 1440p, 2026-12-21: 1.135 ms, with a limit of 2.0. Moving a slider with full dress: 0.53 ms of processor time on the development PC, with a limit of 6.
- **On the branch:** the head has far more triangles (34,000), with sculpted eyelids and lips and new eyes. It changes the face of every saved character once, which the owner accepted.
- **Limits:** there is one human body and no other species yet. The figure stands still. Movement is planned.
- **Not to be used:** CharMorph, a similar Blender tool, is for reading about only. Its licences would carry over to the game's models, so none of its code, meshes or data may come in.
- **More:** 23 UX pass §7.

### Skin

**A simple skin is in `main`. A rebuilt one is on `track-cc-head`.**

- **For:** believable skin in every tone.
- **How it works in `main`:** the texture is nearly white. The game multiplies it by a colour worked out from two sliders, how much melanin and how much flush. Blue light is darkened first and red last, as in real skin. Pores come from generated noise, with no photographs.
- **On the branch:** a separate script makes sharper maps with pores, lip creases and redness where skin is thin. Red light reaches a little further into shadow, there are two layers of shine, and deep skin gets a broader, warmer highlight. The tones were checked against a published archive of measured skin colours, and nothing from the archive is shipped.
- **Where:** `skin_lit` in `crates/render/src/shaders/pbr.wgsl`, `skin` in `data/content/bodyplans.json`, and on the branch `assets/blender/skin_maps.py`.
- **Cost of the branch's head, skin, hair and light together:** GTX 1060, 1440p, 2026-12-22, with other programs running on the host. All three targets are missed today.

  | View | Standard | Target |
  |---|---|---|
  | Face close up | 5.18 ms (3.61 to 6.69 over four runs) | 3.0 |
  | Whole figure, dressed | 2.69 ms | 2.0 |
  | Figure with hair | 2.01 ms | 1.06 |

- **Dropped:** a low roughness that left a grey sheen on deep skin. On the branch, relief, shine and blotches were cut to two thirds after the owner found them too strong.

### Hair

**Ten styles are in `main`. The same ten, rebuilt, are on `track-cc-head`.**

- **For:** hair that follows any head shape and any colour.
- **How it works in `main`:** flat ribbons with strands painted on them ("cards") lie over thin shells shaped like the scalp. Every point of the hair is tied to the three nearest points of the head, so it moves with the sliders. Pixels at the edge are kept or dropped in a fine pattern, which looks soft without real transparency.
- **On the branch:** thinner cards are grouped into locks that grow from the crown. The bob, the waves and the long style are dropped into place by a simulation. Hair is drawn in two passes, a solid middle and then a soft edge.
- **Where:** `strand`, `shell` and `STYLES` in `assets/blender/character_export.py`, and `pbr_fs_hair` in `pbr.wgsl`.
- **Cost:** the figure with long hair, GTX 1060, 1440p: 0.982 ms in `main` (2026-12-21) and 2.01 ms on the branch.
- **Dropped:** a grey sheen that washed out dark hair, a brim on the afro, fringes cut dead straight, and the first rebuilt sample, which the owner found "too glossy, blocky and untextured".
- **Limits:** in `main` some styles leave part of the scalp bare above the ear. The branch fixes that. Its hair file is 11 MB against 1, with a lighter one for Low and the browser.

### Clothes and how they fit

**In `main`.**

- **For:** 22 garments that fit any body and can be worn over each other.
- **How it works:** fitted clothes are cut from the body's own surface and pushed outward a few millimetres. Skirts and capes are tubes hung from the body's outline. Each point of a garment follows three points of the body. When an outfit changes, the game finds where each layer would poke through the one above it and lets the outer one out, starting from the skin. Skin that is fully covered isn't drawn. Cloth comes from six generated weaves, repeated across the garment.
- **Where:** `garments` and `cut_body` in `character_export.py`; `meets` and `dress` in `crates/render/src/character.rs`; the test `cc4b_no_garment_shows_through_another` in `crates/ui/src/creator.rs`.
- **Result:** the deepest place where one garment shows through another went from 36 mm to 8.6 mm, and the test fails at 10.
- **Cost:** no more to draw than before. Changing an outfit takes 84 ms once for three layers on the development PC, a short hitch.
- **Dropped:** a freckle pattern that also landed on clothes.
- **Limits:** cloth doesn't move or fold. A few pairs still show, such as a belt buckle through a long coat, because the test checks clothes and not hard gear.

### Portrait light

**On a branch (`track-cc-light`, also in `track-cc-head`).**

- **For:** lighting a person like a portrait. `main` uses one sun and an even light from the sky and ground.
- **How it works:** a warm main light, a weak cool one opposite and a rim from behind, all turning with the camera. The main light casts a shadow. Deeper skin gets a brighter light, and highlights flatten out gently instead of turning pure white.
- **Where:** `Camera::figure` in `crates/render/src/backend.rs` and `shadow_map` in `backend_wgpu.rs`, on the branch.
- **Cost:** GTX 1060, 1440p, 2026-12-22, busy host: 1.194 ms for the dressed figure against 0.835 for `main` in the same sitting. A close face took 1.667 ms.
- **Dropped:** a shadow read 16 times for each pixel, which missed every time limit. Skin now reads it six times.
- **Limits:** Low and the browser get the light without the shadow.

## Cities and ground

### The colony board

**In `main`.**

- **For:** a colony's surface, up to 91 hexes, as a board that tilts and turns. A flat version stays for Low, Reduced Motion and anyone who prefers it.
- **How it works:** each hex is a low block whose height depends on its terrain, with that terrain's picture on top. Mountains, hills, trees and craters are simple shapes made in code, placed by the hex's number so neighbours differ and a hex always looks the same. Districts and features are small models. Copies of one shape are drawn together, which is cheap, and a board nobody touches is not redrawn.
- **Where:** `crates/ui/src/surface3d.rs` (3D), `crates/ui/src/surface.rs` (flat), `assets/surface/`, `assets/models/colony.glb`.
- **Cost:** GTX 1060, 91 hexes, 2026-12-17: 0.524 ms at 1440p, 0.308 at 1080p and 1.128 at 4K. The limit is 0.6 ms at 1440p.
- **Dropped:** simpler hex edges to save time. The cost follows the number of pixels, not of triangles, so it saved nothing.
- **Limits:** no shadows and no night. The terrain pictures are only 160 pixels wide, so they blur up close.
- **More:** 23 UX pass §8, entries VL1 and HX1.

### Ground textures

**Planned. The owner approved a sample on 2026-12-22, and the game still uses the old pictures.**

- **For:** ground that looks like one landscape and holds up close.
- **How it will work:** about twelve sets of ground (rock, sand, snow and so on) shared by every world and tinted for each kind of planet. They blend where two terrains meet. Water, lava and hex lines are drawn by the shader. The sample was made in Python and Blender: worn-down heights, with free photo scans (Poly Haven, CC0) used for fine grain only and the game's own colours laid under them.
- **Where:** `assets/blender/tx2/` and `docs/38-ground-textures.md`, on `track-gx-cities`.
- **Cost:** the sample's lighter version of 19 hexes, in the game's renderer on the GTX 1060 at 1440p, 2026-12-21: 1.85 ms at the opening view and 2.26 to 2.36 close up. The target is 2.0. Drawing the sun's shadow adds 0.27 to 0.57 ms, depending on its sharpness.
- **Dropped:** photo scans at their true size (a flat haze from the game's camera), real height surveys (soft, with streaks on steep ground), scanned trees (a brown mass), loose stones (they looked like litter), and hiding repeats by mixing three copies of a texture while drawing (1.6 to 2.1 ms).
- **Limits:** it waits for a feature of the texture system that isn't built, several same-sized textures in one stack.

### Towns, mines and farms

**On a branch (`track-gx-cities`).** The owner approved the pictures on 2026-12-22, for looks only.

- **For:** settlements that grow with their people and look more modern as the empire advances.
- **How it works:** a script lays out one hex of buildings from a list of rules and random numbers. The game holds 54 finished models: cities in five sizes and three ages, mines and farms in three sizes and two ages, each in two layouts. The world's id and the hex's place choose the layout and one of six turns, so neighbours differ. The age is one saved byte for each colony and never goes back.
- **Where:** `towns.py` and `settle.py` in `assets/blender/tx2/`, `assets/models/settle.bin` (1.4 MB) and `crates/ui/src/settle.rs`, on the branch.
- **Cost:** 37 hexes, nine of them city, on today's ground, GTX 1060, 1440p, 2026-12-22, one run: 0.61 to 0.65 ms by age, and 1.38 at full zoom.
- **Dropped:** building cities in the game from 110 separate parts (whole models are simpler), rings of every age in one city (the ages looked alike), and orange windows (now a warmer gold).
- **Limits:** only worlds with open air. There is no lighter set for the browser, and no night on the board in play. Whether streets join across hexes is not confirmed: each hex is laid out alone.
- **Planned:** a building on the board for each of the 47 building kinds. So far that is a mock-up on `track-gx-buildings`. The game will pick where each one stands (the owner, 2026-12-22).

## Space

### Stars

**In `main`.**

- **For:** showing each star as what its class is: colour, boiling surface, spots, flares, and the dimmer edge real stars have.
- **How it works:** a star is a flat square, and the shader works out a turning ball on it. There is no model and no texture. The star's class and number set its heat, spin, tilt and spots. Pulsars, neutron stars, black holes and double stars have drawings of their own. Sizes and speeds are exaggerated, since a true surface would look perfectly still.
- **Where:** `sun_vs` and `sun_fs` in `crates/render/src/shaders/map.wgsl`, `crates/ui/src/planets.rs`, `assets/planets/spin.json`.
- **Cost:** GTX 1060, 1440p, 2026-12-15: the system view 0.909 ms. A star filling half the view 1.792 ms.
- **Dropped:** working out each star's values at its corners (it missed its goal and changed some pictures), and reading the surface from a stored texture (slower, 0.521 ms against 0.228 on the RTX 5070 Ti).
- **Limits:** the newer kinds, such as white dwarfs, brown dwarfs and giants, are still plain discs. So are all stars on Low.
- **More:** 29 Star types, 30 The galactic centre.

![Twelve live stars drawn by the game, from large blue ones to small yellow ones](img/screens-an2-stars.png)

*Two examples each of six kinds of star, hottest on the left (AN2, December 2026).*

### The night sky

**In `main`.**

- **For:** a sky behind each system that fits where the system is.
- **How it works:** when a system opens, the game makes a list of stars. Their brightness follows published counts of the stars near the Sun, and the game's own systems are added at their true distance. Each star is dimmed by distance and dust, and only those a person could see are kept. Bright stars get the rings and spikes a telescope would show. `tools psf` works that glare out once from the physics of light passing an opening, and stores it as a small texture.
- **Where:** `crates/render/src/sky.rs`, `crates/tools/src/psf.rs`, `assets/sky/` with its sources in `CREDITS.md`.
- **Cost:** GTX 1060, 1440p, 2026-12-16: 0.085 ms more a frame. Making the longest list takes about 1 ms of processor time, once per system opened.
- **Dropped:** two dimmer settings. One nearly lost the sky, the other looked too sparse. Hiding the old background stars in the shader cost 0.14 ms, so a second background without stars is baked instead.
- **Limits:** none of this on Low. Sol's sky isn't the real one: a catalogue of real stars is on hold.

### The Milky Way on the galaxy map

**In `main`.** A softer, golden middle is on a branch (`track-an-glow`), and the owner has approved it.

- **For:** the glowing galaxy under the map's systems.
- **How it works:** the game paints one picture, 512 pixels square, when a galaxy is made. It blurs the positions of the systems into a warm disc, a gold centre and blue arms, then adds pink clouds, dark dust lanes and grain. The picture always fits the galaxy, because it is made from it. The menus use the same picture, smaller.
- **Where:** `painting` in `crates/render/src/galaxy.rs`.
- **Cost:** GTX 1060, 1440p: the map took 1.322 ms with it and 1.184 without. The branch's map takes 1.56 ms against 1.36, all of it from its new background stars.
- **On the branch:** the centre stops short of white, so systems in it stay visible. On the test galaxy 22 of 68 were washed out before and none are now. The bar of old stars across the centre is gold, and names there have a dark edge.
- **Dropped:** dimming the whole centre evenly, which still hid systems, and a dark edge on every name, which cost too much processor time.
- **Limits:** on the branch, 11 to 20% of the lettering over the centre is still under the contrast goal. It hasn't been looked at in a browser.

### Planets

**In `main`.** Better coastlines and livelier background stars are on a branch (`track-an-pd2`, also in `track-an-glow`).

- **For:** worlds that look real up close.
- **How it works:** a shader makes two maps for each world, one of colour and one of slopes, clouds and settlements. Sol's worlds start from NASA and USGS pictures, with real heights for Mercury, Earth, the Moon and Mars. While drawing, the game adds an atmosphere that reddens at sunset, glinting seas, clouds with shadows, city lights that grow with population, and rings.
- **Where:** `crates/render/src/shaders/planet.wgsl`, `globe_fs` in `map.wgsl`, `crates/ui/src/planets.rs`, `assets/planets/` with `CREDITS.md`.
- **Cost:** GTX 1060, 1440p, 2026-12-21: the system view 0.923 ms, against 0.907 before. One world filling the view 1.500 ms. Making a close-up's maps 2.61 ms, once.
- **Dropped:** drawing planets in the shader the galaxy map uses, which slowed the map by 14%.
- **Limits:** the maps of Saturn, Uranus and Neptune are made from measured colours, and some of their streaks are invented. By measurement the branch's coastlines are no less straight; the owner chose them by eye.

![Saturn, its shadow across its rings](img/screens-pd1-saturn.png)

*Saturn close up (PD1, 2026-12-21).*

## Hyperspace

Hyperspace is the place ships cross between systems, with a view of its own: a stormy sea with stars as openings and beacon roads as calm lanes. The design is in 42 Hyperspace.

### Hyperspace in layers

**In `main`** since 2026-12-22.

- **For:** clouds with depth, cheaply.
- **How it works:** the processor draws a square plan of what is near the camera: storms, roads, streams, openings. The shader then stacks flat sheets of cloud at different depths and shapes them by the plan. As the camera moves, the sheets slide past each other, and the eye reads that as depth. High uses six sheets, Standard five, and Low and the browser three, with more for storms.
- **Where:** `crates/render/src/shaders/hyper.wgsl`, `crates/render/src/backend_wgpu/hyper.rs`, `crates/ui/src/hyperspace.rs`.
- **Cost:** GTX 1060, 1440p, 2026-12-22, without ships or panels:

  | Preset | Ordinary scene | Crowded scene |
  |---|---|---|
  | Low | 3.26 to 3.57 ms | 3.75 ms |
  | Standard | 3.97 ms | 4.88 ms |
  | High | 4.41 ms | 5.35 ms |

- **Dropped:** violet everywhere (the owner asked for more colours) and green roads (now ice blue).
- **Limits:** Low missed its goal of 1.5 ms. The sheets are flat, so clouds have no real sides and ships don't disturb them.

### Hyperspace's clouds as a volume

**On a branch (`track-an-volume`), still changing on 2026-12-22.** The owner has approved its look (17:59 ET that day). Before it goes in, its movement should vary more, some openings need mending, and the whole frame has to hold 60 a second on the GTX 1060.

- **For:** clouds with real thickness, which flow, catch light, burn inside storms and part round ships.
- **How it works:** for each pixel, the shader walks along the line of sight in steps and adds up the cloud it passes through. This is called ray marching. The steps are shortest just inside a cloud's face, where detail shows. At some steps it also looks toward a light, so clouds shade themselves. An earlier pass moves the clouds along a swirling flow. To save time, only one pixel in four is walked in each frame, and the rest are carried over from the frames before and moved with the camera.
- **Where:** `warp_fs` (the flow), `march_fs` (the walk) and `keep_fs` (the carrying over) in `hyper.wgsl` on the branch.
- **Cost:** 1440p, Standard, without ships or panels, 2026-12-22:

  | Card | Ordinary scene | Crowded scene |
  |---|---|---|
  | GTX 1060, first version | 15.53 ms | 16.79 ms |
  | GTX 1060, one pixel in four | 9.10 ms | 10.10 ms |
  | GTX 1060, the same without the walk | 2.79 ms | 3.30 ms |
  | RTX 5070 Ti, one pixel in four | 0.87 ms | 1.10 ms |

- **Dropped:** walking every pixel in every frame, which took a whole frame's time by itself on the GTX 1060.
- **Limits:** it costs more than twice what the layers do on the GTX 1060. Carried pixels differ slightly from freshly walked ones, by 1 to 2 steps of 255 on average. No record shows it drawn in a browser yet. Lightning is held to about one stroke a second, for flash safety. Reduced Motion stops it and slows the flow to a quarter.

### Ships' motion in hyperspace

**A plain glide is in `main`. The rest is on a branch (`track-hs-motion`).**

- **For:** ships that feel heavy. The owner found the glide "very static, like a bit too on rails, and somewhat floaty".
- **How it works in `main`:** a fleet slides from the place the simulation had it yesterday to today's.
- **On the branch:** the fleet follows a smooth curve. Its bow leads into a turn, the hull rolls and settles, and engine flames grow with thrust. Large ships do it slowly. Up to eight escorts follow, each a moment late. The camera falls a little behind and leans, and never shakes. It is drawing only: the simulation doesn't know of it, and a flagship is never drawn more than 1.2 units from its true place, one and a half of its own lengths.
- **Where:** `crates/ui/src/motion.rs` on the branch, and its version of 42 Hyperspace, section 3.4.
- **Cost:** not measured.
- **Limits:** at the fastest game speeds ships don't roll, because a turn is over at once. Reduced Motion turns off roll, bob and the camera's movement.
- **Also on branches:** days that pass at a seventh of the usual speed while the view is open (`track-hs-pace`).

## Checking the work

### Pictures without a window

**In `main`.**

- **For:** seeing what the game draws without playing it, and showing the owner.
- **How it works:** there are two kinds.
  - **Screens:** the real game runs a prepared world, steps through one screen and saves pictures, with its window off the desktop. Use this when the interface matters. Options such as `--shots <folder>`, `--battle-shots`, `--planet-shots` and `--menu-shots` each cover one part of the game.
  - **The renderer alone:** no window at all. `--model-shot <model> <picture>` draws one model, `--sky-shots` skies, `--hyper-shots <folder>` hyperspace, and `--gpu-bench-shots <folder>` a picture of every timed scene.
- **Where:** `crates/app/src/shots.rs` lists every set in its opening comment. The options are read in `crates/app/src/lib.rs`.
- **Limits:** desktop only. A still can't show shimmer or bad motion, so moving things need a film or a run of pictures.
- **On branches:** `--town-shots` for settlements (`track-gx-cities`).

### Timing the graphics card

**In `main`.**

- **For:** knowing what a technique costs before it is merged.
- **How it works:** `--gpu-bench` draws fixed scenes at 1080p, 1440p and 4K without a window. It draws ten frames to warm up, then asks the card itself how long each frame took. The figures that count come from the GTX 1060 in the test host, and are written into 08 CPU budget §1 with their date.
- **Where:** `crates/render/src/bench.rs`, `crates/app/src/gpu_bench.rs`.
- **Limits:**
  - Most scenes leave out the interface. Whole frames with it are timed on `track-hs-whole` (`--gpu-bench-whole`).
  - Small 3D scenes depend on their place in the run: the same hull read about twice as slow last as first. Don't compare two shapes that way.
  - Each result is marked CLEAN or DIRTY, by how busy the host was. Treat a DIRTY one as rough.
  - Four character scenes turned out to draw a test dummy instead of a person (found on 2026-12-22). Look at a scene's picture before you trust its time.
  - No automatic check fails when a graphics time gets worse.
- **More:** [Testing and benchmarking](Engineering-Testing-and-benchmarking).

### Films

**In `main`, a film is made by hand from numbered pictures. On `track-an-volume`, the game writes video files itself.**

- **For:** judging movement: clouds, storms, turning ships, the main menu.
- **How it works in `main`:** `--menu-shots` with `--length N` saves N pictures of the main menu at 30 a second on a clock of its own, so a slow computer still gives an even film. `ffmpeg`, a free video tool, joins them.
- **On the branch:** with `--hyper-shots <folder>` and the setting `MDA_FILM=<seconds>`, the game draws hyperspace at 1080p, 30 frames a second, and passes each frame straight to `ffmpeg`. It makes five films: the opening view, a storm, close to a fleet, passing over an opening, and a storm's edge. A second script puts two versions side by side for the owner, and it isn't in the repository.
- **Where:** `crates/app/src/shots.rs` in `main`, and `film` in `crates/render/src/bench.rs` and `hyperspace` in `gpu_bench.rs` on the branch.
- **Cost:** not measured, and none in play.
- **Limits:** `ffmpeg` has to be installed. The branch's films show the renderer's picture without names or panels. The films of ships' motion were made with a temporary change to `gpu_bench.rs` that is in no branch. It drew the game with its interface at 60 frames a second and passed the frames to `ffmpeg` too (track HS, 2026-12-22).
- **Planned:** an opening movie, drawn live by the game instead of stored as a video.

## The soundtrack and its loop

**In `main`.**

- **For:** music that fits peace and war, and a main menu theme that plays without end.
- **How it works:** 32 tracks are in two groups, 20 for peace and 12 for war. Each group is shuffled and played through before any track repeats, with a silence of up to two minutes between peaceful ones. War fades peace out over three seconds. A battle interrupts, and afterwards the earlier track can pick up where it stopped. The menu theme has a marked loop point at 41.7 seconds. Its last two seconds were blended with the two seconds before that point, so the end runs back into it without a seam. If a music file won't play, the game makes a quiet tone of its own.
- **Preparing a track:** `scripts/encode-soundtrack.ps1` checks that the source is the expected file, sets every track to the same loudness (−16 LUFS), and saves it as stereo Ogg Vorbis at about 96 kbps.
- **Where:** `crates/ui/src/audio.rs`, `assets/audio/music.json`, `assets/audio/soundtrack/`, `assets/audio/CREDITS.md`.
- **Licences:** 25 tracks by Scott Buckley (CC BY 4.0, credit needed) and 7 by vitalezzz (CC0). The theme is "First Light Particles" by Yoiyami (CC0), in an orchestral version made with Suno. The sound effects are CC0.
- **Cost:** 114 MB on disk. The desktop game reads a track from disk as it plays. No processor figure was found.
- **Dropped:** three short loops, one for each era, and a soft piano bed, replaced by the soundtrack on 2026-12-18. The Opus format, which the sound library can't read. Putting the whole soundtrack into the browser's first download, which was too large, so a browser fetches each track when it is due.
- **Limits:** in a browser the theme has a short gap where it loops. The theme's cut was made by hand, and no script for it is in the repository.
- **More:** [Presentation and UI](Design-Presentation-and-ui).

## Keeping this page true

A branch that changes a technique updates its section here, in the same branch: the state, the cost with its card and date, and anything dropped with the reason. A branch that merges changes its label to "In `main`", here and in the table at the top. A new technique gets a section and a row.

## Discrepancies noted

- **Hyperspace's scene.** 42 Hyperspace says at the top that the scene is merged, and in the table of its section 9 that it is "in the game, not merged". It is in `main`.
- **Garment pairs.** 23 UX pass §7 says 160 pairs of garments were checked for clipping. The commit that did it says 614. Both give 28 body shapes and the same depths.
- **Stored planets.** One older entry in 08 CPU budget counts 64 planet maps kept on the card. The code keeps 48, plus one close-up.

## Related pages

- [Performance: goals, decisions and caveats](Engineering-Performance)
- [Testing and benchmarking](Engineering-Testing-and-benchmarking)
- [Architecture and performance](Design-Architecture-and-performance)
- [Presentation and UI](Design-Presentation-and-ui)
- [Ground exploration](Design-Ground-exploration)
- [Visuals](Visuals)
- [Home](Home)
