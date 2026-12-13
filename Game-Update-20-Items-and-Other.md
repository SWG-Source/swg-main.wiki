← [Game Update 20 (2011) and its hotfixes](Game-Update-20)

# GU20: TCG items, Entertainer, Jedi, crafting and other lines

The remaining GU20 lines: trading-card-game (TCG) items flagged no-trade-removable and showing whether they have been used (20.1, 20.2), build-a-buff collection tuning (20.1), Jedi Meditation's resource-quality bonus (20.1), exceptional weapon components and language manuals on vendors (20.1), the incubator hydro fix (20.1), a Spy animation fix and HK-47 instance access (20.0). Subsystems: `items_no_trade`, `entertainer`, `jedi`, `crafting`, `chronicles`, `beast_master`, `spy`, `quest_content`, `collections` (the Ace pilot collections are on [Space GCW Battles](Game-Update-20-Space-GCW-Battles)).

Paths are under `sku.0/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`.

## TCG no-trade removal

SWG-Source added the no-trade-removable mechanism for GU16.9 (`script/item/special/no_trade_removable.java` and `sys.server/compiled/game/datatables/no_trade/no_trade_removable.tab`, commit `476b70543`, 2020-09-21). Its table lists 74 items, none of them TCG items, so the GU20 lines are still open.

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-20.1-018 | 20.1 | Combinable TCG loot items show in their examine window whether they have been used. | UI text; T; 2010: ABSENT, medium, i1, c0 | ABSENT | `script/systems/tcg/tcg_combine_tcg_items*.java` have no `OnGetAttributes`. | [#714](https://github.com/SWG-Source/qa-testing/issues/714) |
| GU-20.1-019 | 20.1 | All TCG items are flagged no-trade-removable. | mechanic; T; 2010: ABSENT, high, i3, c1 | PARTIAL | Mechanism present; no TCG items in `no_trade_removable.tab`. | [#714](https://github.com/SWG-Source/qa-testing/issues/714) |
| GU-20.2-004 | 20.2 | TCG loot vehicles in the datapad offer the remove-no-trade option. | mechanic; T; 2010: ABSENT, high, i2, c1 | PARTIAL | Mechanism present; no TCG vehicle entries; the datapad case (as opposed to inventory) was not checked. | [#711](https://github.com/SWG-Source/qa-testing/issues/711) |
| GU-20.2-005 | 20.2 | The Stuffed TaunTaun toy is flagged no-trade-removable. | mechanic; T; 2010: ABSENT, high, i1, c2 | PARTIAL | Mechanism present; Stuffed TaunTaun not in the table. | [#711](https://github.com/SWG-Source/qa-testing/issues/711) |

## Other lines

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-20.0-083 | 20.0 | Players with one-handed, unarmed or polearm weapons no longer look snared after Razor Slash or Ambush. | bugfix; T; 2010: UNKNOWN, low, i1, c1 | UNKNOWN | Animation columns are identical in the 2010 server data and the client, so this is probably client-side; not checked. | [#719](https://github.com/SWG-Source/qa-testing/issues/719) |
| GU-20.0-084 | 20.0 | The pilot flies players to the HK-47 instance without the quest line being finished. | mechanic; T; 2010: ABSENT, high, i2, c0 | ABSENT | `script/conversation/story_arc_chapter_three_pilot.java:19-33` only allows the instance on or after the quest step. | [#718](https://github.com/SWG-Source/qa-testing/issues/718) |
| GU-20.1-007 | 20.1 | Fix the incubator refusing a valid hydro. | bugfix; T; 2010: UNKNOWN, low, i2, c0 | UNKNOWN | Defect not located in the incubator library. | [#717](https://github.com/SWG-Source/qa-testing/issues/717) |
| GU-20.1-011 | 20.1 | Exceptional weapon crafting components can be bought from Heroic, battlefield and GCW vendors. | mechanic; T; 2010: ABSENT, high, i3, c1 | ABSENT | No `item_schematic_ex_*` or exceptional components in `master_item.tab` or the vendor tables. | [#724](https://github.com/SWG-Source/qa-testing/issues/724) |
| GU-20.1-012 | 20.1 | Language manuals can be bought from the Chronicles vendor. | mechanic; T; 2010: ABSENT, high, i1, c1 | ABSENT | No language manual items. Related: `skills.tab:684` `social_language_*` species lists are not widened (the Dec 2011 client lets more species learn Ithorian and Sullustan). | [#725](https://github.com/SWG-Source/qa-testing/issues/725) |
| GU-20.1-017 | 20.1 | Jedi Meditation gives a 2% bonus to resource quality. | mechanic; T; 2010: ABSENT, high, i2, c2, R | PRESENT | `buff.tab:845-847` all three `fs_meditate` ranks carry `expertise_resource_quality_increase` (final-day buff import `c63996b5f`, 2018-05-11). | [#715](https://github.com/SWG-Source/qa-testing/issues/715) (closed, qa-approved) |
| GU-20.1-020 | 20.1 | The build-a-buff collection lasts a shorter time. Dec 2011 client: 900 s (was 1800). | balance; T; 2010: ABSENT, medium, i1, c2, R | PRESENT | `buff.tab:1471` `col_ent_invis_buff_tracker`: 900. | [#713](https://github.com/SWG-Source/qa-testing/issues/713) |
| GU-20.1-021 | 20.1 | Build-a-buff collections are more likely to be obtained. | balance; T; 2010: ABSENT, medium, i1, c0 | ABSENT | `script/library/collection.java:40` `CONST_ROLL_CHANCE=50` (2010 value). | [#713](https://github.com/SWG-Source/qa-testing/issues/713) |

## Notes

- **Later change:** GU-20.1-019 is extended by GU-20.2-004 (medium confidence, model-assisted link) to TCG vehicles in the datapad.
- **Language manuals (GU-20.1-012)** are items; widening which species can speak a language is a related client-data change, not what the note describes.
- Related issue outside GU20: [qa-testing#749](https://github.com/SWG-Source/qa-testing/issues/749) (GU 21.6 Jedi no-trade-removable).
