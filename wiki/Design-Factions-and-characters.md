# Factions and characters

**Status:** built, as of 2026-12-21. The persona's character and personal fleet (M12a, 2026-11-15), service, people and legacy (M12b, 2026-11-16), the four faction slices FC1 to FC4 (2026-11-19 to 11-22), the Employee modes (M16, 2026-11-21), the persona as force multiplier (M12c phase 2, 2026-11-28, with CW5c's weapon skills and talents, 2026-12-08), the twelve placeholder backgrounds (M15d, 2026-12-01), the persona's people (SP1d, 2026-12-05), longer lives and ruler cloning (GM-L, 2026-12-14), the 3D character creator (CC1 to CC4, 2026-12-08 to 12-15), the life path with its screens (OR1 and OR3, 2026-12-21, save 92), and the three persona gaps (survey charts; fuel, repairs and readiness at foreign ports; an Assign key for hired officers; save 97) are merged. Its 32 story events (OR2, 2026-12-22) are built on `track-ev-story` and wait for their gate. The ethics rename, drift and civics (M15a to M15c) are on [Civilisations and species](Design-Civilisations-and-species).

The player is a **persona**: one character with a personal fleet who can trade, fight for hire, serve an AI empire, or rule an empire as deeply as she chooses, delegating as it grows. Around her, every empire has **political parties** built from what its pops believe and how they earn their living, and **named notables** (rulers, heirs, councillors, admirals, governors, magnates) who lead those parties, scheme, marry and rebel. The persona's personal acts (a quest done, a campaign funded, a marriage, an assassination) move macro politics, and party politics in turn decide who holds posts, who goes to war and who secedes.

## How it works

### The persona: frameworks and kits

One persona entity, three frameworks, seven starting kits (`01 §19`, `07 D31`, `D44`, `D218`). Modes are kits and UI emphasis, not separate rule sets. While the persona leads a free company with no colony, the rail hides Empire, Research, Diplomacy and Leaders (`07 D133`).

| Framework | Kits | The persona is | Commands allowed |
|---|---|---|---|
| Empire | Empire | the ruler of empire 0 | everything |
| Independent | Trader, Mercenary, Settler; pirate as a path | a captain under a one-row free company with no colonies and a personal purse | own fleets and holdings, market trades, contracts |
| Employee | Commander, Leader, Scientist | a post in an AI-run empire 0 (`AI_RUN`) | the post's own fleet, colony or ship, and `Captain` acts; empire-wide orders are refused with `NotYourPost` |

**Start.** Persona games pre-run the galaxy AI-only for 10 years of a 300-year game, stretched with the game's length (15 years at Normal's 450; deterministic, behind a progress bar), so the home empire has FTL and neighbours; Empire mode starts at year 0.

