← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# How SWG-Source compares

SWG-Source started from 2010-era server code (GU15), which has no Witches of Dathomir server code at all. Since then several community versions of WoD have existed on different branches. On **30 November 2026**, dsrc PR #430 ("Restore Witches of Dathomir for community testing", merge commit `9cc4c1085`) brought WoD to `master`.

This page summarises that history, checks a set of live facts against master as of 13 December 2026 (master tip `3ed6a44e8`), and records the earlier branch audits, which explain where many of master's scripts came from. Nothing here was tested in game.

## History of WoD in SWG-Source

| Date | Event |
|---|---|
| 2018 | SOE's final `wod_rubina.stf` committed to `clientdata` (byte-identical to the 2011 client's). Allya's Exile and Redemption crystals added (`dbfb44be`). Community announcement that both witch huts are coming. |
| Apr 2020 | SWG Legends' WoD work merged, reverted, then imported (`e0c0331a`, `d726751f`, `26743850`); Omogg/Rubina/baskets moved to SOE final-day strings (`62121d32`, `750f30fa`); enemy NPCs around Rubina that were not on live removed (`a25cd333`); basket locations (`6b1ed558`). The 2020 dsrc issues #87-#129 are QA reports against this `wod` branch. |
| Jul 2021 | dsrc PR #307 "Witches of Dathomir" merged into the **`3.1`** branch, not master (`49e6b3a4b`, follow-up `90577ca18`). 84 review comments. Client-assets `fbdb8c93` replaced the SOE conversation tables with renumbered ones. |
| Jul-Oct 2021 | Mutant rancor lair refactor (`194ffc57`), Kyrisa update, crash-site and bridge spawns, trees/plants, First Sister altar rewrite (`8bf467d5`), Spiderclan acolyte spawns (`6d29a28c`), hut appearance fix (`8a8910f7`), sign alignment (`65d2059a`). |
| May 2026 | `feature/wod-integration` branch (tip `c1e02d069`): a rewrite with a new table-driven conversation framework. dsrc PR #417 merged master into it. Client-assets master received two WoD WIP commits and then an explicit rollback (`6e3483ca`, 19 May 2026). |
| 30 Nov 2026 | **dsrc PR #430 merged to master** (715 files). Companion data PRs: serverdata#6 and client-assets#31. The PR description says it ports the full quest, conversation, collection, creature, spawn, vendor, crafting, reward and world-data set; rebuilds Rubina for current conversation APIs; restores seven boss-reward schematics; keeps the original boss drop probabilities; repairs Spiderclan cave population; fixes dual-faction ghost progression; and adds an admin-only WoD test terminal. It asks for community testing. |

## Master versus live: what to know

"Live" here means the 15 December 2011 state as reconstructed from SOE notes and the 2011 client. File paths are under `sku.0/sys.server/compiled/game/` unless noted.

### What master has

- All 59 WoD quests, the prologue and both clan routes, Rubina's follow-on chain (`wod_rubina_chest`, `wod_left_behind`), and the referral quests.
- A Rubina script with signed standing in objvar `wod_prologue_quests`, ±1 per turn-in, clamped at ±8 (`script/conversation/wod_rubina.java` lines 23-55, 255-276), and full standing at >7 (lines 149, 195, 204).
- Collection and badge rewards for the prologue counters, trust collections and theme-park badges (`datatables/collection/rewards.tab` lines 505-533; `quest_completion_collections.tab` lines 27-51).
- The rancor boss, altars, herbs, entertainer rancor and token scripts under `script/theme_park/wod/`.

### Where master differs from live, or rests on no evidence

