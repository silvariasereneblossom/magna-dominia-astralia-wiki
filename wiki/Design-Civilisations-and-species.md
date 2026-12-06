# Civilisations and species

**Status:** in progress, as of 2026-12-04. The MVP species, traits and the precursor chain are built (M11, M14). `docs/17`'s CV1 is built as M15 (`07 D301`): the eight-ethics rename (M15a, merged 2026-11-29), ethics drift (M15b, merged 2026-11-30), 30 civics (M15c, merged 2026-11-30) and 12 placeholder persona origins (M15d, merged 2026-12-01). The peoples (`07 D285`) are on track SP: SP1a (Lore and Sandbox galaxies, Lore the default, five placeholder core peoples, the Sandbox story switch) merged on 2026-12-04 (save 70); SP1b, the species creator (the player's own peoples saved as people files, with a mark to appear in later galaxies), merged on 2026-12-05; SP1c and SP1d are not built. Lore and precursors (LR1) and discovery sites (DX1) are designed and not placed on a track.

This system is what a civilisation is made of: the species its pops belong to, the ethics they hold, the civics that shape its government, the layered backstory of the precursors who came before, and the discoveries that reveal it. As built, an empire picks a species, traits, ethics, an authority and civics in the creator, the persona picks an origin, and the galaxy holds one precursor chain. The design adds five authored core peoples and humanity beside a Stellaris-style species creator, Lore and Sandbox galaxies, a persona whose people may differ from its empire's, and a Starsector-style backstory told only through what players dig up.

## How it works

### Species (built)

A species is data (`01 §3`): a name list, a portrait id, a climate preference, and 2–4 traits from a trait list with point costs. Traits are modifiers on the cohorts of that species, so they reach the economy through the modifier pathway ([Progression](Design-Progression)).

Built in M14 (`07 D99`): four species, each with combat traits as its own, and ten traits on a 2-point budget. The economic traits are the empire creator's choices.

| Species | Its own traits |
|---|---|
| Vaelan | Hardy |
| Orrin | Nimble, Keen-Eyed |
| Sesk | Hardy, Stalwart |
| Lumen | Keen-Eyed |

| Trait | Cost | Effect |
|---|---|---|
| Industrious | +2 | +4% job output |
| Intelligent | +2 | +5% to each research field |
| Rapid Breeders | +1 | +10% growth |
| Charismatic | +1 | +10% influence |
| Hardy | +1 | +5% hull |
| Stalwart | +1 | +5% armour |
| Keen-Eyed | +1 | +5% accuracy |
| Nimble | +1 | +5% evasion |
| Slow Learners | −1 | −15% skill gain |
| Quarrelsome | −1 | −3 stability |

The species' own traits are combat traits because economic defaults (Industrious, Rapid Breeders, Charismatic, Intelligent) grew seed 1's year-150 world from 127 to 144 colonies and pushed one AI plan over its CPU tripwire (`07 D99`). Leader and empire names come from each species' list; there are no free-text names yet (`07 D97`). FC2 added given and family names per species in `notables.json`, moddable (`07 D216`).

The Sol start offers a Human preset: continental preference, no traits (`01 §3.1`, [Starts and exploration](Design-Starts-and-exploration)).

As of 2026-12-02 a species has no homeworld, history, ship set or lifespan of its own: its climate comes from the generated home, and the AI empires take species by index, so one species repeats across empires in a galaxy with more than four empires (`07 D285`, "What exists").

### The empire (built)

An empire has a name, an adjective, a flag (shape and 2 colours), a species, **ethics** (3 points over the ethic axes; a fanatic pole costs 2 points), an **authority** and **civics** (`01 §3`). The new-game screen's old "Origin" row (Standard or Sol) was renamed "Start" on 2026-12-01, and "Origin" now names the persona's background (DESIGN, 2026-12-01; see below). Authority, civics and policies are described on [Progression](Design-Progression).

### Ethics (built)

**The axes** (`01 §9.3`; M15a, merged 2026-11-29, `07 D301` call 6): Stellaris's eight ethics (`07 D230` call 1) on four axes with two poles each: Authoritarian–Egalitarian, Militarist–Pacifist, Materialist–Spiritualist, Xenophile–Xenophobe. M15a renamed Collectivist–Individualist to Authoritarian–Egalitarian; the pole indices did not change, so no save column moved. Each pop cohort holds an 8-vector of pole weights, each axis summing to 1. Cohort ethics feed `ethicsMatch` in happiness, so pops that disagree with the state are unhappier ([Pops and society](Design-Pops-and-society)).

