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
- [Art and graphics techniques](Engineering-Art-and-graphics-techniques): how the ships, people, cities, stars, hyperspace, films and music are made, what each costs, and what was dropped
- Known faults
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

Checked 2026-12-21. **Built** means merged into `main`; **in progress** means partly merged, with more decided; **designed** means decided and not started. [Status at a glance](Status) says what is missing in each row, who is on it and what waits on the owner.

| System | Status | What is in the game |
|--------|--------|---------------------|
| Time and modes | Built | Real time with pause, or turns, over one simulation; five game lengths, 450 years by default |
| Galaxy and hyperspace | Built | No lanes: a hyperspace with weather, corridors, warp and Gateways; five galaxy shapes and the Milky Way |
| Star types | Built | 22 kinds of star, planets placed by starlight, Sagittarius A* |
| Starts and origins | In progress | The standard start and the Sol start; Lore and Sandbox galaxies; eight empire origins and the life path are in the simulation, without screens yet |
| Colonies and surfaces | In progress | Districts and buildings on a 3D hex board; domes, habitats; terraforming projects |
| Pops and society | Built | Cohorts, jobs, happiness, migration, taxation, Quality of Life |
| Robots and synthetics | Built | Two machine strata and four rights grades |
| Starbases | Built | Small colonies in eight sizes; stations of sections |
| Economy and trade | In progress | 17 commodities, a market per colony, physical freight, piracy, the Galactic Exchange |
| Ships and fleets | Built | 98 hulls in six lineages, fitting, the fleet hierarchy, crew |
| Escorts | In progress | Small ships ride in capitals' clamps and fight; the designer's picker is to come |
| Combat | Built | Battles in 3D to play, watch or simulate, and a resolver for the rest |
| Ground combat | Built | A front across the colony's hexes; partisans in conquered colonies |
| Great works | Built | 70 works in four scales, and the Kardashev climb |
| Technology | In progress | 415 techs in eight tiers, one research pool over six slots |
| Institutions, ethics and civics | In progress | 12 institutions, ethics drift, 30 civics |
| Peoples and genemodding | In progress | Five core peoples, a species creator, gene pools, lifespans |
| Character | In progress | The persona, a personal fleet, skills, companions, heirs, employee modes; a 3D creator |
| Politics and factions | Built | Parties, notables, civil wars, intrigue |
| Diplomacy and war | In progress | Treaties, wars, pacts, vassals, federations |
| Events and the tutorial | In progress | Discovery, archaeology, intrigue and first-contact events; a briefing and first goals; guided first steps in faction mode |
| Crises | Built | Marauders, the Recusants, the Incursion, the Ravening, the Machine Uprising |
| Precursor powers | In progress | The Recusants, the Automata, the Crossing and the Threshold victory |
| The Expanse and psionics | Designed | Nothing yet |
| AI empires | In progress | AI empires under the player's rules, measured by an arena |
| Flight view | In progress | Hyperspace and real space flown in 3D |
| Interface | In progress | The Astrolabe look on every console, down to windows 800 points wide |
| Graphics and sound | In progress | 3D ships, battles and colonies, living stars, a 32-track soundtrack; high-quality textures are in work |
| Ground exploration in 3D | Designed | Planned for after release |
| Modding | In progress | Folder mods with patches; data packs and code mods to come |
| Performance | In progress | CPU cost is the first constraint; four targets were missed in the last readings and are tracked |
| Distribution | Open | Private releases up to 0.3.2, with a Windows installer |