| Topic | Live (evidence) | Master | Where |
|---|---|---|---|
| Hut appearances | NS hut = Dantooine small mud hut `.pob`; SM hut = Dathomir mountain-clan hut `.pob` (2011 client, high confidence) | **Swapped**: NS → `ply_all_dath_mtn_clan_hut.pob`, SM → `ply_all_dant_small_mud_hut.pob` | `sku.0/sys.shared/compiled/game/object/building/player/shared_player_house_wod_ns_hut.tpf:18`, `..._sm_hut.tpf:18` |
| Trust badge timing | Granted by Rubina at the first conversation with qualifying standing (HF19.12) | Granted as the reward of the trust collection, which completes with the referral quest | `datatables/collection/rewards.tab:511-512`; `quest_completion_collections.tab:27-28` |
| Rubina's text | SOE `wod_rubina.stf`, 99 numbered `s_NNN` keys | 104 named keys (for example `npc_status_full_nightsister`), no `s_NNN` key; depends on the companion client-assets table | `script/conversation/wod_rubina.java` (e.g. lines 894-903) |
| Standing bands and threshold | Only "enough recognition" (HF18.3); 8 missions is secondary only | >1 / >4 / >7 bands, full at 8 (the 2021 `3.1` values) | `wod_rubina.java:104-149` |
| Mutant rancor HP and loot | Unknown; HF19.2 only says loot now drops | 618,125 HP; 5/15/15% schematic drops | `script/theme_park/wod/wod_mutant_rancor_combat.java:34, 202-227` |
| Rancor boss aggro | Unknown | pulls players within 250 m on combat start; recovers within 104 m; static `buffStartTime` shared across instances | `wod_mutant_rancor_combat.java:31, 35, 45` |
| Altar reuse timer | No SOE source | 3 s timer whose reset message goes to the player while the handler (three-argument signature) is on the altar script | `script/theme_park/wod/first_sister_altar.java:82-92` |
| First-sister eligibility | No SOE detail; presumably only players on the quest | admits a player who has not completed `killSister1`, even without the quest | `first_sister_altar.java:55` |
| Crafting-altar part check | Matching part repairs the altar | Java `==` on a concatenated string; signal sent before the part is destroyed | `script/theme_park/wod/crafting_altars.java:81, 130-131` |
| Random token conversion | n/a | sets `wod.itemAlreadyCreated`, ignores the result of `createNewItemFunction`, destroys the input regardless | `script/theme_park/wod/random_wod_token.java:59-64` |
| Herb pickup | n/a | 25-credit extra reward or quest signal, then destroy; no per-herb claim | `script/theme_park/wod/herb_quest_object.java:50, 213, 235, 253` |
| Vendor stock | Unknown: the client has no vendor table | reconstructed by the PR | `script/conversation/wod_ns_vendor.java`, `wod_sm_vendor.java` |
| Spiderclan breeding cave | Template exists; client never places it | placement not checked here | |
| Altar menu strings | n/a | reuses `pet/pet_menu:menu_store` and `spam:snowball_not_ready` | `first_sister_altar.java:20-21` |

The rows from "Altar reuse timer" down match defects the 2026 audits found on earlier branches (see below). They are source readings; whether they break play on master is for the community test pass.

## Earlier branch audits (before PR #430)

These audits read the public branches in October 2026. They are summarised because master's WoD descends from this code. They are source readings, not runtime results.

### The two reference branches

**`3.1` (PR #307 import, tip `2f93050dd`):** internally consistent, with Rubina in numbered-branch form, ±1/±4/±8 thresholds and the clan referral quests. But:

- its conversations are built against a **community-renumbered** Rubina table (client-assets `fbdb8c93`, 2021) that replaced SOE's. 50 of the 104 keys its Rubina uses are absent from SOE's table; 19 of 20 checkable WoD conversations reference keys missing from SOE's tables (only Omogg's matches, 25/25);
- the renumbered table drops SOE's explicit full-support answers (`s_156`/`s_202`, the HF18.3 "clearer answer"), adds one non-SOE line and silently fixes SOE typos;
- its full-support replies use `s_170`/`s_173`, which exist in SOE's table with unrelated text, so on the SOE client it shows wrong lines;
- the NS door keeper treats standing 0 as Singing Mountain;
- the outcast scripts point at `conversation/wod_outcast1..7`, which do not exist in the 2011 client (it has `wod_outcast_01..07`);
- it does not grant the trust badges.

**`feature/wod-integration` (tip `c1e02d069`, May 2026):**

