# Ships and fleets

**Status:** built, as of 2026-12-24. The hull catalogue and fleet hierarchy in H1 (2026-11-13), on M8's ships and logistics; the persona's per-ship fitting in M12a and its officers in M12b; the AI navy scale-up (`07 D290`) merged 2026-11-28, with gas limits (`07 D299`: D290b 2026-11-29, D290c 2026-11-30). Capital complements (`05 H2`, `07 D288`): H2a, H2b and H2c merged 2026-11-30 to 2026-12-01, H2d (the AI's side) and H2e-1 (clamps on the player's own designs, save 91) on 2026-12-17; H2e-2, the designer's escort picker and the fleet manager's escort figures, was built on 2026-12-24. The full weapon roster came with CW3 and CW4 (2026-12-04), in-place refits with CW5a (2026-12-05), crews with CR1–CR6 (2026-12-13 to 15) and per-hull durability with HB1 (2026-12-17).

Ships are known by named hulls (98 in the catalogue) while six general size classes carry the rules, in the manner of Starsector. Each hull belongs to one of six design lineages, is fitted from an ordnance-point budget with weapons, fighter wings and hull mods, and carries one ship system. Ships sail in fleets that are divided automatically into squadrons and task groups under a doctrine, supplied with fuel and readiness from starbases and support ships. The persona's own fleet is the only one fitted ship by ship; navies use designs.

## How it works

### Size classes

Six classes carry the rules (`07 D70`; `13 §2`). Classes are data in `hulls.json` (`tactics.classes`), so no code names a class (`07 D69`). A seventh class row, `starbase`, holds the starbase's tactical shape.

| Class | Role (`13 §2`) | Commanders | Pilotable | OP scale (mods) | Size | Radius | Turn |
|---|---|---|---|---|---|---|---|
| Fighter | strike craft in wings of 1–6, launched from hangars; not built alone | 0 | no | 0 | 0.25 | 8 | 200 |
| Frigate | screens, raiders | 0 | yes | 1 | 1 | 18 | 120 |
| Destroyer | escorts, gunships; the largest pilotable class | 0 | yes | 2 | 2 | 28 | 80 |
| Cruiser | line, carriers | 1 | no | 3 | 4 | 44 | 45 |
| Capital | battle line, carriers | 2 | no | 5 | 8 | 66 | 25 |
| Super-capital | flagships of a navy | 3 | no | 8 | 16 | 95 | 15 |

Size, radius and turn are the `tactics.classes` values in `data/content/hulls.json`; commanders, piloting and the OP scale are stated in `07 D65`, `D69` and `D70` and match that file. A hull short of its commanders fights at 0.75 rate of fire, thrust and turn rate (`07 D65`; see [combat.md](Design-Combat)).

**Yards.** A hull needs a starbase whose size's yard allows its class (`01 §10.1`, `§10.4`). Capitals build at a Bastion (size 5); super-capitals at a Fortress (size 6) and above (`07 D71`), or at a Shipyard Ring, whose `yard` hook builds super-capitals with 2 extra slots and repair × 2 (`07 D79`), or up to capital at a Fleet Drydock (CR6; see [megastructures.md](Design-Megastructures)). The full ladder in `data/content/starbases.json` is Outpost civilian, Station frigate, Starport destroyer, Keep cruiser, Bastion capital, Fortress, Citadel and Bulwark super-capital.

### Lineages

Lineages are design philosophies, not quality tiers (`13 §3`). Three are core and buildable from the start; three are exotic (`07 D70`).

| Lineage | Philosophy (`13 §3`) | Source (`07 D71`) | Classes it covers | Resolver dealt / taken |
|---|---|---|---|---|
| **Forge** (core) | heavy armour, kinetic and missile mounts, slow, cheap to repair | start | frigate to super-capital | 1.1282 / 0.9724 |
| **Line** (core) | balanced armour and shields, mixed mounts | start | frigate to super-capital | 1 / 0.9288 |
| **Lumen** (core) | light armour, strong capacitors and shields, energy mounts, fast | start | frigate to super-capital | 1.3213 / 1.1493 |
| **Veil** (exotic) | phase/void hulls that slip out of combat space | the tier-3 physics tech Veil Drives, after Corridor Stabilisation | frigate to capital | 1.2867 / 0.9208 |
| **Precursor** (exotic) | unique systems no tech reaches | not buildable: derelicts in a fifth of looted deep caches | frigate to super-capital | 0.6031 / 0.8933 |
| **Automata** (exotic) | the deep faction's hulls | not buildable: derelicts from caches; capture by Boarding planned | frigate to capital | 1.5189 / 1.8212 (a capital takes 1.1364) |

The class coverage and the dealt/taken multipliers are `lineages[]` in `data/content/hulls.json`; the multipliers are the resolver's per-lineage levers (`07 D72`), last fitted in HB1 (2026-12-17). They exist to make the fast resolver agree with the tactical engine and are not bonuses in a played battle. A derelict exotic hull joins the looting fleet at half hull (`07 D71`). Each lineage has a colour shown on the ship's core (`07 D71`).

**Pirate conversions.** Pirates field Mk II conversions of core hulls with extra mounts and built-in d-mods (`13 §3`); the catalogue's raider hull is the Brigand Mk II.

**Civic and species flavour.** Civics and species traits add modifier rows to lineages; no hull is species-locked (`13 §3`). Built rows (`07 D71`), applied to an empire's design stats and to its ship builds' daily draws:

| Civic | Effect |
|---|---|
| Martial Code | Forge builds 10% cheaper |
| Merchant Republic | Line builds 5% cheaper |
| Technocracy | Lumen +5% shields |

Hulls are drawn as 3D models in battle, in the Fleets view, in the designer and in flight (2026-12-15; `docs/31`), and warships in the system view (2026-12-22; `docs/41`), where the player's own fleets show up to four of their ships (2026-12-23): 18 models, three styles for each of the six classes (`07 D311`, `D312`), with the design's own look and paint, and a part standing on each mount for the weapon fitted there. No named hull has a model of its own. G2's sprites (`05 G2`) stay for the map, and stand in on the web until the models have loaded.

