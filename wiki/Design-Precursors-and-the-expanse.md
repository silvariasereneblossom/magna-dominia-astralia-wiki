# Precursors and the Expanse

**Status:** in progress, as of 2026-12-21. The three precursor powers, the codex and the Threshold victory (`07 D280`) are built: PR1 and PR2 (2026-12-05), PR6a (2026-12-07), PR3 and PR4a (2026-12-08), PR6b and PR4b (2026-12-09) and PR7a, the AI (2026-12-15). Not built: PR7b, PR8 (the Otherworlders) and the Expanse (`07 D281`, X1 to X5).

This page covers the game's endgame story structure. Three precursor powers stand between an Ascendant empire and the Threshold victory: the Recusants (the Concord remnant), the Automata and the Crossing (the Elder work). Opening the Crossing's last stage, the Threshold (the door), is the victory. Beside them sit two threats that are not precursor powers: the Otherworlders, an endgame crisis whose defeat decides which ending the victory gets, and the Expanse, a psionic realm whose beings can break into an empire that leans on psionic energy. The story behind all of it is the owner's, kept in the lore bible (`docs/21`).

## How it works

### Names

`07 D280`'s rules use placeholder names. The owner's final names (`docs/21 §11`, 2026-11-23) are what the game shows: **the Recusants** for the remnant, **the Crossing** for the Elder work with its stages the Source, the Stillness, the Record and **the Threshold** (the door), and **the First Foundry** for the Automata's core. Content ids stay neutral (`concord_waygate`, `concord_lighthouse`, `automata_foundry`, `foundry_core`, `elder_work`). In `07 D281`, only the Expanse, the Psionic Singularity and Psionic Calibration are the owner's names; "the Manifestation" is a label made from her verb (`D281 §1`). This page uses the owner's names, with the rules' names where a decision is quoted.

### The three precursor powers

| Power | On the map | Acts | Defeated when |
|---|---|---|---|
| The Recusants | a sealed domain of 3 to 5 systems, placed at generation farthest from every home | wake when their seal is broken, any empire reaches Type II, Lux Separatio is fired, or by the clock (galactic Era IV, 10% a year) | their seat falls, or they are made a subject |
| The Automata | today's encounters and guards, with the First Foundry in the abyss | passive until the deep is settled, then raids that grow with what has been built there | the First Foundry is destroyed or captured |
| The Crossing | one Grandia-scale ruin in the abyss, in every galaxy; it defends itself | never leaves its site; a stronger guard at each stage | its last stage, the Threshold, is opened |

(`07 D280 §1`–`§4`.) The Elders and the old Concord are dead and count only as history.

**Defeat is a fact of the world.** Once any empire, AI included, defeats the remnant or the Automata, that power is defeated for every empire (`D280 §1`).

**The Recusants awake** want to be left alone (built in PR1b). They fight whoever crosses one of three lines: restoring a stage of the Crossing, firing Lux Separatio, or breaking their seal or entering their domain. Otherwise they can be talked to and traded with (`D280 §14`). They join no federation and no one else's wars. How they wake and fight is on [Events and crises](Design-Events-and-crises).

**The Automata's trail.** Each lesser Foundry taken gives a clue, and the clues reveal the First Foundry's cell. Captured, it is a fifth restore-only work, the great yard for Automata-lineage hulls (`D280 §3`). In the lore, the Automata carried out the Severance and still enforce it, which is why building into the deep draws them (`D280 §14`).

### The Crossing's four stages (built, PR3)

| Stage | It is | In play (`07 D280 §4`) |
|---|---|---|
| 1, the Source | a source of energy | 130,000 energy a month, landed at a market at its own cell |
| 2, the Stillness | an engine over hyperspace | within 20 cells the deep and the abyss calm, and currents favour its holder |
| 3, the Record | an archive | insight in the precursor techs and tier 6–7 techs; the Elder piece of the Severance's truth |
| 4, the Threshold | the door | the project below, and the victory |

