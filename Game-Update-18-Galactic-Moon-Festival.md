← [Game Update 18 (2010) and its hotfixes](Game-Update-18)

# GU18: Galactic Moon Festival 2010, storyteller tokens and festival items

Game Update 18.0 (2010-10-21) brought back Jabba's Galactic Moon Festival (GMF), SWG's Halloween event, at the Moenia and Mos Eisley starports. Hotfix 18.1 added follow-ups, 18.2 fixed the festival jacket on Ithorians, and Hotfix 18.4 (2010-11-18) ended the event. This page covers every catalogued GU18 line in the `events`, `storyteller` and `items_no_trade` subsystems, apart from the free-week welcome messages, which are on [Free Week Fedora and Whip](Game-Update-18-Free-Week-Fedora-and-Whip).

SWG-Source master already has a 2009-style GMF (the `halloween_vendor` script and table, the trick device, the scene spawn tables) and later community additions tagged for 2010 and 2011. None of the 2010 storyteller-token rules, the undead mood or emotes, or the Afflicted Storyteller vendor exists on master.

Paths are under `sku.0/sys.server/compiled/game/` (scripts and server datatables) or `sku.0/sys.shared/compiled/game/` (shared datatables) in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8` (2026-12-13). The "grade" column is explained on [Appendix: Sources and Grading](Game-Update-18-Appendix-Sources-and-Grading).

## Festival content and rewards

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-18.0-001 | 18.0 | Jabba hosts the yearly, deliberately scary Galactic Moon Festival on Naboo and Tatooine. | highlight / announcement; not testable | N/A | Highlight text only. | - |
| GU-18.0-002 | 18.0 | The festival returns with spooky rewards and a new badge at the Moenia (4790, -4777) and Mos Eisley (3523, -4806) starports. | event content; T; 2010: PARTIAL, medium, i2, c1 | PARTIAL | `collection.tab:551-552` has `halloween_badge_10` and `_11` rows. `halloween_vendor.tab` adds 2010 and 2011 rows (Sayormi painting, pheromone schematics, costumes) via `27535b1b7` and `0074b051d`. `halloween_vendor.java:101-325` grants `halloween_badge_11` (the 2011 badge); nothing grants `halloween_badge_10`. | [qa#435](https://github.com/SWG-Source/qa-testing/issues/435) |
| GU-18.0-003 | 18.0 | A new `/mood undead` is available for the festival. | event content; T; 2010: ABSENT, high, i1, c1 | ABSENT | `chat/mood_types.mif`: no "undead" entry. The issue has two comments reporting "unknown mood type" in the debug log. | [qa#434](https://github.com/SWG-Source/qa-testing/issues/434) |
| GU-18.0-004 | 18.0 | New emotes `/undead_claw` and `/undead_crouch`. | event content; T; 2010: ABSENT, high, i1, c3 | ABSENT | No `undead_claw` or `undead_crouch` in the chat or command datatables. | [qa#433](https://github.com/SWG-Source/qa-testing/issues/433) |
| GU-18.0-005 | 18.0 | A mysterious Afflicted Storyteller vendor at the festival sells familiar and new rewards. | event content; T; 2010: ABSENT, medium, i2, c1 | ABSENT | The only "afflicted" NPCs are the outbreak (Death Troopers) ones; there is no storyteller vendor. Its stock is unknown. | [qa#432](https://github.com/SWG-Source/qa-testing/issues/432) |
| GU-18.0-009 | 18.0 | Earning the new festival badge unlocks a surprise item. | event content; T; 2010: ABSENT, medium, i1, c1 | PARTIAL | Badge row only, and the vendor grants the 2011 badge. A possible candidate for the surprise is `item_ponda_halloween_hand` (sold for credits, row tagged 2011), but that it is the surprise is not established. | [qa#428](https://github.com/SWG-Source/qa-testing/issues/428) |
| GU-18.0-010 | 18.0 | More than one projector can be upgraded to tier 3; Z'ozpheratu offers the upgrade to anyone holding a tier 2 projector. | mechanic; T; 2010: ABSENT, high, i2, c0 | PARTIAL | `halloween_vendor.java:54-75` keeps the one-time gate (`received_halloween_reward`). `trick_device.java:421-432` frees the slot when a tier 3 projector is destroyed, which is a different rule from live. | [qa#427](https://github.com/SWG-Source/qa-testing/issues/427) |
| GU-18.0-011 | 18.0 | Bat and Spider Pheromone schematics from Z'ozpheratu craft stacks of 50 to 100. | reward item; T; 2010: ABSENT, high, i1, c1 | PARTIAL | `object/draft_schematic/item/theme_park/item_{bat,spider}_pheromone.tpf` (crafts `gmf_crafted_*_pheromone`) and `halloween_vendor.tab:30-31` schematic rows (`0074b051d`). The 50-100 stack size was not checked. | [qa#426](https://github.com/SWG-Source/qa-testing/issues/426) |
| GU-18.0-013 | 18.0 | Spider Web Decoration Style III is renamed from its wrong "Style II" name. | bugfix; T; 2010: ABSENT, high, i1, c1 | ABSENT | `master_item.tab:5819` (`item_event_halloween_spider_web_03`) still says "Style II". The display name comes from the client `static_item_n` string table, so the in-game effect was not confirmed. | [qa#424](https://github.com/SWG-Source/qa-testing/issues/424) |
| GU-18.0-014 | 18.0 | Pointer to a news item about the festival's return. | announcement; not testable | N/A | Link to SOE news item 68959. | - |
| GU-18.0-015 | 18.0 | Table-of-contents heading for GU17 (Empire Day VII) and Hotfix 17.1, captured as a row. | announcement; not testable | N/A | Not GU18 content. | - |
| GU-18.1-001 | 18.1 | `/mood undead` gains undead walk and run animations. | event content; T; 2010: ABSENT, medium, i1, c1 | ABSENT | No undead mood exists; the animations are client assets. | [qa#423](https://github.com/SWG-Source/qa-testing/issues/423) |
| GU-18.1-002 | 18.1 | Ponda Baba's arm has a cooldown independent of the Biological and Synapse Focus Crystals. | bugfix; T; 2010: ABSENT, low, i1, c1 | PRESENT | `buff.tab:1932` `scary_halloween_hand` sits in its own buff group `event_halloween_hand`; `item_stats.tab:4785` `item_ponda_halloween_hand` (`091a377f1`, `adc5ae0d0`). The values are not dated to 2010. | [qa#422](https://github.com/SWG-Source/qa-testing/issues/422) |
| GU-18.1-003 | 18.1 | Ponda Baba's arm cooldown is 11 hours. | balance; T; 2010: ABSENT, medium, i1, c0 | PRESENT | `item_stats.tab:4785` reuse time 39600 s (11 h) on `item_ponda_halloween_hand`. | [qa#421](https://github.com/SWG-Source/qa-testing/issues/421) |
| GU-18.1-004 | 18.1 | The Galactic Moon Festival Painting is renamed "The Sayormi Witch". | UI text; T; 2010: ABSENT, high, i1, c2 | PARTIAL | Master adds a separate row, `master_item.tab:8487` `item_painting_sayormi_witch_gmf_2010` (`gmf_painting_2010.iff`), sold at `halloween_vendor.tab:29`, but its name column reads "Corellian Seaside". The original painting row is unchanged. | [qa#420](https://github.com/SWG-Source/qa-testing/issues/420) |
| GU-18.2-009 | 18.2 | The festival jacket displays correctly on Ithorians. | bugfix; T; out of baseline scope (WoD update) | UNKNOWN (not verified) | `appearance_table.tab:1325` `shared_jacket_gmf_01`: the male Ithorian column names `gmf_moon_jacket_ith_f.sat` and the female column `_ith_m.sat`, which looks swapped and may be the defect 18.2 fixed. The Dec 2011 client row was not compared. | [qa#417](https://github.com/SWG-Source/qa-testing/issues/417) |
| GU-18.4-012 | 18.4 | This year's festival has ended and will return next year. | announcement; not testable | N/A | Event-end notice. | - |

## Storyteller tokens and props

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-18.0-006 | 18.0 | Event-specific storyteller tokens are marked as such in the storyteller vendor menu. | UI text; T; 2010: ABSENT, medium, i1, c2 | ABSENT | No `event_only` / `eventOnly` marker anywhere. | [qa#431](https://github.com/SWG-Source/qa-testing/issues/431) |
| GU-18.0-007 | 18.0 | Event storyteller tokens can be bought only while the event runs. | mechanic; T; 2010: ABSENT, high, i2, c2 | ABSENT | No event-window purchase gate found. | [qa#430](https://github.com/SWG-Source/qa-testing/issues/430) |
| GU-18.0-008 | 18.0 | Unused event tokens are kept after the event but cannot be placed until next year's event. | mechanic; T; 2010: ABSENT, high, i2, c2 | ABSENT | No event-period placement restriction found. | [qa#429](https://github.com/SWG-Source/qa-testing/issues/429) |
| GU-18.4-013 | 18.4 | Every storyteller prop persisted with the GMF persist wand expires when the festival ends. | mechanic; T; 2010: ABSENT, high, i2, c2 | ABSENT | Only a bare server template `story_event_wand.tpf` (shared-template line only); no script or datatable references it and there is no expiry. | [qa#407](https://github.com/SWG-Source/qa-testing/issues/407) |
| GU-18.4-014 | 18.4 | Unused event storyteller tokens are kept but cannot be used until next year's event (restates GU-18.0-008). | mechanic; T; 2010: ABSENT, high, i2, c2 | ABSENT | As GU-18.0-008. | [qa#406](https://github.com/SWG-Source/qa-testing/issues/406) |

## No-trade changes

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-18.0-012 | 18.0 | No-Trade is removed from many festival vendor items, and older costumes lose the "no-trade remove" flag. | mechanic; T; 2010: ABSENT, medium, i2, c1 | ABSENT | The no-trade-removable mechanism exists (`script/item/special/no_trade_removable.java`, `static_item.java:128-157`, added for GU16.9 in `476b70543`), but the GMF and costume rows are unchanged; for example `master_item.tab:7934` `item_event_gmf_jacket_01` is still `nomove`. | [qa#425](https://github.com/SWG-Source/qa-testing/issues/425) |

## Later changes to these lines

The catalogue links some of these lines to later notes. The links were made by model-assisted comparison of the paraphrases and have not been reviewed.

- GU-18.0-002 is replaced by GU-21.4-003 (medium confidence): the festival ran again in 2011 at the same starports.
- GU-18.0-003 is extended by GU-18.1-001 (medium): the undead mood gains walk and run animations.
- GU-18.0-005 is modified by GU-21.4-005 (low): the 2011 vendor stock adds a Hutt costume.

## Open questions

- **The badge "surprise" (GU-18.0-009)** is not identified. Master sells `item_ponda_halloween_hand` (11 h reuse, own buff group) for credits with a "2011" note. Whether that is the 2010 surprise, the arm named in Hotfix 18.1, or both is open. Hotfix 18.1 lists "Ponda Baba's arm" under the festival, but another reading of the evidence attributes the 18.1 cooldown lines to the trading-card-game arm `tcg_series6_ponda_baba_arm` instead.
- **Spooky Hand coin bonus.** SWG-Source commit `534d1c132` adds a coin bonus to the Halloween hand, but it is only on `origin/3.1`, not master, and a review found it double-counts the daily coin limit.
- **The Sayormi painting (GU-18.1-004).** The note renames the existing festival painting. Master instead adds a separate 2010 item whose server name says "Corellian Seaside". Which object the vendor should sell is unresolved.
- **The Ithorian jacket (GU-18.2-009).** The swapped-looking male and female Ithorian columns may be exactly what 18.2 fixed; comparing the Dec 2011 client `appearance_table` row would settle it.
- **The Afflicted Storyteller vendor (GU-18.0-005)** has no known stock list.
