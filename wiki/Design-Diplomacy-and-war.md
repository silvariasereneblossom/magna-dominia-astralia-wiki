# Diplomacy and war

**Status:** in progress, as of 2026-12-21. Built: M10 (opinion, treaties, claims, wars, peace, the war AI), M17b's embargo, M18a (defensive pacts, alliances, migration treaties, calls to war), M18b (vassals), M18c (federations), the war preview (RB1-ui, 2026-12-05), first contacts that move opinion (EV4, 2026-12-15), partisans in conquered colonies (GC2, 2026-12-16), and the Incursion's truce, pleas and wartime federations (IN1f, 2026-12-17). Not built: M18d (federation laws) and M18e (intel) (`07 D279`).

Diplomacy is how empires, and the persona, deal with each other: an opinion that every party can read term by term, treaties that link trade networks and research, claims and wars over systems, and peace terms that move colonies. Wars are paid for by the economy and bounded by exhaustion, so no war runs forever. Allies join each other's wars, vassals serve on negotiable terms, and federations vote by fleet, diplomatic and economic weight.

## How it works

### Contact first

Diplomacy needs comms. Sensing an unknown empire's ship or starbase starts a 60-day contact project per empire pair; its completion opens comms both ways and fires `on_contact` for both sides, whose events have choices since EV4 (M11, `07 D85`; [Events and crises](Design-Events-and-crises)).

### Opinion (built, M10)

`opinion(A→B)` lies in [−1000, 1000] and is the sum of named terms. It is computed when read (an AI plan, `Query::Opinion`), never stored or decayed by a daily pass (`07 D111`).

| Term | Value |
|---|---|
| Ethics alignment | 60 × the dot product of the two empires' ethics points |
| Border friction | −20 per own system with one of the other's within 6 cells, down to −100 |
| Non-aggression pact | +20 while it holds |
| Commercial pact | +30 |
| Research agreement | +15 |
| Open borders | +10 |
| Defensive pact | +40 (M18a, `07 D279` rule 1) |
| Alliance | +50 (M18a) |
| Migration treaty | +10 (M18a) |
| Policies | what the other's policies mean to its ethics (SY1b, `07 D289`) |
| First contact | what the contact's events gave, fading; a hostile one costs at most 10 (EV4) |
| Rivalry | −100 toward the declarer |
| Guarantee | +30 from the guaranteed toward the guarantor |
| Trust | +1 per 30 days since the oldest unbroken treaty, up to +100 |
| Insulted | −50, recovering by 1 per 30 days |
| At war | −50 |
| Cancelled treaty | −30 for 120 months |
| The Lance | −100 with every knowing empire (`07 D80`); the Lance was removed in O1 on 2026-11-27, and its standing rows run out (`07 D277 §8`) |
| Stormcaller fired | −40 with every empire in contact (`07 D277 §23`) |
| Lux Separatio fired | −80, and war with the owners cut off (`07 D277 §25`) |
| Degenerative Collapse fired | −200, and every treaty with the firer ends (`07 D277 §25`) |
| Common enemy (M20e) | +50 each way while one crisis targeted both empires this year (`07 D287`, DESIGN 2026-11-28); not for the Incursion |
| Fought the Incursion together (IN3) | +10 for each year both fought it, −5 for each year either did not, down to 0 (`07 D287`) |
| Vassal terms (M18b) | "Terms" −10 per tax step, −10 per levy step, −15 for no diplomacy; "Terms imposed" −50 over 10 years (`07 D279`) |
| Embargo (M17b) | −50 with the target, −10 with its partners |
| Caught smuggling (M17d) | −15 for a year |
| Refused a call to war (M18a) | −50 for a defensive call, −10 for an offensive one, for 120 months |
| Left the federation (M18c) | −50 for 120 months |
| Caught spying (FC4) | −30, decaying by months |
| Ruler's relation with the persona | × 0.25 (`07 D142`) |

Attitude buckets: hostile < −200, unfriendly < −50, neutral, friendly > 50, cordial > 200 (`01 §11.1`).

### Treaties and actions

