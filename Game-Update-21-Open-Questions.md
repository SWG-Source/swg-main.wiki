← [Game Update 21](Game-Update-21)

# Game Update 21: open questions and superseded rules

## Contradictions, catalogue defects and open questions

1. **Uncatalogued 21.5 line.** Line 7 of the 21.5 notes says the Kor Vella raids were fixed. It has no catalogue row because the extractor took it for a section heading, so GU-21.5-004 to -006 carry it as their category label instead. SWG-Source [qa-testing #764](https://github.com/SWG-Source/qa-testing/issues/764) does transcribe it. It needs its own row and a status; nobody has checked it.
2. **Are the 21.3 raids new?** The baseline classification judged the raid rows against the Ewok invasion script. The original 2013 code, though, already has `event/gcwraids` with Imperial and Rebel raid tables for Theed, Coronet, Bestine and Anchorhead, using the `imp_raid_start` and `reb_raid_start` string keys. The GU21 raids may be this older system switched back on rather than new content. The ABSENT statuses still hold for the specific changes checked, but the "new subject" reading of GU-21.4-010, GU-21.4-011 and GU-21.5-003 should be reviewed.
3. **Ship Gun Mastery data versus behaviour.** The baseline classification rates GU-21.5-012 ABSENT because the 2013 `collection.tab` had only gunship crafting rows. SWG-Source has had the `bdg_gunner_target_practice` rows since 2018 and now grants them from code, so the classification is out of date for this row.
4. **Speed gate on players.** SWG-Source applies the 7 m/s rat speed gate to ground players too (`atmospheric_flight.java` :28-30, comment "GU21.5/GU22"; `canShipGunDamageGroundPlayer` :287). That is the GU22 rule (GU-22.0-010), which Hotfix 22.1 removed five days later (GU-22.1-003). In the final-day game, hits on characters had no speed gate. Whether 22.1 also lifted the rat gate is unresolved.
5. **Launcher cooldown chain.** GU-21.6-011 (one cooldown shared by all launchers) was replaced by GU-22.0-008 (per launcher, at most two cooling). SWG-Source implements the GU22 form, which is right for December 2011, so its ABSENT on GU-21.6-011 is intended.
6. **Commando rule.** SWG-Source restricts both loading and firing of space bombs to Commandos. The 21.6 note restricts only firing.
7. **Ground-to-air eligibility.** The 21.6 notes enable every PvP form air to ground. SWG-Source's launcher accepts only opposing Rebel and Imperial special-forces players, so duel, bounty, guild war and guild squad PvP are refused on the ground-to-air side.
8. **Enter Space destination.** The 21.0 notes and the client both point to a hyperspace point in the corresponding space zone. SWG-Source accepts any `space_*` point.
9. **Unknown values.** The Restuss footprint and its size-to-height rule, the turret firing probabilities, the terrain-collision formula and the final GCW region weights are not published anywhere found. The 13 October 2011 feature post on the weight retune was not found. Other open points (what "6000 m" is measured from, whether `/kickFromShip` really was "existing", the 21.7 content) are tracked on [Atmospheric Flight](Atmospheric-Flight).
10. **Video evidence.** AI-assisted review of pre-2014 gameplay videos confirms the ten-planet list (eight seen, none outside it), an airspace GCW line on Test Center, launching, radial landing, terrain collision, factional air PvP and that any ship could fly. It refines the launch height, the landing and storing behaviour, droid programs on Enter Space, and special-forces presence (seen in flight, with a delay of about 15 seconds). No video shows the turrets, rats, launcher, Restuss rules or crew commands.

## Superseded chains touching GU21

These links between catalogue rows were proposed by model-assisted comparison of the paraphrases and have not been reviewed.

| from | to | relation (confidence) | what changes |
|---|---|---|---|
| GU-21.0-014 | GU-21.6-004 | extends scope (medium) | PvP forms extended to air-to-ground |
| GU-21.0-014 | GU-21.6-021 | narrows scope (medium) | /spacepvp* barred in Restuss airspace |
| GU-21.0-019 | GU-21.6-020 | extends scope (low) | air-to-ground PvP also scores to space PvP and airspace |
| GU-21.1-004 | GU-21.2-012 | modifies value (low) | the solo strike team becomes a tier |
| GU-21.1-006 | GU-21.2-012 | modifies value (medium) | group-size scaling becomes four tiers |
| GU-21.2-003 | GU-21.6-023 | narrows scope (high) | factional and helper PvP ships exempt from the Restuss floor |
| GU-21.2-006 | GU-21.3-013 | re-fix (medium) | a second relocation cause fixed |
| GU-21.3-007 | GU-21.4-013 | extends scope (high) | Space Bomb 1 and 2 added against gunships |
| GU-21.3-009 | GU-21.4-014 | modifies value (medium) | fewer missiles at fast non-gunships |
| GU-21.3-016 | GU-21.4-015 | re-fix (high) | inventory-full warning fixed again |
| GU-21.4-010 | GU-21.5-003 | narrows scope (medium) | Halloween raids lose the rarest RLS drops |
| GU-21.4-012 | GU-21.5-005 | re-fix (high) | wave-pause fix reissued |
| GU-21.6-006 | GU-22.0-010 | narrows scope (medium) | ship hits on characters need run speed (then removed by GU-22.1-003) |
| GU-21.6-010 | GU-22.0-008 | modifies value (medium) | per-launcher cooldown, two at most |
| GU-21.6-011 | GU-22.0-008 | replaces (high) | shared cooldown replaced |
| GU-21.6-014 | GU-22.1-004 | modifies value (high) | Vs. Armor +35 % against characters |
| GU-21.6-016 | GU-22.0-007 | reverts (high) | ground armour now mitigates ship guns |

The resulting December 2011 rules for air-to-ground combat are on [Game Updates 22 and 23](Game-Updates-22-23).
