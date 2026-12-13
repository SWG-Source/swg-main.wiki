← [Game Update 18 (2010) and its hotfixes](Game-Update-18)

# GU18: GCW, invasions and PvP (Hotfix 18.4)

Hotfix 18.4 (2010-11-18) carried the Galactic Senate issue list plus several Galactic Civil War changes: city invasions that failed to start, underworld faction for slicing GCW supply terminals, fatigue only from tier 3 upward on a failed slice, factional helper status on the character sheet, and click-to-deathblow in guild wars. This page covers the `gcw` and `pvp` lines.

Paths are under `sku.0/sys.server/compiled/game/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`.

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence | tracker |
|---|---|---|---|---|---|---|
| GU-18.4-004 | 18.4 | Issue heading: for neutral characters, the GCW tab of the character sheet left out their factional helper status. | announcement (issue heading); not testable | N/A | Heading for GU-18.4-005. | - |
| GU-18.4-005 | 18.4 | The character sheet GCW tab shows the character's factional helper status, but only on the character's own sheet; other viewers still see Civilian. | mechanic (client UI); T; 2010: UNKNOWN, low, i1, c0 | N/A in dsrc; client-side change exists | Client-only display. SWG-Source client-tools has a commit titled "Fix #11 - GU 18.4 - GCW Tab Display" (Mercenary status). The Dec 2011 client names `faction_neutral_*helper` string keys for this tab. | [client-tools#11](https://github.com/SWG-Source/client-tools/issues/11) (closed 2021-08-14) |
| GU-18.4-008 | 18.4 | An incapacitated guild-war combatant can be finished off by a click from an enemy guild-war combatant. | mechanic; T; 2010: UNKNOWN, low, i2, c0 | UNKNOWN (not verified) | Click-to-deathblow is decided by client attackability and the engine's PvP rules (C++ in SWG-Source/src), which were not checked. | [qa#410](https://github.com/SWG-Source/qa-testing/issues/410) |
| GU-18.4-009 | 18.4 | Fix city invasions sometimes failing to start properly. | bugfix; T; 2010: ABSENT, low, i3, c0 | UNKNOWN (not verified) | The GCW city invasion controller exists; the specific start-failure fix could not be identified. | none found |
| GU-18.4-010 | 18.4 | Slicing a GCW supply terminal at tier 6, 8, 9 or 10 grants 5, 10, 15 or 20 underworld faction points. | mechanic; T; 2010: ABSENT, high, i2, c0 | ABSENT | `gcw_supply_terminal.java:92-147`: tiers 4/6/8/9/10 grant tokens and collection items only; no underworld faction anywhere in the file. | [qa#409](https://github.com/SWG-Source/qa-testing/issues/409) |
| GU-18.4-011 | 18.4 | A failed slice of a GCW supply terminal causes fatigue only if the player is at tier 3 or higher. | mechanic; T; 2010: ABSENT, high, i2, c0 | ABSENT | `gcw_supply_terminal.java:268-270` resets the tier and always calls `applyFatigue`. | [qa#408](https://github.com/SWG-Source/qa-testing/issues/408) |

## Live numbers worth keeping

| slicing tier | underworld faction granted (live, from 18.4) |
|---|---|
| 6 | 5 |
| 8 | 10 |
| 9 | 15 |
| 10 | 20 |

Failed slice: fatigue applies from tier 3 upward only.

## Notes

- Hotfix 18.4 is dated 2010-11-18 by SOE news item 68995, so the client-tools GCW-tab commit can be tied to a dated live change.
- The SWG-Source engine (`src`) and client-tools sources were not searched for this page; the client-tools commit is cited by its title.
