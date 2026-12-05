# Progression

**Status:** in progress, as of 2026-12-04. Government, policies, edicts, eras I–III and the modifier system are built (M7). The tech tree rework of `07 D278` is built and merged in phases T1 to T5c (2026-11-23 to 2026-11-27). Institutions replaced traditions in `07 D282`'s phases I1 and I3 (merged 2026-12-01), with I2a (2026-12-02) and I2b (2026-12-04, save 66); the rest of I2, I4 and I5 are not built. The research rework of `07 D314` has RR1 built (merged 2026-12-03, save 65); RR2 is not merged as of 2026-12-04.

Progression is how an empire changes what it is and what it can do over a 300-year game. Technology is an open tree of 404 techs climbing toward Kardashev Type III; institutions (which replaced traditions on 2026-12-01) are policy trees bought with unity and gated by administrative capacity, and finished trees lead to ascension perks; authority, civics, policies and edicts set the rules of government; eras unlock systems as an empire grows. Every effect of all of these reaches the simulation through one path, the modifier system, so every number on screen can show the stack that made it.

![The Kardashev climb from Type 0 to Ascendant](img/kardashev.svg)

![The tech tree: one mark per tech, by category and tier](img/tech-tree-overview.svg)

The chart shows the tree as content holds it on 2026-12-02. The same chart with every tech named: [the full tech tree](img/tech-tree.svg). Both are drawn from `data/content/techs.json` by `.github/scripts/wiki_charts.py`.

## How it works

### The modifier system: one effect pathway

Every effect from techs, traditions, civics, authorities, policies, designations, ascension perks, edicts, events, situations, leaders, difficulty and the persona's skills is a modifier row (`02 §5`, built in M7, `07 D36`).

