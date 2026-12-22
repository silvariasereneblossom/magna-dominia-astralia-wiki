# Magna Dominia Astralia wiki — conventions

This is the living wiki for **Magna Dominia Astralia**. It lives in the repo (`docs/wiki/`) so the documentation moves with the code in the same commits. The project's numbered documents stay where they are and stay the source of truth for rules and decisions; the wiki organises them: a front door, the vision and the whole design at one level, one page per system, a status page, an index of every decision and every document, and the diagrams. Maintenance follows the protocols in `protocols/`, adapted from the IridescentCraft wiki template.

## Layout

| Path | What it is |
|---|---|
| `home.md` | The front door: every section, and the implementation status table. Every page must be reachable from here (Protocol 6) |
| `vision.md` | The vision, the governing constraint, the pillars and the owner's later directions |
| `game-design.md` | The whole game design in one page, with the systems diagram |
| `status.md` | Where the project stands: each system's state, the tracks, what waits on the owner |
| `known-faults.md` | What is known to be wrong and not fixed: faults, design rules the game does not follow, performance targets missed. Internal only |
| `overview.md` | The project in one page: the crates, where the truth for each thing lives |
| `design/` | The design document: `index.md` plus one page per system, each with the same sections (status, how it works, key decisions, not yet built, discrepancies, sources) |
| `decisions/index.md` | Every decision of `docs/07-open-decisions.md` by id and by wiki page. Generated |
| `docs.md` | Every document of the project, its role and the wiki page that covers it |
| `visuals.md` | Every diagram and a selection of screenshots |
| `img/` | The charts, as SVG. Generated |
| `engineering/` | How the project is measured, tested, drawn and run: performance, testing and benchmarking, art and graphics techniques, tracks and hosts |
| `map.md` | The section map of the project's documents (`jeverifier wiki map`). Generated |
| `context-map.md` | What a session reads, in what order. Internal only |
| `sessions/` | `index.md` plus one log per session (Protocol 5). Internal only |
| `meta/` | The style guide and how the AI-maintained wiki works |
| `protocols/` | Maintenance workflows, invoked as "run Protocol N" |

## Conventions

- Relative Markdown links to `.md` files, with GitHub heading anchors for sections.
- The code and the project's check scripts are the source of truth; then `docs/07` for decisions and `docs/01` for rules. The wiki describes them. Where two sources disagree, the page records both under "Discrepancies noted" and does not pick one.
- Pages end with a **Related pages** section.
- Status is dated: "as of 2026-12-21", never "currently".
- Every document is living (the owner, 2026-12-21). A branch updates every page its change makes untrue, in the same branch.
- Every living page carries a check line under its title, described below.
- Commits follow the host repo's rules: authored by the owner only, no attribution trailer; push only when asked.
- Verification command for this project: `scripts/gate-remote.ps1`.

## The check line

A comment under a page's title says when the page was last checked against the code, which files it describes, and which counts it states:

```
<!-- checked 2026-12-21 18:13 | paths: crates/sim/src/pops.rs data/content/jobs.json | counts: jobs.json:jobs=31 techs.json:techs[tier=3]=74 save=94 -->
```

- **paths** are files or folders, separated by spaces. List what would make the page untrue, not everything it mentions. Leave out files that change with every merge, such as `CHANGELOG.md` and `docs/00-status.md`.
- **counts** are `file:key=number` for a list under `data/content/`, with an optional `[field=value]`; `file:=number` for a file that is itself a list; and `save` and `version` for the save version and the game's.

```
python .github/scripts/docs_check.py [page ...]
```

The script prints each page whose paths have commits that the page's last check doesn't include, each count that no longer matches the content, each page with no check line, and each numbered document that has no row in [the document index](Docs). It reports only: it changes nothing, and no gate runs it. After checking a page, correct it and set the line's date and time. A page changed in the same branch as its code needs only the new date.

Records have no check line: research notes, judges, session logs, past entries of `docs/07` and `docs/00-status.md`, and the owner's own prose. `docs/DESIGN.md` has none either: every merge edits it.

## Keeping it current