| Kit | Starting state |
|---|---|
| Trader | 2,000 plain credits and one Freighter (civilian hull, 120 alloys, cargo 150) |
| Mercenary | 1,000 credits and 2 corvettes |
| Settler | 1,000 credits, one colony ship with its cargo, one corvette (`07 D44`), and survey charts of the three nearest unclaimed systems with a world to settle (2026-12-21) |
| Commander | Ensign in an AI-run empire 0, with 2 corvettes (`persona.json` `kits`) |
| Leader | governor of one colony of an AI-run empire 0 |
| Scientist | captain of a new science ship at the capital (`07 D218`, the owner's call 1) |

**Transitions** happen only through play (`07 D218` call 4): Independent → Empire by founding a colony (the free company becomes an empire with a ledger and the Empire-mode screens open); Employee → Empire at High Command or Ruler (the AI ruler is dismissed and `AI_RUN` clears); Empire → Employee through the removal setting or by abdication (`Captain::Abdicate`).

### Trading, contracts and reputation (M12a)

- **Trading:** buy at `price × 1.05`, sell at `price × 0.95 × (1 − tariff)`, the external terms of `01 §7.7`; the market's empire keeps the tariff. Buys are capped at 0.2 × stock per 30 days. The Captain's Trade card has a row a good with the ports under it, trades a lot, ten lots or as much as fits, and says before a click what a cargo costs a tonne, where it moves the price and for how long, and how much may still be bought this month. An empire's ports in a system share one price for a captain, and a cargo moves it: buying a fiftieth of what they hold doubles it, selling as much halves it, and half of that is gone in two weeks. What a taken delivery asks for moves nothing. Ports that hold 90 days of what they use ask and pay twice the usual price at most, and up to four times with less in store (`07 D341`); the captain's own buying can still push it above that. The ports' own prices, which the empires trade at, answer only through the market rules, within 10 days. Delivery contracts pay `0.3 × price × amount` on top of the sale; goods bought at the contract's own market while it runs don't count.
- **Contracts** are generated on the issuer's planning day, at most 6 open per empire:

| Contract | Pays |
|---|---|
| Bounty (a pirate fleet in sensor cover) | 300 + its power |
| Escort (a spoke with piracy > 0.3) | 200 + 2 per day of the course + one raider's power (about 165) |
| Delivery (a market short within 180 days; 60 days of its demand) | the bonus above |

Each stays open 180 days. Taking one needs reputation ≥ 0 with the issuer. Completion is detected from events the sim already emits; deadlines sit on the timer heap. A contract taken and left to expire costs −5 reputation. The Contracts card shows the ones taken first, then quests, war work, escorts, bounties, and the deliveries by their pay (`view::explore::board`). Survey contracts were cut (`07 D133`).
- **The escort** (`sim::convoy`, 43, 2026-12-23): the issuer's freighter waits in port, sails with the captain, is attacked once between 25% and 75% of the way by raiders of at most 60% of the captain's power, and the pay comes when it docks. It needs an armed fleet. An empire posts one only for a course of one tank (36 days). The fleet fills its tank before it leaves, for what its money buys, at a price the key names; while it escorts, it stays in a fight to half its hull on any stance, and the stance's hover says so. Lost, or not docked 180 days after it was taken, it fails.
- **War work** (`sim::warwork`, 44, 2026-12-23): an empire at war also offers a Blockade (600), a Raid (up to 750, by the tonne, and the goods) and a Defend (450, and 450 more after a fight there) to an armed captain with a reputation of 0 or more. Its enemies fight the captain on sight and close their ports until the contract ends. The captain works for one side at a time and has one war contract at a time. After a win, or a Raid that paid, its employer pauses for 360 days. A Raid can be ended early from outside the system. An enemy that sees a hold or a raid sends its idle fleets within 30 days once they have 80% of the strength there, and peace pays the share done. Rules: `01 §19`.
- **Easier contracts** (`sim::easier`, 2026-12-23): a new captain with armed ships has one easier escort and one easier bounty at a time, beside the six, until 25 renown above what the life path gave. With no weak pirates in sight, a lone raider is placed for the bounty. It can't jump away once the captain has beaten it. An ordinary bounty's pirates can't either, if the captain's fleet is at least as strong as they are when they flee. Numbers and limits: `01 §19`.
- **Reputation** per empire runs −100..100, drifting 1 per 30 days toward 0: +5 per contract (+20 for war work), +1 a month in a post, −5 for war work against it and −20 for a Raid's first goods, −8 for a demand and −4 for a threat to a fleet in real space, −15 for smuggling caught, −20 for a betrayal, −30 for an operation exposed. At ≤ −30 the persona is an **outlaw** there (patrols engage, no docking); at ≥ 30 **trusted** (shipyard access, gear, commissions, −5% prices); at ≥ 60 **favoured** (holdings in their space).
- **Fuel, repairs and readiness at foreign ports** (the owner, 2026-12-21; `01 §19`): a port that trades with the persona sells its own fleet a full tank at the port's fuel price and spread, and repairs by the day for the alloys they take plus 50% labour. It also keeps the fleet's guns ready by the day, for 0.4 of the armed ships' monthly upkeep a point; without that an idle free captain's guns are useless within a year. `Query::Port` gives the three bills with their terms. AI empires don't use it.
- **Holdings** are persona-owned starbase rows; built: 90 days to build, a 500-unit Warehouse, a Trade Post without tariff, raids on undefended holdings. Leasing, the other modules and the tier-3 upgrade are not built (`07 D133`).

### The personal fleet (M12a, `01 §19.1`, `07 D44`)

- **The persona always has a personal fleet,** in every framework; in Empire mode it is the ruler's own fleet, formed by the two starting corvettes. Its size is capped at `4 + renown / 50` ships.
- **Per-ship fitting**, for its ships only: weapon groups, hull mods, one officer per ship (assigned by its captain in every framework; an employee may post only its own officers to its own ships), d-mods (lasting damage on salvaged or badly repaired hulls), and s-mods (hull mods built in by a story point at no slot cost). Navies use designs, so per-ship state stays bounded.
- **Templates:** a fitted ship can be saved as a template, which becomes an empire design without its officer, d-mods and s-mods.
- **Attention:** `5 + Governance rank + institution trees opened (at most 3)` colonies (`07 D282`). Each ungoverned colony beyond attention costs −2 stability on every ungoverned colony and +2 administrative capacity used. A colony under a governor does not count. The player is never forced to delegate.
- **Physical presence:** at a colony without a governor, changing its designation, starting a megastructure or terraforming, founding its starbase or upgrading it past size 4, and resolving its situations need the personal fleet in the system. A governed colony's governor does these remotely.
- **Colonisation needs a world:** a persona's empire with no colony cannot order colony ships or found starbases. The first world comes from the Settler kit, from conquest, or with a fief or a throne.

### The character (M12a, `01 §19.2`, `07 D47`)

Skills reach three **scopes**: personal (the persona and its flagship), squad (the personal fleet) and empire (whatever the persona runs or holds a post in). Every effect is a modifier row with its tooltip.

**Progression is a hybrid.** Each skill grows by use, with ranks 1, 2 and 3 at 100, 400 and 1,200 XP of its own activity. The persona also gains levels 1–20 from all XP together, level n at `150 × n²` total. Each level gives one skill point (buys the next rank of any skill) and one story point. Rank 3 is **elite** and also costs a story point.

| Aptitude | Skill | Grows by | Rank effects (1 / 2 / 3; elite adds the last clause) |
|---|---|---|---|
| Command | Tactics | a battle the personal fleet fights, 20 XP | squad damage +0.5 / 1 / 2.5%; elite: a weapon status the fleet lands has a 30% chance of one more stack |
| Command | Logistics | a day the personal fleet sails in hyperspace, 0.25 XP | hyperspace fuel burn −10 / 20 / 30% |
| Command | Coordination | a battle with ≥ 3 ships, 20 XP | empire fleet capacity +2 / 4 / 6 |
| Command | Inspiration | a victory, 25 XP | empire army strength +5 / 10 / 15%; elite: companions' loyalty never falls below 30 |
| Piloting | Gunnery | a victory, 25 XP | squad damage +0.5 / 1 / 1.5%; elite: +0.03 on the damage multiplier against the layer a weapon type is strong on (`docs/24 §5.5`) |
| Piloting | Helm | a day the personal fleet fights, 1 XP, at most 20 a battle | squad evasion +0.5 / 1 / 3%, speed +1 / 2 / 6% |
| Piloting | Damage Control | a refit of a personal ship, 30 XP | the personal fleet's repair +25 / 50 / 75% |
| Piloting | Boarding | a stash or lost cargo the personal fleet claims, 20 XP; 40 where it finds a ship | capture +5 / 10 / 15%, which nothing reads yet; the game says so beside the number |
| Administration | Governance | 3 XP a month for each ungoverned colony; 30 for any assignment met | attention +1 / 2 / 3 (§19.1); at a governor post's colony, stability +2 / 4 / 6 |
| Administration | Industry | a construction completed, 15 XP; ships, armies, refits and implementations left out | empire build speed +5 / 10 / 15% |
| Administration | Bureaucracy | an edict issued, 30 XP | administrative capacity +10 / 20 / 30; civil upkeep per pop −5 / 10 / 15% |
| Administration | Planning | a colony, habitat or starbase founded, 100 XP; one founding counts once | pop growth +5 / 10 / 15%; the pops a colony ship takes −5 / 10 / 15% |
| Trade & Intrigue | Haggling | the value the persona trades (1 XP per 20 plain credits, at most 15 a trade) | the buy and sell spread −1 / 2 / 3 points; tariffs paid −10 / 20 / 30%; elite: buy caps raised from 0.2 to 0.3 × stock |
| Trade & Intrigue | Rhetoric | a contract completed, 50 XP | AI opinion of the persona +2 / 4 / 5; personal relation gains +10 / 20 / 30% |
| Trade & Intrigue | Smuggling | trades with the transponder off where outlaw or banned, as Haggling | sensor profile −1 / 2 / 3 cells; the chance of being caught falls with rank |
| Trade & Intrigue | Espionage | operations, 50 XP, half if exposed | ranks open the operations and show plots earlier (`07 D219`); intel radius +2 / 4 / 6 cells, which nothing reads yet |
| Exploration | Navigation | a day the personal fleet sails past charted space: 1 XP in the fringe, 2 in the deep, 3 in the abyss | hyperspace incidents −10 / 20 / 30%, for the fleet the persona is aboard; deep attrition −20 / 40 / 60%, which nothing reads yet |
| Exploration | Survey | a body the personal fleet surveys, 3 XP; a deep survey, 20 | the personal fleet's sensor radius +1 / 2 / 3 cells |
| Exploration | Salvage | a cache resolved, 40 XP; a stash or lost cargo claimed, 20 | loot +25 / 50 / 75%: alloys brought out of wreckage by the fleet it sails with |
| Exploration | Research | a cache resolved, 40 XP | empire research +3 / 6 / 9% in each field |

Ranks also come from points, from the life path's practice and from a people's traits. Track C scopes the skills that nothing reads (the owner, 2026-12-21).

**What the persona does and what its empire does.** The fleet's skills count what the personal fleet does with the persona aboard. Industry, Bureaucracy and Planning count what the empire does while the persona rules it, or its free company does. In an employer's empire they grow by nothing, except Industry by the constructions in a colony whose governor the persona is. XP is counted when the thing happens (a voyage's days at its next event or its end), so real time and turns give the same. The amounts follow a rule fixed before they were counted in real games (`07 D347`).

The effects and the XP above are what content and code hold; `01 §19.2` lists the effects that were designed and are not built. Damage, evasion and speed are M12c's retuned values (see the force-multiplier subsection below).

**Story points** come one per level and one per 5 caches resolved. Built uses: make a skill elite; recruit a companion, or deal with a notable, above the persona's renown; build in an s-mod; +20 stability on one colony for a year; halve a construction's remaining time. Designed and not built: surviving a death roll, recovering a lost ship, evading an encounter, an event option's best outcome, an AI deal at score ≥ −20.

**Gear**, twelve items in three slots (`persona.json` `gear`): Implant (neural link +1 officer slot; combat cortex squad damage +1%; reflex booster squad evasion +1%; longevity graft +15 years), Kit (survey rig +1 detection radius; trader's ledger spread −1 point; boarding kit capture +5%; salvage tools loot +25%), Regalia (signet renown gain +25%; commission seal contract pay +20%; crown of office stability +3 where the persona rules; merchant charter tariff −10%). They cost 400 to 1,500 plain credits where the persona is trusted. Nothing reads capture yet, so the boarding kit does nothing.

### The persona as force multiplier (M12c, `07 D295`)

Track M's probe found that the persona's combat skills had acted on empire-wide `ship.*` keys that no code read. The owner set the persona's edge on 2026-11-28 (`07 D295`):

| Call | What the owner set |
|---|---|
| Win rate | at equal tech and hull budget, the persona's fleet wins about 55% of battles at mid level (level 10) and 70% late (level 20), in the resolver and the tactical engine alike |
| Scope | combat skills, gear and implants act on the persona's own fleet only (squad scope, read only for the personal fleet with the persona aboard) |
| Talents | four picks, one at each of levels 5, 10, 15 and 20, from twelve talents (three offered a level) |
| Late edge | at late level a light economy and diplomacy edge of +8% output and +15 AI opinion |

M12c phase 2 built it (track M, merged 2026-11-28, save v51). Gunnery, Helm, the combat cortex and the reflex booster act through `persona.damage`, `persona.evasion` and `persona.speed`, read in both combat engines (`00-status`). The probe (`tools persona`) measured mid 55.5% (resolver) and 56.5% (tactical), late 67.5% and 73.8%, late output +8.7% and late opinion +15.8 (`00-status`). After CW5c the personal fleet wins 59.0% (tactical) and 60.3% (resolver) at mid level and 72.3% and 74.3% late (its judge, merged 2026-12-08). Measured again on 2026-12-23 at 4,000 seeds a duel: 58.3% and 61.0% at mid level, 72.3% and 74.0% late, where a fleet without the persona wins 52.8% and 53.0%. Between 2026-12-07 and then the probe's resolver column was wrong: it never engaged the personal fleet, which RS3a had made a condition for fighting there.

**Talents** (`01 §19.2`, `persona.json` `talents`; the war column replaced by CW5c, `docs/24 §5.5`), modifier rows on the persona's empire, shown in the captain screen with their stacks:

| Level | War | Economy | Diplomacy |
|---|---|---|---|
| 5 | Breaker's Eye: weapon statuses' chance +4% | Steward: job output +2% | Envoy: AI opinion +2 |
| 10 | Point Discipline: squad point defence +5% | Quartermaster: build speed +5% | Patron: relation gains +10% |
| 15 | Torpedo Run: explosive hits on overloaded targets +5%, squad speed +3% | Magnate: job output +3% | Statesman: AI opinion +3 |
| 20 | Gun Captain of the Line: the flagship's largest weapon +5% damage | Sovereign: job output +3% | Peacemaker: AI opinion +3 |

A successor loses the picks and picks again as its levels allow (`01 §19.2`).

**The seven `ship.*` keys galaxy-wide** (track M, 2026-11-28, the spec session's call): `ship.*.damage`, `ship.accuracy`, `ship.evasion`, `ship.speed`, `ship.shields`, `ship.armour` and `ship.hull` are read by both engines for every empire, from 46 techs (52 rows), Martial Code, the Soldiers row and six +5% traits. With both empires' factors at 1 the persona duels are exactly phase 2's; at empire 0's opening factors they read mid 53.5% and 56.3%, late 66% and 70.3% (`07 D295`). The combat rework's weapon skills and talents were tuned toward these targets (`07 D298`, CW5c).

### The character creator (CC1 to CC4)

The persona has a live 3D body, made in New Game and changed later from Captain, Self. Eight tabs: Past, Body, Face, Skin, Hair, Attire, Cybernetics, Identity. A look is 128 bytes; byte 123 is the brows' own colour (0 as the hair, and always 0 until the creator offers the choice; people the game makes up use it), byte 124 is deep old age and thin hair at the front (0 likewise; from sixty on, for the same people), and 125 to 127 are kept for a made people's recipe, the shares of the peoples it is mixed from (0 none; nothing writes them yet). There are presets, a share code, and Randomise with a lock for each group. The Face tab starts from one of 20 faces, shown as portraits, with twelve sliders in Simple or 53 by part of the face in Detailed, and an Undo for face changes. Attire holds 22 garments; Cybernetics holds 8 parts in 3 slots; worn gear shows on the body. The figure stands in a portrait's light, its exposure set for the look's own skin tone; Low and the browser leave out the shadow, and wear a lighter cut of the hair and smaller skin maps (512 px for 2048). Since 2026-12-23 every character has a finer head, corrected skin and hair made of locks, and since 2026-12-24 a face mixed from scanned shapes with bone and age under it, saved ones included (the owner's one-time exception; docs/23 §7), and an eye colour of seven. The faces the game makes up follow the given name nine times in ten where the name reads as a woman's or a man's, and are free where it reads as neither (the owner, 2026-12-24); the name decides nothing else. The look is 128 bytes in the save and has no effect on the rules ([Presentation and UI](Design-Presentation-and-ui)).

### The life path (`docs/34`, the owner's calls of 2026-12-21)

A persona's past is picked in four steps: birth, upbringing, career and turning point, 26 choices in all. The simulation is OR1 (save 92) and the screens OR3: New Game's *Persona* mode, the creator's Past tab, and the Your Story card on the first day of play, which the pause menu opens again.

- **What each step decides:** birth, where home is; upbringing, who the persona knows; career, the kit; the turning point, what is unsettled when play begins.
- **What a choice gives:** a skill, practice, gear, credits, renown, a companion, a contact, a rival, reputation or a debt. Every path is worth 12 points on one price list, which datacheck enforces.
- **Home:** at the end of the pre-run every port is scored from the picks. The home is drawn among those the birth describes, a better score more likely, and two others are offered for 30 days (`Captain::Home`). The Port means an empire's largest port outside its capital's system; Ship-Born fits any port (docs/34 §2.3).
- **Ties:** a contact's relation settles at 30 and a rival's at −30, where any other fades to 0. A debt is paid monthly, or at once (`Captain::Repay`); after three missed payments the creditor becomes the rival.
- **Age:** the persona is 30 when play begins, whatever the pre-run took.
- **Persona traits** (`docs/34 §10`, approved by the owner 2026-12-22): sixteen, up to three a persona, at most 2 points together (a bad one adds a point to spend), for life. They are picked on the creator's Past tab, or drawn by Random Path. They take the place of the four birthrights.

### The persona's people and birthrights (SP1d, `07 D285 §6`)

The persona belongs to its empire's people, to any other people in the galaxy, or to one made for it alone (see [Civilisations and species](Design-Civilisations-and-species)). Its lifespan and its traits' skill XP come from that people. The four placeholder birthrights left new games with OR3 (`docs/34 §8`) and stay in the games that began with them: Highborn (AI opinion +2), Spacer-Born (squad speed +3%), Hardy Constitution (+5 years) and Renowned Line (renown gain +5%).

### Persona origins (M15d, `07 D301` call 4; retired from new games by the life path)

The life path took their place in new games with OR3; the content stays for the saves that use them.

The owner called for about 12 persona origins on 2026-11-29, each a start template, a story event chain and a modifier (`07 D301` call 4). M15d built them (track M, merged 2026-12-01, save v57). In code they are "backgrounds"; the UI calls them "Origin".

- **All 12 are placeholders** (`placeholder: true` in `persona.json` `backgrounds`): their names, effects and stories are the owner's to rename and write. Each row sets credits, gear, skills raised to a rank (1–3), modifier rows and its story's first event (`07 D301`).
- **The twelve:** Concord Archivist (society research +5%, Research 1), Exiled Heir (influence +0.5, the Signet, Rhetoric 1), War Veteran (persona damage +5%, Tactics 1), Smuggler's Child (persona tariff −5%, Smuggling 1), Frontier Born (pop growth +5%, Planning 1), Guild Factor (trade value +5%, the Trader's Ledger, Haggling 1), Ship-Born (hyperspace burn −5%, Navigation 1), Precursor Heir (anomaly chance +10%, Salvage 1), Academy Graduate (skill gain +5%, Coordination 1), Cult Survivor (stability +1, Inspiration 1), Corporate Scion (1,500 credits, build speed +3%, Industry 1), Lost Colonist (survey speed +10%, the Survey Rig, Survey 1).
- **Stories:** two placeholder events each (`origin_<id>`, `origin_<id>_2` in `events/people.json`). The first offers unity or credits and fires the second, a small reward, a year later.
- **Start:** the first event fires 30 days after the player takes the persona: day 30 in the Empire framework, 30 days after the pre-run for a kit. The modifier rows carry the source `PERSONA` and show in every breakdown.
- **The picker** (`Query::Origins`, an Origin row on New Game from 2026-12-01) left with OR3; the Standard/Sol row keeps the name Start.

**Renown** grows with victories (+power / 100), contracts (+5) and discoveries (+10 a cache). It gates the personal fleet's size, which companions will join, and the offers below.

### Paths to power (M12b, FC3, M16)

| Path | Rule |
|---|---|
| Own colony | the Settler kit or conquest; a holding grown into one is not built (`07 D133`) |
| Commission | at reputation ≥ 30, paid `50 + 0.5 × renown` credits a month from the employer's ledger; the employer's enemies become the persona's; ends below 30, when the employer holds no colony, or by command (`07 D138`) |
| Vassal fief | at renown ≥ 300 and reputation ≥ 50, the empire grants its least-populated starbase system (never the capital); its colonies become the persona's under the liege's guarantee; 10% of the persona's 30-day income a month; independence by revolt (a war), buy-out (1,000 influence) or the liege holding no colony (`07 D138`) |
| Posts | in an empire that accepts foreigners (`empire.foreigners` ≥ 1: democratic +1, the Open Harbour civic +1, open immigration +1, closed −1): governor (+2 stability per Governance rank), admiral (+2 fleet capacity per Coordination rank), minister (+3% research per Research rank), councillor (oligarchies); each with a reputation and renown threshold and a salary; +1 reputation a month while held (`07 D139`). Minister and admiral posts need the coalition's consent (support-weighted coalition approval ≥ 40, `07 D217`) |
| Elections | every 5 years; score `renown + 5 × reputation + credits / 100`, won at 800. Inside a party, the score becomes a personal vote `min(score / 800, 1) × 0.5` added to the party's campaign term (`07 D217`) |
| The throne | the empire's colonies pass to the persona's empire, its fleets are rebuilt on copies of their designs, its leaders join (the ruler leaves), its treasury moves across, its wars end in white peace (`07 D139`) |

FC2 built the AI's levy on the persona's fief as `Command::Levy`, taking 10% of the persona's credits once per war of the liege, in place of the first design's "joining a campaign with the personal fleet" (DESIGN, FC2 calls).

### The Employee framework (M16, `07 D218`)

- **Ranks by favour:** 0 / 100 / 300 / 700 / 1,500 / 3,000 favour gives Ensign, Lieutenant, Captain, Commodore, Admiral, High Command. For the Commander and Scientist they cap the fleet at 2 / 4 / 8 / 16 / 32 / all ships. For the Leader they set the post: Governor, then governor of 2 / 4 / 8 colonies (standing in for a sector governor, since no sector system exists), Minister, Ruler. The Scientist holds the Minister post at Admiral.
- **Favour:** an assignment +20 to +60 on completion, −30 on failure, −10 per 30 days ignored; × 1.5 when it serves a governing coalition's mandate and × 0.5 against one; promotion speed × (1 + patron relation / 200) within ±50%. No other decay (call 3). `Query::Favour` gives the breakdown. The same ranks apply to a commission in a foreign empire.
- **The flagship** (`07 D329`, `01 §19`): a superior assigns a Commander's or Scientist's ship, and from Captain they may ask for another. Everyone else with a fleet picks their own. The line and its key stand on the fleet's card on Fleets (`23 §8`).
- **A new rank brings one ship,** once in a life, paid for in goods by the empire, a tenth of the price a month at most, and there after four years with the rest as the empire's debt: a destroyer (Lieutenant, Captain), a cruiser (Commodore), a capital ship (Admiral, High Command). It joins on the monthly planning day at one of the empire's starbases. A Scientist gets it as an escort.
- **A lost fleet** starts again once in a life, with one ship at the capital on the next planning day. The empire pays for it afterwards. A debt held up for two years by one good is paid in others.
- **Assignments** come from empire 0's plan, at most one at a time: Commander patrol, escort, blockade, defend (each names a system); Leader build X or raise stability; Scientist survey, research, excavate. The Service card names each one's system, building, technology or site (TU2).
- Empire 0 plans on the first day of the month with no AI planner. The persona has its own purse under `AI_RUN`, paid a salary from the day play begins: the post's (a Commander an Admiral's 40 a month, a Leader a Governor's 30), or 20 for a Scientist.
- **The removal setting** (off by default; `docs/19` call 4): a coup or deposition against the persona succeeds as against an AI ruler. The persona is demoted with chance `(r + 100) / 200`, clamped to [0, 1], where `r` is its mean relation with empire 0's posted notables before the coup; demoted means Commodore (Commander) or Minister (Leader); otherwise it is exiled as a Mercenary inside empire 0's row. The setting never applies to an empire the persona founded; the Empire kit's starting empire does not count as founded (`07 D217` call 3).

### People (M12b, FC2)

- **Companions:** sixteen authored (five officers, four governors, four admirals, three scientists; six romanceable), each with a level, traits, a personality, a renown gate, a price, and likes and dislikes among event tags. Loyalty starts at 60 and moves by the tags of the persona's acts (contract, failed, victory, outlaw, trade, war, service, rule, cache). At 0 a companion leaves, an officer taking their ship. Recruited at the gate's renown or below it for a story point (`07 D140`).
- **Officers:** a leader class assigned to ships of the personal fleet; 2 slots plus `persona.officers`; each officer's skill adds 2% to the personal fleet's damage. A companion admiral in a colony's system adds 5% per skill point to the brigades' blows there (`07 D140`).
- **Relations** with foreign leaders met, at most 200 rows, drifting 1 a month toward 0; +5 per completed contract (the issuer's ruler), +1 per 20 credits of a gift (at most 25 a gift), multiplied by Rhetoric. The ruler's relation × 0.25 is an opinion term of its empire toward the persona's (`07 D142`). **Contacts** are notables at relation ≥ 30; their empire's contracts pay +20% and are listed first (`07 D216`).
- **Trainable hires:** a leader hired by the persona's empire picks one of its class's two traits at hire; the **academy** at a persona starbase of size ≥ 3 adds a chosen trait in 90 days for 100 credits × level (`07 D143`). A trait learned in post works there from that day.
- **Marriage:** to a romanceable companion at loyalty ≥ 70, or (FC2) to an unmarried notable at relation ≥ 50 with a dowry paid into the notable's purse. A wedding gives +10 relation with every living member of the spouse's family, once. A child comes every 5–10 years while the spouse lives and comes of age at 16 as a leader with one inherited trait and a class chosen by the player (`07 D141`, `D216`).
- **Legacy:** the persona is mortal by default (an immortal new-game setting exists), starting at 30 with a lifespan rolled in 110–130 years, moved by its people's difference from 120. Life Extension (society tier 2) adds 30 years, and five later techs 75 more (GM-L, merged 2026-12-14). On death, Cloning (society tier 3) continues as a clone aged 25 with 75% of each skill's XP, once per 50 years; otherwise the designated heir (a child, companion or leader) continues with the fleet, holdings and fiefs, half the renown and a third of each skill's XP; elite ranks bought with story points are lost (`07 D144`).

### Leaders (M11, `01 §9.7`, `07 D85`, `D86`)

Classes: Ruler, Governor, Scientist, Admiral, Expedition Leader, Officer (M12b) and Magnate (FC2). There is no General. A pool of 3 candidates per class per empire, levels 1–3, aged 25–45, lifespans 110–130, refreshed yearly. Hire 50 × level credits; upkeep 2 × the hiring level a month (levels gained by use cost nothing), +10% each beyond the cap of 6 (the ruler counts; magnates, who draw no wage, do not). XP 1 a day while assigned; level L → L+1 at 360 × L. Old age from 100 with a yearly 2% chance of an early death. A leader's people, techs and genes move both ages. **A ruler can be cloned** (GM-L, `leader.cloning` from Immortality Protocols): the clone is 25 with 75% of the XP, once per 50 years an empire; an assassinated ruler is not. Traits are modifier rows that follow the leader's post (for example Governor Educator `pop.skill_gain` +25%, Administrator +3 stability). When a colony goes to another empire or is lost, its governor's post and effects end that day, and a lost station's commander steps down; both are free for a new post. A death fires an event whose `successor` option hires the best candidate into the post. AI empires never hire leaders; generated unpaid notables fill their heir and council seats up to 8 (cap 12) (DESIGN, FC2 calls).

**Where a post shows** (track U, 2026-12-24). A fleet, a colony and a starbase each show who holds their post on one plate: the face, the name, the class and the level. Pointing at it lists what that leader changes there, each with its terms: the traits (a governor's times what strengthens governors, as Planetary Governors do), a scientist's speed on projects, a commander's share of the sections. For a ruler's own empire a governor also means that orders there need no visit and the colony takes no attention. An empty post says what it goes without. A click opens the list of hired leaders who can take it, with where each serves now; a refused one is grey and says why. The orders are `LeaderAssign` and `StationCommander`, so they apply on the next tick in RTS and at the start of the next turn in TB. Builders and colony ships show no empty plate. In an empire the AI runs the list stays shut.

**Where else faces stand** (track U, 2026-12-24). A captain's story event that names a person of the path (rival, mentor, contact, creditor) shows them at the right of its picture, while they are still what the path made of them (`view::explore::persona::tied`). The Leaders page has the empire's ruler at its side, no larger than a portrait is drawn (256 pixels), with their level and traits under it and, on the hover, what each changes. **A player who rules is that ruler** (`view::person::seat`): the Ruler leader in the seat shows the character's own name and face everywhere, has no key aimed at oneself, and has a card only where the window has no room for the portrait; the simulation refuses those orders too (known fault 77). While they rule, the candidates leave out other Rulers, who would have no post to take. Notables, and on Captain the leaders met and the hostages held, are rows with a face, a name, what is known of them and their keys. A people with no heads of its own yet keeps the bust in rows and on Leaders, and the plain picture in stories; so do companions until their own looks are in.

### Macro layer: parties, blocs and classes (FC1, `01 §9.4`, `07 D214`)

FC1 replaced M15's faction sketch. Numbers live in `government.json` `politics`.

- **Blocs.** Each cohort drifts monthly (0.1 of the way) toward the material bloc of the jobs its stratum works on its colony: **Mining, Logistics, Researchers, Bureaucracy, Soldiers**. Its unemployed share drifts back to **unaffiliated**; jobs with no bloc keep pops unaffiliated.
- **Wealth class** (the owner's addition, `07 D241`): a colony's private wealth is held 5 / 25 / 70% by workers, specialists and rulers, at a 5% return a month against wages of 2 / 4 / 6 a pop. The owner share is `return / (return + wage)`; the rest is wage-earner.
- **Parties.** A party is an ethic pole plus a base, a bloc or a class (8 poles × 7 bases). Unaffiliated pops count through their class. A cohort's weight is `count × voteWeight`. Up to six cells with ≥ 10% of the empire's weight become parties; a party dissolves after 12 months under 5%.
- **Who counts** (by authority):

| Authority | voteWeight | Elections | Agitation rate | Suppression price × |
|---|---|---|---|---|
| Democratic | 1 per pop | every 5 years | 0.5 | 2.0 |
| Oligarchic | strata 0.25 / 1 / 4 × (1 + wealth per pop / 100) | every 10 years | 0.75 | 1.0 |
| Autocratic | strata 0 / 0.25 / 1, plus members' clout (FC2) | none | 1.0 | 0.75 |

- **Demands.** Each party has its base's demands (2 to 5) and its pole's (2 or 3), less any on the same policy: predicates over policies, edicts and empire stats. Its base's first demand weighs 2. Demands on automation and robots count only once the empire holds machines. Class demands touch rents and returns: owners want taxation ≤ Standard, no Levy for 10 years, free trade; wage-earners want living standard ≥ Standard, unemployment < 5%, the Levy used or taxation ≥ High.
- **Approval** moves a quarter of the way each month toward `20 + 60 × demands met`, +10 in the coalition, −15 suppressed, +5 promoted, plus the leader terms below.
- **Effects.** Members' happiness ± (approval − 50) / 5. Influence `3 × support × max(0, approval − 50) / 50` per 30 days.
- **Elections:** vote share `support × (0.8 + approval / 250) × (1 + campaign) × leader charisma`; the largest parties form a coalition of half the vote. Each coalition party's core demand is a **mandate**: +5 approval and +25 influence if met at term end, −10 if missed. The persona stays head of state; the coalition's largest party's leader becomes **chancellor** (+2 clout).
- **Levers:** suppress or promote (20 or 10 influence a year per percent of support, × the authority multiplier); embrace (one ethic point toward the party's pole for 100 influence, with a reform-style cooldown); concede a demand by changing the policy. The AI concedes one demand a plan to its most-supported agitating party, and suppresses only when it cannot concede.
- **Agitation.** Under 30 approval for 24 months, a party agitates: a `faction_agitation_<base>` situation with stage effects at 25 and 50 (for example Mining: miner output −25% at 50), progressing `(30 − approval) / 3 × rate` a month. FC4 adds a stage at 75 that starts the party leader's plot.

### Micro layer: notables (FC2, `07 D216`)

- **The roster:** 8–12 unique people per empire, recomputed on its politics day: the ruler, the heir, up to 5 council seats (the highest-clout hired leaders), the two largest fleets' admirals, governors of the three largest colonies, 1–3 magnates, and each party's leader.
- **Magnates** are a leader class with no post and no wage: mining baron (Mining), merchant prince (Logistics), shipyard dynasty (Soldiers). Their wealth is read as a share of their home colony's private wealth.
- **Columns:** two of 16 personality traits (Ambitious, Loyal, Greedy, Honourable, Zealous, Cautious, Vengeful, Pragmatic, Charismatic, Corrupt, Reformer, Traditionalist, Brave, Paranoid, Generous, Schemer), a pole and a bloc, an ambition with a target and a deadline, wealth, clout, loyalty, up to 4 bonds (friend, rival, spouse, patron, client), and a family (the house, for everyone: leaders of one people who share a family name; an authored character has none).
- **Clout** = posts (ruler 5, heir 2, council 2, admiral and governor 1) + wealth / 1,000 + the admiral's fleet-power share × 10.
- **Ambitions**, stepped every 90 ± 30 days on a seeded timer: win a post, get rich, pass a demand, ruin a rival (FC2), plus become ruler, avenge a death, gain a fief (FC4). One step per fire: a met ambition gives +10 relation to whoever helped; a blocked one adds a rival bond (or, for a Schemer, Vengeful or Ambitious notable under 40 loyalty, a plot); otherwise lobby, seek a post, offer the persona a quest, or save.
- **The persona's actions** (`Captain::` commands): converse (same system, or a post in their empire; reveals traits, and ambition at Rhetoric 1), gift, personal quest (relation ≥ 0; success gives relation, a favour owed and party approval), call in a favour (−3..+3 per relation), patronage (relation ≥ 30; a client bond), recruit (their loyalty < 40, relation ≥ 30, renown ≥ clout × 10), marriage, betray (−50 relation with them and their family, −20 reputation with their empire). A notable whose clout × 10 exceeds the persona's renown will not deal personally without a post, a contact or a story point.

### The bridge: leaders, campaigns and conflict (FC3, `07 D217`, `D271`)

- **Party leaders** change only at the yearly **party congress** or on the leader's death or departure. Leader terms on approval: trait modifiers (Charismatic +5, Corrupt −5), the leader's opinion of the ruler `(loyalty − 50) / 5` (±10), Charismatic × 1.1 vote share, Zealous core demand weight 3, Pragmatic 3 of 4 demands counts as all. A leaderless party takes −10 approval for a year.
- **Campaigns:** `campaign = 0.1 × ln(1 + spend / 500)`, where spend is the term's patronage paid to the party's leader and members plus 5% of each member magnate's wealth on election day.
- **The persona and parties:** join (with a post, fief or commission there, or in its own empire; other parties' leaders lose 10 relation); lead at congress when its clout (renown / 10 + posts + fiefs + credits / 1,000) exceeds the leader's, then naming the mandate and taking the party's unmet demands as quests; found (renown ≥ 300, in an empire that accepts foreigners or its own; starts at ≥ 5% support; dissolves after 24 months under 5%).
- **Endings at 100**, after FC1's step and `07 D271`'s ladder (a 20-year grace in which an ending takes only FC1's step; the FC3 step needs a second ending within 10 years of the first):

| Authority | First step (FC1) | Escalation (FC3) |
|---|---|---|
| Democratic | snap election | if still under 30 approval, colonies where the party holds the majority and stability is under 30 secede |
| Oligarchic | party forced into the coalition, −10 stability for a year | the council deposes the ruler when ≥ 3 councillors are members or rivals of the ruler; otherwise secession |
| Autocratic | Planetary Unrest on the party's majority colonies | a coup that succeeds when aligned admirals command ≥ 50% of fleet power; otherwise civil war |

- **Secession and civil war:** a rebel empire takes one of 8 reserved rebel rows (beyond the cap, a 10-year autonomy modifier: +10 stability, market accessibility −0.2). Colonies transfer one a day; fleets of party admirals under 30 loyalty are rebuilt for the rebels. The war's goals are **reunify** and **independence**. A war of independence with no change for 3 years ends in the rebels' white peace. A rising never takes the parent's capital. Against the persona, a coup or deposition becomes a civil war unless the removal setting applies; the persona's personal fleet is always loyal.
- **Succession wars** (AI autocracies): the heir takes the throne, and a claimant (family, or a rival of the heir) with clout ≥ the heir's may press a claim as a civil war.
- **War-hawk weight:** `hawk = Σ coalition vote share × pole sign × 0.25`, × 0.5 / 1 / 1.5 by authority (Militarist +1, Pacifist −1). The AI declares war at power ratio `war / (1 + hawk)`. Brakes: every non-Militarist party loses 1 approval per 10 war exhaustion; a mostly Pacifist democratic coalition offers white peace at exhaustion 50.

### Intrigue and lords (FC4, `07 D219`)

- **Plots** ride the plotter's ambition step: coup and impeachment against the ruler, assassination of a notable, secession for the plotter's party. Progress per step `10 + 2 × clout + Σ allies' clout`, × 1.5 Schemer, × 0.5 Cautious. Discovery 5% per step, +10% under a Paranoid ruler, +5% per 25 progress. At 100 a plot fires FC3's ending. The player sees plots from progress `75 − 25 × Espionage rank` in empires where it has a foothold.
- **Plots against the persona** (the owner's rule): progress × 0.5; at 100 a kill roll of `35% − 5% × Espionage rank`; a kill runs the clone or heir path; a failed kill exposes the plot.
- **Operations**, one live at a time per actor, for the persona and for AI empires (owner's call 1B):

| Kind | Espionage rank | Effect |
|---|---|---|
| Expose a plot | 1 | it fails; +1 favour with the target |
| Blackmail | 1 | a favour owed by force, −30 relation |
| Sabotage | 1 | −25% job output at a colony for 90 days; one at a time per colony, then 90 days' immunity |
| Rig | 2 | the party's next vote share × 1.1 |
| Steal tech | 2 | 50% of the tech's cost |
| Hostage | 2 | a notable held for ransom, a favour or release |
| Assassinate | 3 | the target dies; its kin may seek vengeance |

Success is the kind's base + 10% per rank − 10% against a Paranoid target; exposure `30% − 5% × rank`, rolled whether or not it succeeded. An exposed persona loses 30 reputation with the target's empire. AI empires run sabotage, steal tech, rig and assassinate (never the persona), with a rank from their era; the player's defences lower success by 5% per Espionage rank and 10% under a Paranoid ruler. Hostages can also be captured in battle (50%) when the personal fleet destroys a notable admiral's fleet. There are no duels.
- **The Feudal civic and lords:** autocratic or Feudal empires grant governor notables and magnates one fief each, up to one per 8 colonies (at most 3), never the capital. A lord keeps 0.9 of the fief's tax (owes 10%), holds a **house guard** of 2 corvettes that counts on its side in a coup, pays a levy of its wealth at war, and may defect with the fief to a stronger rival at loyalty under 20. Under autocracy or Feudal, a house's head is its highest-clout member, who inherits a dead notable's party, half the wealth, rival bonds and fief.
- **Ideology spread:** a party at ≥ 60% approval for 12 months pushes its pole by 1% a month (cap 3% per pole) into the cohorts of empires with a commercial pact with its own, shown in `Query::Politics`.

### How the two layers connect

| Persona act | Macro result |
|---|---|
| A notable's quest completed | +approval for their party (shown in the tooltip) |
| Patronage paid | a client bond, campaign spend in elections |
| Joining, leading or founding a party | the persona's personal vote and mandates |
| Marriage into a family | +10 relation with every living member |
| Exposing a plot | the plot fails; −15 approval for the plotters' party, +10 loyalty for the target's |
| Serving the coalition's mandates (Employee) | favour × 1.5 |
| Operations (rig, sabotage, assassinate) | election swings, output loss, deaths that start vengeance |

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Player character and modes | One persona in three frameworks; Independent in MVP, Employee in 1.0 | 2026-11-02 | `07 D31` |
| One game | Fleet and empire in one game; delegation by soft penalty and presence; first world from a holding or Settler kit; per-ship fitting with templates | 2026-11-12 | `07 D44` |
| The character | Skills by use plus points, story points at three scopes, gear, renown; every path to power; companions, relations, trainable hires; heir, life extension, cloning, marriage | 2026-11-13 | `07 D47` |
| Factions | Ethic pole + material bloc + leader alignment; five blocs; who counts by government; persona stays head of state with an optional removal setting; elections 5 / 10 years; 8–12 notables per species list plus the owner's authored ones; family tracking for all, formal houses under autocracy or Feudal; dark actions; NPC-driven wars; at most 8 rebel empires; marriage with notables | 2026-11-18 | `07 D241` |
| Ownership axis | A wealth class (owner or wage-earner) beside the blocs | 2026-11-18 | `07 D241` |
| Escalation ladder | A 20-year grace and a 10-year ladder before coups and civil wars; rebels' white peace after 3 stalled years | 2026-11-20 | `07 D271` |
| Employee modes | A Scientist kit; removal by a reputation-scaled chance of demotion or exile; no favour decay; abdication | 2026-11-21 | `07 D218` |
| Intrigue | AI empires run operations; plots can kill the persona at lower odds; no duels (replaces `docs/19 §4.5`'s duels); hostages by operation and capture; ideology spread now; lore hooks now | 2026-11-21 | `07 D219` |
| Lord's tax | A lord owes 10% of the fief's tax | 2026-11-21 | `07 D219` (spec call A) |
| Fanatic parties | Left to 1.x (no effect specified) | 2026-11-20 | `07 D217` call 7 |
| Persona mortality | Mortal by default, with an immortal setting (replaces `01 §19`'s "exempt from the yearly death roll by default") | 2026-11-13 | `07 D47`, `D144` |
| Persona as force multiplier | About 55% wins at mid level and 70% late at equal tech; combat skills, gear and implants on the persona's own fleet only; four talent picks at levels 5, 10, 15 and 20; +8% output and +15 opinion late | 2026-11-28 | `07 D295` |
| Persona's hero brigade | To be built with GR3 of the 3D ground work: strength from skills, gear and boons, present on its hex, a death roll saved by a story point; companions lead brigades as heroes | 2026-11-28 | `07 D294` G3D-7 |
| Persona origins | About 12, each a start template, a story event chain and a modifier (to be replaced by the life path) | 2026-11-29 | `07 D301` call 4 |
| The life path | Four steps in the character creator; the career sets the kit; the game picks the home and offers two others; birthrights give way to persona traits | 2026-12-21 | `docs/34 §8` |
| Persona gaps | The Settler starts with charts; ports that trade with the persona sell fuel and repairs, and readiness for a price; hired officers get an Assign key | 2026-12-21 | `docs/DESIGN.md`, 13:33 and 18:12 ET |
| Longer lives | Leaders and personas roll 110–130 years; old age from 100; rulers can be cloned | 2026-12-09, built 12-14 | `docs/DESIGN.md`, GM-L |
| Starting government | New players, Sol starts included, default to Democratic with Meritocracy and Parliamentary System (was Autocratic with Martial Code); Parliamentary System holds the player to democracy, so leaving it takes about 400 influence and 10 years; the empire creator starts under any authority | 2026-12-05 | `07 D36` (amended), the owner |

## Not yet built or still open

- **Fanatic parties** are left to 1.x.
- **The life path's words.** Its names and prose, its 32 story events among them (OR2, `docs/34 §7.7`), are drafts for her to rewrite, and the twelve backgrounds are placeholders (`07 D301`).
- **Keys that nothing reads:** `persona.capture`, `persona.intel` and `persona.attrition` (Boarding, part of Espionage and of Navigation, the Boarding Kit). These are known gaps. Track C plans them with the specialist ships (`docs/40 §3`; `docs/DESIGN.md`, 2026-12-21 18:12 and 18:32).
- **The genome of the persona** (`07 D286`, GM3).
- The "precursor tech's insight later" of the Concord Archivist and Precursor Heir is not described as built in `07 D301`.
- **The owner's 20–30 authored characters:** the hooks exist; no characters ship until she writes them.
- **Not built inside the shipped slices:** holdings leasing, other modules and the tier-3 holding upgrade (`07 D133`); the persona's own brigade with a death roll (`07 D145`; decided for GR3 by `07 D294` G3D-7, see [Ground exploration in 3D](Design-Ground-exploration)); lending a house guard by a favour; replacing a destroyed guard (`07 D219` calls 24–25); a defection test (`07 D219`).

## Discrepancies noted

- **M12c's late economy and opinion edge.** The phase 2 merge record gives late output +8.7% and opinion +15.8 (`00-status`, 2026-11-28); `07 D295`'s re-measure after the `ship.*` wiring gives +7.2% and +12.5 (medians of 8) and calls the difference seed noise, since the wiring does not touch the economy.

## Sources

- 01 §19 Player character and modes (with §19.1 and §19.2), 01 §9 Civilisational progression (§9.4, §9.7)
- 19 Factions and characters: §3 macro layer, §4 micro layer, §5 the bridge
- Research: Starsector and Mount & Blade
- 05 M12a, M12b and the 1.0 table
- 07 decisions: `D31`, `D44`, `D47`, `D85`, `D86`, `D130`–`D145`, `D214`, `D216`, `D217`, `D218`, `D219`, `D241`, `D271`, `D294`, `D295`, `D298`, `D301`
- 23 The UI/UX pass (§8, the Origin picker)
- 34 Origins: the life path and the empire origins
- 24 The combat rework (§5.5, the persona's weapon skills)
- `data/content/persona.json` (`kits`, `skills`, `gear`, `talents`, `backgrounds`, `birthrights`, `traits`, `path`, `legacy`), `government.json` (`politics`), `narrative.json` (leaders, notables)
- DESIGN.md (FC2–FC4 autonomous calls, change log)
- 00-status.md (merge records for M12b, FC1–FC4, M16)

## Related pages

- [Overview](Overview)
- [Progression](Design-Progression)
- [Civilisations and species](Design-Civilisations-and-species)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Events and crises](Design-Events-and-crises)
- [AI and victory](Design-Ai-and-victory)
- [Ships and fleets](Design-Ships-and-fleets)
- [Starbases](Design-Starbases)
- [Trade and logistics](Design-Trade-and-logistics)
- [Flight view](Design-Flight-view)
- [Ground combat](Design-Ground-combat)
- [Ground exploration in 3D](Design-Ground-exploration)
- [Pops and society](Design-Pops-and-society)
