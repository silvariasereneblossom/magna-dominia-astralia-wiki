# Magna Dominia Astralia

Living documentation for Magna Dominia Astralia, a grand-strategy space simulation in Rust: a deterministic daily-tick simulation played in real time with pause or in turns, with a physical economy, a dangerous hyperspace, a character at its centre and one tactical combat engine, built native-first with CPU cost as the first constraint.

---

## Sections

### Vision and design
What the game is meant to be and how it fits together.

- [Vision and pillars](Vision): the game in one paragraph, the governing constraint, the six pillars and the owner's later directions
- [The game design in one page](Game-design): what the player does, how the systems feed each other, the arc of a game and how it ends
- [Design document, by system](Design-Index): one page per system with its rules, decisions, open items and sources
- [Visual aids](Visuals): every diagram and a selection of screenshots in one place

### Status and roadmap
- [Status at a glance](Status): each system's state, what each track is doing, what waits on the owner
- [Roadmap and status](Design-Roadmap-and-status): scope tiers, every milestone, releases, distribution

### Decisions
- [Decision index](Decisions-Index): every decision in the record, by id and by system
- Decision record: the record itself, with each call's alternatives
- Design tracker: the change log of the owner's calls and her open questions

### The world
- [Time and modes](Design-Time-and-modes) · [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) · [Starts and exploration](Design-Starts-and-exploration) · [Flight view](Design-Flight-view)

### Places and people
- [Colonies and surfaces](Design-Colonies-and-surfaces) · [Pops and society](Design-Pops-and-society) · [Starbases](Design-Starbases)

### The economy
- [Economy and resources](Design-Economy-and-resources) · [Trade and logistics](Design-Trade-and-logistics)

### Military
- [Ships and fleets](Design-Ships-and-fleets) · [Combat](Design-Combat) · [Ground combat](Design-Ground-combat) · [Megastructures](Design-Megastructures)

### Civilisation
- [Progression](Design-Progression) · [Civilisations and species](Design-Civilisations-and-species) · [Factions and characters](Design-Factions-and-characters) · [Diplomacy and war](Design-Diplomacy-and-war) · [Events and crises](Design-Events-and-crises) · [Precursors and the Expanse](Design-Precursors-and-the-expanse) · [AI and victory](Design-Ai-and-victory)

### Presentation
- [Presentation and UI](Design-Presentation-and-ui) · [Ground exploration](Design-Ground-exploration)

### Engineering
- [Project overview](Overview): the crates, where the truth for each thing lives, how work is run
- [Architecture and performance](Design-Architecture-and-performance) · [Modding and data](Design-Modding-and-data)
- [Performance: goals, decisions and caveats](Engineering-Performance)
- [Testing and benchmarking](Engineering-Testing-and-benchmarking)
- Tracks and hosts: how the tracks, the gate and the test hosts work

### Documents
- [Document index](Docs): every document, its role and the wiki page that covers it
- [Doc map](Map): every section heading of the project's documents
- Session logs and the context map, a read order for a cold start (both internal: neither is mirrored)

### Meta
- [Conventions](README): layout, link style, the mirrors
- [Style guide](Meta-Style-guide) · [How the AI-maintained wiki works](Meta-Ai-managed-wiki)
- Protocols: [1 Harmonize](Protocols-1-harmonize) · [2 Spot-check](Protocols-2-spot-check) · [3 Verify](Protocols-3-verify) · [4 Recursive harmonize](Protocols-4-recursive-harmonize) · [5 Session log](Protocols-5-session-log) · [6 Coverage](Protocols-6-homepage-coverage) · [7 Commit & ship](Protocols-7-commit-and-ship)

---

## Implementation status

As of 2026-12-04. **Built** means merged into `main` and verified on the test host; **in progress** means on a track or partly merged; **designed** means decided and not started. [Status at a glance](Status) has the detail for every row.

