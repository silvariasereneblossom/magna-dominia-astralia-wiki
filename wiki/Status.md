# Status at a glance

As of 2026-12-04 (17:10 ET), every MVP milestone of Magna Dominia Astralia is built and merged into `main`, and a whole game can be played natively or in a browser; M14 (MVP release 0.1) still waits on external testers and a production web deploy (`05 M14`). The latest release is 0.2.0, deployed privately on 2026-11-23 to a GitHub release and the invite-only tester room (`00-status`). On 2026-12-04 `main` gained real space inside a system (RS1, RS2), terraforming's world measures (TF1a), the peoples with Lore and Sandbox galaxies (SP1a), institutions' I2b, the AI budget fixes with R2's cash reserve switched off, CW3's weapons, the marauders' retreat rule, a galaxy generation fix, a save-loading fix for job keys and four interface merges (U2b and three look-pass merges). The save version is 70 (`00-status`, `git log main`). At 02:35 ET the owner started every unstarted system except 3D ground exploration, so fourteen tracks are working as of 2026-12-04. One question waits on her: terraforming's pace (question 35).

## Systems

States follow `DESIGN.md`'s key: **built** (merged into `main` and verified), **in progress** (on a track, or partly merged), **designed** (specified, not started), **open** (an owner call is pending). `DESIGN.md`'s Pillars table has stale cells; the states below are checked against `00-status`, the change log and `git log main` (see [Roadmap and status](Design-Roadmap-and-status#discrepancies-noted)).

| System | State | What exists as of 2026-12-04 | What is designed and not built | Page |
|---|---|---|---|---|
| Time and modes | built | A daily tick played in real time (RTS) or turn-based (TB) over one deterministic sim; the clock pauses in the player's battles (`01 §1`). | Nothing recorded in the sources read. | [Time and modes](Design-Time-and-modes) |
| Galaxy and hyperspace | built | No hyperlanes: a hyperspace grid with monthly weather, corridors, warp and Gateways (M8c, 2026-11-13). Sol starts use a measured Milky Way and spirals have sharper arms (`07 D305`, 2026-11-30); Ellipticals are densest at the core (2026-12-01). A home with no system in range no longer panics generation (seed 1934, 2026-12-04). | A fix for Elliptical home systems landing on the sparse rim (daily 2026-12-01). | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| Deep space | built | Depth from charted space, attrition, encounters, caches and deep outposts (M8c, `07 D45`). | Nothing recorded in the sources read. | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| Starts | built | The standard origin and the Sol start (M9), with Sol on the Milky Way's Orion Spur (`07 D305`); an Origin picker on the new-game screen (2026-12-01); Lore and Sandbox galaxies, Lore the default, with a galaxy mode row on New Game (SP1a, 2026-12-04). | The later peoples phases, SP1b–SP1d (`07 D285`). | [Starts and exploration](Design-Starts-and-exploration) |
| Colonies and surfaces | in progress | Hex surfaces with placed districts, domes, habitats and starbase colonies; job priorities (`07 D307`, 2026-12-01); terraforming's four world measures (TF1a, 2026-12-04, save 69) and its projects at the century pace, with Sol's real measures at the Sol start (TF1b, 2026-12-08, save 80). | Terraforming's later phases, TF1c–TF1d (`07 D283`). | [Colonies and surfaces](Design-Colonies-and-surfaces) |
| Quality of Life | in progress | Amenities reimagined as Quality of Life (Q1, Q2, 2026-12-05, save 77; Q3, the face in every string and hover, 2026-12-07): an easy floor, then three tiers whose need grows faster than population, each raising happiness, output and migration pull; the governor and the AI build for the next tier. | Q3, the strings, panel row and map card (`07 D317`). | [Pops and society](Design-Pops-and-society) |
| Starbases | built | Starbases as small colonies in eight sizes (M8b) and stations of sections (ST1, `07 D284`, 2026-11-24). | Nothing recorded beyond ST1's numbers, which are in `D284` for review. | [Starbases](Design-Starbases) |
| Physical logistics | built | Every construction draws from its own system; imports move through the trade network (M8b, `07 D39`). | Nothing recorded in the sources read. | [Trade and logistics](Design-Trade-and-logistics) |
| Resource model | built | 17 commodities with energy backing the currency (E1, 2026-11-14). | The scale of money, resources and people (`07 D313`): SC1 and SC2 built 2026-12-03; SC3 and SC4 to come. | [Economy and resources](Design-Economy-and-resources) |
| Economy and AI governance | in progress | The supply-aware governor and AI budget (M9, `07 D237`); job priorities (`07 D307`); the AI's price fix and the governors' 30-day stock-cover rule (2026-12-03); the AI budget fixes and R2's cash reserve, merged with its switch off so play does not change (2026-12-04, `07 D308`). the AI solvency step RB2 (`docs/28 §3`), merged 2026-12-05 with the owner's acceptance of its four y300 misses (question 29, A). | The churn guard and work on drift follow as their own steps. | [Economy and resources](Design-Economy-and-resources) |
| Markets and trade | built | Per-colony markets, hub-and-spoke trade on hyperspace routes, piracy by region; trade fleets, subsidies, the Galactic Exchange and smuggling (M17); piracy at scale (P-DELIV, `07 D291`, 2026-11-26); the dispatch rework (PERF-D, 2026-11-27). | Nothing recorded in the sources read. | [Trade and logistics](Design-Trade-and-logistics) |
| Ships and fleets | built | H1's hull catalogue on six classes and lineages; the fleet hierarchy (2026-11-14); in-place refits (`Ships::refit`, H2c, 2026-12-01); CW3's weapons (CW3a–CW3c, 2026-12-04, `07 D298`); CW4's tier 1–7 weapons (CW4a, CW4b, 2026-12-04); an intercepted unarmed fleet drops its order instead of looping, and a founding fails rival colonise orders on its target, each said in the feed (2026-12-05); CW5a's in-place refits to a design's successor at own yards (2026-12-05, save 75). | CW5's doctrine (`docs/24`). | [Ships and fleets](Design-Ships-and-fleets) |
| Ship progression (escorts) | in progress | Escorts in clamps (H2a, 2026-11-30), in combat (H2b, 2026-12-01), AI carriers and the Integrated Escorts research (H2c, 2026-12-01) (`07 D288`). | H2d (the AI's capital lean and consolidation) and H2e (the designer and fleet-manager UI). | [Ships and fleets](Design-Ships-and-fleets) |
| Combat | in progress | One tactical engine (C1, C2) and a calibrated resolver; the rework's probes (CW0, 2026-11-28), damage model (CW1, 2026-11-30) and statuses and synergy (CW2, 2026-12-02); CW3a+b (save 67) and CW3c, the weapon roster as CW3 built it (2026-12-04), with three calibrate matchups carried to CW6; CW4a, 17 tier 1–2 weapons, merged 2026-12-04 evening (its AI-plan row passing on the planning day, +0.16%); CW4b, the tier 3–7 weapons, merged late on 2026-12-04 (both timed rows passing). | CW5 and CW6 (`docs/24`, `07 D298`). | [Combat](Design-Combat) |
| Great works (Opera Astralia) | built | S1 and S2; the Dyson Swarm and Sphere (T5b); `07 D277`'s phases O1–O6b, merged 2026-11-27 to 2026-11-30, including restoration, capture and the AI and UI sides. | The precursor works with the precursor powers; the weapons' numbers and the names wait for the owner. | [Megastructures](Design-Megastructures) |
| Robots and synthetics | built | Robots (SY1a, 2026-11-26) and synthetics with four rights grades (SY1b, 2026-11-27) (`07 D289`). | The Synthetic path's projects. | [Pops and society](Design-Pops-and-society) |
| Genemodding | in progress | GM1, the gene pool and its upkeep (2026-12-09, save 82). | The Biological path, GM2–GM4 (`07 D286`). | [Civilisations and species](Design-Civilisations-and-species) |
| Peoples | in progress | SP1a (2026-12-04, save 70): Lore and Sandbox galaxies, five placeholder core peoples with their traits and home climates, and the Sandbox story switch (`07 D285`). SP1b, the species creator (the player's own peoples, saved and reusable), and SP1d, the persona's own stateless people with birthrights (save 76), merged 2026-12-05. | SP1c after track PR's site registry; the persona's hosts exclude its own empire (a follow-up). The owner writes the peoples themselves. | [Civilisations and species](Design-Civilisations-and-species) |
| Precursor powers | in progress | M20c's remnant crisis, a sealed system that wakes (2026-11-26). PR1 and PR2 merged on 2026-12-05: the Recusants as an empire behind their seal (PR1a, PR1b) and the Automata as a power with the First Foundry (PR2). | PR3, the Crossing; the Concord remnant, the Elder work and the Ascendancy victory, PR1–PR9 (`07 D280`, `docs/21`); PR5 and PR9 are track X's. | [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| The Expanse and psionics | in progress | Nothing merged. Track X started on 2026-12-04 with its plan accepted. | Psionic energy, the five-step meter and the Manifestation, X1–X5 (`07 D281`); X's twelve techs after RR2 merges. | [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| Technology | in progress | An open tree of 404 techs with insight, diffusion and Kardashev gates (T1–T5c, `07 D278`); RR1, one research pool over six slots (2026-12-03, `07 D314`, save 65). RR2, implementation (a tech that opens something needs a ship-class bill before use), merged 2026-12-05 (save 73). | RR3 (spread and the Openness policy); the exploitation ladder (DESIGN, 2026-12-04). | [Progression](Design-Progression) |
| Institutions, ethics and civics | in progress | Institutions replacing traditions, I1+I3 (`07 D282`, 2026-12-01), I2a (2026-12-02) and I2b (2026-12-04, save 66); ethics drift and 30 civics (M15a–c, `07 D301`, 2026-11-29 and 2026-11-30). | The rest of I2, then I4 and I5. | [Progression](Design-Progression) |
| Character | built | The persona (M12a, M12b), employee modes (M16), the force-multiplier phase (M12c phase 2, 2026-11-28) and twelve placeholder origins (M15d, 2026-12-01). | The live 3D character creator on track CC (CC0–CC7, `07 D296`); CC1, its first phase, merged 2026-12-08; CC2 next. | [Factions and characters](Design-Factions-and-characters) |
| Politics and factions | built | Parties, blocs, notables, civil-war sides, intrigue and lords (FC1–FC4, 2026-11-19 to 2026-11-22). New players, Sol starts included, default to democracy (Democratic with Meritocracy and Parliamentary System, merged 2026-12-05); a starting civic the authority or drawn ethics forbid is dropped with a notice (2026-12-05). | Nothing recorded in the sources read. | [Factions and characters](Design-Factions-and-characters) |
| Diplomacy and war | in progress | Diplomacy and war (M10); pacts, vassals and federations (M18a–c, 2026-11-23 and 2026-11-24); a war declared mid-flight reruns hyperspace routes (2026-11-30); treaties ended by vassal terms carry no blame (2026-12-03, `07 D279`); a war's consequences previewed before it is declared, with the opinion of you broken down (RB1-ui, 2026-12-05). | M18d (laws) and M18e (intel). | [Diplomacy and war](Design-Diplomacy-and-war) |
| Crises | built | Marauders, the remnant, the Incursion, the Ravening and the Machine Uprising with escalation, a crisis panel and AI response (M20a–e, 2026-11-25 to 2026-11-29, `07 D287`). Beaten marauder fleets retreat by `07 D315`'s rule (2026-12-04). In an all-AI galaxy the Incursion ends every AI empire; on 2026-12-03 the owner chose for the AI only to hold out while the player closes the portals; written, not compiled. | The Otherworlders and the Manifestation with the precursor and Expanse phases. | [Events and crises](Design-Events-and-crises) |
| AI empires | in progress | AI empires and headless balance (M9); the AI strength arena, 32 reason codes and a baseline audit (AS0, 2026-12-01); the AI robustness pass's calls (`07 D316`, `docs/28`, 2026-12-03); RB0, its probe suite (`tools probe --shadow`, ablation, metamorphic tests), merged 2026-12-04 evening. | RB1 is parked for a read-only probe of its growth cost (question 36, A). RB2 merged 2026-12-05; its churn-guard pair runs next. RB3a's sparring bot keeps its bar of top two in 16 of 32 (question 27, A). Then AS1–AS5 and competence-first difficulty (`docs/25`, `07 D302`, `D303`). | [AI and victory](Design-Ai-and-victory) |
| Interstellar travel view | in progress | The flight view of the persona's fleet in hyperspace (F1, 2026-11-15); RS1, the persona's position in a system (save 68), RS2, real space inside a system for the player's flagship (2026-12-04), and RS3a+RS3b, the acts in real space (Follow, Attack, Dock, Scan, Hail, Salvage, Visit) with 3D hulls (2026-12-07); HS1, 3D hyperspace's flight view with 3D hulls and volumes (2026-12-04 evening). | O1–O3 and RS4, after ST0 (`docs/23 §4`); HS2–HS5 (`docs/23 §4.1`); how close the 3D flight view frames the fleet is an open call. | [Flight view](Design-Flight-view) |
| Ground combat | built | A daily front across the colony's hex surface (GC1, 2026-11-14). | Nothing recorded in the sources read. | [Ground combat](Design-Ground-combat) |
| Star types | in progress | ST0 to ST3 and the galactic centre, merged on 2026-12-09 (`dcb41449`, save 83): twenty-one real star classes with sourced figures and a Curated or Realistic mix, planets placed by flux in five bands, companions in place of the binary class, Sol's real neighbours on a Sol start (ST0); the star's habitability terms, station deliveries, battle shields, five star events and first-survey insight at 10 hundredths (ST1); the works sited by light, brightest star first (ST2); the map legend and the star's breakdowns (ST3); Sagittarius A* at the Milky Way's centre (GC). | ST4, the looks (`docs/29 §5.5`, with track AN). Type II comes before its 200-240 window on `main` itself (median year 186 over eight seeds), a game-wide question with the owner. | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| Ground exploration in 3D | designed | Nothing built. | A 3D diorama over the hex sim, then real-time ground battles, GR0–GR3 (`07 D294`, `docs/22`). It waits for after release (the owner, 2026-12-04). | [Ground exploration](Design-Ground-exploration) |
| UI | in progress | The Astrolabe theme (U1), layers as lenses and the 2.5D camera (R2), game feel, panel material, the painted galaxy and console heroes (UF1–UF3), ships as 3D models (R3a, R3b), PL1a and PL1b (2026-11-28 to 2026-12-03). On 2026-12-04: U2b, the remaining consoles, and the look pass in three merges (the kit, words in Title Case, names from the strings, the planet banner, the Captain's tabs, the owner's credit chip, the top bar's commodity stocks and a brevity pass over about 700 strings); on 2026-12-05 the control skin on look B (the game's own keys, dropdowns, bars and heading plates), placeholder busts and the fresh-eyes reads' fixes, 28 layers in one merge; on 2026-12-07 the UI stack uj to vk (the side flows on the kit, the Captain's tabs as cards, picture slots on the planet's Overview); on 2026-12-09 the picture-slot card form with glyph-and-number costs on the Captain's, the Designer's, the planet's, the Empire's, the Diplomacy and the Research screens (VR1 to VR3) and seven named fault fixes (VN1), then one kit for controls with its written rule (VO1) and two small fixes (VN2), then the voice pass, one written rule each for figures, units, dates, case and coefficients (VP1); on 2026-12-14 the narrow window's first part (VQ1: the folded outliner rail, Research's slots in two rows, keys in view, one top-bar row at 1024 × 768) and calendar years from 2177 in one date form, "2179.01.07" (VP2); on 2026-12-15 six rough screens of the 2026-12-09 read (VS1 to VS6: the colony's Replace menu as building tiles, the Expedition tab as three cards, the Empire's parties as a table and megastructures as rows, the Log's news under year headings with filter plates, the end screen with the framed flag and four figures, and the Genetics tab as a card per people on track GM's numbers in the query). | The crew's screens with track CR, the battle field's plates, the narrow window's second part and the rest of the rough screens of the 2026-12-09 read (the system and real-space views, the battle chrome); PL2; U2c, UL, R3, U3, UF4 (`docs/23 §8`). | [Presentation and UI](Design-Presentation-and-ui) |
| Graphics and audio | built | Lit sprites, GPU planets, motion and sound (G1–G4); the `wgpu` renderer with HDR and bloom and the Blender asset pipeline (R1, A1, 2026-11-28). | 3D models and planets in R3. Living stars, rotation by rule and an opening animation on track AN (question 32). A full soundtrack of 32 tracks in peace and war pools, downloaded outside the repository on 2026-12-04 (`07 D238`). | [Presentation and UI](Design-Presentation-and-ui) |
| Modding | built | Folder mods with patches, data registries with caps, saves keyed by name (P2); late saves with standing cell works load again (the load-order fix, 2026-12-05). | WebAssembly code mods in 1.0; data packs (M21). | [Modding and data](Design-Modding-and-data) |
| Performance | built | The exact single-thread economy (P1), Huge-scale fixes (HP1), the dispatch rework (PERF-D); PERF-2 and PERF-2b (2026-12-07): the M9 day 15% faster and back under its line; the idle fixes and the frame log (2026-12-08). | PERF-2, a performance and code-shortening pass once the systems are final (`07 D300`). | [Architecture and performance](Design-Architecture-and-performance) |
| Distribution | open | Releases 0.1.0 and 0.2.0 as private GitHub releases and in the tester room. | The storefront's mechanics, the production web deploy, the Windows installer and code signing (`07 D9`, `D270`). | [Roadmap and status](Design-Roadmap-and-status) |

## Tracks

As of 2026-12-04 17:10 ET. The test host's queue recorded at 13:45 ran RS2, SP1a, CW4a, HS1, CC1, RB0, U, PR, RB2; RS2, SP1a and CW4a's gate have run since. RR2 follows RB2, RS3a follows SP1b, TF1b goes last, and CW4a's AI-plan row runs again after HS1 (`DESIGN.md`). From 17:03 the dev PC runs capped builds for track U, AN1, TF1b and SP1b.

| Track | Branch | Last merged into `main` | Next |
|---|---|---|---|
| P | `track-p-d319r3e` | D319 R3, the upgrade discount (2026-12-09, merged despite the y300 Type I miss); R1, replacing and upgrading a built building (2026-12-07, save 79); the AI budget fixes (2026-12-04) | R2c and R2d held; next from track P's plan |
| M | `track-m-r4` | D319 R4, the replace and upgrade menu, and QoL Q3 (2026-12-07); QoL Q1+Q2 (2026-12-05); the late-save load fix, the democracy default and RB1-ui (2026-12-05) | R4's upgrade-discount line once track P's R2c lands |
| C | `track-c-cw5c` | CW5c, the persona's weapon skills (2026-12-08); CW5a, in-place refits (2026-12-05, save 75) | CW5b and CW6 (`docs/24`, `07 D298`); a balance read for the ship-detail plan's rough finish |
| T (with the tech-tree session) | `track-t-rr2` | The front-screen launcher, the Inno Setup installer, RR2's know-how count and Not Implemented notice, RB3a4, gate speed-ups and borderless windowed by default (all 2026-12-07); the galaxy generation fix (2026-12-04) | The first installer package (the package run on merged `main`); then the exploitation ladder; a `terraform.speed` tech ladder with track TF (`track-t-ex-scope.md` §17) |
| U | `track-u-vs4` | VS1 to VS6, six rough screens: the Replace menu, Expedition, parties and megastructures, Log, end screen and the Genetics tab (2026-12-15); VQ1, the narrow window's first part, and VP2, calendar years in one date form (2026-12-14); VP1, the voice pass (2026-12-09); VO1, one kit for controls, and VN2's two fixes (2026-12-09); the VR targets 20-22 and seven fault fixes (2026-12-09); the UI stack uj to vk: picture slots on the Overview, New Game's Your Empire card and the Captain's Service tab (2026-12-07); the control skin on look B (2026-12-05) | The dig names with EV2; the planet screen's switch for the 3D colony board |
| TF | `claude/track-tf1c` | TF1c1, the AI terraforms (2026-12-09); TF1b, terraforming projects and Sol's real measures (2026-12-08, save 80); TF1a, the world measures (2026-12-04, save 69) | TF1c2, the Terraforming tab |
| SP | `claude/track-sp-ad746c` | SP1d's hosts fix (2026-12-07); SP1b, the species creator (2026-12-05) | SP1c after track PR's site registry (PR6a) |
| RS | `track-rs-3b` | RS3a+RS3b, the acts in real space with 3D hulls (2026-12-07) | O1–O3 and RS4, now that ST0 is gated (2026-12-09) |
| HS | `claude/track-hs-bs0` | HS2, HS3 and BS0, the battle scene's looks and its flight rows, Low under its line (2026-12-08); HS1's seam commit came in with RS2 | SD2b (textured, shaped hulls and the faction mark, for the owner's look); BS1 to BS5 |
| CC | `claude/track-cc-462129` | CC2a, the look and its commands; CC1, the posed character, its views and hero render (both 2026-12-08) | CC0 (the real body, a Blender run) and CC2b |
| PR | `claude/track-pr4b` | PR4b, the Threshold (2026-12-09); PR6b, the precursor threads and the Severance (2026-12-09); PR3 and PR4a, the Crossing and the Threshold victory (2026-12-08, save 81); PR6a, the site registry and a minimal codex (2026-12-07); PR1a, PR1b and PR2 (2026-12-05) | PR7a, PR8 (waits on SC6), PR7b |
| X | `claude/track-x-6c2519` | Nothing merged | X1; X's twelve techs after RR2 merges |
| GM | `claude/track-gm-3781c5` | GM1, the gene pool and its upkeep (2026-12-09, save 82) | GM2 |
| ST | `track-st-0` to `track-st-gc` | ST0 to ST3 and GC, the star types and Sagittarius A*, merged (2026-12-09, `dcb41449`, save 83) | ST5 (the Lifter Ring gate, a rival's charged Collapse in the war score, the core ring's lean); ST4 and GC3, the looks, after AN2b lands |
| AN (new 2026-12-04) | `track-an-gate` | AN1-AN5, the living sky, rotating bodies, the opening, --load and auto-resolve (2026-12-09) | The sky's cost split and trimmed; the F-star granule fallback; with ST4, colours for the new classes and the pairs and eclipses on companions |
| EV (new 2026-12-04) | `track-ev-3` | EV3, 32 discovery events (2026-12-09); EV2, archaeology digs with their own chapters per site (2026-12-09); TU1, the tutorial: a briefing and guided first goals per start (2026-12-08); EV1: hyperspace, archaeology, discovery and intrigue events (2026-12-08); EV0 (2026-12-05, save 72) | The owner's rewrite of the briefing prose; EV's next batch |
| Gates and benches | `track-t-gates` | RB0, the AI probe suite (2026-12-04 evening) | RR2's gate; then RB3a and RB3a4, unblocked by RB2 |

## Waiting on the owner

**Open as of 2026-12-04 17:10 ET**

**Answered on 2026-12-04** (`docs/daily/2026-12-04-questions.md`, `DESIGN.md` change log)
- 26, A (13:45): keep `D308`'s 200 to 240 Type II window and slow RR2's late bills.
- 27, A (13:45): keep the sparring bot's bar at top two in 16 of 32 and keep improving the bot.
- 28, A (11:06): carry CW4a's two calibrate matchups to CW6 and accept the persona figure.
- 29, A (13:45): accept RB2's four y300 misses and merge it.
- 30, A (13:45): hold RB1 and cut the churn first.
- 31, A (15:10): machine tools only at tiers 6 and 7 of RR2's work class.
- 32 (15:37): track AN builds on all twelve recommendations.
- 33, A (15:37): run RB1's y300 pair and merge only if it passes. It missed (question 36).
- 34, A with both details (15:48): CW4b's probes design from tier-2-and-below parts; crisis fleets keep every part.
- 36, A (17:02): park RB1 and probe why its empires grow more slowly.

**Release and admin**
- Three external testers and the production web deploy, M14's open boxes (`05 M14`).
- The storefront's mechanics (`07 D9`) and code signing (`07 D270`).
- Whether `CLAUDE.md` should say nine crates, and track T's `-Quick` line for it (`DESIGN.md`).

**Reviews of calls already made**
- The `07` call sets D34–D36, D38, D40, D42 and D46 (`DESIGN.md`).
- The spec session's autonomous calls (`DESIGN.md` "Autonomous calls to review"). Those of 2026-12-04 include RS3a's fight rule in every framework, GM1's lab on an existing job, PR2's four readings of `D280`, the exploitation ladder, the sparring bot as a hybrid, and the lettering note read as Title Case.
- The readings of her words for robots and synthetics (`07 D289`), genemodding (`07 D286 §16`) and the Expanse (`07 D281 §13`).

**Rules still open**
- The resolver's structural term, now carried by CW6 (`07 D298` call 12).
- How the eras sit beside the three Kardashev ages (`07 D278 §15`).
- Starsector-style extra commodities, offered and not scoped (`DESIGN.md`). `DESIGN.md` also still lists `docs/17`'s civic count, which `07 D301` call 3 answered (30 civics, built in M15c).
- The great works' weapon numbers (`07 D277`).

**Names and lore**
- The peoples, their names and stories (`07 D285`); SP1a ships five placeholders until she writes them.
- The precursor powers' lore, names and starting values (`07 D280 §11`, `§12`, `docs/21`); PR builds its eleven settings as marked placeholders. The Expanse's names and text (`07 D281 §15`).
- The twelve placeholder persona origins (`07 D301`, M15d) and the lineage names (`DESIGN.md`).

## Releases

- **0.1.0**: published privately 2026-11-19 (tag `v0.1.0`, Windows and web zips, the tester room); rebuilt in place 2026-11-20 (`00-status`, `docs/release/0.1.0-notes.md`).
- **0.2.0**: deployed 2026-11-23 (tag `v0.2.0` on `3230cac`, Windows, web and Linux zips, the tester room) (`00-status`, `docs/release/0.2.0-notes.md`).
- No release after 0.2.0 as of 2026-12-04 (`git tag`).

## Discrepancies noted

- **CW4a's weapon count.** `DESIGN.md`'s CW4 plan row (2026-12-04) says "CW3d's 33 T1–T2 weapons never landed; they land as CW4a". The day's question 28 calls CW4a "The 17 new tier 1–2 weapons".
- **Questions 1 to 25 of 2026-12-04.** The questions file marks none of them answered; each track builds on its recommendations as placeholders (`DESIGN.md` plan rows). `DESIGN.md`'s RS3a row reads question 19 as "answered with the recommendation".
- **Pillars.** `DESIGN.md`'s Pillars table still reads Peoples as "designed" and the travel view as F1 only. `00-status` and `git log main` record SP1a, RS1 and RS2 merged on 2026-12-04.

## Sources

- 00 Status
- DESIGN tracker: Pillars, Open questions for the owner, Autonomous calls to review, Change log
- 05 Milestones
- Daily summary 2026-11-30, 2026-12-01, 2026-12-03; questions of 2026-12-04
- 07 Decisions: `D277`–`D316`
- `git log --oneline main` since 2026-11-23, `git tag`, and the track branches named above

## Related pages

- [Home](Home)
- [Roadmap and status](Design-Roadmap-and-status)
- [Design document index](Design-Index)
