# Visual aids

Every diagram of the wiki in one place, with the page each belongs to, followed by a selection of screenshots. The charts are drawn from the game's own content files by `.github/scripts/wiki_charts.py`, in the colours of the game's Night theme, and are redrawn when the content changes. The flow diagrams are Mermaid blocks in the pages themselves.

## The Kardashev climb

An empire climbs from Type 0 to Type III, and each type needs a rating and a finished great work. From [Progression](Design-Progression) and [The game design in one page](Game-design).

![The Kardashev climb from Type 0 to Ascendant](img/kardashev.svg)

## The tech tree

415 techs in twelve categories and eight tiers, one mark per tech. From [Progression](Design-Progression).

![The tech tree: one mark per tech, by category and tier](img/tech-tree-overview.svg)

The same chart with every tech named: [the full tech tree](img/tech-tree.svg) (open it at full size). The in-game Research screen draws the prerequisite lines:

![The Research screen's tree view, as built in T4 on 2026-11-24](img/screens-t4-research-tree.png)

## The great works by scale

The 70 great works (Opera Astralia) in their four scales, with the Kardashev gates, the strategic weapons and the works that exist only as ruins. From [Megastructures](Design-Megastructures).

![The great works in four scales](img/great-works.svg)

## The galaxy and hyperspace

A schematic of the hyperspace model: routes, storms, currents, corridors, Locks, anchors and the depth bands. From [Galaxy and hyperspace](Design-Galaxy-and-hyperspace).

![A schematic of hyperspace](img/hyperspace.svg)

The galaxy as the game draws it (a Huge four-arm spiral, 2026-12-01):

![A Huge four-arm spiral galaxy in the galaxy view](img/screens-d310-spiral-4-huge.png)

## Flow diagrams

These are Mermaid diagrams, drawn on the pages they belong to:

| Diagram | Page |
|---|---|
| How the systems feed each other | [The game design in one page](Game-design#how-the-systems-feed-each-other) |
| The economy's flow: from raw goods to pops, fleets, great works and credits | [Economy and resources](Design-Economy-and-resources) |
| The track and gate workflow | Tracks and hosts |
| The crates and the data flow between them | [Project overview](Overview#how-the-parts-connect) |

## Screenshots

Screenshots are taken on the test host at each milestone and kept under `docs/screens/`, one folder per milestone. The interface has been reskinned by track U since the earlier ones were taken (from 2026-11-28), so a caption gives the milestone and its date. [Presentation and UI](Design-Presentation-and-ui) has the later ones.

| | |
|---|---|
| ![The Empire console with its hero image](img/screens-uf3-console-empire.png) | ![A star system with its planets](img/screens-g3-system-planets.png) |
| The Empire console (UF3, 2026-12-01) | A star system (G3, 2026-11-14) |
| ![A planet's hex surface](img/screens-g3-planet-surface.png) | ![Great works in a star system](img/screens-s2-gigastructures-system.png) |
| A planet's hex surface (G3, 2026-11-14) | Great works in a system (S2, 2026-11-14) |
| ![Saturn, its shadow across its rings](img/screens-pd1-saturn.png) | ![The Moon from its real map and heights](img/screens-pd1-moon.png) |
| Saturn close up (PD1, 2026-12-21) | The Moon close up (PD1, 2026-12-21) |
| ![A homeworld's night side](img/screens-pd1-night-side.png) | ![Jupiter close up](img/screens-pd1-jupiter.png) |
| A homeworld of 42 billion by night (PD1, 2026-12-21) | Jupiter close up (PD1, 2026-12-21) |
| ![A small fleet action in the command view](img/screens-c1-battle-command.png) | ![A large fleet action watched from above](img/screens-c2-large-watch.png) |
| A small fleet action, command view (C1, 2026-11-13) | A large fleet action (C2, 2026-11-13) |
| ![The flight view of the persona's fleet](img/screens-f1-flight-view.png) | ![A ground battle across a colony's surface](img/screens-gc1-ground-battle.png) |
| The flight view (F1, 2026-11-15) | A ground battle (GC1, 2026-11-14) |

## Redrawing the charts

```
python .github/scripts/wiki_charts.py
```

The script reads `data/content/techs.json`, `megastructures.json` and `strings/en.json` and writes the five SVG files under `docs/wiki/img/`. It runs anywhere Python runs and needs no build. The hyperspace schematic is drawn by hand in the same script and does not read content.

## Related pages

- [Home](Home)
- [The game design in one page](Game-design)
- [Design index](Design-Index)
- [Presentation and UI](Design-Presentation-and-ui)