**The old poles were mapped by meaning, rule by rule** (`07 D301` call 6): Authoritarian takes order (the stability demand), a new demand for an Autocratic or Oligarchic authority, state ownership of robots, and the patrol and stabilise missions. Egalitarian takes democracy, provision (Standard or Comfortable living), social ownership of robots and labour protection. Low tax and private ownership of robots left the ethic poles: they are material interests, carried by FC1's owners class ([Factions and characters](Design-Factions-and-characters)).

**Drift** (M15b, merged 2026-11-30; `07 D301` calls 1, 2 and 5). Drift runs once a month per empire on its staggered politics day, inside the loop that FC1 and FC4 already run over every cohort; it never runs daily. Per colony, each axis's target starts at 0.5 and adds the leans of the conditions that hold, clamped to 0–1. Each cohort's axis moves 0.01 toward the target, then 0.02 of the way toward the empire's ethic point on that axis; a promoted party's pole pulls 0.02 and a suppressed party's pole pushes as much. The conditions are content (`government.json` `politics.drift`):

| Condition | Pole and lean | Reading |
|---|---|---|
| war | Militarist +0.4 | at war within 1 year |
| peace | Pacifist +0.4 | no war for 10 years |
| aliens | Xenophile +0.4 | other species ≥ 25% of the colony's pops, at a mean happiness ≥ 50 |
| raided | Xenophobe +0.4 | raided within the year, or invasion losses standing |
| research | Materialist +0.3 | the colony's share of researchers' jobs over the empire's mean share |
| unstable | Spiritualist +0.3, Authoritarian +0.2 | stability under 30 |
| exhaustion | Authoritarian +0.2 | a war's exhaustion ≥ 50 |
| gap | Authoritarian +0.2 | the rulers' mean happiness 25 over the workers' |
| democracy | Egalitarian +0.2 | a universal vote |
| comfort | Egalitarian +0.2 | a living standard consuming ≥ 1.2× (Comfortable) |
| open | Egalitarian +0.1 | no party suppressed |

**Government ethics change only by embrace** (call 2). An embrace costs `embrace × (1 − 0.5 × lean)`, where `lean` is the empire's pops' mean weight on the pole over a half, doubled; the terms show on the party's tooltip (`07 D301` M15b). Drift moves parties and happiness in the meantime. The AI reads drift only through parties and happiness.

### Civics (built)

M15c (merged 2026-11-30; `07 D301` call 3, which answered `07 D230` call 3):

- **30 civics** (8 before), each a modifier set on existing keys in `government.json` `civics`. None has a unique rule yet; the "at most one unique rule" stays open for content.
- **Gates:** `ethics` (the empire holds a point on one of the listed poles) and `forbid` (on none of them), beside the authority gate. Examples: Police State and Imperial Cult need Authoritarian; Beacon of Liberty needs Egalitarian; Exalted Priesthood needs Spiritualist; Parliamentary System needs Democratic; Technocracy needs Materialist; Corporate Charter forbids Egalitarian. Efficient Bureaucracy, Functional Architecture and Masterful Crafters are ungated.
- **Slots:** two, plus a third. M15c opened the third with the first finished tradition tree; since D282's institutions replaced traditions (I1, merged 2026-12-01) it opens at 8 institutions held, openers and finishers counted (`07 D282` I1; [Progression](Design-Progression)). FC4's seeded Feudal still takes the third slot from the start.
- **`Command::SetCivic { slot, civic }`:** an empty slot fills free; a held civic is replaced at a reform's `reformInfluence` and cooldown; the civic must fit the authority and the ethic points, and an empire never holds one twice. A civic that stops fitting after an embrace or a reform is kept.
- **The AI** takes its pair at world generation from its personality's list in `ai.json`, else the first fitting civics in content order, and fills an open third slot on its plan.
- There is no xenophobe civic in the content; closed immigration plays its part in refusing foreigners (`07 D139`).

### Persona origins (built, placeholders)