- A row is `(scope kind, scope id, key, value, op, source, expires tick)`. Keys are interned names such as `job.miner.output` or `pop.skill_gain`; an unknown key is refused at load.
- The effective value of a `(scope, key)` pair is `base × Π(1 + mul) + Σ add`.
- **Factors** (job outputs, research, unity, trade value, freight, costs, growth, mortality, skill gain and decay, adjacency scale, piracy growth) fold with base 1, and the consumer multiplies in its own base (for example 4.0 per miner). **Terms** (happiness, stability, amenities, housing, slots, caps, service radius, skill output, tax tolerance, accessibility, piracy security, influence's add) fold with base 0 (`07 D36`).
- The cache holds one entry per `(scope, target, key)` with `[Π(1 + mul), Σ add]`. Empire entries sit in a dense empire × key array; a colony's value is its owner's entry combined with its own, written into colony columns on refold.
- Any insert, removal or expiry marks its key dirty. Dirty entries refold in daily step #9 and again in #27 (`cleanup`), so nothing is reapplied unless its inputs changed. The cache is derived, never saved, and rebuilt on load.
- The tooltip query returns the full stack with sources, for example "Miner output: 4.0 base; +15% Mining World; +10% Mining Guilds; −25% low stability". `CLAUDE.md` requires a breakdown on every number shown.

The M7 acceptance test folds the Mining designation, Mining Guilds and Deep-Core Mining into the homeworld's miner factor `1 × 1.15 × 1.15 × 1.10`, and changing one modifier refolds exactly one cache key (05 M7).

Designed and not built: under the tech rework, tech modifiers will stop being rows. The fold of a dirty `(empire, key)` entry will add the known techs that carry the key from an index built at load, and the tooltip will list them as it lists rows (`07 D278 §13`; on T2's list of work still to do).

### Technology: an open tree to Kardashev Type III

The owner reworked the tree on 2026-11-21 (`07 D278`). The rules below are `01 §9.1` as rewritten for it.

**What is built.** Track T built the rework in phases, each merged into `main` after its gate (`00-status`; `07 D278`'s "Built" blocks; `07 D293`):

| Phase | What it holds | Merged into `main` |
|---|---|---|
| T1 | the open tree: 399 techs in the first content pass, goals, deeds, no draw | 2026-11-23 |
| T2, first slice | the Kardashev rating and type gates, tier 3's doubled cost, the idle bank cap | 2026-11-23 |
| T2, second slice | insight, tech skipping, reverse engineering of a fleet (save v41) | 2026-11-24 |
| T2, keys slice | five keys the tree raises (`survey.speed`, `dig.speed`, `anomaly.chance`, `structure.cost`, `structure.speed`) | 2026-11-24 |
| T3 | the AI researches by goals from need and personality | 2026-11-24 |
| T4 | the tree view | 2026-11-25 (built 2026-11-24) |
| T5a | six keys on trade and intrigue, two bench rows, a pace line in `tools balance` | 2026-11-25 |
| T5b | the Dyson line (`07 D278 §16`): a basic Swarm known at the start, six sections, the Sphere and the Aperture; tier 3 at 4,600; new energy anchors | 2026-11-26 |
| T5c | the pace after the delivery fix (`07 D293`): the count gates at 178 and 222 techs, the AI's Coronal Collider floor, the knowledge lines at about 70% | 2026-11-27 |

**Fields and categories.** Three fields, physics, society and engineering, with four categories each (twelve in all). Physics gained astrogation, society gained security, engineering gained voidcraft (`07 D278 §1`). Since the research rework's first phase (`07 D314` RR1) research is one pool divided between six to ten free slots; the fields group the tree, the tier gate and the `empire.research.<field>` bonuses (below).

**Researchable.** There is no draw. An empire may research any tech that is researchable:

| Condition | Rule |
|---|---|
| Prerequisites | all of its `prereqs` known, and at least one of its `any` when it names some; either may be in another field |
| Tier | tier t + 1 of a field opens once 6 of its tier-t techs are known (was 4 before the rework) |
| Deed | its `when` condition holds, when it has one: a dig, a first contact, a battle, a great work, a finished tradition tree; the tree shows the deed in words |
| Age | its age's Kardashev type is reached: Type I for tiers 4–5, Type II for tiers 6–7 |
| Insight (built in T2, 2026-11-24) | or its insight has reached half, which waives all of the above (tech skipping) |

No prerequisite sits in a higher tier, and there are no forks: nothing an empire researches closes anything else (`07 D278 §3`).

**Tiers and ages.**

| Age | Tiers | Content | Gate |
|---|---|---|---|
| Toward Type I | 0–3 | near space, the first jump, an interstellar empire; ends with the Dyson Swarm | none |
| Toward Type II | 4–5 | stellar engineering toward a full Dyson Sphere | Type I |
| Toward Type III | 6–7 | speculative science and the largest great works | Type II |

All tier-0 techs are known at game start.

**Counts** (counted in `data/content/techs.json` on `main`, 2026-12-02). 404 techs: 134 in physics, 133 in society and 137 in engineering.

| Field | Tier 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | Total |
|---|---|---|---|---|---|---|---|---|---|
| Physics | 2 | 18 | 22 | 24 | 21 | 18 | 16 | 13 | 134 |
| Society | 2 | 18 | 22 | 24 | 20 | 18 | 16 | 13 | 133 |
| Engineering | 3 | 18 | 23 | 25 | 20 | 18 | 17 | 13 | 137 |
| All | 7 | 54 | 67 | 73 | 61 | 54 | 49 | 39 | 404 |

By category: computing 35, particles 36, astrogation 32 and field manipulation 31 (physics); biology 34, statecraft 37, economics 31 and security 31 (society); industry 36, materials 35, propulsion 33 and voidcraft 33 (engineering). The techs added after T1's 399 are T5b's Dyson Swarms (tier 0) and Dyson Aperture (tier 6), SY1a's Robotic Workforce (tier 2), SY1b's Synthetic Minds (tier 4) and H2c's Integrated Escorts (engineering, tier 3, materials; it unlocks the escort clamps; `07 D288 §2`, merged 2026-12-01). 51 techs carry a `when` gate: 49 deeds and two counts of techs known (`swarm_fabrication` at 178 and `sphere_closure` at 222, `07 D293`). 4 are `found` rather than researched, reached only by insight (`phase_shielding`, `cosmic_string_harvest`, `guardian_intelligences`, `living_metal`). No empire is meant to finish the tree in a 300-year game: a strong one reaches Type III around years 280–320 knowing about 70% of it (the owner, 2026-11-26; `01 §9.1`, `07 D293`). Techs grant buildings, districts' extra caps, ship hulls and components, modifiers, policies and the great works.

**One pool, six slots** (`07 D314` RR1, `01 §9.1`). Researchers, the Capital and research stations make one pool a day. An empire divides it between its slots by whole-percent shares summing to 100. A slot holds any researchable tech that no other awake slot is on. An empire has six slots and one more for each administrative-capacity breakpoint it holds, ten at most; a slot above capacity goes dormant after a month of grace, keeps its project, bank and share, and is paid nothing until it wakes. A slot's pay is its share of the pool times `empire.research.<field>` of its project's field, and it buys hundredths of the tech that stay on the tech when the slot moves on. A new empire starts with half the pool on its first slot (the Hyperspace Drive's) and a tenth on each of the other five.

**Goals are the queue.** An empire keeps up to six goals in order. An awake slot with no project takes the cheapest researchable tech no awake slot is on, on the way to the first goal that has one (a prerequisite or the goal itself; from an `any` group with none known, any of them). When the way holds a tech in a tier of its field still shut, the slot takes the cheapest researchable tech of the tier under that field's lowest shut one, so a goal opens its own tiers. With no such step, a slot on Auto takes the cheapest researchable tech of the field the fewest awake slots are working; with Auto off it waits and prompts. A slot on Auto, the player's or an AI's, serves that field first: the goals' step in the field, else the field's cheapest (`07 D314`). Every empire starts with the Hyperspace Drive as its first goal. `PickResearch` puts any researchable tech in a slot at any time; what was paid stays on the tech the slot leaves. Goals, picks, Auto and shares are commands (`SetResearchGoals`, `PickResearch`, `ResearchAuto`, `SetResearchShares`) in both RTS and TB.

**Cost.**

```
cost(tech) = base(tier) × (1 + 0.012 × techsKnown) × sprawlPenalty × empire.techCost
             × (1 − diffusion) / research.speed(category)
base = [0, 110, 380, 4600, 4800, 10000, 22000, 50000][tier]
```

The Hyperspace Drive carries an explicit cost of 150. `research.speed.<category>` divides the cost; it replaced the old draw weights, at a third of their values (`07 D278 §2`).

**Diffusion.** A tech costs 4% less for each empire in contact that knows it, 8% for a commercial-pact partner, and 12% for a pact partner while the empire's trade policy has no tariff (Free), times `research.diffusion`, capped at 50%. Free trade with empires ahead is the fastest way to catch up (the owner's call 4, `07 D278 §15`). As built, diffusion is summed over the contact mask at the cost check (track T's call).

**The Kardashev rating and types** (built in T2's first slice; anchors re-set in T5b, `07 D278 §16`).

| Rating | Energy made by the empire's markets a month |
|---|---|
| K 0.73 | 45 |
| K 1.0 | 1,200 (a full Dyson Swarm on a G star) |
| K 2.0 | 15,000 (a K star's closed Sphere, 18,000, clears it alone) |
| K 3.0 | 1,000,000 |

The anchors were 45 / 2,000 / 50,000 / 1,000,000 after T2's first slice; T5b set them from the Dyson line's yields (`01 §9.1`, `07 D278 §16`). The rating is read once a year, interpolated on the logarithm between the anchors (`research.kardashev.energy`). A type is a latch: an empire takes the next type when its rating reaches it and it holds that type's finished structure, checked yearly and when a work is finished. The structures are the Dyson Swarm for Type I, the Dyson Sphere for Type II and the Star Lattice for Type III (`research.kardashev.types`, `07 D277`). An empire keeps the type whatever happens to its energy afterwards. The same rule holds for AI empires, which order the great works themselves (below). Two techs wait for breadth as well as prerequisites: the Swarm's last section's tech (`swarm_fabrication`) for 178 known techs and Sphere Closure for 222 (160 and 210 until T5c), so a type cannot be had by a beeline (`07 D293`).

**An idle field's bank** holds at most the cost of one tech of the next age's first tier at that day's price: tier 4 before Type I, tier 6 before Type II, tier 7 after.

**Pacing.** The starting empire makes 7 points a field per 30 days (2 researchers × 6 / 3 plus Capital I's 3 per field). The Hyperspace Drive costs `150 × (1 + 0.012 × 6) = 161`, so it lands at about 2 years. Opening tier 2 takes six tier-1 techs at about 123 each, about 740 points a field. On the T2 host runs, by year 100 between 1 and 4 of the 8 AI empires had reached Type I, depending on the seed (`07 D278`, "Built: T2, the first slice").

**The three ways to learn a tech** (the owner's call 2, `07 D278 §5`; built in T2's second slice, 2026-11-24, except taking a captured building apart):

| Way | Rule |
|---|---|
| Research | the empire's researcher pops, points a field a month against the project's cost |
| Reverse engineering | a ship, building or relic of unknown tech taken apart at the capital (`ReverseEngineer`, `Dismantle`): 60 days for a ship, scaled by hull size; each unknown tech aboard gains 30% insight; the item is consumed |
| Scavenging | digs and anomalies pay insight through the event effect `{ "tech": "progress", "id", "points" }`; caches pay hulls and relics to use or take apart |

**Insight** is the share of a tech's cost already paid. An empire holds up to sixteen insights; when full, the smallest gives way. Holding and using an item of unknown tech builds insight at 1% a month to a ceiling of 50%. A battle against a design with a component the empire cannot build gives 2% a battle, to 25%. FC4's steal-tech operation gives 50% on the stolen tech. At half, the tech can be researched without its prerequisites, tier, type or deed; at the whole, it is known.

**The tree view** (T4, built 2026-11-24) is the research screen: tiers as columns under the three ages' banners, a category a row, a tech a card, every prerequisite a line. The header carries the era, the techs known, the Kardashev rating and type, and what the next type still needs. A card shows its state (known, the project, researchable, waiting for its deed, locked), its insight, and in its hint what it does, what shuts it and its cost factor by factor. A click researches a researchable card and sets or clears a goal on any other; the goals (six, in order, drag to reorder), a search and the filters sit beside the tree. The fleet screen lists a fleet's unknown tech and carries the Reverse engineer order; reaching a type fires its event and a line in the turn report (`01 §9.1`).

**Tech hooks.** About 150 techs carry one modest modifier and point at an effect the game cannot express yet: M17's trade, FC4's espionage, the great works, new components, building grades, policies. `docs/20` lists every one (for example `swarm_fabrication`, `stellar_collectors` and `swarm_coordination` "Required for the Dyson Swarm great work"; `planetary_remodelling` "Unlocks terraforming of settled worlds"). Track T wires them in T2 and T5 as those systems land (docs/20).

**Bigger without power creep.** Over tiers 0–3, the stacked bonus on every modifier key the old tree had equals the old tree's; `07 D273`'s two size levers (`empire.colonyPops`, `empire.popUpkeep`) stay on their own techs (track T's call, `07 D278 §15`).

### The research rework (first two phases built)

The research rework is the owner's direction of 2026-12-02 (`07 D314`), scoped by track T in docs/26. The scope was merged into `main` as documents on 2026-12-02. Its first phase, RR1 (one pool, the slots and their shares, progress kept on the tech, the goal walk per slot), merged on 2026-12-03 (save v65); RR2, implementation (a tech that opens something needs a ship-class bill before it can be used), merged on 2026-12-05 (save v73); RR3 onward is not built. The owner asked to move research away from the physics / society / engineering frame toward more specialisation, with one research total divided between six slots, and with research in two components: knowledge that spreads slowly by trade and openness, and implementation that takes faction-scale capital "(or immense personal wealth)" (`07 D314`).

What the scope proposes (`docs/26`):

- **Disciplines.** The tree's twelve categories become the disciplines that research is divided among. The three fields stay as groupings: a colour, a band on the tree, and the breadth the tier gate counts (six techs of a field's tier still open the next). No tech moves (`docs/26 §3`).
- **One pool, six slots.** Researchers make one research pool; the `research_split` policy goes. The pool is divided between six slots, each with a project, a share in steps of 5% (the shares sum to 100%) and optionally a lead. Progress is kept on the tech, so moving a slot loses nothing. Goals stay the queue, walked per slot (`docs/26 §3`).
- **Knowledge and implementation.** Knowledge is a share from 0 to 100% held on every tech; insight folds into it, and the tree's gates read it. Once any faction knows a tech, every other faction gains knowledge of it each year through a link term (contact, commercial pact, research pact, free trade) and a new Openness policy (Open, Guarded, Sealed); this replaces the diffusion discount. Implementation makes a known tech usable: a project billed in credits and commodities by tier and by what the tech opens, with a queue and a budget, 10% cheaper for each faction that has implemented it, to half. A persona can implement a tech for her own company or buy a licence (`docs/26 §4`).
- **Specialisation.** Leads on slots (3% a level, 10% more in the lead's trait discipline), civics, authorities, origins, institutions, factions and great works act on the per-discipline keys (`research.speed.<discipline>` exists for all twelve) (`docs/26 §5`).
- **Synergy.** Pairs: each discipline has two to four partners taken from the tree's cross-category prerequisite lines (398 of 917 lines cross categories); two slots on partner disciplines, each with at least 10% of the pool, both run 10% faster. Paths: eight named arcs across two or three disciplines, each a tag on about a dozen techs, with bonuses at three, six and nine implemented (`docs/26 §6`).
- **Phases.** RR1 (one pool, slots, knowledge, the goal walk per slot, 700–900 lines), RR2 (implementation, 600–800), RR3 (spread and the Openness policy, 250–350), RR4 (leads, discipline keys, pairs and paths, 300 lines and content), RR5 (the persona's implementation and licences, 250–350), RR6 (balance on eight seeds) (`docs/26 §8`). The spec session's placement: track T plans RR1 and builds nothing until K-pace and `07 D282` I2a are on `main`; RR1 and RR2 come before I5's re-tune and `07 D308`'s final acceptance (`07 D314`).

**The owner's four calls** (2026-12-02; `docs/26 §9`):

| Call | Her answer |
|---|---|
| What each slot holds | "6 free slots, and you gain an extra slot for a given amount of admin capacity" (her own words; the recommended option was a discipline with its own project) |
| How far implementation reaches | "Only techs that open a thing": 81 of the 404 techs (buildings, hulls, parts, policies, great works); research costs stay as they are. A tech that opens a weapon needs implementing too (2026-12-03) |
| The form of synergy | "Pairs and named paths (Recommended)" |
| How fast knowledge spreads | "Slow, still needs the capital/implementation component" (her own words): about forty years for a tier-3 tech from one commercial-pact partner, and a tech that opens a thing still needs implementing |

Track T's readings, to confirm with the owner: "free" means a slot is not bound to a discipline and takes any tech; one more slot at each institution capacity breakpoint, to ten slots at most (`docs/26 §9`). `07 D293`'s knowledge target (about 70% at year 300) needs restating once knowing and using are two things (`docs/26 §10`).

### Institutions (formerly traditions) and ascension

The owner replaced the Stellaris-style traditions with Civilization 5-style policy trees named **institutions**, gated by administrative capacity (`07 D282`, 2026-11-23). Phases I1 (rules and content) and I3 (the AI) were built by track M and merged into `main` on 2026-12-01 (save v58, `00-status`). The traditions of `01 §9.2` (three trees of an adoption effect, five perks and a finisher, built in M7) are gone from the game; saves convert them on load.

- **Trees.** Twelve: the owner's seven (Exploration, Expansion, Commerce, Internal Development, Research, Industrialism, Militarism) and the five she added (Diplomacy, Statecraft, Intrigue, Great Works, Commonwealth) (`07 D282 §6–§7`, call 1).
- **Shape.** Each tree has an opener, 15 institutions in five tiers of three, and a finisher: 17 choices a tree, 204 in all. An institution needs its tree open, its tier unlocked by capacity, and one institution of the tier before. Every institution can be taken in time; there are no exclusive picks (call 2). A finished tree grants an ascension perk slot (`07 D282 §2`).
- **Capacity tiers.** Tier I is open from the start. `07 D282 §3` set tiers II to V at administrative capacity 60 / 110 / 180 / 270; as built they are provisionally 45 / 57 / 120 / 220, read off the AI's median capacity curve, for I5 to re-tune. After 30 days under a breakpoint the tiers above go dormant: their effects stop, they stay held, and they wake at no cost when capacity returns (call 3). No institution grants capacity.
- **Cost** in unity: `150 × (1 + 0.15 × held) × (1 + 0.20 × breakpointsReached) × sprawlPenalty`. Taking an institution spends no capacity (`07 D282 §4`).
- **Opening.** Every tree is open from the start except Diplomacy and Intrigue (a first contact) and Great Works (one finished great work) (`07 D282 §5`).
- **What I1 left pending.** 137 of the 204 choices need a rule or key the game does not have (the "daggered" ones). In I1 they are shown as "(coming)" and cannot be taken until I2. A tree finishes in I1 only with at least 8 live institutions, so only Expansion, Internal Development, Research and Industrialism can finish. Two interim opener effects stand until I2: Expansion's opener gives pop growth +10% and Internal Development's gives job output +5% on every job (`07 D282`, "I1 and I3 as built").
- **Other built rules.** The command is `AdoptInstitution`; the third civic slot opens at 8 institutions held; the AI takes the available option with the best personality weight and builds an administrative office when capacity is within 10 of a breakpoint (I3). The Institutions tab on the research screen is plain; I4 will draw the grid and the capacity bar.
- **Ascension perks.** Built: three perks (Technological Ascendancy, Interstellar Dominion, One Vision), unchanged by I1. Master Builders and the ascension path openers are 1.0.

**Ascension paths** are designed and not built. `01 §9.8` describes Biological, Synthetic and Psionic paths, each a 3-perk chain with special projects and events. The owner revised this on 2026-11-23 (`07 D283`, call 2): the Psionic path is the path to the Singularity (the Expanse scope); a Synthetic path opens after contact with the Automata; Biological ties to genemodding, which a new scoping session will plan for both the persona and the empire's species. The capstones will be new structures designed with the paths (call 3, option B). M19b, the ascension phase, left M19 and will be built once those three scopes land. Full AI persona cores belong to the synthetic ascension; AI cores as a researchable tech that improves characters' efficiency are the owner's call of 2026-11-23 (`07 D284`).

### Authority, civics, policies and edicts

Built in M7 (`01 §9.5`).

**Authority.**

| Authority | Elections | Bonus |
|---|---|---|
| Democratic | every 5 years (`07 D241` call 5) | +5 stability; vote weight 1 per pop |
| Oligarchic | every 10 years (council) | +5% research |
| Autocratic | ruler for life | +1 influence |

Reform costs 200 influence and has a 10-year cooldown. 1.0 adds Hive, Machine and Corporate authorities (`01 §3`); machine and hive species are NPC only (`07 D230`). The authority also sets whose weight counts in politics, the agitation rate and suppression price ([Factions and characters](Design-Factions-and-characters)).

**Civics.** Two per empire, a third once 8 institutions are held (`07 D282` I1; it was a finished tradition tree). Each is a set of data-driven modifiers. M15c (`07 D301` call 3, merged 2026-11-30) grew the civics from 8 to 30, each gated by ethics and authority, set with `Command::SetCivic` (see [Civilisations and species](Design-Civilisations-and-species)). The eight built in M7:

| Civic | Effect |
|---|---|
| Mining Guilds | +15% ore |
| Merchant Republic | +1 hub, +10% trade value |
| Technocracy | +10% research |
| Warrior Culture | +10% fleet damage |
| Agrarian Idyll | +food, +amenities from agricultural districts |
| Meritocracy | `pop.skill_gain` +15%, `pop.skill_output` +0.05 |
| Corporate Charter | `tax.tolerance` +0.05, +5% trade value |
| Feudal (FC4) | no modifier rows; NPC fiefs. Open to autocracy and oligarchy only; a seeded 25% share of AI empires hold it (`07 D219`) |

Ethics drift (`01 §9.3`) was built in M15b (merged 2026-11-30): each cohort moves 1% a month toward its colony's lived-conditions target (`00-status`).

**Policies.** Free to set, with a 10-year lock unless stated:

| Policy | Options |
|---|---|
| Living standard | as `01 §6` |
| Immigration | Open / Selective (default) / Closed; 1-year lock |
| Emigration | Free / Closed; 1-year lock |
| Refugees | Accept / Refuse; 1-year lock |
| Trade | Free (tariff 0) / Protectionist (domestic markets first, tariff 20%) |
| Taxation | Low 0.10 / Standard 0.25 / High 0.40 / Punitive 0.60; 1-year lock |
| Commerce | Credits / Mercantile / Innovation |
| Education | Minimal (`pop.skill_gain` × 0.75, free) / Standard (free) / Generous (× 1.5 at 0.2 credits per pop per 30 days); 1-year lock |
| War philosophy | defensive / unrestricted |
| AI and automation stance | flavour for 1.0 events |

Conceding a party's demand is a policy change.

**Edicts.** Temporary empire buffs paid in influence or credits per 30 days, available from Era II. Built: Mining Subsidies (+10% ore for 2 years at 30 credits per 30 days), Research Grants, the Trade Charter, and the Levy (100 influence once; seizes 50% of every colony's private wealth; −10 happiness for a year). M17b's market subsidies (levels 1–3) are paid on the edicts row.

### Eras

Built for eras I–III in M7 (`01 §9.6`); Era IV is 1.0.

| Era | Gate | Unlocks |
|---|---|---|
| I Dawn | start (pre-FTL) | in-system colonies, domes, habitats, stations |
| II Expansion | Hyperspace Drive known, First Jump completed, and ≥ 1 colony outside the home system | hub designation beyond the capital, starbase size 4, a second tradition tree concurrent (dropped by `07 D282 §2`: capacity is the gate for institutions), edicts |
| III Consolidation | 8 colonies across ≥ 4 systems or a federation, and any tier-3 tech | factions active (1.0), trade fleets (1.0), mid-game crisis timer (1.0), Galactic Exchange (1.0), starbase size 6 |
| IV Apex (1.0) | any tier-5 tech and 20 colonies or a megastructure | megastructures, ascension paths, endgame crisis eligible, Apex buildings, Citadel tier |

Era is per empire; the **galactic era** is the highest over all empires and drives crisis eligibility. Gates are checked daily. Reaching an era pays unity and fires a flavour event. Score weights scale by era (era bonus 0 / 50 / 150 / 400). FC4's AI operations take their rank from the era (rank 1, 2 or 3 in Dawn, Expansion and Consolidation, `07 D219`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Modifiers as the one pathway | Every effect is a modifier row folded into a dirty-keyed cache; factors at base 1, terms at base 0; refold in #9 and #27 | 2026-11-06 | `07 D36` |
| Skill modifiers | `pop.skill_gain`, `skill_decay`, `skill_output`; Education policy; Meritocracy; Guilds | 2026-11-02 | `07 D27` |
| Taxation | Four tax rates, commerce policy, the Levy edict, Fair Levies | 2026-11-02 | `07 D28` |
| Tree size and shape | About 400 techs as a climb to Kardashev Type III (replaced 76 techs over tiers 0–4) | 2026-11-21 | `07 D278 §15` call 1 |
| How research is chosen | An open tree with goals; research, reverse engineering and scavenging; use of unknown tech builds insight and allows skipping (replaced the Stellaris-style draw of three, `01 §9.1` before the rework and `07 D36`) | 2026-11-21 | `07 D278 §15` call 2 |
| Forks | No forks | 2026-11-21 | `07 D278 §15` call 3 |
| Deeds and diffusion | Deeds gate techs; diffusion, with free trade with stronger empires raising the catch-up rate | 2026-11-21 | `07 D278 §15` call 4 |
| Kardashev rating | Measured from energy captured | 2026-11-21 | `07 D278 §15` call 5 |
| Megastructures in the tree | Swarm part of the Type I gate, Sphere of Type II, speculative tech the path to Type III; a separate session scopes the great works (Prima, Maiora, Magna, Grandia Opera Astralia) | 2026-11-21 | `07 D278 §15` call 6 |
| Unknown tech | Use to 50%, dismantle for more | 2026-11-21 | `07 D278 §15` call 7 |
| The Dyson line | A basic Swarm known from the start; techs raise its enclosure; a full Sphere takes the star's whole output; a Dyson Aperture later; Type I is a full Swarm, Type II a closed Sphere; anchors and costs re-set to the pace | 2026-11-25 | `07 D278 §16` |
| The AI and the great works | The AI builds the great works as part of development, triggered by having the resources; a type needs its structure for every empire | 2026-11-23 | `07 D278 §15` call 8 |
| Track T's cost calls | Tier 3 at twice its first cost (base 2,400, tier 4 4,800, tier 5 10,000), replacing `07 D278 §6`'s starting base of 1,200 / 3,400 / 9,000; energy anchors 45 / 2,000 / 50,000 / 1,000,000 (**T5b, `07 D278 §16`:** tier 3 at 4,600, carrying Type I's timing, and the anchors 45 / 1,200 / 15,000 / 1,000,000, set from the Dyson line's yields); idle bank capped | 2026-11-23 | `07 D278 §15` |
| Institutions | Traditions replaced by twelve institution trees of 17 choices, every choice takeable in time, tiers unlocked by administrative capacity, dormant after a month under a breakpoint, named "Institutions" (replaces `01 §9.2`'s traditions) | 2026-11-23 | `07 D282 §13` calls 1–4 |
| The Dyson line's open points | Each ladder tech opens the Swarm's next section and "fully built" means every section; six sections; a tier-6 Aperture | 2026-11-25 | `07 D278 §16` calls 7–10, DESIGN change log |
| Knowledge target and the count gates | Strongest empire about 70% of the tree at year 300 (was 80%); the Swarm's and the Sphere's gate techs at 178 and 222 techs known, section costs unchanged; the AI's Collider floor at 5% | 2026-11-26; 2026-11-27 | `07 D293` |
| Research rework | Disciplines from the twelve categories; one pool divided between six free slots, more from administrative capacity; knowledge that spreads slowly and implementation for "Only techs that open a thing"; pairs and named paths | 2026-12-02 | `07 D314`, `docs/26 §9` |
| Ethics model | Stellaris's eight ethics (replaces `01 §9.3`'s Collectivist–Individualist axis with Authoritarian–Egalitarian in CV1) | 2026-11-16 | `07 D230` call 1 |
| Ascension paths | Psionic is the Singularity path; Synthetic after Automata contact; Biological with genemodding; new capstones; M19b leaves M19 (replaces `01 §9.8`'s three generic paths) | 2026-11-23 | `07 D283` calls 2–3 |
| Election intervals | 5 years for democracies, 10 for oligarchic councils (replaces `01 §9.5`'s 10 and 20) | 2026-11-18 | `07 D241` call 5 |
| Feudal civic | Autocracy and oligarchy only; no modifier rows; 25% of AI empires hold it | 2026-11-21 | `07 D219` |

## Not yet built or still open

- **Left from T2 to T4:** taking a captured building apart and the colony screen's unknown-tech mark, which wait for a recorded capture (`07 D284`); `unlocks.deposits`, left out of T5 for T4's field readout or the exotic chain; tech modifiers read from an index instead of rows (`07 D278 §13`).
- **The Type II pace (K-pace).** As of 2026-12-01 AS0's audit found Kardashev Type II reached by 2 of 64 AI empires, against T5c's 27–29 (`07 D308`). Track P's K-pace merged on 2026-12-02: on 8 seeds to y300, 10 of 64 AI empires reach Type II (7 of them on seed 1) and 29 reach Type I. The AI-planning row is over its limit and carried on the owner's answer (310.6 µs against 300 and 323.7 against 286; no known fix). The bar of 12 Type II empires moves to `07 D308`.
- **Institutions, phases I2, I4 and I5** (`07 D282 §12`): I2 makes the 137 daggered institutions live, tree by tree as their systems exist (I2a merged on 2026-12-02: finisher grants, `empire.buildSpeed` and the first live rows of five trees; I2b merged on 2026-12-04); I4 draws the grid, the capacity bar and the turn report's dormant lines; I5 re-tunes the breakpoints and the cost. Carried to I5 from the I1 merge: the typical tree share at 48.8% against the 55% line, fewer AI empires at Type I (25 against 33), tiers opening at years 13 / 22 / 69 / 100 against §3's 15 / 40 / 90 / 160, and institutions held far ahead of pace (all 74 by year 200 against 35–50 by year 300) (`00-status`, 2026-12-01).
- **The research rework** (`07 D314`): RR1 merged on 2026-12-03; RR2 (implementation, which now includes the weapon techs) comes next. As of 2026-12-04 it passed both judged pairs with the owner's narrowing (question 31, A: machine tools only at tiers 6 and 7 of the work class); its bench, gate and re-bless are queued after RB2. The exploitation ladder follows RR2. The owner confirmed both readings of her slot answer (a slot takes any tech; one more slot at each capacity breakpoint, ten at most).
- **Type III.** T5b timed Types I and II and the knowledge shares only; Type III's 1,000,000 anchor and the Star Lattice gate were left to the great works' O4 (DESIGN, 2026-11-25). The sources read do not say whether any empire reaches Type III on the host runs.
- **Ascension paths, their capstones and the ascension victory**, after the Expanse (`D281`), the precursors and Automata worldbuilding (`D280`) and a genemodding scope. `D280` and `D281` are named in `07 D283` but have no entry in `07` yet.
- **Era IV** (Apex) and its unlocks are 1.0.
- **Open with the owner:** how the eras of `01 §9.6` sit beside the tech tree's three Kardashev ages. Era IV's gate names a tier-5 tech and a megastructure, which under the rework reads as Type I (`07 D278 §15`; DESIGN's open questions).
- **The great works' roster** and their four scales are scoped in a separate session.
- **Stale text to fold:** `01 §4.1` still says the Hyperspace Drive is "always among the first three physics options offered"; `01 §3`'s research row prices it at 168 points (the old `1 + 0.02 × techsKnown` multiplier), where `01 §9.1` gives 161; `01 §9.5` still gives election intervals of 10 and 20 years; `05`'s M22 row still plans 250 techs; `01 §9.2` still describes the traditions that `07 D282` replaced; `01 §9.1`'s header note says "Still to build (T5)", though T5a to T5c are merged.

## Discrepancies noted

- **Era III's unlocks against systems built without an era gate.** `01 §9.6` lists "Factions active (1.0), trade fleets (1.0), ... Galactic Exchange (1.0)" as Era III unlocks. FC1's parties form on every empire's politics day with no era condition in its plan or build record (`07 D214`); M17c founds the Galactic Exchange "on the third pact or monthly when absent" (`00-status`, 2026-11-23); M17a's trade fleets name no era. The sources do not say whether these systems are gated by Era III as built.
- **Tech counts gated by deeds.** `01 §9.1`: "49 are gated by deeds". `07 D278 §4`: "About 60 techs are gated." The content on `main` (2026-12-02) has 51 `when` gates, 49 of them deeds and 2 counts of techs known, which matches `01 §9.1`; `07 D278 §4`'s figure was the scope's estimate.
- **The tech count.** `01 §9.1` gives "403 techs (134 in physics, 133 in society, 136 in engineering)" and 72 at tier 3. `data/content/techs.json` on `main` has 404, 137 in engineering and 73 at tier 3, since H2c added Integrated Escorts (`07 D288 §2`, merged 2026-12-01). `docs/26 §2` also counts 404. This page uses the content's numbers.

## Sources

- 01 §9 Civilisational progression (§9.1 to §9.8)
- 01 §3 Empires and species (opening research row)
- 02 §5 Modifiers
- 05 M7, 05 T and the 1.0 milestones
- 07 decisions: `D27`, `D28`, `D36`, `D219`, `D230`, `D241`, `D277`, `D278`, `D282`, `D283`, `D284`, `D288`, `D293`, `D301`, `D308`, `D314`
- 26 Research rework
- `data/content/techs.json`, `data/content/megastructures.json` (counts and the Type III structure)
- Daily summary, 2026-12-01 (K-pace, I2a)
- 20 Tech hooks
- 17 Civilisations, discovery and terraforming (§0, §1)
- DESIGN.md (open questions, change log)
- 00-status.md (merge records for T1 to T5c, D282 I1+I3, M15b, M15c, H2c)

## Related pages

- [Overview](Overview)
- [Civilisations and species](Design-Civilisations-and-species)
- [Factions and characters](Design-Factions-and-characters)
- [Megastructures](Design-Megastructures)
- [Economy and resources](Design-Economy-and-resources)
- [Pops and society](Design-Pops-and-society)
- [Events and crises](Design-Events-and-crises)
- [AI and victory](Design-Ai-and-victory)
- [Starts and exploration](Design-Starts-and-exploration)
- [Roadmap and status](Design-Roadmap-and-status)
