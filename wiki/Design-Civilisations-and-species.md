# Civilisations and species

**Status:** in progress, as of 2026-12-21. Built: species and traits (M14), the eight ethics, drift and 30 civics (M15a to M15c, 2026-11-29 and 11-30), Lore and Sandbox galaxies with six core peoples counting Humanity (SP1a, 2026-12-04, save 70; the other five named by the owner on 2026-12-21), the species creator (SP1b, 2026-12-05), the persona's people (SP1d, 2026-12-05, save 76), gene pools (GM1, 2026-12-09, save 82), lifespans and ruler cloning (GM-L, 2026-12-14, save 85), the codex and its threads (PR6a and PR6b, 2026-12-07 and 12-09), and eight empire origins (OR4 and OR5, 2026-12-21, saves 93 and 94). The core peoples' home sites and the places for their event chains (SP1c) are built, their texts not written. Not built: AI origins (OR6), GM2 to GM4, and planetary exploration (PX1).

This system is what a civilisation is made of: the species its pops belong to, the ethics they hold, the civics that shape its government, the layered backstory of the precursors who came before, and the discoveries that reveal it. An empire picks a people or makes one, and its ethics, authority and civics, in New Game. A Lore galaxy seats five core peoples and Humanity; a Sandbox seats generated ones. The persona's people may differ from its empire's. The backstory is told only through what players dig up. The five core peoples have their names; their histories, governments and bodies are the owner's to write.

## How it works

### Species (built)

A species is data (`01 §3`, `species.json`): a name list, a portrait, a ship set, a home world type and up to four traits from a trait list with point costs, on a budget of 2. Traits are modifiers on the cohorts of that species, so they reach the economy through the modifier pathway ([Progression](Design-Progression)).

Ten rows: four generic ones from M14 (`07 D99`), and six core peoples from SP1a. The owner named the five on 2026-12-21 (`docs/21 §11`), and each has four empire names, 20 first names and 16 family names. New Game shows a line or two on who a core people are.

| Species | Kind | Home world | Its own traits |
|---|---|---|---|
| Vaelan | generic | generated | Hardy |
| Orrin | generic | generated | Nimble, Keen-Eyed |
| Sesk | generic | generated | Hardy, Stalwart |
| Lumen | generic | generated | Keen-Eyed |
| Nimlow (`core_a`) | core | ocean | Intelligent |
| Kettock (`core_b`) | core | desert | Industrious |
| Brammond (`core_c`) | core | tundra | Hardy, Stalwart |
| Farrivane (`core_d`) | core | tropical | Prolific, Nimble |
| Athmere (`core_e`) | core | alpine | Long-lived |
| Humanity | core | continental; Sol in a Lore galaxy | Charismatic |

Of the 23 traits, twelve can be picked for a people. Ten more come only from genes (below), and one belongs to a crisis.

| Trait | Cost | Effect |
|---|---|---|
| Industrious | +2 | +4% job output |
| Intelligent | +2 | +5% to each research field |
| Prolific | +1 | +10% growth |
| Charismatic | +1 | +10% influence |
| Hardy | +1 | +5% hull |
| Stalwart | +1 | +5% armour |
| Keen-Eyed | +1 | +5% accuracy |
| Nimble | +1 | +5% evasion |
| Slow Learners | −1 | −15% skill gain |
| Quarrelsome | −1 | −3 stability |
| Long-lived | +2 | +30 years, −10% mortality |
| Fleeting | −1 | −20 years, +5% mortality |

**Gene-only traits:** Cryophile, Xerophile, Hydrophile, Extremophile, Robust, Efficient Metabolism, Gifted, Placid, Frail and Gluttonous.

The generic species' own traits are combat traits because economic defaults (Industrious, Prolific, Charismatic, Intelligent) grew seed 1's year-150 world from 127 to 144 colonies and pushed one AI plan over its CPU tripwire (`07 D99`). Leader and empire names come from each species' list; a leader who goes over to another empire (won over, defecting, crowned there, or with a realm that joins the persona's) keeps its people, and so its name and lifespan; a created people's name and adjective are typed, up to 28 characters (SP1b). FC2 added given and family names per species in `notables.json`, moddable (`07 D216`).

**Lifespan** (GM-L, merged 2026-12-14): a people lives 120 years at base, moved by its traits. A leader's or persona's own roll of 110 to 130 years moves by its people's difference from 120.

