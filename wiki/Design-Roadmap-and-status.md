# Roadmap and status

**Status:** in progress, checked 2026-12-21. Every MVP milestone is built, and M14 (MVP release 0.1) has two open boxes. Most of 1.0 is built too: in December the combat rework, star types, terraforming's projects, crew, the Incursion rework, game lengths, the precursor threads, the 3D battles, colonies and character creator, and the soundtrack were merged. The latest private release is 0.3.2 (2026-12-17); `main` is at 0.3.4, save version 99.

This page is the build plan of Magna Dominia Astralia: what belongs to the MVP, 1.0 and later; every milestone with one line and its state; how the work is split across concurrent tracks; and what has been released and where. The game is built milestone by milestone by implementer sessions working from the spec, each milestone gated on the test host before the spec session merges it into `main`.

## How it works

### Scope tiers

`SPEC.md §4` defines the tiers and lists their contents:

| Tier | Definition | State |
|---|---|---|
| **MVP** | A complete, winnable vertical slice an outside tester can play for 2–3 hours, natively or in a browser | Built; first released as 0.1.0 on 2026-11-19 |
| **1.0** | The full feature set | In work: the tables below |
| **Post-1.0** | Out of scope, but the architecture must not preclude it | Lockstep multiplayer, a mobile layout, a Steam release of the native build, ground exploration in 3D (the owner, 2026-12-04) |

Decisions that moved the first specification's tiers and numbers:

- **Commodities:** 17, from E1's resource model (`07 D73`; `D4` deferred the count to E1).
- **Techs:** an open tree of 415 techs in eight tiers (`07 D278`, `05 T`).
- **Megastructures:** three scales in MVP, four today (Prima, Maiora, Magna and Grandia Opera Astralia, `07 D277`) (`07 D70`), built in S1 and S2.
- **Combat:** one deterministic tactical engine (play, watch, simulate) with a calibrated resolver, in place of abstract combat alone (`07 D48`, C1, C2).
- **Code mods:** sandboxed WebAssembly in 1.0, not post-1.0 (`07 D49`).
- **Built ahead of their 1.0 slot:** factions as FC1–FC4 (replacing M15's factions), employee modes (M16), trade fleets, subsidies, the Galactic Exchange and smuggling (M17), pacts, vassals and federations (M18a–c), gateway trade and the AI's great-work advisor (M19a, M19c), ethics drift, civics and persona origins (M15a–d, `07 D301`), crises (M20a–e) and robots and synthetics (SY1).
- **Presentation before the MVP:** on 2026-11-28 the owner moved the UI/UX pass ahead of the MVP on a new track U, which reverses `07 D231` call 13 (`07 D296`).

### Milestones

States follow `DESIGN.md`'s key: **built** (merged into `main` and verified), **in progress** (on a track, or partly merged), **designed** (specified, not started). Dates are merge or delivery dates from `00-status`.

**MVP and its additions** (the order in `05` and `00-status`):

| Milestone | One line | State |
|---|---|---|
| M0 | Workspace, pipeline, gate, backend measured (`glow`) | built 2026-11-01 |
| M1 | Galaxy generation and the map | built 2026-11-02 |
| M2 | Time, commands, saves: the simulation engine | built 2026-11-02 |
| M3 | Interstellar exploration and events v0 | built 2026-11-02 |
| M4a | Hex surfaces and colonies | built 2026-11-02 |
| M4b | Pops, the daily economy and the ledger | built 2026-11-03 |
| M5 | Markets, trade network, piracy | built 2026-11-03 (verified 2026-11-04) |
| M6 | Expeditions and features | built 2026-11-05 |
| M7 | Technology, traditions, modifiers, eras, policies | built 2026-11-06 |
| M8 | Ships, combat, starbases, armies | built 2026-11-08 |
| M8b | Starbases as colonies, eight sizes, physical logistics (`07 D39`) | built 2026-11-09 (verified 2026-11-11) |
| G1 | Look and pipeline: theme, icons, star shader, nebula, territory | built 2026-11-12 |
| M8c | Hyperspace: no lanes, the weather grid, corridors, deep space (`07 D43`) | built 2026-11-13 |
| C1 | Small fleet actions on the tactical engine | built 2026-11-13 |
| C2 | Large fleet actions in squadrons | built 2026-11-13 |
| M9 | AI empires and headless balance | built 2026-11-13 |
| P1 | Economy speed-up, exact single-thread rework (`07 D51`) | built 2026-11-14 |
| H1 | Hull catalogue (64 military hulls) and fleet hierarchy | built 2026-11-14 |
| P2 | Moddability and simplicity: registries, saves by name, mod system | built 2026-11-14 |
| S1 | Kilo- and megastructures, ruins | built 2026-11-14 |
| G2 | Ships and stations as lit Blender sprites | built 2026-11-14 |
| S2 | Gigastructures | built 2026-11-14 |
| G3 | Planets and surfaces | built 2026-11-14 |
| G4 | Motion and sound | built 2026-11-14 |
| M11 | Leaders, situations, archaeology, first contact, MVP events | built 2026-11-14 |
| M13 | Turn-based polish and parity | built 2026-11-14 |
| E1 | The resource model, 17 commodities | built 2026-11-14 |
| GC1 | Ground combat on the hex surface | built 2026-11-14 |
| M10 | Diplomacy and war | built 2026-11-14 |
| F1 | The flight view | built 2026-11-15 |
| M12a | Persona: framework, character, personal fleet | built 2026-11-15 |
| M12b | Persona: service, people and legacy | built 2026-11-16 |
| HP1 | Huge-scale economy performance (staggers, dispatch by per-hub source order) | built 2026-11-17 |
| M12c | Persona phase 2: the persona as force multiplier (own-fleet combat keys in both engines, twelve talents with four picks, economy and opinion edge; `07 D295`) | built 2026-11-28 (phase 2; the sources read do not describe a phase 1) |
| M14 | MVP release 0.1 (released, with two boxes open): front end, UI pass, audio, packaging, balance and performance passes, smoke | in progress: balance, budget and smoke boxes ticked; external testers and the production web deploy open (unchanged as of 2026-12-21) |

**Reworks and additions placed after the MVP list** (merge dates from `git log main` and `00-status`):

| Milestone | One line | State |
|---|---|---|
| T1 | Tech tree rework: schema and content, an open tree of 399 techs (`07 D278`) | built 2026-11-23 |
| T2 | Tech mechanics: rating, latch, age gates, diffusion, insight, reverse engineering, the keys' consumers | merged in slices 2026-11-23 and 2026-11-24; `05`'s T2 box stays open for three items left out (`07 D278 §15`) |
| T3 | The AI researches by goals from need and personality | built 2026-11-24 |
| T4 | The tech tree view, Reverse engineer, the Kardashev type events | built 2026-11-24, merged 2026-11-25 |
| T5a | Six trade and intrigue keys, two bench rows, the pace line | built 2026-11-25 |
| T5b | The Dyson rework: a basic Swarm at start, six sections, Sphere, Aperture (`07 D278 §16`) | merged 2026-11-26 |
| T5c | Type I and II gates at 178 and 222 techs, the AI's Collider floor, the knowledge lines (`07 D293`) | merged 2026-11-27 |
| P-CMD | The ship index stays valid across fleet changes; the AI's idle-merge chain fix (`07 D276`) | built 2026-11-23 |
| ST1 | Starbase stations of sections (`07 D284`; save v43) | built 2026-11-24 |
| P-DELIV | Piracy at scale: trade defence by starbase size, beacons, cargo loss 0.02, the AI's answer (`07 D291`) | built 2026-11-26 |
| PERF-D | Dispatch rework: flow-row index, spawn and hub-field search, freight pooled by hub | steps 1–3 built 2026-11-27 |
| O1–O6b | Great works (Opera Astralia, `07 D277`): O1 the model 2026-11-27; O2 22 Prima and Maiora works 2026-11-27; O3 2026-11-28; O4a the works and Dark Matter 2026-11-28; O4b Lux Separatio and Degenerative Collapse 2026-11-28; O5 restoration, capture, Waygates, the Foundry 2026-11-29; O6a the AI side and O6b the UI side 2026-11-30 | built |
| D290 | AI navy scale-up (yard slots, era navy shares, halved capital upkeep, endgame waves; save v52) | built 2026-11-28 |
| D290b | Gas limits navies (refiner sizing, operational burn; `07 D299`; save v53) | built 2026-11-29 |
| D290c | Fuel for fuel-less empires: a minimum defence and fuel through trade | built 2026-11-30 |
| CW0 | Combat rework probes (`tools cw0`, the `tools tiers` skeleton; `docs/24`) | built 2026-11-28 |
| CW1 | The combat damage model: three damage types, armour by hit size, the resolver retuned (`07 D297`, `D298`) | built 2026-11-30 |
| CW2 | Statuses and synergy | built 2026-12-02 (save v61) |
| CW3a–c, CW4a–b | The weapon roster, its tier curve | built 2026-12-04 (saves 67 on) |
| CW5a, CW5c | In-place refits (save 75); the persona's weapon skills | built 2026-12-05 and 2026-12-08 |
| CW6, CW7, CW8 | The resolver's structure, range closing and armour; the accuracy fix; the regression limit at 23 / 22 points | built 2026-12-15. CW9 and CW10 failed their judges and are not merged; three matchups are carried (GitHub issue 1) |
| HB1 | Hull balance by cause: carriers' wings, durability factors for 30 hulls | built 2026-12-17 |
| H2a | Escort groundwork: clamps, `escortCap`, represented-ship counts (`07 D288`; save v55) | built 2026-11-30 |
| H2b | Escorts in combat: the resolver's escort layer, the tactical expand and fold-back | built 2026-12-01 |
| H2c | AI carriers, the Integrated Escorts research, `Ships::refit` (save v59) | built 2026-12-01 |
| H2d, H2e-1 | The AI's capital lean and consolidation; a design carries its escort design (save 91) | built 2026-12-17 |
| H2e-2 | The escort picker in the designer, the figures in the fleet manager | built 2026-12-24 (`track-u-escorts`) |
| D305 | The galaxy's shape: a measured Milky Way for Sol starts, sharper spiral arms | built 2026-11-30; Elliptical central density 2026-12-01 |
| D307 | Job priorities set by the player (four levels, empire-wide with colony overrides; save v56), then the UI controls on track U | built 2026-12-01 (both) |
| D282 I1+I3 | Institutions replace traditions: twelve trees, capacity breakpoints, the office rule (save v58) | built 2026-12-01; I2a built 2026-12-02 (save v60); I2b 2026-12-04 (save v66); I4 and I5 designed |
| AS0 | The AI strength programme's arena, reason codes and baseline audit (`docs/25`, `07 D302`, `D303`) | built 2026-12-01 |
| B' | `det`'s scripted player with staffed offices; its tier-3 deadline back to 60 years | built 2026-12-01 |
| K-pace | Type II restored for AI empires (the first step of `07 D308`) | built 2026-12-02; the AI-planning row is over its limit and carried on the owner's answer (310.6 µs against 300 and 323.7 against 286; no known fix) |
| Gate speed-ups | Gate profile, warm the second test host targets, `-Quick`, one build per host | built 2026-11-29 |

**Presentation pass** (track U, `07 D296`, order in `docs/23 §8`):

| Milestone | One line | State |
|---|---|---|
| R1, A1 | `wgpu` renderer with the WebGL2 fallback, HDR, bloom, PBR glTF; the Blender asset pipeline | built 2026-11-28 |
| U1 | The Astrolabe theme layer | built 2026-11-28 |
| R2 | The five layers as lenses on one camera (part A); the 2.5D camera and seamless zoom (part B slice 1); layer cross-fade and parallax (slice 2) | built 2026-11-29 (all three) |
| UF1 | Game feel: F12 developer overlay, pause menu, IBM Plex type, the staged front end (`07 D304`) | built 2026-11-30 |
| UF2 | The Astrolabe's own widgets and panel material | built 2026-11-30 |
| UF2b | The galaxy as an artist's impression (`07 D306`), with follow-ups the same day | built 2026-12-01 |
| UF3 | A hero on every console, outliner cards, the round time control (`07 D309`) | built 2026-12-01 |
| UF2c | Stars faint at galaxy zoom, the shape carried by luminous dust (`07 D310`) | built 2026-12-01 |
| R3a | Ships as lit 3D models in the Fleets hero and the ship designer (`07 D311`) | built 2026-12-02 |
| R3b | Hull shapes (Line, Lance, Wedge) and paint per design (`07 D312`) | built 2026-12-03 (save v62) |
| U2a, U2b, PL1a, PL1b | The consoles as cards and tables; the polished system view and Empire banner | built 2026-12-03 and 2026-12-04 |
| The look pass and rough screens (UG, UH, UI, VH to VY) | One kit of controls, one voice for text, dates and figures, windows down to 800 points wide, the battle HUD | built 2026-12-04 to 2026-12-16 |
| RS1, RS2, RS3 | Real space inside a system: the persona's position, the flight view, orders and 3D hulls | built 2026-12-04 to 2026-12-07 |
| HS1–HS3, BS0, the dressed fleet | 3D hyperspace; battles in 3D; Meshy hulls, the full set natively and a light set on the web | built 2026-12-04, 2026-12-08, 2026-12-15 |
| HX1, HX2a, HX2b | The colony's hexes as a 3D board, its relief, its district and feature models | built 2026-12-09, 2026-12-16, 2026-12-17 |
| AN1–AN5, SP1, SP2 | Turning bodies, living and odd stars; each system's night sky as a physical star field | built 2026-12-09 to 2026-12-16 |
| CC1–CC4 | The live 3D character creator: body, hair, skin, marks, 22 garments, cybernetics, gear | built 2026-12-08 to 2026-12-15 |
| CC4b | Clothes that fit over each other at every body shape | built 2026-12-21 |
| Sound | A 32-track soundtrack and a music player (2026-12-18); the main menu theme (2026-12-21) | built |
| MB1 | The living main menu | built 2026-12-21 |
| The build panel | The starbase's build list in four groups | built, 2026-12-22 |
| The fleet order cards | A card a fleet under the selected place, its main orders first | built, 2026-12-22 |
| The larger ship view | The designer's ship over the whole console, with zoom | built, 2026-12-22 |
| PD1, PD2 | Planet detail; nebulae and the backdrop | PD1 merged 2026-12-21; PD2's shores and background stars merged 2026-12-22, its nebulae designed |
| PD3 | Worlds as real globes; rocky worlds with real shape and published colours; the night side with its town lights (`docs/41`) | built 2026-12-23 |
| TX0–TX3 | High-quality textures and their memory budgets (`DESIGN.md`, 2026-12-21) | started 2026-12-21; the loading, the budget, the pack's checks, the colony board's cities, its landscape and ground, and the new head merged 2026-12-22 and 23, each ground feature drawn once and all seven districts textured 2026-12-24; the pack is still empty |
| Hyperspace as its own place | Its own scene, slower days while it is open, the ways in from the map (`docs/42`) | built 2026-12-22; its new rules designed |
| 3D warships in the system view | The first step of a world wholly in 3D (`docs/41`) | built 2026-12-22 |
| Civil ships and small groups | A model for every civil ship; the player's own fleets as up to four hulls in the system view (`docs/41`) | built 2026-12-23 |
| Turning starbases | Starbases, habitats and small stations as 3D models in the system view, the starbase panel, the lists and a base's own window (`docs/41 §9`) | built 2026-12-24 |
| The twenty faces | Starting faces mixed from scanned shapes, bone and age, 53 face sliders and Undo; skin close up; a sharper still picture | built 2026-12-24 |
| Hair made of strands | Fourteen hair styles of single hairs, over the clothes on every body; eyes that can close, though nothing blinks yet | built 2026-12-24 |
| The star's light on ships | In the system view and in battle, in the star's own colour (`docs/41 §4`) | built 2026-12-23 |
| The event line | The report under the map is one line of fixed height; its list opens over the map (`docs/23 §8`) | built 2026-12-23 |
| Narrow windows | Task groups, Markets, the Designer and three more screens down to 800 points; every screen at 1280 | built 2026-12-23 |
| Smooth edges | Four samples a pixel in the system view, battles and the galaxy map, on Standard and High; hyperspace follows with its new clouds (`docs/41 §5`) | built 2026-12-24 |
| The top row | Menu stays on the top bar's first row at every width; no name covers the map's keys | built 2026-12-24 |
| The Codex and flagship cards | The Codex card has headings; a colony's buildings stand three across at 1440 | built 2026-12-24 |
| UL, U3 | The rest of track U's order (`docs/23 §8`) | not recorded as built under these names |

**1.0 milestones** (`05`, 1.0 table):

| Milestone | One line | State |
|---|---|---|
| M15 | Factions replaced by FC1–FC4 (`docs/19 §9`, `07 D214`); the rest rebuilt as ethics, drift, civics and persona origins (`07 D301`) | built: M15a (the Authoritarian–Egalitarian rename) 2026-11-29, M15b (ethics drift, reform cost by lean; save v54) 2026-11-30, M15c (30 civics) 2026-11-30, M15d (twelve placeholder persona origins; save v57) 2026-12-01 |
| FC1 | Parties, blocs and wealth classes | built 2026-11-19 |
| FC2 | Notables | built 2026-11-20 |
| FC3 | Patron notable, coalition consent, civil-war sides | built 2026-11-20 |
| FC4 | Intrigue and lords | built 2026-11-22 |
| M16 | Persona: employee modes (commander and leader kits, ranks by favour) | built 2026-11-21 |
| M17 | Trade fleets, subsidies and embargo, Galactic Exchange, smuggling (M17a–d, `07 D275`) | built: M17a and M17b 2026-11-22, M17c and M17d 2026-11-23 |
| M18 | Pacts, vassals, federations, laws, intel in five phases (`07 D279`) | in progress: M18a (pacts) built 2026-11-23, M18b (vassals) and M18c (federations; save v44) built 2026-11-24; M18d (laws) and M18e (intel) designed |
| M19 | Gateway trade links and the AI's megastructure advisor (`07 D283`) | in progress: M19a (gateway trade) and M19c (the AI builds the great work its personality needs) built 2026-11-23; M19b (ascension paths) designed and moved to a later milestone (`05`, 1.0 table) |
| M20 | Crises: marauders, the Recusants, endgame crisis in 3 variants with escalation (`07 D287`) | built: M20a (framework) and M20b (marauders) 2026-11-25, M20c (the remnant) 2026-11-26, M20d-1 (the Incursion, the Ravening, escalation) and M20d-2 (the Machine Uprising) 2026-11-28, M20e (crisis UI and AI response) 2026-11-29 |
| SY1 | Robots, synthetics and machine rights (`07 D289`) | built: SY1a (robots) 2026-11-26, SY1b (synthetics) 2026-11-27 |
| M21 | Modding data packs: pack manager, validation UI (see [Modding and data](Design-Modding-and-data)) | partly built: the manifest, load order and merge rules (P2) and the Mods list with switches (2026-12-07) |
| M22 | Full content: techs, institution trees, 300 events, situations, species packs, portraits, music | in progress: 415 techs, 229 of 300 events, 6 of 10 situations, the soundtrack |
| M23 | 1.0 release: balance, performance (stress year ≤ 15 s), accessibility, itch.io and Steam-ready build | designed |

**Systems added since the MVP list** (merge dates from `git log main`):

| Work | One line | State |
|---|---|---|
| RB0, RB2, RB3a | The AI robustness pass (`docs/28`, `07 D316`): the probe suite, solvency with its churn guard, the sparring bot | built 2026-12-04 to 2026-12-07; RB1's treaty weights missed their judge and are parked, its previews for the player are built |
| RR1, RR2 | One research pool over six slots; knowledge and implementation (`07 D314`, `docs/26`) | built 2026-12-03 and 2026-12-05 (save 73); RR3 designed |
| SC1, SC2 | The scale of money and people (`07 D313`, `docs/27`) | built 2026-12-03; SC3 and SC4 designed |
| SP1a, SP1b, SP1d | The peoples, the species creator, the persona's own people (`07 D285`) | built 2026-12-04 and 2026-12-05 (save 76); SP1c, the home sites and the places for the event chains, built after them, its texts the owner's |
| SP1 (specialist ships) | The Tug tows, the Explorer scouts, Raiders leave wreckage (`docs/40`, `07 D324`) | built 2026-12-21 (save 96) |
| SP2 (the Salvage Ship) | More wreckage where its side holds the field, collected unasked; a lost ship raised one time in four (`docs/40 §2.1`, `07 D342`) | built 2026-12-24 (save 106); its use by AI empires failed its judge (`07 D343`); Boarding and SP3 onward designed |
| GM1, GM-L | The gene pool; leader lifespans and ruler cloning (`07 D286`) | built 2026-12-09 (save 82) and 2026-12-14 (save 85); the rest designed |
| Q1–Q3 | Quality of Life in place of amenities (`07 D317`) | built 2026-12-05 to 2026-12-07 |
| D319 | Replace and upgrade a building in place | built 2026-12-07 to 2026-12-14 |
| TF1a, TF1b, TF1c | Terraforming: world measures, projects, the tab and the AI (`07 D283`) | built 2026-12-04 to 2026-12-14; TF1d designed |
| ST0–ST3, ST5, GC | Real star types and the galactic centre (`docs/29`, `docs/30`) | built 2026-12-09 (save 83) and 2026-12-14 |
| CR0–CR6 | Crew, and four military great works (`docs/32`, `07 D320`) | built 2026-12-13 (save 84) and 2026-12-15 (save 87) |
| GP0–GP6 | Game lengths from 200 to 800 years; the marauders' mid-game return (`docs/33`, `07 D322`) | built 2026-12-14 to 2026-12-16 |
| GC2 | Partisans in conquered colonies (`07 D323`) | built 2026-12-16 (save 88) |
| IN1–IN3 | The Incursion rework: siege answers, decay, salvage, truces (`07 D287`) | built 2026-12-17 (save 90) |
| PR1–PR4, PR6, PR7a | The precursor powers, the Crossing and the Threshold victory, the site threads and codex (`07 D280`) | built 2026-12-05 to 2026-12-15; the rest designed |
| EV0–EV4, TU1, TU2 | Events, archaeology, first-contact encounters; the briefing and first goals; the guided first steps | built 2026-12-05 to 2026-12-21; the persona kits' steps built 2026-12-22 and 23 |
| OR1 to OR6 | The persona's life path and its 32 events; eight empire origins; their screens; AI Origins, on by default in New Game, and the balance checks (`docs/34`) | built 2026-12-21 to 12-23 (saves 92 to 94 and 99); OR2 merged 2026-12-23; the five-year worth check measured 2026-12-25: The Counting House misses, 18 of 21 starts not settled (`docs/34 §7.6`); of the traits four pass, two stand at their line and six don't show in trading (`docs/34 §10.3`) |
| PERF-2, PERF-2b | The performance pass (`07 D300`): the M9 day 15% faster | built 2026-12-07 |
| Exact ledger totals | Upkeep totals kept exactly; freight capacity follows a starbase at once | built 2026-12-23 |
| SP1c, SP1e | The five peoples' home sites, buried until their texts are written; the heirs' event; a human computer empire in a Sandbox (`07 D328`) | built 2026-12-23 |
| The flagship | The player picks the persona's ship, a new rank brings one, a lost fleet starts again; the heaviest warship leads a fleet (`07 D329`, `D330`) | built 2026-12-23 (save 100) |
| Stellar Denial, debt and readiness | Charges that wreck a system's works as an enemy takes it (`07 D325`); debt wears down fleets (`07 D326`) | built 2026-12-23 (save 100) |
| A rare crash | A rounding error in a planet's free jobs could stop the game, in releases 0.3.0 to 0.3.2 too (known fault 65, closed) | mended 2026-12-24 |
| Shared Locks, freight insurance | Allies share Hyperspace Locks (`07 D327`); insurance pays for the freighter | built 2026-12-23 |
| First contracts, happiness | Easier bounties and escorts for a new captain; happiness in whole points | built 2026-12-23 |
| Events by name in saves | Waiting events in saves from 0.3.0 to 0.3.2 load as the right ones | built 2026-12-23 (save 101) |
| Wild space | Finds off the beacon roads, and raiders there from the fifth year (`docs/42`) | built 2026-12-23 |
| Finds near home | A computer empire's science ship picks up lost cargo or a dead beacon near its own systems, one in five years at most (`docs/42`) | built 2026-12-24 |
| Fuel for every fleet | Ports keep a reserve; computer empires in debt keep the refineries their fleets need (`07 D331`, `D332`) | built 2026-12-23 |
| Escort contracts | A freighter to sail beside, one attack on the way, pay when it docks (`docs/43`) | built 2026-12-24 (save 102) |
| War work | An empire at war hires an armed captain for a Blockade, a Raid or a Defend; its enemies answer. The judge's floor of 300 credits a year was missed, so the pay isn't settled. A Raid that pays by the tonne is on `track-st-raid`, judged 2026-12-25. The letter of marque is set aside (`docs/44`) | built 2026-12-24 |
| Sol's small moons | Fourteen more moons at Sol to visit and settle, 21 in all; two hold a deposit. Older saves keep their seven | built 2026-12-24 |
| Fewer incidents for every fleet | Eleven technologies, the Storm Pilots and the Psionic Singularity lower the odds of a hyperspace incident for all of an empire's fleets, by 1 to 6% each; Navigation still for the persona's fleet only (`07 D334`; known fault 38, closed) | built 2026-12-24 (save 103) |
| Worlds' pictures | A small picture of its own globe for every planet, moon and belt in the lists (`docs/41 §9`) | built 2026-12-24 |
| Names over a bright sky | A soft dark plate behind a system's name where the galaxy behind it is bright | built 2026-12-24 |
| Each screen's own place | A screen of the rail opens where you left it; the Log could open empty (known fault 68, closed) | built 2026-12-24 |
| Trade routes, faster | Only the part of a hub's route field behind a changed road is searched again; the same routes | built 2026-12-24 |
| The peoples' bodies | The body list of the five peoples is data, and so are their skins and first head pieces; only New Game's Body page shows any of it (`07 D333`, `D336`) | built 2026-12-24 |
| Starbases in battle | A 3D model that fights: its turrets turn and fire, its shield lights up where it is hit, and it burns and breaks in two (`docs/41`) | built 2026-12-25 |
| Portraits where people serve | Faces on fleets, colonies and starbases, in story windows, for the player's own ruler and for people they know | built 2026-12-25 |
| A faster first start | The main menu no longer waits while the graphics driver prepares the game | built 2026-12-25 |
| Saving in the background | Saves and settings are written beside the picture, and the main menu reads music and saves the same way; not in the web version | built 2026-12-25 |
| Events that hold the map still | While an event waits for an answer, the map behind it takes no clicks and gives no orders; an answered event closes at once, also while paused | built 2026-12-25 |
| The galaxy in depth | On Standard and High the galaxy map has thick, glowing arms when it tilts; Low and the browser keep the flat painting (`docs/41`) | built 2026-12-25 |
| The galaxy close in | On Standard and High the map's gas comes apart into fine clouds as you zoom in (`docs/23 §UF2b`) | approved 2026-12-25, on `track-an-near` |
| Cities in sunlight | Textured cities, mines and farms on the colony board, with a sun that follows the globe, its shadows and a night with lit windows on Standard and High (`docs/38 §8.4`, `§9.7`) | built 2026-12-24 |
| Fleets with weight | In hyperspace ships turn, lean, speed up and brake like heavy craft, escorts each on their own line; up to 12 ships stand for a fleet (`docs/42 §3.4`) | built 2026-12-24 |
| One set of samples | The 3D views share their smooth-edge samples; after a tour of all views the game holds 914 MB of graphics memory instead of 1,428, and 1,171 if the character creator opens straight after a battle (`08 §1`) | built 2026-12-24 |
| Clouds with depth | Hyperspace's clouds as a moving volume on Standard and High, with storms lit from inside and forked lightning; a Soft Lightning setting. Low and the browser keep painted layers (`docs/42 §3.3`) | built 2026-12-24 |
| Fleets that meet | In hyperspace one passes over the other head-on, and at an angle they swing out and pass side by side (`docs/42`) | built 2026-12-24, side by side approved 2026-12-25 |
| Mars and Sol's distances | Mars from NASA's measured heights; the panels of Sol's planets give their measured distances, while the map keeps its orbits evenly spaced | built 2026-12-24 |
| Names that wait | Where two star names would cross, the less important one waits for a closer zoom or the pointer (`docs/23 §8`) | built 2026-12-24 |
| Contracts in the Log | The Log names the contract, the empire and the pay | built 2026-12-24 |
| Events that fit | Events keep to places and times that suit them, and explain the game's own words | built 2026-12-24 |
| Research estimates | A technology's days left stay true after a gift of research | built 2026-12-24 |
| No technology twice | A technology that finished on an empire's planning day could be researched and paid for again (known fault 63, closed) | built 2026-12-24 |
| Portraits | Human characters of twenty or more show a generated face wherever they appear; the browser and the other peoples keep the drawn bust (`docs/23`) | built 2026-12-24 |
| Ships in the lists | Small still pictures of each ship's own model in the designer, the Fleets console, the outliner and the Captain page; in the browser only warships have one (`docs/41 §9`) | built 2026-12-24 |
| Engine plumes | Glowing 3D flames that follow the thrust, on Standard and High; in hyperspace long, tapering ones up to the ship's own length, so a fleet reads from far away (`docs/42`) | built 2026-12-24 |
| Four districts | Industrial, generator, gas and crystal districts as textured models, on colonies in the open air (`docs/38 §9`) | built 2026-12-24 |
| Special buildings | Models of their own for 41 kinds of building in three ages (`docs/38 §10`) | built 2026-12-24, each on a saved place (save 107) |
| A sharper Earth | Heights and city lights twice as fine, close up on Standard and High | built 2026-12-24 |
| A body for your own people | New Game mixes one from the five peoples and humans; the figure is grey, and nothing in play shows it (`07 D336`) | the page built 2026-12-24 |
| Trading that pays its way | A captain's cargo moves the price, and an empire's ports in a system share one. A docked Trader could make hundreds of millions without flying (known fault 50, closed; `07 D339`) | built 2026-12-24 (save 105) |
| Leaders keep their people | A leader who joined another empire, by an offer, by defecting or with their whole empire, took that empire's names and years of life (known fault 64, closed); those who changed sides in an older save stay as they are | built 2026-12-24 |
| Families are of one people | Leaders of different peoples whose family names had the same number in their lists counted as kin: they could inherit, claim a throne or seek vengeance for a stranger (known fault 66, closed) | built 2026-12-24 |
| Beacon roads | The player orders and rebuilds them from a starbase; computer empires link their busiest hubs and mend broken roads (`docs/42`) | built 2026-12-22 and 23 |
| The persona's gaps | Fuel, repairs and readiness at foreign ports, survey charts for the Settler, Assign for hired officers | built 2026-12-22 (save 97) |
| Growing settlements | Cities, mines and farms by size and age on the colony board (`docs/38 §9`) | built 2026-12-22 (save 98) |
| Persona traits | Sixteen, up to three a persona (`docs/34 §10`) | built 2026-12-22 |
| X1–X5 | The Expanse and psionics (`07 D281`) | designed |
| AS1–AS5 | The AI strength programme after its arena (`docs/25`, `07 D302`, `D303`) | designed |
| GR0–GR3 | Ground exploration in 3D (`docs/22`, `07 D294`) | designed; after release (the owner, 2026-12-04) |
| Core offloading | Parallel passes through `sim::par` beyond the harness, and the Cores setting (`07 D240`, `D261`) | designed |

### Tracks

From 2026-11-13 the work runs as concurrent tracks, each an implementer session in its own git worktree and its own host folder (`scripts/gate-remote.ps1 -Track <name>`), with benches locked (`07 D49`). The spec session verifies each milestone with its own host run and merges it into `main` itself, never pushing (`07 D49`).

What each track is working on today is on [Status at a glance](Status#tracks). The areas: C has combat, hulls and fleets; T research, game length and the crises; U the interface; AN bodies, stars and the colony board; HS ships and battles in 3D; RS real space and textures; CC the character creator; EV events and the tutorial; ST star types and origins; M and P the economy and the AI's performance; and TF, GM, PR, SP and CR each built the system they are named for. Until 2026-12-03 there were five: P, M, C, T and U.

Rules the tracks share: each track has its own range of decision ids (for example track P's D150–D169, then D260–D279; `07 D169`, `D260`); one build runs per host at a time, under a host-wide mutex that every gate, bench and host-run holds for its whole run (the spec session, 2026-11-29, `scripts/gate-remote.ps1`); `gate-remote -Bench` also runs smoke and balance, so no track merges an expansion regression (`07 D86`). A second host has been in use since 2026-11-25; plain gates have gone to it since 2026-12-21, and benches to the first host. Track T's `-Quick` line for the repository's `CLAUDE.md` waits for the owner, since that file is hers (`DESIGN.md`, 2026-11-29).

### Releases

| Release | What happened | Source |
|---|---|---|
| **0.1.0 prepared** | 2026-11-19: the version in Cargo, `scripts/package.ps1` building the Windows zip (8.0 MB, with CREDITS, CHANGELOG, licences and THIRD-PARTY for 528 crates) and the web zip (5.8 MB) on the host; not published | `07 D263`, `00-status` |
| **0.1.0 published privately** | 2026-11-19, on the owner's go: tag `v0.1.0` at `3c9094a`; a GitHub release in the private repository with the Windows zip (8.1 MB) and the web zip (5.9 MB), MIT `LICENSE` in both; the web build deployed to the tester room (sereneblossom.gay/tester, invite code only) | `00-status`, `07 D264` |
| **0.1.0 rebuilt in place** | 2026-11-20: no testers yet, so 0.1.0 was rebuilt from `main` with the same version rather than cut as 0.1.1; the tag moved, the zips were replaced and the tester room redeployed. Saves from the 19 November build load in it | `DESIGN.md`, `docs/release/0.1.0-notes.md` |
| **0.2.0 deployed** | 2026-11-23, on the owner's yes: annotated tag `v0.2.0` on `3230cac` (main `275247d` plus the version bump, so without M17b, M17c, M18a, T1 or M17d); the private GitHub release with Windows, web and Linux zips; the tester room updated. Notes approved 2026-11-22. Saves from 0.1.0 load in it | `00-status`, `docs/release/0.2.0-notes.md` |
| **0.3.0** | 2026-12-17: the private GitHub release, after its release gate. The web build did not go to the tester room | `00-status`, `CHANGELOG.md` |
| **0.3.1** | 2026-12-17: the Incursion rework, hull balance and AI navies | `CHANGELOG.md` |
| **0.3.2** | 2026-12-17: the logo on the window, the installer and the shortcuts. The latest release | `CHANGELOG.md`, the GitHub releases |
| **0.3.3** | 2026-12-18: the soundtrack; built on the owner's word without a gate, not published | `00-status` |
| **0.3.4** | 2026-12-21: `main` today; its gate also covers 0.3.3. Not packaged | `00-status` |

**0.1.0's content** (`docs/release/0.1.0-notes.md`): galaxies Tiny to Huge with up to 24 AI empires and a Sol start; hex colonies; pops by species and stratum; physical markets, hubs, freight and piracy; ship design, fleets, a resolver with an optional tactical view, armies and invasions; wars, treaties and commercial pacts; politics and notables (from the 2026-11-20 rebuild); domination and end-year score victories; saves, autosaves, export and import; mods over the JSON content.

**0.2.0's additions** (`docs/release/0.2.0-notes.md`): rebellion and civil war; the Commander and Leader starts in an AI-run empire; intrigue and lords; trade fleets with insurance; colony pacing with civil upkeep; food supply and food buffers; AI improvements; trade routing speed-ups. Known issue: Huge at the design scale runs about 3.0 s a game year with 99 days in 100 under 9.4 ms. Until 1.0, a new minor version may break saves.

### Distribution

| Aspect | Current rule | Source |
|---|---|---|
| Target platforms | Native primary, though the web is the goal; since 2026-11-18 the native client is the real target and the web build an optimisation showcase that stays single-threaded | `07 D18`, `D240` |
| Storefront | The sereneblossom.gay storefront | `07 D9` |
| Repository | Private GitHub repository `magna-dominia-astralia` (renamed on 2026-11-24 from `magnum-dominium-astrale`) | `07 D10`, `DESIGN.md` |
| Testing room | The web build in the invite-only tester room at sereneblossom.gay/tester | `00-status` |
| Windows | x64 zip and a per-user Inno Setup installer from `scripts/package.ps1` on the host (since 2026-12-07); unsigned, so SmartScreen asks once | `07 D270`, `03 §9` |
| Linux | x86-64 zip from the release workflow, with `libasound2-dev`; built, not tested | `07 D270` |
| macOS | Out of the release matrix for 0.1.x: it needs a Mac to test and sign | `07 D270` |
| Web | `trunk build --release`; PWA manifest and a network-first offline service worker; IndexedDB saves | `03 §9`, `07 D152` |
| Licence | MIT for the code; assets keep their own licences (CC0 and those in `CREDITS.md`) | `07 D264` |
| Later channels | itch.io as a 1.0 addition; Steam post-1.0 | `03 §9`, `SPEC.md §4` |
| Version shown | `CARGO_PKG_VERSION` in the main menu; saves record it | `03 §9` |

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Spec confirmed for M0 | The owner confirmed D18-A and D8-A and accepted every other recommended option | 2026-11-01 | `07` top, `00-status` |
| Name | Magnum Dominium Astrale (`D1`), then renamed Magna Dominia Astralia | 2026-11-13; renamed 2026-11-16 | `07 D1`, `D233`, `DESIGN.md` |
| Distribution | The sereneblossom.gay storefront. Replaced `D9`'s first recommendation (GitHub Releases plus Cloudflare Pages) | 2026-11-13 | `07 D9` |
| Concurrent tracks | P, M and C after M8c, each in its own worktree; the spec session merges, never pushes | 2026-11-13 | `07 D49` |
| Build then test | The owner tests at the end; implementer sessions do not block on per-milestone play-tests | 2026-11-03 onward | `00-status` passes ("the owner tests at the end") |
| Autonomous MVP drive | The spec session drives toward the MVP in a loop, logging every ambiguous call in `DESIGN.md` for review | 2026-11-14 | `DESIGN.md` |
| Presentation timing | Finish the MVP, then the presentation pass | 2026-11-16 | `07 D231` call 13 |
| Huge judged at the design scale | 3 s a year and 12 ms at ≈ 450–1,000 colonies | 2026-11-18 | `07 D239` |
| Licence | MIT | 2026-11-19 | `07 D264` |
| 0.1.0 in place | Rebuilt as 0.1.0 rather than 0.1.1 while no testers exist | 2026-11-19 | `DESIGN.md` |
| Release workflow | Windows only from the host's `package.ps1`; macOS out for 0.1.x; Linux fixed and shipped untested; a real Windows installer "at some point" | 2026-11-20 | `07 D270` |
| Tech tree rework | Open tree of about 400 techs, built by track T in T1–T5 | 2026-11-21 | `07 D278` |
| UI pass moved up | A new track U builds the UI/UX pass ahead of the MVP, reversing `D231` call 13 | 2026-11-28 | `07 D296` |
| Combat rework order | CW0 → CW1 → H2 → CW2–CW6 on track C after D290 | 2026-11-28 | `07 D298` |
| PERF-2 timing | A performance and code-shortening pass waits until the systems are final | 2026-11-28 | `07 D300` |
| AI strength | Competence-first difficulty; the AI strength programme scoped in `docs/25`, built after CW6 with AS0 on the first free track | 2026-11-29 | `07 D302`, `D303` |
| Economy AI | Track P after AS0 and D307, with K-pace first; AS5's economy part moved ahead of CW6 | 2026-12-01 | `07 D308` |
| Research rework | Disciplines, six slots, knowledge and implementation, to track T; scoped in `docs/26` with the owner's four calls (merge `52a98f8c`) | 2026-12-02 | `07 D314` |

## Not yet built or still open

- **M14's open boxes:** three external testers completing a game to year 100 without a blocking bug, at least one on the web; the web build deployed to production, and save export and import checked on Chrome, Firefox and Safari (owner-manual) (`05 M14`).
- **Storefront mechanics** (builds, licence keys, web hosting) for `D9`, and **code signing**, which costs money (`07 D270`): the owner's calls.
- **macOS build:** out until there is a Mac to test and sign on (`07 D270`).
- **Designed 1.0 milestones:** M18d (federation laws), M18e (intel), M19b (ascension paths), M21 to M23.
- **Parts of started systems:** every row above marked designed or in progress.
- **Carried bench rows:** the war-storm day (GitHub issue 2) and the AI plan row (issue 3). [Performance](Engineering-Performance) has the figures.

## Discrepancies noted

- **0.1.0's platforms.** `00-status` records the 2026-11-19 publication with the Windows and web zips only ("No Linux build yet (the host's WSL has no Rust toolchain)"), while `docs/release/0.1.0-notes.md` lists a Linux zip "built by GitHub Actions and not tested". The notes also describe a 2026-11-20 in-place rebuild, and `07 D270` (2026-11-20) fixed the Linux workflow, so the Linux zip may date from the rebuild; the sources do not say.
- **What "0.2" means.** `18 §3.6` still describes the presentation pass as "0.2, the milestones below" under the owner's 2026-11-16 timing call (`07 D231` call 13). Release 0.2.0 shipped gameplay work and none of the presentation milestones, and `07 D296` (2026-11-28) reversed call 13, moving the pass ahead of the MVP on track U.
- **M12c's phases.** The merge of 2026-11-28 is named "M12c phase 2", and `05` has no M12c section; the sources read do not say what phase 1 was or whether it was merged.

## Sources

- SPEC.md, scope tiers
- CHANGELOG.md, README.md
- 05 Milestones, 1.0 milestones
- 00 Status
- DESIGN tracker
- 03 Tech stack: CI, distribution
- 18 Presentation and UI: milestones
- 07 Decisions: `D1`, `D9`, `D10`, `D18`, `D49`, `D70`, `D73`, `D231`, `D233`, `D239`, `D240`, `D263`, `D264`, `D270`, `D275`, `D277`, `D278`, `D279`, `D280`–`D310`, `D313`, `D314`
- 22 Ground 3D scope, 23 UX pass, 24 Combat rework, 25 AI strength
- Daily summary 2026-11-30, 2026-12-01
- `git log --first-parent main` (merge commits since 2026-11-23), `git tag`, the GitHub releases
- Release notes 0.1.0, 0.2.0; `docs/release/README.txt`
- `scripts/gate-remote.ps1`

## Related pages

- [Status at a glance](Status)
- [Overview](Overview)
- [Architecture and performance](Design-Architecture-and-performance)
- [Modding and data](Design-Modding-and-data)
- [Presentation and UI](Design-Presentation-and-ui)
- [Time and modes](Design-Time-and-modes)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Starbases](Design-Starbases)
- [Megastructures](Design-Megastructures)
- [Progression](Design-Progression)
- [Factions and characters](Design-Factions-and-characters)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Trade and logistics](Design-Trade-and-logistics)
- [Events and crises](Design-Events-and-crises)
- [AI and victory](Design-Ai-and-victory)