| System | Status | Notes |
|--------|--------|-------|
| Time and modes | Built | Daily tick; real time with pause and monthly turns over one simulation |
| Galaxy and hyperspace | Built | No lanes: a hyperspace grid with weather, corridors, warp, Hyperspace Locks; five galaxy shapes and a Milky Way for Sol starts |
| Deep space | Built | Depth, attrition, encounters, caches and ruins |
| Starts | Built | The standard origin, the Sol start, an origin picker, Lore and Sandbox galaxies |
| Colonies and surfaces | In progress | Hex surfaces, districts, buildings, domes, habitats; terraforming's world measures are built and its projects are on a track |
| Pops and society | Built | Cohorts, jobs with player-set priorities, happiness, migration, taxation; Quality of Life tiers in place of amenities |
| Robots and synthetics | Built | Two machine strata and four rights grades |
| Starbases | Built | Small colonies in eight sizes; stations of sections |
| Economy and resources | Built | 17 commodities, a market per colony, credits backed by energy |
| Economy AI | In progress | The supply-aware governor, the AI budget fixes, a cash reserve (switched off) the AI solvency step (RB2) and its churn guard are built |
| Trade and logistics | Built | Hubs and spokes, physical freight, piracy, trade fleets, the Galactic Exchange |
| Ships and fleets | Built | 64 hulls in six lineages, fitting, the fleet hierarchy, the rework's first weapons; failed orders say why in the feed; crew, trained or hired, beside docking |
| Capital complements | In progress | Escorts ride in capitals; the AI's lean to capitals and the interface are designed |
| Combat | In progress | The tactical engine and the resolver are built; the combat rework has its damage model, statuses, CW3's weapons and CW4's tier 1–7 weapons (CW4a, CW4b) built |
| Ground combat | Built | A front across the colony's hex surface |
| Great works | Built | 70 works in four scales, ruins, capture, the Kardashev gates; four military works for crews and capitals |
| Technology | In progress | 404 techs in eight tiers; the research rework's research pool over six slots and its implementation step are built |
| Institutions, ethics and civics | In progress | Ethics, drift and 30 civics are built; institutions are partly built (I1, I2a, I2b, I3) |
| Peoples | In progress | Lore and Sandbox galaxies, five placeholder core peoples, the species creator and the persona's own people with birthrights are built; humanity and more peoples are on a track |
| Genemodding | In progress | A gene pool per species and the Biological path, on a track since 2026-12-04 |
| Character | Built | The persona, the personal fleet, skills, companions, heirs, employee modes; the live 3D character creator is on a track |
| Politics and factions | Built | Parties, notables, intrigue; new players start as a democracy |
| Diplomacy and war | In progress | Treaties, wars, pacts, vassals and federations are built, with a war's consequences previewed before you declare; laws and intel are designed |
| Crises | Built | Marauders (beaten fleets retreat), the Recusants, the endgame crisis; AIs hold out against the Incursion, salvage its parts and keep a truce with those who fought it (2026-12-17) |
| Events | In progress | The events engine and the MVP's 40 events are built, with EV0's groundwork (AI answers, flags saved by name); EV1's hyperspace, archaeology and intrigue events are on the track |
| Precursor powers | In progress | The Recusants and the Automata are built (PR1, PR2); the Concord remnant, the door and the Ascendancy victory are on the track |
| The Expanse and psionics | In progress | Psionic energy, the five-step meter, the Manifestation, on a track since 2026-12-04 |
| AI empires | In progress | AI empires play the same rules; the AI strength programme has its arena built; the AI robustness pass has its probe suite (RB0) built |
| Flight view | In progress | The persona's fleet flown through hyperspace in 3D (HS1), and real space inside a system for the flagship with its acts (RS3, 2026-12-07); later 3D hyperspace phases are on tracks |
| Interface | In progress | The Astrolabe look, the consoles, the look pass and the control skin on look B (the game's own keys, dropdowns, bars and heading plates) are built, and so are the side flows on the kit, the Captain's tabs as cards, picture slots on the planet's Overview, New Game's Your Empire card and the Captain's Service tab (merged 2026-12-07), and picture slots with glyph-and-number costs on the Captain's, the Designer's, the Empire's, the Diplomacy and the Research screens' cards and rows, and one kit for controls with its written rule (switch, check box, joined plates, keys, close and Back) (both merged 2026-12-09), and the voice pass (one rule each for figures, units, dates, case and coefficients; merged 2026-12-09), and the narrow window's first part with calendar years from 2177 in one date form, "2179.01.07" (merged 2026-12-14), and six rough screens redrawn on the kit: the colony's Replace menu, the Expedition tab, the Empire's parties and megastructures, the Log, the end screen and the Genetics tab (merged 2026-12-15), and the narrow window's second part, which makes 800 points wide a supported window (merged 2026-12-15), and the last rough screens: the system view's labels, real space's read-out, a slim top strip in a battle and notices in player-facing words (merged 2026-12-16), and a layout pass after a whole-game read of every screen at three window sizes, which makes the front screens, Settings, Research, real space and the flight card fit an 800 by 600 window (merged 2026-12-16); the crew's screens are built and merged with the crews; and battle readability with track HS: plates over ships, one colour a side (a setting), a card for a picked ship with its weapons in their fire colours, fire colours by weapon, and plain English section marks (merged 2026-12-16) |
| Graphics and audio | Built | Lit sprites, generated planets, the painted galaxy; living stars, rotation and an opening animation are on a track |
| Star types | In progress | Twenty-one real star classes, planets placed by starlight, the stars' hazards and riches, Sol's real neighbours and Sagittarius A* are built (2026-12-09); the stars' looks are next, with track AN |
| Ground exploration in 3D | Designed | The renderer and the gameplay hooks are scoped; it waits for after release |
| Modding | Built | JSON registries and folder mods; code mods designed |
| Performance | Built | CPU cost is the first constraint and every merge is benched against its budget lines; a second performance pass is planned (`07 D300`) |
| Distribution | Open | Releases 0.1.0 and 0.2.0 are private; the storefront's mechanics are an open question |
