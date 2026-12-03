# Roadmap and status

**Status:** in progress, as of 2026-12-02. The MVP milestones are built and M14 (MVP release 0.1) still has two open boxes. Between 2026-11-23 and 2026-12-01 the tech tree rework (T1–T5c), the great works expansion (O1–O6b), crises (M20a–e), ethics and civics (M15a–d), robots and synthetics (SY1a–b), starbase stations (ST1) and the first phases of the UI pass (R1, A1, U1, R2, UF1–UF3) were merged into `main`. Releases 0.1.0 and 0.2.0 are published privately; no later release exists.

This page is the build plan of Magna Dominia Astralia: what belongs to the MVP, 1.0 and later; every milestone with one line and its state; how the work is split across concurrent tracks; and what has been released and where. The game is built milestone by milestone by implementer sessions working from the spec, each milestone gated on the test host before the spec session merges it into `main`.

## How it works

### Scope tiers

From `SPEC.md §4`:

| Tier | Definition | Contents (summary, as written in `SPEC.md`) |
|---|---|---|
| **MVP** | A complete, winnable vertical slice an outside tester can play for 2–3 hours, natively or in a browser | galaxy generation with templated home systems, a pre-FTL opening with domes, habitats and in-system logistics, exploration, colonies, pops and jobs, 10 commodities with per-market prices and goods in transit, hub trade routes, piracy, planet surfaces with auto-expeditions (lite), tech (≈ 60), 3 tradition trees, ships, fleets and abstract combat, 8 AI empires, basic diplomacy and war, leaders, both time modes, save and load, score victory |
| **1.0** | Full feature set in this spec | full tech (≈ 250) and tradition set, full surface feature events and terraforming, factions and ethics drift, situations and crises, federations, trade fleets and tariffs, Galactic Exchange, megastructures, ascension, endgame crisis, modding via data packs |
| **Post-1.0** | Out of scope but the architecture must not preclude it | lockstep multiplayer, scripted mods (WASM or Lua), mobile layout, Steam release of the native build |

Later decisions moved items between tiers or past the `SPEC.md` numbers:

- **Commodities:** 17, from E1's resource model (`07 D73`; `D4` deferred the count to E1).
- **Techs:** an open tree of about 400 techs in eight tiers; 399 in T1's content (`07 D278`, `05 T`).
- **Megastructures:** kilo, mega and giga tiers in MVP (`07 D70`), built in S1 and S2.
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
| M14 | MVP release 0.1: front end, UI pass, audio, packaging, balance and performance passes, smoke | in progress: balance, budget and smoke boxes ticked; external testers and the production web deploy open (unchanged as of 2026-12-02) |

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
| CW3–CW6 | Weapon roster, tier curve, calibration to ±5 / ±10 (`07 D298`) | designed |
| H2a | Escort groundwork: clamps, `escortCap`, represented-ship counts (`07 D288`; save v55) | built 2026-11-30 |
| H2b | Escorts in combat: the resolver's escort layer, the tactical expand and fold-back | built 2026-12-01 |
| H2c | AI carriers, the Integrated Escorts research, `Ships::refit` (save v59) | built 2026-12-01 |
| H2d, H2e | The AI's capital lean and consolidation; the designer and fleet-manager UI | designed (`05 H2`) |
| D305 | The galaxy's shape: a measured Milky Way for Sol starts, sharper spiral arms | built 2026-11-30; Elliptical central density 2026-12-01 |
| D307 | Job priorities set by the player (four levels, empire-wide with colony overrides; save v56), then the UI controls on track U | built 2026-12-01 (both) |
| D282 I1+I3 | Institutions replace traditions: twelve trees, capacity breakpoints, the office rule (save v58) | built 2026-12-01; I2a built 2026-12-02 (save v60); I2b–I5 designed |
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
| R3b | Hull shapes (Line, Lance, Wedge) and paint per design (`07 D312`) | in progress |
| U2a–U2c, UL, RS, R3, CC, U3, UF4 | The rest of track U's order (`07 D296`): U2a–U2c as the layout work after UF3 (`07 D309`), RS as real space, CC as the live 3D character creator, UF4's pictures as Blender renders (`07 D304`) | designed (`docs/23 §8`) |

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
| M20 | Crises: marauders, the awakened remnant, endgame crisis in 3 variants with escalation (`07 D287`) | built: M20a (framework) and M20b (marauders) 2026-11-25, M20c (the remnant) 2026-11-26, M20d-1 (the Incursion, the Star Eaters, escalation) and M20d-2 (the Machine Uprising) 2026-11-28, M20e (crisis UI and AI response) 2026-11-29 |
| SY1 | Robots, synthetics and machine rights (`07 D289`) | built: SY1a (robots) 2026-11-26, SY1b (synthetics) 2026-11-27 |
| M21 | Modding data packs: pack manager, validation UI (see [Modding and data](Design-Modding-and-data)) | designed |
| M22 | Full content: techs, traditions, 300 events, situations, species packs, portraits, music | designed |
| M23 | 1.0 release: balance, performance (stress year ≤ 15 s), accessibility, itch.io and Steam-ready build | designed |