### The catalogue

H1 built 94 hulls (`05 H1`): 64 military, 12 fighters, 16 support and civilian, and 2 deep encounters (the Brigand Mk II raider and the Void Leviathan). `hulls.json` now holds 98: two super-heavy wings (Lumenwisp and Slagmaw) and two precursor-site guardians, the Crossing Warden and the Foundry Sentinel, whose names are still marked as placeholders. By the file's `role` that is 63 military, 14 fighters, 16 civilian and 5 pirate; the Cogwarden, counted as the seventeenth destroyer below, carries the pirate role. All names are original (`07 D71`). The twelve pre-H1 hulls keep their ids and indices and take new names: corvette Bannerwick, destroyer Halyard, cruiser Lodestar, battleship Grandmarch, automaton Cogwarden (`07 D69`).

`13 §4` asked for 16 / 15 / 13 / 10 / 4 per class, which sums to 58, not 64; the build makes 64 as **18 frigates, 17 destroyers, 14 cruisers, 11 capitals and 4 super-capitals**, of which 6 Veil, 6 Precursor and 6 Automata (`07 D71`).

Military hulls by class and lineage (display names from `data/content/strings/en.json`):

| Class | Forge | Line | Lumen | Veil | Precursor | Automata |
|---|---|---|---|---|---|---|
| Frigate (18) | Rivetjaw, Cinderling, Slagbiter, Anvilkin | Bannerwick, Tidewarden, Quillon, Gallowglass, Keelrunner | Glasswing, Prismfin, Sunthread, Lanternmoth | Hushwing, Duskglass | Firstlight | Cogling, Rustwasp |
| Destroyer (17) | Slagwall, Pitforge, Breakwater, Cindermaul | Halyard, Warrantor, Keelmark, Morrowgard | Shimmerline, Aureole, Flarewing, Beamglass | Nightveil, Gloamskiff | Oldcrown | Gearmantis, Cogwarden |
| Cruiser (14) | Smeltmaster, Crucible, Ingotreach, Pyreholt | Lodestar, Constancy, Ironwake | Prismata, Halobright, Glintcrown | Umbravault | Firstwatch, Elderwatch | Cogcathedral |
| Capital (11) | Mountainforge, Anvilthrone, Cinderhall | Grandmarch, Sovereignty, Steadhold | Sunvault, Dawnspire | Eclipsehold | Eldermonarch | Cogmonolith |
| Super-capital (4) | Worldanvil | Concordance | Lightmother | — | Eldest | — |

Fighter wings (14, role `fighter`, carried in bays, not buildable alone): Dartfly, Needlejack, Pikebolt (Line); Whipsting, Emberbee, Burrfly, Slagmaw (Forge); Sparkmoth, Glowmite, Thornseed, Lumenwisp (Lumen); Wraithlet (Veil); Eldermote (Precursor); Cogspark (Automata).

Support and civilian hulls (16): Science Ship, Construction Ship, Colony Ship, Light Freighter, Freighter, Heavy Freighter, Light Tanker, Tanker, Heavy Tanker, Troop Transport, Passenger Liner, Salvage Ship, Explorer, Tug, Repair Ship and Supply Ship. They carry plain job names since 2026-12-22 (the owner: "Plain job names"; `docs/DESIGN.md` has the names they had before). The light and heavy freighters, the three tankers, the liner, salvage ship, explorer, tug, repair ship and supply ship are new in H1 (`07 D71`). The Passenger Liner and the Salvage Ship have no job in the sim, so since 2026-12-21 no yard builds them and neither the build list nor the designer shows them (the owner: "Remove them from build list, scope jobs for them"; `docs/40` has the jobs). A save that has one keeps it.

**Balance.** The owner's target since 2026-12-25 (`07 D350`): in the middle of its tiers, ten ships of any warship hull match 8 to 12 of its class's standard ship, and at no tier fewer than 7 or more than 14. `tools calibrate` counts it tier by tier, both sides fitted automatically with the parts and ship technologies of that tier, in open space with full commanders. 26 of the 58 hulls miss it today; their strengths are the next step.

