# Game Update 18 (2010) and its hotfixes

Game Update 18 went live on 2010-10-21 with the 2010 Galactic Moon Festival, and was followed by six numbered releases: Hotfix 18.1 (2010-10-26), Game Update 18.2, the Witches of Dathomir Prologue (2010-11-04), and Hotfixes 18.3 (2010-11-11), 18.4 (2010-11-18, the Galactic Senate issue list), 18.5 (2010-11-23, the free holiday weekend) and 18.6 (undated, late November to mid December 2010). Together they produced 67 lines in the SOE patch-note catalogue. These pages say what each line changed on the live game, and whether SWG-Source `master` has it, with file and line evidence and the matching qa-testing issue.

## Key findings

1. **The access-lock fix is not on master.** Live (18.4) let structure access lists add or remove any character, online or offline. SWG-Source fixed this in `4eac2bfb9` (2021-06-05, closing [dsrc#304](https://github.com/SWG-Source/dsrc/issues/304)), but that commit is **only on `origin/3.1`**. Master's `locked_container.java:77` and `:85` still require `exists(player)`.
2. **Most of the Fedora and Whip work is not on master either.** The conversion radial (`295424b47`), appearance rows (`cba17b1d5`), recolour script (`5de11136e`), `base_player` fix (`7aabb3b24`) and no-trade-removable rows are only on `origin/3.1`; master has the templates only. [dsrc#314](https://github.com/SWG-Source/dsrc/issues/314) is closed anyway.
3. **The Spooky Hand (Ponda Baba arm) coin-bonus commit `534d1c132` is also `3.1`-only**, and a review found that it double-counts the daily coin limit. The 11-hour reuse and separate buff group that Hotfix 18.1 describes *are* on master (`item_stats.tab:4785`, `buff.tab:1932`).
4. **None of the 2010 storyteller-token rules exist on master**: event-only marking, purchase only during the event, and no placement of leftover tokens until next year (GU-18.0-006/007/008, GU-18.4-014). Neither does the GMF persist-wand expiry (GU-18.4-013).
5. **No `/mood undead`, undead walk/run animations, or `/undead_claw` / `/undead_crouch` emotes** on master (GU-18.0-003/004, GU-18.1-001).
6. **The 2010 festival badge is data only.** `collection.tab:551` has `halloween_badge_10`, but `halloween_vendor.java` grants only `halloween_badge_11`. The badge "surprise" item is not identified.
7. **Multiple tier 3 projectors (GU-18.0-010):** master keeps the one-time gate (`halloween_vendor.java:54-75`) and adds a different rule that frees the slot when a tier 3 projector is destroyed.
8. **GCW slicing (18.4) is missing**: no underworld faction for tiers 6/8/9/10 (5/10/15/20 points), and failed slices always cause fatigue instead of only from tier 3 (`gcw_supply_terminal.java:92-147`, `:268-270`).
9. **City mail fixes (18.5) are missing**: the 60-day inactive mail has no citizenship check (`permanent_structure.java:1772-1820`), and maintenance mail has no treasury balance (`city_hall.java:412`).
10. **The STAP-1 bazaar name fix (qa#400, approved) uses the wrong string table**: master points at `event_perk`, while the Dec 2011 client uses `pet_deed` `stap_speeder`.
11. **The tutorial tell/mail blocks and OOC messages are client-side.** The SWG-Source client-tools tell block also blocks `/ttell` and `/retell`, which live kept working.
12. **Fishing:** master has the elusive fish system (community, 2020) and the record collection rows, but not the 18.5 rule that a Gigantic-length fish is enough for the record collections.
13. **Beast Master Flank 1-3 (18.2) and the Cunning of Tyranus pearl fix (18.1) are on master.**
14. **Witches of Dathomir prologue lines** were not checked row by row on master; community WoD work is mostly on `feature/wod-integration`.
15. **Tracker state:** 35 of 37 GU18 qa-testing issues are open. The closed dsrc issues #304 and #314 hide that master still lacks those fixes.

## How SWG-Source master compares

Of the 67 lines, 20 are announcements, highlights or client-only and need no dsrc work. Of the rest:

**Has it (PRESENT):** Ponda Baba arm cooldown independence and 11 h reuse (`buff.tab:1932`, `item_stats.tab:4785`); Cunning of Tyranus crystal with the pearl-range fix (`f5f3675f2`, `jedi.java:2090`); Flank 1-3 in buff group `bm_critical_effect` (`buff.tab:1225-1227`); the elusive fish system (`library/fishing.java:20-35`); BWDL19/Jinkins deconstruction (approved on the tracker; no code change found).

**Has part of it (PARTIAL):** 2010/2011 festival rewards and badge rows without the 2010 badge grant (`collection.tab:551-552`, `halloween_vendor.java:101-325`); pheromone schematics without a checked stack size (`halloween_vendor.tab:30-31`); the Sayormi painting as a separate item named "Corellian Seaside" (`master_item.tab:8487`); Fedora/Whip templates without conversion; record fish rows and leaderboard variables without the Gigantic rule (`library/fishing.java:37`); the STAP-1 deed name pointing at the wrong string table.

**Lacks it (ABSENT):** undead mood, animations and emotes; the Afflicted Storyteller vendor; all storyteller-token rules and the persist-wand expiry; no-trade removal for festival items (the mechanism exists from GU16.9, `476b70543`, but the rows are not flagged, e.g. `master_item.tab:7934`); the Spider Web Style III name (`master_item.tab:5819`); access locks for offline players (fix on `3.1` only); underworld faction and fatigue tiers for GCW slicing; the city mail fixes; the Fedora/Whip conversion gate, recolour and radial on master; the guild sponsorship `%TU` fix (`guild.java:282-294`).

**Differs from live:** multiple tier 3 projectors (different rule, `trick_device.java:421-432`); tell block scope in client-tools; the STAP-1 string key.

**Not decidable from dsrc (UNKNOWN):** offline mayor mail (`city.java:585,1012,1062`), guild-war click-to-deathblow (engine), invasion start fix, the Ithorian GMF jacket (`appearance_table.tab:1325` looks swapped), the WoD potted tree.

## Contents

Patch notes (summary plus blank SOE-text slots for every catalogued line):

- [Patch notes: GU18.0 and Hotfix 18.1 (Galactic Moon Festival)](Game-Update-18-Patch-Notes-Galactic-Moon-Festival)
- [Patch notes: GU18.2 and Hotfix 18.3 (Witches of Dathomir Prologue)](Game-Update-18-Patch-Notes-Witches-of-Dathomir-Prologue)
- [Patch notes: Hotfixes 18.4 to 18.6](Game-Update-18-Patch-Notes-Hotfixes-18-4-to-18-6)

Requirements by subsystem (live behaviour, SWG-Source master status, evidence, issues):

- [Galactic Moon Festival, storyteller tokens and festival items](Game-Update-18-Galactic-Moon-Festival)
- [Witches of Dathomir Prologue](Game-Update-18-Witches-of-Dathomir-Prologue)
- [Housing, Cities and Guilds](Game-Update-18-Housing-Cities-and-Guilds)
- [GCW and PvP](Game-Update-18-GCW-and-PvP)
- [Free Week Fedora and Whip](Game-Update-18-Free-Week-Fedora-and-Whip)
- [Fishing Collections](Game-Update-18-Fishing-Collections)
- [Chat, Crafting, Loot and Other](Game-Update-18-Chat-Crafting-Loot-and-Other)

Appendices:

- [Appendix: Tracker Issues](Game-Update-18-Appendix-Tracker-Issues)
- [Appendix: Sources and Grading](Game-Update-18-Appendix-Sources-and-Grading)

## Open questions

- What was the 2010 badge "surprise" (GU-18.0-009), and is "Ponda Baba's arm" in Hotfix 18.1 the Halloween hand or the trading-card-game arm?
- Which painting object should the 2010 vendor sell: the renamed original, or a separate 2010 item?
- Is the swapped Ithorian column in `shared_jacket_gmf_01` the defect 18.2 fixed?
- Exact release date of Hotfix 18.6.
- GU-18.4-004 and GU-18.4-006 are SOE issue headings, and GU-18.0-015 is a GU17 table-of-contents line; none is a requirement of its own.

## Sources and confidence

Every line comes from SOE's "Current update" page as captured by the Wayback Machine (primary evidence); release dates come from the SOE news archive month indexes. No SOE text is reproduced: the pages carry paraphrases, and the patch-note pages leave a fill-in slot for each original line. SWG-Source statuses were checked against `master` at `3ed6a44e8` (2026-12-13) by searching for the concrete rows and strings named; the engine (`src`) and client-tools sources were not searched. Links from earlier lines to later notes are model-assisted and unreviewed. Details: [Appendix: Sources and Grading](Game-Update-18-Appendix-Sources-and-Grading).
