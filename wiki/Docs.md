# Document index

Every document of the project, what it is, whether it is still the authority for its subject, and the wiki page that summarises it. The numbered documents under `docs/` stay where they are and stay the source of truth for rules and decisions: code comments, commit messages and the decision record cite them by number (`01 §9.1`, `07 D278`), so they are never moved or renumbered. The wiki's pages summarise them and link in.

The [doc map](Map) lists every section heading of these documents. The [decision index](Decisions-Index) lists every decision in `07`.

## How to read the "Role" column

| Role | Meaning |
|---|---|
| **Authority** | The source of truth for its subject. When it and a wiki page disagree, it is right and the wiki page is corrected |
| **Record** | A dated record of what was proposed, decided or built. Not edited after the fact, apart from as-built notes |
| **Scope** | An area design written for the owner's calls. Its decided parts are in `07`; its rules are folded into `01` when built |
| **Tracker** | A living summary kept up to date by the spec session |
| **Note** | Research or a diagnosis that informed a decision |

## Root documents

| Document | What it is | Role | Wiki page |
|---|---|---|---|
| README.md | What the game is, how to play a build, how to develop | Authority for build and run instructions | [Project overview](Overview) |
| SPEC.md | The first specification: vision, pillars, inspirations, scope tiers, glossary | Authority for the vision and the glossary; brought up to date on 2026-12-21 | [Vision and pillars](Vision) |
| CLAUDE.md | The rules for implementing sessions | Authority | Tracks and hosts |
| CHANGELOG.md | Changes by release | Record | [Roadmap and status](Design-Roadmap-and-status) |
| CREDITS.md | Code, assets and their licences | Authority | |

## The core specification (`docs/00` to `docs/08`)

| Document | What it is | Role | Wiki page |
|---|---|---|---|
| 00-status.md | The pass log: what was delivered and verified, in order | Record | [Status at a glance](Status) |
| 01-game-design.md | Every game system: rules, formulas, numbers | **Authority** for rules, unless a later `07` decision overrides it | [The game design in one page](Game-design), every page under [design](Design-Index) |
| 02-architecture.md | The simulation core, data model, tick order, determinism, saves, rendering | **Authority** | [Architecture and performance](Design-Architecture-and-performance) |
| 03-tech-stack-tooling.md | The Rust stack, every tool, CI, distribution | **Authority** | [Testing and benchmarking](Engineering-Testing-and-benchmarking) |
| 04-blockers-risks.md | Technical blockers and risks with mitigations | Record | [Architecture and performance](Design-Architecture-and-performance) |
| 05-milestones.md | Every milestone with its acceptance boxes | **Authority** for what a milestone must prove | [Roadmap and status](Design-Roadmap-and-status) |
| 06-data-schemas.md | The shapes of the JSON content | **Authority** | [Modding and data](Design-Modding-and-data) |
| 07-open-decisions.md | The decision record: D1 onward, each with its alternatives | **Authority** for decisions; a later decision overrides an earlier one and overrides `01` | [Decision index](Decisions-Index) |
| 08-cpu-budget.md | The CPU budgets, the refused patterns, how they are measured | **Authority**; outranks feature convenience | [Performance](Engineering-Performance) |

## Area scopes (`docs/09` to `docs/34`)

State is as of 2026-12-21; [Status at a glance](Status) has the detail.

