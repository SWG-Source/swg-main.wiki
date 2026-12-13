# Game Updates 22 and 23

The last weeks of Star Wars Galaxies, from Game Update 22 (Thursday 17 November 2011) to the server shutdown at 21:00 PST on Thursday 15 December 2011. GU22 brought Wookiee Life Day 2011 and a second balance pass on atmospheric air-to-ground combat. Hotfix 22.1 (22 November) undid part of that pass. Hotfixes 22.2 (pilot ground bombing) and 22.3 (Communications Specialist data disks) survive only as later tracker transcriptions. SOE's 1 December post "More Information About December 15th" and Game Update 23 (13 December) set out the end of the Galactic Civil War: the score freeze, Jabba's event at the Sarlacc Pit, and the final-day battles at Endor, Coronet and Theed. This page set records what changed on live and how SWG-Source `master` compares as of 13 December 2026.

## Key findings

1. **Dates.** GU22 Thu 17 Nov; 22.1 Tue 22 Nov; 22.2 index date 29 Nov; the 1 Dec schedule post; 22.3 index date 8 Dec; GU23 Tue 13 Dec; score freeze Wed 14 Dec 21:00 PST; final restart Thu 15 Dec 04:00 PST; servers closed Thu 15 Dec 21:00 PST, which is already 16 December in UTC.
2. **The catalogue has only 16 requirement rows** for this period: 12 for GU22, 2 for 22.1, 2 for GU23, none for 22.2 or 22.3 (no primary text).
3. **Ship guns against ground players, final form:** energy damage mitigated by ground armour and its bonuses (GU22), with the ship gun's Vs. Armor rating raised 35 % against characters (22.1).
4. **No speed gate on player hits in the final game.** GU22 required the ship to move faster than about run speed to hit characters; 22.1 removed that five days later. Whether the separate 21.5 rat gate was also lifted is unknown.
5. **Shoulder launcher, final form:** a cooldown per launcher, at most two cooling at once, a shared 2-3 second warm-up, and a permanent x1.85 Weapon Overload.
6. **Combat spam** was added for ship-gun hits on characters and for missile hits on ships.
7. **22.2 ground bombing** (tracker text only): pilot-fired space bombs, aim point 250-500 m away, 32 m area damage with falloff, a marker and an enemy warning. Static analysis of the client suggests 22.2 may have gone live around 12-15 December rather than 29 November.
8. **22.3** (tracker text only): five encrypted data disks combine into battle plans that Traders can decrypt and hand in to Communications Specialists on Yavin 4 and at Moenia.
9. **GU23 contained no mechanic changes,** only the final-event schedule.
10. **Life Day 2011:** Dearic, Wayfar and Doaba Guerfel decorated; faction Life Day vendors also stocked Empire Day or Remembrance Day items and Love Day items; Saun Dann stocked Galactic Moon Festival and Love Day items.
11. **Mutant Acklay** got a new colour combination; a vehicle garage repair problem and a targeting problem were fixed (neither described).

## How SWG-Source master compares

**What it has.** The GU22 launcher rules: per-launcher cooldown, two cooling at most, a shared 2.5 s warm-up and a flat x1.85 multiplier (`atmospheric_missile_launcher.java` :19-21, :225-232, :278-280, :323-332). The Life Day 2011 badge and six gift years (`lifeday_tree.java:21`, 2018 commits). Server templates for the end-of-war NPCs, ships, buildings and final data disks, with no logic using them. A visual-only space-bomb path in the engine (src PR #58, off by default).

**What it lacks.** Ground armour mitigation of ship-gun damage and its combat spam (GU-22.0-007); the 22.1 Vs. Armor +35 % (GU-22.1-004); the Empire Day, Remembrance Day, Love Day and GMF stock on the Life Day vendors; the Mutant Acklay colour; 22.2 bombing gameplay (damage, area, marker, warning, 250-500 m window); 22.3 data-disk gameplay; the score freeze and winner notice; the Jabba, Endor, Coronet and Theed final events; anything that grants the `eow_*` collection slots.

**Where it differs from live.**
- **Speed gate on players.** `canShipGunDamageGroundPlayer` ends with `checkShipToGroundSpeed` at `atmospheric_flight.java:287`, so ship guns only damage players from a ship moving faster than 7 m/s. That is the GU22 rule that 22.1 removed; SWG-Source contradicts the final-day state.
- **Ship-gun damage formula.** Weapon damage x efficiency x Vs. Armor x an unsourced 0.5, applied with no armour mitigation (`atmospheric_flight.java` :300-306; `base_player.java` `OnShipWasHit`).
- **Launcher targets.** Only opposing Rebel and Imperial special-forces players can fire at ships (`atmospheric_flight.java` :79-128); live allowed every PvP form.
- **Commando restriction.** Space-bomb ammo needs Commando to *load* as well as fire (`atmospheric_missile_launcher.java` :196, :316); live restricted only firing.
- **Launcher identity.** A new weapon template and a `/fireAtmosphericMissile` command instead of the 2011 client's `shared_ground_air_rocket.iff` item and `LoadGroundMissileLauncher` path. Whether the retail client can drive SWG-Source's version is not verified.
- **Space bombs** fire along the ship's forward vector from the normal missile path, not from the client's `FireMissileAtGround` message, and do no damage.

Details: [Requirements](Game-Updates-22-23-Requirements) and [Air-to-ground final rules](Game-Updates-22-23-Air-To-Ground-Final-Rules).

## Contents

- [Release timeline](Game-Updates-22-23-Release-Timeline): every date from GU22 to the shutdown
- [Patch notes](Game-Updates-22-23-Patch-Notes): every catalogued line with summary and fill-in slot, plus the 22.2, 22.3 and 1 December texts
- [Requirements](Game-Updates-22-23-Requirements): all 16 catalogue rows by subsystem, plus the uncatalogued items
- [Air-to-ground final rules](Game-Updates-22-23-Air-To-Ground-Final-Rules): the December 2011 rule set for ships against ground players, rule by rule against SWG-Source
- [The final day](Game-Updates-22-23-Final-Day): score freeze, events and shutdown
- [Open questions](Game-Updates-22-23-Open-Questions): contradictions and superseded rules
- [Appendix: tracker issues](Game-Updates-22-23-Appendix-Tracker-Issues)
- [Appendix: sources and ranking](Game-Updates-22-23-Appendix-Sources-And-Ranking)

Related: [Game Update 21](Game-Update-21) (the 21.6 rules GU22 changed) and [Atmospheric Flight](Atmospheric-Flight).

## Sources and confidence

GU22 and 22.1 come from SOE's *Current update* page (Wayback capture 20111124000421) and the GU22 forum post; GU23 and the 1 December post come from archived SOE forum topics. These are primary. The 22.2 and 22.3 texts were never archived; the only copies are 2021 transcriptions in SWG-Source qa-testing (#792, #793), so they are secondary, and the date and attribution of 22.3 rest on the tracker alone. All 16 catalogue rows are "extracted, unreviewed". SWG-Source statuses come from static reads of dsrc master `3ed6a44e8` and src `4659a0ac8`; no server or client was run. See [Sources and ranking](Game-Updates-22-23-Appendix-Sources-And-Ranking).
