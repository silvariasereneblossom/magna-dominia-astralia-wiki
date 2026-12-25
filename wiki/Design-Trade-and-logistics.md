# Trade and logistics

**Status:** built, as of 2026-12-21. The network, dispatcher and piracy shipped in M5 and were moved onto the hyperspace grid in M8c; physical logistics in M8b; trade fleets, subsidies and embargo, the Galactic Exchange and smuggling in M17a–d (merged 2026-11-22 to 2026-11-23); lock trade in M19a (merged 2026-11-23). P-DELIV, piracy at scale (`07 D291`), merged 2026-11-26; the dispatch rework PERF-D merged in two parts on 2026-11-27; the Hyperspace Lock's energy draw (`07 D277` O3) merged 2026-11-28; the war-time route refresh merged 2026-11-30; PERF-2, which made the dispatcher cheaper with the same results, merged 2026-12-07.

Goods move between markets only by shipment. Every empire runs a hub-and-spoke trade network over the hyperspace grid, and a daily dispatcher ships surplus to deficit along it, paying freight, transit days and losses to piracy, under each market's accessibility and import cap. Nothing teleports: a construction draws only from its own system, so a remote starbase upgrade waits for its alloys to arrive. On top of the abstract network sit commercial pacts with tariffs, physical trade convoys, subsidies and embargoes, a neutral Galactic Exchange, smuggling, and gateway shortcuts. Amounts here are the sim's units; the screens show goods and credits × 100,000 (`07 D313`). Everything on this page runs in real days at every game length (`07 D322`). Trade is drawn on the map, so the player sees where goods flow, where pirates feed and where a blockade has cut a route.

## How it works

### Nothing teleports: physical logistics

The owner's redesign of 2026-11-08 (`07 D39`, built in M8b): resources never transmit magically through the empire but physically go place to place; resource flows to bases are managed, with self-sufficiency rewarded. It replaced every "nearest own market by hops" draw.