Origins are **persona origins, not planet origins** (`07 D230` call 2): an origin is the persona's background. M15d (merged 2026-12-01; `07 D301` call 4) built **12 backgrounds** in `persona.json`, called "background" in code and "Origin" in the UI. Each gives credits, gear, skills raised to a rank (1–3), modifier rows and a two-event story chain whose first event fires 30 days after the player takes the persona. **All 12 are placeholders** (`placeholder: true`): their names, effects and stories are the owner's to rename and write. Examples: Concord Archivist (society research +5%, Research 1), War Veteran (persona damage +5%, Tactics 1), Corporate Scion (1,500 credits, build speed +3%, Industry 1), Lost Colonist (survey speed +10%, the Survey Rig, Survey 1). The full list is in `07 D301` M15d. Save v57 holds the chosen background.

### The peoples (SP1, designed)

The peoples are designed and not built (`07 D285`, the owner's fifteen calls, 2026-11-23). This replaces `docs/17`'s call 4 (humans plus seven) and widens call 5 (the persona's species). Call 6 stands: machine and hive species are NPC only, and the creator cannot make them. Every name is a placeholder for the owner.

| Kind of people | Written by | Origin in the lore | Where it appears |
|---|---|---|---|
| Five core peoples | the owner | Concord member peoples, stranded on one world each by the Severance | every Lore galaxy; never a Sandbox |
| Humanity | the owner | arose alone, after the Severance | every Lore galaxy, at Sol; a Sandbox too |
| Created peoples | the player in the creator, or the game's generator | arose alone, always | the seats left, in both modes |
| Mod peoples | a mod | the mod declares it | as core peoples |

- **One people, one empire, one homeworld** at the start of a game. A default Lore game (the player and 8 AI empires) seats the six authored peoples and two or three created ones (`07 D285 §1`).
- **"People fixed, empire free"** (call 6): the player may play a core people and may not change its traits, climate, looks, ship set or homeworld; the empire's ethics, authority, civics, flag and persona stay free. A core people has an authored homeworld and history, traits from the ordinary list and budget (no signature trait), a lifespan, a portrait set and ship set reserved to it, name lists, a default government for the AI, and its own event chain. Each of the five stranded peoples also has a Concord site in its home system that opens its own codex thread; humanity has none (`07 D285 §2`).
- **The species creator** (call 5, "the full set"): free-text names, a generic portrait set (one of them humanoid), a generic ship set, a home world type that sets the climate, traits on the point budget, and a lifespan through traits (a base of 80 years moved by Long-lived and Fleeting). A created people is saved as a file the player can keep and share; a saved people marked to appear is used by the AI. The generator builds the AI's peoples from the same parts in one seeded draw (`07 D285 §3`).
- **Lore and Sandbox galaxies** (call 2), a choice at new game. A Lore galaxy seats all six authored peoples, so its lowest AI count is five when the player plays an authored people and six otherwise. A Sandbox seats none of the five, with a switch for the story: with it, the Concord's ruins and the Ascendancy victory stay and the heirs' thread ends with the line lost; without it, precursor ruins are generic content and the story victories are off (`07 D285 §4`).
- **The founders' heirs** (call 4) are drawn each game from the five stranded peoples, one hidden byte the codex fragments read through a people token (`07 D285 §5`).
- **The persona's people** (call 10) defaults to its empire's; the player may pick any people in the galaxy, or create one for the persona alone. Such a people is **stateless**: it is seeded as a minority of 4 pops on the capitals of up to three host empires that accept foreigners, then lives as ordinary cohorts. The people's lifespan feeds the persona's mortality (M12b), its traits with `persona` rows apply to the persona, and birthright traits are picked on top (`07 D285 §6`).
- **Genemodding** (call 12): a core people can be gene-modded in play like any other; a clade of it still counts as that people for the lore (`07 D285 §7`; see genemodding below).

| Phase | Contents | Est. LOC |
|---|---|---|
| SP1a Peoples and the two modes | the `species` registry, the `peoples` table, one people an empire, Lore and Sandbox seating, home world type and lifespan, an AI humanity at Sol, the four placeholders retired | ≈ 500 |
| SP1b The creator | names, the pickers, lifespan traits, saved people files, the generator | ≈ 600 |
| SP1c Core extras and the story | home Concord sites, event-chain hook, the heirs' draw, the Sandbox story switch; needs DX1 and LR1 | ≈ 350 |
| SP1d The persona's people | the persona's people and picker, `persona` trait rows, lifespan into M12b, the stateless people, birthright traits | ≈ 400 |

The total is about 1,850 lines of Rust and one save bump, against `docs/17` SP1's ≈ 1.0k. The habitability function that SP1 carried stays with TF1 (`07 D285 §10`). The content asks for twelve portrait sets (six reserved, about six generic), which `07 D285 §14` names as the largest art ask so far.

**Habitability per species** will become a function of the planet's four terraforming parameters against the species' preference, replacing the climate-group table, recomputed only when a parameter changes (`docs/17 §3.6`, TF1; [Colonies and surfaces](Design-Colonies-and-surfaces)).

**Genemodding** of the empire's species and of the persona is designed and not built (`07 D286`, 2026-11-23, phases GM1–GM4): a gene pool per species in an empire, a genome for the persona, and the Biological ascension path with its capstone, the Worldseed. The rules are on [Pops and society](Design-Pops-and-society#genemodding-designed).

### Precursors and the layered backstory

**Built** (M11, `07 D85`, `D86`):

- **Six precursor sites** placed at galaxy generation; each is a project of 180 days whose event gives a **clue**. Every opened deep cache also gives a clue (S1's caches, [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)).
- **The sixth clue** reveals the precursor home system and fires `precursor_home`; the home is the lowest system id among the six sites, and it is surveyed in full. `01 §4.2` describes the reward as "relic + unique system modifier".
- The deep-space **Automata** guard caches; the **Precursor** hull lineage comes from salvage; ruined Maiora and Magna works sit in deep space and sometimes in normal space ([Megastructures](Design-Megastructures)).
- Under the tech rework, the precursor chain is about twelve techs across the three ages with no ordinary way in: they are gated on clues and reached by insight (`07 D278 §5`, designed for T2).

**Designed** (LR1, `docs/17 §3.4`; names are placeholders for the owner):

| Layer | What it is |
|---|---|
| The Elders | an ancient, long-extinct civilisation; made the Magna ruins, the deep-space anomalies and the oldest relics |
| The Concord | a recent galactic polity that built the original Gateway network and the beacon corridors; fell in the Severance, whose cause stays ambiguous until late; its relics are the colony items and blueprints; its automata are the deep-space Automata faction |
| The Successors | the present empires and pirates, the Concord's scattered heirs |
| A dormant power | a Concord remnant state sealed in the abyss, which wakes as one of M20's crises |

The owner's calls (`07 D230` calls 9–11): the fallen precursors are an offshoot of the storyline precursor (the dormant power is a Concord offshoot); lore is delivered as a **codex of fragments**; **the owner writes the lore**, and the spec session keeps only placeholders and hooks. Each fragment will be a log, an inscription or an item description; chains of fragments will unlock a lost tech or reveal a site, and the built precursor chain becomes the Concord chain's first act.

FC4 built the hooks for the owner's 20–30 authored characters: a condition list (an empire of the character's species reaching an era, a dug precursor site, a crisis) read when the roster fills a vacancy, and codex fragments revealed through Converse. No characters ship until she writes them (`07 D219` call 6).

### Discovery

**Built** (M3, M6, M8c, M11, F1; summarised in `docs/17 §1`):

| Mechanic | Rule |
|---|---|
| Survey | per body; an anomaly roll of p 0.18 (× 1.5 in a system with a research-related modifier) |
| Anomalies | level 1–10, weighted toward low early; a research project of `20 × level / (1 + 0.1 × skill)` days ending in a weighted event from the anomaly's pool; no failure outcome (`01 §4.2`) |
| Archaeology | sites at about 1 per 25 systems; 3 chapters at difficulty 4 as built, each `30 × difficulty / (1 + 0.15 × skill)` days then `d10 + skill ≥ difficulty` ([Events and crises](Design-Events-and-crises)) |
| Deep space | caches, stashes and rich fields, found by sensors along routes or by a deep survey; odds rising with depth (`07 D45`) |
| Hex features | ruins, alien life, crash sites, monoliths, hazards, ore veins found by expeditions (M6) |
| Flight-view signals | `signal` sites placed per (seed, cell) that carry the hyperspace incident events when flown to ([Flight view](Design-Flight-view)) |

**Lost technology** (`07 D230` call 7: "a visible tree plus lost technology that has to be discovered manually") is realised by the tech rework: 4 techs are found rather than researched, and reverse engineering, scavenging and the use of unknown items build insight toward any tech (`07 D278 §5`; [Progression](Design-Progression)). **Risky tech** is approved (call 8): `docs/17 §3.3` proposed a handful of lost techs with risks such as an AI-uprising risk feeding M20's crises. The tech rework's events table names "an AI-rights chain after Sapient AI; a containment failure; a precursor signal answered" among about a dozen `on_tech` events (`07 D278 §7`).

**Discovery sites** (DX1, designed; `07 D230` calls 12–14):

- Sites will be a moddable data registry **placed at galaxy generation** in hyperspace, deep space and systems, revealed by sensors and survey.
- Proposed kinds (`docs/17 §3.5`): derelict ships (salvage hulls or blueprints), research stations (lost tech, with a guard chance), cryosleeper vaults (pops plus a crew boost), beacon wrecks (lore and corridor charts), comm relays (reveal regions), automata factories (guarded; Automata hulls).
- Each site will have a condition (intact, damaged, looted), danger set by depth, and a **layered payout: reveal, then dig, then deep dig**.
- **Planet conditions with ratings**, from survey: deposits sparse, moderate, abundant, rich, ultrarich; ruins scattered, widespread, extensive, vast. The ratings will feed district output and planetary exploration.
- Anomalies stay, with their pools rewritten to point into the codex and the site registry; F1's signals and simulated incidents will use the same content.

**Planetary exploration** (PX1, designed; calls 18–20): teams led by a leader, a companion or the persona in person will crawl hidden hexes on timers, finding rated resource nodes that boost districts, relics usable as items or planet bonuses, treasure caches and dangers that hook into ground combat ([Colonies and surfaces](Design-Colonies-and-surfaces), [Ground combat](Design-Ground-combat)).

### The 1.0 milestones of `docs/17`

| # | Milestone | Contents | Est. LOC |
|---|---|---|---|
| CV1 | Ethics, civics and origins | built as M15a–M15d, 2026-11-29 to 2026-12-01 (`07 D301`) | ≈ 1.8k (+ content); M15 proposed at ≈ 1.9k |
| SP1 | Species | replaced by `07 D285`'s SP1a–SP1d (the peoples, the creator, the story extras, the persona's people); the habitability function moves to TF1 | ≈ 1.85k (was ≈ 1.0k) |
| TT1 | Tech tree to 1.0 | replaced by track T's rework (`07 D278`, T1–T5) | ≈ 1.2k |
| LR1 | Lore and precursors | the eras, the codex, fragment chains, the dormant remnant hook into M20 | ≈ 1.0k (+ lore) |
| DX1 | Discovery sites | the site registry, layered digs, planet condition ratings, anomalies re-pooled | ≈ 1.6k |
| TF1 | Terraforming | the parameter model, projects with physical inputs, side effects, new Prima works | ≈ 1.8k |
| PX1 | Planetary exploration | expedition teams, hex crawl, resource nodes, relics as items, surface dangers | ≈ 2.0k |

Suggested order after the MVP: SP1 and CV1, then DX1 and LR1 together, then TT1, TF1 and PX1 (`docs/17 §4`). FC1 shipped on the four built axes with the rename left as "a content and string change on top" (`07 D214`); track M found the rename was not only strings, which led to call 6's mapping by meaning (`07 D301`). `07 D285 §10` orders SP1a, then SP1b and SP1d, with SP1c with or after LR1 and DX1.

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| The persona's people | The persona belongs to a stateless people of its own, living as pops on up to three other empires' capitals; lifespan and trait XP from its people; birthrights; a child takes its people | 2026-12-05 | `07 D285 §6`, SP1d |
| MVP species and traits | Four species with combat traits; ten traits on a 2-point budget; economic traits are the creator's | 2026-11-14 | `07 D99` |
| Precursor chain as built | Clues from the six precursor sites and every opened deep cache; the home is the lowest-id site's system (the alternative, clues from anomaly outcomes, was not taken) | 2026-11-14 | `07 D85` |
| Ethics | Stellaris's eight ethics (replaces the four-axis set of `01 §9.3` and the `docs/17` proposal) | 2026-11-16 | `07 D230` call 1 |
| Origins | Persona origins, not planet origins | 2026-11-16 | `07 D230` call 2 |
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
| Genemodding scoped | A gene pool per species in an empire, the persona's genome, the Biological path with the Worldseed | 2026-11-23 | `07 D286` |
| Institutions replace traditions | Policy trees gated by administrative capacity; the third civic slot opens at 8 institutions held (I1) | 2026-11-23 (I1 built 2026-12-01) | `07 D282` |
| M15 calls | Authoritarian–Egalitarian driven by lived conditions; government ethics change only by reform (embrace); about 30 civics; about 12 persona origins; drift monthly, never daily | 2026-11-29 | `07 D301` calls 1–5 |
| Pole mapping | The old poles map onto Authoritarian–Egalitarian by meaning; low tax and private robots move to the owners class | 2026-11-29 | `07 D301` call 6 |

## Not yet built or still open

- **The peoples** (`07 D285`): SP1a merged on 2026-12-04; SP1b and SP1d come next on track SP, and SP1c after track PR's site registry. The `§14` calls went to the owner as questions 1–6 of 2026-12-04, and SP1a builds on their recommendations. Open for the owner (`§14`): whether learning that a people is the founders' heirs changes any rule; whether an AI humanity appears in a Sandbox by default; the humanoid look in both modes or Sandbox only; the portrait budget. Hers to write: the five peoples, their names, worlds and histories, six event chains, five home-site threads, the stateless people's story, the mode names.
- **Civics:** none of the 30 has a unique rule yet (`07 D301` M15c).
- **Persona origins:** all 12 backgrounds are placeholders for the owner's names, effects and stories (DESIGN open questions).
- **LR1:** the codex, fragment chains, the dormant remnant; the lore itself, which the owner writes.
- **DX1:** the site registry, layered digs and condition ratings.
- **Genemodding** (`07 D286`, GM1–GM4) is on track GM since 2026-12-04 and not built; see [Pops and society](Design-Pops-and-society#genemodding-designed).
- **The precursors and Automata worldbuilding** (`D280`) is named in `07 D283` as a scope that the Synthetic ascension path waits on; it has no `07` entry.
- **Stale text to fold:** `docs/17 §0` row 4 and `§3.2` still read "humans plus seven core species", which `07 D285 §13` replaces with five core peoples and humanity. `docs/17 §1` describes the built precursor chain as "6 clues from survey and anomaly outcomes", where `07 D85` built clues from the six precursor sites and opened deep caches; `01 §3`'s trait examples (Industrious +10% ore, Thrifty, Sedentary, Nonadaptive) are not the built traits of `07 D99`.

## Discrepancies noted

- **Whether the three-era backstory is adopted.** `docs/17 §3.4` call 9 offered "A (recommended): three eras (Elders, Concord, Successors) plus one dormant remnant power", B one precursor empire, C two eras with no dormant power. The owner's recorded answer (`docs/17 §0` row 9 and `07 D230`) is "The fallen precursors are an offshoot of the storyline precursor (the dormant power is a Concord offshoot)". The answer confirms a dormant power descended from the Concord but does not say whether the Elders layer stands.
- **The civic count as an open question.** `docs/DESIGN.md`'s open questions still list "`docs/17`'s civic count (about 30 stands as the proposal)", while `07 D301` call 3 (2026-11-29) records the owner's answer, about 30, and M15c built 30 (merged 2026-11-30 per `00-status`).
- **Drift's cadence in `01`.** `01 §9.3`'s heading reads "Drift (1.0, daily at 1/30)" and `01 §6.1` says "drift is 1.0", while the "As built (M15b)" block under `01 §9.3`, `07 D301` and `00-status` (merged 2026-11-30) say drift runs monthly on each empire's politics day.

## Sources

- 01 §3 Empires and species, 01 §4.2 Interstellar exploration, 01 §9 Civilisational progression (§9.3)
- 17 Civilisations, discovery and terraforming: §0 the owner's calls, §3 proposals
- 19 Factions and characters (§1, §3.2)
- 20 Tech hooks
- 07 decisions: `D45`, `D85`, `D86`, `D97`, `D99`, `D139`, `D214`, `D216`, `D219`, `D230`, `D278`, `D282`, `D283`, `D285`, `D286`, `D301`
- DESIGN.md (Peoples row, open questions, change log), 00 status (M15a–M15d, D282 I1)

## Related pages

- [Overview](Overview)
- [Progression](Design-Progression)
- [Factions and characters](Design-Factions-and-characters)
- [Starts and exploration](Design-Starts-and-exploration)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Colonies and surfaces](Design-Colonies-and-surfaces)
- [Pops and society](Design-Pops-and-society)
- [Megastructures](Design-Megastructures)
- [Events and crises](Design-Events-and-crises)
- [Ground combat](Design-Ground-combat)
- [Flight view](Design-Flight-view)
- [Modding and data](Design-Modding-and-data)