| When this happens | Update |
|---|---|
| The owner makes a design call | The decision in `docs/07`, the tracker `docs/DESIGN.md`, and the affected page under `design/`, in the same commit. Then rerun `python .github/scripts/wiki_decisions.py` |
| A milestone merges | The page under `design/` (its status line and "Not yet built" list), `status.md`, and the status table on `home.md` |
| Code or content changes a rule or a number | The numbered document with the rule, the page under `design/`, `docs/06` for a schema, `docs/08` for a budget, and `CHANGELOG.md` |
| The tech tree or the great works change | Rerun `python .github/scripts/wiki_charts.py` |
| An art, graphics or sound technique is added, changed, measured or dropped, or merges | Its section and its row in [Art and graphics techniques](Engineering-Art-and-graphics-techniques): the state, the cost with its card and date, and what was dropped and why. **The track does this in the branch that changes the technique** |
| The owner approves a look, or an approved look reaches `main` | The portfolio, `docs/portfolio/index.html`: a line in `works` with its picture, the state (`way` when approved, `in` when merged) and the date, then the artifact page is published again. **The spec session does this**, for the owner's word of 2026-12-22 that the portfolio is updated in real time |
| A document is added under `docs/` | A row in `docs.md`; rerun `jeverifier wiki map` for `map.md` |
| A fault is found, or fixed | A row in `known-faults.md`: added with its file and line, or removed in the same branch as the fix |
| A page is added | A link from `home.md`, and from `design/index.md` if it is a system page |

## Diagrams and images

- **Charts from content** (the tech tree, the Kardashev climb, the great works) are SVG files under `img/`, drawn by `.github/scripts/wiki_charts.py` in the game's Night theme. Do not edit them by hand.
- **Flow diagrams** are Mermaid blocks in the page. GitHub renders them in the repository view and in both wikis.
- **Screenshots** stay under `docs/screens/` and are embedded by relative path (from a page under `design/`, the path starts `../../screens/`). The mirror copies each embedded image; no screenshot is duplicated in the repo.
- Every image has a caption that says what it shows and, for a screenshot, the milestone and date.

## The mirrors

There are three copies of the wiki, and only the first is edited.

| Copy | Where | Who can read it | What it leaves out |
|---|---|---|---|
| The source | `docs/wiki/` in this repository | Collaborators on the private repository | Nothing |
| The internal mirror | This repository's GitHub Wiki | Collaborators on the private repository | Everything under `sessions/`, marked or not, and pages that start with `<!-- INTERNAL ONLY -->`: the context map |
| The external mirror | The public repository `magna-dominia-astralia-wiki`, `wiki/` folder and Wiki tab | Anyone | The internal-only pages; every page under a `skip` prefix in `.github/wiki-public.json` (the tracks and hosts page); links into this private repository, which become plain labels; the test hosts' names and paths, which are replaced; and the build refuses to publish if a text on the deny list survives |

`.github/workflows/sync-wiki.yml` builds both mirrors on every push to `main` that touches `docs/wiki/`. `.github/scripts/wiki_sync.py` flattens the folders into page names (`design/combat.md` becomes `Design-Combat`), rewrites links, copies the embedded images to `img/`, and generates `Design-Document` (all design pages as one document) and the sidebar. The public copy is pushed to the public repository, whose own Action mirrors its `wiki/` folder to its Wiki tab.

Preview either mirror locally, into an empty folder:

```
python .github/scripts/wiki_sync.py <folder>
python .github/scripts/wiki_sync.py <folder> --public .github/wiki-public.json
```

What belongs in which copy:

- **Public:** what the game is and how its systems work, the design decisions and their reasons, the status of each system, the diagrams and screenshots.
- **Private wiki only:** how the work is run: hosts, paths, the gate's operating rules.
- **Repository only:** session logs, the context map, hand-over notes.
- **Nowhere in the wiki:** people's names other than "the owner", addresses, credentials, and the owner's draft lore passages (the lore page describes the lore's structure and links to `docs/21-lore-bible.md`, which is not mirrored).

## Protocols

| # | Protocol | File |
|---|---|---|
| 1 | Harmonize: fix contradictions, anachronisms, tone | [1-harmonize.md](Protocols-1-harmonize) |
| 2 | Spot-check: Jev-ranked review list + sampled pairs, verdicts recorded | [2-spot-check.md](Protocols-2-spot-check) |
| 3 | Verify a claim against code, data and checks | [3-verify.md](Protocols-3-verify) |
| 4 | Recursive harmonize until nothing changes | [4-recursive-harmonize.md](Protocols-4-recursive-harmonize) |
| 5 | Session log from a Jev digest | [5-session-log.md](Protocols-5-session-log) |
| 6 | Homepage coverage: orphans and broken links | [6-homepage-coverage.md](Protocols-6-homepage-coverage) |
| 7 | Commit & ship | [7-commit-and-ship.md](Protocols-7-commit-and-ship) |

## Related pages

- [Home](Home)
- [Style guide](Meta-Style-guide)
- [Document index](Docs)
