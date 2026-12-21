# The game design in one page

This page gives the whole design of Magna Dominia Astralia at one level of detail: what the player does, how the systems feed each other, the arc of a game and how it ends. Each system has its own page with the rules, linked from the table below and from the [design index](Design-Index). The exact rules and numbers stay in `docs/01-game-design.md`, and the owner's decisions in `docs/07-open-decisions.md`. For why the game is shaped this way, see [Vision and pillars](Vision).

## What the player does

The player is a **persona**: one character with a personal fleet, who can lead an empire, serve in one as a commander or a leader, or stay independent (`01 §19`, `07 D31`). The persona acts where their fleet is and delegates the rest to governors, officers and automation defaults, so the game can be played close to the ground or from the top (`07 D44`).

An empire starts as a near-space civilisation in one home system, with four colonies on its planets and moons, and has to work that system before it earns interstellar flight (`07 D20`, `01 §3`). From there it surveys other systems, crosses hyperspace, founds colonies and starbases, joins its markets into a trade network, and deals with its neighbours by treaty or by war.

The simulation advances one day at a time. The same simulation plays in real time with pause or in turns (`01 §1`). A game runs 200 to 800 years, 450 by default; progress stretches with the length and action does not (`07 D322`). Every recurring small decision has an automation default.

## How the systems feed each other

```mermaid
flowchart TD
    POPS["Pops and society<br/>cohorts, jobs, happiness, ethics"]
    COL["Colonies and starbases<br/>hex surfaces, districts, buildings"]
    ECO["Economy<br/>17 commodities, a market per colony,<br/>energy-backed credits"]
    TRADE["Trade and logistics<br/>hubs, freight, piracy"]
    HYPER["Galaxy and hyperspace<br/>routes, weather, corridors, deep space"]
    RES["Progression<br/>tech tree, institutions, the Kardashev climb"]
    WORKS["Great works<br/>70 works in four scales"]
    NAVY["Ships and fleets"]
    WAR["Combat and ground combat"]
    DIP["Diplomacy and war"]
    POL["Factions and characters<br/>parties, notables, the persona"]
    EVT["Events and crises<br/>precursors, the Expanse"]

    POPS -->|work the jobs| COL
    COL -->|produce and consume| ECO
    ECO -->|wages, goods, taxes| POPS
    ECO -->|exports| TRADE
    TRADE -->|imports| ECO
    HYPER -->|sets every route's days and risk| TRADE
    ECO -->|research points, energy| RES
    RES -->|unlocks| WORKS
    RES -->|unlocks| NAVY
    ECO -->|bills drawn from local markets| WORKS
    WORKS -->|energy, goods, the next Kardashev type| ECO
    ECO -->|alloys, components, fuel, upkeep| NAVY
    NAVY --> WAR
    HYPER -->|routes and intercepts| NAVY
    WAR -->|systems and colonies change hands| DIP
    DIP -->|pacts, embargoes, open borders| TRADE
    POPS -->|ethics and wealth form parties| POL
    POL -->|approval, consent, unrest| DIP
    POL -->|the persona's skills reach the empire| ECO
    EVT -->|pressure and rewards| WAR
    EVT -->|discoveries| RES
```

Three rules hold the diagram together:

- **Nothing teleports.** Every unit of every good is in a market or in a ship. A construction draws its bill from its own system's market, and anything missing has to be shipped in (`07 D39`).
- **One pathway for effects.** A tech, a policy, a great work or a skill acts through modifier rows, and every number in the interface shows the stack of rows behind it (`01 §9`, `CLAUDE.md`).
- **The AI plays the same game.** AI empires use the same commands, markets and rules as the player, and plan once a month (`01 §13`, `docs/25`).

## The systems, one line each

