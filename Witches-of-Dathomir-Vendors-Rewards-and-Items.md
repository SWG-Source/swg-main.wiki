← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Nightsister and Singing Mountain vendors, rewards and items

SOE's December 2010 producer note lists the reward types: crystals, weapons, clothing, structures (1-lot houses), signs, consumables and more, and says everything is tradable. It also announced many new WoD loading screens. This page collects what is known about each reward type, the clan vendors, and the hotfixes that changed items.

## Clan vendors

| What | Evidence | Grade |
|---|---|---|
| Each clan has a vendor NPC (`wod_ns_vendor`, `wod_sm_vendor` conversations in the client). | client conversation tables | A |
| GU19: vendors offer "a few" specialty items, including a new tapestry and house signs. | GU19 notes | primary |
| HF19.5: vendors have more items to trade. | HF19.5 notes | primary |
| **What the vendors sold, and for what, is not in the client.** The client has no vendor table. Prices and token costs are unknown. | absence in client data | D |
| A Test Center note of 7 Dec 2010 reportedly covered vendors and a journal entry about tameable rancors. Only a search-engine snippet of a third-party mirror survives. | unverified | none |

Vendor eligibility rules (which quests or standing unlock purchases) are also unknown. A 2020 community QA report (dsrc#95) said the SMC vendor would not sell after every quest was done; that reflects a 2020 test server, not live.

## Quest rewards and tokens

The 59 quest tables name **140 reward loot rows**; all resolve to names in the client's static item string tables. They name 20 distinct static items. Drop tables (as opposed to fixed quest rewards) are not client data.

| Reward | Where from | Notes |
|---|---|---|
| `item_wod_token_1` .. `item_wod_token_5` | most theme-park quests | WoD currency tokens. `wod_token_1` decodes as "Dathomir Amber". A community script converts a random-token item into one of tokens 1-5. A 2020 community report says WoD currency was also added as a heroic-box currency on community servers. |
| `item_wod_token_temp` | most theme-park quests | Role unknown; no client template link found. |
| `item_wod_pro_herb_reward_jar` | prologue herbs | Seed jar. |
| `item_wod_herb_reward_jar` | theme-park herbs | Seed jar. |
| toys: malkloc, shear mite, reptilian flyer | prologue enemies task | The client also has rancor and gaping spider toys. |
| WoD scene paintings, outcast painting | prologue wisdom task, Left Behind | |
| `item_wod_crafting_holocron_01` | Repair the Altar of Power | Decoded as "Allya's Holocron" in client strings (the link from quest item to that name is not certain). |
| `item_schematic_wod_sm_mask_01` | Dead is Dead | Singing Mountain mask schematic. Client complexity 25. |
| `item_outbreak_undead_blackwing_crystal` | Group Event - First Sister | Ties WoD to the Death Troopers outbreak. |
| 2,000 / 4,000 credits | prologue herbs / group bosses | |

### Crystals

The two Allya crystals (**Allya's Exile** and **Allya's Redemption**) are WoD rewards (GU19). The research's support is a 2018 SWG-Source dsrc commit (`dbfb44be`, "add Allya's Redemption and Exile crystals from GU19 WOD") and a 2020 community report; SOE's notes only say "crystals". GU19 also changed some named saber-crystal modifiers; that is not WoD (see the Bondara's Folly note on [Contradictions and open questions](Witches-of-Dathomir-Contradictions-and-Open-Questions)).

## Weapons

Client strings name: One-Handed and Two-Handed Athame and Boline, Twin Bladed Glaive, WoD Lance, Sword and Sickle, and the **Witches' War Fan**.

**War Fan (HF19.5, `WOD-R051`).** Originally acid-only and not rebuildable; from HF19.5 it can be reconstructed with a Vibro Blade Unit and is no longer limited to acid damage. The reconstruction component and how the damage type is chosen are not in any recorded source. A Nightsister vibro unit template (`vibro_unit_nightsister.iff`) exists.

A community patch (`4e1eb56c7`) removed duplicate master-item rows for `weapon_sword_2h_wod_04_01`, `weapon_sword_1h_wod_04_01`, `weapon_polearm_wod_04_01` and `weapon_war_fan_wod_04_01`. The same patch's NS/SM item descriptions looked swapped to the research; that was not resolved.

## Clothing, headgear and armour

- GU19 added "several" clothing and weapon schematics without naming them.
- The WoD clothing schematics include NS and SMC bicep and bracer armour pieces, backpacks, boots, dresses, hats (NS styles 1 and 3, SM styles 1 and 2, the SM mask), pants, shirts and SM skirts.
- **HF19.2:** Singing Mountain Clan headgear is wearable by both genders and every species except Wookiees and Ithorians. How that rule was expressed on the server is unknown (the shared hat template inherits from the base hat with no species rule).
- A SWG-Source tracker record (qa-testing#797) reports a Nightsister carnage beret not visible on female Trandoshans.
- The Mutant Rancor boss drops NS bracer and SMC bicep/bracer schematics in the community boss script (see [Creatures, bosses and the Spiderclan](Witches-of-Dathomir-Creatures-Bosses-and-Spiderclan) for why its rates have no provenance).

## Huts (1-lot houses)

| Fact | Evidence | Grade |
|---|---|---|
| Two huts: `player_house_wod_ns_hut` and `player_house_wod_sm_hut`. | client templates | A |
| **NS hut uses `appearance/ply_all_dant_small_mud_hut.pob`; SM hut uses `appearance/ply_all_dath_mtn_clan_hut.pob`.** Each `.pob` has two cells. | client templates (`WOD-R053`) | client-data / high |
| NS deed shows the small mud hut item; SM deed shows the mountain-clan hut item. | client assets | A |
| HF19.2: items can be moved up in both huts. | HF19.2 | primary |
| HF19.2: huts no longer restricted as merchant tents. | HF19.2 | primary |
| Footprints and placement rules | not client data | D |

SOE never names a "Nightsister hut" or "Singing Mountain hut" in notes; it says "both Witches of Dathomir Huts".

## Signs, furniture and decorations

- GU19: new house signs and a new tapestry from the vendors. HF19.4 fixed WoD house sign positions on several structures.
- The client has five sign items (`skillmod_wod_sm_*`) and five `sign/player/wod_sm_*` templates using `thm_dath_*sign*.apt` appearances. The shutdown client's skill-mod listing adds `special_sign_wod_sm_01_banner/_hanging/_standing`, `_sm_02_banner` and `_sm_03_banner`.
- Decoded client items include banners "The Maiden", "The Mother" and "The Crone", a Nightsister Tower, a Singing Mountain Trilithon, floating stones, NS gate and walls, SM wall, potted plants and trees (theme-park trees 01-12), seed jars, Doll Gourd, Bloom Fruit, Healing Salve, paintings and toys.
- About 99 WoD draft schematics exist in the client, most of them furniture (61), plus Nightsister boots/dress/pants/shirts, weapon appearances, the two huts and the crafting template. Their ingredient lists are not client data.
- Potted trees: HF18.3 fixed the Nightsister Medium Potted Tree Style I appearance and GU19 fixed the Singing Mountain one. These are two different trees.

## Mounts and pets

- A Spider Queen mount deed (`mount_spiderqueen_generic_deed`) exists in the client data.
- SOE's gallery shows a player on a rancor mount in full Nightsister regalia. The rancor-taming quest leads a tamed rancor to the corral; whether players kept rancor mounts from WoD is not stated in any SOE source found.
- Community reports (2018, 2020; SWG Source Discord) say two WoD bosses dropped DNA. HF19.2's Beast Mastery note added DNA for the Dathomiri Bane Back Spider.

## How SWG-Source master compares

- **Huts are swapped on master.** `sku.0/sys.shared/compiled/game/object/building/player/shared_player_house_wod_ns_hut.tpf` line 18 sets `portalLayoutFilename = "appearance/ply_all_dath_mtn_clan_hut.pob"`, and `shared_player_house_wod_sm_hut.tpf` line 18 sets `ply_all_dant_small_mud_hut.pob`. That is the opposite of the 2011 client. The same swap was found on the 2026 `feature/wod-integration` branch; the 2021 `3.1` branch had corrected it (commit `8a8910f76`), as had client-assets commit `37f7bc1ccd53`. Rebuilding these TPFs could overwrite correct compiled client assets with the swapped layout.
- PR #430 says it restores seven boss-reward schematic definitions and the WoD vendor set; vendor stock on master is necessarily a reconstruction, since the client has no vendor table.
- The Allya crystals have been in SWG-Source dsrc since 2018 (`dbfb44be`).
