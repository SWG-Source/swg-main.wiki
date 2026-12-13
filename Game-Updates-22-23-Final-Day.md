← [Game Updates 22 and 23](Game-Updates-22-23)

# The final day: 14 and 15 December 2011

SOE published the end-of-war plan in two forum posts: "More Information About December 15th" (topic 1242684, 1 December 2011) and the Game Update 23 notes (topic 1243376, 12 December 2011). Both are archived on the Wayback Machine; see [Patch notes](Game-Updates-22-23-Patch-Notes) for links, summaries and fill-in slots. SOE deliberately left the event details unpublished, saying it wanted to keep a few surprises.

## The plan

| when (PST) | what | source |
|---|---|---|
| Tue 13 Dec, 04:00 | Game Update 23 goes live ("Preparations for December 15th"). | topic 1243376 |
| Wed 14 Dec, 21:00 | GCW scoring ends and freezes; everyone is told which faction won. Jabba's event near the Sarlacc Pit on Tatooine starts at the same moment. | topics 1242684 and 1243376 |
| Thu 15 Dec, 04:00 | Scheduled restart. Three more events start: Endor (south-west of the Research Outpost, near 700, -4500, in the Nub Shanda contested zone), Coronet on Corellia and Theed on Naboo. The final-day battles are optional and open to both factions whatever the result. | topics 1242684 and 1243376 |
| Thu 15 Dec, 21:00 | Servers close (05:00 UTC on 16 December). | topic 1242684 |

Hotfix 22.3 (index date 8 December) is attributed by the tracker to the Communications Specialist data-disk content: five encrypted data disks combine into battle plans that Traders can try to decrypt and that the matching faction's Communications Specialist (Imperial at the Yavin 4 Imperial base, Rebel outside the Moenia starport) rewards. The data disks were already being collected after 21.6 (Mustafar fragments, the Chu-Gon Dar cube, the Scavenger Droid; see [Game Update 21](Game-Update-21)).

## How the war was scored

SWG-Source [qa-testing #796](https://github.com/SWG-Source/qa-testing/issues/796), "Winning the Galactic Civil War", copies a long SOE explanation of the final scoring: each region carries a weight, older points decay by half each period, new point sources (such as strike teams) count, and some regions (such as Restuss) were re-weighted. The tracker files it under GU23, but the content matches an earlier SOE post with the same weighted-region rule, probably the one dated 6 October 2011. That identification is likely but not verified. The final region weights themselves were never published in any source found.

## SWG-Source master

| piece | status |
|---|---|
| GCW score freeze and winner announcement | ABSENT: no `GcwFinale` or `gcw_finale` code. |
| Jabba and Sarlacc event | ABSENT (logic). Templates `object/mobile/{boba_fett_eow,darth_vader_eow,palpatine_eow,luke_skywalker_eow,lando_eow,rebel_eow_*}.tpf` and `object/mobile/sarlacc.tpf` exist (commit `4ee6a7598`, 2018) with no script or datatable using them. |
| Endor, Coronet and Theed events | ABSENT (logic). Ship and building templates `object/ship/eow_*.tpf` and `object/building/military/{eow_imperial_endor_base,eow_rebel_transport}.tpf` only. |
| End-of-war badges | Collection rows `eow_rebel_1..10` and `eow_imperial_1..10` (`collection.tab:575-594`) with nothing that grants them. |
| Communications Specialist and final data disks | ABSENT (logic). Templates `object/tangible/content/eow/final_data_disk.tpf` and `final_data_disk_rebel.tpf` only. |
| Endor Death Star stages | Not verified. Three flag-gated stage shaders exist in the Endor terrain, but no source names or times the stages. |
| Life Day on the final day | Life Day was running (GU22). SWG-Source's public configs set `lifeday=false` (`configs/linux/localOptions.cfg:266`). |

Tracker issues: [qa-testing #793](https://github.com/SWG-Source/qa-testing/issues/793) (22.3), [#794](https://github.com/SWG-Source/qa-testing/issues/794) (GU23 events), [#795](https://github.com/SWG-Source/qa-testing/issues/795) (the 1 December post) and [#796](https://github.com/SWG-Source/qa-testing/issues/796) (scoring).
