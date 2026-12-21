# Vision and pillars

This page states what Magna Dominia Astralia is meant to be: the game in one paragraph, the constraint that governs every decision, the six founding pillars, and the directions the owner has added since the first specification. It quotes the sources and says where each statement is recorded. For how the systems fit together, see [The game design in one page](Game-design). For what is built, see [Status at a glance](Status).

## The game in one paragraph

From the design tracker (`docs/DESIGN.md`, "The game in one paragraph"):

> **Magna Dominia Astralia**: a Starsector/Stellaris hybrid with ideas of its own: a deterministic daily-tick sim playable turn-based or in real time, with CPU cost as the first constraint. You play a **character** with a personal fleet who can run an empire as deeply as they choose, delegating as it grows. You cross a **dangerous hyperspace** whose currents bend the corridors empires build. You run a **physical economy** where every unit is somewhere and moves by shipment, now on an **energy-backed currency**. You fight battles you can **play, watch or simulate** on one tactical engine. And it should be as **moddable** as its reference games.

The game was named Magnum Dominium Astrale on 2026-11-13 (`07 D1`) and renamed by the owner on 2026-11-16 (`07 D233`).

## The governing constraint

"Maximum complexity, minimum overhead" is a hard constraint, read three ways (`SPEC.md §1`):

| Overhead | What it means | Where it is enforced |
|---|---|---|
| **CPU** | The simulation stays cheap through the whole game on the largest galaxy. No per-entity per-tick polling, no stop-the-world recalculation, no redraw when nothing changed. The owner's ceiling is 15 seconds per late-game year. | `docs/08-cpu-budget.md`, which outranks feature convenience; the bench rows of the gate. See [Performance](Engineering-Performance) |
| **Player** | Complexity comes from systems interacting, and every recurring small decision has an automation default the simulation performs by itself. The player steers and the simulation runs. | Each feature states its automation default. See [Time and modes](Design-Time-and-modes) |
| **Developer** | One language (Rust), no game engine, content as data, a deterministic simulation with a headless runner, so balance and regression testing are scripts. Minimal lines of code. | `CLAUDE.md`; the gate. See [Architecture and performance](Design-Architecture-and-performance) |

## The six founding pillars

The pillars are quoted from `SPEC.md §2`. The right-hand column says how each stands on 2026-12-21.

| # | Pillar | In the specification's words | How it stands |
|---|---|---|---|
| 1 | **Economy is the spine** | Everything a player does moves goods, prices, pops and credits. Military, diplomacy and research exist to shape the economy and are paid for by it. | Built. The economy runs on 17 commodities and an energy-backed currency (`docs/14`, `07 D73`). [Economy and resources](Design-Economy-and-resources) |
| 2 | **Trade is physical and visible** | Goods are produced at one market and consumed at another. They can be pirated, blockaded, taxed and subsidised, and the flows are drawn on the map. | Built. Goods travel by hyperspace routes, not lanes (`07 D43`), and since `07 D39` nothing teleports: every construction draws from its own system. [Trade and logistics](Design-Trade-and-logistics) |
| 3 | **Civilisations progress, not just grow** | Technology, institutions, government, ethics and eras change what an empire is, and pops push back. | Built and widened: a tech tree of 415 techs that climbs the Kardashev scale (`07 D278`), great works (`07 D277`), parties and notables (`docs/19`). [Progression](Design-Progression) |
| 4 | **Planets are places, and the home system is the first map** | Each planet has a surface of hexes. Empires begin as near-space civilisations that must exploit their own system before they earn interstellar flight. | Built. [Colonies and surfaces](Design-Colonies-and-surfaces), [Starts and exploration](Design-Starts-and-exploration) |
| 5 | **One simulation, two clocks** | Real time with pause and turn-based are two controllers over one deterministic tick loop. No system is written twice. | Built. [Time and modes](Design-Time-and-modes) |
| 6 | **Native-first, browser-capable, always cheap** | One Rust codebase ships a desktop binary and a WebAssembly build. Idle costs nothing. | Built. Since 2026-11-18 the native client is the real target and the web build stays single-threaded (`07 D240`). [Architecture and performance](Design-Architecture-and-performance) |

## What the owner has added since the specification

The specification of 2026-11-01 describes an economy-first 4X. The owner's later calls gave the game its own shape. Each row is a direction she set, with the decision that records it.

