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

As of 2026-12-02. **Built** means merged into `main` and verified on the test host; **in progress** means on a track or partly merged; **designed** means decided and not started. [Status at a glance](Status) has the detail for every row.

| System | Status | Notes |
|--------|--------|-------|
| Time and modes | Built | Daily tick; real time with pause and monthly turns over one simulation |
| Galaxy and hyperspace | Built | No lanes: a hyperspace grid with weather, corridors, warp, Hyperspace Locks; five galaxy shapes and a Milky Way for Sol starts |
| Deep space | Built | Depth, attrition, encounters, caches and ruins |
| Starts | Built | The standard origin, the Sol start, an origin picker |
| Colonies and surfaces | Built | Hex surfaces, districts, buildings, domes, habitats; terraforming designed |
| Pops and society | Built | Cohorts, jobs with player-set priorities, happiness, migration, taxation |
| Robots and synthetics | Built | Two machine strata and four rights grades |
| Starbases | Built | Small colonies in eight sizes; stations of sections |
| Economy and resources | Built | 17 commodities, a market per colony, credits backed by energy |
| Economy AI | In progress | The supply-aware governor is built; the forecasting economy AI is designed |
| Trade and logistics | Built | Hubs and spokes, physical freight, piracy, trade fleets, the Galactic Exchange |
| Ships and fleets | Built | 64 hulls in six lineages, fitting, the fleet hierarchy |
| Capital complements | In progress | Escorts ride in capitals; the AI's lean to capitals and the interface are designed |
| Combat | In progress | The tactical engine and the resolver are built; the combat rework has its damage model built and its 125-weapon roster designed |
| Ground combat | Built | A front across the colony's hex surface |
| Great works | Built | 63 works in four scales, ruins, capture, the Kardashev gates |
| Technology | Built | 404 techs in eight tiers; the research rework is designed |
| Institutions, ethics and civics | In progress | Ethics, drift and 30 civics are built; institutions are partly built |
| Peoples | Designed | Five core peoples, humanity and a species creator |
| Genemodding | Designed | A gene pool per species and the Biological path |
| Character | Built | The persona, the personal fleet, skills, companions, heirs, employee modes |
| Politics and factions | Built | Parties, notables, intrigue |
| Diplomacy and war | In progress | Treaties, wars, pacts, vassals and federations are built; laws and intel are designed |
| Crises | Built | Marauders, the awakened remnant, the endgame crisis |
| Precursor powers | Designed | Three powers, the door and the Ascendancy victory |
| The Expanse and psionics | Designed | Psionic energy, the five-step meter, the Manifestation |
| AI empires | In progress | AI empires play the same rules; the AI strength programme has its arena built |
| Flight view | Built | The persona's fleet flown through hyperspace |
| Interface | In progress | The Astrolabe look and the consoles are built; real-space flight, layers and the character creator are designed |
| Graphics and audio | Built | Lit sprites, generated planets, the painted galaxy |
| Ground exploration in 3D | Designed | The renderer and the gameplay hooks are scoped |
| Modding | Built | JSON registries and folder mods; code mods designed |
| Performance | Built | CPU cost is the first constraint and every merge is benched against its budget lines; a second performance pass is planned (`07 D300`) |
| Distribution | Open | Releases 0.1.0 and 0.2.0 are private; the storefront's mechanics are an open question |