| Document | Subject | Decided in | State | Wiki page |
|---|---|---|---|---|
| 09-scoping-2026-11-02.md | Migration, skill, taxation, citybuilder colonies, holdings and raids, the player character | `07 D26`–`D32` | Built; kept as the rationale | [Pops and society](Design-Pops-and-society), [Colonies and surfaces](Design-Colonies-and-surfaces) |
| 10-graphics-scoping-2026-11-05.md | Graphics, audio and art tooling | `07 D37` | Built (G1–G4) | [Presentation and UI](Design-Presentation-and-ui) |
| 11-combat-engine.md | The tactical combat engine | `07 D48`, `D65`–`D68` | Built (C1, C2) | [Combat](Design-Combat) |
| 12-modding.md | Moddability and simplicity | `07 D49`, `D50` | Built (P2); code mods designed | [Modding and data](Design-Modding-and-data) |
| 13-ships-fleets-megastructures.md | Hulls, fleet structure, megastructures | `07 D69`–`D72`, `D78`–`D82` | Built (H1, S1, S2) | [Ships and fleets](Design-Ships-and-fleets), [Megastructures](Design-Megastructures) |
| 14-resource-model.md | Energy, rare metals, fuels: the 17 commodities | `07 D73` | Built (E1) | [Economy and resources](Design-Economy-and-resources) |
| 15-ground-combat.md | Ground combat on the hex surface | `07 D89`–`D92` | Built (GC1) | [Ground combat](Design-Ground-combat) |
| 16-flight-view.md | The flight view of the persona's fleet | `07 D120`–`D129` | Built (F1); its look and real space followed in HS1 and RS1 to RS3 | [Flight view](Design-Flight-view) |
| 17-civilisations-discovery-terraforming.md | Civics, species, the tech tree, precursors, terraforming | `07 D285`, `D301` and others | Ethics, civics and most of peoples and terraforming built; the rest designed | [Civilisations and species](Design-Civilisations-and-species) |
| 18-presentation-and-ui.md | The immersive presentation pass | `07 D231`, `D232` | Its milestone order was replaced by `docs/23` | [Presentation and UI](Design-Presentation-and-ui) |
| 19-factions-and-characters.md | Political factions and the people in them | `07 D214` | Built (FC1–FC4) | [Factions and characters](Design-Factions-and-characters) |
| 20-tech-hooks.md | Techs whose full effect waits on another system | `07 D278 §7` | A working list for track T | [Progression](Design-Progression) |
| 21-lore-bible.md | The owner's lore: the precursors, the Severance, the door | `07 D280` | Draft; the lore is the owner's to write | [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| 22-ground-3d-scoping.md | Ground exploration and interaction in 3D | `07 D294` | Designed; after release (the owner, 2026-12-04) | [Ground exploration](Design-Ground-exploration) |
| 23-ux-pass.md | The UI/UX pass on track U | `07 D296`, `D304`, `D309` | In progress | [Presentation and UI](Design-Presentation-and-ui) |
| 24-combat-rework.md | Damage types, armour by hit size, the tech curve, 125 weapons | `07 D297`, `D298` | Built (CW0 to CW8); three matchups carried | [Combat](Design-Combat) |
| 25-ai-strength.md | The AI strength programme and competence-first difficulty | `07 D302`, `D303` | In progress (AS0 built) | [AI and victory](Design-Ai-and-victory) |
| 26-research-rework.md | Disciplines, six slots, knowledge and implementation | `07 D314` | RR1 and RR2 built; RR3 designed | [Progression](Design-Progression) |
| 27-scale.md | The scale of money, resources and people | `07 D313` | Scoped on 2026-12-02; the owner answered its five calls the same day; SC1 and SC2 built 2026-12-03 | [Economy and resources](Design-Economy-and-resources) |
| 28-ai-robustness.md | The AI robustness pass: probe suite, consequence preview, solvency, a sparring bot and a playtest protocol (RB0–RB3) | the owner's ask of 2026-12-03 | Accepted (`07 D316`); RB0, RB2 and RB3a built, RB1 parked | [AI and victory](Design-Ai-and-victory) |
| 29-star-types.md | The real range of stars, how they look and what they change | the owner's ask of 2026-12-05 | Built (ST0 to ST3, ST5) | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| 30-galactic-centre.md | Sagittarius A* on the Milky Way | the owner's ask of 2026-12-05 | Built (GC) | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| 31-ship-detail.md | Two design languages for ships and visible fittings | the owner's five calls of 2026-12-05 | In progress; the dressed fleet built 2026-12-15 | [Ships and fleets](Design-Ships-and-fleets) |
| 32-crew.md | Crew: who can man a navy | `07 D320` | Built (CR0 to CR6) | [Ships and fleets](Design-Ships-and-fleets) |
| 33-game-length.md | One pace per game length | `07 D322` | Built (GP0 to GP6) | [Time and modes](Design-Time-and-modes) |
| 34-origins.md | A life path for the persona, a founding story for the empire | the owner's calls of 2026-12-21 | In progress (OR1, OR4, OR5 built) | [Starts and exploration](Design-Starts-and-exploration) |
| 35-guided-first-steps.md | Guided first steps: the game points at its real controls one at a time | the owner's calls of 2026-12-21 | In progress (faction mode built; the persona kits written, waiting for their tests) | [Presentation and UI](Design-Presentation-and-ui) |
| 37-prose-style.md | How the game's events and descriptions are written: the rules, with examples | the owner's ask of 2026-12-21 | Accepted in part ("Plain first", rule 11); she reviews the rest in play | [Events and crises](Design-Events-and-crises) |
| 38-ground-textures.md | Real ground and building textures for the colony's 3D board, by terrain, planet class and preset (TX2) | the owner's ask of 2026-12-21 | Sample approved 2026-12-21; build plan in §8, steps 1 to 3 built, and the cities' textures and shadows and the special buildings on their places (§10, 2026-12-24); the PC's finer detail approved 2026-12-22 (§4.1, §4.2), settlement stages and ages built (§9) | [Colonies and surfaces](Design-Colonies-and-surfaces) |
| 39-texture-system.md | Large textures: budgets, master images, packing, loading | the owner's calls of 2026-12-21 (`DESIGN`) | In progress (packing, and loading for ships, ground and garments, built) | [Architecture and performance](Design-Architecture-and-performance) |
| 40-specialist-ships.md | Jobs for the Passenger Liner, Salvage Ship, Explorer and Tug, cradles, utility fleets, and the persona effects nothing reads | `07 D324`, `D335` | In progress (SP1 built: Tug, Explorer; SP2: Salvage Ship) | [Ships and fleets](Design-Ships-and-fleets) |
| 41-world-in-3d.md | What in the world is still drawn flat, how its 3D models get made, the order, and the whole-frame speed line | – | In progress: ships, starbases, habitats and small stations as models, the star's light on them, smooth edges, engine plumes, the worlds' pictures and hyperspace's clouds are built | [Presentation and UI](Design-Presentation-and-ui) |
| 42-hyperspace.md | Hyperspace as a place of its own: its look, scale and pace, the settled rules, and the steps | the owner's calls of 2026-12-22 (`DESIGN`) | In progress: the scene, its clouds with depth and the ships' movement are in the game; of the rules, computer empires build and mend beacon roads | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| 43-escort-contract.md | The escort contract: the freighter, sailing with it, the attack, pay and the test before its gate | the spec session, 2026-12-23 | Built and merged, 2026-12-24 (save 102) |
| 44-war-work.md | War contracts (Blockade, Raid, Defend); the letter of marque, set aside | approved (track ST) | The three contracts are in `main`: every limit held but the floor of 300 a year. A Raid that pays by the tonne is on `track-st-raid`, judged 2026-12-25: every limit holds |
| 45-opening-film.md | The opening film, set to the whole of "First Light Particles": the song's times, the two times its title is sung, ten takes, what the renderer lacks, what has to be rebuilt in film quality | the owner's asks of 2026-12-21 and 2026-12-25 | Draft; nothing filmed or built | [Presentation and UI](Design-Presentation-and-ui) |

## The design tracker

| Document | What it is | Role | Wiki page |
|---|---|---|---|
| DESIGN.md | The pillars table with a state per pillar, the open questions for the owner, the autonomous calls for her review, and the change log of every owner call | Tracker, updated in the same commit as every call | [Status at a glance](Status), [Vision and pillars](Vision) |

## Dated records

| Folder | What it holds |
|---|---|
| docs/daily/ | One summary per day from 2026-11-30 to 2026-12-03: changes merged, the owner's decisions, autonomous calls, issues tracked. 2026-11-30, 2026-12-01, 2026-12-02, 2026-12-03, and the questions of 2026-12-04. Later days are in the session logs |
| docs/release/ | The notes of the first releases: 0.1.0, 0.2.0; the known balance gaps for testers; `README.txt`, which ships in every package. Later releases are described in `CHANGELOG.md` |
| `docs/screens/` | Screenshots taken on the host for each milestone, one folder per milestone (`g1` to `g4`, `c1`, `c2`, `h1`, `s1`, `s2`, `f1`, `gc1`, `m8c`, `m12b`, `m14`, `p2`, `r1`, `r2`, `t4`, `u1`, `uf1` to `uf3`, `d307`, `d310`). [Visual aids](Visuals) shows a selection |

## Research notes (`docs/research/`)

| Note | Subject | Informed |
|---|---|---|
| 2026-11-01-platform-constraints.md | Browser facts verified on 2026-11-01 | `04` |
| 2026-11-01-rust-ecosystem.md | Rust crates and versions | `03` |
| 2026-11-01-tech-landscape.md | Engines and frameworks considered | `03` |
| 2026-11-01-review-pass-1.md to pass 4 (2, 3) | Four independent reviews that recomputed the specification's arithmetic | `01` |
| 2026-11-02-sim-engine-scope.md | The simulation engine | `07 D21` |
| 2026-11-13-character-starsector-mountblade.md | The persona, against Starsector and Mount & Blade | `07 D47` |
| 2026-11-16-scifi-ui-references.md | A survey of 13 interface references | `07 D231` |
| 2026-11-16-supply-diagnosis.md | Why supply stalled | `07 D161` |
| 2026-11-17-stuck-builds-diagnosis.md | Why builds stuck | `07 D163` |
| 2026-11-18-core-offloading-scope.md | Using several cores | `07 D240` |
| 2026-11-18-huge-dispatch-profile.md, economy, timers | Profiles of the Huge galaxy at year 300 | `07 D234` |
| 2026-11-18-rule-change-bundle.md | Rule changes that move the determinism hashes | The spec session's merges |
| 2026-11-19-shortage-diagnosis.md, options | Market shortages against M14's box | `05 M14` |
| 2026-11-20-energy-price-and-rare-metals.md | The energy price and rare metals | The economy balance pass |
| 2026-11-29-game-feel-ui.md, references | Why the interface read as a program, and what makes one read as a game | `07 D304` |
| 2026-12-04-soundtrack.md, loop candidates | A full soundtrack with peace and war pools: 32 candidate tracks, sizes, web options, playback design | `07 D238` |
| 2026-12-23-free-exploration.md | What a trip off the roads meets today, measured, and a proposal to make it risky but rewarding | `42 §7`, `01 §2.1`; built, for the owner's review |

## Outside the repository

- **The sessions' shared notes folder** on the development PC holds hand-over notes, gate logs and scope drafts. It is working material: anything that matters is brought into `docs/`.
- **The GitHub Wiki** of the private repository and the public repository `magna-dominia-astralia-wiki` are generated copies of this wiki. See [Conventions](README).

## Related pages

- [Home](Home)
- [Doc map](Map)
- [Decision index](Decisions-Index)
- [Project overview](Overview)
