# Status at a glance

As of 2026-12-21, every MVP milestone of Magna Dominia Astralia is built, and a whole game can be played natively or in a browser. The latest release is 0.3.2 (2026-12-17), private on GitHub; 0.3.3 was built and not published, and `main` is at 0.3.4. The save version is 105, and saves from 0.2.0 on still load. The owner's present direction is detailed, high-quality textures, the origins redesign and a guided start (`DESIGN.md`, 2026-12-21).

This page gives each system's state in a few lines. The system's own page has the rules and the history, and 00 Status logs every merge with its gate.

## Systems

**Built** means merged into `main`. **In progress** means partly merged, with more decided. **Designed** means decided and not started. **Open** means an owner's call is pending.

| System | State | What exists | What is decided and not built | Page |
|---|---|---|---|---|
| Time and modes | built | A daily tick, in real time or in turns, over one deterministic sim. Five game lengths from 200 to 800 years, Normal (450) the default; progress and costs stretch, action stays real (`07 D322`) | Nothing | [Time and modes](Design-Time-and-modes) |
| Galaxy and hyperspace | built | A hyperspace grid with weather, corridors, warp and Gateways, no lanes (`07 D43`); deep space; a measured Milky Way for Sol starts (`07 D305`); hyperspace as a place of its own (`docs/42`) | Its new rules: exploring AI empires and less sight off the roads. AI empires' beacon roads are merged (2026-12-23), and so are Locks shared by allies | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| Star types | built | 22 kinds of star from real figures, planets placed by starlight, star events, Sagittarius A* (ST0 to ST3, ST5, GC); the night sky of each system as a physical star field (SP1, SP2) | A catalogue sky for Sol (SP3), held | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| Starts and origins | in progress | The standard start and the Sol start; Lore and Sandbox galaxies; the persona's life path (OR1) and eight empire origins (OR4, OR5) with the screens to pick them (OR3); the life path's 32 story events (OR2); AI Origins, off by default (OR6); sixteen persona traits and their cards | Whether AI Origins goes on by default (`docs/34`) | [Starts and exploration](Design-Starts-and-exploration) |
| Colonies and surfaces | in progress | Hex surfaces on a 3D board with relief; cities, mines and farms that grow in five sizes and change over three ages (TX2, save 98); one 3D landscape under them, with mountains, dunes, coasts and woods for thirteen classes of world (2026-12-23), textured without a pack on Standard and High; domes, habitats, starbase colonies; job priorities; replace and upgrade (`07 D319`); terraforming's measures, projects, tab and AI (TF1a to TF1c2) | TF1d (`07 D283`); the board's lighting, and a building on the board for each building kind (`docs/38`) | [Colonies and surfaces](Design-Colonies-and-surfaces) |
| Pops and Quality of Life | built | Cohorts, jobs, happiness, migration, taxation; Quality of Life in place of amenities (`07 D317`) | Nothing | [Pops and society](Design-Pops-and-society) |
| Robots and synthetics | built | Two machine strata, four rights grades (`07 D289`) | The Synthetic path's projects | [Pops and society](Design-Pops-and-society) |
| Starbases and logistics | built | Starbases as small colonies in eight sizes; stations of sections (`07 D284`); every build draws from its own system (`07 D39`) | Nothing | [Starbases](Design-Starbases) |
| Economy | in progress | 17 commodities, a market per colony, credits backed by energy; the governor and the AI's budget and solvency (RB2); the display scale (SC1, SC2) | SC3 and SC4 (`07 D313`); RB1 is parked | [Economy and resources](Design-Economy-and-resources) |
| Trade | built | Hubs and spokes, physical freight, piracy, trade fleets, the Galactic Exchange, smuggling | Nothing | [Trade and logistics](Design-Trade-and-logistics) |
| Ships and fleets | built | 98 hulls in six lineages with fitting; the fleet hierarchy; a flagship the player picks or is assigned (`07 D329`); in-place refits; per-hull durability (HB1); crew (`07 D320`) | The later jobs for specialist ships (`docs/40`) | [Ships and fleets](Design-Ships-and-fleets) |
| Escorts | built | Escorts ride in clamps, fight, and fill the player's own designs; AI navies save for big hulls and consolidate; the Designer picks them, and Fleets and a starbase's panel count them (H2a to H2e) (`07 D288`) | None planned; `07 D288 §12` lists what was left out | [Ships and fleets](Design-Ships-and-fleets) |
| Combat | built | One tactical engine for battles you play or watch, in 3D with a battle HUD, and a calibrated resolver for the rest; the rework's damage model, statuses and weapons (`07 D298`, CW0 to CW8) | Three matchups carried as known gaps (issue 1) | [Combat](Design-Combat) |
| Ground combat | built | A daily front across the colony's hexes (GC1); partisans in conquered colonies (GC2, `07 D323`) | Surface exploration, folded into the 3D ground work | [Ground combat](Design-Ground-combat) |
| Great works | built | 70 works in four scales, with ruins, restoration, capture and the Kardashev gates (`07 D277`); four military works (CR6) | The weapons' final numbers and names are the owner's | [Megastructures](Design-Megastructures) |
| Technology | in progress | 415 techs in eight tiers, insight, diffusion and Kardashev gates (`07 D278`); one research pool over six slots (RR1) and implementation (RR2) | RR3, how techs spread between empires (`07 D314`) | [Progression](Design-Progression) |
| Institutions, ethics, civics | in progress | 12 institutions in place of traditions (`07 D282`, I1 to I3); ethics drift; 30 civics | The later institution phases, I4 and I5 | [Progression](Design-Progression) |
| Genemodding | in progress | Gene pools (GM1), leader lifespans and ruler cloning (GM-L), the Genetics tab | The rest of the Biological path (GM2 on) (`07 D286`) | [Civilisations and species](Design-Civilisations-and-species) |
| Peoples | in progress | Five core peoples, named by the owner on 2026-12-21 (Nimlow, Kettock, Brammond, Farrivane, Athmere), the species creator, the persona's own people (SP1a, SP1b, SP1d), their home sites (SP1c) | the owner writes the home sites' texts, the event chains and the peoples' histories; their world names wait for a field (`07 D285`) | [Civilisations and species](Design-Civilisations-and-species) |
| Character | in progress | The persona, a personal fleet, skills, companions, heirs, employee modes; the live 3D creator with hair, skin, marks, 22 garments that fit over each other, cybernetics and gear (CC1 to CC4b); twenty starting faces with bone, age and 53 sliders; survey charts for the Settler, fuel, repairs and readiness at foreign ports, an Assign key for hired officers (save 97) | Textures for people and clothes (TX3); idles and expression (CC5) | [Factions and characters](Design-Factions-and-characters) |
| Politics and factions | built | Parties, blocs, notables, civil wars, intrigue (FC1 to FC4) | Nothing | [Factions and characters](Design-Factions-and-characters) |
| Diplomacy and war | in progress | Treaties, wars, pacts, vassals, federations; a war's consequences shown before it is declared | Federation laws (M18d) and intel levels (M18e) | [Diplomacy and war](Design-Diplomacy-and-war) |
| Events and the tutorial | in progress | Discovery, hyperspace, archaeology, intrigue and first-contact events (EV0 to EV4); a briefing and first goals (TU1); guided first steps in both modes (TU2) and for six persona kits; the life path's story events; events that open in the Log and stay in saves; the events rewritten and the technology descriptions made plainer (`docs/37`) | First contracts for the Mercenary; small deliveries for the Trader once the owner has chosen how trading pays | [Events and crises](Design-Events-and-crises) |
| Crises | built | The marauders with a mid-game return, the Recusants, the Incursion as a war with salvage and truces, the Ravening, the Machine Uprising (`07 D287`) | Nothing recorded beyond the precursor phases | [Events and crises](Design-Events-and-crises) |
| Precursor powers | in progress | The Recusants, the Automata, the site registry and codex, the precursor threads, the Crossing and the Threshold victory, the powers' AI (PR1 to PR4, PR6, PR7a) (`07 D280`) | PR7b, and PR8, the Otherworlders | [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| The Expanse and psionics | designed | Nothing merged | X1 to X5 (`07 D281`) | [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| AI empires | in progress | AI empires under the player's rules; a strength arena and a probe suite (AS0, RB0); the sparring bot | The strength programme AS1 to AS5 and competence-first difficulty (`docs/25`); the plan's time is over its line (issue 3) | [AI and victory](Design-Ai-and-victory) |
| Flight view | in progress | Hyperspace flown in 3D (HS1); real space inside a system with its acts (RS1 to RS3) | The later phases, O1 to O3 and RS4 (`docs/23 §4`) | [Flight view](Design-Flight-view) |
| Interface | in progress | The Astrolabe look on every console, one kit of controls, one voice for figures and dates, windows down to 800 points wide, the living main menu (MB1), the origin and life path screens (OR3), the starbase's build list in groups, the ship designer's larger view, the fleet order cards, one steady event line under the map | The rest of the polish review | [Presentation and UI](Design-Presentation-and-ui) |
| Graphics | in progress | A `wgpu` renderer with HDR and bloom; 3D ships, battles, hyperspace and colonies; living stars; planets with relief, clouds, town lights and rings (PD1, 2026-12-21); new shores and background stars (PD2); growing cities; textures that load by need; ships and stations lit by their own star | PD2's nebulae, painted hulls, and the Very High preset | [Presentation and UI](Design-Presentation-and-ui) |
| Sound | built | A 32-track soundtrack by mood, a music player, a main menu theme | The opening movie, later | [Presentation and UI](Design-Presentation-and-ui) |
| Ground exploration in 3D | designed | Nothing built | GR0 to GR3 (`07 D294`), after release (the owner, 2026-12-04) | [Ground exploration](Design-Ground-exploration) |
| Modding | in progress | Folder mods with patches, saves keyed by name (P2) | Data packs (M21); WebAssembly code mods | [Modding and data](Design-Modding-and-data) |
| Performance | in progress | The daily economy inside its budget; PERF-2 and PERF-2b (2026-12-07) | Six targets were missed in the last readings: the Huge year, processor time while paused, speed 3 at year 150, the AI plan (issue 3) and, on 2026-12-24, a day on a Medium map at year 150 and a route plan with many beacon roads (track T looks for the cause). See Known faults | [Architecture and performance](Design-Architecture-and-performance) |
| Distribution | open | A Windows installer and zip, a web zip and an untested Linux zip for each private release | The storefront's mechanics, the production web deploy, code signing (`07 D9`, `D270`) | [Roadmap and status](Design-Roadmap-and-status) |

