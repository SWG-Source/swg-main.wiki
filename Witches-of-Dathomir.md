# Witches of Dathomir (2010-2011): how it worked on live

Witches of Dathomir (WoD) was SOE's last big theme park for Star Wars Galaxies. The prologue went live in Game Update 18.2 on 4 November 2010 and the full theme park in Game Update 19 on 14 December 2010. Hotfixes followed until HF19.12 on 24 March 2011, and no later patch note touches it, so that is the state that was live at the 15 December 2011 shutdown. Players worked for the warlord Omogg and the witch Rubina, built standing with the Nightsisters or the Singing Mountain Clan, then ran each clan's storyline, three Sisters of the Void, two group bosses and a set of trader, entertainer and fishing quests. These pages reconstruct how it worked from SOE's own patch notes and news (read through the Wayback Machine) and from the 2011 client data. They also compare it with SWG-Source `master`, which gained WoD through dsrc PR #430 on 30 November 2026.

## Key findings

1. **Two releases, not one.** Prologue in GU18.2 (4 Nov 2010), theme park in GU19 (14 Dec 2010). GU18.0 (21 Oct 2010) was the Galactic Moon Festival, not WoD.
2. **HF19.12 (24 Mar 2011) is the last WoD change.** Captured notes for HF19.13 to HF22.1 contain nothing for WoD. HF19.15-19.18 exist as titles only; HF19.14 is not attested in any SOE capture.
3. **The name is "Witches of Dathomir".** "Wrath of Dathomir" has no support in SOE pages or client data.
4. **Entry:** Omogg's Representative in the Dathomir Trade Outpost (552,6,3074) → two hologram "walkabouts" → Rubina's camp (-3177,21,3184) → repeatable herb, enemy and outcast tasks → referral to door keeper Saik (NS) or Vurlene (SM).
5. **Standing is one opposed scale:** helping one clan angers the other. **No SOE source gives the number of missions needed.** "Eight" comes only from secondary wikis. Step size, bands and cap are unknown.
6. **Side switching was intended and worked.** A developer confirmed it on Test Center; HF19.4 let players who switched after "The Last Recruit" do "The Package" for the new clan. A character can hold both trust badges.
7. **Trust badges came from Rubina** (HF19.12): granted the first time a player with enough standing talks to her. They are separate from the "Friend of..." trust collections, which come from the referral quests.
8. **The client holds 59 WoD quests** (14 prologue, 45 theme park), 27 WoD conversation tables, the WoD collections and badges, 15 WoD combat actions and 14 WoD buffs. Quest tables and conversation text are client data (grade A).
9. **Rubina's SOE string table uses numbered keys** (`s_NNN`, 99 keys). It matches SWG-Source's 2018 `clientdata` copy byte for byte. The 2021 community scripts used a renumbered replacement table that shows wrong lines on the SOE client.
10. **Huts:** the Nightsister hut uses the Dantooine small mud hut layout and the Singing Mountain hut the Dathomir mountain-clan hut layout (client data, high confidence). HF19.2 allowed raising items in both and removed a merchant-tent restriction.
11. **Boss stats, loot rates and ability assignments are unknown.** The client gives the boss names, how waves bring them in, buff values and stack caps (for example `wod_rancor_mutation`: 10 stacks of 5% damage division). The commonly used 618,125 HP and 5/15/15% drops for the mutant rancor have no provenance.
12. **Vendor stock is unknown.** The client has no vendor table. SOE says only "a few specialty items", including a tapestry and house signs, with more added in HF19.5.
13. **No SOE source mentions altars or cooldowns.** Altar timers in community code (3 s, 90 s) are inventions.
14. **The Spiderclan breeding cave is never placed by the client.** The template exists, but no buildout puts it in the world, so its live position is unknown.
15. **Trader and entertainer quests stopped giving combat XP** in HF19.2. How the right XP type was routed is not documented.
16. **The War Fan** became rebuildable with a Vibro Blade Unit and stopped being acid-only in HF19.5. The component mechanism is unknown.

## How SWG-Source master compares

dsrc PR #430 (merged 2026-11-30, merge commit `9cc4c1085`; companions serverdata#6 and client-assets#31) brought the full WoD set to master: quests, conversations, collections, creatures, spawns, vendors, crafting, rewards and world data. The PR asks for community testing. The checks below read master at `3ed6a44e8` (13 Dec 2026); paths are under `dsrc/sku.0/sys.server/compiled/game/` unless noted. None was tested in game.

**Has (matches live in outline):**
- the whole prologue and both clan routes, the referral quests and Rubina's follow-on chain;
- signed standing with ±1 per turn-in and a ±8 cap (`script/conversation/wod_rubina.java:23-55, 255-276`), with random enemy and outcast task picks (`:236-248`);
- collection and badge rewards (`datatables/collection/rewards.tab:505-533`, `quest_completion_collections.tab:27-51`).

