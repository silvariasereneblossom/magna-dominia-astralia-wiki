# Art and graphics techniques

**Status:** current as of 2026-12-24, 21:39 ET for hyperspace's clouds, fleets that pass each other and the special buildings, 17:55 ET that day for the colony board, towns and districts, engine plumes, planets and portraits, 14:12 ET that day for smooth edges and ships' motion, 07:01 ET that day for people, 06:22 ET for starbases, and 2026-12-22, 18:06 ET for the rest. Each technique says whether it is in `main` (the shared version the game is built from), on a branch (built, not merged), or only planned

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
| [Smooth edges](#smooth-edges) | In `main`; in hyperspace on High alone | 0.4 to 1.2 ms more, by view |
| [Ship models from the kit](#ship-models-from-the-kit) | In `main` | a small battle, 1.04 ms |
| [Meshy bases](#meshy-bases-for-the-hulls) | In `main` | part of the battle figure |
| [Ship colours and fine plating](#ship-colours-and-fine-plating) | In `main` | not measured alone |
| [Painted hulls](#painted-hulls) | On a branch, not in the game | up to about 0.1 ms more than today's hulls |
| [Engine plumes](#engine-plumes) | In `main` | 0.41 ms at the worst, limit 0.5 |
| [Texture packing and loading](#texture-packing-and-loading) | Packing and loading in `main`; the rest planned | 0.1 to 0.34 s to load one ship, without stopping the game |
| [Ships and stations as sprites](#ships-and-stations-as-sprites) | In `main` | 0.075 ms for 2,000 ships at 1080p (older renderer) |
| [Stations and great works in 3D](#stations-and-great-works-in-3d) | Bases, habitats and small stations in `main`; great works planned | about 1 ms more with a base close, 0.1 to 0.25 elsewhere |
| [The body](#the-body) | In `main` | full figure, dressed: 2.69 ms, target 2.0 |
| [Heads mixed from shapes](#heads-mixed-from-shapes) | In `main` | 0.10 to 0.12 ms with the finer skin, face close |
| [Skin](#skin) | In `main` | face close up 5.18 ms, target 3.0 |
| [Hair](#hair) | In `main` | figure with the face close 3.72 to 6.58 ms in the styles timed, limit 8 |
| [Clothes and how they fit](#clothes-and-how-they-fit) | In `main` | in the figure above |
| [Portrait light](#portrait-light) | In `main` | in the face figure |
| [Portraits of made-up people](#portraits-of-made-up-people) | In `main` | drawn once each; its frame times on the GTX 1060 are being taken again |
| [The colony board](#the-colony-board) | In `main` | the whole planet screen 2.18 to 3.59 ms, before the cities' textures |
| [Ground textures](#ground-textures) | In `main` | board alone 2.7 to 6.5 ms, target 2.0 |
| [Towns, mines and farms](#towns-mines-and-farms) | In `main` | not measured since they got textures |
| [Stars](#stars) | In `main` | system view 0.91 ms; one star filling half the view 1.79 ms |
| [The night sky](#the-night-sky) | In `main` | 0.085 ms more |
| [The Milky Way on the galaxy map](#the-milky-way-on-the-galaxy-map) | In `main` | map 1.56 ms |
| [Planets](#planets) | In `main` | one world filling the view 1.50 ms |
| [Hyperspace in layers](#hyperspace-in-layers) | In `main`, for Low and the browser | 3.97 to 4.88 ms |
| [Hyperspace's clouds as a volume](#hyperspaces-clouds-as-a-volume) | In `main`, for Standard and High | 13.9 ms the whole frame in a storm on Standard |
| [Ships' motion in hyperspace](#ships-motion-in-hyperspace) | In `main` | 0.06 to 0.21 ms more a frame |
| [Pictures without a window](#pictures-without-a-window) | In `main` | none in play |
| [Timing the graphics card](#timing-the-graphics-card) | In `main` | none in play |
| [Films](#films) | In `main` | none in play |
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
  - A shader's label must be a plain file name, such as `painted.wgsl`. DirectX's newer compiler (DXC) takes the label for a file's name: "hyper: painted" failed all 192 times, and the same text under a plain name never did (2026-12-23). The older compiler (FXC), which players without a graphics kit get, took both. A test checks the name of every shader. **Not explained** (2026-12-23): one test run that opened the graphics card in four threads at once hung, and never again since; and the first failing run used DirectX, though the tests get Vulkan on that PC. The drawing tests now print the system they use.
  - A shader mustn't leave a pixel early before its last slope calculation (`dpdx`, `dpdy`, `textureSample`). On an AMD card this made edge pixels flicker, and the NVIDIA cards didn't show it.
  - One heavy effect in a shared shader can slow everything else that uses it. Stars, planets and sky stars have their own for that reason.
  - Everything drawn has to be copied to the card first. `wgpu` has a fault that makes those copies very slow on some cards with Vulkan (https://github.com/gfx-rs/wgpu/issues/10484), so the game carries its own changed copy of the library that picks the memory, `vendor/gpu-allocator`. It goes when `wgpu` has the fix (03 Tech stack).
- **More:** 02 Architecture §11, 08 CPU budget §1.

### Smooth edges

**In `main`** since 2026-12-24, in the system view, in battles and on the galaxy map.

- **For:** clean outlines, and masts, rings and rails that hold together from afar instead of breaking up into dots.
- **How it works:** the card takes four samples in every pixel and makes them one, so an edge gets steps between its colour and what is behind it. Where only some of the four are very bright, as at a lamp's edge, each is held to 1.5 times white; otherwise a lamp's edge would stay hard. The glow is worked out before that limit, so it keeps its strength. Nothing is carried from one frame to the next, so a paused view stands still.
- **Where:** `crates/render/src/backend_wgpu/edges.rs` and `crates/render/src/shaders/edges.wgsl`. The switch is Smooth Edges in Settings, on by default.
- **Cost:** GTX 1060, 1440p, Standard, 2026-12-24, the time 95 of 100 frames stay under, on a host with other programs running: 0.4 ms more on the galaxy map, 0.5 in a battle, 0.7 to 0.8 in the opening view of a system with 69 fleets, and 1.0 to 1.2 with a world close. The limit is 2.0. The map, the battle, the system view and the character creator share one set of samples since 2026-12-24: 128 to 164 MB of graphics memory at 1440p.
- **Dropped:** holding back the light of each triangle by itself. A nozzle made of many small triangles lost light all over, and its glow got weaker.
- **Limits:**
  - Low and the browser don't have it, and Standard doesn't in hyperspace: the whole frame there took 16.3 ms on the GTX 1060, over the limit of 16.0 (2026-12-26).
  - On a large starbase seen from afar, 16.7 pixels a frame still jump, against a limit of 3 (19.2 without smooth edges). What is left lies along the turning rings, on the lit side.
- **More:** 41 The world in 3D §5.

## Ships

### Ship models from the kit

**In `main`.**

- **For:** ships as lit 3D models in battles, the ship designer, the fleet screens, hyperspace, and the system view on Standard and High.
- **How it works:** a script runs Blender without a window. It builds each hull, adds small parts from a kit (vents, plates, masts, windows), and writes one file with three levels of detail. There are 18 hulls: six sizes in three styles. All of the catalogue's ships share them. Each hull has marked points called sockets, and the game puts a gun, a missile bay or a cover plate on each. In a battle the game picks the level by the ship's size on screen, with a small margin so it doesn't flicker between two. In a system and in battle, ships are lit from their own star's side and in its colour, equally strongly by every star (2026-12-23, 41 The world in 3D §4); hyperspace has no star and keeps a fixed light.
- **Where:** `assets/blender/gltf_export.py` builds them, `assets/models/models.json` lists them with their limits, and `crates/ui/src/hull3d.rs` draws them. `scripts/blender-remote.ps1` runs the export and `tools models` checks the result. Lighter copies for the browser are in `assets/hulls-web/`.
- **Size:** at full detail a fighter has about 4,300 triangles, a cruiser 24,700 and the largest hull 47,500. All 18 take 28 MB, and the browser's set 22 MB.
- **Cost:** a battle of 12 ships a side with the closest ones in view, GTX 1060, 2026-12-22: 0.61 ms at 1080p, 1.04 ms at 1440p, 2.26 ms at 4K, and 314 MB of the card's memory.
- **Dropped:** guns modelled as part of the hull. They couldn't show what the player had fitted, so sockets replaced them.
- **Limits:** only the designer shows the exact weapon fitted. Battles show a part of the right kind, and the turrets don't turn.
- **More:** 31 Ship detail. Its table of battle limits proposes full detail for at most the 16 nearest ships, and the code has no such cap.

### Meshy bases for the hulls

**In `main`.** All 18 hulls use one.

- **For:** better outlines than the script's own boxy bodies.
- **How it works:** Meshy is a service that makes 3D shapes with AI. The project made one shape per hull with it and uses the shape only. The shapes are in `assets/blender/ships/bases/`. The export script throws away Meshy's textures, cleans and smooths the shape, turns it to face forward and scales it. Then it adds the game's own plating, windows, paint areas, engine flames and sockets.
- **Where:** `dress_body` in `assets/blender/gltf_export.py`. The hulls marked `"plan": "dress"` in `assets/models/models.json` use it.
- **Licence:** made on a paid plan in December 2026, as `CREDITS.md` states.
- **Cost:** when they first went in (2026-12-09) they had about twice the triangles of the hulls before them. That is why the browser has a lighter set.
- **Dropped:** Meshy's own textures. The windows were painted on and didn't glow, the owner's colours couldn't be applied, some hulls had made-up lettering, and the files were too big.
- **Limits:** the hulls' surfaces are slightly lumpy, which shows in reflections.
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

### Engine plumes

**In the game since 2026-12-24 (joint-11); the longer flames in hyperspace with joint-12. The owner approved both looks on 2026-12-24.**

- **For:** engines that glow like hot gas. Before, each flame was a solid cone, which looked like a flat white wedge.
- **How it works:** the painted cone at each nozzle becomes a shell with eight sides. For each pixel on the shell the graphics card adds up the light of the gas behind it, in eight steps along the line of sight, closer together near the plume's middle. In hyperspace the same shell is stretched up to the ship's own length, narrows to a point it shares with the nozzles beside it, hides what is behind it, and is drawn once more over the clouds in front of the ship, only as strongly as brings it back to two fifths.
- **Where:** `crates/render/src/shaders/plume.wgsl` and `crates/render/src/backend_wgpu/plume.rs`; the rules are in 41 The world in 3D, section 3.
- **Cost:** on the GTX 1060 at 1440p, 0.41 ms with one battleship's engines seen from right beside them, 0.1 to 0.2 ms with 30 ships at full power, and nothing measurable in the game's ordinary views (2026-12-24; the limit is 0.5 ms). In hyperspace the flames add at most 0.09 ms to a frame at a ship's usual speed and 0.23 ms at their longest, also in a storm (2026-12-25). The softer flames that follow a ship's speed take at most 0.10 ms more than the ones before them, with five large fleets on a bright road (2026-12-25).
- **Limits:** Low draws no plumes. In orbit the engines are almost out. From very far away in hyperspace only the light at a ship's stern shows. A real plume in a vacuum is wider and nearly invisible, so size and brightness are scaled for the eye.

### Texture packing and loading

**The packing tool is in `main`, and so is loading since 2026-12-23. The rest is planned.** No texture has gone through it into the game yet.

- **For:** large, sharp textures without filling the card's memory.
- **How it works:** `tools textures` turns the painter's PNG files into a compressed form the card reads directly, at one byte a pixel instead of four. Each file holds every smaller size too, smallest first, so the game reads only as far as the size it needs. A background thread loads the size that fits how large a ship is on screen. Until it arrives, the ship wears the small textures in its own model file.
- **Where:** `crates/tools/src/textures.rs` and `crates/render/src/texture.rs`. The loader is `crates/render/src/pack.rs`, with the textures' own graphics memory in `own.rs`.
- **Memory limits:** Low and the browser 512 MB, Standard 1 GB, High 2 GB. A fourth preset, Very High, is planned.
- **Cost:** loading the cruiser on the GTX 1060, 2026-12-22: 0.30 to 0.34 seconds at 4096 (65 MB) and about 0.1 at 2048 (17 MB). The longest frame while it loads was 7.8 ms in that run, and at most 15.4 ms in a later one the same day (typically 9.4 at 4096).
- **Dropped:** two simpler ways of copying textures to the card. Each held up frames for 30 to 52 ms.
- **Limits:** nothing is ever dropped from memory yet, so only one hull may use it. The browser can't load packed files yet.
- **More:** 39 The texture system. The branch has a newer version of it.

### Ships and stations as sprites

**In `main`.** A sprite is a flat picture that stands in for a model.

- **For:** things drawn small or in great numbers: fleets on the galaxy map, great works, starbases in battle, distant ships in battle, and all ships and stations in the system view on Low and in the browser.
- **How it works:** Blender renders each design from above three ways: its colour, which way each part faces, and what glows. The game uses the last two to light the flat picture from the nearby star, so it brightens on the correct side and, in a system or a battle, takes that star's colour.
- **Where:** `assets/blender/sprites.py`, `tools sprites` (`crates/tools/src/sprites.rs`), `crates/ui/src/sprites.rs` and `assets/sprites/`.
- **Cost:** 2,000 ships at 1080p on the GTX 1060: 0.075 ms, measured on the renderer before this one.
- **Limits:** a sprite can't tilt with the camera or show its side. The owner's rule is that everything in the world becomes a real 3D object, and warships in the system view were the first step (41 The world in 3D).

### Stations and great works in 3D

**Starbases, habitats and small stations are in `main`** since 2026-12-24, on Standard and High. **Great works are planned:** most of the 70 are only a ring marker today.

- **How it works:** a starbase has a model for each of its eight sizes and wears the sections built on it. The whole base turns once in about four minutes, and its dish and upper ring turn on their own. The star lights one side; the other falls dark, and rows of windows come on there. A base's icon in the lists is a picture of that very base. Since 2026-12-24 a ship in a list is a picture of its own model too, in its design's paints, each drawn once; a hull without a model keeps the symbol, as civil ships do in the browser.
- **Great works, as planned:** one kit of parts and five families. A work is its family's body plus the part that says what it is.
- **Where:** `crates/ui/src/station3d.rs` (the models), `crates/ui/src/base3d.rs` (the pictures), `assets/models/base-*.glb` and `space-*.glb`, and the script `assets/blender/ships/hulls/starbase.py`.
- **Cost:** GTX 1060, 1440p, Standard, 2026-12-23: 3.96 to 3.98 ms for a whole frame with a starbase close, against 2.96 with the sprite; 0.1 to 0.25 ms more in other views. The files add 32 MB to the program.
- **Limits:** the browser and Low keep the sprites on the map, and a starbase in battle is still a sprite. Seen from afar, some edges on a turning base still jump (see [Smooth edges](#smooth-edges)).
- **More:** 41 The world in 3D.

## People

The character creator draws one human figure, live. All of its art comes from two scripts and MakeHuman's free base.

### The body

**In `main`, with the finer head since 2026-12-23.** Twenty ready faces and 25 more face sliders came on 2026-12-24.

- **For:** one body that every look is made from.
- **How it works:** a script takes the base mesh, skeleton and shape changes that MakeHuman released into the public domain (CC0). It smooths the mesh to a finer one, cuts that down again with most of its triangles kept for the head, and stores 121 shape changes, each a list of how far every point moves. The creator's sliders blend them (62 of the 64; Masc to Fem mixes heads, and Brow Fullness draws more or fewer hairs). The blending happens on the processor, and only when something changes.
- **Where:** `assets/blender/character_export.py`, `crates/render/src/character.rs`, `crates/ui/src/creator.rs`, `assets/characters/`.
- **Cost:** drawing the dressed figure, GTX 1060, 1440p, 2026-12-22, busy host: 2.69 ms, over its target of 2.0 (1.135 ms with the first head, 2026-12-21). Moving a slider with full dress: 5.2 to 5.4 ms of processor time on the development PC, with a limit of 6 (2026-12-23, with other builds running; 0.53 ms with the first head).
- **The head:** it has far more triangles (34,000 of the figure's 46,000) than the first one, with sculpted eyelids and lips and new eyes. It changes the face of every saved character once, which the owner accepted.
- **Limits:** there is one human body and no other species yet. The figure stands still. Movement is planned.
- **Not to be used:** CharMorph, a similar Blender tool, is for reading about only. Its licences would carry over to the game's models, so none of its code, meshes or data may come in.
- **More:** 23 UX pass §7.

### Heads mixed from shapes

- **State:** in `main` since 2026-12-24.
- **For:** faces that differ as people do, across groups, sexes and ages, without a stored model for each.
- **How it works:** ICT-FaceKit, a free library from USC's Institute for Creative Technologies, holds an average head and 100 shapes learnt from scans. A script lays them over our own head's points, so our lids, lips, hair, clothes and sliders keep working. The 100 are then reduced to 24 building blocks, and any face is a sum of them. Against the full 100, half of a face's points are within 0.4 mm and 95 in 100 within 1.0.
- **Proportions from surveys:** the starting faces' sizes are drawn from two surveys that measured heads by the same method, so that no group is made of another's average: Anthrotech's report on the NIOSH head-and-face survey of US workers (3,997 people) and Du and others 2008 on Chinese workers (3,000 people). The 5th to 95th percentile of every size, in all ten groups of men and women, can be made within 0.6 mm. Lip height isn't in them: it is checked against a Kenyan study (PMC6384287, 72 people). Only proportions are taken; our heads are about 9% smaller than the real averages.
- **Masculine to feminine:** the library has no labels. The direction is the smallest change that moves the features that differ (brow height and arch, brow ridge, eye opening, jaw, chin, upper lip, lips, cheeks) together with the surveys' own difference between that group's women and men. How far each feature goes was chosen by eye. It is worked out inside each face's own group and stored with the face.
- **Age:** our own body's ageing shape gives folds, bags and sagging. The library's shapes then hold the person's own nose and lips, but for the little that age does.
- **Even shading on open skin:** a cheek's triangles are long and thin, and their own normals show as ripples in a side light. On open skin each point takes the average of the normals round it, in a bell as wide as the triangles there are large (2.1 to 4.7 mm, widest over the jowl; the width is stored for each point); lids, lips, nostrils and ears keep their own. Who averages whom is worked out once, when the heads load (`ease` in `crates/render/src/character.rs`), so it follows every slider. A mesh with two and a half times the triangles was tried first and still rippled.
- **Bone, muscle and age:** the heads were smooth where a face has bone, for the library's shapes are broad. A second layer gives them cheekbone, cheek hollow, jaw corner, chewing muscle, temple, brow ridge, chin, the long muscles of the neck and the collarbones; age adds the fold from nose to mouth, bags, jowls and the neck's cords. Each form is a curve of our own along the average face with a bell-shaped width, pushed along the broad way out; three evened layers from CC0 heads lie under them. Everyone has a usual strength of each, and five sliders (cheekbones, cheek hollow, jaw corner, brow ridge, temples) go from almost none to twice that. A form is stored as an addition to the slider's own shape, so it needs no code of its own and no saved byte. The strength is level B, the owner's choice of 2026-12-23. Folds are nearly nothing on the young, and Head Fullness softens bone and neck, most of all the cheek hollow, of which three quarters are gone at its high end: with lean cheeks a heavy face looks pinched. In front of the ear, ridge and hollow both fade out, for the chewing muscle fills the space under the arch there. A pad of up to 3 mm lies between the eye's outer rim and the arch; without it the far cheek's outline fell in beside the eye and jumped out again.
- **Added points:** a 3 mm fold smears on a cheek whose points stand 4 to 5 mm apart. 9,937 points are added in strips along the folds, bags and jowls, from the eye's outer rim to the cheekbone, and on the neck (19,808 triangles), and two at the lips for the peoples with wider mouths. Each is stored as the pair of points it stands between and made when the file is read (`finer` and `spread` in `crates/render/src/character.rs`), last in the lists, so hair, hats and clothes tied to the old numbers still fit. Across a sharp crease an added point stands plainly halfway: on the curve the skin folded over itself beside the nose and showed as a dark line. No form pushes on that groove either. Low draws the coarser body as before, and the browser leaves the points out.
- **Shut lids (2026-12-24):** a shut eye was shaped once, on the average head, and laid round every other face's eyeball, so it shuts on any mix of sliders. Turning the lids alone left gaps, for sliders dragged them through the ball. Now an eyeball moves whole with its lids' hinges, a slider slides the lids round it and never in or out, and as the eye shuts the lids give up the face's own shape, wholly near the ball and fading out at twice its radius (over a shorter way a step stood above the lid of a deep-set eye). On our twenty faces, at the ends of twenty sliders and in twenty strong random mixes no eyeball shows when shut. A quarter shut, a strong inner fold can show up to 1.2 mm² of it beside a lid. Open eyes moved by 0.4 to 2.2 mm at their most moved point. Nothing in the game blinks yet; the code (`shut` in `crates/render/src/character.rs`) runs once a face change.
- **Where:** `assets/characters/heads.glb`, `add_shapes` in `crates/render/src/gltf.rs`, `weights` in `crates/view/src/look.rs`, and the weights in `data/content/bodyplans.json`.
- **Cost:** no processor work in a frame; on the graphics card the added 19,808 triangles and the finer skin made the same day cost 0.10 to 0.12 ms together with the face close and turning (GTX 1060, 1440p, Standard, 2026-12-23: 3.93 to 4.00 ms a whole frame, against 3.81 to 3.90 that morning), and 0.15 ms on Low; what is the triangles' alone was not timed. 2.7 MB, 5.2 to 5.4 ms each time a face slider moves in full dress (the limit is 6), and 0.3 to 0.4 s once, when the creator first opens.
- **Limits:** six lengths don't describe a face, so lids, nose bridge and cheeks were set by eye. The library doesn't say who was scanned.
- **Licence:** MIT, kept apart from the CC0 body, with the notice in `assets/characters/LICENSE`.
- **Dropped:** one feminine step for every face (up to 2.5 mm out for some groups), and random faces at the library's full spread, which came out as caricatures.

### Skin

**In `main`, rebuilt on 2026-12-23.**

- **For:** believable skin in every tone.
- **How it works:** the texture is nearly white. The game multiplies it by a colour worked out from two sliders, how much melanin and how much flush. Blue light is darkened first and red last, as in real skin. Pores come from generated noise, with no photographs.
- **The maps and the light in the skin:** a separate script makes the maps, with pores, lip creases and redness where skin is thin. Red light reaches a little further into shadow, there are two layers of shine, and deep skin gets a broader, warmer highlight. The deepest (from about depth 170 of 255) gets the opposite again: a tighter one, warmer depths and a little more fill, for it shows its shape by its highlights, and a wide shine lay on it as a grey film. The tones were checked against a published archive of measured skin colours, and nothing from the archive is shipped. The maps are 2,048 pixels wide, and 512 on Low and in the browser.
- **Close up:** the maps have about half a millimetre to a texel on the face, so a pore gets two texels. A 512-pixel tile made in code (`detail::pores`, in `main` since 2026-12-24) repeats 24 times over them, at 11 texels a millimetre: pores, the lattice of lines between them, and oily patches. It bends the shine at full strength and the shading at 0.6, and shades each pore a little darker. Not on Low or in the browser. It has no time of its own; the heads' cost above includes it.
- **Pigment, blood and veins:** the colour map says where a face has more or less of each: lids, lip edges and the forehead have more pigment, palms and soles less; cheeks, nose, ears and lips have more blood; the skin under the eyes shows blue. Each of the three darkens red, green and blue light in its own proportion, so the game can take one map apart again (`layered`) and give every skin depth its own share. Deep skin varies more by pigment. The places and amounts are painted by eye, not measured. The cheeks' red has no edge of its own: a wide bell whose outline wanders.
- **Eyes:** a clear dome over an iris set back from it (`eye_lit`). Each light shows as one small round spot. The key's spot is brought nearer the viewer than the key stands, for a light from the side otherwise lands on the white and the eye stares. The upper lid shades the ball under it, and the lower lid's edge is painted smooth, wet and a little redder.
- **Where:** `skin_lit` in `crates/render/src/shaders/pbr.wgsl`, `skin` in `data/content/bodyplans.json`, and `assets/blender/skin_maps.py`.
- **Cost of the head, skin, hair and light together:** GTX 1060, 1440p, 2026-12-22, with other programs running on the host. All three targets are missed today.

  | View | Standard | Target |
  |---|---|---|
  | Face close up | 5.18 ms (3.61 to 6.69 over four runs) | 3.0 |
  | Whole figure, dressed | 2.69 ms | 2.0 |
  | Figure with hair | 2.01 ms | 1.06 |

- **Dropped:** a low roughness that left a grey sheen on deep skin. Relief, shine and blotches were cut to two thirds after the owner found them too strong.

### Hair

**In `main`: fourteen styles** since 2026-12-24, the ten before them made again and four new.

- **For:** hair that follows any head shape and any colour, with the texture of real hair, straight, wavy and tightly coiled alike.
- **How it works:** each hair, or thin wisp of a few, is a line with a width, drawn as a narrow ribbon that faces outward. A style has 2,000 to 58,000 of them over a thin shell shaped like the scalp. Every point is tied to the three nearest points of the head, so the hair moves with the sliders. Pixels at the edge are kept or dropped in a fine pattern, which looks soft without real transparency; hair is drawn in two passes, a solid middle and then a soft edge.
- **How it is grown:** a script plants roots on the scalp and grows each hair along the way that part of the head is combed, into locks that taper. The bob, the waves and the long style fall under their own weight against the head. Coils are tight spirals of their own, not a texture on straight hair. Locs, twists and cornrows are solid ropes with a braid's pattern and loose hairs round them, and cornrows follow parted rows with skin showing between.
- **Hairline:** single hairs, each to its own point, thin out into the skin over a faded shell. A wig's edge comes from wide cards that start at full width on the line.
- **Brows:** single hairs stored from the sparsest brow to the fullest, so a slider can draw just the first part of them.
- **Stored as lines:** the file keeps a hair's points, normals and width, not its triangles (`extras.hairs`, `docs/06 §8`). All fourteen take 10,778 KB; as triangles they take 30,434. The reader builds the ribbons while the game loads. A style's hairs are in a shuffled order, so a lighter cut can take the first part of them.
- **Light cuts:** `hair-low.glb`, for Low, the browser and small pictures, is cut from the same hairs: at most 12,000 triangles a style. Whole hairs go and the rest are drawn wider; of the locs and twists whole ropes go. 2,018 KB, against 3,921 before.
- **Over clothes:** hair below the jaw is lifted to lie 2.5 to 10 mm above whatever is worn outermost. By a garment that stands above the jaw (the quilted mantle's collar, the hooded cloak) it goes straight out from the neck instead, 5 mm further, from 3.5 cm above the rim, and each hair then hangs in one line: it leans out from 13 cm above the point that is pushed out and falls on from there over 20 cm, instead of drawing in at once under the collar (`character::hang`). Long hairs that end behind the shoulders go over the rim and then straight down the back, as a curtain a little wider than the head; one that crosses the rim in front of the ear stays over the shoulder instead, or it would come out behind through the whole collar (`hair::upright`). Hair that ends above the rim stays as it is. Where each hair lies is worked out on the same side thread that folds the clothes, so body, clothes and hair always change together; the old ones stand until all are ready. That holds while a slider is dragged too, and on release the last fold is exact. The full cloth pictures of a new garment come a few rows a frame, and the old ones are freed one garment a frame, so that no single frame carries them all.
- **Worked out beforehand:** which points of the head a light style is tied to and how it hangs, and where the layers of a made-up person's outfit meet, are the same for everyone, so `tools worn` keeps them in `worn.bin` (8 MB, read in under 10 ms; working them out takes about 5 s). A test fails when the file is older than the hair, the bodies or the clothes.
- **Shading:** a strand has its own lean, tone, gap and shine from a tile made in code (`detail::strands`). Dark hair has a warm edge of light; fair and grey hair differ hair by hair. The shadow hair throws on skin is softened alike in all colours, or its edge is a red line.
- **Shells must not be doubled:** two faces of a shell in the same place are blended twice and show as dark veins (4.4% of the buzz cut's shell, 2026-12-24).
- **Shaved dark hair covers more at rest (2026-12-24):** the wide light at rest lights the skin through the buzz cut's half-clear shell, so a black one showed a pale crown (41 of 255 against 27 in the moving light). There the shell's cover `a` becomes `1 - (1 - a)^1.5`, for dark hair only: 35 in front, and the fade's sides follow. At 1.8 and more, specks of skin and the shell's overlaps show.
- **Where:** `strands` in `crates/render/src/gltf.rs`, `ways`, `places` and `drape` in `crates/render/src/character.rs`, `crates/ui/src/creator/hair.rs`, and `pbr_fs_hair` in `pbr.wgsl`.
- **Cost:** GTX 1060, 1440p, the figure alone with the face close up (2026-12-23): 1.87 ms with no hair, 4.06 with short coils, 3.72 with cornrows; the limit is 8. The new card styles (2026-12-24, 1,847 to 1,911 MHz): the bob 4.36, waves 4.89 to 4.97, long hair 6.48 to 6.58; about half of each 3.4 to 3.6, 3.8 to 4.1 and 4.7 to 5.0; the old bob 3.5 to 3.6. The other styles as they ship are not timed yet. The seventh and last hair of a run read about half too high: one bob in all seven places gave 3.60 to 3.64 six times and then 5.43 to 5.46, so the old bob's 5.51 was that place. The cause isn't known; the card's memory was at 945 of 3,072 MB at most.
- **Dropped:** a grey sheen that washed out dark hair, a brim on the afro, fringes cut dead straight, wide cards with strands painted on them, and a first sample the owner found "too glossy, blocky and untextured".
- **Limits:** locs bunch where they meet the shoulder.

### Clothes and how they fit

**In `main`.**

- **For:** 22 garments that fit any body and can be worn over each other.
- **How it works:** fitted clothes are cut from the body's own surface and pushed outward a few millimetres. Skirts and capes are tubes hung from the body's outline. Each point of a garment follows three points of the body. When an outfit changes, the game finds where each layer would poke through the one above it and lets the outer one out, starting from the skin. Skin that is fully covered isn't drawn. Cloth comes from six generated weaves, repeated across the garment.
- **Where:** `garments` and `cut_body` in `character_export.py`; `meets` and `dress` in `crates/render/src/character.rs`; the test `cc4b_no_garment_shows_through_another` in `crates/ui/src/creator.rs`.
- **Result:** over 160 pairs of garments and 28 body shapes, the deepest place where one shows through another went from 36 mm to 8.6. The test repeats the four worst shapes and fails at 10 mm.
- **Cost:** no more to draw than before. Changing an outfit takes 84 ms once for three layers on the development PC, a short hitch.
- **Dropped:** a freckle pattern that also landed on clothes.
- **Limits:** cloth doesn't move or fold. A few pairs still show, such as a belt buckle through a long coat, because the test checks clothes and not hard gear.

### Portrait light

**In `main` since 2026-12-23.**

- **For:** lighting a person like a portrait. Everything else uses one sun, or a system's own star, and an even light from the sky and ground.
- **How it works:** a warm main light, a weak cool one opposite and a rim from behind, all turning with the camera. The main light casts a shadow. Deeper skin gets a brighter light, and highlights flatten out gently instead of turning pure white.
- **Where:** `Camera::figure` in `crates/render/src/backend.rs` and `shadow_map` in `backend_wgpu.rs`.
- **Cost:** GTX 1060, 1440p, 2026-12-22, busy host: 1.194 ms for the dressed figure against 0.835 without it in the same sitting, on the first head. A close face took 1.667 ms.
- **Dropped:** a shadow read 16 times for each pixel, which missed every time limit. Skin now reads it six times.
- **When the figure holds still** (in `main` since 2026-12-24, a trial): 64 quick pictures are added together, each lit by one lamp or one side of the room with its own shadow. That gives soft shadows, light spreading in skin and smooth edges from the passes a moving figure already uses. `backend_wgpu/still.rs`. Once the picture stands, a frame that has to be drawn costs 0.86 to 0.87 ms with the face close, against 3.93 to 4.00 while the figure turns (GTX 1060, 1440p, Standard, 2026-12-23). What each of the 64 costs was not timed alone.
- **Limits:** Low and the browser get the light without the shadow, and no still picture.

### Portraits of made-up people

**In `main` since 2026-12-24,** on the desktop, Low included.

- **For:** a face for every human character the game makes up, used as their portrait. The owner asked for it on 2026-12-24.
- **How it works:** the game gives each character a look of their own, the way the player makes one in the creator, and draws the creator's figure once into a shared sheet. After that the portrait is a still picture. Lists use the light of a moving figure. The two largest places are refined with the still light within about a second. The drawing thread is always handed the next face while it is still at work on one, so it never waits for the page's next frame. The light hair and 18 outfits are worked out beforehand and shipped in one file of 8.6 MB.
- **Where:** `crates/ui/src/creator/portraits.rs`, `assets/characters/worn.bin` and 23 UX pass.
- **Cost:** 20 MB of graphics memory. The two frames of 18.0 and 20.3 ms written here on 2026-12-24 were timed through DirectX 12. The game draws through Vulkan, so they are withdrawn, and the page is timed again (2026-12-25).
- **Limits:** the drawn bust stays for the other peoples, who have no finished heads yet, for anyone under twenty, because the head has no child's shape, for a companion not hired yet, and in the browser.

## Cities and ground

### The colony board

**In `main`.**

- **For:** a colony's surface, up to 91 hexes, as a board that tilts and turns. A flat version stays for Low, Reduced Motion and anyone who prefers it.
- **How it works:** since 2026-12-23 a surface colony is one landscape: a thread of its own shapes the ground from a few height pictures, so mountains, coasts and woods run on from hex to hex, and the same colony always looks the same. Habitats, starbases and the browser keep the first board: a low block for each hex with its terrain's picture on top. Districts and features are small models. Copies of one shape are drawn together, which is cheap, and a board nobody touches is not redrawn.
- **Where:** `crates/ui/src/surface3d.rs` (3D), `crates/ui/src/surface.rs` (flat), `assets/surface/`, `assets/models/colony.glb`.
- **Light (2026-12-24):** one sun, 40 degrees up, casts shadows, and corners that see little sky are darker. Both are read from two depth pictures of the board, one from the sun and one from above. Only Standard and High on the desktop have them.
- **Cost:** GTX 1060, 1440p, Standard, 2026-12-23, the whole planet screen of a grown homeworld, before the shadows and the cities' textures: 3.06 ms at the opening view, 3.59 closer and 2.18 at the closest. The first board of a session opens in pieces, and its longest frame takes 28 to 31 ms (2026-12-25, limit 33). The first board of blocks took 0.524 ms (2026-12-17).
- **Dropped:** simpler hex edges to save time. The cost follows the number of pixels, not of triangles, so it saved nothing.
- **Limits:** it is always day. The sun is to move with the planet, night included, for looks only (the owner, 2026-12-22), and that isn't built.
- **More:** 23 UX pass §8, entries VL1 and HX1.

### Ground textures

**In `main` since 2026-12-23,** on surface colonies on Standard and High. The owner approved the look the same day. The browser keeps the old pictures.

- **For:** ground that looks like one landscape and holds up close.
- **How it works:** twelve sets of ground (rock, sand, snow and so on) shared by every world and tinted for each kind of planet. They blend where two terrains meet. Water, lava and hex lines are drawn by the shader. Pictures 512 pixels wide are built into the game, and the texture pack brings sharper ones. They are made in Python and Blender: worn-down heights, with free photo scans (Poly Haven, CC0) used for fine grain only and the game's own colours laid under them.
- **Where:** `crates/render/src/shaders/ground.wgsl`, `crates/render/src/backend_wgpu/land.rs`, `assets/surface/`, `assets/blender/tx2/` and `docs/38-ground-textures.md`.
- **Cost:** GTX 1060, 1440p, Standard, 2026-12-23, the board alone: 2.7 to 4.3 ms at the opening view and 3.9 to 6.0 closer, by its size; tropical wood close up is the slowest at 6.5. That is over the target of 2.0, and the owner chose not to cut quality for it. The whole screen fits well inside a frame.
- **Dropped:** photo scans at their true size (a flat haze from the game's camera), real height surveys (soft, with streaks on steep ground), scanned trees (a brown mass), loose stones (they looked like litter), and hiding repeats by mixing three copies of a texture while drawing (1.6 to 2.1 ms).
- **Trees** (2026-12-25)**:** ten looks, one for each kind of world that has any, made by code in `crates/ui/src/tree.rs`: branches with sprays of leaves, whose edges the shader cuts out close up. Each has a far shape of up to 195 triangles and adds the finer ones as the camera comes near. They are textured from the ground's own sets, so they add no pictures. On the GTX 1060 the whole screen takes 4 to 11 ms over the thickest wood.
- **Limits:** the browser and Low don't have it yet.

### Towns, mines and farms

**In `main` since 2026-12-22, with textures and shadows since 2026-12-24.** For looks only.

- **For:** settlements that grow with their people and look more modern as the empire advances.
- **How it works:** a script lays out one hex of buildings from a list of rules and random numbers. The game holds 78 finished models of districts: cities in five sizes and three ages, and mines, farms and the industrial, generator, gas and crystal districts in three sizes and two ages, each in two layouts. For those last four, the second layout is the first one's mirror image. Walls, roofs, streets, fields and water share 27 painted surfaces, windows are glass that reflects the sky, and dirt gathers where little sky reaches. Each model has a lighter version and a full one for up close. The world's id and the hex's place choose the layout and one of six turns, so neighbours differ. The age is one saved byte for each colony and never goes back.
- **Where:** `towns.py`, `works.py` (the four districts), `buildings.py` (the special buildings) and `settle.py` in `assets/blender/tx2/`, `dress.py` (the painted surfaces) and `pack.py` beside them, `assets/models/settle.bin` (10.5 MB) for the PC and `settle-web.bin` (4.9 MB) for the browser, `crates/ui/src/settle.rs` and `crates/render/src/shaders/town.wgsl`.
- **Cost:** 37 hexes, nine of them city, on the first board, GTX 1060, 1440p, 2026-12-22, one run: 0.61 to 0.65 ms by age, and 1.38 at full zoom. The models have textures and up to seven times the triangles since then and haven't been timed again.
- **Dropped:** building cities in the game from 110 separate parts (whole models are simpler), rings of every age in one city (the ages looked alike), and orange windows (now a warmer gold).
- **Limits:** only worlds with open air. The models have warm gold windows and work lights for the night, but so far only test pictures show them: the board in play has no night. Whether streets join across hexes is not confirmed: each hex is laid out alone.
- **Special buildings:** 41 of the 47 building kinds have a model of their own, 25 buildings and 16 upgrades, in three ages; the other six are the cores. Since 2026-12-24 each finished one stands on a place of its own on a colony's hexes, saved with the game. A building that finds no free place still works and has no model on the board. The flat board, which Low and Reduced Motion use, doesn't show them. The game picks the place (the owner, 2026-12-22). Twelve of them add 0.12 ms on the GTX 1060.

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

**In `main`,** with its softer, golden middle since 2026-12-22 (approved by the owner).

- **For:** the glowing galaxy under the map's systems.
- **How it works:** the game paints one picture, 512 pixels square, when a galaxy is made. It blurs the positions of the systems into a warm disc, a gold centre and blue arms, then adds pink clouds, dark dust lanes and grain. The picture always fits the galaxy, because it is made from it. The menus use the same picture, smaller.
- **Where:** `painting` in `crates/render/src/galaxy.rs`.
- **Cost:** GTX 1060, 1440p: the map took 1.322 ms with it and 1.184 without. With the new middle and background stars (2026-12-22) it takes 1.56 ms against 1.36, all of it from the stars.
- **The middle:** the centre stops short of white, so systems in it stay visible. On the test galaxy 22 of 68 were washed out before and none are now. The bar of old stars across the centre is gold, and every name has a soft plate as strong as the painting behind it is bright: the map reads the painting's own light there.
- **In depth (2026-12-24, approved by the owner on film):** on Standard and High the gas stands above and below the plane once the camera leans. A shader spreads the painting into a block of 256 x 256 places at 48 heights, once for each painting, and the map looks through that block in 40 steps for every pixel. The steps are hidden by starting neighbouring pixels a quarter step apart and blending each four. It lives in `crates/render/src/backend_wgpu/disc.rs`, `shaders/disc.wgsl` and `galaxy_disc` in `map.wgsl`, and takes 12.6 MB on the card. Low and the browser keep the flat picture.
- **What made the depth look right:** height that follows how thick an arm is, dust standing along each arm's inner edge, star clouds as balls and not posts, and a far sky that doesn't tilt with the galaxy. Reading the painting sharp at every height made each speck stand up as a post, so it is read softer the higher it is.
- **A haze in the gas (2026-12-25):** the pirates' red clouds on the Trade Layer are soft bodies about the plane, 5 steps a pixel. The first try stood tall with fine noise: it looked like red flames in streaks and hid the stars. Low, broad noise, a round soft falloff and dark red in the thick of it made it read as haze.
- **Close in (2026-12-25, approved by the owner on film):** gas made of bodies takes over where one pixel of the painting is dozens on the screen (`bodies`): a short walk along each line of sight through noise that differs at every height, the painting's colour in it, one side lit by reading the noise again a little nearer the light. What failed first: anything drawn on the flat plane (the tilt squeezes it into streaks, however fine the noise), a web of bright threads (harsh), combed streaks (fur), noise that slides sideways with height (slanted columns), and small puffs alone (soft balls; a third, finer noise tore their rims). The soft gas in front had to go close in: it hid half of the detail. In the golden middle, dark lines along the noise's middle value looked like marble fine noise twisted round the centre like a whirlpool, and torn dark drifts like muddy ground; a fall of light from the centre with a few broad lanes a quarter darker worked. Ordered starts for the steps showed as a weave on torn rims, and none at all as streaks; starts without any order, and no detail finer than the steps, cured both. Look at every distance on the way in, on film: the stills at 31 and 160 units were fine while the gold between them looked like cracked ground. The wide gas behind the banks needs only 14 of its 40 steps there; a longer step has to take off what it would have hidden of its own light, or the picture grows brighter.
- **A fault that passed for detail (2026-12-25):** corners of the big sheet behind the camera were held before it, which squeezed the whole galaxy into the close view. It looked richer than the truth, and every star was in the wrong gas. A test now draws one bright pixel of the painting and one star at the same place and measures the pixels between them.
- **Dropped:** dimming the whole centre evenly, which still hid systems, and a dark edge on every name, which cost too much processor time.
- **Limits:** the plates were fitted to one galaxy, where all 469 names meet the contrast goal, the lowest at 4.50. Where names would overlap, the less important one waits (2026-12-24): each has a zoom from which it is drawn, found once in order of importance, so nothing blinks when the map is dragged. It hasn't been looked at in a browser.

### Planets

**In `main`,** with more natural coastlines since 2026-12-22.

- **For:** worlds that look real up close.
- **How it works:** a shader makes two maps for each world, one of colour and one of slopes, clouds and settlements. Sol's worlds start from NASA and USGS pictures, with real heights for Mercury, Earth, the Moon and Mars. Mars' are NASA's laser measurements since 2026-12-24, 2,048 pixels wide, so its great volcanoes stand at their full height; they are drawn at twice true height. The Earth's heights and city lights have the same width since 2026-12-24, twice as fine as before, for the close view on Standard and High. While drawing, the game adds an atmosphere that reddens at sunset, glinting seas, clouds with shadows, city lights that grow with population, and rings.
- **Where:** `crates/render/src/shaders/planet.wgsl`, `globe_fs` in `map.wgsl`, `crates/ui/src/planets.rs`, `assets/planets/` with `CREDITS.md`.
- **Cost:** GTX 1060, 1440p, 2026-12-21: the system view 0.923 ms, against 0.907 before. One world filling the view 1.500 ms. Making a close-up's maps 2.61 ms, once.
- **In lists (2026-12-24):** each world has a small still of its own globe, drawn once into a shared sheet and at most two in a frame. The sheet takes 16 MB on the graphics card, 8 on Low. The browser shows flat discs instead.
- **Dropped:** drawing planets in the shader the galaxy map uses, which slowed the map by 14%.
- **Limits:** the maps of Saturn, Uranus and Neptune are made from measured colours, and some of their streaks are invented. By measurement the new coastlines are no less straight than the old; the owner chose them by eye.

![Saturn, its shadow across its rings](img/screens-pd1-saturn.png)

*Saturn close up (PD1, 2026-12-21).*

## Hyperspace

Hyperspace is the place ships cross between systems, with a view of its own: a stormy sea with stars as openings and beacon roads as calm lanes. The design is in 42 Hyperspace.

### Hyperspace in layers

**In `main`** since 2026-12-22. Since the clouds became a volume only Low and the browser keep it, as `painted.wgsl`.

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

**In `main` since 2026-12-24 (joint-12), on Standard and High.** Low and the browser keep [the layers](#hyperspace-in-layers). The owner approved the calm clouds on 2026-12-22 (17:59 ET) and the whole look, storms included, on 2026-12-24 (14:46 ET).

- **For:** clouds with real thickness, which flow, catch light, burn inside storms and part round ships.
- **How it works:** for each pixel, the shader walks along the line of sight in steps and adds up the cloud it passes through. This is called ray marching. The steps are shortest just inside a cloud's face, where detail shows. At some steps it also looks toward a light, so clouds shade themselves. An earlier pass moves the clouds along a swirling flow. To save time, only one pixel in four is walked in each frame, and the rest are carried over from the frames before and moved with the camera. Neighbouring pixels start their walk at slightly different points, and at new ones each frame. A freshly walked pixel counts for 40% and the carried one for the rest, so those starts blend away. When the view changes size, the last picture is stretched to fit and carried on, so nothing has to be walked afresh. In a storm the walk is by need: long steps in the clear, short ones at a cloud's face, and the place where a pixel first meets the face is searched for, so neighbours agree on it.
- **The clouds are stored** (2026-12-24): the walk looks up each cloud's shape and light in two grids of points round the camera, and an eighth of the points are worked out anew each frame. On High and up the shape near a cloud's surface, and the light where a ray first meets a cloud, are still worked out in full; Standard takes both from the grids. Where a ray enters a cloud it looks twice more between its last two steps, or steep banks show rows of dots. The sizes and what is lost are in 42 Hyperspace, section 3.1.
- **When a grid begins again** (2026-12-25, branch `track-an-open`, not merged): only the points in view are worked out at once, with a margin as wide as the view will turn and move until the rest have followed. Without the margin, a quick turn ran past the filled points and showed holes with straight edges. The very first frame fills every point.
- **Published methods it follows:** walking one pixel in several and carrying the rest over from earlier frames is from the clouds of *Horizon Zero Dawn* (Schneider and Vos, SIGGRAPH 2015). Storing light in a grid that rays then read is from volumetric fog (Wronski, SIGGRAPH 2014). That grid follows the view; ours lies fixed in the world and moves with the camera a point at a time.
- **Where:** `warp_fs` (the flow), `fill_fs` (the grids), `march_fs` (the walk), `keep_fs` (the carrying over) and `even_fs` (the smoothing) in `hyper.wgsl`, and `backend_wgpu/grids.rs`. The lightning's strokes are in `backend_wgpu/bolt.rs`.
- **Cost before the clouds were stored:** 1440p, Standard, without ships or panels, 2026-12-22:

  | Card | Ordinary scene | Crowded scene |
  |---|---|---|
  | GTX 1060, first version | 15.53 ms | 16.79 ms |
  | GTX 1060, one pixel in four | 9.10 ms | 10.10 ms |
  | GTX 1060, the same without the walk | 2.79 ms | 3.30 ms |
  | RTX 5070 Ti, one pixel in four | 0.87 ms | 1.10 ms |

- **Cost now:** the whole frame in a storm on the GTX 1060, 1440p, Standard: 13.90 ms in the middle, 14.50 at worst, with the card at 1847 to 1885 MHz (2026-12-24). The row in the budget has the rest.
- **Dropped:** walking every pixel in every frame, which took a whole frame's time by itself on the GTX 1060. Also a fixed pattern of starting points with fresh pixels shown as they came: it left rows of faint dots on steep clouds seen close (2026-12-22). And bending steep walls of cloud by a sine wave: its even turns showed as lines like the grain of wood, so noise bends them now (2026-12-23). And exact light on stored shapes alone: it lit wisps that the exact clouds don't have, as bright patches with hard edges (2026-12-24).
- **Limits:** it costs more than twice what the layers do on the GTX 1060. Carried pixels differ slightly from freshly walked ones, by 1 to 2 steps of 255 on average. The browser never draws it, whatever its graphics setting. In a quick turn on Standard, single frames show a smeared strip at the edge the view turns towards, where the last picture has nothing to carry over. Lightning is held to about one stroke a second, for flash safety. Reduced Motion stops it and slows the flow to a quarter. The setting *Soft Lightning* turns each stroke into a glow that swells and fades over three seconds.

### Ships' motion in hyperspace

**In `main` since 2026-12-24.** The owner approved the movement from its film. Until then fleets slid from yesterday's place to today's.

- **For:** ships that feel heavy. The owner found the slide "very static, like a bit too on rails, and somewhat floaty".
- **How it works:** the fleet follows a smooth curve through its route. Its bow leads into a turn, the hull slides after it, rolls and settles, and engine flames grow with thrust. Large ships do it slowly. Away from a lit road, and most in a storm, ships are shoved about. Up to eleven escorts fly down the flagship's course, each on its own line and a moment late. In a bigger fleet each hull stands for several ships. The camera falls a little behind and leans, and never shakes. It is drawing only: the simulation doesn't know of it, and a flagship is never drawn more than 1.2 units from its true place, one and a half of its own lengths, or 1.4 while it swings out to pass another fleet.
- **Where:** `crates/ui/src/motion.rs`, with every amount in `feel` at its top, and 42 Hyperspace, section 3.4.
- **Cost:** GTX 1060, 1440p, Standard, 2026-12-24, the time 95 of 100 frames stay under, eight ships where one was drawn before: 2.43 to 2.47 ms a whole frame up close against 2.26 to 2.31, and 0.06 to 0.09 more in the wider views. Twelve ships, the most there are, weren't timed.
- **Limits:** at the fastest game speed ships don't roll, because a turn is over at once. Reduced Motion turns off the shoves, the roll and the camera's own movement.
- **Fleets that meet** (2026-12-24, joint-12): the fleet in view keeps its height, and the other climbs over it before they meet, then comes down once it is alone. It is for looks only (`motion::decks`).
- **Pace:** days pass at the usual speed, one second at speed 1, and `feel::DAY` says how many of the ships' own seconds pass in one. The distances between stars are set so that a hop reads like a trip between planets.

## Checking the work

### Pictures without a window

**In `main`.**

- **For:** seeing what the game draws without playing it, and showing the owner.
- **How it works:** there are two kinds.
  - **Screens:** the real game runs a prepared world, steps through one screen and saves pictures, with its window off the desktop. Use this when the interface matters. Options such as `--shots <folder>`, `--battle-shots`, `--planet-shots` and `--menu-shots` each cover one part of the game.
  - **The renderer alone:** no window at all. `--model-shot <model> <picture>` draws one model, `--sky-shots` skies, `--hyper-shots <folder>` hyperspace, and `--gpu-bench-shots <folder>` a picture of every timed scene.
- **Where:** `crates/app/src/shots.rs` lists every set in its opening comment. The options are read in `crates/app/src/lib.rs`.
- **Limits:** desktop only. A still can't show shimmer or bad motion, so moving things need a film or a run of pictures.
- **For settlements:** `--town-shots`.

### Timing the graphics card

**In `main`.**

- **For:** knowing what a technique costs before it is merged.
- **How it works:** `--gpu-bench` draws fixed scenes at 1080p, 1440p and 4K without a window. It draws ten frames to warm up, then asks the card itself how long each frame took. The figures that count come from the GTX 1060 in the test host, and are written into 08 CPU budget §1 with their date.
- **Where:** `crates/render/src/bench.rs`, `crates/app/src/gpu_bench.rs` and the folder `gpu_bench/` beside it.
- **Limits:**
  - Most scenes leave out the interface. `--gpu-bench-whole` times whole frames with it.
  - Small 3D scenes depend on their place in the run: the same hull read about twice as slow last as first. Don't compare two shapes that way.
  - Each result is marked CLEAN or DIRTY, by how busy the host was. Treat a DIRTY one as rough.
  - Four character scenes turned out to draw a test dummy instead of a person (found on 2026-12-22). Look at a scene's picture before you trust its time.
  - No automatic check fails when a graphics time gets worse.
- **More:** [Testing and benchmarking](Engineering-Testing-and-benchmarking).

### Films

**In `main`.** The game writes films of hyperspace itself; a film of anything else is joined by hand from numbered pictures.

- **For:** judging movement: clouds, storms, turning ships, the main menu.
- **By hand:** `--menu-shots` with `--length N` saves N pictures of the main menu at 30 a second on a clock of its own, so a slow computer still gives an even film. `ffmpeg`, a free video tool, joins them.
- **By the game:** with `--hyper-shots <folder>` and the setting `MDA_FILM=<seconds>`, the game draws hyperspace at 1080p, 30 frames a second, and passes each frame straight to `ffmpeg`. It makes five films: the opening view, a storm, close to a fleet, passing over an opening, and a storm's edge. A second script puts two versions side by side for the owner, and it isn't in the repository.
- **Where:** `crates/app/src/shots.rs`, `film` in `crates/render/src/bench.rs` and `pictures` in `crates/app/src/gpu_bench/hyperspace.rs`.
- **Cost:** not measured, and none in play.
- **Limits:** `ffmpeg` has to be installed. The game's own films show the renderer's picture without names or panels. The films of ships' motion were made with a temporary change to `gpu_bench.rs` that is in no branch. It drew the game with its interface at 60 frames a second and passed the frames to `ffmpeg` too (track HS, 2026-12-22).
- **Planned:** an opening film, drawn frame by frame on the owner's PC and kept as a video (45, a draft of 2026-12-25). An earlier plan had the game draw it live.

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

## Related pages

- [Performance: goals, decisions and caveats](Engineering-Performance)
- [Testing and benchmarking](Engineering-Testing-and-benchmarking)
- [Architecture and performance](Design-Architecture-and-performance)
- [Presentation and UI](Design-Presentation-and-ui)
- [Ground exploration](Design-Ground-exploration)
- [Visuals](Visuals)
- [Home](Home)