**AI peoples.** Each empire has a people of its own. The generator gives an AI people one to three traits on the budget; weighting them by the AI's personality is not built.

### The empire (built)

An empire has a name, an adjective, a flag (shape and 2 colours), a species, **ethics** (3 points over the ethic axes; a fanatic pole costs 2 points), an **authority** and **civics** (`01 §3`). New Game's "Start" is Sol, which it opens on with Humanity, or Standard, and its "Origin" is the empire's founding story (see Origins below). Authority, civics and policies are described on [Progression](Design-Progression).

### Ethics (built)

**The axes** (`01 §9.3`; M15a, merged 2026-11-29, `07 D301` call 6): Stellaris's eight ethics (`07 D230` call 1, two pairs renamed by `07 D318`) on four axes with two poles each: Authoritarian–Egalitarian, Militarist–Pacifist, Rationalist–Devout, Cosmopolitan–Nativist. M15a renamed Collectivist–Individualist to Authoritarian–Egalitarian; the pole indices did not change, so no save column moved. Each pop cohort holds an 8-vector of pole weights, each axis summing to 1. Cohort ethics feed `ethicsMatch` in happiness, so pops that disagree with the state are unhappier ([Pops and society](Design-Pops-and-society)).

**The old poles were mapped by meaning, rule by rule** (`07 D301` call 6): Authoritarian takes order (the stability demand), a new demand for an Autocratic or Oligarchic authority, state ownership of robots, and the patrol and stabilise missions. Egalitarian takes democracy, provision (Standard or Comfortable living), social ownership of robots and labour protection. Low tax and private ownership of robots left the ethic poles: they are material interests, carried by FC1's owners class ([Factions and characters](Design-Factions-and-characters)).

**Drift** (M15b, merged 2026-11-30; `07 D301` calls 1, 2 and 5). Drift runs once a month per empire on its staggered politics day, inside the loop that FC1 and FC4 already run over every cohort; it never runs daily. Per colony, each axis's target starts at 0.5 and adds the leans of the conditions that hold, clamped to 0–1. Each cohort's axis moves 0.01 toward the target, then 0.02 of the way toward the empire's ethic point on that axis; a promoted party's pole pulls 0.02 and a suppressed party's pole pushes as much. The conditions are content (`government.json` `politics.drift`):

| Condition | Pole and lean | Reading |
|---|---|---|
| war | Militarist +0.4 | at war within 1 year |
| peace | Pacifist +0.4 | no war for 10 years |
| aliens | Cosmopolitan +0.4 | other species ≥ 25% of the colony's pops, at a mean happiness ≥ 50 |
| raided | Nativist +0.4 | raided within the year, or invasion losses standing |
| research | Rationalist +0.3 | the colony's share of researchers' jobs over the empire's mean share |
| unstable | Devout +0.3, Authoritarian +0.2 | stability under 30 |
| exhaustion | Authoritarian +0.2 | a war's exhaustion ≥ 50 |
| gap | Authoritarian +0.2 | the rulers' mean happiness 25 over the workers' |
| democracy | Egalitarian +0.2 | a universal vote |
| comfort | Egalitarian +0.2 | a living standard consuming ≥ 1.2× (Comfortable) |
| open | Egalitarian +0.1 | no party suppressed |

**Government ethics change only by embrace** (call 2). An embrace costs `embrace × (1 − 0.5 × lean)`, where `lean` is the empire's pops' mean weight on the pole over a half, doubled; the terms show on the party's tooltip (`07 D301` M15b). Drift moves parties and happiness in the meantime. The AI reads drift only through parties and happiness.

### Civics (built)

M15c (merged 2026-11-30; `07 D301` call 3, which answered `07 D230` call 3):