- Rubina's response dispatch was commented out (`wod_rubina.java:590-615`, `:625-633`), so every answer fell through to an error and walkabout 2 could never complete;
- restored as written, it would not compile (a `String` compared with an `int`);
- quest grants were `//TODO` stubs; conversation tables used `grantQuest` where the processor expects `grant_quest`, an unhandled `message` action, and a malformed `npc_reply":` token;
- none of its 23 table keys or 53 Java keys existed in SOE's 2011 `wod_rubina.stf`; three keys used by the active start-up row were missing even from the branch's own table;
- the huts were swapped;
- the sister-altar timer was set to 90 s with no reset handler on any branch.

Versus master at that time, the integration client data added 155 object registrations, 59 quest registrations and 40 Rubina keys; 59 of the 155 objects had no loose compiled file in the branch's client tree.

### Lifecycle findings (WLC)

Ranked by the audit, most important first:

| ID | Finding |
|---|---|
| WLC-01 | Sister-altar timeout is set on the player but nothing clears it; repeated altar use can stay blocked. |
| WLC-02 | First-sister altar admits a player with no quest (an OR with `!hasCompletedTask(..., "killSister1")`). |
| WLC-03 | Crafting altar compares strings with `==` and credits before confirming the part was consumed. |
| WLC-04 | Entertainer rancor taming: repeated posture changes can queue several acquisitions; nothing stops taking a rancor already following another player; no cleanup on abandon. |
| WLC-05 | Random token conversion ignores creation failures and destroys the input. |
| WLC-06 | Mutant rancor `buffStartTime` is static across instances; 250 m entry aggro vs 104 m recovery. |
| WLC-07 | Herb credit happens before deferred destruction, with no shared claim. |

A 2021 First Sister rewrite (`8bf467d5`) spawned the boss 30 s after attach, stored state in script variables and respawned after 600 s, with no rebuild path after a restart.

## Suggested acceptance checks

The 2026 audit proposed these gates for any WoD build. They remain a good checklist for testing master. Use ordinary characters; admin quest grants do not prove an entry chain works.

| Gate | Check |
|---|---|
| 0 Build | Server scripts, tables, template and quest CRCs, strings and client assets form one coherent build; no opposite-clan hut assets regenerated from stale templates. |
| 1 Entry | A new character finds one Omogg's Representative and is offered walkabout 1. |
| 2 Omogg | Both walkabouts and returns, declined and reopened conversations, relog; the hand-off to Rubina is neither skipped nor repeated. |
| 3 Rubina | Every visible answer in every prologue state has valid text and leads to the right next state. |
| 4 Prologue professions | Combat, trader and entertainer characters; herbs, baskets, enemy and wisdom tasks; correct XP type, rewards, icons and waypoints. |
| 5 Clan trust | Join each clan, earn trust, revisit Rubina; switch after The Last Recruit; badge, The Package and the new-clan branch behave as live. |
| 6 Abandon / retry | Delete quests at each stage, relog, restart, retake; no stale counts, missing objects or permanent timeout flags. |
| 7 Shared pickups | Two players at one herb, basket or altar; wrong item; full inventory. |
| 8 Entertainer encounter | Start/stop performing, two performers, leaving and returning. |
| 9 Boss altars | Both sisters, solo and group, repeated use, timeout, death and reset; only eligible players credited; one spawn. |
| 10 Boss combat | Mutant rancor, concurrent encounters, all group members credited, inventory-full behaviour, clean despawn. |
| 11 Vendors and crafting | Vendor eligibility, item names, species/gender rules, War Fan reconstruction. |
| 12 Huts | Both deeds, preview, placement, signs, raising items inside, pack-up; correct clan exterior and interior. |

The 47 tracker records behind these gates are listed in [Appendix: tracker records](Witches-of-Dathomir-Appendix-Tracker-Records).

## Fidelity questions that only footage can settle

Community reports (SWG Source Discord, 2020) say live had separate red and blue basket glows with a thin low mist (community builds merged them into a purple cloud), baskets on a particular side of Rubina, and quest icons and conversation text that differed from reconstructions. No SOE footage was reviewed by the research. The one long WoD playthrough video it found ("Witches of Dathomir Theme Park | 1 to 90 | SWG Legends", <https://www.youtube.com/watch?v=bxsq_UbLSf4>) is SWG Legends footage, not live, and was not watched.