**Other designed work, not yet placed or started:**

| Work | One line | Source |
|---|---|---|
| The economy AI | Balance energy construction, materials, goods production and trade; job priorities set ahead of projected shortages by a forecast once per plan. Track P, after K-pace | `07 D308` |
| Institutions I2–I5 | The trees' remaining effects, then a re-tune of the tier thresholds and the tree-share row (I5) | `07 D282`, `DESIGN.md` |
| AI strength programme AS1–AS5 | Loss audit, upgrades, exploit bots, the difficulty rework with presets and sliders; after CW6, with AS5's economy part moved ahead | `docs/25`, `07 D302`, `D303`, `D308` |
| PERF-2 | A performance and code-shortening pass once the systems are final | `07 D300` |
| Research rework | Disciplines in place of physics, society and engineering; six free slots plus slots from administrative capacity; knowledge and implementation. Scoped 2026-12-02 for track T | `07 D314`, `docs/26` |
| Scale of money, resources and people | Faction amounts displayed × 100,000, personal money on its own scale, a developed world about 100 billion people. Scope first (`docs/27`), no build yet (2026-12-02, on `main` only) | `07 D313` |
| 3D ground exploration (GR0–GR3) | A 3D diorama over the hex sim, then real-time ground battles; after R2, GR3 after CC | `docs/22`, `07 D294`, `D296` |
| Precursor powers (PR1–PR9) | The Concord remnant, the Automata, the Elder work and the Ascendancy victory | `07 D280`, `docs/21` |
| The Expanse (X1–X5) | Psionic energy, the utilization meter, the Manifestation | `07 D281` |
| Genemodding (GM1–GM4) | The gene pool and the Biological path; GM4 with M19b | `07 D286` |
| Peoples (SP1a–SP1d) | Five core peoples and humanity, a species creator, Lore and Sandbox galaxies | `07 D285` |
| Terraforming (TF1) | Handed from M19 to `docs/17`'s TF1 | `07 D283` |
| Core offloading phases | Parallel passes through `sim::par` beyond the harness, and the Cores setting | `07 D169`, `D240`, `D261` |
| Windows installer | Inno Setup, per-user, unsigned at first | `07 D270` |

### Tracks

From 2026-11-13 the work runs as concurrent tracks, each an implementer session in its own git worktree and its own host folder (`scripts/gate-remote.ps1 -Track <name>`), with benches locked (`07 D49`). The spec session verifies each milestone with its own host run and merges it into `main` itself, never pushing (`07 D49`).

