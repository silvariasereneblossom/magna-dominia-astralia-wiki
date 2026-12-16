# Track T, 2026-12-16: GP6 gated and merged; GP5's second try; GP5b scoped, probed twice, built, judged and gated (00:00 to 14:30 ET)

Track T: game length and pace (`docs/33`, `07 D322`). Earlier logs: none in the wiki; the track's notes are in the side-session notes folder (`track-t/`).

## Decisions and requests

- **The owner, 00:04 ET (through the spec session):** "Fix the endless rising first" (GP6: the AI seat strike and the stage-5 backstop, option 3, both).
- **The spec session, 03:01 ET:** GP6's tick judged on identical saved states, not on diverged worlds (option A); judge `45e95235…`.
- **The spec session, 06:09 ET:** GP5's second try on fresh seeds, judge re-hashed `88aeda9c…`; (d) kept as hashed.
- **The owner, 10:36 ET:** "Scale it to the mid-game" (option 1, the reward kept).
- **The spec session, 10:59 ET:** GP5b's brief approved, with the tribute rows cleared at seating and (d) one-sided.
- **The spec session, 11:15 ET:** "A threat that falls or stands depending on which neighbour it raids first is a coin toss" (option 2, the gathered strike).
- **The spec session, 11:28 ET:** `riseGuard` = 0.30, the smallest value that meets the rule's intent; fixed from there on.
- **The spec session, 12:24 ET:** (d) pops at share 1 read as a pass on the paired evidence: "A rising that costs one seed 20% is the threat the owner asked for."
- **T's own:** the garrison is a marauder fleet in the `blockade` stance rather than a new table field (no save change); the gathered strike is reached only when one fleet falls short of a garrisoned seat, so games without a second rising are unchanged.

## Done

- **GP6's tick on identical states:** PASS on the test host (median 1.006×, repeats within 0.8%); its gate passed; merged by the spec session as `34dd1140`.
- **GP5's second try:** J1 PASS; J2 FAIL. The second rising seated with no host against navies about 250× its seat, and the empire the first rising had raided struck it within the year in every seed.
- **GP5b:** judge `a12215c6…` hashed before any code. Two probes on the second test host fixed `riseGuard`: the first rule had no solution (AI fleets stay flat after the rise, capped by docking), and the second none in 0.10–0.25 (AI navies are nearly all idle). Code `b30709da`; J1 PASS at 300 and 450; J2 PASS on (a), (b) (median life 92 years), (c) (cost 0.44), (e) (1.016×), and (d) by the amendment.
- **GP5b's gate:** GATE EXIT 0 on `c88bf764` (main `fdcd891f` merged), the second test host, 14:19 to 14:28 ET: 804 tests run, 804 passed, 3 skipped; det unchanged (the goldens and the 450 row hold); trunk built. The first gate run (12:30) was killed by the dev PC restart at 12:45.

## Slips

- The first `riseGuard` rule assumed AI fleets would grow after the rise; the probe showed them flat. The second rule's cap sat below where median AIs stop clearing the bar. Both were caught by probes before any judged run.

## Open

- GP5b's merge (the spec session).
