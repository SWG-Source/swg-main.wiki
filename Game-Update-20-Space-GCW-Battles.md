← [Game Update 20 (2011) and its hotfixes](Game-Update-20)

# GU20: Space GCW battles ("GCW2"), tokens and vendors

Game Update 20 (2011-08-18) made space a Galactic Civil War front. In five space zones (Tatooine, Corellia, Naboo, Lok and Dantooine) each faction's station came under capital-ship attack every three hours, alternating between battles open to Combatants and battles for Special Forces only. Players qualified by killing an NPC ship or hitting the enemy capital ship. They could damage capital-ship shields and armour but not components or chassis, which only other capital ships and stations could hurt. Participation paid tokens and GCW points, with more for winning and for Special Forces battles. Tokens were spent at a Rebel vendor at the Rori Rebel Military Outpost and an Imperial vendor at the Talus Imperial Military Outpost on ship schematics (300 tokens), ship deeds (1000 tokens), components and other items. A new `/spacebattlestatus` command reported the time to the next battle, and Ace pilot collections were added. Hotfix 20.1 let POB ships carry a crew of 5 without cutting the payout, and made ships above tier 5 grant GCW points; Hotfix 20.2 moved the Talus vendor out of the wall.

**SWG-Source master has most of this system.** It was rebuilt in 2018 from the 2010 source plus the client data: `script/systems/gcw/space/battle_controller.java`, `battle_spawner.java`, `capital_ship.java`, `support_ship.java`, `datatables/npc/space/space_gcw_hero.tab`, the vendor tables, NPCs and conversations, `/spacebattlestatus`, and the battle-point buildout objects. Key commits: `5b25270ea` (2018-01-16), `c22c7e20b` (2018-02-22), `642cc82cb` (2018-02-25), `9959e1ce8` (2018-03-17, "Completed Space GCW restoration"), `f95d1663d` (2018-03-24, vendors), `c24020322` (2018-07-25, GCW points for fighters), and fixes `e71af2826` / `18baed6b0` (2024-10-08) and `82cc3101f` (2024-12-28). Its token rates, battle composition and vendor prices are SWG-Source reconstructions, not confirmed SOE values.