## Tracks

The work in hand on 2026-12-22. A track that merged its last piece and has nothing new is not listed.

| Track | Working on |
|---|---|
| ST | The sixteen persona traits are merged (2026-12-22); their fights are measured, and Reckless and Zero-G Reflexes changed for it on 2026-12-23. The captains' briefings and first texts say what the game does today (merged 2026-12-23). Escort contracts are merged (`docs/43`, 2026-12-24). So are war work's three contracts (`docs/44`), with a pause after a win, one at a time, and enemies that answer (2026-12-24). The judge held every limit but the floor of 300 credits a year (the median year is -180, the mean war year 223). So is a Log line that names the contract (2026-12-24). Next: why war work costs captains their company too often (known fault 71), then the letter of marque, whose first trial never paid. Origins for AI empires are built, off by default (OR6, `docs/34 §7.6`). Owed: the five-year worth of the starts and the traits, once trading is fixed (known fault 50) |
| U | The ways into hyperspace, ice-blue beacon roads on the map and plain names for civil ships are merged (2026-12-22). The persona traits page is merged too (2026-12-22). So are the steady event line under the map, which the owner has still to see, and task groups, Markets and four more screens that fit a narrow window (2026-12-23). So are the flagship panel and every screen at 1280 points (2026-12-23). The Codex card's headings and two more small faults, and the starbases' pictures in the panels, are merged too (2026-12-24). So is the base itself in a station window (2026-12-24). The top bar stays on one row on narrow windows (2026-12-24). So are plates behind the star names on the map, and a Log that opens at its top (2026-12-24). So are names that wait where the map is crowded (2026-12-24). So are the escort panel, portraits of human characters wherever they appear, and small 3D pictures of the ships (2026-12-24). Next: a Trade card on the Captain page; the main menu's launch time and the larger ship view by hand |
| AN | The sky, the shores and the softer, golden middle of the galaxy are merged (2026-12-22), turning the camera in hyperspace no longer stutters, and its storms stay the same as it turns (2026-12-23). Now hyperspace's living clouds, storms and streams (`docs/42`), on a branch; then the galaxy map in true 3D |
| EV | Event rows that open in the Log, a Log kept in saves, story events and the persona kits' guided steps are merged (2026-12-23). So are easier first contracts for a new captain, and happiness in whole points (2026-12-23). Saves keep events by name since save 101, and waiting events in saves from 0.3.0 to 0.3.2 load as the right ones (2026-12-23). A technology's days left stay true after a gift of research (2026-12-24). No technology is researched twice any more (known fault 63, 2026-12-24). Events fit who you are (2026-12-24). Leaders keep their own people when they change empires (known fault 64, 2026-12-24). So are family ties that look at the people as well as the name (known fault 66), and a faster search for trade routes (2026-12-24). Next: the colony day and the AI plan under their lines (known fault 67), then what a full port asks a captain (known fault 70). One price a system for a captain, which each cargo moves, is merged, and so is a faster day of trade shipments (2026-12-24) |
| CC | TX3, people: the new heads, skin, eyes and hair and the creator's portrait light are merged (2026-12-23). The twenty starting faces, with bone, age, 53 sliders and a warmer deepest skin, are merged (2026-12-24). So are fourteen hairstyles made of strands and eyes that can close. So are generated portraits for every human character (2026-12-24). Next: fabric and leather on the new clothes and shoes, the coat first; then the other peoples' heads |
| RS | TX0, the texture system: the packing tool and reader (P1) and the game loading packs (P3a, 2026-12-23) are merged, and so are loading a colony's ground textures (small ones are built into the game since 2026-12-23; a pack makes them sharper), the clothes' textures, and dropping and shrinking textures when the card is full (P3b, 2026-12-23), 4096 on Standard with shared pictures, and the pack's checks and packaging (P6, 2026-12-23; the pack is still empty). The loader takes and frees one large piece of memory at a time (merged 2026-12-23), so 15 of 408 loads of a colony's ground still have a frame over 16.7 ms on the GTX 1060, down from 260; most of those come as often with nothing loading. The tankers, survey ships, work ships and the Void Leviathan are painted and approved; the redrawn Heavy Freighter and both bodies of the Passenger Liner are too, and so are the other freighters and liners (the owner, 2026-12-22). So are engine plumes in 3D (2026-12-24). Next: flames that read from far away in hyperspace, then the first real pack, with the hulls, the colony ground and its rocks |
| C | Upkeep and freight totals that stay exact, Hyperspace Locks shared by allies, and insurance that pays for the freighter are merged (2026-12-23). So are scorched earth for Stellar Denial, debt that wears down readiness, the rules for the player's flagship, and the fuel fix that fills the ports and keeps AI empires' refineries (2026-12-23), at 1.4% of a year's time since the saving of 2026-12-24. A rare crash over free jobs is mended (known fault 65, 2026-12-24). Next: computer empires that tear fewer buildings down (known fault 56), then SP2, the next specialist ships |
| SP | The peoples and the species creator. The names of the five core peoples are merged (2026-12-22). So are their home sites, which stay buried until the owner writes their texts, the event for the founders' heirs and a human computer empire in a Sandbox galaxy (2026-12-23). The owner picked the peoples' bodies: all five on the human skeleton (`07 D333`, 2026-12-23). New Game has a page that mixes a body from them, at most 60% from any one (2026-12-24); its figure is grey and not shown in play yet. Next: skins and head pieces |
| PL | A new track, started on its own branches (the owner, 2026-12-22: tracks keep to their own subject). Planets, moons and rings are real globes with far more detail (PD3, merged 2026-12-23). So are the other rocky worlds with real heights, Mars and the Moon in their published colours, and the night side of a world up close (2026-12-23). So are Sol's 14 missing moons, and small pictures of each world in the lists (2026-12-24). So are Sol's real distances and Mars from measured heights (2026-12-24). So is a sharper Earth (2026-12-24). Next: a faster first start and the Sahara of 2177; then the five great works round a star, painted and lit by their own star (`docs/41`). It takes both over from SP |
| T | AI empires build and follow beacon roads (`docs/42`, merged 2026-12-23); what they cost in processor time is still to be measured. Finds off the roads and raiders in wild space are merged too (2026-12-23), and AI empires collect lost cargo and dead beacons near home, one in five years at most (2026-12-24). The bonuses against hyperspace incidents work for every fleet, with smaller values (2026-12-24). Next: what the roads cost in processor time. The first set of small faults is merged (2026-12-22): closed borders for exploring ships, sensor technologies for every fleet. Test runs on the owner's PC keep off her graphics card unless asked (2026-12-23) |
| HS | Leads hyperspace as a place of its own (`docs/42`) and the whole world in 3D (`docs/41`). The new flight view and the 3D warships in the system view are merged, and pale and painted hulls keep their colour far out (2026-12-22). Hyperspace's slower pace is merged too (2026-12-22): days pass at a seventh of the usual speed there. Ships and stations take their own star's light, in battle too, and every civil ship has a 3D model of its own (merged 2026-12-23). Starbases, habitats and small stations are turning 3D models (merged 2026-12-24). The 3D views have smooth edges (2026-12-24). So are one shared set of smooth-edge samples, which saves 514 MB after a tour of all views, and fleets that move like spaceflight (2026-12-24). Next: fleets that pass each other without touching, and starbases as 3D models in battle |
| The ground-scope session | TX2, the colony board: the settlements in five sizes and three ages are merged, with the smaller marks and dimmed hexes (2026-12-22). The richer ground on every kind of tile is merged (steps 2 and 3 of `docs/38 §8`, 2026-12-23), and so are its small built-in textures; the owner approved the look (2026-12-23). The first board of a session opens in pieces (2026-12-23). Each feature is drawn once, and the cities have textured buildings, and real shadows from a standing sun (both merged 2026-12-24); the board has no night in play yet. The special buildings, drawn 1.6 times as large, and the industrial, generator, gas and crystal districts are textured models (2026-12-24). Next: the board's moving sun and its night, then features and trees; the habitat and three belt rocks are painted and approved; the small station and the other rocks follow |