- **30 civics** (8 before), each a modifier set on existing keys in `government.json` `civics`. None has a unique rule yet; the "at most one unique rule" stays open for content.
- **Gates:** `ethics` (the empire holds a point on one of the listed poles) and `forbid` (on none of them), beside the authority gate. Examples: Police State and Imperial Cult need Authoritarian; Open Society needs Egalitarian; Priestly Estate needs Devout; Parliamentary System needs Democratic; Technocracy needs Rationalist; Corporate Charter forbids Egalitarian. Lean Ministries, Compact Building and Artisan Halls are ungated.
- **Slots:** two, plus a third. M15c opened the third with the first finished tradition tree; since D282's institutions replaced traditions (I1, merged 2026-12-01) it opens at 8 institutions held, openers and finishers counted (`07 D282` I1; [Progression](Design-Progression)). FC4's seeded Feudal still takes the third slot from the start, and so does the origin The Long Truce (OR5).
- **`Command::SetCivic { slot, civic }`:** an empty slot fills free; a held civic is replaced at a reform's `reformInfluence` and cooldown; the civic must fit the authority and the ethic points, and an empire never holds one twice. A civic that stops fitting after an embrace or a reform is kept.
- **The AI** takes its pair at world generation from its personality's list in `ai.json`, else the first fitting civics in content order, and fills an open third slot on its plan.
- There is no nativist civic in the content; closed immigration plays its part in refusing foreigners (`07 D139`).

### Origins

Both the empire and the persona have origins since 2026-12-21 (`docs/34`), which replaces `07 D230` call 2, "persona origins, not planet origins".

- **The empire's** is one of eight in `exploration.json`: A Common Beginning (the standard start), The Harbour State, The Quiet Fleet, First to Hear, The Old Leases, The Long Truce, The Red Sun and The Cooling World. The simulation is built (OR4 and OR5). New Game's *Your Empire* card picks it (OR3); with *AI Origins* on, as New Game has it by default, each AI empire draws one of the three marked for the AI (OR6). See [Starts and exploration](Design-Starts-and-exploration).
- **The persona's** is a life path of four steps (OR1, save 92), made on the character creator's Past tab (OR3). It took the place of the twelve placeholder backgrounds of M15d in new games. See [Factions and characters](Design-Factions-and-characters).

### The peoples (SP1)

