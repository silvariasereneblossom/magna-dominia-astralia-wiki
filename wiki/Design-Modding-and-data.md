# Modding and data

**Status:** built, as of 2026-12-21. Data registries and saves by name in P2 step 1, the mod system and schema validation in P2 step 3, web zip import in M13; the launcher's Mods screen on 2026-12-07; the great works' registry cap raised to 128 in D277 O1 (2026-11-27); species skins as data in U1 (2026-11-28); WebAssembly code mods are designed for 1.0.

All game content (commodities, jobs, buildings, techs, hulls, events, AI weights and the rest) is JSON validated against schemas and interned to dense indices at load, so the engine names almost no content in code. A mod is a folder of JSON that adds, replaces, patches or removes records by id; the merged set is validated as one, and saves record which mods were loaded. The goal, set by the owner, is a game as moddable as its reference games, with less code and no lost function (`07 D49`).

## How it works

### Content as JSON

- Content lives in `data/content/`, one file per kind (`02 §15`, `06`). The files on disk on 2026-12-21: `ai.json`, `battle_fx.json`, `bodies.json`, `bodyplans.json`, `buildings.json`, `colonies.json`, `commodities.json`, `constructions.json`, `districts.json`, `economy.json`, `exploration.json`, `galaxy.json`, `genes.json`, `government.json`, `hulls.json`, `institutions.json`, `jobs.json`, `megastructures.json`, `narrative.json`, `persona.json`, `policies.json`, `species.json`, `starbases.json`, `stars.json`, `strata.json`, `surface.json`, `techs.json`, `tutorial.json`, `weapons.json`, plus the `events/` and `strings/` folders. `institutions.json` replaced `traditions.json` on 2026-12-01, when D282 I1 turned the traditions into twelve institution trees (`07 D282`).
- Presentation data outside `data/content/`: `assets/ui/skins.json`, the species skins (U1, merged 2026-11-28, with a contrast check in `datacheck`; `00-status`), and `assets/models/models.json`, the glTF model manifest that `tools models` checks in the gate (A1, merged 2026-11-28). A mod cannot patch these: `data::mods::layer` takes only the files under `data/content/`.
- `data/pace.json`, beside `data/content/`, gives each time key its class, so a longer game paces it (`07 D322`, `docs/33`). `datacheck` refuses a time key without a class.
- Ids are `snake_case` strings unique within their kind. Cross-references use ids and resolve to indices at load (`06`).
- **All rates in content are per 30 days** (outputs, inputs, upkeep, baskets, decay). The registry divides them by 30 when it builds the daily tables (`06`).
- Every numeric modifier goes through the modifier system with a key from the key registry (`06 §10`). Text lives in `strings/en.json` keyed `kind.id.field`, with placeholders `{planet}`, `{empire}`, `{leader}`, `{n}` (`06 §13`).
- Content is embedded in the binary (`02 §15`).
- `commodities.json` holds 17 commodities (the E1 resource model; see [Economy and resources](Design-Economy-and-resources)).

### Schemas and validation

- `serde` structs with `schemars` derives in the `data` crate are the single source of truth. `tools datacheck` emits `data/schema/*.schema.json`, which give editor autocompletion and serve as the modders' documentation (`03 §7`, `07 D53`).
- **`data::schema`** is a small validator in `data` (about 150 lines) covering only the keywords schemars emits. It runs first in `Content::parse`, so every load is checked the same way: base or modded, native or web, the app, the tests and datacheck. The `jsonschema` crate was rejected because it would have checked datacheck only and pulled a large dependency tree into `tools` (`07 D53`).
- Twenty single-field rules moved from hand-written checks onto `#[schemars(..)]` attributes: weights, build days, speeds and sizes, elasticity, the trade band and days, rings, the surface's ring counts, starbase sizes, survey levels, tech tiers, weapon-slot counts and the stance registry's size. `check` keeps references and cross-field and cross-file rules (`07 D53`).
- **Errors** name the file, the path with the record's id, and the mods that touched the file (`07 D53`).

**What `datacheck` enforces** (`06 §16`, abridged):