## Waiting on the owner

**Coming to her for a look**
- A film of the ships' new movement in hyperspace; painted samples for the rest of the 3D world.
- Each upload of the texture pack needs her yes.

**Release**
- Three external testers and the production web deploy, M14's open boxes (`05 M14`).
- The storefront's mechanics (`07 D9`) and code signing (`07 D270`).

**Names and lore, which she writes**
- The five core peoples' histories, governments and bodies (`07 D285`; their names are final since 2026-12-21, `docs/21 §11`), the eight empire origins and the life path's text (`docs/34`, marked placeholders), the precursor powers (`07 D280 §12`), the Expanse (`07 D281 §15`) and the ship lineages.

**Reviews of calls already made**
- The `07` call sets D34 to D36, D38, D40, D42 and D46, and the spec session's autonomous calls (`DESIGN.md`).
- How the eras of `01 §9.6` sit beside the three Kardashev ages (`07 D278 §15`).

## Releases

| Version | Date | Notes |
|---|---|---|
| 0.1.0 | 2026-11-19 | The first private release and the tester room |
| 0.2.0 | 2026-11-23 | Private release and the tester room |
| 0.3.0 | 2026-12-17 | A month of building: 3D battles and colonies, the creator, great works, game lengths. The web build was not put in the tester room |
| 0.3.1 | 2026-12-17 | The Incursion reworked, AI navies that consolidate |
| 0.3.2 | 2026-12-17 | The game's logo |
| 0.3.3 | not published | The soundtrack; built on 2026-12-18 |
| 0.3.4 | not packaged | `main` today: the main menu theme, origins and persona traits, hyperspace as its own place, growing cities, new heads and more (`CHANGELOG.md`) |

What each contains is in `CHANGELOG.md`.

## Discrepancies noted

- **0.3.3's gate.** The soundtrack merge was not gated, on the owner's word. The gate of the main menu merge (`e3b0fedf`, 2026-12-21) covers it (`00-status`).

## Sources

- 00 Status, `CHANGELOG.md`, `git log main`, `git tag`, the GitHub releases and issues
- DESIGN tracker: the change log
- 05 Milestones

## Related pages

- [Home](Home)
- [Roadmap and status](Design-Roadmap-and-status)
- [Design document index](Design-Index)