**Built in M10** (`01 §11.2`, `07 D111`): non-aggression pact; commercial pact; research agreement (+10% research on all three fields for both); open borders; declare rivalry (+1 influence per 30 days for the declarer); insult; guarantee independence (the guarantor joins a war on the guaranteed); declare war. Treaties are ledger bits per other empire.

- **Commercial pact:** opens the trade network between the parties; each side's tariff comes from its own trade policy. Pact imports need credits: an empire with no credits imports nothing across a pact (`07 D111`). A pact supplies a deficit only when no domestic source in reach covers it, and pact imports over 30 days stay under 0.25 of the importer's 30-day income (`07 D236`).
- **Closed borders:** a fleet may not be ordered into a foreign system without open borders or a war (`Reason::Closed`). Hyperspace between systems stays open. Cancelling open borders sends the other's fleets inside home.
- **Allied Hyperspace Locks:** a fleet may cross between its own Hyperspace Lock and that of an ally (`07 D327`) or an empire it holds open borders with (`07 D114`).
- **War closes migration** between the belligerents (`border` 0).
- **Embargo** (M17b, `07 D275` call 6): closes a commercial pact for 5 years and bars a new one; −50 opinion with the target and −10 with its partners. The AI embargoes its rivals.

**Built in M18a** (`07 D279`, merged 2026-11-23):

