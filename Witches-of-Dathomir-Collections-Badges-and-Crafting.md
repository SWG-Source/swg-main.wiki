← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Collections, badges, altars and crafting

GU19 added "new collections", "new badges" and "new crafting quests" without naming any of them. The Test Center notes of 3 Dec 2010 admitted that collection icons were still missing. Everything named here comes from the 2011 client's collection table (`collection.iff`, resolved from `hotfix_59_shared_00.tre`) and its strings.

## Collection rows in the client

| Row(s) | Slot IDs | Purpose |
|---|---|---|
| `bdg_wod_ns_trust`, `bdg_wod_sm_trust` | 21960, 21961 | Trust badges ("Nightsister Respected Badge", "Singing Mountain Trusted Badge"); see [Clans and trust](Witches-of-Dathomir-Clans-and-Trust) |
| `wod_ns_trust`, `wod_sm_trust` | 21954, 21953 | Trust collections ("Friend of the Nightsisters", "Friend of the Singing Mountain Clan") |
| `wod_prologue_herb_01` | 16108-16112 | SM herb turn-ins (max 5) |
| `wod_prologue_ns_herb_01` | 16113-16118 | NS herb turn-ins (max 5) |
| `kill_rancors_01` | 21846-21850 | rancor-teeth turn-ins |
| `kill_spiders_01` | 21851-21855 | spider-emblem turn-ins |
| `singing_outcasts_01` | 21856-21860 | outcasts persuaded for SM |
| `nightsister_outcasts_01` | 21861-21865 | outcasts persuaded for NS |

The six prologue counters have a maximum of 5 and clear on completion. Linking each counter to a turn-in type is inferred from the slot names, and **any completion reward for these counters is unknown from the client** (`WOD-R020`, client-data/low).

The theme park adds a badge book, `col_bdg_wod_theme_park` (21 badge slots), and an achievement page `wod_theme_park`, which also holds 18 later-content collections.

## Badge and collection names (client strings)

**Badges, one per clan:** Piper, Give a Witch a Fish, Fresh Meat, Purification, Arachnophobia, Unlocking the Past.

**Shared badges:** Sisters of the Void; First, Second and Third Sister of the Void; Rancor Euthanasia; Spiderclan Regicide.

**Collections:** Witches of Dathomir Theme Park; Defeated Kyrisa's Pet; Nightsisters: The Whole Truth; Everyone Hates Spiders; Nightsister Angler; Nightsister Hunter; Nightsister Rancor Taming; Mutant Rancor Hunter; Spider Clan Hunter.

Which quest feeds which badge is mostly evident from the names (Fish = fishing, Fresh Meat = hunting, Piper = rancor taming, Rancor Euthanasia = the rancor boss, Spiderclan Regicide = the Queen Mother), but the client does not record the server-side grant.

## Altars and crafting quests

### Repair-altar quests (trader route)

Four damaged altars in the wild, the same four for both clans. NS players report to the Nightsister Sage (-4002,0,-58 in the table; y=0 is SOE's), SM players to the Singing Mountain Clan Sage (156,430,4527).

| Altar (NS quest name) | Location | Reward |
|---|---|---|
| Altar of Inner Calm | -1150,128,1281 | token 4 |
| Altar of Dominance | 1455,135,1387 | token 4 |
| Altar of Wisdom | -6703,125,3087 | token 2 |
| Altar of Power | 2774,15,6466 | token 2 and `item_wod_crafting_holocron_01` |

The SM quests are all titled "Repair the Altar".

Client data (grade A):

- The altars are `object/tangible/content/shared_wod_crafting_alter_1..4.iff`, placed by the client buildout (chunks 4_5, 5_5, 1_6, 6_8) at the quest waypoints.
- The repair parts are `theme_park/wod/shared_wod_crafting_alter_key_1..4.iff`, crafted from draft schematics `item/theme_park/shared_wod_crafting_alter_1..4.iff`. The schematics carry crafting values `crafting:wod_crafting_1..3/4` on a 1-10 scale.
- What part quality was required, and the ingredients, are not client data.

The 4th repair quest of each clan feeds a "trader" collection in community data.

### Sister altars

The Voidsister encounters start at altars (the Huntress altar is at -4841,135,-2938 per the quest; the client buildout places a first-sister altar). **No SOE source mentions altars or their cooldowns.** Community code uses a reuse timer on the player (`wod.altarTimeout`); its value has varied between branches (3 s originally, 90 s on the 2026 integration branch) and none of it has evidence behind it (`WOD-R055`, inferred/low).

## Engine note: altar part checks

The research found that a common community way of checking altar part quality cannot work as written. A script that reads `crafting_attributes.crafting:wod_crafting_N` from the dropped part will never see a value, because the engine keeps `crafting_attributes` only on manufacture schematics and factory crates. The SOE item-component manufacture script writes `crafting_components.<name>` instead. (Grade B/C: engine source read, no runtime test.)

## How SWG-Source master compares

On master after PR #430:

- **Collections and badges.** `sku.0/sys.server/compiled/game/datatables/collection/rewards.tab` lines 505-533 define rewards for the prologue counters (seed jars, the mutated rancor and gaping spider toys, two paintings), the two trust badges and the theme-park badges (`bdge_wod_rancor_boss`, `bdge_wod_spider_boss`, `bdge_wod_sister_1..3`, per-clan rancor, spider, entertainer, trader, hunting and fishing badges). `quest_completion_collections.tab` lines 27-51 tie quest completion to those collections. The prologue counter rewards are a reconstruction; the 2011 client does not record them. PR #430 states that all 29 visible WoD theme-park collections were audited against their reward sources.
- **Crafting altar.** `script/theme_park/wod/crafting_altars.java` line 81 compares the dropped item's template name with Java `==`. In Java that compares object identity, and the right-hand side is built by string concatenation, so a valid part is not reliably recognised. Lines 130-131 send `repairedAltar` before destroying the part and do not check that the destroy succeeded.
- **First sister altar.** `script/theme_park/wod/first_sister_altar.java` line 55 lets a player through if the task is active **or** the player has not completed `killSister1`, so a player without the quest at all passes. Lines 82-83 set `wod.altarTimeout` on the player and send `resetWoDAltarTimeOut` to the player after 3 s; the only handler (line 88) is on the altar script and has a non-standard three-argument signature, so the research's concern that the timeout never clears applies here. The menu and "too soon" text reuse unrelated strings `pet/pet_menu:menu_store` and `spam:snowball_not_ready` (lines 20-21).
- `second_sister_altar.java` line 55 requires three completed tasks before the same either/or check (line 57).

None of this has been confirmed in game here.