The owner's fifteen calls of 2026-11-23 (`07 D285`) are built, apart from the texts SP1c waits for. This replaces `docs/17`'s call 4 (humans plus seven) and widens call 5 (the persona's species). Call 6 stands: machine and hive species are NPC only, and the creator cannot make them. The five core peoples' names are the owner's, final since 2026-12-21; the worlds chosen with them are not used yet (`docs/21 §11`).

| Kind of people | Written by | Origin in the lore | Where it appears |
|---|---|---|---|
| Five core peoples | the owner | Concord member peoples, stranded on one world each by the Severance | every Lore galaxy; never a Sandbox |
| Humanity | the owner | arose alone, after the Severance | every Lore galaxy, at Sol; a Sandbox when the player plays it, or with Human Empire ticked, on a generated world |
| Created peoples | the player in the creator, or the game's generator | arose alone, always | the seats left, in both modes |
| Mod peoples | a mod | the mod declares it | as core peoples |

- **One people, one empire, one homeworld** at the start of a game. A default Lore game (the player and 8 AI empires) seats the six authored peoples and two or three created ones (`07 D285 §1`).
- **"People fixed, empire free"** (call 6): the player may play a core people and may not change its traits, climate, looks, ship set or homeworld; the empire's ethics, authority, civics, flag and persona stay free. A core people has an authored homeworld and history, traits from the ordinary list and budget (no signature trait), a lifespan, a portrait set and ship set reserved to it, name lists, a default government for the AI, and its own event chain. The home Concord sites with a codex thread for each of the five, and the event chains, have their places since SP1c and wait for the owner's texts; a home site stays buried, with no dig and no label, until its text is in the game, and then opens by itself, in saved games too; humanity has none (`07 D285 §2`).
- **The species creator** (call 5, "the full set"): free-text names, a generic portrait set (one of them humanoid), a generic ship set, a home world type that sets the climate, traits on the point budget, and a lifespan through traits (a base of 120 years moved by Long-lived and Fleeting; 80 in the design). There are four portraits and four ship sets; `species.json`'s `bodies` names the body plan each portrait number shows, all of them the human one until the peoples' own bodies are in. A created people is saved as a file the player can keep and share; a saved people marked to appear is used by the AI. The generator builds the AI's peoples from the same parts in one seeded draw (`07 D285 §3`).
- **Lore and Sandbox galaxies** (call 2), a choice at new game. A Lore galaxy seats all six authored peoples, so its lowest AI count is five when the player plays an authored people and six otherwise. A Sandbox seats none of the five, with a switch for the story: with it, the Concord's ruins and the Ascendancy victory stay and the heirs' thread ends with the line lost; without it, precursor ruins are generic content and the story victories are off (`07 D285 §4`).
- **The founders' heirs** (call 4) are drawn each game from the five stranded peoples, one hidden byte the codex fragments read through a people token (`07 D285 §5`). Built in SP1a, and the tokens in PR6b. The first codex entry the player finds that names them brings one event, a choice of 50 Unity or 150 Society research; AI empires get none, and no rule changes for that people (SP1e, `07 D328`; its text is a placeholder).
- **The persona's people** (call 10) defaults to its empire's; the player may pick any people in the galaxy, or create one for the persona alone. Such a people is **stateless**: it is seeded as a minority of 4 pops on the capitals of up to three host empires that accept foreigners, then lives as ordinary cohorts. The people's lifespan feeds the persona's mortality (M12b), its traits with `persona` rows apply to the persona (Intelligent: Research XP +10%), built in SP1d (`07 D285 §6`). The birthrights left new games with OR3's life path (`docs/34 §8`); sixteen persona traits took their place on 2026-12-22 (`docs/34 §10`).
- **Genemodding** (call 12): a core people can be gene-modded in play like any other; a clade of it still counts as that people for the lore (`07 D285 §7`; see genemodding below).

| Phase | Contents | State |
|---|---|---|
| SP1a Peoples and the two modes | the `species` registry, the `peoples` table, one people an empire, Lore and Sandbox seating, home world type and lifespan, an AI humanity at Sol, the story switch, the heirs' draw | merged 2026-12-04 (`34c25e3f`), save 70 |
| SP1b The creator | names, the pickers, lifespan traits, saved people files, the generator | merged 2026-12-05 (`e28d7a27`) |
| SP1c Core extras and the story | home Concord sites, the event-chain hook | built; the five site texts and the event chains are the owner's to write |
| SP1d The persona's people | the persona's people and picker, `persona` trait rows, lifespan into M12b, the stateless people, birthrights | merged 2026-12-05 (`e0acfa8c`), save 76 |
| SP1e A human AI empire, the heirs' event | the Sandbox's Human Empire check box; the event that names the founders' heirs | built; the words and the two amounts are placeholders for the owner |

The content asks for twelve portrait sets (six reserved, about six generic), which `07 D285 §14` names as the largest art ask so far.

**Habitability per species** is a function of the planet's measures against the people's preference (TF1, `docs/17 §3.6`; [Colonies and surfaces](Design-Colonies-and-surfaces)). A climate gene moves it.

**Genemodding** (`07 D286`, 2026-11-23). GM1 built a gene pool per people in an empire: genes are inserted or bred out on the Research screen's Genetics tab, and their share of the people grows with births, funding and Genetics Labs. GM-L built longer lives for leaders and cloning for rulers. Instability and the stance policy (GM2), the persona's genome (GM3) and the Biological path with the Worldseed (GM4) are not built. The rules are on [Pops and society](Design-Pops-and-society#genemodding).

### Precursors and the layered backstory

**Built** (M11, `07 D85`, `D86`):

- **Six precursor sites** placed at galaxy generation; each is a project of 180 days whose event gives a **clue**. Every opened deep cache also gives a clue (S1's caches, [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)).
- **The sixth clue** reveals the precursor home system and fires `precursor_home`; the home is the lowest system id among the six sites, and it is surveyed in full. The event's one choice, Study the Records, gives 200 unity, +10% physics research for good and 50 points toward Guardian Intelligences. The relic and the unique system modifier of the first design were not built.
- The deep-space **Automata** guard caches; the **Precursor** hull lineage comes from salvage; ruined Maiora and Magna works sit in deep space and sometimes in normal space ([Megastructures](Design-Megastructures)).
- Four techs are gated on clues: Precursor Ciphers (1 clue), Precursor Studies (3), Precursor Inheritance and Galactic Denial (6 each) (`techs.json`; `07 D278 §5` had about twelve).

**The layers** (LR1 in `docs/17 §3.4`; the names are now those of `docs/21`):

| Layer | What it is |
|---|---|
| The Elders | an ancient, long-extinct civilisation; made the Magna ruins, the deep-space anomalies and the oldest relics |
| The Concord | a recent galactic polity that built the original Gateway network and the beacon corridors; fell in the Severance, whose cause stays ambiguous until late; its relics are the colony items and blueprints; its automata are the deep-space Automata faction |
| The Successors | the present empires and pirates, the Concord's scattered heirs |
| A dormant power | the Recusants, a Concord remnant sealed in its own systems, which wake as one of M20's crises (built, `07 D280`) |

The owner's calls (`07 D230` calls 9–11): the fallen precursors are an offshoot of the storyline precursor (the dormant power is a Concord offshoot); lore is delivered as a **codex of fragments**; **the owner writes the lore**, and the spec session keeps only placeholders and hooks. Track PR built it: a site registry and a codex (PR6a, 2026-12-07) and 48 fragments in three threads, one for each precursor power, found at 13 kinds of site (PR6b, 2026-12-09). The texts are kept drafts. The rules are on [Precursors and the Expanse](Design-Precursors-and-the-expanse).

FC4 built the hooks for the owner's 20–30 authored characters: a condition list (an empire of the character's species reaching an era, a dug precursor site, a crisis) read when the roster fills a vacancy, and codex fragments revealed through Converse. No characters ship until she writes them (`07 D219` call 6).

### Discovery

**Built** (M3, M6, M8c, M11, F1; summarised in `docs/17 §1`):

| Mechanic | Rule |
|---|---|
| Survey | per body; an anomaly roll of p 0.18 (× 1.5 in a system with a research-related modifier) |
| Anomalies | level 1–10, weighted toward low early; a research project of `20 × level / (1 + 0.1 × skill)` days ending in a weighted event from the anomaly's pool; no failure outcome (`01 §4.2`) |
| Archaeology | sites at about 1 per 25 systems, of eight kinds of dig and four of ruin (EV2); 3 chapters at difficulty 4 as built, each `30 × difficulty / (1 + 0.15 × skill)` days then `d10 + skill ≥ difficulty` ([Events and crises](Design-Events-and-crises)) |
| Deep space | caches, stashes and rich fields, found by sensors along routes or by a deep survey; odds rising with depth (`07 D45`) |
| Hex features | ruins, alien life, crash sites, monoliths, hazards, ore veins found by expeditions (M6) |
| Flight-view signals | `signal` sites placed per (seed, cell) that carry the hyperspace incident events when flown to ([Flight view](Design-Flight-view)) |

**Lost technology** (`07 D230` call 7: "a visible tree plus lost technology that has to be discovered manually") is realised by the tech rework: 14 techs are found rather than researched, and reverse engineering, scavenging and the use of unknown items build insight toward any tech (`07 D278 §5`; [Progression](Design-Progression)). **Risky tech** is approved (call 8): `docs/17 §3.3` proposed a handful of lost techs with risks such as an AI-uprising risk feeding M20's crises. The tech rework's events table names "an AI-rights chain after Sapient AI; a containment failure; a precursor signal answered" among about a dozen `on_tech` events (`07 D278 §7`).

**Discovery sites** (DX1; `07 D230` calls 12–14). Track PR's site registry covers the sites that carry the codex. The rest of DX1 is designed and not built:

- Sites will be a moddable data registry **placed at galaxy generation** in hyperspace, deep space and systems, revealed by sensors and survey.
- Proposed kinds (`docs/17 §3.5`): derelict ships (salvage hulls or blueprints), research stations (lost tech, with a guard chance), cryosleeper vaults (pops plus a crew boost), beacon wrecks (lore and corridor charts), comm relays (reveal regions), automata factories (guarded; Automata hulls).
- Each site will have a condition (intact, damaged, looted), danger set by depth, and a **layered payout: reveal, then dig, then deep dig**.
- **Planet conditions with ratings**, from survey: deposits sparse, moderate, abundant, rich, ultrarich; ruins scattered, widespread, extensive, vast. The ratings would feed district output and planetary exploration.
- Anomalies stay: EV1 to EV3 rewrote their pools into 38 events.

**Planetary exploration** (PX1, designed; calls 18–20): teams led by a leader, a companion or the persona in person will crawl hidden hexes on timers, finding rated resource nodes that boost districts, relics usable as items or planet bonuses, treasure caches and dangers that hook into ground combat ([Colonies and surfaces](Design-Colonies-and-surfaces), [Ground combat](Design-Ground-combat)).

### The 1.0 milestones of `docs/17`

| # | Milestone | Contents | State |
|---|---|---|---|
| CV1 | Ethics, civics and origins | built as M15a–M15d, 2026-11-29 to 2026-12-01 (`07 D301`) | built |
| SP1 | Species | replaced by `07 D285`'s SP1a–SP1d (the peoples, the creator, the story extras, the persona's people); the habitability function moved to TF1 | built; SP1c's texts not written |
| TT1 | Tech tree to 1.0 | replaced by track T's rework (`07 D278`, T1–T5) | built, 2026-11-23 to 11-27 |
| LR1 | Lore and precursors | the eras, the codex, fragment chains, the dormant remnant hook into M20 | built by tracks PR and M (`07 D280`); the lore is the owner's to finish |
| DX1 | Discovery sites | the site registry, layered digs, planet condition ratings, anomalies re-pooled | in part: the site registry (PR6a) and the anomalies (EV) |
| TF1 | Terraforming | the parameter model, projects with physical inputs, side effects, new Prima works | TF1a to TF1c2 built by 2026-12-14; TF1d not |
| PX1 | Planetary exploration | expedition teams, hex crawl, resource nodes, relics as items, surface dangers | not built |

FC1 shipped on the four built axes with the rename left as "a content and string change on top" (`07 D214`); track M found the rename was not only strings, which led to call 6's mapping by meaning (`07 D301`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| The persona's people | The persona belongs to a stateless people of its own, living as pops on up to three other empires' capitals; lifespan and trait XP from its people; birthrights; a child takes its people | 2026-12-05 | `07 D285 §6`, SP1d |
| MVP species and traits | Four species with combat traits; ten traits on a 2-point budget; economic traits are the creator's | 2026-11-14 | `07 D99` |
| Precursor chain as built | Clues from the six precursor sites and every opened deep cache; the home is the lowest-id site's system (the alternative, clues from anomaly outcomes, was not taken) | 2026-11-14 | `07 D85` |
| Ethics | Stellaris's eight ethics (replaces the four-axis set of `01 §9.3` and the `docs/17` proposal) | 2026-11-16 | `07 D230` call 1 |
| Origins | Persona origins, not planet origins (replaced 2026-12-21: both have them, `docs/34`) | 2026-11-16 | `07 D230` call 2 |
| Civic count | Not answered; about 30 stands (answered by `07 D301` call 3) | 2026-11-16 | `07 D230` call 3 |
| Baseline species | Humans plus seven core species, expandable by mods (replaced by `07 D285`) | 2026-11-16 | `07 D230` call 4 |
| The persona's species | Yes: lifespan, core traits, traits picked at creation | 2026-11-16 | `07 D230` call 5 |
| Machine and hive species | NPC only | 2026-11-16 | `07 D230` call 6 |
| Research shape | A visible tree plus lost technology discovered manually (realised by `07 D278`) | 2026-11-16 | `07 D230` call 7 |
| Risky tech | Yes | 2026-11-16 | `07 D230` call 8 |
| Precursor eras | The fallen precursors are an offshoot of the storyline precursor | 2026-11-16 | `07 D230` call 9 |
| Lore | A codex of fragments; the owner writes it | 2026-11-16 | `07 D230` calls 10–11 |
| Discovery | Sites placed at generation; reveal, dig, deep dig; rated planet conditions | 2026-11-16 | `07 D230` calls 12–14 |
| Planetary exploration | By teams or by the persona; relics as items or planet bonuses; rated nodes that boost districts | 2026-11-16 | `07 D230` calls 18–20 |
| Authored characters | Hooks now, the owner's characters later | 2026-11-21 | `07 D219` call 6 |
| Genemodding | To be scoped for persona and species, tied to the Biological path | 2026-11-23 | `07 D283` call 2 |
| The peoples | Five core peoples plus humanity, authored and fixed; a species creator with the full set; Lore and Sandbox galaxies; created peoples arose alone; the heirs drawn each game from the five; the persona of any people, even a stateless one; mods declare their peoples' origin | 2026-11-23 | `07 D285` |
| The peoples' bodies | All five on the human skeleton and mesh, shapes as on the grey sheet; Brammond, Farrivane and Athmere with four digits a hand | 2026-12-24 | `07 D333`, `07 D335` |
| A made-up people's body | Mixed from the five peoples and ours on a page of New Game, at most 60% from any one; hands whole, with a chosen number of fingers; the save keeps it since 2026-12-25 (an older build loses it when it saves the game again) | 2026-12-24 | `07 D336` |
| The peoples' colours | Each of the five in all three of its proposals, drawn from the person's own seed; no colour stands for rank, empire or character | 2026-12-24 | `07 D337` |
| The peoples' head pieces and skins | Hood, crown, ears, folds, ridge and mane as in their drafts; all five get skin with patterns, pores and marks like the Nimlow's. All of it is in the peoples' files (`06 §8`), and nothing draws it yet; the owner has approved all five skins, and the Kettock's cracked patches in different sizes over the body (2026-12-24) | 2026-12-24 | `07 D340` |
| The peoples' other head pieces and marks | Approved ("Build it"); the Nimlow's three new hoods are drawn, approved ("Yes, all three", 00:22 ET, 2026-12-25) and in its files. Seven more are drawn and approved ("Yes, all seven", 01:20 ET, 2026-12-25) and in their peoples' files, each after its shape tests: the Farrivane's swept-back, short and tall crowns, the Kettock's bristle ridge and ear tufts, the Athmere's short and ringed folds. The ear tufts' hairs start inside the ear since later that morning: before, half of them ended bluntly on its front, by up to 1.6 mm. The Brammond's cropped, braided and beaded manes are approved too ("Yes, all three", 12:42 ET, 2026-12-25) and in its files. Nothing draws any of them in the game yet, the marks' switches included. How all fifteen marks look switched off is approved too ("Yes, build them", 19:05 ET, 2026-12-25), and they are in the files (`06 §8`); with every mark on nothing changes. Their names for the player are settled ("Yes, keep them", 23:09 ET, 2026-12-25). A character the game makes up will wear the approved piece 2 times in 5 and the others for the rest, 1 Athmere in 10 goes without folds, and each mark shows on 4 in 5; it comes from the character alone and means nothing (the spec session's call, 2026-12-25; built, on screen once the game draws these heads). One piece on the head: the Nimlow's hood with a plain, scalloped, notched or ringed edge; the Farrivane's crown full, swept back, short or in one tall row; the Kettock's head bare, with a short bristle ridge or with ear tufts, and its ears always; the Athmere's folds long, short, ringed or none (the slits it breathes through always stay); the Brammond's mane loose, cropped, braided or beaded, and its ridge always. Marks, each on or off: tide lines, spots, a pale throat; bars, eye rings, a bright throat; dust bands, an eye stripe, cracked patches; stained slit edges, a brow line, pale freckles; frosted tips, a pale ridge, scars across the ridge. A mixed person wears at most one piece, from any people, and marks fade with that people's share | 2026-12-24 | the owner, 22:29 ET, on track SP's table |
| Head pieces on mixed bodies | The Nimlow's hood and the Athmere's folds broke into steps on mixed bodies: the hood's rim tore and stood off the brow, the folds cracked at the back of the head. Mended, and held by a test (`06 §8`); on their own people nothing moved. The Farrivane's tall crown had one feather whose root stood 0.6 mm out of the skin at 60% human; it starts at least 2.9 mm deep now. The Brammond's four manes had bent tips and folded braid ends; they are mended too, and beads that sat beside their locks moved onto them, by up to 5.1 mm. **Known and left as they are,** in the grey shapes: at 60% human the detailed folds ripple faintly beside the ribs, the top three throat ribs shrink to stubs, and the human ear shows through the simple folds. | 2026-12-25 | the spec session, on before-and-after sheets |
| Genemodding scoped | A gene pool per species in an empire, the persona's genome, the Biological path with the Worldseed | 2026-11-23 | `07 D286` |
| Institutions replace traditions | Policy trees gated by administrative capacity; the third civic slot opens at 8 institutions held (I1) | 2026-11-23 (I1 built 2026-12-01) | `07 D282` |
| M15 calls | Authoritarian–Egalitarian driven by lived conditions; government ethics change only by reform (embrace); about 30 civics; about 12 persona origins; drift monthly, never daily | 2026-11-29 | `07 D301` calls 1–5 |
| Pole mapping | The old poles map onto Authoritarian–Egalitarian by meaning; low tax and private robots move to the owners class | 2026-11-29 | `07 D301` call 6 |