Paths are under `sku.0/sys.server/compiled/game/` (or `sku.0/sys.shared/compiled/game/` for shared datatables) in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`. The grade column is explained on [Appendix: Sources and Grading](Game-Update-20-Appendix-Sources-and-Grading).

## Bug on master: POB crews above the ceiling get 0 GCW points

`script/systems/gcw/space/battle_spawner.java:547` (full path `sku.0/sys.server/compiled/game/script/systems/gcw/space/battle_spawner.java`):

```java
float pointAdjustment = (playerCount > playerCeiling ? playerCeiling / playerCount : 1);
```

`playerCeiling` and `playerCount` are both `int`, so `playerCeiling / playerCount` is integer division. Whenever the crew is larger than the ceiling the result is 0, and the whole crew gets **0 GCW points** instead of a reduced share. Tokens are not affected. The fix is a float division:

```java
float pointAdjustment = (playerCount > playerCeiling ? (float) playerCeiling / playerCount : 1);
```

Separately, the default ceiling is 4 (`DEFAULT_POB_PLAYER_CEILING`, `battle_spawner.java:29`, config key `spaceGcwPobPlayerCeiling`, read at `:836`), while Hotfix 20.1 says a POB crew of 5 should get the full payout. Setting the default to 5 would match live. Neither change has been run on a server.

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-20.0-003 | 20.0 | Heading: Game Update 20, Galactic Civil War 2 - Space. | announcement; not testable | N/A | Heading line. | - |
| GU-20.0-004 | 20.0 | Space becomes a GCW front: dynamic battles where players fight with or against Ace pilots Boba Fett, Luke Skywalker and Darth Vader. | announcement; not testable | N/A | Marketing summary of the lines below. Vader, Luke and Fett are in `datatables/npc/space/space_gcw_hero.tab`, used only in battles. | - |
| GU-20.0-005 | 20.0 | Players defend or attack faction capital ships in large space battles. | announcement; not testable | N/A | Summary of GU-20.0-009 to 014. | - |
| GU-20.0-006 | 20.0 | Space battles reward new craftable ships and components; tokens are spent at new vendors on Talus and Rori. | reward item; T; 2010: ABSENT, high, i4, c2 | PRESENT | Tokens awarded at `battle_spawner.java:606` (`item_<faction>_station_token_01_01`); vendors `datatables/item/vendor/space_gcw_stuff_{rebel,imperial}.tab`. | - |
| GU-20.0-009 | 20.0 | The Tatooine, Corellia, Naboo, Lok and Dantooine space zones spawn capital ships for each faction. | mechanic; T; 2010: ABSENT, medium, i4, c1 | PRESENT | `battle_controller.java:25-31` `BATTLE_SCENES` = space_tatooine, space_corellia, space_dantooine, space_lok, space_naboo; capital ships `object/ship/spacestation_{imperial,rebel}_gcw.tpf`. | - |
| GU-20.0-010 | 20.0 | Each station is attacked every three hours. | mechanic; T; 2010: ABSENT, medium, i4, c1 | PRESENT | `battle_controller.java:10-14` `DEFAULT_*_DELAY` = 3 hours, staggered 0/2/0/2/4; configurable. | - |
| GU-20.0-011 | 20.0 | Each zone alternates between battles requiring Combatant and Special Forces status. | mechanic; T; 2010: ABSENT, medium, i3, c1 | PRESENT | Alternates PvE/PvP each battle (`battle_controller.java:137-147`); PvP battles credit only declared players (`capital_ship.java:19-21`, `combat_ship.java:208` `intPvPDamageOnly`). | - |
| GU-20.0-012 | 20.0 | Participation counts once the player has killed an NPC ship or hit the enemy capital ship. | mechanic; T; 2010: ABSENT, medium, i3, c1 | PRESENT | Qualification on hitting the enemy capital ship (`capital_ship.java:10-41`) or destroying a support ship (`support_ship.java:26-35`). | - |
| GU-20.0-013 | 20.0 | Players cannot damage capital ship or station components or chassis; only another capital ship or station can damage the chassis. | mechanic; T; 2010: ABSENT, medium, i3, c1 | PARTIAL | Capital-ship components are made untargetable (`battle_spawner.java:204-211`); no explicit rule blocks player damage to the chassis. | - |
| GU-20.0-014 | 20.0 | Players can damage capital ship shields and armour, and stop enemy ships attacking their own capital ship. | mechanic; T; 2010: ABSENT, medium, i3, c1 | UNKNOWN | No battle-specific shield or armour rule; the default space combat path presumably applies, not verified. | - |
| GU-20.0-015 | 20.0 | Space battle points of interest are added to each system. | mechanic; T; 2010: ABSENT, medium, i2, c1 | PRESENT | `object/tangible/space/content_infrastructure/space_gcw_battle_point` placed in `space_zones/buildout/space_tatooine.tab:640`, `space_corellia.tab:598`, `space_naboo.tab:1146`, `space_lok.tab:684`, `space_dantooine.tab:1409`. Map/POI display not checked. | - |
| GU-20.0-016 | 20.0 | New `/spacebattlestatus` reports the time to the next battle in the current system; with a zone name (e.g. `dantooine`) it reports that zone. | mechanic; T; 2010: ABSENT, high, i2, c3, R | PRESENT | `sys.shared/.../command/command_table_space.tab:57` (`cmdBattleStatus`); handler `script/space/combat/combat_ship_player.java:2668`; granted in `skills.tab:603,622,641`; added in `642cc82cb` (2018-02-25). | - |
| GU-20.0-017 | 20.0 | Participation pays tokens and GCW points, with more for winning and for Special Forces battles. | mechanic; T; 2010: ABSENT, medium, i3, c1 | PRESENT | `battle_spawner.java:21-32`: token award 25, point award 2500, PvP x2, win x2 (config keys `spaceGcw*`). Superseded in part by GU-20.1-013. | - |
| GU-20.0-018 | 20.0 | A Rebel space token vendor stands at the Rori Rebel Military Outpost. | mechanic; T; 2010: ABSENT, high, i3, c1 | PRESENT | `mob/creatures.tab:6681` `rebel_vendor_gcw2`; spawner `buildout/rori/rori_6_1_ws.tab:219` (that this is the Rebel Military Outpost was not checked); conversation `script/conversation/rebel_space_gcw_vendor.java`. | - |
| GU-20.0-019 | 20.0 | An Imperial space token vendor stands at the Talus Imperial Military Outpost. | mechanic; T; 2010: ABSENT, high, i3, c1 | PRESENT | `mob/creatures.tab:6682` `imperial_vendor_gcw2`; spawner `buildout/talus/talus_3_6_ws.tab:1145`; `script/conversation/imperial_space_gcw_vendor.java`. | - |
| GU-20.0-020 | 20.0 | Both vendors sell new craftable ships, ship deeds, components and more. | reward item; T; 2010: ABSENT, high, i4, c2 | PRESENT | `space_gcw_stuff_rebel.tab` and `_imperial.tab`, 15 rows each (GCW2 schematics, `item_ship_deed_twing` / `havoc`, components, ace helmets and jackets); pilot certs `cert_starships_twing`, `_havoc`, `_tiedefender` in `skills.tab`. | - |
| GU-20.0-021 | 20.0 | Ship schematics cost 300 tokens and ship deeds 1000 tokens. | mechanic; T; 2010: ABSENT, medium, i2, c1 | PRESENT | `space_gcw_stuff_rebel.tab:7` schematic 300 tokens, `:10` deed 1000 tokens; same in the Imperial table. | - |
| GU-20.0-022 | 20.0 | Ace pilot collections are added. | content; T; 2010: ABSENT, high, i2, c2, R | ABSENT | `collection.tab` has no ace pilot collection rows (client rows `col_bdg_rebel_ace`, `col_bdg_convoy_ace`, `space_convoy_rebel_ace` are missing). | - |
| GU-20.1-013 | 20.1 | POB ships can carry a crew of 5 without reduced GCW and token payout. | mechanic; T; 2010: ABSENT, high, i2, c0 | PARTIAL (with a bug) | Ceiling defaults to 4 (`battle_spawner.java:29`, config `spaceGcwPobPlayerCeiling`, `:836`), and `:547` uses integer division so a crew above the ceiling gets 0 GCW points (see above). Not run. | [#716](https://github.com/SWG-Source/qa-testing/issues/716) (closed) |
| GU-20.1-014 | 20.1 | Neutral tier 7 duty missions tried to create an invalid neutral ace pilot; fixed. | bugfix; T; 2010: ABSENT, high, i2, c0 | ABSENT | Tier 7 duty missions do not exist on master, so the fix has no target. See [Space Combat and Duty Missions](Game-Update-20-Space-Combat-and-Duty-Missions). | [#716](https://github.com/SWG-Source/qa-testing/issues/716) (closed) |
| GU-20.1-015 | 20.1 | Tycho Celchu uses the correct taunt messages. | bugfix; T; 2010: ABSENT, high, i1, c2 | UNKNOWN | `space_gcw_hero.tab`: `tycho_celchu` uses `space/taunts/ace_reb_generic2`; the correct taunt file is not known. | [#716](https://github.com/SWG-Source/qa-testing/issues/716) (closed) |
| GU-20.1-016 | 20.1 | Ships above tier 5 grant GCW points when killed. | mechanic; T; 2010: ABSENT, high, i3, c0 | PRESENT | `library/gcw.java:1651-1663` parses any `tierN` (commits `c22c7e20b`, 2018-02-22, and `c24020322`, 2018-07-25). The 2010 code credited tier 1 to 5 only. | [#716](https://github.com/SWG-Source/qa-testing/issues/716) (closed) |
| GU-20.2-003 | 20.2 | The Talus Imperial GCW2 vendor no longer appears stuck in the wall. | bugfix; T; 2010: ABSENT, high, i1, c1 | UNKNOWN | Vendor spawner `buildout/talus/talus_3_6_ws.tab:1145`; wall clearance cannot be checked from source. #712 was closed 2022-03-22 with no linked commit. | [#712](https://github.com/SWG-Source/qa-testing/issues/712) (closed) |

## Notes

- **qa-testing #716** was closed on the grounds that the GCW2 hotfix items did not apply, because SWG-Source wrote the system itself. In fact GU-20.1-016 is present, GU-20.1-013 is not (and has the bug above), and GU-20.1-014 targets missions that do not exist on master.
- **GU-20.0-017 and GU-20.1-013.** The catalogue marks 017 as modified by 20.1-013 (medium confidence). Master implements the 20.0 behaviour with a configurable ceiling, not the 20.1 change.
- **No qa-testing issues** exist for GU-20.0-006 and 009 to 022; SWG-Source built the battle system and vendors itself.
- **Reconstructed values** on master (battle composition, token amounts, vendor prices other than 300/1000, component drop chances) are not from SOE notes. Treat them as reasonable guesses unless other evidence turns up.