- **Local sourcing.** Every construction (a starbase's founding or upgrade, a ship in a yard, a station, a habitat) draws its daily bill only from the markets of its own system. The bill is posted as construction demand on the system's starbase market, and the trade solver imports what the system lacks like any other demand: with freight, transit days and piracy exposure. In-system markets ship to the starbase market in 1 day. A stalled construction names what it waits for. An order is refused only where the system has no own starbase (`01 §10.4`).
- **The construction ship carries nothing:** its bill is demand at the site's starbase market (`07 D39`, the spec session's call).
- **Colony ships** can only be built in the same system as a starbase with enough local resources (`07 D39`).
- **Fuel and alloys reach a starbase only by shipment;** docked fleets repair in alloys and refuel from that market (`01 §10.2`).
- **Energy crosses systems only as charged cells** (`docs/14 §2`); see [Economy and resources](Design-Economy-and-resources).
- **Cargo is physical.** A raiding fleet with no cargo space takes nothing (`07 D39`); a deep outpost's output fills a 500-unit hold that a freighter must collect (`01 §2.1`).
- **Self-sufficiency** (`07 D39` option A, the owner's call): imports pay only the network's freight, transit time and piracy exposure, and a starbase supplied from its own system gains a bonus. Each starbase keeps a rolling 90-day count of its upkeep and construction commodities (alloys, components, fuel, food, goods) that came from its own system against those imported. With local share `r`, it gains `25% × clamp((r − 0.5) / 0.25, 0, 1)` to build and upgrade speed, battery damage and hull, and the same share off its upkeep: nothing at half or less, the full bonus from 75% local (`01 §10.4`).

### The network: hubs, fields, spokes and legs

From `01 §8.1`, on the hyperspace grid of `07 D43` (there are no hyperlanes):

- **Hubs.** Every empire has at least one hub (the capital by default). A further hub is designated for 50 influence, from Era II, and needs an own starbase of size 2 or more in the system (`trade::hub_ok`). The AI designates a second hub at a market past 30 route days, or past 15 once eight colonies lie outside the home system and only the capital is a hub, upgrading that starbase first if only its size blocks it (`07 D55`). The player gets no prompt; the planet's Market tab says when a market can be a hub and shows its days to one (`01 §17`).
- **Fields.** Each hub keeps a Dijkstra search of route days from its cell over the month's hyperspace grid at freighter speed 100, through its empire's corridors, stopped once its targets (its empire's market systems, its hubs and its pact partners' hubs) are settled. Each hub is recomputed on its own day of the month, chosen when it becomes a hub as the day with the fewest hubs (earliest on a tie) and saved (`07 D268`), so every field is at most a month old. A corridor built, drifted or broken, or an ownership change, recomputes the fields concerned (`07 D46`). A drifted corridor, and a hub's own day with nothing changed, renew only the part of the field behind a changed step; the field is the same as from a new search.
- **Spokes and hub pairs.** Each market links to its nearest hub by route days, walked back along that hub's field (a spoke). Hubs link to each other (hub pairs) along the same fields. Commercial pacts link each party's hubs to the other's. Spokes, hub pairs and pact routes are the network's **legs**; each keeps the piracy regions it crosses with its days in each, the systems it passes (for blockades) and its corridor share.
- **A shipment route** is source spoke → source hub → hub pair → destination hub → destination spoke. A shipment arrives route days + 1 after dispatch; the inbound ring holds 64 days (`07 D46`).
- **In-system shipments** take 1 day, cost `amount × 0.125` freight, cross no region and are never blockaded from outside. Markets in a system that holds a hub are 0 days from it. A shipment that leaves a system adds 2.5 freight-days for each in-system end. The longest route is 60 days; longer routes are split at the hub (`07 D46`).
- **Corridors** give freight at half cost on a route's corridor share and +0.2 piracy security (`01 §2.1`).
- **The Mass Driver and the Conveyor** shorten routes: a linked pair of Mass Drivers cuts the days between them to a quarter (`07 D78`, `D283`), and a Conveyor cuts a route between two own markets in its radius to a tenth. Megastructures are on [Megastructures](Design-Megastructures).

### Freight capacity

Empire freight capacity, in tonnage per 30 days (`01 §8.2`):

```
capacity  = 100 base + Σ starbase freight by size + Σ Spaceports × 75 + Σ merchants × 10
spend     = amount × (routeDays + 2 × 2.5) × 0.05      // the corridor share at half
```

- The daily allowance is `capacity / 30`; unused allowance does not carry over. 100 units over 15 route days spends 100.
- Cross-empire shipments spend the **importer's** freight. Trade fleets add nothing to capacity (their cargo moves physically, `07 D275` call 1).
- **Utilisation** is the 30-day rolling share of capacity spent. The governor builds a Spaceport at the busiest market when it exceeds 80% (`01 §17`).
- A starbase that is new, grows or changes hands counts at once (since 2026-12-23; it was from the next day).
- Starting capacity is 295 per 30 days (base 100, the homeworld's size-2 Station 100, Highport's Spaceport 75, two merchants 20).

Starbase freight and piracy security by size (`01 §10.4`; security from `07 D291`, 2026-11-26, the owner's flatter curve `0.252 × size^1.2`; `data/content/starbases.json`):

| Size | 1 Outpost | 2 Station | 3 Starport | 4 Keep | 5 Bastion | 6 Fortress | 7 Citadel | 8 Bulwark |
|---|---|---|---|---|---|---|---|---|
| Freight | 25 | 100 | 150 | 200 | 250 | 300 | 350 | 400 |
| Security | 0.25 | 0.58 | 0.94 | 1.32 | 1.72 | 2.15 | 2.59 | 3.06 |

Before `07 D291` the security row ran from 0.15 at size 1 to 0.70 at size 8.

### Accessibility and the import cap

Each market has an accessibility factor (Starsector's), from `01 §8.2` with the gentler curve of `07 D193`:

```
accessibility = clamp(clamp(0.3 + 0.7 × (1 − daysToHub / 80) − 0.5 × maxPiracyOnSpoke, 0.1, 1.2) + modifiers, 0, 1)
```

`daysToHub` is the market's route days to its hub; `maxPiracyOnSpoke` is the worst region level on its spoke, its own region included. The modifiers are `market.accessibility` from techs, institutions and the Skyhook. The factor never passes 1. Imports into a market are capped at **`accessibility × 2 × demand` per day** (15% more with the Free Ports institution), and the cap counts **landed** tonnage: the dispatcher ships up to the cap ÷ the route's landed share, so a lossy route still lands its cap and pirates take more of the larger shipment (`07 D272`, the owner's call of 2026-11-20). A market with accessibility under 0.5 can therefore land at most `accessibility × 2` of its demand however much freight there is; that structural case is what the food buffer below covers (`07 D274`).

### The daily dispatcher

Per empire, then cross-empire, each tick after production (`01 §8.3`, with `07 D164`, `D236`, `D265`, `D272`; content `economy.json` `trade`):

1. **Positions.** Only markets below target or above 1.5 × target are considered. A market reorders once it is 20% under target (`trade.band` 0.20, raised from 0.10 by `07 D291` B, the spec session's call), so it refills in one lot about every 18 days. For each market and commodity: target = the policy target (default 90 × daily demand); position = stock + Σ inbound + 30 × (potential production − demand); deficit = max(0, target − position); surplus = min(stock, max(0, position − 0.5 × target)), keeping a half-target reserve and never promising unproduced goods.
2. **Push (extraction colonies).** A market with zero demand for a commodity and more than 10 in stock ships the excess to a market of its own system that demands it, else to its hub if the hub demands it, without waiting for a deficit there and outside the import cap. A starbase's market neither pushes nor is pushed to. This is how a mining dome's ore reaches the homeworld every day.
3. **Order.** Deficits are sorted by price ÷ base price, most stressed first (subsidised markets first, see below).
4. **Candidates.** Each deficit takes up to k = 6 candidate surplus markets reachable in the network, ordered by cost per unit landed:
   ```
   cost = (0.02 × routeDays + (1 − accessibility) + (blockaded ? ∞ : 0) + 0.06 × Σ (level × days)) / landedShare
   landedShare = Π (1 − min(1, lossMul × level × days)) over the regions crossed,  lossMul = 0.02
   ```
   A route landing under `landFloor` (0.5) is not used, the push included (`07 D164`). The shipment is min(deficit, surplus, source stock, the day's freight left ÷ the per-unit freight, the import cap). Stock is deducted from the source at dispatch.
   **Pooling** (PERF-D step 3, a `sim-change`, merged 2026-11-27): freight from another hub is pooled by hub and drawn from that hub's cheapest spoke first, so a deficit walks hub heads priced from stored spoke and hub-pair parts instead of pricing a route per source. The pooled dispatcher costs 11–12% less a ship call (`00-status`, DESIGN 2026-11-27).
5. **Losses.** In each region crossed at piracy level p for d days the shipment loses min(1, 0.02 × p × d) of what is left (`07 D291`, 2026-11-26; 0.05 from `07 D265` before it); the goods vanish and their value at the source price goes to the loot pool of the sector of the region's nearest system. Blockaded routes carry nothing. The remainder lands in the destination's inbound ring at slot routeDays + 1.
6. **Cross-empire** (after the domestic dispatch, against the partner's stocks as they stand): see commercial pacts below.
7. **Flows** are recorded per leg (30-day rolling) for the map layer and the market screens.

Two further rules sit beside it:
- **The starvation draw** (`07 D55`): a spoke whose food in stock and inbound is below 30 days of its net need (`trade.starvingDays` 30) draws on its hub below the hub's reserve, down to the hub's own 30 days of demand. It keeps no landed floor, since starvation outranks the reserve (`07 D164`).
- **Energy** never enters the source lists or the push; it reaches other systems only as charged cells (`07 D57`).

### Stock policies

Per market per commodity (`01 §7.8`): `auto` (the solver targets 90 days of demand; a port's refined fuel at least its reserve of 20, served after every other order, `07 D332`), `stockpile N` (target N; imports until reached), `export surplus above N`, `forbid import`, `forbid export`, and `ban` (M17d, below). Defaults are `auto` everywhere; never touching them is the low-overhead path.

### The spot market

Any market trades credits for goods with an off-map spot market at the **local** price (`01 §7.7`): `market.buy` creates stock at `price × 1.1` (times the empire's price index), capped at `max(0.2 × stock, 50)` units per commodity per 30 days as a rolling allowance; `market.sell` destroys stock at `price × 0.9`, uncapped. Both are external terms in the conservation test. Stock past capacity is sold at 50% of the price. The markets automation buys to cover a shortage while credits stay above 3 months of upkeep (`01 §17`).

**The food buffer** (`07 D274`, the owner's backstop, built 2026-11-21): on every colony's monthly governor timer, whether or not its governor is on, a market that makes less food than it uses is checked. If its imports cannot land its demand (access × `importCapMul` under `governor.bufferMargin` 1.1) or it is starving (30-day food satisfaction under 0.5), and its food stock plus inbound falls under 60 days (`bufferDays`) of demand, it buys food on the spot market up to 90 days of demand, within the allowance. It needs only the credits for the purchase, not the three-month reserve. It also tops up the system's own starbase market. The food row's Forbid import turns it off; the player's default is on, and the AI's is always on. The spend books on the purchases row.

### Commercial pacts and tariffs

- **Cross-empire trade needs a commercial pact.** Empire A's deficits draw on B's surpluses in step 6. A's ledger pays B's ledger at dispatch, at the source price times the ratio of the two empires' price indices (`π_A / π_B`, `07 D57`).
- **Tariffs** (MVP, `01 §8.3` step 5): A's trade policy sets the tariff t (free 0, protectionist 20%). It adds `3 × t` to the candidate cost and caps A's imports from B at (1 − t) × the accessibility cap. There is no tariff cash flow; tariffs act only through the solver.
- **Domestic sources first** (`07 D236`, the owner's call of 2026-11-17, T1 and T2 both): a pact source is a candidate only when A's own candidates cannot cover the deficit, and it ranks after them; A's pact imports over 30 days stay under `pactImportShare` (25%) of A's 30-day income. An empire with no income imports nothing over a pact.
- **AI pacts** (`07 D242`): an AI proposes Commerce only from year 25 (year 37 of a Normal game: the year takes the pace, `07 D322`), and only when it and the partner each hold 2 trade hubs and meet the budget's reserve. This replaced `07 D116`'s "AIs propose no commercial pacts to each other". Diplomacy itself is on [Diplomacy and war](Design-Diplomacy-and-war).

### Trade value

Clerks (2) and merchants (4) produce trade value, collected daily at the hub along the spoke (`01 §8.4`). Gross commerce `G = 4 × tradeValue`; the state's share converts at the hub by the commerce policy: `credits += taxRate × G × (1 − 0.5 × maxPiracyOnSpoke)`. At Standard this is exactly `Σ tradeValue × (1 − 0.5 × maxPiracyOnSpoke)`. Lost trade value feeds the loot pool, which gives piracy a reason to exist on every spoke.

### Piracy

Per **region** of 6 × 6 hyperspace cells (12 × 12 regions at Medium with the margin), `piracy ∈ [0, 1]`; a system's piracy is its region's (`01 §8.5`, `07 D46`). Daily, at 1/30 of these rates:

```
exposure = (unitsThrough30d + tradeValueThrough30d) / 100     // only cargo that survives the region counts (07 D165)
security = starbaseTerm (the best own starbase in the region; 0.25 at size 1 to 3.06 at size 8, 07 D291)
         + min(0.6, 0.2 × patrollingShipsInRegion)
         + 0.1 × claimedSystems / systems
         + (an intact corridor through the region ? 0.2 : 0)
         + the best active beacon whose radius reaches the region   // Beacon Spire 0.5 (3 cells), Hyperspace Anchor 1.0 (6)
piracy   = clamp(piracy + (0.05 × exposure − 0.08 × security − 0.01) / 30, 0, 1)
```

**Piracy at scale** (P-DELIV, `07 D291`, the owner's calls of 2026-11-26; built by track P, merged 2026-11-26). On 300-year runs, 30–51% of ordered builds waited over a year for stock. Every cross-system route to a waiting great work's market landed 0.00–0.47 of its cargo, under `landFloor`, so the dispatcher refused it. The cause was saturated piracy: a region's exposure grows with the economy without limit, while security was capped near 1.6. The owner chose option C plus the AI response (call 1), a flatter starbase curve (call 2) and the best beacon in a region counting (call 3):
- `lossMul` 0.05 → 0.02 in the landed share and the losses;
- the starbase security row above;
- the best active beacon (an anchor with a `security` value) in reach of a region adds to its security. `hyper::refresh_depth` folds it into `Hyper::region_beacon` when an anchor goes active or falls to ruin, and on load; it is derived and not saved;
- **the AI's answer** (planner only, on its planning day, `ai.json` `caps.piracyHigh` 0.6): a hub starbase in a region at that level upgrades toward the top size before its other upgrades, and while any of its starbases sits in such a region a beacon ranks first among its great works after the Kardashev gate, built at the most pirated of its largest starbases.

Measured over eight seeds × 300 years (`07 D291`): builds waiting over a year fell from a median of 45.8% to about 5.5–6.5%; unmet demand fell from a median of 17.4% to 8.8%; colonies outside home at year 100 rose from a median of 16.0 to 23.5. Regions stay saturated (the saturated share of regions with traffic at year 300 went from 60% to 65%), so piracy keeps its bite as cost and loot. Twice the freight now lands, which raised the dispatcher's cost; see [Architecture and performance](Design-Architecture-and-performance).

- **Loot and raiders.** Losses go to the loot pool of the sector of the region's nearest system. A pool over 2,000 drains 5% of its excess a month (`07 D288 §8`, merged 2026-11-25). When a sector's pool exceeds 2,000, a system in it has piracy over 0.5 and no friendly fleet is there, `clamp(lootPool / 1,000, 1, 8)` raiders appear with stance raid, joining a raider fleet already there up to 8 ships; the pool loses 1,000 per raider (`07 D174`). Raid fleets were bounded as a bug fix after Huge galaxies grew to 58,717 pirate ships (`07 D174`).
- **Pirate behaviour.** Raiders engage civilian ships and weaker fleets and flee stronger ones; in raid stance they take 10% of a market's stock per 30 days; after 180 days unchallenged they found a pirate base (+0.3 to the region's piracy, once, until destroyed); after 360 days unchallenged they retire, returning 1,000 per ship to the pool. A beaten pirate fleet that isn't a crisis's retreats to the nearest system where no one else's fleet or live starbase stands, and to the nearest system where there is none (`07 D315`, merged 2026-12-03).
- **Route exposure** is Σ level × days over the regions crossed; it feeds the solver's cost and the landed share.
- **What moves a region, in the game.** With the Trade Layer on, pointing at empty space in a region where the player knows a system, or at the Pirates line of a system's panel, lists what moves the level: goods and trade value passing through, the strongest starbase, ships on patrol, claimed systems, a beacon road, a Beacon Spire or Anchor, laws and Great Works, events, and the steady decay, each with its amount in 30 days (`trade::piracy_stack`, the sum the daily pass uses; `track-u-piracy`, 2026-12-25).
- **Worked examples** (`01 §8.5`, 50 units per 30 days through one region): an unclaimed region climbs from 0 to 0.5 in about 33 months; two patrolling corvettes (security 0.4) bring 0.5 down to 0.2 in about 18 months. Inside owned space a size-1 starbase alone holds piracy flat below about 60 units per 30 days (76 with the region fully claimed), a size-2 Station below about 113 (129), a size-4 Keep below about 231 and a size-8 Bulwark below about 510. An intact corridor adds about 32 units, a Beacon Spire about 80 and a Hyperspace Anchor about 160. Heavy hub spokes (several hundred units per 30 days) need developed starbases, patrols, corridors or beacons even in owned space.
- **Player counters:** patrol-stance fleets, starbase sizes and hangar modules, beacons, shorter spokes (more hubs), fewer trade-dependent planets. Rising piracy shows on the trade layer as a soft red haze that widens and thickens with it, in the regions where the player knows a system; weak pirates are plain to see too, and storms and far clouds lose their red while the layer is on (2026-12-25).

### Blockade

A route is **blockaded** when a system it passes holds a hostile fleet with blockade stance (`01 §8.1`). A blockaded route has infinite cost in the solver and carries nothing; blockaded legs are barred on the map. A blockade at either gate system closes a gateway jump (`07 D283`), and a blockade in its system closes the Galactic Exchange (`07 D275`). In-system shipments are never blockaded from outside. Separately, a fleet at a colony of an empire it is at war with steals 5% of the market's stock per 30 days into its cargo (`01 §10.6`).

### Trade fleets (M17a)

The owner's calls of 2026-11-21 (`07 D275`), built and merged 2026-11-22:

- **Routes.** `AssignTradeRoute` gives a freighter fleet (any fleet with cargo room; escorts merged into it ride along) a route between two own markets, or an own market and a pact partner's. The player picks up to three priority commodities; by default the destination's three most stressed commodities the source can spare.
- **Loading and unloading.** Docked at the source it loads each priority's stock above half its target (the dispatcher's reserve). Docked at the destination it unloads into stock **outside the import cap and the freight allowance**, which is what a convoy is for. A convoy adds nothing to freight capacity (call 1 A; `01 §8.2`'s trade-fleet capacity term was dropped).
- **The leg** is an ordinary fleet move with fuel, storms, intercepts and incidents. A convoy destroyed loses its cargo to the sector's loot pool. A convoy that flees a battle, or loses its order to a rival in its way (`explore::jump`, `explore::fail_order`), frees its route, and with standing orders on it takes a new one when next idle. A war declared or joined while fleets fly hyperspace routes planned at peace reruns `hyper::refresh` for the new side's fleets in hyperspace, so routes that cross on a cell and day intercept instead of passing through each other; the cost falls on the war's first day only (the war-time route refresh, the owner's call, track C, merged 2026-11-30; `00-status`).
- **Cross-empire** unloading pays as the dispatcher's pact flows do (source price × the indices' ratio, no tariff cash); no pact, no route.
- **Insurance** (call 2 A): every empire may insure a route; each loaded leg pays 1.2 × the expected loss × the hold's value at the source price. A convoy lost is paid its cargo and its freighter's alloys, whichever ship leads the fleet. Premiums and payouts book on the ships expense row.
- **Automation.** An idle freighter with automation on (never a Salvage Ship, whose hold is for wreckage) takes a route from its capital's market to an own market in another system that cannot land its demand (`07 D274`'s test). The AI builds up to two freighters (`ai.caps.tradeFleets`) while it has capped markets. That comes late: in six Medium games (2026-12-23; lengths 300 and 450, 200 years each) the first trade fleet sailed between years 21 and 40, and by year 100 there were 14 to 16 freighters among eight empires.
- **Hulls.** The Freighter carries 150; the small and large freighters carry 60 and 400 (`hulls.json`).

### Subsidies and embargo (M17b)

Built 2026-11-22 (`07 D275` calls 5 A and 6 A, `01 §8.7`):

- **Subsidy.** `Subsidize { market, level }`, levels 1–3, multiplies every stock target of the market by 1.5 / 2 / 3 and sorts its deficits first in the dispatcher, for level × 0.05 × Σ base price × demand a day, booked on the edicts row. It raises targets only (the price step keeps its own target) and does not lapse in debt.
- **Embargo.** A diplomatic action that closes a commercial pact for 5 years and bars a new one, at −50 opinion with the target and −10 with its pact partners; convoys' routes between them are freed. It cannot be lifted early. The AI embargoes each rival it holds, one a plan.

### The Galactic Exchange (M17c)

Built and merged 2026-11-23 (`07 D275` call 3 A; the spec session's call to trade it as a pseudo pact partner, 2026-11-22):

- **Where.** A neutral market of the unowned row at the unclaimed system nearest the centroid of the first three pact-holding empires' capitals, founded on the third empire's first commercial pact (or monthly when absent, for older saves). No one owns it; there is no Exchange treasury.
- **Members** are empires with any commercial pact. In step 6, after a member's own pact sources, one Exchange candidate is tried per deficit: the member buys from the Exchange's stock at index × 1.05 × its price index, within the pact-import share. Each member's market offering most sells surplus into it at index × 0.95 × its price index while it is under target (one sale per member and commodity a day).
- **Index and target.** Monthly, per commodity, the index is the members' demand-weighted median price (base price while no member demands it); the target is 90 days (`trade.exchangeDays`) of the members' median market demand.
- **Embargoes leave it alone:** its stock is pooled, not any one empire's, and the Exchange's code reads no embargo. An empire left with no commercial pact stops being a member.
- **Freight is real.** Shipments run over a lossy leg from the member's hub field to the Exchange's cell, losing cargo to piracy like any. The pillar is a physical economy, so lossy freight is the point (the spec session's call, 2026-11-22). The 5% fee each way is money destroyed (buys) and created (sales). Exchange tonnage counts toward economic victory's cross-empire tonnage.

### Smuggling (M17d)

Built and merged 2026-11-23 (`07 D275` call 4 B):

- **Contraband.** A sixth stock policy, `ban`, per market: its target is 0 and no legal import reaches it (dispatcher, push and food buffer). Its black-market price is the market price, at most twice base, read at sale.
- **Detection.** A market's empire catches a smuggler where it patrols the system, with a chance of 0.3, cut by a quarter for each Smuggling rank. A catch seizes the cargo into that market, fines 50 (50 plain credits for a lone Trader, 50 at faction scale for a company or a ruler, `07 D313`) and adds to the region's detected smuggling, which fades over 360 days.
- **The persona.** With its transponder off it may trade where outlaw and sell contraband at the black-market price, untaxed; Smuggling grows by such trades. A catch also costs reputation.
- **AI smugglers** (the owner chose B, AI empires too): on its planning day an AI runs up to two smuggling routes into the nearest rival market (rivalry or war) that bans a good one of its markets makes in surplus, when the margin beats the catch risk. It takes an idle freighter first, else one off a legal route. A caught AI smuggler costs −15 opinion for a year and a year's cooldown; the rival's patrol choice weighs detected smuggling beside piracy.

### Hyperspace Lock trade (M19a)

The owner's call of 2026-11-23 (`07 D283` call 1 A: a route shortcut, as the Mass Driver's), merged the same day. An empire's own hub pair jumps when both hubs' systems hold a Hyperspace Lock it may use (its own, an ally's, or an open-borders partner's, as fleets use them) and the jump is quicker than the flown route. The jump's leg takes the gateway's days, crosses no piracy region, loses nothing, has no corridor share, and is closed by a blockade at either gate. Freight is paid on the shorter days only. It is derived at route time, with no field rebuild when a gate is built or falls. Pact routes and the Exchange's legs still fly (their hub pairs are two empires').

**Energy** (`07 D277` O3, the `D292` rider; merged 2026-11-28): a Lock is shut, for fleets and trade, while its starbase market holds no energy. A fleet's crossing needs 20 energy a unit of its hull size at that market and debits it (`07 D277 §23`). A trade jump draws none; it needs only a Lock that is not shut.

**The AI.** M19c (`07 D283` call 5 A, merged 2026-11-23) made T2's great-works advisor rank works by the personality's need after the Kardashev gate, with gates among the works it ranks under the economy weight, so an AI may order a Hyperspace Lock (`07 D283`, M19c build record). M19's other phases moved out: the ascension paths (M19b) go to a later milestone and terraforming (M19d) to TF1 (`05` M19 row, `07 D283`).

### Map visualisation

The trade layer is part of MVP and is the pillar "trade is visible" (`01 §8.8`): each leg drawn along its route's cells, width proportional to 30-day tonnage, coloured by dominant commodity; hubs ringed; piracy haze per region; blockaded legs barred; shortages as a pulsing market ring; goods in transit as moving ticks along the route; the player's trade routes from source to destination, as wide as the freighter's hold (`07 D275`). The hyperspace layer shows clouds, storms, corridors and the deep (`07 D46`).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| Physical logistics | Nothing teleports; every construction draws from its own system; imports through the trade network; self-sufficiency rewarded with up to 25%. Replaced every "nearest own market by hops" draw | 2026-11-08 | `07 D39` |
| Hyperspace routes | Hub fields over the hyperspace grid, regions of 6 × 6 cells, 60-day route limit, a 64-day inbound ring. Replaced hyperlane hops | 2026-11-13 | `07 D43`, `D46` |
| Second hub | Past 30 route days, or 15 once eight colonies lie outside home. Replaced `01 §17`'s 30 days alone for the AI | 2026-11-13 | `07 D55` |
| AI commercial pacts (first) | AIs propose no commercial pacts to each other; superseded by `D242` | 2026-11-14 | `07 D116` |
| Pirates bounded | Raids merge into a standing pirate fleet up to a cap and retire to the loot pool | 2026-11-16 | `07 D174` |
| Landed-share pricing | Sources priced per unit landed; routes landing under 0.5 refused | 2026-11-17 | `07 D164` |
| Surviving cargo counts | A region's traffic counts only what survives it | 2026-11-17 | `07 D165` |
| Accessibility curve | `accessibility.days` 40 → 80 (gentler) | 2026-11-17 | `07 D193` |
| Pact trade protects the importer | Domestic sources first (T1) and pact imports capped at 25% of income (T2) | 2026-11-17 | `07 D236` |
| AI pacts from a buffer | Diagnose first (B), then pacts only from a strong buffer; built as the year-25, two-hub, reserve floor | 2026-11-17; 2026-11-18 | `07 D235`, `D242` |
| Piracy loss weight | `lossMul` 0.1 → 0.05 in the landed share and the losses (option A); a 0.3 floor and AI patrols against refused routes not chosen | 2026-11-19 | `07 D265` |
| Balanced hub days | A new hub takes the least-loaded day of the month, saved. Replaced market id mod 30 | 2026-11-20 | `07 D268` |
| Import cap on landed tonnage | The cap counts landed tonnage; the dispatcher ships up to cap ÷ landed share. A food buffer or auto-buy for small import-fed colonies not chosen | 2026-11-20 | `07 D272` |
| Supply resilience | AI site choice weighs food resilience and vetoes farmless unreachable sites (D), with a food buffer as the backstop (B); a food floor on the import cap (C) not chosen | 2026-11-21 | `07 D274` |
| M17's six calls | Convoys physical only (capacity term dropped); insurance for every empire at 1.2 × expected loss; the Exchange a neutral unowned station with a 5% fee; smuggling with AI smugglers (B); three subsidy levels; embargo as `§8.7` with the AI using it | 2026-11-21 | `07 D275` |
| Exchange as a pseudo pact partner | Members trade with the Exchange through step 5 over lossy legs (A), not an off-map spot market (B) | 2026-11-22 | `07 D275`, DESIGN |
| Hyperspace Lock trade | A route shortcut for an empire's own hub pairs (A), not lock edges in the fields (B) | 2026-11-23 | `07 D283` |
| AI megastructure advisor | M19c folded into T2's works advisor (need by personality, a first-stage upkeep reserve); ascension paths moved out of M19, terraforming to TF1 | 2026-11-23 | `07 D283` |
| Piracy at scale (P-DELIV) | Option C plus the AI response: `lossMul` 0.02, a flatter starbase security curve (`0.252 × size^1.2`), the best beacon in a region counting (Spire 0.5, Anchor 1.0); `trade.band` 0.20 | 2026-11-26 | `07 D291` |
| New CPU lines, then PERF-D | Merge D291 with new year-150 lines (6.77 µs a colony after correction) and win the cost back in a dispatch rework (PERF-D, track P) | 2026-11-26 | `07 D291`, DESIGN |
| PERF-D pooling | Freight from another hub pooled by hub, drawn from that hub's cheapest spoke first; aimed at the D291 line, since the pre-D291 lines were out of reach | 2026-11-27 | DESIGN, `00-status` |
| Lock energy | A Lock is shut while its market holds no energy; a fleet's crossing pays 20 energy a unit of hull size | 2026-11-28 (built) | `07 D277` O3, `D292` |
| War-time route refresh | A war declared in transit reruns the new side's hyperspace routes so they can intercept | 2026-11-30 (built) | `00-status` (track C) |

## Not yet built or still open

- **AI patrols against refused routes** (R2 of `07 D265`) are kept as a later design option.
- **Narrowing each field's pact targets** (S2 of `07 D267`) would change pact routes and is not built.
- **The dispatcher's cost.** PERF-D (merged 2026-11-27) brought the Medium year-150 tick back to `07 D291`'s line of 6.77 µs a colony, not to the owner's original 5.09 µs or a web build at 300 ticks/s (`07 D300`). An event-driven wake for cells that shipped nothing (at most about 6% of the tick) was measured and not built (`07 D291`). A walk cut proposed by track M ("C2 at this scale", `07 D274`) is not built either.
- **PERF-2 and PERF-2b** (`07 D300`) merged on 2026-12-07 with an exact dispatcher shortcut: the daily tick at year 150 fell from 3,909 to 3,320 µs, under its line, with the same results. The larger lever, trade dispatch driven by change instead of re-planned daily, is not built.
- **Hub food forwarding** and a **perishable stock target** are not built; long-spoke food stays a probe for the MVP (`07 D194`, `D195`).
- **The war-storm stress row** (a Huge total war) runs about 64 ms a day, over its budget (issue 2, `CHANGELOG.md` 0.3.1).
- **Small craft and ports for a lone trader** (SC3) and **trader contracts** (SC4) are not built (27 The scale of money).
- **Owner review still open:** the M5 calls (`07 D34`) and the M8c calls (`07 D46`) stay on DESIGN's open list.

## Discrepancies noted

None open. Those listed here before were settled against the code and `01` on 2026-12-21.

## Sources

- SPEC.md
- 01 §2 Galaxy generation (corridors, deep outposts)
- 01 §7.7 Buying and selling
- 01 §7.8 Stock targets and policies
- 01 §8 Trade routes and logistics
- 01 §8.1 Network
- 01 §8.2 Capacity
- 01 §8.3 Daily trade dispatch
- 01 §8.4 Trade value
- 01 §8.5 Piracy
- 01 §8.6 Trade fleets
- 01 §8.7 Subsidies and embargo
- 01 §8.8 Map visualisation
- 01 §10.2 Movement and logistics
- 01 §10.4 Starbases
- 01 §10.6 Raid stance and cargo
- 01 §17 Automation defaults
- 05 Milestones (M5, M8b, M8c, the 1.0 table: M17, M19)
- 07 Decisions: `D39`, `D43`, `D46`, `D55`, `D57`, `D78`, `D116`, `D164`, `D165`, `D174`, `D193`–`D195`, `D235`, `D236`, `D242`, `D265`, `D267`, `D268`, `D272`, `D274`, `D275`, `D277` (O3), `D283`, `D288` (§8), `D291`, `D292`, `D300`, `D313`, `D315`, `D322`
- 14 The resource model
- 00 Status (merge records, 2026-11-21 to 2026-11-30)
- 08 CPU budget §1 (the D291 lines)
- DESIGN.md (pillars, autonomous calls, change log)
- Research: supply diagnosis (2026-11-16)
- Research: shortage diagnosis (2026-11-19)
- Research: shortage options (2026-11-19)
- `data/content/economy.json` (`trade`, `piracy`, `governor` values)

## Related pages

- [Economy and resources](Design-Economy-and-resources)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Starbases](Design-Starbases)
- [Ships and fleets](Design-Ships-and-fleets)
- [Combat](Design-Combat)
- [Megastructures](Design-Megastructures)
- [Diplomacy and war](Design-Diplomacy-and-war)
- [Factions and characters](Design-Factions-and-characters)
- [AI and victory](Design-Ai-and-victory)
- [Presentation and UI](Design-Presentation-and-ui)
- [Architecture and performance](Design-Architecture-and-performance)
- [Overview](Overview)
