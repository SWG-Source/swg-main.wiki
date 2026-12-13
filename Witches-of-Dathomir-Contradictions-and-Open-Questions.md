← [Witches of Dathomir (2010-2011): how it worked on live](Witches-of-Dathomir)

# Contradictions and open questions

## Contradictions between sources

| # | Topic | One side | Other side | Resolution |
|---|---|---|---|---|
| C1 | HF19.14-19.18 | SOE's "Current update" page jumps from 19.13 to 19.19; an early research draft said 19.14-19.18 never existed. | The SOE forum Announcements board lists 19.15, 19.16, 19.16.1, 19.17 and 19.18 with dates; SWG Legends dates HF19.14 to 7 Apr 2011. | 19.15-19.18 exist but are title-only (19.16.1 has text, no WoD). HF19.14 is unattested in any primary capture; one cross-system plan adopted "~April 2011" at grade C, reversibly. |
| C2 | HF19.3 date | SOE: no news post, between 10 and 20 Jan 2011. | SWG Legends: Thursday 13 Jan 2011. | Kept as "no date found". |
| C3 | HF19.7 date | SOE: 17 Feb 2011. | SWG Legends index: unresolved. | SOE date kept. |
| C4 | HF18.6 date | SOE: undated. | SWG Legends: 31 Dec 2010. | Unresolved; HF18.6 has no WoD content anyway. |
| C5 | Name | Some generated and community text says "Wrath of Dathomir". | SOE pages, the shutdown client (10 strings) and community discussion (26 hits) all say "Witches". | **Witches of Dathomir.** |
| C6 | Potted trees | A tracker read HF18.3 (NS tree) and GU19 (SM tree) as conflicting. | | Two different trees, two fixes. No conflict. |
| C7 | Rubina mission count | SWG Legends / fandom and the 2021 `3.1` code: at least eight missions. | SOE: only "enough recognition". | Kept as secondary/low. Bands and cap are inventions. |
| C8 | Standing storage | HF19.12 uses the word "faction"; the baseline faction table has `nightsister`, `mtn_clan`, `spider_nightsister`. | The 2011 client has no clan faction rewards, and its faction-name table predates WoD. | The client supports neither option. An objvar is a labelled invention. |
| C9 | Altar cooldown | 2026 integration branch: 90 s, never reset. | PR #307 (2021): 3 s (questioned in review); 2021 `3.1`: none; SOE: nothing. | Unknown (inferred/low). |
| C10 | Mutant rancor HP and loot | Community script: 618,125 HP; 5/15/15% drops. | SOE: only "will now correctly drop loot". | No provenance. |
| C11 | Hut appearances | 2026 integration branch (and, as of Dec 2026, master's shared templates): NS = mountain-clan hut, SM = Dantooine mud hut. | 2011 client (and 2021 `3.1` fix `8a8910f76`, client-assets `37f7bc1c`): NS = Dantooine small mud hut, SM = mountain-clan hut. | The client wins (client-data/high). |
| C12 | Hut merchant restriction | A first source map credited community commit `7cb76351` with the HF19.2 merchant-tent fix. | Review: that commit only changes `cell_height.tab` (both huts, `.iff` paths, cell `r1`), which relates to raising items, not merchant status. | Corrected; the merchant-tent rule remains unmapped. |
| C13 | Herbs | The client names seven herbs (Lesset, Ongmuel, Greybush, Redweed, Rinor, Remmy, Forest Mushroom). | The journal asks for five herbs, three of each. | Seven names are not seven required herbs. The extra two have no known role. |
| C14 | Bondara's Folly (GU19, not WoD) | GU19 forum post: 6%. | SOE site list: 5%, while also saying "increased to 6%". | Flagged only; not WoD. |
| C15 | Source policy | The older WOD-P001-P021 candidates came from SWG Legends. | SWG Legends runs custom systems and is not a reliable source for live. | The R-IDs supersede them; SWG Legends kept as secondary S1. |
| C16 | Gallery and prologue feature captures | The requirements cite news 68975 and 69020. | Some captures of those IDs contain only page chrome. | Captions were taken from other captures (news 69017; timestamps 20101115084744, 20110924001605). |
| C17 | P-numbers | The primary-source sweep and the requirements number SOE sources differently (e.g. sweep P10 = news 68991, requirements P10 = 69017). | | These pages use the requirements' numbering unless marked "sweep". |
| C18 | Huntress profile | One design put the Huntress ability profile on the boss-fight row `wod_first_sister`. | Review wanted it on the kill target `wod_first_sister_aggro`. | Design question, not live evidence. |
| C19 | Patch 56 identity | Community: "GU16 is patch 56" vs "patch 56 = GU19" vs "WoD is patch 56/57". | | Unverified. Client data puts WoD in patch_56/57 trees. |
| C20 | Cave entrance boulders | Community removed three buildout rows via a custom TRE. | No final-day client was available; terrain was changed at the same time. | Unresolved client edit. |
| C21 | Rubina's baskets | The requirements cite client templates `basket_rubina_ns` / `_sm`. | A later full client extraction found no client file named "basket"; the basket objects appear among those the 2026 community branch added. | Open. The link from the basket signals to the client's herb-storage furniture is grade C. |
| C22 | First Sister's name | Confirmed Dead calls the Huntress "Naija Kymeri". | The Group Event - First Sister text says "the Huntress Dai-Jara". | Both are SOE strings; unresolved. |

## Open questions

### Not in any primary source found

- crafting altars and sister altars;
- named schematics other than the War Fan;
- rancor-taming and mount mechanics ("charm a rancor" is only a tease);
- any cooldown or lockout duration;
- heroic mechanics;
- a Spider Clan entry NPC;
- "Mountain Clan" as a separate faction (only "Singing Mountain Clan");
- the huts by clan name;
- a full quest list.

### Missing captures

- Only page 1 of each Test Center thread is archived, so later developer replies are lost.
- No Test Center notes for 7 Dec 2010, mid-December 2010 or the Jan-Mar 2011 hotfixes. A third-party mirror of the 7 Dec notes (said to mention vendors and which rancors can be tamed) is blocked and unarchived.
- No forum announcement threads for GU18.2, HF18.3 or HF18.4.
- HF18.6 and HF19.3 are undated.
- The SOE Knowledge Base article "dathomir witch clans" (`a_id/10275`) has no captures.
- A Stanford SWAP copy of SOE content (`content.vm?id=66967`) returned 403.
- swg.fandom pages could not be read (Cloudflare challenge), so the "eight missions" line is a search snippet.

### Values with no evidence

- Rubina's standing step, bands, cap and exact threshold.
- Whether standing was a faction or a script value.
- Boss stats, loot tables and drop rates; ability values beyond the client rows; which mob uses which ability; summon counts, lifetimes and leash; mutation cadence and stack triggers.
- The altar reuse delay.
- Vendor stock, prices and eligibility.
- Rewards for the six prologue counters, and the 18 later-content collections' grant rules.
- The Spiderclan breeding cave's world position.
- How trader and entertainer quests avoided combat XP after HF19.2.
- Unplaced Rubina keys `s_8`, `s_148`, `s_152`.

### Client provenance

The client used is a copy of the SWGSource v3.0 client, read only through SOE's own trees (community `swgsource` trees excluded). Its SOE files match community copies byte for byte where checked (for example `wod_rubina.stf`), but **there is no independent retail copy to check it against**. A shutdown-era client copy agrees on the shared files and is itself unauthenticated.

### Live presentation

Community reports (SWG Source Discord, 2020) describe the live basket particle effects, basket placement, quest icons and some conversation text differently from community rebuilds. No SOE-era footage was reviewed. **No available full playthrough establishes the 15 December 2011 state.**