Before that, a hull was judged by its share of wins at equal numbers, with every component open. In H1 two passes moved 47 hulls and brought them all inside (`07 D71`, `05 H1`). The combat rework undid that, and **HB1** (merged 2026-12-17, the owner's "Fix by cause") put it back: carriers pick their strongest wing, the two new wings take tier-1 guns, and 30 hulls have their own durability factor of 0.825 to 3.0 on hull, armour and shields together, already in their rows. The owner widened the band's top to 85% for precursor hulls. Two hulls were outside it then (`00-status.md`); the count by tier found many more.

`01 §10.1` prints the four Line reference hulls and the common civilian hulls; every other hull's numbers are its `hulls.json` row.

### Hull schema

A hull row holds (`13 §4`, `05 H1`): size class, lineage, role, tech unlock and the yard class needed; ordnance points; mounts (size S/M/L × type); hangar bays; one ship system; built-in hull mods; hull, armour sectors, shields and capacitor; speed and turn rate; logistics (fuel per jump, cargo, crew minimum and maximum, supply use); readiness; and a composition cost used only by the AI and auto-design, never a deployment limit.

### Mounts, ordnance points and fitting

**One layout for designs and fitted ships** (`07 D69`). A design is `fit: [u8; 24]`: slots 0–15 are its mounts in the hull's order (a weapon, or a fighter wing on a bay), slots 16–23 are eight hull mods; `u8::MAX` is empty. The persona's per-ship fitting reads the same 24 bytes.

**Mounts** are a size (S, M, L) and a type: kinetic, energy, missile, hybrid (kinetic or energy), universal, a bay (`B`, wings only) or a spinal (`X`, spinal weapons only: one on each capital, two on the Worldanvil and the Eldest, one on the other super-capitals). A weapon fits a mount of its size or larger and of its type (`07 D69`).

**Ordnance points (OP)** (`07 D69`):

| Item | OP |
|---|---|
| Weapon, S / M / L / X | 5 (a few 4) / 10 / 20 / 40 |
| Fighter wing | its own OP (8–16 in `hulls.json`) |
| Escort clamp, M / L | 10 / 20 |
| Hull mod | its base OP × the class's `opScale` (frigate 1, destroyer 2, cruiser 3, capital 5, super-capital 8) |
| Built-in hull mod | free |
| Unspent OP | becomes capacitor at `capPerOp` = 6 shields per point |

`datacheck` checks every hull's auto-design against its budget, over every component and over the starting set; `DesignCreate` refuses a design over budget (reason `Power`). Civilian and support hulls carry no OP and are unfitted (`07 D69`).

**Components** (`data/content/weapons.json`, 121 rows, and `hulls.json`, 56):

| Kind | Count | Rows |
|---|---|---|
| Weapons | 121 | 16 classes over tiers 1–7 (ballistic, rail, beam, plasma, missile, torpedo, point defence, flak, ion, disruptor, arc, siege, spinal, phase, nanite, harmonic); 7 are known at the start, 97 open with ordinary techs and 17 with a tech that has to be found (marked `salvage` or `capture` in the file) |
| Fighter wings | 14 | one per fighter hull |
| Hull mods | 37 | base OP 0–4; three are d-mods, flagged `dmod` and refused in a design (`07 D69`); four are counters to statuses (CW2) |
| Combat computers | 3 | picket, line, artillery |
| Escort clamps | 2 | M and L mounts (`07 D288`) |

Since CW1 (merged 2026-11-30) each weapon carries a damage type in place of its penetration values: kinetic ×1.5 against shields and ×0.6 against armour, energy the reverse, explosive ×1 / ×1, and dual weapons half kinetic and half energy; a few carry `pierce` (`07 D298`). Each weapon has a range band, damage, cooldown in days, accuracy and tracking. CW3 and CW4 (2026-12-04) replaced M8's 12 weapons with this roster; see [combat.md](Design-Combat).

**The computer stays the hull's**, set by its role, with no computer slot (`07 D69`). In the resolver the computer type picks targets (smallest, largest, nearest); since CW7 the range a ship closes to is its doctrine's or its officer's (`01 §10.3`).

### Ship systems

Ship systems are data: 32 systems over 8 kinds, one per hull, shared across hulls, each with power, seconds and cooldown. The tactical engine runs them; the AI triggers each kind on its own condition, and a pilot triggers it with F (`07 D69`).

| Kind | Systems in `hulls.json` |
|---|---|
| burn | Sprint Coil, Lunge Drive, Surge Vanes, Comet Kick |
| damper | Brace Field, Kinetic Sponge, Stone Skin, Bulkhead Lattice |
| overdrive | Breech Rush, Hot Loader, Volley Fervour, Gunlock Surge |
| phase | Veilstep, Ghostfold, Umbral Slip, Fade Gate |
| flare | Chaff Bloom, Glint Swarm, Decoy Fan, Mirror Spray |
| uplink | Spotter Net, Range Sextant, Longsight Mast, Plotting Choir |
| repair | Mender Swarm, Weld Choir, Scab Foam, Patchwork Drones |
| capacitor | Charge Well, Static Bank, Arc Reservoir, Flux Flush |

(System names are the `systems[]` ids in `data/content/hulls.json`, title-cased.)

### Designer and auto-design

A design is a hull plus its fit within the OP budget (`07 D69`). **Auto-design** is the default: it generates a sensible design for each hull when new components are researched (`01 §10.1`). A role whose best gun on a mount scores under 70% of the best that fits there is left out on it (`07 D350`). The player may make designs in the ship designer (`05 H1`), whose larger view shows the ship over the whole console (2026-12-21).

**In-place refits** (CW5a, merged 2026-12-05, save 75; `docs/24 §5.4`). A design names its successor. A ship on a replaced design refits where its fleet stops at an own yard: a construction that takes a yard slot, a fifth of the hull's build days and the share of its bill its changed slots take. The owner of a design can turn this off on its card (`DesignUpgrade`). On loading a version-14 save every design is refitted by auto-design from what its empire knows (`07 D69`).

### The persona's fleet: per-ship fitting

Only the persona's personal fleet gets per-ship state (`07 D44`, `01 §19.1`):

- **Refit** (`Captain::Refit`) gives a ship its own design row, at a starbase the persona's empire owns or where it is trusted; its d-mods stay; the fit passes the design rules with the components the persona's empire or the yard's owner knows; its OP less the s-modded hull mods must fit the hull (`07 D135`).
- **s-mods.** A story point builds a hull mod into a ship, its OP off the budget (`07 D134`).
- **d-mods** are lasting damage carried by salvaged or badly repaired hulls (`01 §19.1`). A refit keeps them. `01 §19.2` has the Damage Control skill remove one at a starbase for alloys and Boarding leave fewer on salvaged hulls; neither is built. As built Damage Control's ranks mend the personal fleet 25 / 50 / 75% faster (`persona.json`).
- **Templates** (`Captain::Template`) make a ship's fit an empire design with its d-mods cleared and no s-mods, which the empire's yards build like any design (`07 D135`).
- **Officers** (M12b): a leader class `officer`, assigned to a ship of the personal fleet, with two traits that add skill. There are 2 slots plus `persona.officers` (Coordination ranks, the neural link implant). Each officer's skill adds 2% to the personal fleet's damage, spread over its ships. A lost ship frees its officer; a companion officer whose loyalty reaches 0 leaves and takes their ship (`07 D140`).
- **Size cap.** The personal fleet holds at most `4 + renown / 50` ships; merges past it are refused (`07 D134`, `01 §19.2`).

### Capital complements (H2)

The owner's direction of 2026-11-24 (`07 D288`): bias the AI toward large capital ships; from the mid game, corvettes (the 18 military frigates) ride inside capitals as escorts instead of separate ships; the persona's fleet and live battles are unchanged; the goal is far fewer ship rows in big wars, against AI corvette spam. Her model is Starsector's carriers and fighter wings. "Carriers over battleships" is a fitting choice on the same capital hulls, not a class. She made ten calls the same day (`07 D288 §1`). The milestone `05 H2` was split into H2a to H2e (`05 H2`).

**Built (H2a 2026-11-30, H2b and H2c 2026-12-01, save 59; H2d and H2e-1 2026-12-17, save 91):**

| Rule | As built | Source |
|---|---|---|
| Escort clamps | Component kind `escort`: `escort_clamp` (M mount, 1 frigate, 10 OP) and `escort_clamp_heavy` (L mount, 2 frigates, 20 OP), sharing the fit's OP budget with weapons | `07 D288 §10` |
| Escort cap | cruiser 2, capital 6, super-capital 12 (`escortCap`); a design over it is refused | `07 D288 §1` call 3, `§10` |
| State | `Ships::esc` (12 health bytes), `Designs::escort`, `Fleets::escorts`, `Ships::refit` | `07 D288 §10`, `§12` |
| Terms | a live escort adds its design's power × its health share, its hull's credit and fuel upkeep and tank, half a ship to the docking booking, and a whole ship to patrol strength | `07 D288 §10` |
| The switch | the tech Integrated Escorts (engineering tier 3, after nanocomposites) unlocks the clamps; the AI's auto-design fills `escortShare` (0.3–0.6 by personality) of the cap; the player's auto-design fills half (`rules.escorts.share`) | `07 D288 §12` |
| Conversion | on the research's tick: pickets kept (up to 3 per region), other military frigates fold into free clamps, the overflow retires for 0.5 × its hull's bill at base prices, the rest fly to a carrier within 4 cells or wait as reserves at the nearest own starbase; previewed in the tech's tooltip and reported in one notice | `07 D288 §12` |
| A carrier dies | its escorts fight on as frigates; at the battle's end they regroup into free clamps or fly on as above | `07 D288 §11`, `§12` |
| Refills | docked at an own yard that builds the escort hull, every empty clamp refills at the hull's build days; elsewhere in supply, one escort per 90 days from the fleet's support stock | `07 D288 §12` |
| Pickets | after the switch a new military frigate is a picket on patrol stance, capped per region (`Reason::Cap`) | `07 D288 §12` |
| In battle | see [combat.md](Design-Combat) (escorts worn down before the hull; real frigates in live battles) | `07 D288 §11` |
| The AI's navy (H2d) | saves for cruisers and larger instead of falling back to a smaller hull; aims for at most `1 + navy power / (8 × its best capital design's)` fleets and sends its weakest idle fleet to join its strongest, one a plan; orders pickets up to 3 a region; sends a fleet with free clamps to collect frigates waiting within 4 cells. In the judged runs AI fleets fell 30% at year 100 and 21% at year 300 | `07 D288 §5`; `00-status.md` 2026-12-17 |
| The player's designs (H2e-1) | a design with clamps carries an escort design: the auto-pick (the empire's strongest frigate design, of the hull's lineage if it has one), or one of its own frigate designs. Older saves' clamped designs take the pick on load | `07 D288 §13` |

Pirates keep their small hulls. The persona's fleet is exempt from the conversion and keeps frigates as real ships (`07 D288 §1` calls 7 and 8). In H2c's runs few AI empires had Integrated Escorts by year 100 (the year-100 leader held it on 1 of 16 seeds; `07 D288 §12`).

**Not built:**
- **H2e-2, the panels** (built 2026-12-24, `07 D288 §14`): the Designer's Escorts row picks the frigate design and counts the clamps; the Designer's Power counts the escorts; a fleet's card has "Escorts N of M" with every carrier and what it waits for on hover; a starbase's panel counts the escorts in reserve.
- Also left from H2c: escort health repair, Mk II pirate cruisers leading pirate fleets from galactic Era III, keeping pickets to own space, the per-ship list behind the conversion notice.
- **Stacked squadrons** wait until after H2 and a measurement of real AI navies (`07 D288 §1` call 10).

### Fleet hierarchy

Ship → squadron → task group → fleet → navy (`07 D70`, `13 §5`). The hierarchy is **computed from a fleet's ships, not stored** (`military::groups`, `07 D72`):

| Level | Rule (`07 D72`, `13 §5`) |
|---|---|
| Squadron | the fleet's ships in id order, grouped by class and lineage, up to `squad` (20) each |
| Task group | led by a commander; holds up to `2 + coordination` squadrons; task group `g` takes squadrons from `g × (2 + coordination)` onward |
| Support group | task group 7, holding the fleet's support and civilian ships |
| Fleet | led by an admiral; holds up to `2 + admiral level / 3` combat task groups |
| Navy | the empire's whole fleet; its size set by fleet capacity |

`rules.command` in `hulls.json` fixes coordination at 0 and admiral level at 3 for every fleet, so a fleet holds 3 task groups of 2 squadrons (`07 D72`). That was a stand-in until M11's leaders; M11 is built and no leader feeds these values yet (`military::groups`). A merge or rejoin past the cap is refused (`Cap`). Fleets move and fight as one (`13 §5`).

**Detach and rejoin** (`07 D72`). A stopped fleet's task group leaves as its own fleet with its share of fuel and stock, keeps its parent, and takes the group's doctrine as its own. It rejoins its parent when both stand in the same system, within the cap. Merge, split and reinforce are commands from M8 (`05 M8`).

### Doctrine

Doctrine is a packed `u32` per fleet plus eight task-group overrides (`fleets.doctrine`); a task group without an override takes the fleet's (`07 D72`).

| Setting | Values (`07 D72`) |
|---|---|
| Engagement range | standard keeps the officer's; close closes to 45% of the longest weapon's range; long holds at 95% |
| Retreat | a hull share, which raises the side's withdrawal threshold |
| Formation | a squadron's formation in a large action (line, wedge, screen, englobe) |

The **stance** stays the fleet's (`01 §10.2`): aggressive, patrol, evasive, passive, blockade, and `raid` (pirate fleets only). Patrol is aggressive toward pirates and toward empires its owner is at war with, passive otherwise.

### Support ships

Support ships sail in the support group and draw stock loaded at a docked market, so nothing teleports (`13 §5`, `07 D72`):

| Ship | Effect (`07 D72`) |
|---|---|
| Light Tanker / Tanker / Heavy Tanker | add 40 / 100 / 250 to the fleet's tank |
| Repair Ship | holds 200 stock (alloys); mends 1% of hull a day outside a dock, drawing alloys at the starbase repair rate |
| Supply Ship | holds 200 stock (goods); keeps the fleet in supply anywhere, drawing 0.1 goods per ship a day, so readiness recovers; with its stock spent the fleet is out of supply |

| Tug | pulls 8 hull sizes (one capital, two cruisers): the slowest ships go in tow and move at the tug's 90; 3 fuel a jump. Unlocked by Asteroid Tugs |
| Explorer | the fleet sees 1 jump past its best sensor, takes 0.7 of the deep's wear, readiness loss, storm damage and incidents, and surveys at half a science ship's pace; no anomalies or ruins. Unlocked by Deep Space Telemetry |
| Salvage Ship | where its side holds the field, lost ships leave 45% of their alloys instead of 30%; takes wreckage aboard after a battle and wherever its fleet stops (hold 80); one time in four raises the largest warship lost, up to a capital, for twice its wreckage in alloys: a quarter of its hull and no crew. Unlocked by Cargo Haulers |

The Tug and the Explorer are SP1's (`07 D324`, docs/40), the Salvage Ship SP2's (`07 D342`). The Fleets screen shows a tile for each, with its figures on hover (`Query::Jobs`), and marks a raised ship. A battle's result card gives the chance to raise a ship and its terms before the result is sent. The Passenger Liner has no job yet; `docs/40` scopes it.

**The lead ship** is a fleet's heaviest warship, by class and then by hull, or its first ship when it has none. In the persona's fleet it is the persona's own ship, if that is a warship (`07 D330`). It decides whether the fleet counts as a war fleet, what it does by itself and how the fleet looks on the map. Reinforce orders the design the fleet has most warships of, the heavier on a tie. On an order, any ship's job counts: a warship-led fleet with a science ship aboard surveys (SP1).

On a hyperspace route, repair stock halves hull wear and supply stock halves readiness attrition (`07 D72`). A fleet halted in hyperspace (an intercept, an ambush, a deep group, a cancelled move) has its supply re-checked where it stops; a tender with stock still keeps it supplied (`07 D191`).

### Movement

Fleets cross hyperspace on routes planned at departure at the slowest ship's speed (a ship in tow moves at the tug's), after a 3-day jump windup at the system edge; within a system, moving between a body, the starbase and the edge takes `1 + |orbit_a − orbit_b|` days and no fuel (`01 §10.2`). Routes, intercepts and depth are on [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace); flying a fleet by hand is on [flight-view.md](Design-Flight-view).

**Sailing with a freighter** (43; track ST, 2026-12-23): `Command::FleetEscort` sends a fleet (`ORDER_ESCORT`) to a freighter that waits in port (`ORDER_CONVOY`). `explore::set_off` starts both on the same day, and `hyper::share` gives the freighter a copy of the escort's course at the slower one's speed. `hyper::halt` stops both. The map rings the freighter's port and draws its course dashed. The escort contract gives the order, from its **Sail With It** key on the Contracts card (`sim::convoy`).

### Fuel

| Rule | Value (`01 §10.2`, `data/content/hulls.json`) |
|---|---|
| Tank | `10 × Σ fuelPerJump` (`tankJumps` 10), starts full, plus tankers |
| Burn | `Σ fuelPerJump / 5` per hyperspace day, × `1 + storm` and the depth factor |
| Operational burns (D290b) | a departure 0.25 × `fuelPerJump`, an emergency jump 1 ×, a battle day 0.05 ×; pirates take none of these (`07 D290 §15`, `D299`) |
| Fuel upkeep | drawn from the tank daily at 1/30 of the per-30-day figure |
| Docked top-up | every day in a system with a friendly market holding fuel stock, from that stock |
| Short route | the route beyond the fleet's fuel at departure runs at 25% speed; a fleet that departs dry crawls the whole route (`07 D46`) |
| Empty tank | −2 readiness per day |

**Fuel tiers** (E1, `07 D73`, `07 D57`). A tank holds units by tier, and a fleet burns its preferred tier first, then down the tiers, then up (`FleetFuel` sets the preference; new fleets prefer refined).

| Tier | Commodity | Units per refined unit of range | Effects of burning it |
|---|---|---|---|
| Crude | crude fuel | 1.5 | speed −15%; readiness recovery in supply −50%; engines −10% in battle |
| Refined | fuel | 1 | baseline |
| Battery | charged cells | 4 | speed +15%; shield regeneration +20% |
| Exotic | exotic fuel | 0.5 | speed +10%; damage, engines and regeneration +10% |

The Logistics skill cuts the personal fleet's fuel by 10 / 20 / 30% (`hyper.burn`, `07 D134`). Since D290b, `hyper.burn` (the fuel techs) cuts every fleet's use, upkeep and burns alike (`07 D290 §15`).

### Gas as a limit on navies (D299)

D290 merged with fuel never binding: the median Era IV empire fielded 89 capitals, held by credits and components (`07 D299`). The owner's call (2026-11-28) was **both** of two levers: a moderate upkeep tightening, so that about the top third of empires' navies meet their gas supply by Era IV while the median stays about 90–150 capitals, and Starsector-style operational burn, so that moving, jumping and fighting cost fuel on top of upkeep (`07 D299`). It was built on track C as D290b, merged 2026-11-29 (save v53), and D290c, merged 2026-11-30 (`00-status.md`):

| Rule | As built | Source |
|---|---|---|
| Fuel upkeep | military capital 2.5 and super-capital 5.5 fuel per 30 days (D290 had set 2 and 4.5) | `07 D290 §15` |
| Refiners | output ×1.5: refiner 3.75 fuel, Catalytic Refinery 5.25, Fuel Synthesizer 1.5 | `07 D290 §15` |
| Burns | the operational burns in the fuel table above | `07 D290 §15` |
| The AI's forecast | fuel and gas are budget commodities; a warship's price draws its fuel (upkeep × 1.25), and a build short of it is refused "short of fuel" | `07 D290 §15` |
| The AI's fuel calls | an undocked fleet under a quarter of its tank docks to refuel; an attack or patrol first refuels when its tank is under the one-way reach to its target | `07 D290 §15` |
| Minimum defence (D290c) | an empire whose markets make no fuel is not refused a warship for fuel while its navy is under 0.5 of its threat floor, and buys fuel at the yard when it cannot make it | `07 D299` |

The final census (seed 1, 275 years) put Era IV capitals at a median 156 at y275 (low 24, high 357); the top third's fuel forecast reaches zero at y125 and the middle third's at y200, and "short of fuel" refuses hulls from y175 (`07 D290 §15`).

### Supply and readiness

A fleet is **in supply** within the supply range of a friendly starbase whose market holds fuel (range by starbase size, 1–6 jumps of 2 cells each), or anywhere with a stocked Supply Ship (`01 §10.2`, `§10.4`, `07 D72`).

| State | Effect (`01 §10.2`) |
|---|---|
| In supply | readiness +10 per 30 days, to 100 |
| Docked at a starbase | repair at the size's rate (1.5–5% a day) paid in alloys from its market (1 alloy per 100 points); refuel from its fuel stock |
| Out of supply | no refuel, no repair, readiness −5 per 30 days |
| Empire in debt | no recovery in supply, and readiness −5 per 30 days more: −5 in supply, −10 out of it (`07 D326`) |
| Kept ready at a foreign port (the persona's own fleet, for pay; `01 §19`) | as in supply, and burning no fuel; its empire's debt does not touch it |
| Deep space, above depth 2 | per day, per cell of depth: readiness −0.5, fuel +10%, hull 0.1% (`07 D45`) |

Readiness sets battle performance: in the tactical engine, rate of fire × `0.25 + 0.75 × readiness` and accuracy × `0.5 + 0.5 × readiness` (`07 D65`); in the resolver, damage × `readiness / 100` (`01 §10.3`). Each minute of a tactical battle costs every fleet 2 readiness (`07 D66`). A fleet at readiness 0 starts no fight (`05 M8`).

### Fleet capacity and upkeep

Fleet capacity is per starbase (`07 D290 §12`, the owner's call; `01 §10.4`): each starbase supports its size's docking (×3.5: 7 … 56), and the capital's starbase also `fleetCap` 16 with the empire's fleet-capacity rows. A military fleet is supported by the own starbase it is docked at, else by its home (set with `FleetHome` in the fleet manager; a new ship's fleet takes its yard). Past a starbase's capacity its fleets pay ship upkeep +2% a ship over (`overCap`, weighted by ships across the empire), repair at capacity / load and fight at readiness × max(`overFloor` 0.5, capacity / load); there is no hard stop. The fleet manager's support line shows the base's load against its capacity with the penalties on hover. An H2 escort counts as half a ship in a starbase's load (`07 D290 §12`, `D288 §10`). The Coordination skill adds +2 / 4 / 6 empire fleet capacity, and its elite rank exempts the personal fleet from the over-capacity upkeep (`01 §19.2`). Upkeep per hull is credits and fuel per 30 days (`01 §10.1`). D290 cut military upkeep for the player and the AI alike (`07 D290 §12` call 2, `§14`), D299 raised capital and super-capital fuel again (above), and CR1 split the credits into the hull's maintenance and its crew's wages (`07 D320`). Maintenance is now 1 / 1.9 / 2.5 / 2.5 / 3.5 credits for a Line frigate / destroyer / cruiser / capital / super-capital; wages add 0.0001 credits a head.

### Crew (CR1–CR6, `07 D320`, `docs/32`)

Built and merged 2026-12-13 (CR1–CR5, save 84) and 2026-12-15 (CR6 with the AI's side, save 87). Crew sits beside docking and does not replace it (the owner, 2026-12-09): docking counts hulls and says where ships can be based, fuel says how far and how long, crew counts people and says how big the ships can be and how fast a navy recovers its losses.

- **Baselines (the owner's, 2026-12-09):** corvette 40, other frigates 200, destroyer 1,550, cruiser 5,450, capital 25,000, super-capital 125,000; Forge hulls 15% more, Lumen 10% less, Automata none. A design's fit and its empire's techs change them (a wing or Weldline Crews adds, Automated Systems cuts); the fleet manager shows the stack.
- **Where crew comes from:** an empire-wide trained stock. Each colony's capital building trains 150 a month per administrator, the Naval Academy 2,000 (two instructors) and the War College 6,000 (six; "Colleges train more", the owner, 2026-12-09), each soldier 50 and each starbase crew job 60, raised by up to half by unused administrative capacity. The stock fills to an **establishment** of training a month × `term` (60 months), and a reserve at half pay holds `reserveMonths` (4) of training at most.
- **Hiring at starbases:** contract crew stand outside the establishment, for a fee (`hireFee`) and 1.5 times the wage, limited by the starbase's pops. It is a free company's only route.
- **Wages:** crew are paid in credits each day; the wage takes over part of a warship's credit upkeep, so credits are not a fourth separate limit.
- **Short of crew:** the hull is still built. An undermanned fleet fights at its manning, and under the skeleton share (half) it cannot fight. There is no hard stop, as with docking. Crews lost in battle are refilled from the reserve, faster when docked.
- **The game's length (GP4, 2026-12-15, the owner's "Train at real speed"):** crews train, and keep their heads, at the same speed at every game length; `base`, `term`, `planMonths` and `reserveMonths` are not scaled (`data/pace.json`). Warships' costs and build days are not scaled either.
- **The AI** budgets crew with its navy, and builds schools when its plan is short of crew. On Medium the median AI empire fields about a third fewer capitals at year 100 than before crew (17.56 against 25.88 on seeds 17 to 32); the owner accepted that on 2026-12-09 ("Accept, go to gate").
- **CR6's four military great works** are on the [Megastructures](Design-Megastructures#cr6s-military-works-07-d320) page.
- **RTS and TB:** the same in both. Training, wages and refills resolve every tick at 1/30 of the monthly figures; nothing is per ship per tick.

Not built: veterancy, AI mercenary companies. Known gaps: crew in service does not fall when the establishment does; the AI never replaces a building for a school; auto-design gives Automated Systems no weight; crew alerts name no fleet.

### Fleet power

Fleet power, shown in the UI and used by the AI and pirates, is `Σ (dps × ehp)^0.5` over ships, where dps = Σ damage / cooldown and ehp = hull + armour + shields, kept per fleet incrementally (`01 §10.3`, `05 M8`).

### The AI's navy

An AI empire that makes no components buys them at the yard within the governor's reserve and builds a warship from the bill on hand, but only at war or with its navy under half its target power, so losses are replaced (`07 D116`). Its war orders send the strongest idle fleet against the enemy system nearest its capital once its power is twice what stands there (`07 D116`; see [ai-and-victory.md](Design-Ai-and-victory)).

**The navy scale-up (D290, built, merged 2026-11-28).** The owner's target (2026-11-25): "I'd expect hundreds of capital ships per empire at late game", read by the spec session as hundreds of capitals per major AI empire by the late game on Huge (`07 D290`). Her four calls (`07 D290 §12`) and the build (`§14`, save v52):

| Rule | As built | Source |
|---|---|---|
| Navy budget | income × 6 / 12 / 20 / 26% by era × the personality's `navy` (Expansionist 0.9, Industrialist 1.0, Militarist 1.4, Trader and Scholar 0.8) × 1.5 at war, plus a term for credits hoarded above the reserve; the threat floor stays | `07 D290 §12` call 1, `§14` |
| Mix | slots by class: capital 60%, cruiser 25%, destroyer 10%, frigate 5%; from era 3, one capital slot in 8 (Militarist 5) is a super-capital | `07 D290 §14`, `ai.json` `navy` |
| "Major" | the top third of AI empires by income | `07 D290 §12` call 4 |
| Throughput | each yard with a free ship slot takes one warship a plan; components are a forecast commodity of the budget (drawn from Era IV) | `07 D290 §14` |
| Capacity | the owner's per-starbase rule (above); the AI rehomes fleets from overflowing bases, splits fleets too large for any room, orders a docking upgrade when its free capacity runs short, and orders no warship while docking is full | `07 D290 §14` |
| Retirement | in debt, with navy upkeep over budget, it retires its weakest idle warships (`Command::FleetRetire`, no refund) | `07 D290 §14` |

Since H2d (2026-12-17) the AI saves for a cruiser or larger rather than building the small hull it can afford, and gathers its fleets (see "Capital complements" above). It also keeps a crew budget: a warship it cannot man is refused, and it orders schools and naval works for what its navy lacks (CR3, CR6b).

D290's final census (seed 1, 275 years) put Era IV capitals at a median 89 (low 12, high 304); D290b's gas rules moved that to 156 (`07 D290 §14`, `§15`). Both predate crews and H2d. The four balance boxes of `07 D290 §8` are not built; they are census lines (`07 D290 §14`).

### RTS and TB

Designs, refits, merges, splits, doctrine, detach and rejoin are commands that apply on the next tick or turn in both clocks (`05 H1`, `05 M8`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| In-place refits | A design names its successor; ships on a replaced design refit when their fleet stops at an own yard, holding a yard slot only; the AI-plan cost line re-based for the larger world refits make, and AI-cost judges compare on one shared saved world | 2026-12-05 | `docs/24 §5.4`, the owner (19:27 ET) |
| Stuck orders | An unarmed fleet intercepted drops its order (unreachable) instead of resuming into the same intercept; a founding fails other fleets' colonise orders on its target; each failure is an event said in the feed in plain words | 2026-12-05 | `DESIGN.md` 2026-12-05, track T |
| Ship identity | Named hulls carry identity; six general classes carry the rules, after Starsector | 2026-11-13 | `07 D70` |
| Size classes | Six for now, to be tweaked | 2026-11-13 | `07 D70` |
| Lineages | Three core (Forge, Line, Lumen) and three exotic (Veil, Precursor, Automata), plus species and civics flavour; the names are spec-session proposals | 2026-11-13 | `07 D70` |
| Hull count | 60+; built as 64 military, 12 fighters, 16 support (18 / 17 / 14 / 11 / 4 per class, replacing `13 §4`'s 58-sum counts) | 2026-11-13 | `07 D70`, `D71` |
| Fleet structure | A layered hierarchy with doctrine and support ships, computed rather than stored | 2026-11-13 | `07 D70`, `D72` |
| Commanders | 1 for a cruiser, 2 for a capital, 3 for a super-capital | 2026-11-13 | `07 D70` |
| Fitting layout | One 24-byte fit (16 mounts, 8 mods) for designs and the persona's fitted ships; OP replaces `01 §10.1`'s power budget | 2026-11-13 | `07 D69` |
| Fitting scope | Per-ship fitting only on the personal fleet; templates carry fits to the navy | 2026-11-12 | `07 D44`, `D135` |
| Exotic sources | Veil by tech; Precursor and Automata from cache derelicts until Boarding | 2026-11-13 | `07 D71` |
| Fuel tiers | Four tiers with a preferred fuel and fallback; fuel as a real bottleneck for fleets | 2026-11-13 | `07 D73`, `D57` |
| Calibration | The owner accepted H1's reached resolver calibration ("accept and hold"), enforced at 26 / 26; tightened to 23 / 22 with CW8 | 2026-11-13; 2026-12-15 | `07 D72`; `docs/24` |
| Hull balance (HB1) | Fix by cause; the band's top widened to 85%; two hulls outside it accepted | 2026-12-16 | `00-status.md` 2026-12-17 |
| How far apart hulls may be | Ten ships match 8 to 12 of the class's standard ship, 7 to 14 at any one tier; replaces the band | 2026-12-25 | `07 D350` |
| Automatic fitting | A role with only a weak gun for a mount (under 70% of the best) is left out there | 2026-12-25 | `07 D350` |
| Escorts on the player's designs | An escort design per design, the auto-pick by default; older saves filled on load; the panels parked, then built on 2026-12-24 | 2026-12-17 | `07 D288 §13`, `§14` |
| Crew trains at real speed | Not scaled by the game's length | 2026-12-15 | GP4, `data/pace.json` |
| Officers per ship | Built in M12b with the companions (deferred from M12a) | 2026-11-16 | `07 D135`, `D140` |
| Capital complements | Corvettes ride as escorts in capitals from the mid-game tech Integrated Escorts; caps 2 / 6 / 12; conversion at once with the overflow refunded; the owner's carrier-death rule; Starsector's damage and rebuild; pirates and pickets keep small hulls; the persona exempt; AI consolidation; stacked squadrons later | 2026-11-24 | `07 D288` |
| AI navy scale-up | Navy share 6 / 12 / 20 / 26% of income by era; capital, super-capital and cruiser upkeep cut for everyone; fleet capacity per starbase (her own rule); "major" is the top third by income | 2026-11-25 | `07 D290 §12` |
| Gas limits navies | Both a moderate upkeep tightening and operational burn | 2026-11-28 | `07 D299` |

## Not yet built or still open

- **Known gap: what H2c left** (escort repair, Mk II pirate leads): designed (`07 D288`), not built as of 2026-12-24. See "Capital complements (H2)" above.
- **D290's balance boxes** (`07 D290 §8`) are census lines, not built boxes (`07 D290 §14`).
- **Fleet power and readiness.** D290b's census found that fleet power does not read readiness, so a dry fleet scores as a full one and the AI compares it as one; left as is (`07 D290 §15`).
- **Owner review.** The lineage names and the commander counts are spec-session proposals awaiting the owner (DESIGN.md, open questions).
- **Calibration to ±5 / ±10.** The resolver agrees with the tactical engine within 23 points of win rate and 22 of loss share (`CAL_BOUNDS`, CW8), with seven carried matchups (`07 D350`). The full bounds of `11 §2` were not reached; CW9 and CW10 failed their tests and are not in. See [combat.md](Design-Combat).
- **Known gap: capture by Boarding.** Automata hulls were to be captured by Boarding (`13 §3`, `01 §19.2`), but nothing reads the skill's bonus (`persona.capture`), so exotic hulls come only from derelicts. Track C plans it with the specialist ships (`docs/40 §3`).
- **Species flavour rows.** `13 §3`'s example (an aquatic species giving Lumen +5% capacitor) has no built counterpart; only the three civic rows of `07 D71` exist.
- **Command capacity.** `13 §5` says command capacity counts commanders and admirals while fleet capacity counts ships; no built rule for command capacity appears in `07 D72` or `05 H1`.
- **Leaders feeding the hierarchy.** `07 D72` set coordination 0 and admiral level 3 "until M11's leaders"; the fixed values are still the only ones the caps read.
- **Story-point ship recovery.** "Recover a ship lost in a battle" (`01 §19.2`) waits for its system (`07 D134`).
- **Removing a d-mod** other than by a template (`01 §19.2`) is not built.

## Discrepancies noted

- **Two squadron definitions.** `13 §5`: "Squadrons form automatically from ships of one class and lineage, 5–20 strong". `07 D72` (fleet hierarchy): "form squadrons by class and lineage, up to `squad` (20) each". `07 D65` (small tactical action): "By side and hull class in order of battle, 10 ships each" (`tactics.squad` 10). `07 D67` (large action): "Squadrons of up to 20 ships of one class" (`tactics.squadLarge` 20). The sources do not say whether the hierarchy's squadrons and the battle squadrons are meant to be the same groups.
- **An escort's weight in fleet capacity.** `07 D288 §2` calls "an escort counts as half a ship" a spec proposal, not an owner call; `07 D290 §12` and H2a as built (`07 D288 §10`) apply it. No source read records the owner confirming it.

## Sources

- 01 §10.1 Hulls
- 01 §10.2 Movement and logistics
- 01 §10.3 Combat resolution (fleet power)
- 01 §10.4 Starbases (yards, supply range, fleet capacity)
- 01 Game design: §19.1 (the personal fleet), §19.2 (skills)
- 13 §2 Size classes, §3 Lineages, §4 Hulls, systems and fitting, §5 Fleet hierarchy
- 07 Decisions: D38, D44, D45, D46, D57, D65, D69, D70, D71, D72, D73, D116, D134, D135, D140, D191, D288, D290, D299
- 05 Milestones: M8, H1, H2 (H2a–H2e), G2
- 00 Status (M12a, M12b, D290, D290b, D290c, H2a, H2b, H2c merges)
- Daily summary 2026-12-01
- `data/content/ai.json` (`navy`)
- DESIGN.md (pillars "Ships" and "Fleets"; open questions)
- `data/content/hulls.json` (classes, lineages, systems, components, rules) and `data/content/strings/en.json` (hull names)

## Related pages

- [Overview](Overview)
- [combat.md](Design-Combat)
- [starbases.md](Design-Starbases)
- [galaxy-and-hyperspace.md](Design-Galaxy-and-hyperspace)
- [flight-view.md](Design-Flight-view)
- [economy-and-resources.md](Design-Economy-and-resources)
- [factions-and-characters.md](Design-Factions-and-characters)
- [megastructures.md](Design-Megastructures)
- [ground-combat.md](Design-Ground-combat)
- [ai-and-victory.md](Design-Ai-and-victory)
- [modding-and-data.md](Design-Modding-and-data)