## Not yet built or still open

- **The peoples** (`07 D285`): the texts of SP1c's home Concord sites and event chains. The `§14` calls went to the owner as questions 1–6 of 2026-12-04, and she took all the recommendations that evening: the heirs are story plus one event, and an AI humanity is off by default in a Sandbox with a check box (both built in SP1e, `07 D328`); the humanoid look is in both modes; portraits come from the 3D creator, with the drawn bust until then (human characters have theirs since 2026-12-24). The portrait and ship set picked in the creator are saved, but no picture follows from them yet. The bodies are picked (`07 D333`) and their grey shapes approved, three of the five with four digits a hand (`07 D335`, 2026-12-24); their colours are picked, three for each people (`07 D337`), and their skins' patterns and pores are being made. A people the player makes can mix its body from them on New Game's page (`07 D336`); the people file keeps the mix, a save does not yet, and in play no picture shows it. **What a player sees today** (read in the code, 2026-12-24): the five peoples' bodies show only on New Game's *Body* page, where they are mixed. Generated faces in play are for humans only; every other people keeps the drawn bust, and their portraits come later. Hers to write: the five peoples' histories and governments, six event chains, five home-site threads, the stateless people's story, the mode names.
- **Extreme faces on the Athmere's head:** with many of the head, jaw, chin and mouth sliders at their ends at once the narrow head folds at the mouth, chin and throat, and a small spike of skin stands out below the ear; jowls alone at their lowest crumple the throat. A player can't reach it yet, because a face is drawn from a look only for humans (`person::leader`). The branch that opens the creator to the peoples mends it or gives it a row in Known faults. The throat slits had their own fault, mended on 2026-12-26: pieces of the two top ones came out at the chin on most starting faces, so those two are a little shorter and all front ends lie deeper under the skin.
- **Civics:** none of the 30 has a unique rule yet (`07 D301` M15c).
- **Origins:** the names and prose are drafts for the owner to rewrite.
- **Lore:** the owner's final texts for the codex.
- **DX1:** salvage sites with a condition, layered digs beyond archaeology, and planet condition ratings. **PX1:** all of it.
- **Genemodding:** GM2 to GM4 (`07 D286`); see [Pops and society](Design-Pops-and-society#genemodding).
- **Synthetic and Biological ascension paths** (`07 D283`).

## Discrepancies noted

- **Whether the three-era backstory is adopted.** `docs/17 §3.4` call 9 offered "A (recommended): three eras (Elders, Concord, Successors) plus one dormant remnant power", B one precursor empire, C two eras with no dormant power. The owner's recorded answer (`docs/17 §0` row 9 and `07 D230`) is "The fallen precursors are an offshoot of the storyline precursor (the dormant power is a Concord offshoot)". The answer confirms a dormant power descended from the Concord but does not say whether the Elders layer stands.

## Sources

- 01 §3 Empires and species, 01 §4.2 Interstellar exploration, 01 §9 Civilisational progression (§9.3)
- 17 Civilisations, discovery and terraforming: §0 the owner's calls, §3 proposals
- 19 Factions and characters (§1, §3.2)
- 20 Tech hooks
- 07 decisions: `D45`, `D85`, `D86`, `D97`, `D99`, `D139`, `D214`, `D216`, `D219`, `D230`, `D278`, `D282`, `D283`, `D285`, `D286`, `D301`
- 34 Origins
- `data/content/species.json`, `genes.json`, `exploration.json` (`origins`), `narrative.json` (`codex`, `precursor`)
- DESIGN.md (Peoples row, open questions, change log), 00 status (M15a–M15d, D282 I1)

## Related pages

- [Overview](Overview)
- [Progression](Design-Progression)
- [Factions and characters](Design-Factions-and-characters)
- [Starts and exploration](Design-Starts-and-exploration)
- [Precursors and the Expanse](Design-Precursors-and-the-expanse)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Pops and society](Design-Pops-and-society)
- [Megastructures](Design-Megastructures)
- [Events and crises](Design-Events-and-crises)
- [Ground combat](Design-Ground-combat)
- [Flight view](Design-Flight-view)
- [Modding and data](Design-Modding-and-data)
