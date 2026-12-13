# Game Update 16 (2010) and its hotfixes: what changed on live and how SWG-Source master compares

Game Update 16, "Stronghold of the Lok Revenants", went live on 2010-03-23. Fourteen hotfixes (16.1-16.14) and a Spring Update / Bug Bash ("16.45", 2010-04-22) followed by 2010-06-10. These pages list every line of SOE's patch notes for those releases: **399 lines**, each as an own-words summary with a link to the archived SOE page. For each line they say what the live game did and whether SWG-Source `master` has it, with file and line evidence and the matching [SWG-Source/qa-testing](https://github.com/SWG-Source/qa-testing/issues) issues.

## Key findings

1. **The original source dates from between HF16.4 and the Spring Update.** SWG-Source's server code descends from a snapshot taken between 2010-04-13 and 2010-04-22. GU16.0 and HF16.1-16.4 are therefore in master almost entirely (116 of 151 GU16.0 rows are PRESENT; the rest are mostly client-only or announcements). The Spring Update is split. Nothing from HF16.5 onwards came with the snapshot.
2. **HF16.6 Jedi expertise rework (2010-05-04)** is in master, added by the community in dsrc [`3a0c0f697`](https://github.com/SWG-Source/dsrc/commit/3a0c0f697) (2021-01-09). It covers Flurry without charges and with a 12 s cooldown (`command_table.tab:169`, `combat_actions.java:1627`), the tree rearrangement, Grace in Motion (`expertise.tab:153-155`), Forsake Fear without a stance (`combat_actions.java:1389-1397`) and 30-minute Meditation (`buff.tab:845`).
3. **HF16.8 Beast Master rework (2010-05-18)** is in master through dsrc [`e2784be83`](https://github.com/SWG-Source/dsrc/commit/e2784be83) (2021-01-09). It covers new and merged boxes, the pet stored on owner death (`player_beastmaster.java:39-49`), unlimited renames and halved revive cost (`combat_data.tab:876`).
4. **Spring Update items in master:**
   - datapad vehicle limit 60 (`callable.java:27`);
   - Imperial Command Hat for Zabraks (`appearance_table.tab:1435`);
   - Junk Dealer revamp, heroic decorative loot and toy AT-ST/AT-XT (inherited from the original source), and the Chronicles loot toggle (`ai.java:1029`).
5. **Spring Update items missing from master:**
   - mayor and guild-leader chat rooms;
   - invasion generals unharmable for 15 minutes;
   - bazaar shield-attribute cleanup;
   - Ephant Mon Stamina buff;
   - Darklighter Cache timer removal;
   - Nym DNA-extractor cleanup.
6. **The Empire Strikes Back 30th anniversary event (HF16.6-16.12) is entirely missing from master.** That includes the weekly gifts, the collection, the replacement week-4 gift, the space-painting choice and Unkajo's new Hoth loot. `publish_gift.tab` ends at `item_publish_gift_update_16`.
7. **HF16.6 also doubled the hate from Shockwave and Saber Reflect.** Master still has the pre-change values (`combat_data.tab:232`, `combat_data.tab:188`).
8. **HF16.9 (2010-05-20)**: heroic jewelry lost Unique and No Trade Removable arrived. Both are in master as community work (`master_item.tab:4639`; `no_trade_removable.tab` and `no_trade_removable.java`). The removable item list is the community's own, because SOE's list (forum topic 1080498) was never captured.
9. **Free resets are broader in master than on live.** Live gave a free Beast Master reset and a free Jedi respec. Master's `respec_version.tab` sets every profession to 5, which amounts to a server-wide reset.
10. **Nine qa-approved qa-testing issues have no matching change in master**: #117, #98, #77, #75, #74, #73, #72, #8 and #1. Either the fix lives somewhere not found, or the approval was given without it. See [contradictions](Game-Update-16-SWG-Source-Comparison#contradictions-and-open-questions).
11. **Some master values differ from the December 2011 client data.**
    - Soothing Comfort costs -9 in master; the client has -10.
    - The Wing Buffet cone is 15/30 in master; the client reportedly has 10/15.
    - Pet revive timing over distance is a community formula.
12. **40 GU16 rows were changed again by later updates**, up to GU21. Examples are group dancing (GU19.12), war-room access (GU17.6), gunship PvP damage (GU20) and the Kessel spawns (GU20). For finale-era behaviour, follow the chain to the last state: see [Superseded changes](Game-Update-16-Superseded-Changes).
13. **84 rows are UNKNOWN.** Most are client-side (UI text, icons, sounds, crashes) and cannot be settled from server files.
14. **Two note lines never became catalogue rows** because they were parsed as headings. They are the Tyrena starport gravestone removal (qa-testing #80) and the Lando costume icon (#43).

## How SWG-Source master compares

All 399 rows, by SWG-Source master status:

| PRESENT | PRESENT* | PARTIAL | ABSENT | ABSENT? | UNKNOWN | N/A (announcement) | highlight duplicate |
|---|---|---|---|---|---|---|---|
| 244 | 3 | 11 | 36 | 2 | 84 | 12 | 7 |

- **What master has.** Everything in GU16.0-16.4 that the server controls, inherited from the original source. On top of that come community additions for the HF16.6 Jedi rework, the HF16.8 Beast Master rework and the HF16.8 Jedi fixes (Premonition at `expertise.tab:149-152`, Guardian set glancing blow, Meditation evasion at `buff.tab:845`). The community also added:
  - the HF16.9 jewelry and No Trade changes;
  - the Snowspeeder ITV and the Darktrooper costume;
  - the Rebel comm-link fix (`creatures.tab:1927`);
  - 81/84-month veteran rewards (`events.tab:29-30`);
  - the Vorpal Durni DNA rate;
  - Pfilbee Jhorn's outfit.
- **What master lacks.** The ESB 30th anniversary event; several Spring Update quality-of-life changes; the HF16.5 Lok and junk-dealer fixes; Shockwave and Saber Reflect double hate; Exacting Strikes and the Flurry bonuses applying to Saber Flurry; a few Beast Master leftovers (revive health, mutation formula, Undead Rancor gift, egg label); and storyteller vendors facing the player.
- **Where master differs.**
  - Free resets apply to every profession (`respec_version.tab`).
  - Pet revive timing over distance is invented.
  - The No Trade Removable list and its client string key are community-made.
  - Some community Jedi values may not match SOE's.
  - Soothing Comfort is -9 against -10 in the December 2011 client.

The full breakdown by update and subsystem, with every row, is on [How SWG-Source master compares](Game-Update-16-SWG-Source-Comparison).

## Contents

**Overview**

- [Releases and timeline](Game-Update-16-Releases-and-Timeline): dates, what each release did, where the source snapshot falls
- [How SWG-Source master compares](Game-Update-16-SWG-Source-Comparison): totals, what master has, partial rows, gaps, differences, contradictions and open questions
- [Superseded changes](Game-Update-16-Superseded-Changes): GU16 lines changed again by later updates

**Patch notes** (every catalogued line, with a summary and a blank slot for SOE's wording)

- [Patch notes: GU16.0](Game-Update-16-Patch-Notes-16-0)
- [Patch notes: hotfixes 16.1 to 16.4](Game-Update-16-Patch-Notes-16-1-to-16-4)
- [Patch notes: Spring Update / Bug Bash](Game-Update-16-Patch-Notes-Spring-Update)
- [Patch notes: hotfixes 16.5 to 16.7](Game-Update-16-Patch-Notes-16-5-to-16-7)
- [Patch notes: hotfixes 16.8 to 16.14](Game-Update-16-Patch-Notes-16-8-to-16-14)

**Requirements by subsystem** (live behaviour, SWG-Source master status with evidence, qa-testing issues)

- [Space](Game-Update-16-Requirements-Space)
- [Jedi](Game-Update-16-Requirements-Jedi)
- [Beast Master](Game-Update-16-Requirements-Beast-Master)
- [GCW, PvP and combat](Game-Update-16-Requirements-GCW-PvP-and-Combat)
- [Quests, events, collections and Chronicles](Game-Update-16-Requirements-Quests-Events-and-Collections)
- [Economy, items, loot and crafting](Game-Update-16-Requirements-Economy-Items-and-Crafting)
- [Professions, NPCs, cities, chat and other](Game-Update-16-Requirements-Professions-NPCs-and-Other)

**Reference**

- [SWG-Source qa-testing issues for GU16](Game-Update-16-QA-Testing-Issues): all 144 issues, with the master status of each matched row
- [Appendix: method, ranking and confidence](Game-Update-16-Appendix-Method)
- [Appendix: sources](Game-Update-16-Appendix-Sources)

## Sources and confidence

**Sources.**

- **Patch notes**: SOE's *Current update* page as captured by the Wayback Machine. Every row comes from the 2010-07-06 capture, and each section was cross-checked against the first capture holding it.
- **Release dates**: SOE's news archive.
- **Corroboration**: captured SOE Test Center forum threads, for 31 rows.
- **SWG-Source**: `dsrc`/`src` `master`, read on 2026-12-13.
- **qa-testing**: issue states as of the same date.

SOE's wording is not reproduced. The summaries are paraphrases, and the patch notes pages leave a blank slot for each original line.

**Confidence.**

- Live behaviour rests on primary SOE text, so it is high.
- Master statuses that cite a full path and a note were checked by hand.
- "inherited:" statuses are matches against the original source. They are reliable, but one false positive was found.
- `ABSENT?` and most `UNKNOWN` rows were not checked by hand.
- Supersession links are model-assisted and unreviewed.

Details: [Appendix: method, ranking and confidence](Game-Update-16-Appendix-Method).
