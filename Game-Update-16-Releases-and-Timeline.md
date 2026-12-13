← [Game Update 16 (2010) and its hotfixes: what changed on live and how SWG-Source master compares](Game-Update-16)

# Releases and timeline

Game Update 16 went live on 2010-03-23. Fourteen numbered hotfixes and one larger Spring Update ("Bug Bash") followed over the next eleven weeks. The table lists them in date order. "Rows" is the number of patch-note lines catalogued for each one. "Superseded" counts rows that a later update changed again (see [Superseded changes](Game-Update-16-Superseded-Changes)).

| update | label | live date | how the date was established | rows | superseded |
|---|---|---|---|---|---|
| 16.0 | Game Update 16 "Stronghold of the Lok Revenants" | 2010-03-23 | SOE news item 68713: servers down Tuesday 23 March 2010 for GU16; notes dated 22 March 2010 | 151 | 20 |
| 16.1 | Hotfix 16.1 | 2010-03-31 | dated title in SOE news archive month index (item 68725) | 31 | 1 |
| 16.2 | Hotfix 16.2 | 2010-04-06 | SOE news item 68735 body: Tuesday 6 April 2010 | 8 | 1 |
| 16.3 | Hotfix 16.3 | 2010-04-13 | dated title in news archive (item 68744) | 2 | 0 |
| 16.4 | Hotfix 16.4 | 2010-04-15 | dated title in news archive (item 68748) | 1 | 0 |
| 16.BugBash | Spring Update / Bug Bash ("16.45") | 2010-04-22 | dated title in news archive (item 68758) | 98 | 10 |
| 16.5 | Hotfix 16.5 | 2010-04-27 | dated title in news archive (item 68762) | 5 | 0 |
| 16.6 | Hotfix 16.6 | 2010-05-04 | dated title in news archive (item 68768) | 36 | 0 |
| 16.7 | Hotfix 16.7 | 2010-05-11 | dated title in news archive (item 68776) | 7 | 0 |
| 16.8 | Hotfix 16.8 | 2010-05-18 | dated title in news archive (item 68785) | 36 | 5 |
| 16.9 | Hotfix 16.9 | 2010-05-20 | dated title in news archive (item 68789) | 2 | 1 |
| 16.10 | Hotfix 16.10 | 2010-05-25 | dated title in news archive (item 68792) | 10 | 1 |
| 16.11 | Hotfix 16.11 | 2010-05-27 | dated title in news archive (item 68801) | 4 | 1 |
| 16.12 | Hotfix 16.12 | 2010-06-01 | dated title in news archive (item 68804) | 6 | 0 |
| 16.13 | Hotfix 16.13 | 2010-06-03 | dated title in news archive (item 68810) | 1 | 0 |
| 16.14 | Hotfix 16.14 | 2010-06-10 | dated title in news archive (item 68822) | 1 | 0 |

The Spring Update has the catalogue label `16.BugBash`; the community calls it "16.45". It went live between HF16.4 and HF16.5. No hotfix number is missing from the 16.0-16.14 run. The news archive month indexes and item captures are linked on [Appendix: sources](Game-Update-16-Appendix-Sources).

## What each release did (own words)

- **GU16.0 (2010-03-23), Stronghold of the Lok Revenants.**
  - Nym's theme park expansion on Lok, with new side quests and collection rewards.
  - Space: duty missions with tiered stations and a Nova/Orion token vendor, a space Piracy event, factional space commands (`/spacepvprebel`, `/spacepvpimperial`, `/spacefaction`, helper pilots) and Space Factional Presence.
  - GCW: the Region Defender system for guilds and cities (bonus, titles, war-room chat, War Planner title), and mini-turrets from faction recruiters.
  - Group dancing and City chat.
  - A broad profession pass: Beast Master, Bounty Hunter Armor Break, Jedi Saber Intercept and stance expertise, Medic, Officer Paint Target, Smuggler Lucky Break.
  - Many fixes.
- **HF16.1-16.4 (2010-03-31 to 04-15).** Theme-park credit and boss fixes, GCW mini-turret and barricade fixes, faction recruiters in cities, space droid-command and duty-mission fixes, Kessel gunships added to kill collections.
- **Spring Update / Bug Bash (2010-04-22).**
  - Items and economy: heroic decorative loot, toy AT-ST/AT-XT for invasion tokens, the Junk Dealer revamp (buy-back, inspect, no-sale flag), the Reverse Engineering enhancement module.
  - Systems: a datapad vehicle limit of 60, GCW space-zone emblems on the map, a Chronicles loot toggle, mayor and guild-leader chat rooms, invasion-general fixes.
  - Jedi: the Saber Flurry rework (charged from Saber Reflect) and a free Jedi respec.
  - Many quest fixes.
- **HF16.5 (04-27).** Fixes for Lok's water level and sinking ground; junk-dealer selling fixes.
- **HF16.6 (05-04).**
  - Week 1 of the Empire Strikes Back 30th anniversary.
  - The big Jedi expertise rework: Flurry without charges, the tree rearranged, Fidelity and Incisiveness swapped, Grace in Motion, Strangulation, Forsake Fear without a stance, longer Meditation.
- **HF16.7-16.12 (05-11 to 06-01).**
  - ESB anniversary weeks 2-4 and the wrap-up gift (HF16.12).
  - HF16.7: the Snowspeeder ITV and costume fixes.
  - HF16.8: Jedi fixes (Premonition, Guardian set, Saber Shackle) and the Beast Master tree rework (pet stored on owner death, unlimited renames, new boxes).
  - HF16.9: heroic jewelry loses Unique, and No Trade Removable arrives.
  - HF16.10: Vorpal Durni DNA and a played-time display.
  - HF16.11: bonus XP and holocron decor.
- **HF16.13 (06-03).** 81- and 84-month veteran rewards.
- **HF16.14 (06-10).** More No Trade removals.

## Snapshot boundary

SWG-Source's server code descends from a source snapshot taken in spring 2010. Comparing the catalogue against the inherited code places that snapshot between **2010-04-13 and 2010-04-22**:

- GU16.0 and HF16.1-16.4 are present.
- The Spring Update is split.
- Nothing from HF16.5 onwards came with the snapshot.

This boundary decides where to look for gaps. See [How SWG-Source master compares](Game-Update-16-SWG-Source-Comparison).
