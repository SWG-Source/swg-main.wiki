← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Clans, standing and trust

WoD is built around two witch clans and a choice between them. This page covers the clans, how a player's standing between them worked, how the player was referred to a clan, the trust badges and collections, and side switching.

## The clans

SOE's GU18.2 lore and its November 2010 "Factions in the Galaxy" feature describe:

- **Nightsisters (NS):** a dark-side matriarchy native to Dathomir. Clan Mother **Gethzerion**; door keeper **Saik**; stronghold in the north-west (door keeper at -4067,123,-113, cell r3).
- **Singing Mountain Clan (SM / SMC):** light-side witches, wary of men and distrustful of them. Clan Mother **Aujante K'lee**; door keeper **Vurlene**; stronghold on the Singing Mountain (door keeper at 158,432,4518, cell "guard").
- **Outcast clans:** witches who try to turn visitors against both main clans. In WoD they appear as seven outcasts the player can persuade toward one clan or the other.
- **Spiderclan (Spider Clan):** the common enemy of both clans in the theme park.

SOE also noted that Dathomir could only be reached by special charter transports. The same feature defined "faction" loosely, covering both the Galactic Civil War and "how groups of NPCs feel about you", which matters for the standing question below.

Each clan has mirrored NPC roles (all names from the client's conversation tables, grade A):

| Role | Nightsisters | Singing Mountain Clan |
|---|---|---|
| Clan Mother | Gethzerion (`wod_gethzerion`) | Aujante K'lee (`wod_klee`) |
| Door keeper | Saik (`wod_ns_guide`) | Vurlene (`wod_sm_guide`) |
| Sage (crafting quests) | Nightsister Sage (`wod_ns_sage`) | Singing Mountain Clan Sage (`wod_sm_sage`) |
| Vendor | `wod_ns_vendor` | `wod_sm_vendor` |
| Culinarian (fishing/hunting) | Kais (`wod_ns_witch_food`) | Vhaunda (`wod_sm_witch_food`) |
| Rancor tamer | Diax (`wod_ns_rancor_tamer_diax`) | Zideera (`wod_sm_rancor_tamer_zideera`) |
| Spider-cave quest giver | Spell Weaver Leandra | Arch Witch Azzenaj |
| Rancor-cave quest giver | Mistress of the Rancor Fath H'ray | Rancor Handler Izaryx |

## One opposed standing scale

During the prologue, each task the player turns in to Rubina helps one clan. The SOE conversation text says plainly that helping one clan angers the other. So standing is a single signed value: moving toward one clan moves away from the other.

| Question | What the evidence says | Grade |
|---|---|---|
| Is it one opposed scale? | Yes, from Rubina's SOE dialogue (`WOD-R012`). | client-data / medium |
| How much does one turn-in move it? | Unknown. The research used ±1 per turn-in (X3). | invented |
| How many turn-ins to be accepted by a clan? | "At least eight of Rubina's missions" appears only on secondary wikis (SWG Legends, fandom). **No SOE source gives a number.** HF18.3 only says "enough recognition". | secondary / low (`WOD-R013`) |
| Is there a cap? | Unknown. ±8 is a choice that keeps a full side switch to at most 16 turn-ins (X5). | invented |
| What does Rubina say at each level? | SOE has distinct lines for no support yet, balanced, slight, most and complete support for each clan, plus "ready to go" lines. The band edges are not in the data; the research chose 1-3 slight, 4-7 most, 8+ full (X4). | lines client-data; bands invented |
| Is standing a GCW-style faction or a script value? | **The 2011 client supports neither option.** The client faction-name table (`nightsister`, `mtn_clan`, `spider_nightsister`) predates WoD, and none of the 62 WoD questlists awards clan faction. Storing standing as a player objvar (`wod_prologue_quests`, positive = Nightsisters) is a labelled choice (X10). | invented |
| Do prologue quests give GCW faction? | No. The quest rows say "Rebel" with amount 0; that is a column default (`WOD-R028`). | client-data / medium |

The full invented-parameter list is in [Appendix: requirements](Witches-of-Dathomir-Appendix-Requirements#invented-parameters-x).

## Referral

When standing is high enough and the player asks Rubina about it, she offers to send the player to that clan (SOE lines `s_58` for NS, `s_119` for SM). Accepting grants a referral quest:

| Quest | Journal title | Target | Signal |
|---|---|---|---|
| `wod_rubina_goto_ns` | Travel to the Nightsister Stronghold | Door Keeper Saik (-4067,123,-113) | `arrivedNs` |
| `wod_rubina_goto_sm` | Travel to the Singing Mountain | Vurlene, Door Keeper (158,432,4518) | `arrivedSm` |

The door keepers greet a referred player with their own line and send the arrival signal. Players of the opposite clan, and players with no referral, get rejection lines. HF18.3 made Rubina's standing answer "a lot clearer" once the player was ready, which matches SOE's explicit full-support lines (`s_156` NS / `s_202` SM).

## Trust badges and trust collections

These are separate pieces of state, and the research warns against merging them:

| Item | Client ID | How it was earned on live | Grade |
|---|---|---|---|
| "Nightsister Respected Badge" `bdg_wod_ns_trust` | slot 21960 | From Rubina, the first time you talk to her with enough standing to enter the clan (HF19.12). A player who already qualified gets it on the next conversation. | primary / high (`WOD-R018`) |
| "Singing Mountain Trusted Badge" `bdg_wod_sm_trust` | slot 21961 | Same, for SM. | primary / high |
| Collection "Friend of the Nightsisters" `wod_ns_trust` | 21954 | Completing the NS referral quest (inferred from the client collection row and a secondary wiki line). | client-data / medium (`WOD-R019`) |
| Collection "Friend of the Singing Mountain Clan" `wod_sm_trust` | 21953 | Completing the SM referral quest. | client-data / medium |

GU19 added badges, but the trust badge only worked from HF19.12 (24 March 2011). The fix was not retroactive in the sense of a mass grant; it fired on the next qualifying talk with Rubina.

## Side switching

Side switching was intended and worked on live:

- On Test Center (29 Oct 2010) the developer Hjal said players could switch sides and do both sides of the theme park.
- HF19.4 (20 Jan 2011) let players who changed clan after **The Last Recruit** do **The Package** for the new clan.

So a character could hold both trust badges. How the clan storyline state was split per clan is not documented. Community reconstructions keep a per-clan flag for The Package; that is an assumption.

A community report (SWG Source Discord, August 2020) said that eight missions did not produce a referral on a 2020 test server; the thread attributed this to an incomplete Rubina script, not to the threshold being wrong. Its only support is that Discord report.

## How SWG-Source master compares

As of master after PR #430 (merged 2026-11-30), `sku.0/sys.server/compiled/game/script/conversation/wod_rubina.java`:

- stores standing in the objvar `wod_prologue_quests` (line 23), clamped to -8..+8 (lines 24-25, 44-55), with ±1 per turn-in (lines 255-276);
- treats `status > 7` / `status < -7` as full standing for the referral offer (lines 149, 195, 204), and uses the >1 / >4 / >7 band edges of the 2021 `3.1` import (lines 104-140);
- grants the referral quests at lines 318 and 322.

The trust **badges** on master come from the collection reward table (`datatables/collection/rewards.tab` lines 511-512: `wod_sm_trust_col` → `bdg_wod_sm_trust`, `wod_ns_trust_col` → `bdg_wod_ns_trust`), and the trust collections are granted when the referral quest completes (`datatables/collection/quest_completion_collections.tab` lines 27-28). That ties the badge to finishing the referral quest. On live (HF19.12) the badge came from Rubina at the first qualifying conversation, which also covered players who had qualified earlier. In most play the two routes give the same result; they differ for characters who reached full standing but never completed the referral quest. Not tested in game. See [SWG-Source comparison](Witches-of-Dathomir-SWG-Source-Comparison).