| Direction | What it means | Recorded in |
|---|---|---|
| **A character at the centre** | The player is a persona with a personal fleet, skills that grow by use, companions and heirs, who may run an empire, serve in one or stay independent. The persona is a force multiplier in economics and diplomacy and an X-factor in war. | `07 D31`, `D44`, `D47`, `D295`; [Factions and characters](Design-Factions-and-characters) |
| **A dangerous hyperspace** | No hyperlanes. Hyperspace is an open grid with storms and currents, corridors that empires build and the currents wear down, and a deep space that grows more dangerous and more rewarding with distance. | `07 D43`, `D45`; [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| **Energy backs the currency** | Energy is a physical commodity that backs credits, with diminishing returns, and moves between systems only as charged cells. | `07 D73`, `docs/14`; [Economy and resources](Design-Economy-and-resources) |
| **Battles to play, watch or simulate** | One deterministic tactical engine serves the player's battles in all three ways, with a calibrated resolver for every other battle. | `07 D48`, `docs/11`; [Combat](Design-Combat) |
| **A game made to be modded** | Content is JSON in registries, mods are folders of patches, and sandboxed WebAssembly code mods are planned for 1.0. | `07 D49`, `docs/12`; [Modding and data](Design-Modding-and-data) |
| **The Kardashev climb and the great works** | Research climbs from Type 0 to Type III, and each step needs a great work: the Dyson Swarm, the Dyson Sphere, the Star Lattice. The great works (Opera Astralia) come in four scales. | `07 D277`, `D278`; [Megastructures](Design-Megastructures) |
| **An endgame with a story** | Three precursor powers to defeat, a door to open, and the Expanse, a third realm reached through psionics. | `07 D280`, `D281`, `docs/21`; [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| **An AI that is strong before it is given bonuses** | Difficulty below the default makes the AI play worse. The default and Hard play at full strength with no bonuses. Only the top tiers get a resource edge. | `07 D302`, `D303`, `docs/25`; [AI and victory](Design-Ai-and-victory) |
| **A look of its own** | The owner's two goals for the interface, in her words: "make the UX/UI sleek, thematic, and visually appealing based on this game's theme and atmosphere (space exploration/colonization), but also with a bit of elegance and aesthetic flourish to differentiate", and "easy to learn, hard to master". Her direction for its feel is "imagery and material over ornament". | `docs/23`, `07 D296`, `D304`; [Presentation and UI](Design-Presentation-and-ui) |
| **The ground in 3D** | Ground exploration and interaction in 3D is a large expansion planned for after release (the owner, 2026-12-04). The colony's hexes are already a 3D board. | `docs/22`, `07 D294`; [Ground exploration](Design-Ground-exploration) |
| **Games of any length** | One pace for each of five game lengths, from 200 to 800 years, so that progress stretches while ships, battles and people keep real time. | `07 D322`, `docs/33`; [Time and modes](Design-Time-and-modes) |
| **Stars and a sky that are real** | Star types, colours, sizes and the night sky come from real figures, "as accurate as possible to real stars". | `docs/29`, `docs/30`; [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| **Detailed, high-quality textures** | The owner on 2026-12-21: "the detailed, high quality textures are the big things I feel like we need to land the feel I'm looking for". | `DESIGN.md`; [Presentation and UI](Design-Presentation-and-ui) |
| **An empire with an origin, a person with a past** | Origins become a founding story for the empire and a life path, picked step by step, for the persona. | `docs/34`; [Starts and exploration](Design-Starts-and-exploration) |

## What is taken from each inspiration

From `SPEC.md §3`:

| Source | Taken | Deliberately left behind |
|---|---|---|
| Stellaris | Pops, strata and jobs; districts and buildings; anomalies and archaeology; traditions and ascension (as institutions); ethics and factions; ship designer; situations; starbases | Real-time only; per-planet micromanagement at scale; 3D galaxy; empire-wide abstract stockpile for *every* resource |
| Starsector | Per-market supply and demand; accessibility; shortages with teeth; piracy that feeds on trade; colony stability; physical trade fleets | Nothing now. The first scope left out piloted combat and exploration as a single ship; the owner brought both in (battles you can play, `docs/11`; the flight view, `docs/16`) |
| Civilization | Turn structure with simultaneous resolution; eras; policies and governments as discrete choices; tile-based terrain exploration (applied to planet surfaces); score victory | One-unit-per-tile tactical warfare; city-by-city builds |

## Scope

The specification defines three tiers (`SPEC.md §4`): an **MVP** that an outside tester can play for two to three hours, **1.0** with the full feature set, and **post-1.0** work the architecture must not preclude (lockstep multiplayer, a mobile layout, a Steam release). Later decisions moved items between the tiers. [Roadmap and status](Design-Roadmap-and-status) lists what moved and every milestone.

## How the vision is kept

The owner sets the direction and makes every design call. Each call is put to her as a short multiple choice with a recommended option, recorded in the decision record (`docs/07-open-decisions.md`) with the alternatives, and summarised in the tracker (`docs/DESIGN.md`) in the same commit. The [decision index](Decisions-Index) lists all of them. A later decision overrides an earlier one and overrides `docs/01-game-design.md` until it is folded in.

## Sources

- SPEC.md: §1 vision, §2 pillars, §3 inspirations, §4 scope tiers
- DESIGN.md: the game in one paragraph, the pillars table
- 07 Decisions: D1, D3, D31, D39, D43, D44, D45, D47, D48, D49, D73, D233, D240, D277, D278, D280, D281, D284, D294, D295, D296, D302, D303, D304
- 22 Ground exploration in 3D, 23 The UI/UX pass

## Related pages

- [Home](Home)
- [The game design in one page](Game-design)
- [Status at a glance](Status)
- [Design index](Design-Index)
- [Decision index](Decisions-Index)