Each stage has its own guard, each 1.5 × the last, and each of the three restorations costs 10,000 alloys, 1,500 components and 150 exotic matter over 900 days (300-year base). Stages 1 to 3 are open to any empire that holds the work and beats the guards. The guards and the stage effects are placeholder numbers. An unfinished Crossing never counts among the five Grandia works that make an empire Ascendant (`D280 §4`).

### The Threshold and the victory (built, PR4a and PR4b)

An empire may open the Threshold only while all five conditions hold (`07 D280 §5`; `score::door`):

1. it is Ascendant (Type III and five finished Grandia works, `D277 §11`);
2. the Recusants are defeated;
3. the Automata are defeated;
4. every other civilisation that reached Ascendancy is beaten: gone, a subject, without a finished Grandia work, or surrendered in a war;
5. it holds the Crossing with stages 1 to 3 restored.

`OpenThreshold` starts the project from the works panel, one in the galaxy at a time. It takes 450,000 research in a research slot, 1,800 days (both 300-year base, paced by the game's length) and a bill of 40,000 alloys, 5,000 components and 500 exotic matter, and raises energy use by pops while it runs. It pauses while a condition fails, checked each month. Finished, it wins the game as "Through the Threshold", victory kind 3 ([AI and victory](Design-Ai-and-victory)). Its numbers and its closing text are placeholders (`megastructures.json` `threshold`).

**Lux Separatio** is the rediscovery of the weapon used in the Severance. Its tech (`galactic_denial`) needs six precursor clues. Fired while the Recusants sleep, it wakes them; fired while they are awake, it is an act of war (`D280 §6`).

### The Otherworlders and the two endings (PR8, not built)

The Otherworlders are `01 §12.3`'s Extradimensional Incursion, given a name and a cause: the door exists to escape them. Today the Incursion is a portal crisis with no tie to the Crossing. The rules below are the design. They are a crisis, not a precursor power, so the door's five conditions do not ask for their defeat (`07 D280 §14`).

- Whether they exist in a given galaxy is set at generation or by a game setting.
- When they exist, each restored Elder work stage brings a stronger incursion near it, starting the door brings the full invasion for as long as the door takes (the door's project is a siege), and the ordinary crisis year (200 in a 300-year game) brings them if nobody has touched the Elder work.
- A modified Lux Separatio defeats them outright. An empire in high standing with the remnant can win its consent to that one firing, once.
- **The two endings:** if the Otherworlders are defeated outright, or never came, the door stays open permanently; if not, it shuts behind the winner. Each ending has its own closing text, which is the owner's.

### How the story is found (built, PR6a and PR6b)

The story runs in three threads, one for each power. A thread's fragments are also its clue trail (`07 D280 §8`):

| Thread | Carried by | Ends at |
|---|---|---|
| Concord | the six precursor sites, beacon wrecks, Waygates, Lighthouses | the sealed domain |
| Automata | caches, derelicts, the lesser Foundries | the First Foundry |
| Elder | Magna and Grandia ruins, abyss anomalies | the Crossing |

The codex holds 48 fragments, found at 13 kinds of site. Each end site unlocks its whole set: the Recusants' seat as a dig, the First Foundry on its defeat, the Crossing at its third stage. The Severance's entry is told from whichever of the three end pieces an empire holds. Each power's account is partial, so only an empire that has faced all three can put the truth together. The fragment texts are the kept drafts of `docs/21`, with plain words where a bracket stood (`docs/21 §11`).

### The Expanse (X1 to X5, not built)

The Expanse is a third realm with beings of its own, separate from the Otherworlders' mirrored universe (`07 D281`, replacing `D280 §7` and `§15`).

| Part | Rule (`07 D281 §2`–`§9`) |
|---|---|
| Psionic energy | a stock in one empire pool with a cap, not a market commodity; made by pops in a psionic job (placeholder: Adepts in a Conclave); the Psionic Singularity (a Grandia work) is the largest source; settled once a month per empire on its own day |
| Access | `psionic_theory` (tier 3) reveals the Expanse; three special projects open steps 1 to 4; a finished Psionic Singularity opens step 5. This chain replaces `01 §9.8`'s psionic path |
| Utilization | reliance, 0 to 100: 10 for each of seven switched uses, up to 20 for the psionic share of the navy's weapons and up to 10 for the psionic share of the brigades (weaponry counts double) |
| Brown-out | a dry pool switches uses off until the spend fits the income, which is a forced step down |
| Wards | a standing order, three grades behind mitigation techs, paid in pool energy, that cuts the yearly chance |
| Expeditions | staged journeys into the Expanse led by a leader or the persona: they pay insight, halve the chance for ten years, weaken the coming Manifestation, or call it through on a chosen day |

**The meter** (`07 D281 §7`):

| Step | Utilization | Yield ceiling, every job | Happiness | Party approval | Chance of the Manifestation, a year |
|---|---|---|---|---|---|
| 1 | 1–19 | 5% | +2 | +5 | 0.25% |
| 2 | 20–39 | 10% | +4 | +10 | 0.5% |
| 3 | 40–59 | 20% | +6 | +15 | 1% |
| 4 | 60–79 | 30% | +8 | +20 | 2% |
| 5 | 80–100 | 40% | +10 | +25 | 4% |

The step sets the ceiling; the share of it an empire gets follows its psionic energy income per pop. Each step dropped brings a withdrawal of party approval −10, happiness −5 and output −5% on every job, fading evenly over five years. Wards, expeditions and techs can cut the chance to a quarter of the step's figure and no lower (`D281 §7`, `§8`).

**The Manifestation** comes through at the greatest source (the Psionic Singularity's world if it stands, else the colony with the most psionic jobs). Its waves march on the host's capital, and once the capital falls they turn on other empires. The host lives on, crippled, with its pool emptied. Closing the breach (clearing its system and retaking its colony) ends the chance for that empire for good and leaves a "still point", a source that needs no workers. Psionic weapons do half damage to the beings, and 1.25 × with Psionic Calibration, a tech that appears once the Expanse's beings have come (`D281 §6`, `§9`).

### Build phases

| Phase | Builds | State on 2026-12-21 |
|---|---|---|
| PR1 The Recusants | the sealed domain, `BreakSeal`, the wake triggers, the empire row, the three lines, the seat's fall | built, 2026-12-05 (`50697389`) |
| PR2 The Automata as a power | pressure and raids, the First Foundry, Foundry clues, the fifth restore-only work | built, 2026-12-05 (`50697389`) |
| PR3 The Crossing | four stages with guards, the stage effects, `OpenThreshold` | built, 2026-12-08 (`ce789a72`, save 81) |
| PR4 The Threshold and the victory | PR4a: the five conditions, the victory, the end card. PR4b: the project | built, 2026-12-08 (`ce789a72`) and 2026-12-09 (`bd0fae10`) |
| PR5 The Singularity's situation | replaced by X1–X5 | dropped |
| PR6 The threads | PR6a: the site registry and codex. PR6b: 48 fragments, the end sites, the Severance's entry | built, 2026-12-07 (`e8879ec2`) and 2026-12-09 (`d1e30bb3`) |
| PR7 The AI | PR7a: raids answered, the First Foundry hunted, and once Ascendant the Crossing, the seal and the Threshold | PR7a built, 2026-12-15 (`758172ff`); PR7b not built |
| PR8 The Otherworlders | the setting, stage and door triggers, the siege, the modified weapon, the consent, the two endings | not built |
| PR9 The Expanse | replaced by X1–X5 | dropped |
| X1 The pool and the meter | `psionics.json`, the pool, the seven uses, utilization, steps, withdrawal, brown-out, the three projects | not built |
| X2 Weaponry | the psionic weapon family and brigade kind | not built |
| X3 Wards and expeditions | wards, the yearly roll with its floor, expeditions, calling through | not built |
| X4 The Manifestation | the faction, breach, waves, the capital's fall, the closing and the still point | not built |
| X5 AI, UI and tools | the AI, the Expanse screen, map marks, notices, bench and `datacheck` rules | not built |

(`07 D280 §9`, `§14`, `§15`; `07 D281 §14`.) PR8 is estimated at about 650 lines of Rust and X1 to X5 at about 2,800.

**The precursor AI (PR7a).** An AI crosses none of the Recusants' lines until it is Ascendant. Idle fleets answer raids on its deep holdings at 1.2 × the raid's power, and attack the First Foundry's guard at 1.5 × its power once the Foundry is found (`ai.json` `precursor`). Once Ascendant it clears the Crossing's guards and restores it, wakes the Recusants at their seat, and opens the Threshold when it may.

### The lore bible (`docs/21`)

`docs/21-lore-bible.md` holds the story that `D280`'s rules tell. The owner sets the premises; the passages and fragments were drafted on them in the lore session (2026-11-22 and 23) for her to keep, edit or strike. The lore is hers (`docs/17` call 11), and most of the file is draft text she has not yet rewritten. This wiki does not reproduce it. It is organised as follows:

| Section | Content |
|---|---|
| §1 The owner's premises | her answers, verbatim, in twelve rounds (2026-11-22 and 23) |
| §2 The order of events | the session's reading of the premises, in twelve steps, for her to correct |
| §3 Passages | thirteen short passages (3.1 to 3.13), each with a status mark: *draft*, *kept*, *edited* or *struck*; all thirteen are marked *kept* |
| §4–§5 | the session's proposal for which end site holds which piece of the Severance, and a list of what in the drafts is the session's rather than hers |
| §6–§8 The three threads | fragments for the Concord thread (twenty), the Automata thread (sixteen) and the Elder thread (twelve), each with its own status line (all *kept* on 2026-11-23), a list of the session's additions and the bracketed placeholders still to fill |
| §9–§10 | the Severance's codex entry and the closing texts |
| §11 Names | the names that are hers and final, and those still placeholders |
| §12 After the species design | what `07 D285` (five core peoples and humanity) changed in the file and what she has to rewrite |

**The outline, in brief** (`docs/21 §2`): the Elders built the door to escape the Otherworlders. Long after, the Concord, a galaxy-spanning polity, broke apart in civil war, and the Otherworlders invaded it. A last alliance reached for the door; a minority who warned against it sealed themselves away (the remnant). The roads were cut in the Severance, which the Automata carried out and still enforce. Close to a million years later, the present peoples include descendants of stranded Concord members, and humanity, which arose alone.

**Still the owner's to write:**
- `D280 §12`: what lies past the door; the Recusants' voice; the Threshold's closing text; and a pass over the codex, whose kept drafts are in the game with plain words where a bracket stood (`docs/21 §11`).
- `D281 §15`: the names of the Manifestation, the seven uses, the Conclave and Adepts, the wards, the projects, the still point, the beings, the weapons and the brigade; the text of the projects, the expedition stages and the Manifestation; passage 3.11's line about "the Singularity".
- DESIGN.md's open questions: the rest of the lore and the names, the session's starting values (`D280 §11`, `D281 §12`), five readings of her words (`D281 §13`), a species or origin head start and whether an AI may call the Manifestation through (`D281 §16`).

### What is built (as of 2026-12-21)

| Piece | Status | Source |
|---|---|---|
| The precursor chain (six sites, six clues, a home system) | built in M11, 2026-11-14 | `07 D85`, `00-status` |
| Automata encounters, deep caches, Precursor and Automata hull lineages | built before `D280` | `07 D280` "What exists" |
| Five restore-only works: Concord Waygate, Concord Lighthouse, Automata Foundry (`D277` O5, 2026-11-29), the First Foundry (PR2) and the Crossing (PR3) | built; the last two stand once in every galaxy | `megastructures.json` |
| The Ascendant state, its column and notices | built in O5, 2026-11-29; read by the Threshold since PR4a | `score.rs` |
| The Psionic Singularity as a work, and in the Grandia ruin pool | O4a merged 2026-11-28; ruin pool 2026-11-29 | `00-status` |
| The three powers, the codex, the Threshold victory and the precursor AI | built in PR1 to PR4, PR6 and PR7a (above) | `00-status` |
| The Extradimensional Incursion as an endgame crisis | M20d-1, 2026-11-28; reworked in IN1c and IN1f, 2026-12-17 | `07 D287`, [Events and crises](Design-Events-and-crises) |
| `psionic_theory`, `memetic_engineering`, `planetary_consciousness` as ordinary techs | in `techs.json` | `data/content/techs.json` |
| The Otherworlders' rules, the two endings, the psionic pool | not built | PR8, X1–X5 |

`D280`, `docs/21` and `D281` reached main as docs on 2026-11-30 (`ae7f6fbb`, `f5422be3`; daily 2026-11-30).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Three precursor powers | The remnant, the Automata and the Elder work count toward the victory | 2026-11-22 | `07 D280 §1` |
| Defeat as a fact of the world | One defeat counts for every empire | 2026-11-22 | `07 D280 §1` |
| The Elder work | Four stages (energy, engine, archive, door), a guard at each | 2026-11-22 | `07 D280 §4` |
| The door | The last act of Ascendancy, under five conditions | 2026-11-22 | `07 D280 §5` |
| Lux Separatio | Joins the precursor chain; wakes the remnant; an act of war against it awake | 2026-11-22 | `07 D280 §6` |
| Three threads | One thread per power; the Severance's cause one piece from each | 2026-11-22 | `07 D280 §8` |
| The Otherworlders | The Extradimensional Incursion, named; present in some galaxies only; decide the ending | 2026-11-22 | `07 D280 §14` |
| The remnant awake | Left alone unless one of three lines is crossed | 2026-11-22 | `07 D280 §14` |
| The Expanse | A pool, seven uses, a five-step meter, wards, expeditions and the Manifestation | 2026-11-22 and 23 | `07 D281` |
| Names | The Grandia work keeps "Psionic Singularity"; the event is the Manifestation | 2026-11-23 | `07 D281 §1` |
| PR1 split | PR1a and PR1b against M20c's built remnant | 2026-12-01 | DESIGN change log |
| The precursor AI | Crosses no line until it is Ascendant | 2026-12-15 | `00-status` (PR7a) |

## Not yet built or still open

- PR7b, PR8 and X1 to X5. None is on `main` or placed among the milestones in `05` as of 2026-12-21.
- The Threshold's numbers and closing text, the Crossing's guards and stage effects, the domain's size and the seal's 90 days are placeholders (`_ph` in the content).
- Open in `D280 §13` and `§15`: whether the remnant ever expands; whether an AI may break the seal early; what lies past the door; the chance of the Otherworlders existing; every number in `§11`.
- Open in `D281 §16`: an origin head start; rites and covenants; whether a second Manifestation strengthens the first; every number in `§12`.
- `01 §14`'s Ascension victory beside the Threshold (`D277`'s open line, restated in `D280 §13` and `D281 §16`).
- The lore and names listed above.

## Discrepancies noted

- **The Incursion.** `D280 §14` makes the Otherworlders the Extradimensional Incursion; the game and `01 §12.3` have a portal crisis on Automata hulls until PR8 is built.
- **The Crossing's name in the game.** Its name string is still "The Elder Work", and its description says no ruin of it lies in the galaxy yet, which has been untrue since PR3 (`strings/en.json` `structure.elder_work`).

## Sources

- 07 Decisions: D277, D280, D281, D285, D287
- 21 Lore bible (structure only)
- 17 Civilisations, discovery and terraforming (§3.4, call 11)
- 01 §12.3 Crises, 01 §9.8 Megastructures and ascension
- DESIGN.md (pillars "Precursor powers and the endgame" and "The Expanse and psionics"; open questions; change log of 2026-11-29 and 2026-12-01)
- 00 Status (O4a, O5, M20c, M20d-1, PR1 to PR7a merges)
- Daily summary 2026-11-30
- `data/content/techs.json`, `data/content/megastructures.json`

## Related pages

- [Events and crises](Design-Events-and-crises)
- [Megastructures](Design-Megastructures)
- [Civilisations and species](Design-Civilisations-and-species)
- [AI and victory](Design-Ai-and-victory)
- [Progression](Design-Progression)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