| Area | Rule |
|---|---|
| References | unknown modifier keys, unknown ids in any reference, duplicate ids fail |
| Registries | every registry between 1 and its cap; each commodity role on exactly one commodity; one crew job; one `constructions.json` row per construction kind |
| Starting layout | every starting district on an eligible hex, adjacency 0, every district served |
| Techs | every tech reachable from tier 0 |
| Economy | a commodity with a consumer but no producer is an error |
| Events | events without a trigger, options without effects and without `defaultOption`, missing strings fail |
| Stars | a star's light far from the rule for its real luminosity warns (the only warning) |
| AI | exactly five personalities |

### Registries with caps

The hard-coded kinds became data registries (`12 §3`, `07 D50`): commodities, strata, job kinds, construction kinds, building kinds, district kinds, hull classes, fleet stances, modifier keys, deep factions and gear. At load each registry assigns dense indices in load order; the sim uses the indices and content refers by string id. Rules with behaviour attach to kinds through flags in the data (for example a construction kind's `drawsFrom`), not through `match` on a constant.

**Caps** are validation limits checked by `datacheck` (`07 D50`):

| Registry | Cap |
|---|---|
| Commodities | 32 |
| Strata | 8 |
| Jobs | 32 (the fill's job mask is a `u32`) |
| Districts | 16 (a colony kind's district mask is a `u16`) |
| Policies | 16 |
| Buildings | 126 (the hexes' building bit) |
| Hulls and stances | 255 |
| Great works (`megastructures.json`) | 128, doubled from 64 by the owner's call in `07 D277` and built in D277 O1 on 2026-11-27 (`data::structures::STRUCTURES`; the new-game switch per work became a `u128`, which old save headers still decode) |
| Institution trees | 16, room for mods' trees without a save bump (`Ledgers::inst_held` is `[u16; 16]`; the spec session's call, 2026-12-01) |
| Persona backgrounds, birthrights and traits | 250 each (M15d, 2026-12-01; traits 2026-12-22) |
| Techs | 512 (`07 D278`) |

Table rows are as wide as the content's counts, not the caps: the first build sized rows to the caps and the economy row rose 13–15% on the host, so a registry-backed column became a `Row<T, W>` whose width is fixed per world (`07 D50`).

**Content that fills engine roles** (`06`, `07 D50`, `D54`):

- a commodity's `role` (`food`, `goods`, `luxury`, `fuel`, `alloy`, `energy`, `battery`, `cell`), each role on exactly one commodity;
- a job's `crew: true` (the one starbase crew job);
- `strata.json`, lowest stratum first, each `{ id, income, happinessWeight, extraLuxury?, basket }`;
- `constructions.json`, one row per engine construction kind (`ship`, `station`, `found`, `upgrade`, `district`, `building`, `habitat`, `clear`, `army`, `corridor`, `structure`, `outpost`, `restore`, `tier`, `section`, `implement`, `refit`) with `drawsFrom`, `yardRate`, `yardSlot`, `demandFloor`, `lapsesOnConquest`;
- each `colonies.json` kind's `role` (`surface`, `domed`, `habitat`, `starbase`), a designation's `home: true`, `economy.json`'s `governor.freightBuilding`, `qolBuilding` and `capacity`;
- `ai.json`'s producer table, warship order and input, admin buildings, idle stance and pact settings, checked by `ai::parse`.

What still names ids in code: the dev staging helpers for the bench and the screenshots, and tests (`07 D54`).

### The event and effect grammar

Events are compiled at load into an enum tree interpreted over `(world, scope)`, with no closures or boxed trait objects per event; trigger buckets index events by trigger kind (`02 §10`). The grammar (`06 §11`):

- **Triggers** (13, `crates/data/src/events.rs`): `on_survey`, `on_project_complete`, `on_colonize`, `on_hex_survey`, `on_daily_mtth` (with `mtthDays`, rolled with `p_day = 1 − 2^(−1/mtthDays)`), `on_contact`, `on_tech`, `on_era`, `on_leader_death`, `on_battle_end`, `on_hyperspace`, `on_conquer`, `on_fired`. No trigger may depend on which clock is active.
- **Conditions**, as built: `all`, `any`, `not`, `flag`, `projectKind`, `stat` comparisons, `feature`, `random`, `star`, `dig`, `bodyClass`, `path` and `tie`. There are no scope switches and no Rust predicates.
- **Words explained:** an event may list the game's own words its text uses in `terms`; the string `term.<id>` gives each one's meaning, and `datacheck` refuses a missing one.
- **Effects**, as built: `ledger`, `purse`, `stock`, `modifier`, `flag`, `event` (with `delayDays`), `situation`, `partisans`, `secede`, `leader`, `clue`, `fleet`, `reveal`, `tech`, `tribute`, `hex`, `opinion` and `weighted` branches.

Events with options interrupt unless hidden; turn-based mode defers them to the turn report. Unanswered events take their default option after `timeoutDays` in both clocks (`02 §10`). Situations, leaders and archaeology are data in `narrative.json` (`06 §12`, `07 D85`, `D97`); species are in `species.json`.

### Folder mods with patches

**Layout** (`12 §2`):

```
mods/<id>/mod.json           { id, name, version, gameVersion, dependsOn[], loadAfter[], files[] }
mods/<id>/content/...        same tree as data/content/
mods/<id>/strings/<lang>.json
mods/<id>/assets/
mods/<id>/CREDITS.md
```

`files` lists the mod's files explicitly; it is not a glob. The same manifest reads from a folder and from a web zip, and the content hash is over exactly those files (`07 D52`).

**Operations per record, keyed by `id`** (`12 §2`, `06 §14`):

| Record in the mod | Effect |
|---|---|
| A new id | adds a record |
| `"$replace": true` | replaces the record |
| Any other object for an existing id | merge patch with RFC 7386 semantics: `null` removes a field, arrays replace |
| `"$remove": true` | deletes the record; refused while any file still names the id as a string value |

Records keyed by `id` merge in any array of records, not only at a file's top level, so a mod adds a hull inside `hulls.json`'s `hulls` without restating the file. An array without ids replaces. The `$remove` check is textual, so an unrelated field holding the same string also counts (`07 D52`).

**Load order** is resolved from the dependencies, then `loadAfter`, then the mod id. It is a pure function of the enabled set, so every machine merges identically (`12 §2`).

**Layering, not a second loader.** `data::mods::layer` merges a mod's JSON into the base files' JSON in load order before parsing, so the sim, the schemas and `check` see one content set (`07 D52`).

**One installed set per process.** `data::base()` returns the embedded files with the installed mods, installed before anything reads the content. The native app takes `--mod <dir>` (repeatable) and the `mods` folder beside the saves. The front screen's Mods screen switches each folder entry on or off for the next start (`mods_off=` in `settings.txt`; the launcher, 2026-12-07). `ai.json` is among the layered files, so a mod can retune the AI (`07 D52`).

**Web.** The web build imports a mod as a zip through a file picker. `Mod::from_zip` reads a zipped mod folder as the folder, with the same hash. Zips are stored in IndexedDB as `mod:<id>` and installed at the next start, because the content is fixed per process (`07 D95`, `05 M13`). A failed load names the mod difference (`05 M13`).

**Assets.** The sprite manifest maps hull, station and structure ids to atlas rectangles, so a mod adds a sprite by adding a row (`07 D76`). A body class names its planet look and atmosphere in `bodies.json`, so a mod's class picks a look (`07 D83`).

**Tooling.** `tools mod new <id>` scaffolds a mod. `tools mod check <dir>` layers the mod and the sibling folders it depends on, runs datacheck, plays a Tiny game for 400 days, saves, checks the header's mod list, reloads with the same hash and plays 100 more days. The gate runs it on `mods/example` (`07 D52`). Mods carry their own `CREDITS.md`, and the credits screen lists each installed mod's file (`12 §2`).

**The example mod.** `mods/example` ("Example: the spice trade", version 0.1.0) patches `commodities.json`, `strata.json`, `jobs.json`, `hulls.json`, `events/anomalies.json` and `techs.json` and adds strings. Its commodity appears in the markets matrix with no panel code (`07 D54`).

**Generic panels.** The screens build their rows from the registries (the markets matrix over the commodities, research over the techs, buildings, jobs and designs over their content), and `ui::rows` is the shared row list, so a new content kind appears without new panel code (`07 D54`).

### Saves keyed by name

- Every table dump names its table and each column, generated by `table!` and `group!`. Restore finds both by name (`07 D50`).
- A column the save predates takes its type's default, or the value `serialize::DEFAULTS` lists for it: the migration as data. A table the save predates starts empty.
- A registry row saved narrower than the content (the content gained entries) is widened with defaults. A row wider than the content refuses the load. This is why a save made with a mod's extra commodity is refused once the mod is removed (`05 M13`).
- A save carries the events' names since save 101, so an event added anywhere in the list, or by a mod, leaves older saves right. Other lists still take new rows at the end; `06 §15` says which list a save keeps by its place.
- The save header carries `(id, version, content hash)` per enabled mod in load order (save version 16). A load with a different set warns in the status line with both differences and loads anyway (`07 D52`).
- Old saves were pruned for MVP: the v2–v11 migration chain, its fixtures and the repairs only it called were deleted (`07 D50`). The rule was then that only the previous version loads; restoring by name made more affordable, and today **a save from version 28 on loads** (`OLDEST` in `crates/sim/src/serialize/older.rs`, proven by `tests/det/save-v28.bin`). From 1.0, every release keeps its migrations for good (`12 §1`).
- The save version is 102 since 2026-12-24. It moves with each merge that adds saved state; most new columns take their default and need no code. Version 58 (D282 I1) converts a save's adopted M7 traditions to the new institutions on load (`07 D282`).

### Renamed ids (`07 D318`)

On 2026-12-05 the owner replaced about 40 names taken from reference games, and their ids, before any save or outside mod existed. Content order is unchanged, so no save bump; there is no alias table. The convention behind the new names is in `07 D318`.

| Kind | Old id | New id | Old name | New name |
|---|---|---|---|---|
| civic | `agrarian_idyll` | `yeoman_worlds` | Agrarian Idyll | Yeoman Worlds |
| civic | `aristocratic_elite` | `old_families` | Aristocratic Elite | Old Families |
| civic | `beacon_of_liberty` | `open_society` | Beacon of Liberty | Open Society |
| civic | `citizen_service` | `service_franchise` | Citizen Service | Service Franchise |
| civic | `distinguished_admiralty` | `admiralty_board` | Distinguished Admiralty | Admiralty Board |
| civic | `efficient_bureaucracy` | `lean_ministries` | Efficient Bureaucracy | Lean Ministries |
| civic | `exalted_priesthood` | `priestly_estate` | Exalted Priesthood | Priestly Estate |
| civic | `functional_architecture` | `compact_building` | Functional Architecture | Compact Building |
| civic | `idealistic_foundation` | `founders_ideals` | Idealistic Foundation | Founders' Ideals |
| civic | `inward_perfection` | `hermit_state` | Inward Perfection | Hermit State |
| civic | `masterful_crafters` | `artisan_halls` | Masterful Crafters | Artisan Halls |
| civic | `nationalistic_zeal` | `flag_and_drum` | Nationalistic Zeal | Flag and Drum |
| civic | `free_haven` | `open_harbour` | Free Haven | Open Harbour |
| civic | `pleasure_seekers` | `festival_culture` | Pleasure Seekers | Festival Culture |
| civic | `byzantine_bureaucracy` | `rites_and_offices` | Byzantine Bureaucracy | Rites and Offices |
| civic | `shadow_council` | `inner_circle` | Shadow Council | Inner Circle |
| civic | `warrior_culture` | `martial_code` | Warrior Culture | Martial Code |
| laurel (`institutions.json` `ascension`) | `technological_ascendancy` | `age_of_inquiry` | Technological Ascendancy | Age of Inquiry |
| laurel | `interstellar_dominion` | `long_reach` | Interstellar Dominion | Long Reach |
| laurel | `one_vision` | `common_purpose` | One Vision | Common Purpose |
| ethic | `xenophile` | `cosmopolitan` | Xenophile | Cosmopolitan |
| ethic | `xenophobe` | `nativist` | Xenophobe | Nativist |
| ethic | `materialist` | `rationalist` | Materialist | Rationalist |
| ethic | `spiritualist` | `devout` | Spiritualist | Devout |
| starbase size | `starhold` | `keep` | Starhold | Keep |
| building | `holo_theatre` | `light_theatre` | Holo-Theatre | Light Theatre |
| designation | `forge` | `foundry` | Forge World | Foundry World |
| designation | `agri` | `farm` | Agri World | Farm World |
| species trait | `rapid_breeders` | `prolific` | Rapid Breeders | Prolific |
| component | `particle_lance` | `particle_beam` | Particle Lance | Particle Beam |
| tech | `battlenet_command` | `battlespace_command` | Battlenet Command | Battlespace Command |
| tech | `living_metal` | `programmable_matter` | Living Metal | Programmable Matter |
| tech category | `voidcraft` | `spacecraft` | Voidcraft | Spacecraft |
| tech category | `field_manipulation` | `field_physics` | Field Manipulation | Field Physics |
| leader background | `void_born` (and the events `origin_void_born`, `origin_void_born_2`) | `ship_born` (`origin_ship_born`, `origin_ship_born_2`) | Void-Born | Ship-Born |
| difficulty | `cadet`, `captain`, `admiral`, `grand_admiral` | `gentle`, `steady`, `hard`, `ruthless` | Cadet, Captain, Admiral, Grand Admiral | Gentle, Steady, Hard, Ruthless |

Modifier keys built from these ids follow them: `research.speed.voidcraft` is now `research.speed.spacecraft`, and `research.speed.field_manipulation` is now `research.speed.field_physics`. The war goal End Threat (`diplo::END_THREAT`, index 5) is Disarm (`diplo::DISARM`). Its content key is still `goal.5.name`.

### WebAssembly code mods (designed, 1.0)

- **MVP:** everything moddable is data plus the event and effect grammar: events, conditions, effects, modifiers, AI weights (`12 §1`).
- **1.0:** sandboxed, deterministic WebAssembly code mods with fuel metering, hooked at fixed points (the planning day, events, UI panels), the same on native and web (`12 §1`, `07 D49`).

### Ground content and its editor (designed, not built)

The 3D ground work's data path is designed and not built (`07 D294`, the owner's calls of 2026-11-28); the owner placed the work after release (`DESIGN` change log, 2026-12-04). G3D-9 A: Blender for meshes and set pieces and an in-game `egui` developer editor for rules, placement and previews, both writing `datacheck`-validated, mod-patchable JSON. G3D-10 A: ground presentation files stay outside the content hash, so changing them does not change a save's mod hash. See [Ground exploration in 3D](Design-Ground-exploration).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Load order | A save's load sets up the hyperspace grid before structures are indexed, as a new world does, so late saves with cell works load and raid pressure is recounted on the real depth field | 2026-12-05 | `DESIGN.md` 2026-12-05, track M |
| Mod format | Folders with patches: a manifest with load order; add, replace, merge-patch or remove by id; strings and assets by path; the merged set validated; mod hashes in saves | 2026-11-13 | `07 D49`, `12 §1` |
| Code mods | Data and the grammar in MVP; sandboxed deterministic WebAssembly in 1.0. Replaced `SPEC.md §4`'s placement of scripted mods (WASM or Lua) in post-1.0 | 2026-11-13 | `07 D49` |
| Core kinds | Data registries with caps (commodities up to 32, strata up to 8) | 2026-11-13 | `07 D49` |
| Old saves | Pruned until 1.0 (the previous version only; since relaxed to version 28 and later); from 1.0 every release keeps its migrations | 2026-11-13 | `07 D49`, `12 §1` |
| Rows as wide as the content | Caps are validation limits; table rows follow the content's counts, since cap-wide rows cost the economy row 13–15%. Replaced `12 §1`'s "arrays sized to the cap" | 2026-11-13 | `07 D50` |
| Saves by name | Tables and columns restore by name; `serialize::DEFAULTS` is the migration list; save version 13 | 2026-11-13 | `07 D50` |
| Layering | A mod's JSON merges into the base JSON before parsing; ids merge in any array; `files` listed, not globbed; one installed set per process; mod list in the save header (v16) | 2026-11-14 | `07 D52` |
| `$remove` | Built as `"$remove": true`. Replaced `06 §14`'s earlier `"$delete": true` | 2026-11-14 | `06 §14`, `07 D52` |
| Schema validation | A small in-tree validator run on every load; twenty single-field rules moved onto the types | 2026-11-14 | `07 D53` |
| Hot reload and coverage | Cut | 2026-11-14 | `07 D54` |
| Web zip import | Moved from P2 to M13; built with IndexedDB storage and install at next start | 2026-11-14 | `07 D54`, `D95` |
| Great works cap | "Double the registry cap and start with 64": the works registry holds up to 128 | 2026-11-22 (the owner); built 2026-11-27 | `07 D277` |
| Ground editor and hash | Hybrid Blender plus in-game editor writing mod-patchable JSON; ground presentation files outside the content hash | 2026-11-28 | `07 D294` G3D-9, G3D-10 |

## Not yet built or still open

- **WebAssembly code mods** with fuel metering and fixed hooks (1.0, `12 §1`).
- **Multiplayer's refusal** to start with a different mod set (1.0, `12 §2`).
- **Hot reload** of content in dev builds: cut (`07 D54`).
- **What is left of M21** ("pack manifest, load order, override rules, in-game pack manager, mod validation UI", `05`'s 1.0 table): the native Mods screen switches mods on and off and says which cannot load (2026-12-07). Installing or removing a mod there, and changing the load order by hand, are not built.
- **A mods list on the web:** the browser imports a zip and keeps it; no screen there lists or removes one.
- **Content still named in code:** the dev staging helpers for the bench and screenshots, and tests (`07 D54`).
- **Species and empire skins.** Species skins exist as data in `assets/ui/skins.json` since U1 (2026-11-28). Panel frames as moddable data, from the presentation pass, are not recorded as built in the sources read (see [Presentation and UI](Design-Presentation-and-ui)).

## Discrepancies noted

- **M21's scope against P2.** The 1.0 table in `05` describes M21 "Modding data packs" as "pack manifest, load order, override rules, in-game pack manager, mod validation UI" at 1.2k lines, while `07 D52` records the manifest, load order and override rules as built in P2. It is not recorded whether M21 is reduced to what is left.
- **Which saves load.** `07 D49` and `D50` keep only the previous save version until 1.0. The code loads version 28 and later. No decision found records the wider rule.

## Sources

- SPEC.md, scope tiers
- 02 Architecture: content pipeline, save and load, event engine
- 03 Tech stack: content tooling
- 05 Milestones (P2, M13, the 1.0 table)
- 06 Data schemas: modifier keys, event, pack manifest
- 12 Modding: the owner's calls, the mod system, registries, simplicity
- 07 Decisions: `D49`, `D50`, `D52`, `D53`, `D54`, `D76`, `D83`, `D95`, `D277`, `D278`, `D282`, `D294`
- DESIGN tracker; 00 Status (U1, A1, M15d, D282 I1); daily summaries
- `data/content/`, `data/schema/`, `mods/example/mod.json`, `assets/ui/skins.json`, `assets/models/models.json`, `crates/data/src/structures.rs`

## Related pages

- [Overview](Overview)
- [Ground exploration in 3D](Design-Ground-exploration)
- [Architecture and performance](Design-Architecture-and-performance)
- [Presentation and UI](Design-Presentation-and-ui)
- [Roadmap and status](Design-Roadmap-and-status)
- [Economy and resources](Design-Economy-and-resources)
- [Events and crises](Design-Events-and-crises)
- [Ships and fleets](Design-Ships-and-fleets)
- [AI and victory](Design-Ai-and-victory)
