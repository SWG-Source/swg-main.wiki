← [Game Update 18 (2010) and its hotfixes](Game-Update-18)

# GU18: Fishing record and elusive fish collections (Hotfix 18.5)

Hotfix 18.5 (2010-11-23) changed the record fishing collections and badges. Instead of needing an actual record fish, a player now only had to catch a fish whose Length Genetics (shown in the fish's Examine window) is Gigantic or better, and the collections and badges were renamed to match. SOE said the rest of the record fish system was unchanged (no planned reset; record tracking, listing and renaming, Examine info, the holder title and the NPC comm message all stay), and that the ELUSIVE fish system was also unchanged: 70 ELUSIVE fish badges and the permanent guild/city travel point perk.

This page covers the `collections` lines. Paths are under `sku.0/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`.

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence | tracker |
|---|---|---|---|---|---|---|
| GU-18.5-007 | 18.5 | Record fishing collections and badges only require catching a fish with Gigantic or better Length Genetics, shown in the fish Examine window. | mechanic; T; 2010: ABSENT, high, i3, c3 | PARTIAL | `collection.tab` has 446 `bdg_fishing_record_*` / elusive rows, but `library/fishing.java` has no Gigantic / length-genetics rule. | [qa#403](https://github.com/SWG-Source/qa-testing/issues/403) |
| GU-18.5-008 | 18.5 | The fishing collections and badges are renamed for the Gigantic-fish rule instead of "Record" fish. | UI text; T; 2010: ABSENT, high, i1, c3 | PARTIAL | Rows present; the names are client `collection_n` strings. | [qa#402](https://github.com/SWG-Source/qa-testing/issues/402) |
| GU-18.5-009 | 18.5 | The record fish system is otherwise unchanged: no planned reset; tracking, listing, renaming, Examine info, holder title and NPC comm message remain. | mechanic (no-change note); not testable; 2010: ABSENT, high, i3, c3 | PARTIAL | `library/fishing.java:37` keeps `record_fish_current_max` leaderboard object variables (community work from the GU17.9 era). The full record system (titles, renaming, NPC comm message) was not checked. | [qa#401](https://github.com/SWG-Source/qa-testing/issues/401) |
| GU-18.5-010 | 18.5 | The ELUSIVE fish system is unchanged: its 70 ELUSIVE fish badges and the permanent guild/city travel point perk stay. | mechanic (no-change note); not testable; 2010: ABSENT, high, i3, c3 | PRESENT (community) | `library/fishing.java:20-35` and `:221-226`: elusive fish system with 70 per galaxy, `bdg_fishing_elusive_fish_*` badges, and a count toward the guild/city travel perk (`ed2d71784`, `ce2d8cd7f`, 2020). | [dsrc#199](https://github.com/SWG-Source/dsrc/issues/199) (open) |

## Notes

- GU-18.5-009 and GU-18.5-010 are "nothing changed" notes. They describe the system as it stood in late 2010, which makes them useful reference for the record and elusive fish behaviour SWG-Source rebuilt.
- The Gigantic threshold is the only rule change. It is a small edit to the record-collection grant path in `library/fishing.java`, plus client string names.
