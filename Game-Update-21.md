# Game Update 21

Game Update 21 went live on Thursday 15 September 2011. Its headline feature was **atmospheric flight**: players could launch their datapad starships over the ten original ground planets, carry crew, fight other ships and climb straight into space. Six hotfixes followed between 22 September and 10 November 2011 (21.1 to 21.6). They tuned the new Factional Strike Teams, added air-to-ground combat against invasion turrets, womp rats and finally other players (with a revived shoulder-fired missile launcher), and brought NPC raids, the 2011 Galactic Moon Festival and a set of item, quest and collection changes. A seventh hotfix (21.7, 12 November) is known only by its title. This page set records what changed on the live game and how SWG-Source `master` compares as of 13 December 2026, when the first atmospheric-flight slice was merged (dsrc PR #432, src PR #58, configs PR #9).

For the full research on the feature itself (history, video evidence, client analysis), see [Atmospheric Flight](Atmospheric-Flight).

## Key findings

1. **Date.** GU21 went live on 15 September 2011, not March 2011 (one wiki) or December (a 2011 postmortem video). The SOE news title, the first Wayback capture of the notes (23 September) and Test Center still running atmospheric flight on 26 August all agree.
2. **Scope.** The catalogue has 120 change lines for 21.0 to 21.6. 63 are atmospheric flight, 26 are GCW (strike teams, raids, scoring, bases) and 31 cover everything else.
3. **Planets.** Atmospheric flight was allowed on exactly ten planets: Corellia, Dantooine, Dathomir, Endor, Lok, Naboo, Rori, Talus, Tatooine and Yavin 4. AI-assisted review of gameplay videos saw flight on eight of them and none outside the list.
4. **Enter Space.** Above 6000 m the pilot got an ENTER SPACE button and picked a hyperspace point in the *matching* space zone (Rori led to Naboo space and Talus to Corellia space, since those planets have no space zone of their own).
5. **Airspace GCW.** 21.0 added ten "airspace" GCW score regions, one per planet, each weighted like one contested ground region. Special-forces ships gave their occupants factional presence.
6. **Restuss.** 21.2 added a size-based minimum altitude over the Restuss PvP zone. 21.6 exempted declared PvP ships and let same-faction special-forces players land from within 150 m of the ground.
7. **Air to ground PvE (21.3 to 21.5).** Ship guns (not missiles) could hit GCW invasion turrets within 500 m. The turrets fired chaff-able missiles back. In 21.5 rats and womp rats became gunnery targets for the new Ship Gun Mastery collection: no loot, and hits counted only above roughly run speed.
8. **Air to ground PvP (21.6).** Every PvP form worked between ships and ground players within 500 m, outside battlefields. Ground players fought back with a revived shoulder-fired missile launcher sold by faction recruiters and the Aurilia token vendor; only Commandos could fire space bombs from it.
9. **GU22 changed 21.6 again.** The shared launcher cooldown became per-launcher, ground armour began to mitigate ship guns, and a speed gate for hitting players was added in GU22 and then removed in Hotfix 22.1. See [Game Updates 22 and 23](Game-Updates-22-23).
10. **Factional Strike Teams** ("The Final Battle") got four group-size tiers, augmentation and RLS drops and a 30-minute despawn across 21.1, 21.2 and 21.5.
11. **NPC raids** on cities and settlements were announced in 21.3, with GCW-channel start notices, a wave-timing fix and faction-only badges in 21.4 and 21.5.
12. **Hotfix 21.7** has no surviving text anywhere.
13. **One line is missing from the catalogue:** the 21.5 Kor Vella raid fix.

## How SWG-Source master compares

**What it has.** The new atmospheric slice covers launch and landing (`atmospheric_flight.java` `launch()` :469, `land()` :621; `command_table_ground.tab` pilotShip :3, landShip :6, enterSpace :7), Enter Space above 6000 m (`ENTER_SPACE_ALTITUDE` :33, `enterSpace` :1026), POB crews drawn from the pilot's group, `/kickFromShip`, rat target practice with the Ship Gun Mastery badges (`atmospheric_target_practice.java`, `collection.tab` :369-374), air-to-ground ship-gun damage to players (`canShipGunDamageGroundPlayer` :269), the shoulder launcher (`atmospheric_missile_launcher.java`, recruiter row `gcw_rewards.tab` :178 at 165,000 credits), the ground ship-target commands, and the 500 m range (`GROUND_TO_AIR_RANGE` :27). Everything is gated by server config (`atmosphericFlightEnabled`, `atmosphericFlightPlanets`, `atmosphericFlightPvpEnabled`). Outside atmospheric flight it has the 2011 GMF badge and female Hutt costume (added in 2018), a configurable daily mission XP limit, and a removable-no-trade mechanism (2020) with no GU21 items in it yet.

**What it lacks.** Restuss airspace rules, the ten airspace GCW categories and special-forces presence (no `_airspace` string anywhere in dsrc), invasion turrets against ships, Factional Strike Teams, the GU21 raid changes, the GCW weight retune and three-times-weekly rank updates, player-base SF turret donation, the Jabba's Palace and Meatlump Hideout open entry, the data-disk and scavenger content, the GU21 no-trade-removable items and beast mutation x5 (`incubator.java` :40 still `2.0f`).

**Where it differs from live.**
- **Speed gate on players.** `canShipGunDamageGroundPlayer` ends with `checkShipToGroundSpeed` at `atmospheric_flight.java:287`, so ship guns must move faster than 7 m/s (`MINIMUM_SHIP_TO_GROUND_SPEED` :30) to damage ground *players*. That is the GU22 rule that Hotfix 22.1 removed five days later. On live, the gate applied only to rats in GU21.
- **Launcher targets.** `getGroundMissileTargetFailure` (`atmospheric_flight.java` :79-128) accepts only opposing Rebel and Imperial special-forces players. Live 21.6 enabled every PvP form (duel, bounty, guild war, guild squad, factional) between air and ground.
- **Enter Space destination.** `canEnterSpace` (:1047) accepts any hyperspace point in a `space_*` scene. Live required a point in the matching space zone.
- **Commando restriction.** Space-bomb ammo (types 12 and 13) needs `class_commando_phase4_master` to *load* as well as to fire (`atmospheric_missile_launcher.java` :196, :316). The 21.6 note restricts only firing.
- **Crew.** There is no `/inviteShip`; POB passengers are chosen from the pilot's group in a launch window (`getValidPobPassengers` :509). `/escapePod` is only in the space command table.
- **Motion check.** `canLaunch` refuses walking and running (:384) but not swimming, and does not check passengers.
- **Launcher cooldown.** SWG-Source implements the GU22 per-launcher form, which is the correct end state for December 2011.

Full per-row detail is on the requirement pages below; the comparison is summarised on [SWG-Source comparison](Game-Update-21-SWG-Source-Comparison).

## Contents

- [Release timeline](Game-Update-21-Release-Timeline): dates and sources for 21.0 to 21.7
- [Patch notes](Game-Update-21-Patch-Notes): every catalogued line with summary and fill-in slot
- [Atmospheric flight requirements](Game-Update-21-Atmospheric-Flight-Requirements): 64 rows
- [GCW requirements](Game-Update-21-GCW-Requirements): strike teams, raids, scoring, bases (26 rows)
- [Other requirements](Game-Update-21-Other-Requirements): events, collections, quests, items, space, missions (30 rows)
- [SWG-Source comparison](Game-Update-21-SWG-Source-Comparison): what master has, lacks, and does differently
- [Open questions](Game-Update-21-Open-Questions): contradictions, catalogue defects and superseded rules
- [Appendix: tracker issues](Game-Update-21-Appendix-Tracker-Issues)
- [Appendix: sources and ranking](Game-Update-21-Appendix-Sources-And-Ranking)

## Sources and confidence

The change list is the GU16-23 patch-note catalogue: 120 requirement rows and 14 release-notice rows, each an own-words paraphrase of one line of SOE's *Current update* page read from Wayback captures, with a SHA-256 of the exact line. Every row is marked "extracted, unreviewed". SWG-Source statuses come from reading dsrc master at `3ed6a44e8` and src at `4659a0ac8` (13 December 2026). They are static reads: no server or client was run. Rows marked UNKNOWN were not verified concretely, usually because the behaviour lives in the engine or client. Video verdicts come from AI-assisted review of 27 pre-2014 YouTube videos and are described on [Atmospheric Flight](Atmospheric-Flight). See [Sources and ranking](Game-Update-21-Appendix-Sources-And-Ranking) for how ranks were assigned.