| Track | Branch | Work merged (from `00-status`, `DESIGN.md`, `git log main`) | As of 2026-12-02 (daily 2026-12-01, branch tips) |
|---|---|---|---|
| **P** | `track-p` | P2's foundation, P1, the rest of P2; S1, S2, M11, M13, the economy balance pass, M14's front end, performance passes (`sim::par`, the war-storm bench, P-REL, P-DISP) and the 0.1.0 and 0.2.0 packaging. From 2026-11-23: P-CMD, P-DELIV, PERF-D, the great works O1–O6b, AS0 (2026-12-01) | K-pace (Type II for AI empires), 2026-12-02; now the AI's price fix (what new jobs make and draw was read at a thirtieth); `07 D308` pauses: step 0 was dropped, and its forecast failed its own test on 2026-12-02 (right 5.5% of the time against the 50% set beforehand) and was dropped |
| **M** | `track-m` | M9 → E1 → M10 → M12a → M12b; economic victory, the balance boxes, the soak; the AI economic model; M17a–d; M19a. From 2026-11-23: M19c, ST1, M20a–e, SY1a–b, M12c phase 2, M15a–d, D305 and the Elliptical change, B', D307, D282 I1+I3 (2026-12-01) | I2a (2026-12-02); next are SC2 and I2b (the colony-cargo fix, accepted by the owner on 2026-12-02, waits for its gate) |
| **C** | `track-c` | C1 → C2 → H1 → G2 → G3 → G4 → GC1 → F1; M14's release checks; HP1; FC1–FC4; M16; M18a. From 2026-11-23: M18b, M18c, the AI debt stack, the D290 navy scale-up, D290b, D290c, CW0, CW1, the war-time route refresh, H2a–c, the calibration's duel-world pin (2026-12-01), CW2 (2026-12-02) | the pirate raider loop, then CW3's weapon roster with track T |
| **T** | `track-t` and phase branches | The tech tree rework T1–T5c (2026-11-23 to 2026-11-27), the MTTH hash fix, D292's great-work names | Scoped the research rework on 2026-12-02 (`07 D314`, `docs/26`, merged to `main` as docs); `track-t-gate-strings` (count-gate hint strings and a datacheck rule, dated 2026-12-02) is not merged |
| **U** | `track-u` | From 2026-11-28 (`07 D296`): R1 and A1, U1, R2 (three parts), UF1, UF2, UF2b, the D307 controls, UF3, UF2c (2026-12-01), R3a (2026-12-02) | R3b (`07 D312`), then SC1 (`07 D313`); `07 D309` names U2a–U2c as the work after UF3 |
| **Gates and benches** | `track-t-gates` | The faster host gates (gate profile, warm the second test host targets, `-Quick`, the `07 D107` restamp fix, one build per host), merged 2026-11-29 | The sources read do not record later work on this track |