| Treaty | Rule |
|---|---|
| Defensive pact | the defender calls its partners to war; AI acceptance needs a shared rival, or a threat of at least `defenceNeed` 1 (the strongest bordering empire's fleet power over the pair's) |
| Alliance | a defensive pact that also calls the partner to offensive wars, shares sensor cover and opens borders; needs a defensive pact (read on the pair's trust clock) for 5 years and opinion ≥ 100; breaking it costs −200 with the partner and "Treaty breaker" −50 with every empire that met both |
| Migration treaty | `border` reads 1 between the two empires, so pops move as within one empire; AI acceptance from pop pressure (unemployed share) |

**Calls to war** (the owner's answer 1): a defender calls its defensive-pact partners and allies; an attacker calls its allies. Refusing a defensive call costs −50 opinion with the caller; refusing an offensive call costs −10. An AI answers at the declaration; the player answers in the diplomacy screen within 30 days, and an unanswered player call joins a defensive war and refuses an offensive one. Only the war's two leads call, so one declaration cannot chain across the galaxy. A partner tied to both leads answers the defender.

### AI acceptance and proposals

The acceptance score is `opinion / 10 + Σ dealValue × personalityWeights − trustRisk`; the AI accepts above 0, and the UI shows the breakdown with no hidden rolls (`01 §11.2`). Deal values 2 / 3 / 2 / 1; risk 2 for open borders and 10 when the proposer broke a treaty with it; the defensive pact's content value −3 and the alliance's −2 (`07 D111`, `D279`).

The AI's diplomacy advisor runs on its planning day (`07 D116`): peace first (status quo, then white peace, when its own acceptance is above 0); one treaty a plan from those its personality values most; one rival, the contact it likes least once under −50; war by its personality's power ratio. **Commercial pacts:** the AI proposes one only from year 25 of a 300-year game (paced by the game's length, `07 D322`), only when both sides hold at least 2 trade hubs and meet the budget's reserve (`07 D242`), and accepts one only from its reserve (`07 D237`).

### Claims and war (built, M10)

- **Claims** cost `50 + 25 × claimsHeld` influence, halved on systems within 4 cells of an own system. They lapse at peace (`07 D112`).
- **Declaring war** needs comms, no NAP, no truce, and for conquest a claim on the target. The target's guarantors (and from M18a its pact partners and allies, by their answers) join; treaties across the sides end.
- **War goals:** conquer claims and humiliate (MVP); independence for civil wars (FC3, [Factions and characters](Design-Factions-and-characters)). Liberate, vassalise and disarm are built (M18b, merged 2026-11-24).
- **Occupation is conquest during a war:** invasion and capture transfer a colony, and the war records each colony taken with its owner before. A colony retaken by its owner ends its occupation.
- **Partisans** (GC2, merged 2026-12-16, `07 D323`): a colony taken in a war starts a Resistance situation while that war lasts. A garrison holds it down. At 100 partisans rise, sized against the colony's defence, and if they win the battle the colony returns to its former owner ([Ground combat](Design-Ground-combat)).
- **The preview** (RB1-ui, 2026-12-05, `07 D316`): before the player declares war, claims, joins a war or ends a treaty, the Diplomacy screen shows who would join each side, the fleet power on both, and the opinion cost.
- **Starbase capture:** a starbase at hull 0 in a battle with an empire at war with its owner passes to that empire (the starbase, its system and its starbase colony), at 10% hull, once no armed ship hostile to the captor still fights in that battle (`07 D113`, `D149`). Other colonies in the system still need an invasion ([Ground combat](Design-Ground-combat)). Since ST1 (merged 2026-11-24), every fleet of the old owner in the system takes the emergency jump to its nearest own system on the same tick (`diplomacy::retreat_from`, `07 D284` call 3; [Starbases](Design-Starbases)).
- **Great works follow capture** (O5, 2026-11-29): works go with their colony row on capture or at peace; a captured Grandia work sleeps for 1,800 days. At war, an armed fleet may raze a hostile work in 90 days once its owner's starbase in that system is gone (`RazeWork`), and a Concord Waygate is closed to anyone at war with its holder (`07 D277 §26`; [Megastructures](Design-Megastructures)).
- **Stellar Denial** (`07 D325`, 2026-12-22): at war, an empire with the technology may lay charges in a system it holds. What an enemy takes there loses its districts, buildings, sections and stations; homes, farms, power and clinics stay, and no one dies. A place handed over by peace, revolt or a defecting lord keeps its works. The loser pays −25 opinion with every contact for 60 months and −5 stability for 360 days, once a system. The militarist and machine AIs use it where they are outgunned 3 to 1 and the starbase is failing. That is rare: in 16 default games of 300 years, none did.
- **The Lance:** a strike on an empire's fleet or starbase while not at war with it declared war on it, to humiliate (`07 D115`). The Lance was removed in O1 (2026-11-27, `07 D277 §8`); of the strategic weapons that replace it, firing the Lux Separatio means war with the owners it cuts off (`07 D277 §25`).
- **War-time route refresh** (the owner's call, merged 2026-11-30): a war declared or joined while fleets fly hyperspace routes planned at peace reruns `hyper::refresh` for the new side's fleets in hyperspace, so routes that cross on a cell-day intercept instead of passing through each other. One side is refreshed, since an intercept is found from either route; the cost falls on the war's first day (`00-status.md`, DESIGN 2026-11-30).

**War score** per side, computed when read, within 0–100: +10 per occupied claim, +2 per battle won (up to 30), and 40 × the enemy ships destroyed over its ships at the start (up to 40) (`07 D112`).

**War exhaustion** per side, accrued daily only while a war stands, capped at 100:

```
+0.5 per 30 days
+ 20 × ships lost / ships at the start       (at each battle's end)
+ 30 per 30 days × pops occupied / total pops
```

The player at 100 takes −10 happiness until peace. **Both sides at 100 end the war in the status quo**, which bounds a war at about 17 years when nothing else ends it; on the host, no war lasted past 16.7 years (`07 D112`, `05 M10`). From FC3, every non-Militarist party loses 1 approval per 10 exhaustion, and a mostly Pacifist democratic coalition offers white peace at 50.

**Peace terms:**

| Term | Effect |
|---|---|
| Status quo | each occupied colony in a system the holder claimed stays; the rest return |
| White peace | everything returns |
| Surrender | the offering side also hands over every system the other side claims of it |
| Ally | only in a Machine Uprising: white peace plus a defensive pact (M20d, merged 2026-11-28; `07 D287`, DESIGN 2026-11-27) |

A 10-year truce follows. The receiver's acceptance is `own exhaustion − other's + other's score − own score`, plus 0 / 0 / 100 for the three terms; an exhausted side accepts any (`07 D112`).

### An empire without a planet (built)

An empire that loses its last planet has a year of 360 days to settle or retake one, and falls if it doesn't (`07 D349`; `rebels::lost`, `hopeless`, `fall`; `conflict.homeYears`). Starbases are no planets.

| Question | Rule |
|---|---|
| When does the year start? | On the day the last planet goes. If a war or its own rebels may still give one back, at the end of that war |
| What ends it? | Any planet of its own, settled or retaken |
| What happens after it? | Wars, treaties, federation and vassalage end with nobody to blame; vassals go free; leaders leave; fleets disband |
| Who gets the starbases? | The empire with the most people in the same system. The others are abandoned, and their systems are free to claim |
| Rebels? | The same year; their starbases go to the parent. Rebels without even a starbase end at once |
| Who is left out? | Pirates, the crisis powers and a captain's free company |
| The player's empire? | It never falls. The top bar shows the days left, and the notice stays until there is a planet |

The Log has a line when an empire loses its last planet, when it has one again and when it falls. Diplomacy keeps a fallen empire on the list as Fallen, with nothing to propose. A captain in its service keeps ship and purse; any ship owed is lost.

The first colony ship of an empire without a planet isn't held back for food or consumer goods, since it makes neither. The money must still be there.

### A lost capital (built)

An empire whose capital is lost for good gets a new one the same day: its most populous other planet (`07 D351`; `rebels::seat`). If a war or its own rebels may still give the capital back, it waits for the end of that war. An empire without a planet gets the next one it settles or retakes. An old capital retaken later is an ordinary planet.

The new capital does all the old one did for the empire: the treasury, a trade hub, putting new technology into use, and the larger fleet at its starbase. Ships sent home go there, and a computer empire gathers its transports there. It never joins a rising. What belongs to the homeworld stays there, such as its habitability of 100.

The player's empire gets a New Capital notice in the top bar and may choose another planet once, with Make Capital on that planet's page or Keep as Capital on the present one's (`MoveCapital`). The capital's page always says why it is the capital.

### The AI at war (built)

- **War target:** after the First Jump and at peace, the weakest contact it outguns by its personality's ratio (`ai.json` `war`: militarist 1.0, expansionist 1.5, industrialist 2.0, trader and scholar 3.0), under +50 opinion, with no NAP or truce. It claims the target's two systems nearest its capital while a claim's influence stays in reserve, and declares to conquer once it holds a claim (`07 D116`). It never picks the Recusants, nor an empire it keeps the Incursion's truce with. FC3 divides the ratio by `1 + hawk` from the governing coalition's war-hawk weight; a `war` of 0 still never declares. A target's defensive-pact partners, levied vassals and federation fellows count in its strength.
- **War orders:** at war the navy budget is half as much again (`07 D290`); the strongest idle fleet attacks the enemy system nearest the capital, a claimed one first, once its power is twice what stands there.
- **Invasions** go through ground combat's front: transports load `force_needed × 1.5` and invade the enemy colony needing least force that is reachable and uncontested (`07 D116`).
- **The navy** is sized by a budget of upkeep a month, saves for cruisers and larger hulls, and gathers weak fleets into its strongest when it has too many (`07 D290`, H2d; [AI and victory](Design-Ai-and-victory)).

At M10's merge the first war came in years 10.5, 2.7 and 35.5 on seeds 1–3 (`05 M10`).

**Great works at war** (O6a, merged 2026-11-30): a militarist AI at war fires a charged Stormcaller or Lux Separatio at the enemy region with the most trade; an idle armed fleet standing at an enemy's gate work or Grandia work razes it; and an AI keeps its Waygates shut to its rivals (`07 D277 §28`; [Megastructures](Design-Megastructures)).

**Coalitions (designed, not built).** The owner's call of 2026-11-29 (`07 D303` AS-5): an aggressive empire will draw pacts and coalitions against it, through an aggression record weighed by each observer's relations, while a peacefully expanding one will not; it is built in the AI strength programme's AS3 ([AI and victory](Design-Ai-and-victory)).

### Vassals (built, M18b; merged 2026-11-24)

**M18b, vassalage** (`07 D279`; +713 lines of Rust, save v42, `00-status.md`):
- A vassal contract has four terms: **tax** (0, 5, 10, 15 or 25% of the vassal's monthly surplus), **levies** (none; defensive; all), **diplomacy rights** (full, or none: treaties only with its liege and the liege's federation) and the **subject type**.
- **Treaties the terms end carry no blame** (the owner's call, merged 2026-12-03, `07 D279`): when terms without diplomacy end a vassal's treaties with others, no broken-treaty or treaty-breaker opinion is booked against it; a treaty it ends by its own choice still costs it.

| Subject type | Tax | Levies | Diplomacy | Perk |
|---|---|---|---|---|
| Protectorate | 0% | none | none | techs its liege knows cost it 25% less |
| Tributary | 15% | none | full | none; buys peace with credits |
| Vassal | 10% | all | none | its fleet power counts toward its liege's in AI threat estimates (the persona's fief terms, `07 D138`) |

- A vassal cannot declare war except for independence; the liege may not declare on it; an attack on a vassal calls its liege, whose refusal frees it. Each term harsher than none costs the vassal's opinion of its liege ("Terms" −10 per tax step, −10 per levy step, −15 for no diplomacy).
- **Renegotiation:** either side proposes new terms once per 10 years per pair, accepted by score; a liege may instead impose them for 100 influence and "Terms imposed" −50 opinion decaying over 10 years (the owner's answer, A).
- **Offers:** an AI with ≥ 3× a bordering empire's fleet power offers the subject type worth most to itself whose acceptance score is above 0; the player offers and receives offers the same way.
- **War goals:** vassalise (surrender makes the loser a Vassal), liberate (frees a vassal of the target), disarm (disbands the loser's fleets above half its pre-war power); vassalise costs influence like a claim.
- **Independence:** a vassal whose fleet power exceeds its liege's ÷ 1.5 and whose opinion is under −50 declares a war of independence; or buys out for 1,000 influence; or goes free when its liege is destroyed, refuses its defence or becomes a vassal itself.
- Domination victory counts vassals' pops (M18b as built, `07 D279`; [AI and victory](Design-Ai-and-victory)).
- **The tax's base.** A vassal's tax is a share of its surplus: its 30-day income less its committed upkeep, so a vassal at a loss pays nothing (the owner, 2026-12-03, `07 D308`). Federation dues and the lords' keep are levied on taxes, issuance and stations (income rows 0–3), not on sales turnover (`07 D290 §13`).
- **The Incursion's plea** (IN3, 2026-12-17): an empire left with half or less of the colonies it held when the Incursion began may plead to become a free AI empire's subject ([Events and crises](Design-Events-and-crises)).

### Federations (built, M18c; merged 2026-11-24)

**M18c, federations** (`07 D279`; +705 lines of Rust, save v44, `00-status.md`): founded by two empires holding an alliance, or by a pair that fought the Incursion together to 100 on that opinion row (IN3); others join by the president's invitation and a weighted vote; up to 6 members. The president rotates every 10 years to the member with the highest contribution over the term. A member's vote weight is `(fleet_i ÷ Σfleet + dipl_i ÷ Σdipl + econ_i ÷ Σecon) ÷ 3`, where diplomatic weight is `1 + treaties held + Σ max(0, opinion of it) ÷ 100` and economic weight the monthly credit income. More than half the total weight carries a vote. Wars, laws, invitations and expulsions vote this way; an attacked member calls every member. As built (`07 D279`, M18c's build calls): AI members vote at the motion and the player's vote waits 30 days (unanswered is no); only the president moves; a carried war binds every member; dues are 2% of income from the founding; a fallen member or a foreign liege's subject leaves at no cost, and under two members the federation ends. The federation is a section of the diplomacy screen. The AI proposes founding to an ally of 10 years' trust; a president moves to expel the member it likes least once under −50, else invites the defensive partner it likes most; a target's federation members count in its strength (`07 D279`, M18c call 7).

### Designed, not built: M18d–e (`07 D279`)

M18d was placed after track C's navy scale-up (`07 D290`) and H2 (DESIGN, 2026-11-25). Neither phase is on a track as of 2026-12-21.

**M18d, laws** (about 600 lines), each voted once per law per 10 years:

| Law | Effect |
|---|---|
| Centralisation | Loose / Federal / Union: dues ceiling 2 / 5 / 10%, leaving costs −50 / −100 / −200 opinion; at Union no treaties outside the federation and the president may declare a defensive war without a vote |
| Free trade | no tariffs between members; their hubs link as pact trees do |
| Shared sensors | every member sees what every member senses |
| Common migration | a migration treaty between every pair |
| Shared research pool | a tech any member knows costs each other member 25% less |
| Common currency (Federal) | the members' price indices merge; imports between members pay at ratio 1 |
| Shared fleet (Federal) | dues and ship donations fund a fleet owned by the president's empire, commanded in every federation war, passed on rotation, returned to donors on repeal |

**M18e, intel** (about 300 lines), for the player only (the AI reads the truth): level 0 unknown, 1 contact (name, capital, colony count, fleet strength as a band), 2 relations (any treaty other than rivalry, a vassal tie, or a foothold: exact fleet power, economy and tech counts, treaties), 3 deep (alliance, federation, liege–vassal, or Espionage rank 3 with a foothold: parties, plots, planning-day intent). Espionage adds one level from rank 2 with a foothold.

### RTS and TB

Every act is a command applied on the next tick or turn. An AI answers a proposal at once; its offers and peace terms wait for the player in the diplomacy screen. AI proposals, calls, votes and renegotiations run on planning days; tax, dues and the federation treasury on the economic day. In TB the player's 30-day answer windows span turns, and the turn report lists treaties, calls, votes and payments (`05 M10`, `07 D279` rule 16).

## Key decisions

| Decision | What was decided | Date | Source |
|---|---|---|---|
| War consequence preview | Before declaring, the Diplomacy screen shows read-only who would join each side and the opinion cost (`Query::Consequence`); the opinion of you is listed by line; the AI's own war choice is unchanged | 2026-12-05 | `07 D316`, question 43 |
| Opinion and treaties as built | Opinion computed when read with named terms; treaties as ledger bits; pact imports need credits; closed borders | 2026-11-14 | `07 D111` |
| Wars | Wars as rows; score and exhaustion computed per `01 §11.3`; both sides at 100 end in the status quo; 10-year truce | 2026-11-14 | `07 D112` |
| Starbase capture | A starbase at hull 0 passes to the hostile empire at 10% hull (`D113`), once no armed hostile ship still fights there (`D149`) | 2026-11-14, 2026-11-16 | `07 D113`, `D149` |
| Allied Hyperspace Locks | Read as open borders until alliances; since 2026-12-22 allies share them too | 2026-11-14 | `07 D114`, `D327` |
| AI commercial pacts | From year 25, with 2 hubs and the reserve met on both sides (replaces `07 D116`'s "no commercial pact of its own") | 2026-11-18 | `07 D242` |
| Pact trade protects the importer | Domestic sources first; pact imports capped at 0.25 of 30-day income | 2026-11-17 | `07 D236` |
| Embargo | Closes a pact for 5 years, bars a new one; −50 / −10 opinion | 2026-11-21 | `07 D275` call 6 |
| Alliances and calls | Alliances join offensive wars too; refusing an offensive call −10, a defensive one −50 | 2026-11-22 | `07 D279` answer 1 |
| Vassal terms | Negotiable (tax, levies, diplomacy, subject type); offers by the strong; three subject types; propose or impose | 2026-11-22 | `07 D279` answers 2–3, vassal choices A and A |
| Federations | Shared fleet as a policy funded by dues and donations; votes by fleet, diplomatic and economic shares (replaces `01 §11.4`'s "weights by fleet power"); the larger law set | 2026-11-22 | `07 D279` answers 4–6 |
| Intel | For the player only | 2026-11-22 | `07 D279` answer 7 |
| War-hawk weight | A governing coalition's Militarist or Pacifist lean scales the AI's war ratio | 2026-11-20 | `07 D217` |
| Starbase defeat | Capture stays; every fleet of the losing empire in the system retreats at capture (built in ST1, merged 2026-11-24) | 2026-11-23 | `07 D284` call 3 |
| M18c's build calls | AI members vote at the motion, the player's vote waits 30 days; the fleet share reads military ships; 2% dues from the founding; a carried war binds every member; the federation as a section of the diplomacy screen | 2026-11-24 | `07 D279` M18c calls 1–9, DESIGN |
| Dues base | Federation dues and the lords' keep levied on taxes, issuance and stations (income rows 0–3) | 2026-11-25 | `07 D290 §13`, `D279` |
| Vassal tax base | A share of the vassal's surplus, not of its gross taxes | 2026-12-03 | `07 D308` |
| Machine Uprising peace | A fourth peace term, Ally (white peace plus a defensive pact) | 2026-11-27 | `07 D287`, DESIGN |
| Great works and capture | Works follow their colony on capture; `RazeWork`; Waygates closed at war | 2026-11-29 | `07 D277 §26` |
| War-time route refresh | A war declared or joined refreshes the new side's hyperspace routes, so crossing routes intercept | 2026-11-30 | the owner, DESIGN 2026-11-30 |
| Partisans | Only in colonies taken in a war, while it lasts; a rising is sized against the colony's defence | 2026-12-15 | `07 D323` |
| The Incursion's truce | An AI starts no war, claim or federation war on an empire that fought the Incursion beside it | 2026-12-17 | `07 D287` |
| An empire without a planet | A year to find a new home, then it falls; the player's never does | 2026-12-25 | `07 D349` |
| A lost capital | The most populous other planet takes its place at once; the player may choose another | 2026-12-25 | `07 D351` |
| Coalitions | Aggression draws pacts and coalitions; peaceful growth does not (designed, AS3) | 2026-11-29 | `07 D303` AS-5 |

## Not yet built or still open

- **M18d–e:** federation laws and intel.
- **`tools det`'s scripted federation war** (`05 M18`'s acceptance; not in `tools` as of 2026-12-21).
- **Defensive pact, alliance and federation bench rows:** a declaration with a full federation on each side, and the AI plan max with alliances, vassals and federations formed, within 5% of main (`07 D279`); not in at M18c's merge.
- **Coalitions and the aggression record** (`07 D303` AS-5, `docs/25 §3.5`) are designed for AS3, with a save bump; not built ([AI and victory](Design-Ai-and-victory)).
- **The Stormcaller's casus belli** is not built (`07 D277 §23`, O3-b).
- **Espionage beyond FC4's operations** is M18e's intel.
- **The AI's own war-joining** (RB1 and RB1-lite: a front budget and the dogpile rule of `07 D316`) is built on parked branches and not merged; the AI's war choice is as described above (28 AI robustness).
- **Refugees from the crisis** (an idea of 2026-12-26, **not designed**): an empire that lost everything to the crisis settles far away from it, for example in a friend's space. Under today's rule all fourteen such empires in 24 games fell, and in the trials with more time or materials the crisis took the new planet again nearly every time (`07 D349`).

## Sources

- 01 §11 Diplomacy and war, 01 §4.2 Interstellar exploration (first contact)
- 05 M10, 05 1.0 milestones (M18)
- 07 decisions: `D80`, `D85`, `D110`–`D116`, `D142`, `D149`, `D217`, `D219`, `D235`–`D237`, `D242`, `D275`, `D277` (§8, §23, §25, §26, §28), `D279`, `D284`, `D287`, `D290` (§13), `D303`, `D308`, `D316`, `D322`, `D323`
- 19 Factions and characters (§6 war load)
- 25 AI strength (§3.5 coalitions)
- DESIGN.md (M10 autonomous calls, change log: M18c's calls, the tribute base, the war-time route refresh)
- 00-status.md (merge records for M10, M17b, M18a, M18b, M18c, ST1, M20d, O5, O6a and the war-time route refresh)

## Related pages

- [Overview](Overview)
- [Factions and characters](Design-Factions-and-characters)
- [AI and victory](Design-Ai-and-victory)
- [Combat](Design-Combat)
- [Ground combat](Design-Ground-combat)
- [Starbases](Design-Starbases)
- [Megastructures](Design-Megastructures)
- [Trade and logistics](Design-Trade-and-logistics)
- [Galaxy and hyperspace](Design-Galaxy-and-hyperspace)
- [Pops and society](Design-Pops-and-society)
- [Events and crises](Design-Events-and-crises)
