# Events and crises

**Status:** built, as of 2026-12-21, apart from the lists under "Not yet built". The events engine, situations, archaeology, first contact and the precursor chain date from M3, M6 and M11; track EV's EV0 to EV4 (2026-12-05 to 2026-12-15) added keyed random draws, AI empires that answer events, digs with their own chapters, 32 discovery events and first contacts with choices. The game has 229 events and six situations beside Faction Agitation (FC1). M20's crises (`07 D287`) are built: the marauders with a second rising, the Recusants as an empire of their own (PR1b, 2026-12-05), and an endgame crisis in three variants. The Incursion was reworked in IN1c and IN1f (2026-12-17, shipped in 0.3.0 and 0.3.1).

Events are the narrative glue of the game: anomalies, digs, first contacts, leader deaths, era transitions and hyperspace incidents all run through one data-driven grammar of triggers, conditions, options and effects. Situations are progress bars a player steers with an approach and a price. Crises are galaxy-scale threats that arrive with the later eras and test every empire at once. The rule throughout is that only a real choice interrupts the player, and nothing tests which clock (real time or turns) is running.

## How it works

### The event grammar (built)

Events are data (`01 §12.1`; schema in `06-data-schemas.md`). Each has:

| Part | Content |
|---|---|
| Trigger | what can fire it; no clock-specific triggers exist |
| Scope | empire, planet (colony), fleet, leader, system, hex, persona |
| Conditions | an expression tree |
| Timing | mean time to happen (MTTH) in days, or a fixed probability |
| Text and options | 1–4 options, each with conditions, costs and effects; how the texts are written is `docs/37` (the 159 events of 2026-12-21 were rewritten to it, and the owner's 24 background stories were left to her) |

**Triggers built** (13, `crates/data/src/events.rs`): `on_survey`, `on_project_complete` (M3); `on_hex_survey` (M6); `on_colonize`, `on_tech`, `on_era`, `on_contact`, `on_leader_death`, `on_battle_end` (for each empire side) and `on_daily_mtth` (M7, M11); `on_hyperspace` (F1); `on_conquer` (GC2); `on_fired` for chained events (`07 D85`). No event in the content uses `on_colonize` or `on_battle_end`.

**Conditions built:** `all`, `any`, `not`, `flag`, `projectKind`, `stat`, `random`, `feature`, `star`, `dig`, `bodyClass`, `path` and `tie` (OR2: a choice of the persona's life path, and a person of it who is still there), and the `hex.*` stat keys. Stats read from existing state include `empire.colonies`, `empire.systems`, `empire.contacts`, `empire.pacts`, `empire.era`, `empire.ktype`, `empire.structures`, `empire.hubs` and `empire.clues`, the scope body's `body.rings`, `body.moons` and `body.capital`, the galaxy's age in `game.years`, and `has` for a tradition tree, perk or civic (`07 D278 §4`).

**Effects built:** `ledger`, `purse`, `persona` (OR2: XP, renown, standing, relations, the rivalry and the debt), `stock`, `modifier`, `flag`, `event` (start another), `reveal`, `hex`, `situation`, `leader` (xp, trait, loyalty, successor), `clue`, `opinion`, `tech` (progress or a grant), `fleet` (fuel, hull, readiness, survey, ambush), `partisans` and `secede` (GC2 and the Long Truce), `tribute` for the crisis tribute event, and `weighted` (one of several by weight). There is no effect that spawns a fleet, changes ethics or kills a leader. `datacheck` refuses an `opinion` effect outside −10 to +25 (EV4).

**Events that wait for the right place or time** (2026-12-23). The two ring events need a giant drawn with rings, and the retrograde moon a giant with a moon. Only one giant in ten has rings, so the shepherd moons carry weight 10: an empire that surveys 100 systems meets them in about one game in five. The records of the lost colony turn up on solid worlds. A founding day, the founders' kin and the ridge walkers come to colonies and never to a homeworld, and a trade fair waits until the empire has the hyperspace drive. A pilgrim convoy and the lost colony need 10 years of the galaxy's history, the hermit 30 and the old buoy 40. A captain's years before the start count, so these come sooner there.

**Words explained** (2026-12-23). An event whose text uses one of the game's own words (hex, precursor, haven, issuance) says what it means in small type under the text, in its window and in the Log. The planet page's line about its hexes and the Empire screen's Energy Issuance row give the same meanings on a hover.

**MTTH.** Rolled daily per scope with `p_day = 1 − 2^(−1 / mtthDays)`. As built, the roll is a seed hash of the event, the scope and the day, so no random stream moves and only a hit evaluates the conditions; MTTH events take empire and colony scopes only (`07 D85`). Since EV0 (2026-12-05) the roll costs O(events) a day.

**Popups and timeouts.** Only events with a real choice interrupt; everything else goes to the notification feed. While one waits, the map under its window can be dragged and zoomed but takes no clicks and no fleet orders; the panels work as usual (2026-12-25). An answer closes its window at once, the game paused or not, and the next event opens. The answer itself waits in the queue for the next day, and if it is taken back or refused the window comes up again, after any other event being read, refused with the reason. Hidden events (no popup) drive flavour outcomes; each is one line of the Log, and like every event that is over, it opens there to its place (a link to the map), its text and what it changed, a loss and a gain each in its colour (a gamble shows the branch it took). RTS and TB alike; the turn report keeps the line alone. A save keeps the Log's last 60 lines as they were worded that day. In TB, choices appear in the turn report. In both modes an option's effects apply on the tick after it is chosen, and an unanswered event takes its default option after `timeoutDays` (`01 §12.1`, `§15`). Event options whose conditions fail show greyed with their reason (M-QA2, `00-status`). A button gives credits and goods as the rest of the game shows them (120 internal credits read "12M"); the lone Trader, who is paid in plain credits, sees plain credits. An effect that lasts reads with its length ("+5 Stability for 6 Months", or "for Good"), and the button's hover shows where that figure stands now, with its breakdown. An AI empire answers its events at once (EV0).

**Content.** 229 events in `data/content/events/`: 77 in `people.json`, 33 in `story.json` (32 of the persona's life, and the founders' heirs), 38 anomaly events, 38 hyperspace events, 29 archaeology events, 12 events of hex features and 2 era events. EV1 to EV4 wrote most of what came after the MVP's 40. `datacheck` refuses an MTTH event without days or with the wrong scope, an `on_fired` event nothing fires, an unknown situation, and missing strings (`05 M11`). The 1.0 plan is 300 events (`05` M22).

**`on_tech` events.** One event uses the trigger. `07 D278 §7` plans about a dozen with choices: an AI-rights chain after Sapient AI, a containment failure, a precursor signal answered.

### Anomalies (built)

A body survey rolls an anomaly at p 0.18 (× 1.5 in a system with a research-related modifier). Anomaly level 1–10 is weighted toward low early; the ship's scientist runs a research project of `20 × level / (1 + 0.1 × skill)` days, whose completion fires a weighted event from that anomaly's pool: a small resource, a deposit reveal, a tech boost, a chain start, a special project. Some anomalies are limited to a body class (EV3). There is no failure outcome; bad outcomes exist but are rare and event-driven, not a dice fail (`01 §4.2`).

### Archaeology (built, M11)

- Surveying a site's body gives the empire chapter 1 as a project.
- A science ship digs each chapter for `30 × difficulty / (1 + 0.15 × skill)` days (300-year base, paced by the game's length), then rolls `d10 + skill ≥ difficulty` as a seed hash. A failure digs the chapter again with no reward; a success fires its chapter event and opens the next.
- The last chapter marks the site dug for that empire and pays a relic, tech or event chain (`01 §4.2`).
- **As built** (`07 D86`): 3 chapters at difficulty 4, so a skill-3 scientist digs 3 × 83 = 249 days in a 300-year game, the roll always passing.
- **Each site has its own story** (EV2, merged 2026-12-09, `00490b7c`): eight digs (Terraced City, Drowned City, Lost Colony Ship, Last Observatory, War Grave, Fossil Reef, Smuggler's Vault, Cloud Station), each limited to the body classes it fits, and five kinds of ruins found by hex surveys, each with its own chapters. The town, the canals and the barrows need a world people could live on; barren, molten, toxic and frozen worlds have the crashed lander and, since 2026-12-22, a shelter cut into the rock.
- **A dig keeps its story** once chapter 1 is done, though the world is terraformed or burnt barren before the next. The project's `level` byte holds both: the chapter in the low three bits, the dig's place in `digs` + 1 in the high five (`view::explore::dig`). The high bits are 0 before that and in saves from before 2026-12-22; such a dig is drawn from the world's class as before, and is kept from its next finished chapter.
- A dug site sets a flag that gates techs such as Xeno-archaeology (`07 D278 §4`).

### The persona's story (built, OR2)

The life path's 26 choices bring 32 events of their own (`events/story.json`, `docs/34 §7.7`). The career's comes a month into play, the upbringing's after a year, the turning point's in years 2 and 4, and news from the persona's birthplace in year 3. They name the people the path gave, and one whose person is gone doesn't come. Fourteen options show only to a persona who made another particular choice. The texts are drafts for the owner.

### First contact (built, M11 and EV4)

The sensor recovery pass starts a 60-day contact project for each empire whose ships or starbases an empire newly sees. The project's timer opens comms both ways (the flag diplomacy reads), ends the other side's project, and fires `on_contact` for both (`07 D85`). A free captain's company is the exception: `people::contact_done` fires no `on_contact` for it, and `persona::known_at` opens comms with its home port's empire at the start and when another home is taken. Since EV4 (merged 2026-12-15, `03741b89`) contacts bring events with choices, reactions by the other empire's personality and later encounters. They move opinion both ways; a hostile first contact costs at most 10 (the owner, 2026-12-14). The tech hook `universal_translators` will remove "the language delay on first contact" (`docs/20`). First contact and three species met gate Xeno-linguistics and Comparative Xenology (`07 D278 §4`).

### The precursor chain (built, M11)

A precursor site is a 180-day project (300-year base) like a chapter, and its event gives a clue. Every opened deep cache also gives a clue. The sixth clue reveals the precursor home system (the lowest system id among the six precursor sites), surveys it in full and fires `precursor_home` (`07 D85`, `D86`). The chain is the first act of the Concord's story. PR6a and PR6b (2026-12-07 and 2026-12-09) built the codex: 48 fragments in three threads, found at 13 kinds of site ([Precursors and the Expanse](Design-Precursors-and-the-expanse)).

### Hyperspace incidents (built, F1)

F1 shipped 8 incident events on the `on_hyperspace` trigger; the file now holds 38 events, 33 of them on that trigger. The owner ruled (2026-11-14) that the flight view is physical, with no incident dice: `signal` sites placed per (seed, cell) carry the incident events when the piloted fleet flies to them, and hostile groups are placed per (seed, cell, month) by depth. Simulated travel rolls (DESIGN pillar row; `07 D123`–`D125`). The rules are on [Flight view](Design-Flight-view).

### Situations (built)

A situation is a progress bar 0–100 with stages at 25, 50, 75 and 100, an **approach** chosen by the player that changes the per-30-day delta (applied daily) and the stage effects, and an outcome at 100 or at 0 (`01 §12.2`).

**As built** (`07 D85`, `D86`): a daily watch tests each situation's start over its scopes and keeps an arming row while the start holds; after its days the situation starts. A running situation moves `(base + approach) / 30` a day, pays the approach's cost daily, holds the approach's modifier rows, fires each stage once, and ends at 100 (its `up` event) or 0 (its `down` event). The scale of the three M11 situations starts at 20 with a base of +2 a month. A colony lost to another empire ends its situation.

| Situation | Starts when | Approaches (per month) | Outcome |
|---|---|---|---|
| Planetary Unrest | stability < 25 for 30 days | ignore +3; concede −6 with +5 happiness; suppress −4 for 2 influence a month | stage 50 protests; at 100 a revolt (−5 happiness and −5 stability on the colony for a year); at 0 calm (+5 stability for 6 months) |
| Economic Recession | credits < 0 for 180 days | ride out +2; austerity −5 with −5% job output; stimulus −3 for 3 influence a month | at 100 a crash: −10% job output for a year |
| Resistance (GC2, 2026-12-16, `07 D323`) | a colony is held by conquest; the scale starts at 30 with a base of +6 | garrison rule 0; amnesty −4 with +5 happiness for 2 influence a month; crackdown −7 with −5 happiness for 10 credits a month | stage 60 sabotage; at 100 partisans rise; at 0 the resistance ends ([Ground combat](Design-Ground-combat)) |
| The Land Question | the Old Leases origin; starts at 50 | pay the rent, buy them out or tax the rent | at 0 the leases are bought out; at 100 the rent is taxed |
| The Long Truce | the Long Truce origin; starts at 50, falls while stability is above 55 | two flags, joint councils or one flag | at 0 the truce is sealed; at 100 up to half the colonies may leave |
| Pirate Haven | piracy > 0.7 for 360 days | ignore +2; patrols −4 for 15 credits a month; bounties −6 for 2 influence a month | at 100 a lair: +20% piracy growth for two years |

The default approach is the one that worsens. The AI's situations advisor picks, on each planning day, the most negative delta it can carry: an influence cost while six months of it still leave a starbase claim's bill, a credit cost within its margin (`07 D86`). Resolving a situation at an ungoverned colony needs the persona's fleet in orbit ([Factions and characters](Design-Factions-and-characters)).

**Faction Agitation** (FC1, `07 D214`): a party under 30 approval for 24 months starts a `faction_agitation_<base>` situation with stage effects per base at 25 and 50 (for example Mining: miner output −25% at 50), progressing `(30 − approval) / 3 × rate` a month; FC4 adds a stage at 75 that starts the party leader's plot. Its endings at 100 are the faction system's ([Factions and characters](Design-Factions-and-characters)).

**Named and not built** (`01 §12.2`): Expedition Mystery, Succession Crisis (autocracy on ruler death), Plague. The 1.0 plan is 10 situations in all (`05` M22).

### Era transitions

Reaching an era pays unity and fires a flavour event (`01 §9.6`; [Progression](Design-Progression)). The galactic era, the highest over all empires, drives crisis eligibility. Era IV (Apex: 20 colonies and a tier-5 tech, or a finished megastructure) was built in M20a (`07 D287` call 2).

### Crises

| Crisis | Trigger | Shape | Status |
|---|---|---|---|
| Pirates | always on | emergent, local: regional piracy levels, raiders, bases, loot pools | built (M5, M8c; [Trade and logistics](Design-Trade-and-logistics)) |
| Marauders | the first year-end at galactic Era III, mid-game crises on; a second rising, the Marauders' Return, once a game | a seat at the farthest pirate pocket that raids and demands tribute | built (M20b, 2026-11-25; endings GP6 and the second rising GP5, 2026-12-16) |
| The Recusants | galactic Era IV, 10% a year; any empire at Type II; Lux Separatio fired; their seal broken | a sealed domain whose people wake as an empire at peace, and fight whoever crosses one of three lines | built (M20c, 2026-11-26; reworked in PR1a and PR1b, 2026-12-05) |
| Endgame crisis | the first year-end at or after the crisis year (200 in a 300-year game, 300 at the Normal 450; Off) with galactic Era III, once a game | one of three by weighted draw: Extradimensional Incursion, the Ravening, Machine Uprising; a stage every 5 years (300-year base) to 5 | built (M20d-1 and M20d-2, 2026-11-28; the Incursion reworked in IN1c and IN1f, 2026-12-17) |

**Paced times** (`07 D322`): stage lengths, the crisis year, how long a tribute answer holds and how long the reward lasts stretch with the game's length. Raid intervals, wave intervals and the 30 days without a crisis fleet that count as a defeat stay in real days. Years on this page are the 300-year base unless they say otherwise.

M20's plan is `07 D287` (track M's draft, revised to the owner's ten calls of 2026-11-24 and her answers of 2026-11-25), about 2,450 lines in five phases. `01 §12.3`'s endgame row describes the crisis as built.

### The crisis framework (built, M20a)

Built by track M, merged 2026-11-25 (`bbb1a3a`, save v45, +743 lines of Rust).
- **The pirate row.** The marauders and the endgame crisis share the pirate row, as the deep factions do (`07 D287` call 1). The Recusants shared it until PR1b gave them an empire row of their own; the Uprising uses one of FC3's rebel rows. A fleet column `crisis` tells crisis fleets from ordinary pirates (1 marauders, 2 the Recusants, 3 the endgame), so the plain pirates' despawn, merge, bounty and raid code skips them.
- **Timing.** A yearly `crisis_check` starts crises; a monthly director per live crisis picks targets and sends waves. Nothing runs per tick.
- **Tribute is an event,** and since PR1b only the marauders ask it. The `crisis_tribute` event asks an empire to pay or be raided, and each answer is remembered for 5 years. As of 2026-11-26 the demand is 15% of 12 months of taxes plus issuance, the same base as a vassal's tribute (DESIGN change log). The director answers for AI empires by comparing the crisis's fleet power with theirs. A payer is spared the director's targeting, but its fleets still fight any crisis fleet they meet, since the pirate row stays hostile to all (accepted by the owner 2026-11-25).
- **Defeat and reward** (call 9): every empire that made at least 10% of the kills takes the full `crisisDefeated` +500 score, with no split; every survivor gets a 20-year modifier.
- **The waiting hooks** are wired: the score term (`07 D98`), `existential_risk_management` as `empire.crisisDamage`, the lore condition `crisis` (`07 D219`), the crisis music and a `DevCommand::Crisis` for tests.
- **Settings:** the crisis year (at 2/3 of the game's length by default, or Off), the mid-game crises on or off, the Marauders' Return (Auto, On or Off), and a forced endgame variant.

### Marauders (built, M20b)

Merged 2026-11-25 (`0808d15`, save v46). At the first year-end with galactic Era III, the marauders take a size-4 pirate base at the pirate pocket farthest from every home. Every 18 ± 6 months a raid leaves for the most populous colony within 20 cells whose empire's tribute does not hold, worth 0.5 × that empire's fleet power × 1.25 per stage. Every empire they have raided is asked for tribute. When the seat falls that rising ends at once with its reward (`07 D287` call 3). From M20d-1 (2026-11-28), returning raids merge into one host at the seat, and a raid sends the host topped up only by its shortfall, which bounded the marauder fleets that had piled up (DESIGN change log, 2026-11-27).

**Ending a rising (GP6, merged 2026-12-16, `34dd1140`; `07 D322`).** Before GP6 a rising never ended: the seat's fall was its only end, and no AI attacked an unowned system. Now an AI the marauders raided sends its strongest idle fleet with the fuel at the seat when that fleet outguns what stands there by `precursor.hunt` (1.5), and the seat falls through the defeat with its reward. A rising held at stage 5 for `disperseStages` (8) stage-lengths breaks up instead, with no reward and its seat abandoned. The Recusants' subject rule no longer ends the marauders.

**The second rising (GP5 and GP5b, merged 2026-12-16, `da3a1168`; `07 D322`, `docs/33 §10`).** With the Marauders' Return on (Auto: games of 600 years or more), once a game, at the first year-end with 0.40 of the game gone, a real empire at Type I and the endgame not begun, the marauders take a new seat at stage 2 (a first rising still live is raised to stage 2 instead). The owner's "Scale it to the mid-game": the seat holds a garrison of `riseGuard` (0.30) × the strongest empire's fleet power, fixed at seating and refilled each year-end, which never raids, and the raided mask and the marauders' tribute rows clear, so only empires it raids anew can strike it. One AI fleet rarely outguns that garrison, so a raided AI gathers its idle fleets at its strongest fleet's system and strikes together. Beating it pays the reward; a rising still live when the endgame begins folds unpaid. In the judged runs at 600 it lived a median 92 years and cost the field a median 0.44 of the strongest AI's fleet power.

### The Recusants (built, M20c; reworked in PR1a and PR1b)

M20c (2026-11-26, `30b8b88`) built a sealed system that woke, asked tribute and attacked refusers. PR1a and PR1b (merged 2026-12-05, `50697389`) replaced that with the precursor design (`07 D280 §14`).
- **The domain.** Generation seals 3 to 5 systems by galaxy size (3 up to Medium), farthest from every home: no colony, survey or founding there.
- **Waking.** A 10% yearly roll from galactic Era IV; or at once when any empire reaches Type II, Lux Separatio is fired, a fleet that would engage enters the domain, or a `BreakSeal` order is held for 90 days.
- **Awake** they are an empire on their own row, at peace with everyone, asking no tribute. They hold a size-6 seat with a tier-3 station and Precursor-lineage fleets worth 1.5 × the strongest empire's fleet power, reinforced by 0.1 × that power a year up to 3 ×.
- **Three lines.** They go to war with an empire that breaks their seal, fires Lux Separatio or restores a stage of the Crossing. Their idle fleets then attack that empire's nearest starbase within 30 cells. They take no worlds, and join no one else's wars.
- **Defeat.** Their seat falls or they are made a subject. Their fleets and starbases then go, the domain opens for good, and the seat stays as a dig site with its own codex set.

The story and the other precursor powers are on [Precursors and the Expanse](Design-Precursors-and-the-expanse).

### The endgame crisis (built, M20d)

**M20d-1**, merged 2026-11-28 (`877b8f5`, no save bump, +713 lines of Rust): the start, the draw, the Incursion, the Ravening and escalation.
- **The draw** weighs the Incursion 1, the Ravening 1 and the Uprising by AI exposure (call 5). A forced variant in settings overrides it.
- **Extradimensional Incursion:** a portal (a size-4 pirate base) at an unclaimed system at least 20 cells from every home. Its fleets fly Automata hulls; a crisis fleet over a colony at defence 0 takes it with no army landed. Its waves were replaced by a monthly refill in IN1c (below).
- **The Ravening** (the owner's rule for call 7): a species drawn from the species rows gets the crisis-only trait Eternal Hunger (pop growth +50%, mortality +25%) and enters at a hive at the rim farthest from the homes. Its fleets devour 25% of a colony's pops per 30 days; under 1 pop the colony becomes theirs with 3 of their pops and their structures, and feeds a wave of 0.05 × the strongest empire's fleet power. Empires retake such colonies by invasion.
- **Escalation** (call 8): a stage every 5 years to 5, and a new portal or hive at stages 3 and 5. For the Ravening, wave power × 1.25 and a month off the 12-month interval (to 6 months) each stage; the Incursion's strength does not rise with stages.
- **Wave size** (the Ravening). A wave month tops the crisis's fleets up to the entries' wave power, so waves never pile up. Waves scale to the strongest single empire's fleet power, not the galaxy's sum, and endgame ships stop at `endgame.maxShips` 1,000 (`07 D290 §14`), after D290's navies had multiplied the waves to 11,177 ships at year 275.

**M20d-2**, merged 2026-11-28 (`e9b87b9`, no save bump, +465 lines of Rust): the Machine Uprising (the owner's rule for call 6, built after the synthetics scope, `07 D289`).
- **Exposure** is the `aiRisk` weight of the risky AI techs an empire knows and its finished AI works, cut by `empire.aiExposure` rows (Citizenship −0.5, `universal_rights` −0.5; Servitude +0.5). The variant weighs 0.25 × the summed exposure of the empires that could rise.
- **The rising:** the most exposed empire with exposure at least 3 and colonies with synthetics loses min(15%, 3% × exposure) of its colonies, those with synthetics first and never the capital, and that share of its warships, to a machine faction on one of FC3's dormant rebel rows. It spreads to the next exposed empire at each stage.
- **Endings:** reintegration (the machine row's surrender), alliance (a fourth peace term, an independence peace plus a defensive pact) or neutrality (white peace). The Uprising pays no `crisisDefeated` score, since its fleets are not crisis-tagged.

### The Incursion rework (built, IN1c and IN1f)

In an all-AI galaxy M20d's Incursion ended every AI empire. The owner's design of 2026-12-16 (`07 D287`) has the AI hold out while the player closes the portals, and her calls of 2026-12-16 and 2026-12-17 shaped it (DESIGN change log). Built on track T in stages, each judged on fresh seeds by a hashed judge (`docs/judges/in1*-judge.py`).

**IN1c**, merged 2026-12-17 (`073082cc`), with IN1 and IN1b under it:
- **AIs answer sieges** on their own colonies (`ai::crisis`).
- **The refill:** each month the Incursion tops its fleets up toward its fleet power at onset, a share that decays from 100% to 40% over six months; stages and new entries no longer raise it. It tops up at most four fleets an entry.
- **Bombardment** in every war scales with the orbiting fleet power against the colony's defence (`hulls.json` `bombardPower` 0.1).
- Its judge failed the hold-out bar narrowly (median 3 AIs holding a colony at year 300 against 5); the owner merged it as an improvement ("IN1c now, IN1d if it passes").

**IN1f**, merged 2026-12-17 (`0c84412d`, save 90), with IN1d, IN1e, IN2 and IN3 under it:
- **Salvage (IN2):** each battle won against Incursion hulls has a 25% chance of a part, mid tier 6 to high tier 7 by stage, as ten found techs.
- **The fellows (IN3):** +10 opinion a year for each pair that both fought the Incursion, −5 in a year either does not (civics opposed or unfriendly excluded); a weakened empire may plead for a protectorate; federations form in wartime.
- **What counts as fighting it (IN1e):** a year in which an empire's colonies were besieged counts, not only its fleets' battles (the owner: "Besieged counts too").
- **Sweeps (IN1e, IN1f):** idle AI fleets sweep Incursion fleets in their own systems or within `ai.json` `crisis.sweepCells` (10), but never a fleet in a portal's system: the portals stay the player's.
- **The truce (IN1d, IN1f):** while the Incursion lives, two empires keep a truce if their boon is above 0 or both fought it this year. The sim refuses an AI's war, claim or federation war on such a pair, and a structure's sever declares no war on one; peace acceptance counts `narrative.json` `endgame.truceValue` (50) (the owner: "Truce + your stage").
- **The judge** (`in1f-judge.py`, seeds 4096–4111): the median seed keeps 6 AIs holding a colony at year 300, the boon reaches 400 by year 250, every weakened AI is in a federation or a subject, no AI sortie goes to a portal and no war begins between fellows. Its two failed bars were dropped by the owner on 2026-12-17: war-years halved ("Fellows only": the truce stays between fellows, so wars between other pairs go on) and survival at year 600 ("Accept it": with no player the war is endless until the portals fall).
- **RTS and TB** alike: the AI's sweeps run in its periodic plan; the truce is checked when a command is validated.

### Crisis UI and AI response (built, M20e)

Merged 2026-11-29 (`dbe31cf7`, +451 lines of Rust). A red "Crisis (n)" alert in the top bar opens a panel listing each crisis's stage, fleets, next wave, the player's tribute to the marauders and the Recusants' three lines with peace or war, with every number's breakdown through `Query::Crisis`. The map rings each crisis's seats and entries and, once sensed, the sealed system. Notices mark a start, each stage, a fall and a defeat, in the feed and in TB's turn report; a start, a fall or a defeat pauses the RTS clock under a "Crisis pause" setting, on by default. Against a machine row the peace buttons read "neutrality" and "reintegration". Empires targeted by the same crisis in a year get a common-enemy opinion row of +50 each way (call 10), except in the Incursion, where the fellows' row takes its place (IN3). M20's closing run on seeds 1–3 to year 201 started the endgame in year 200 on all three (`00-status`).

**Ties to other designs:**
- The owner's precursor design (`07 D280`, 2026-11-22) makes the Extradimensional Incursion the Otherworlders, a crisis that also comes with each restored stage of the Crossing and besieges the Threshold, and decides the victory's ending. That is PR8, not built ([Precursors and the Expanse](Design-Precursors-and-the-expanse)).
- The Expanse (`07 D281`) adds a planned crisis that starts in one empire, the Manifestation, designed and not built.
- Risky tech is approved (`07 D230` call 8); the Uprising draws on it.
- `01 §9.3` names an ethics drift toward Devout after a recent crisis; `government.json` `drift` has no such condition, so it is not built.

### RTS and TB

Events, situations and their stages run on daily systems and heap timers in both modes. In RTS a choice can pause the game; in TB choices collect in the turn report and apply on the first tick of the next turn. No event trigger, modifier or rule may test which clock is active (`01 §15`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Narrative content as data | Leaders, situations, archaeology, contact days and the precursor chain in `narrative.json`; events in `events/*.json` | 2026-11-14 | `07 D85` |
| MTTH rolls | A seed hash per event, scope and day; empire and colony scopes only | 2026-11-14 | `07 D85` |
| Situations | Watched daily with arming rows; the default approach worsens; the AI picks the fastest-falling approach it can afford | 2026-11-14 | `07 D85`, `D86` |
| First contact | Starts in the sensor recovery pass, 60 days per pair; comms open both ways | 2026-11-14 | `07 D85` |
| Archaeology as built | 3 chapters at difficulty 4 (`01 §4.2`'s design was 3–6 chapters at difficulty 2–6) | 2026-11-14 | `07 D85`, `D86` |
| Precursor clues | From the six precursor sites and every opened deep cache | 2026-11-14 | `07 D85` |
| Unrest revolt | Costs its colony happiness and stability, not empire influence | 2026-11-14 | `07 D86` |
| Hyperspace incidents | The flight view is physical with no incident dice; simulated travel rolls | 2026-11-14 | DESIGN pillar row, `07 D123`–`D125` |
| Faction Agitation | A situation per agitating party, with stages by base | 2026-11-19 | `07 D214` |
| Plot stage | Agitation's stage 75 starts the party leader's plot | 2026-11-21 | `07 D219` |
| Dormant power | The fallen precursors are an offshoot of the storyline precursor | 2026-11-16 | `07 D230` call 9 |
| Tech events and the `tech` effect | About a dozen `on_tech` events; the `tech` effect pays insight | 2026-11-21 | `07 D278 §5`, `§7` |
| Crises on the pirate row | Marauders and endgame share the pirate row with a fleet crisis tag (the Recusants too, until PR1b); tribute is an event, not a subject type | 2026-11-24 | `07 D287` call 1 |
| Marauders and remnant | Marauders at the farthest pocket from Era III; the remnant in a sealed system, waking at 10% a year from Era IV or on entry | 2026-11-24 | `07 D287` calls 3, 4 |
| Endgame draw and escalation | Weighted draw (Incursion 1, the Ravening 1, Uprising by exposure); a stage every 5 years to 5 | 2026-11-24 | `07 D287` calls 5, 8 |
| Machine Uprising and the Ravening | The owner's own rules: exposure-driven risings capped at 15% with three peaceful endings; a devouring species with Eternal Hunger | 2026-11-24 | `07 D287` calls 6, 7 |
| Crisis reward | Each contributor of at least 10% of kills takes the full +500; survivors get a 20-year modifier | 2026-11-25 | `07 D287` call 9 |
| Tribute while hostile | Paying stops the targeting; chance encounters still fight | 2026-11-25 | `07 D287` |
| Endgame wave scale | Waves follow the strongest empire's fleet power; endgame ships capped at 1,000 | 2026-11-28 | `07 D290 §14` |
| Crisis UI | Panel with breakdowns, map marks, a "Crisis pause" setting, a common-enemy row of +50 | 2026-11-28 | `07 D287` M20e |
| Precursor powers | The Recusants ask nothing unless a line is crossed (built in PR1b); the Incursion is to become the Otherworlders (PR8, not built) | 2026-11-22 | `07 D280 §14` |
| Hostile first contact | Costs at most 10 opinion each way | 2026-12-14 | the owner, DESIGN |
| Marauders' endings and return | A rising ends by its seat or by dispersal; a second rising scaled to the mid-game | 2026-12-16 | `07 D322` |
| The AI against the Incursion | AIs hold out while the player closes the portals; a truce and the fellows' stage ("Truce + your stage") | 2026-12-16 | `07 D287`, DESIGN |
| A besieged year | Counts as having fought the Incursion ("Besieged counts too") | 2026-12-17 | `07 D287`, DESIGN |
| IN1f's bars | Survival at year 600 dropped ("Accept it"); the truce stays between fellows ("Fellows only") | 2026-12-17 | `07 D287`, DESIGN |

## Not yet built or still open

- **M20's bench box** in `05 M20` is still unticked: the AI plan reads over its line on main (GitHub issue #3).
- **The Incursion with no player:** the AIs hold out to year 300 on the median seed but fall by year 600; the owner accepted this on 2026-12-17. Wars between empires that did not fight the Incursion together go on as before.
- **The Otherworlders** (PR8) as the cause behind the Incursion, and **the Manifestation** (`07 D281` X4). See [Precursors and the Expanse](Design-Precursors-and-the-expanse).
- **The Ravening as a player origin** is tabled (`07 D287` call 7).
- **A synthetic-rights civic**, named as a gap in `07 D287` (the rights grades came with SY1b, `07 D289`); the sources read do not say whether the civic was built.
- **The `on_tech` content** of `07 D278 §7`, beyond one event.
- **Situations named for later:** Expedition Mystery and Plague. **Succession Crisis** is named in `01 §12.2` as a situation; FC3 built AI succession wars as civil wars instead (`07 D217`), and no source says whether the situation will still exist.
- **Fleet, leader and system scopes for MTTH events** (built: empire and colony only).
- **1.0 content:** 300 events and 10 situations (`05` M22); 229 and 7 are in.

## Discrepancies noted

- **The Incursion.** `07 D280 §14` makes the Extradimensional Incursion the Otherworlders, tied to the Crossing and the Threshold. The game and `01 §12.3` have a portal crisis on Automata hulls until PR8 is built.

## Sources

- 01 §12 Events, situations, crises, 01 §4.2 Interstellar exploration, 01 §15
- 05 M11, 05 1.0 milestones
- 05 M20 (its boxes)
- 07 decisions: `D85`, `D86`, `D98`, `D123`–`D125`, `D214`, `D217`, `D219`, `D230`, `D278`, `D280`, `D281`, `D287`, `D289`, `D290`, `D322`, `D323`
- 17 Civilisations, discovery and terraforming (§3.3, §3.4)
- 20 Tech hooks
- DESIGN.md (M11 autonomous calls, the flight-view pillar row)
- 00-status.md (M3, M6, M-QA2, M20a–M20e, EV0–EV4, PR1, GP5, GP6, IN1c and IN1f records)

## Related pages

- [Overview](Overview)
- [Precursors and the Expanse](Design-Precursors-and-the-expanse)
- [Starts and exploration](Design-Starts-and-exploration)
- [Civilisations and species](Design-Civilisations-and-species)
- [Factions and characters](Design-Factions-and-characters)
- [Progression](Design-Progression)
- [Flight view](Design-Flight-view)
- [Trade and logistics](Design-Trade-and-logistics)
- [AI and victory](Design-Ai-and-victory)
- [Time and modes](Design-Time-and-modes)
- [Modding and data](Design-Modding-and-data)