Rules the tracks share: each track has its own range of decision ids (for example track P's D150–D169, then D260–D279; `07 D169`, `D260`); one build runs per host at a time, under a host-wide mutex that every gate, bench and host-run holds for its whole run (the spec session, 2026-11-29, `scripts/gate-remote.ps1`); `gate-remote -Bench` also runs smoke and balance, so no track merges an expansion regression (`07 D86`). A second host has been in use since 2026-11-25; since 2026-12-02 it takes overflow only, and gates go to the first host by default (`07 D32`). Track T's `-Quick` line for the repository's `CLAUDE.md` waits for the owner, since that file is hers (`DESIGN.md`, 2026-11-29).

### Releases

| Release | What happened | Source |
|---|---|---|
| **0.1.0 prepared** | 2026-11-19: the version in Cargo, `scripts/package.ps1` building the Windows zip (8.0 MB, with CREDITS, CHANGELOG, licences and THIRD-PARTY for 528 crates) and the web zip (5.8 MB) on the host; not published | `07 D263`, `00-status` |
| **0.1.0 published privately** | 2026-11-19, on the owner's go: tag `v0.1.0` at `3c9094a`; a GitHub release in the private repository with the Windows zip (8.1 MB) and the web zip (5.9 MB), MIT `LICENSE` in both; the web build deployed to the tester room (sereneblossom.gay/tester, invite code only) | `00-status`, `07 D264` |
| **0.1.0 rebuilt in place** | 2026-11-20: no testers yet, so 0.1.0 was rebuilt from `main` with the same version rather than cut as 0.1.1; the tag moved, the zips were replaced and the tester room redeployed. Saves from the 19 November build load in it | `DESIGN.md`, `docs/release/0.1.0-notes.md` |
| **0.2.0 deployed** | 2026-11-23, on the owner's yes: annotated tag `v0.2.0` on `3230cac` (main `275247d` plus the version bump, so without M17b, M17c, M18a, T1 or M17d); the private GitHub release with Windows, web and Linux zips; the tester room updated. Notes approved 2026-11-22. Saves from 0.1.0 load in it | `00-status`, `docs/release/0.2.0-notes.md` |
| **No later release** | As of 2026-12-02 the repository's tags are `v0.1.0` and `v0.2.0`, and `docs/release/` holds notes for those two only. `main` reached save version 59 with H2c on 2026-12-01 | `git tag`, `00-status`, daily 2026-12-01 |

**0.1.0's content** (`docs/release/0.1.0-notes.md`): galaxies Tiny to Huge with up to 24 AI empires and a Sol start; hex colonies; pops by species and stratum; physical markets, hubs, freight and piracy; ship design, fleets, a resolver with an optional tactical view, armies and invasions; wars, treaties and commercial pacts; politics and notables (from the 2026-11-20 rebuild); domination and end-year score victories; saves, autosaves, export and import; mods over the JSON content.

**0.2.0's additions** (`docs/release/0.2.0-notes.md`): rebellion and civil war; the Commander and Leader starts in an AI-run empire; intrigue and lords; trade fleets with insurance; colony pacing with civil upkeep; food supply and food buffers; AI improvements; trade routing speed-ups. Known issue: Huge at the design scale runs about 3.0 s a game year with 99 days in 100 under 9.4 ms. Until 1.0, a new minor version may break saves.

### Distribution

| Aspect | Current rule | Source |
|---|---|---|
| Target platforms | Native primary, though the web is the goal; since 2026-11-18 the native client is the real target and the web build an optimisation showcase that stays single-threaded | `07 D18`, `D240` |
| Storefront | The sereneblossom.gay storefront | `07 D9` |
| Repository | Private GitHub repository `magna-dominia-astralia` (renamed on 2026-11-24 from `magnum-dominium-astrale`) | `07 D10`, `DESIGN.md` |
| Testing room | The web build in the invite-only tester room at sereneblossom.gay/tester | `00-status` |
| Windows | x64 zip and (designed) installer from `scripts/package.ps1` on the host; unsigned, so SmartScreen asks once | `07 D270`, `03 §9` |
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

- **M14's open boxes:** three external testers completing a game to year 100 without a blocking bug, at least one on the web; the web build deployed to production, native binaries on a tagged release, and save export and import checked on Chrome, Firefox and Safari (owner-manual) (`05 M14`).
- **Storefront mechanics** (builds, licence keys, web hosting) for `D9` are an open owner question (`DESIGN.md`).
- **Production web deploy and the tag:** track P prepared the internal half of release prep while the owner decides on the tag, the production web deploy and the order (`DESIGN.md`, 2026-11-19).
- **Windows installer:** designed (`07 D270`), not recorded as built.
- **Code signing:** a separate owner call, because it costs money (`07 D270`).
- **macOS build:** out for 0.1.x (`07 D270`).
- **In progress as of 2026-12-02:** the AI's price fix (track P; `07 D308` paused), the colony-cargo fix (track M; its balance pairs missed their rule, the owner accepted it, gate to come), the pirate raider loop (track C), RR1 (track T), R3b (track U).
- **Designed:** M18d–e, M19b, M21–M23; CW3–CW6; H2d–e; D282 I2b–I5; D308's economy AI; AS1–AS5; PERF-2; the rest of track U's order (U2a–U2c, UL, RS, R3, CC, U3, UF4); the research rework (`07 D314`) and the scale scope (`07 D313`).
- **Designed, not placed on a track:** 3D ground exploration (GR0–GR3), the precursor powers (PR1–PR9), the Expanse (X1–X5), genemodding (GM1–GM4), peoples (SP1a–SP1d), terraforming (TF1).
- **Carried rows** (daily 2026-12-01): D282's tree share (48.8% against 55%), tiers opening early, institutions finishing too fast, all for I5; one mixed-fleet matchup row, inside its bounds since CW2; the M9 daily tick, the planning-day row and the hull balance for PERF-2 and CW3/CW4 (daily 2026-11-30).
- **Open owner questions in the tracker** (`DESIGN.md`): the `07` call sets D34–D36, D38, D40, D42, D46 for review; the Nicoll-Dyson Lance's rules (the Lance was removed by D277 O1 on 2026-11-27); lineage names; whether `CLAUDE.md` should say nine crates; the resolver's structural term (carried by CW6); the storefront's mechanics; `docs/17`'s civic count and the lore bible; the species design; F1's other calls; Starsector-style extra commodities; the great works' and precursors' names and starting values; the robots and synthetics readings; genemodding's readings; the twelve persona origins' names and stories; how the eras sit beside the three Kardashev ages.

## Discrepancies noted

- **Where the MVP ends.** `05`'s preamble says "Order: M0 → M13 is the MVP (release 0.1). M14 → M21 is 1.0", while `05`'s own headings name M14 "MVP release 0.1" and its 1.0 table lists M15–M23.
- **0.1.0's platforms.** `00-status` records the 2026-11-19 publication with the Windows and web zips only ("No Linux build yet (the host's WSL has no Rust toolchain)"), while `docs/release/0.1.0-notes.md` lists a Linux zip "built by GitHub Actions and not tested". The notes also describe a 2026-11-20 in-place rebuild, and `07 D270` (2026-11-20) fixed the Linux workflow, so the Linux zip may date from the rebuild; the sources do not say.
- **Distribution channel.** `07 D9` (owner, 2026-11-13) chose the sereneblossom.gay storefront, while `03 §9` still describes "the web build ... → Cloudflare Pages" and `03 §8` has `main` deploying to production on Cloudflare Pages. Both releases so far are a private GitHub release plus the invite-only tester room.
- **What "0.2" means.** `18 §3.6` still describes the presentation pass as "0.2, the milestones below" under the owner's 2026-11-16 timing call (`07 D231` call 13). Release 0.2.0 shipped gameplay work and none of the presentation milestones, and `07 D296` (2026-11-28) reversed call 13, moving the pass ahead of the MVP on track U.
- **The status doc's header.** `00-status.md`'s first line says "Updated 2026-11-09 (pass 22: M0–M8b delivered ...)", while its body records merges through 2026-12-01.
- **T5b and T5c in `05`.** `05`'s T section leaves the T5b and T5c boxes unticked, while `00-status` and `git log main` record T5b merged on 2026-11-26 and T5c on 2026-11-27.
- **Stale cells in `DESIGN.md`'s Pillars table.** Several rows lag the merges recorded below them in `00-status`: Resource model "designed (E1)" (E1 merged 2026-11-14); Character "designed (M12a, M12b)" (merged 2026-11-15 and 2026-11-16); Diplomacy and war "designed (M10)" (merged 2026-11-14); Starbases "stations designed, milestone not yet placed" (ST1 merged 2026-11-24); Robots and synthetics "designed" (SY1 merged 2026-11-26 and 2026-11-27); Ship progression "designed" (H2a–c merged 2026-11-30 and 2026-12-01); Great works "O4 next on track P" (O4–O6b merged by 2026-11-30); Distribution names the repository `magnum-dominium-astrale` (renamed 2026-11-24).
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
- `git log --oneline main` (merge commits since 2026-11-23), `git tag`, the tips of `track-p`, `track-m`, `track-c`, `track-u` and `track-t-gate-strings`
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