**Differs from live:**
- **Huts are swapped.** `sku.0/sys.shared/compiled/game/object/building/player/shared_player_house_wod_ns_hut.tpf:18` uses the mountain-clan hut layout, and `..._sm_hut.tpf:18` uses the mud hut. The 2011 client has the reverse.
- **Trust badge timing.** On master the badge is the reward for the trust collection, which completes with the referral quest (`rewards.tab:511-512`, `quest_completion_collections.tab:27-28`). On live, Rubina granted it at the first qualifying conversation.
- **Rubina's text keys.** The master script reads 104 named keys (for example `npc_status_full_nightsister`) and none of SOE's numbered `s_NNN` keys. It relies on the companion client-assets table, not SOE's `wod_rubina.stf`.

**Rests on no live evidence:**
- mutant rancor HP 618,125 and 5/15/15% schematic drops (`script/theme_park/wod/wod_mutant_rancor_combat.java:34, 202-227`);
- the 250 m entry aggro vs 104 m recovery radius, and a `static` `buffStartTime` shared across instances (`:31, 35, 45`);
- vendor stock, the prologue counter rewards, and the band edges >1/>4/>7 (`wod_rubina.java:104-149`).

**Code problems carried over from earlier community branches:**
- the first-sister altar admits players without the quest (`script/theme_park/wod/first_sister_altar.java:55`);
- its timeout reset goes to the player while the handler sits on the altar with a non-standard signature (`:82-92`);
- the crafting altar compares strings with `==` and signals before destroying the part (`script/theme_park/wod/crafting_altars.java:81, 130-131`);
- token conversion ignores item-creation failures (`script/theme_park/wod/random_wod_token.java:59-64`).

Details are on [SWG-Source comparison](Witches-of-Dathomir-SWG-Source-Comparison).

## Contents

**Topics**
- [Release and patch history](Witches-of-Dathomir-Release-History)
- [Clans, standing and trust](Witches-of-Dathomir-Clans-and-Trust)
- [The prologue: Omogg, the Trade Outpost and Rubina](Witches-of-Dathomir-Rubina-Omogg-and-the-Trade-Outpost)
- [Theme park quests and storyline](Witches-of-Dathomir-Quests-and-Storyline)
- [Nightsister and Singing Mountain vendors, rewards and items](Witches-of-Dathomir-Vendors-Rewards-and-Items)
- [Creatures, rancors, bosses and the Spiderclan](Witches-of-Dathomir-Creatures-Bosses-and-Spiderclan)
- [Collections, badges, altars and crafting](Witches-of-Dathomir-Collections-Badges-and-Crafting)
- [Changes to Dathomir: caves, buildouts and structures](Witches-of-Dathomir-Dathomir-World-Changes)
- [How SWG-Source compares](Witches-of-Dathomir-SWG-Source-Comparison)
- [Ranking and confidence schemes](Witches-of-Dathomir-Ranking-Schemes)
- [Contradictions and open questions](Witches-of-Dathomir-Contradictions-and-Open-Questions)

**Appendices**
- [The 59 WoD quests in the 2011 client](Witches-of-Dathomir-Appendix-Quest-Roster)
- [The 55 reconstruction requirements](Witches-of-Dathomir-Appendix-Requirements)
- [Combat data](Witches-of-Dathomir-Appendix-Combat-Data)
- [Primary sources](Witches-of-Dathomir-Appendix-Primary-Sources)
- [SWG-Source tracker records](Witches-of-Dathomir-Appendix-Tracker-Records)
- Source URLs: [SOE pages and forums](Witches-of-Dathomir-Appendix-Source-URLs-SOE) · [Other archives, wikis and video](Witches-of-Dathomir-Appendix-Source-URLs-Archives-and-Wikis) · [SWG-Source issues](Witches-of-Dathomir-Appendix-Source-URLs-SWG-Source-Issues) · [SWG-Source code and history](Witches-of-Dathomir-Appendix-Source-URLs-SWG-Source-Code)

## Sources and confidence

- **SOE primary sources:** the "Current update" patch-notes page (Wayback captures from January, June, August and November 2011), the Test Center threads of 29 Oct and 3 Dec 2010, the GU19 and HF18.5 forum posts, producer notes, features and the WoD gallery. Patch wording on these pages is paraphrased.
- **Client data:** a copy of the SWGSource v3.0 client, read only through SOE's own data trees. Its SOE files match community copies where checked, but there is no independent retail copy to verify it.
- **Secondary sources:** the SWG Legends and fandom wikis, SWG-Source qa-testing transcriptions of the patch notes, 2020 dsrc QA eyewitness reports, and a player's Galactic Gathering 2010 report.
- **Community code:** used only for comparison, never as evidence of live behaviour.
- **Community reports (SWG Source Discord):** used as leads; each page says where a fact rests on one.

Every fact carries a grade. The schemes are explained on [Ranking and confidence schemes](Witches-of-Dathomir-Ranking-Schemes). In short: **primary** (SOE text), **client-data** (2011 client files), **secondary**, **inferred**, **invented** (labelled `X#`, never SOE behaviour), each with high, medium or low confidence. Client extractions use grades A (verbatim client data) to D (unknown). No SOE-era video of WoD was reviewed. No full playthrough establishes the exact December 2011 state.