| System | In one line | Page |
|---|---|---|
| Time and modes | A daily tick; real time with pause or turns over one simulation; five game lengths | [Time and modes](Design-Time-and-modes) |
| Galaxy and hyperspace | A generated galaxy with no lanes: a hyperspace grid with weather, built corridors and deep space | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| Starts and exploration | A pre-FTL opening in the home system, the Sol start, survey, sensors and fog | [Starts and exploration](Design-Starts-and-exploration) |
| Flight view | The persona's fleet flown in 3D through hyperspace and inside systems, beside the strategic map | [Flight view](Design-Flight-view) |
| Colonies and surfaces | Hex surfaces on a 3D board, with placed districts and buildings, domes, habitats, expeditions and terraforming | [Colonies and surfaces](Design-Colonies-and-surfaces) |
| Pops and society | Cohorts by species and stratum, jobs, happiness, migration, taxation, robots and synthetics | [Pops and society](Design-Pops-and-society) |
| Starbases | Small colonies that hold the claim to a system, in eight sizes | [Starbases](Design-Starbases) |
| Economy and resources | 17 commodities, a market with prices at every colony, credits backed by energy | [Economy and resources](Design-Economy-and-resources) |
| Trade and logistics | Hubs and spokes, a dispatcher that ships real cargo, piracy, trade fleets | [Trade and logistics](Design-Trade-and-logistics) |
| Ships and fleets | 98 named hulls in six lineages, fitting, crew, escorts, a fleet hierarchy with doctrine | [Ships and fleets](Design-Ships-and-fleets) |
| Combat | One tactical engine to play, watch or simulate, and a calibrated resolver for the rest | [Combat](Design-Combat) |
| Ground combat | A front across the invaded colony's hex surface, resolved daily; partisans after a conquest | [Ground combat](Design-Ground-combat) |
| Megastructures | The great works (Opera Astralia): staged constructions in four scales | [Megastructures](Design-Megastructures) |
| Progression | A tech tree of 415 techs, institutions, civics, policies, eras, the Kardashev climb | [Progression](Design-Progression) |
| Civilisations and species | The peoples, traits, gene pools, ethics, civics, first contact and discovery | [Civilisations and species](Design-Civilisations-and-species) |
| Factions and characters | The persona, leaders, parties, notables, intrigue | [Factions and characters](Design-Factions-and-characters) |
| Diplomacy and war | Opinion, treaties, pacts, vassals, federations, war goals and peace | [Diplomacy and war](Design-Diplomacy-and-war) |
| Events and crises | The event grammar, situations, archaeology, marauders and the endgame crises | [Events and crises](Design-Events-and-crises) |
| Precursors and the Expanse | Three precursor powers, the door, psionic energy and the Manifestation | [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| AI and victory | How AI empires plan, the difficulty levels, and how the game is won | [AI and victory](Design-Ai-and-victory) |
| Presentation and UI | The Astrolabe look, the consoles, the galaxy's look, audio | [Presentation and UI](Design-Presentation-and-ui) |
| Ground exploration | Exploring and acting on the ground in 3D (designed) | [Ground exploration](Design-Ground-exploration) |
| Modding and data | JSON content, registries, folder mods | [Modding and data](Design-Modding-and-data) |
| Architecture and performance | The crates, determinism, saves and the CPU budget | [Architecture and performance](Design-Architecture-and-performance) |

Which of these are built is on [Status at a glance](Status).

## The arc of a game

A game runs from the home system to the Kardashev scale's third type. The tech tree is divided into three ages, and an empire cannot research the next age's tiers until it has taken the Kardashev type that opens them (`01 §9.1`, `07 D278`).

![The Kardashev climb from Type 0 to Ascendant](img/kardashev.svg)

| Age | Tech tiers | What the empire is doing | What ends it |
|---|---|---|---|
| Toward Type I | 0 to 3 | Working the home system, the first jump, the first colonies and trade routes, the first wars | The Dyson Swarm finished, and a rating of 1.0 |
| Toward Type II | 4 and 5 | An interstellar economy, corridors and Hyperspace Locks, the larger great works | The Dyson Sphere finished, and a rating of 2.0 |
| Toward Type III | 6 and 7 | The Grandia works, strategic weapons, the precursor powers | The Star Lattice finished, and a rating of 3.0 |

Past Type III, an empire with five active Grandia works is Ascendant (`07 D277`). The rating is read once a year from the energy an empire's markets make, so the climb is an economic achievement before it is a research one. [Progression](Design-Progression) has the rules and [Megastructures](Design-Megastructures) the works.

## How a game ends

| Ending | State on 2026-12-21 | Source |
|---|---|---|
| Score at the end year | Built (M14) | `01 §14` |
| Domination: 60% of all colonies held for a year | Built (M14) | `01 §14` |
| Economic victory: half of all trade through your hubs for 20 years | Built (M14) | `01 §14` |
| The Threshold: finishing the last great work, after the precursor powers are dealt with | Built (PR4, 2026-12-08 and 2026-12-09) | `07 D280` |

[AI and victory](Design-Ai-and-victory) has the conditions. [Precursors and the Expanse](Design-Precursors-and-the-expanse) has the endgame's structure.

## Sources

- SPEC.md
- DESIGN.md: the pillars table
- 01 Game design: §1 time, §3 the opening, §9 progression, §13 AI empires, §14 victory, §19 the persona
- 07 Decisions: D20, D31, D39, D44, D277, D278, D280
- `data/content/techs.json` (`research.kardashev`), `data/content/megastructures.json`, `data/content/commodities.json`

## Related pages

- [Home](Home)
- [Vision and pillars](Vision)
- [Status at a glance](Status)
- [Design index](Design-Index)
- [Visual aids](Visuals)
