# Status at a glance

As of 2026-12-02, every MVP milestone of Magna Dominia Astralia is built and merged into `main`, and a whole game can be played natively or in a browser; M14 (MVP release 0.1) still waits on external testers and a production web deploy (`05 M14`). The latest release is 0.2.0, deployed privately on 2026-11-23 to a GitHub release and the invite-only tester room (`00-status`). Since then `main` has gained the tech tree rework, the great works expansion, crises, ethics and civics, robots and synthetics, escorts and the first combat-rework phases, reaching save version 59 on 2026-12-01 (daily 2026-12-01). Five tracks are building as of 2026-12-02: the economy AI's first step (P), institutions (M), the combat rework (C), the research rework's scope (T) and the UI pass (U).

## Systems

States follow `DESIGN.md`'s key: **built** (merged into `main` and verified), **in progress** (on a track, or partly merged), **designed** (specified, not started), **open** (an owner call is pending). `DESIGN.md`'s Pillars table has stale cells; the states below are checked against `00-status`, the change log and `git log main` (see [Roadmap and status](Design-Roadmap-and-status#discrepancies-noted)).

| System | State | What exists as of 2026-12-02 | What is designed and not built | Page |
|---|---|---|---|---|
| Time and modes | built | A daily tick played in real time (RTS) or turn-based (TB) over one deterministic sim; the clock pauses in the player's battles (`01 §1`). | Nothing recorded in the sources read. | [Time and modes](Design-Time-and-modes) |
| Galaxy and hyperspace | built | No hyperlanes: a hyperspace grid with monthly weather, corridors, warp and Gateways (M8c, 2026-11-13). Sol starts use a measured Milky Way and spirals have sharper arms (`07 D305`, 2026-11-30); Ellipticals are densest at the core (2026-12-01). | A fix for Elliptical home systems landing on the sparse rim (daily 2026-12-01). | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| Deep space | built | Depth from charted space, attrition, encounters, caches and deep outposts (M8c, `07 D45`). | Nothing recorded in the sources read. | [Galaxy and hyperspace](Design-Galaxy-and-hyperspace) |
| Starts | built | The standard origin and the Sol start (M9), with Sol on the Milky Way's Orion Spur (`07 D305`); an Origin picker on the new-game screen (2026-12-01). | Lore and Sandbox galaxies with five core peoples (`07 D285`). | [Starts and exploration](Design-Starts-and-exploration) |
| Colonies and surfaces | built | Hex surfaces with placed districts, domes, habitats and starbase colonies; job priorities the player sets, empire-wide with colony overrides (`07 D307`, 2026-12-01). | Terraforming (TF1, `07 D283`). | [Colonies and surfaces](Design-Colonies-and-surfaces) |
| Starbases | built | Starbases as small colonies in eight sizes (M8b) and stations of sections (ST1, `07 D284`, 2026-11-24). | Nothing recorded beyond ST1's numbers, which are in `D284` for review. | [Starbases](Design-Starbases) |
| Physical logistics | built | Every construction draws from its own system; imports move through the trade network (M8b, `07 D39`). | Nothing recorded in the sources read. | [Trade and logistics](Design-Trade-and-logistics) |
| Resource model | built | 17 commodities with energy backing the currency (E1, 2026-11-14). | The scale of money, resources and people (`07 D313`): SC1 and SC2 built 2026-12-03; SC3 and SC4 to come. | [Economy and resources](Design-Economy-and-resources) |
| Economy and AI governance | in progress | The supply-aware governor and AI budget (M9, `07 D237`); job priorities (`07 D307`). | The economy AI (`07 D308`): step 0 and the forecast were dropped on 2026-12-02; the AI's price fix merged on 2026-12-03; job priorities were stopped by their probe, and the cash reserve half goes on as R2 (below its reserve, an AI's other upkeep orders wait too; the owner, 2026-12-03); a read-only look asks why AIs don't build more workplaces; K-pace (Type II for AI empires) merged 2026-12-02 with the AI-planning row carried over its limit. | [Economy and resources](Design-Economy-and-resources) |
| Markets and trade | built | Per-colony markets, hub-and-spoke trade on hyperspace routes, piracy by region; trade fleets, subsidies, the Galactic Exchange and smuggling (M17); piracy at scale (P-DELIV, `07 D291`, 2026-11-26); the dispatch rework (PERF-D, 2026-11-27). | Nothing recorded in the sources read. | [Trade and logistics](Design-Trade-and-logistics) |
| Ships and fleets | built | H1's hull catalogue on six classes and lineages; the fleet hierarchy (2026-11-14); in-place refits (`Ships::refit`, H2c, 2026-12-01). | CW3's roster of 125 weapons (`07 D298`). | [Ships and fleets](Design-Ships-and-fleets) |
| Ship progression (escorts) | in progress | Escorts in clamps (H2a, 2026-11-30), in combat (H2b, 2026-12-01), AI carriers and the Integrated Escorts research (H2c, 2026-12-01) (`07 D288`). | H2d (the AI's capital lean and consolidation) and H2e (the designer and fleet-manager UI). | [Ships and fleets](Design-Ships-and-fleets) |
| Combat | in progress | One tactical engine (C1, C2) and a calibrated resolver; the rework's probes (CW0, 2026-11-28) and damage model with three types and armour by hit size (CW1, 2026-11-30). | CW2, statuses and synergy, merged 2026-12-02; CW3–CW6 (`docs/24`, `07 D298`). | [Combat](Design-Combat) |
| Great works (Opera Astralia) | built | S1 and S2; the Dyson Swarm and Sphere (T5b); `07 D277`'s phases O1–O6b, merged 2026-11-27 to 2026-11-30, including restoration, capture and the AI and UI sides. | The precursor works with the precursor powers; the weapons' numbers and the names wait for the owner. | [Megastructures](Design-Megastructures) |
| Robots and synthetics | built | Robots (SY1a, 2026-11-26) and synthetics with four rights grades (SY1b, 2026-11-27) (`07 D289`). | The Synthetic path's projects. | [Pops and society](Design-Pops-and-society) |
| Genemodding | designed | Nothing built. | The gene pool and the Biological path, GM1–GM4 (`07 D286`). | [Civilisations and species](Design-Civilisations-and-species) |
| Peoples | designed | The species content of M14's front end. | Five core peoples and humanity, a species creator, SP1a–SP1d (`07 D285`). | [Civilisations and species](Design-Civilisations-and-species) |
| Precursor powers | designed | M20c's remnant crisis, a sealed system that wakes (2026-11-26). | The Concord remnant, the Automata, the Elder work and the Ascendancy victory, PR1–PR9 (`07 D280`, `docs/21`). | [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| The Expanse and psionics | designed | Nothing built. | Psionic energy, the five-step meter and the Manifestation, X1–X5 (`07 D281`). | [Precursors and the Expanse](Design-Precursors-and-the-expanse) |
| Technology | built | An open tree of 404 techs with insight, diffusion and Kardashev gates (T1–T5c, 2026-11-23 to 2026-11-27, `07 D278`). | The research rework: disciplines, six slots, knowledge and implementation (`07 D314`, `docs/26`, 2026-12-02). | [Progression](Design-Progression) |
| Institutions, ethics and civics | in progress | Institutions replacing traditions, I1+I3 (`07 D282`, 2026-12-01); ethics drift and 30 civics (M15a–c, `07 D301`, 2026-11-29 and 2026-11-30). | I2a is built (2026-12-02); I2b–I5. | [Progression](Design-Progression) |
| Character | built | The persona (M12a, M12b), employee modes (M16), the force-multiplier phase (M12c phase 2, 2026-11-28) and twelve placeholder origins (M15d, 2026-12-01). | The live 3D character creator (CC, `07 D296`). | [Factions and characters](Design-Factions-and-characters) |
| Politics and factions | built | Parties, blocs, notables, civil-war sides, intrigue and lords (FC1–FC4, 2026-11-19 to 2026-11-22). | Nothing recorded in the sources read. | [Factions and characters](Design-Factions-and-characters) |
| Diplomacy and war | in progress | Diplomacy and war (M10); pacts, vassals and federations (M18a–c, 2026-11-23 and 2026-11-24); a war declared mid-flight reruns hyperspace routes (2026-11-30). | M18d (laws) and M18e (intel). | [Diplomacy and war](Design-Diplomacy-and-war) |
| Crises | built | Marauders, the remnant, the Incursion, the Star Eaters and the Machine Uprising with escalation, a crisis panel and AI response (M20a–e, 2026-11-25 to 2026-11-29, `07 D287`). In an all-AI galaxy the Incursion ends every AI empire; on 2026-12-02 the owner chose to teach the AI to fight back, and on 2026-12-03 only to hold out while the player closes the portals; written, not compiled. | The Otherworlders and the Manifestation with the precursor and Expanse phases. | [Events and crises](Design-Events-and-crises) |
| AI empires | in progress | AI empires and headless balance (M9); the AI strength arena, 32 reason codes and a baseline audit (AS0, 2026-12-01). | AS1–AS5 and competence-first difficulty (`docs/25`, `07 D302`, `D303`). | [AI and victory](Design-Ai-and-victory) |
| Interstellar travel view | built | The flight view of the persona's fleet in hyperspace (F1, 2026-11-15). | Real space inside a system (RS, `07 D296`). | [Flight view](Design-Flight-view) |
| Ground combat | built | A daily front across the colony's hex surface (GC1, 2026-11-14). | Nothing recorded in the sources read. | [Ground combat](Design-Ground-combat) |
| Ground exploration in 3D | designed | Nothing built. | A 3D diorama over the hex sim, then real-time ground battles, GR0–GR3 (`07 D294`, `docs/22`). | [Ground exploration](Design-Ground-exploration) |
| UI | in progress | The Astrolabe theme (U1), layers as lenses and the 2.5D camera (R2), game feel, panel material, the painted galaxy and console heroes (UF1–UF3, UF2b, UF2c), and ships as 3D models in the Fleets hero and the designer (R3a, `07 D311`) with hull shapes and paint (R3b, `07 D312`), 2026-11-28 to 2026-12-03. | U2a–U2c, UL, RS, R3, CC, U3, UF4 (`docs/23 §8`). | [Presentation and UI](Design-Presentation-and-ui) |
| Graphics and audio | built | Lit sprites, GPU planets, motion and sound (G1–G4); the `wgpu` renderer with HDR and bloom and the Blender asset pipeline (R1, A1, 2026-11-28). | 3D models and planets in R3. | [Presentation and UI](Design-Presentation-and-ui) |
| Modding | built | Folder mods with patches, data registries with caps, saves keyed by name (P2). | WebAssembly code mods in 1.0; data packs (M21). | [Modding and data](Design-Modding-and-data) |
| Performance | built | The exact single-thread economy (P1), Huge-scale fixes (HP1), the dispatch rework (PERF-D). | PERF-2, a performance and code-shortening pass once the systems are final (`07 D300`). | [Architecture and performance](Design-Architecture-and-performance) |
| Distribution | open | Releases 0.1.0 and 0.2.0 as private GitHub releases and in the tester room. | The storefront's mechanics, the production web deploy, the Windows installer and code signing (`07 D9`, `D270`). | [Roadmap and status](Design-Roadmap-and-status) |

## Tracks

| Track | Branch | Last merged into `main` | Next |
|---|---|---|---|
| P | `track-p` | AS0, the AI strength arena (2026-12-01) | the vault fix, the AI's price fix and the governors' 30-day stock-cover rule merged 2026-12-03, the price fix on the owner's accepting its missed AI-planning rule (K-pace merged 2026-12-02; `07 D308` goes on as R2, the cash reserve, with a look at why AIs don't build workplaces) |
| M | `track-m` | SC2, personal money (2026-12-03) | I2b |
| C | `track-c` | the pirate raider loop's fix (2026-12-03, `07 D315`) | CW3's weapon roster with track T, CW3a first |
| T | `track-t` and phase branches | T5c (2026-11-27); the research rework's scope reached `main` as docs on 2026-12-02 (`07 D314`) | The sources read do not set a next build; `track-t-gate-strings` (hint strings and a datacheck rule) is not merged |
| U | `track-u`, `track-u-uf2c` | U2a's groups 1 and 2, PL1a and PL1b (the system view and the Empire banner) (2026-12-03) | U2b–U2c (`07 D309`); PL2 (the front menu, then the research tree) (`docs/23 §8`) |
| Gates and benches | `track-t-gates`, `track-t-det-armies` | `tools det`'s sturdier scripted war (2026-12-02) | nothing queued |

## Waiting on the owner

**Release and admin**
- Three external testers and the production web deploy, M14's open boxes (`05 M14`).
- The storefront's mechanics (`07 D9`) and code signing (`07 D270`).
- Whether `CLAUDE.md` should say nine crates, and track T's `-Quick` line for it (`DESIGN.md`).

**Reviews of calls already made**
- The `07` call sets D34–D36, D38, D40, D42 and D46 (`DESIGN.md`).
- The spec session's autonomous calls, including D282's provisional tier thresholds and K-pace's choice to keep the owner's navy share (`DESIGN.md` "Autonomous calls to review", daily 2026-12-01).
- The readings of her words for robots and synthetics (`07 D289`), genemodding (`07 D286 §16`) and the Expanse (`07 D281 §13`).

**Rules still open**
- The resolver's structural term, now carried by CW6 (`07 D298` call 12).
- How the eras sit beside the three Kardashev ages (`07 D278 §15`).
- Starsector-style extra commodities, offered and not scoped (`DESIGN.md`). `DESIGN.md` also still lists `docs/17`'s civic count, which `07 D301` call 3 answered (30 civics, built in M15c).
- The species questions (`07 D285 §14`) and the great works' weapon numbers (`07 D277`).

**Names and lore**
- The precursor powers' lore, names and starting values (`07 D280 §11`, `§12`, `docs/21`) and the Expanse's names and text (`07 D281 §15`).
- The twelve placeholder persona origins (`07 D301`, M15d) and the lineage names (`DESIGN.md`).

## Releases

- **0.1.0**: published privately 2026-11-19 (tag `v0.1.0`, Windows and web zips, the tester room); rebuilt in place 2026-11-20 (`00-status`, `docs/release/0.1.0-notes.md`).
- **0.2.0**: deployed 2026-11-23 (tag `v0.2.0` on `3230cac`, Windows, web and Linux zips, the tester room) (`00-status`, `docs/release/0.2.0-notes.md`).
- No release after 0.2.0 as of 2026-12-02 (`git tag`).

## Sources

- 00 Status
- DESIGN tracker: Pillars, Open questions for the owner, Autonomous calls to review, Change log
- 05 Milestones
- Daily summary 2026-11-30, 2026-12-01
- 07 Decisions: `D277`–`D310`, `D313`, `D314`
- `git log --oneline main` since 2026-11-23, `git tag`, and the branch tips of `track-p`, `track-m`, `track-c`, `track-u` and `track-t-gate-strings`

## Related pages

- [Home](Home)
- [Roadmap and status](Design-Roadmap-and-status)
- [Design document index](Design-Index)
