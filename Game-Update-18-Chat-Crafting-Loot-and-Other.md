← [Game Update 18 (2010) and its hotfixes](Game-Update-18)

# GU18: Chat, crafting, loot, Beast Master, bazaar and other lines

The remaining GU18 lines: tutorial-zone tell and mail blocks (18.3), new OOC system messages (18.4), the Galactic Senate preamble (18.4), a weapon deconstruction fix and a lightsaber crystal display fix (18.1), the Beast Master Flank fix (18.2) and the STAP-1 deed name on the bazaar (18.5). Subsystems: `chat`, `crafting`, `loot`, `beast_master`, `misc`, `economy_bazaar`.

Paths are under `sku.0/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`, unless they name another repository.

## Chat and roleplay

The three chat lines are **client-side**. The Dec 2011 client itself refuses to start a tell or send mail in the tutorial scenes, and shows the OOC messages when the OOC title bit changes, against an unchanged server. The server only needs to keep the tutorial scene names the client checks for.

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence | tracker |
|---|---|---|---|---|---|---|
| GU-18.3-004 | 18.3 | Starting a tell is blocked in the tutorial zones (Ord Mantell Space, Station Gamma, Tansarii Point Station, Millennium Falcon, Imperial Station); `/reply`, `/retell`, `/rtell` and `/ttell` still work. | mechanic (client); T | N/A in dsrc; client-tools change differs from live | SWG-Source client-tools commit "Block Tells/Mail in NPE #12 #13" also blocks `/ttell` and `/retell`, which the live note says still work. | [client-tools#13](https://github.com/SWG-Source/client-tools/issues/13) (closed 2021-08-14) |
| GU-18.3-005 | 18.3 | Mail cannot be sent from the same five tutorial zones. | mechanic (client); T | N/A in dsrc; client-tools change present | The same client-tools commit disables the mail buttons while `Game::isTutorial()` is true. | [client-tools#12](https://github.com/SWG-Source/client-tools/issues/12) (closed 2021-08-14) |
| GU-18.4-001 | 18.4 | Preamble: this hotfix's changes come from Galactic Senate feedback on the SWG forums. | announcement; not testable | N/A | Preamble. | - |
| GU-18.4-002 | 18.4 | Two new system messages, "You are now OOC." and "You are no longer OOC.", appear when the roleplay OOC title is toggled. | mechanic (client); T | N/A in dsrc | No server change is needed: the server `/ooc` toggle already exists (`PlayerObject.cpp`, engine), and the client shows `ooc_true` / `ooc_false` on the bit change. No client-tools change was found. | [qa#414](https://github.com/SWG-Source/qa-testing/issues/414) (open) |

## Crafting, loot, Beast Master and bazaar

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence | tracker |
|---|---|---|---|---|---|---|
| GU-18.1-005 | 18.1 | BWDL19 and Jinkins J-1 rifles can be deconstructed and recrafted correctly. | bugfix; T; 2010: ABSENT, low, i2, c1 | PRESENT (by tracker) | qa#419 was closed qa-approved on 2021-08-30 with a tester screenshot. No dsrc commit was identified, so the 2010 code may already have behaved correctly. | [qa#419](https://github.com/SWG-Source/qa-testing/issues/419) (closed) |
| GU-18.1-006 | 18.1 | Adding pearls to a lightsaber holding a Cunning of Tyranus crystal no longer breaks its damage and element display. | bugfix; T; 2010: ABSENT, high, i2, c1 | PRESENT | Crystal rows: `master_item.tab:1521`, `item_stats.tab:1128`, `crystal_color_damage.tab:34`, `rls/exceptional_loot.tab:11`; handling in `jedi.java:2090`. The pearl-range fix is `f5f3675f2` (2019-10-09), with `b032834b9`. The crystal values are not dated to 2010. | [dsrc#34](https://github.com/SWG-Source/dsrc/issues/34) (closed 2019-10-10) |
| GU-18.2-008 | 18.2 | Flank 1-3 no longer blocks weapon critical effects. | bugfix; T | PRESENT | `buff.tab:1225-1227` put `bm_flank_1..3_debuff` in buff group `bm_critical_effect`, which matches the Dec 2011 client. | [qa#418](https://github.com/SWG-Source/qa-testing/issues/418) (open) |
| GU-18.5-011 | 18.5 | On the bazaar, the STAP-1 speeder deed shows a proper name instead of a code string. | bugfix; T; 2010: ABSENT, high, i1, c1 | PARTIAL | `shared_vehicle_deed_stap_speeder.tpf` lines 8 and 10 point at `event_perk` / `event_perk_detail` (`1adde22d7`). The Dec 2011 client uses `pet_deed` `stap_speeder`, and its `event_perk.stf` has no such key, so the name may still not resolve. | [qa#400](https://github.com/SWG-Source/qa-testing/issues/400) (closed 2021-08-30, qa-approved) |

## Notes

- **Tutorial blocks.** If SWG-Source wants live behaviour, the client-tools commit for client-tools#13 should stop blocking `/ttell` and `/retell`.
- **OOC messages.** qa#414 is still open although no server work is needed; it can be closed once the client side is confirmed.
- **STAP-1 deed.** qa#400 was approved, but the string table and key differ from the Dec 2011 client. Pointing the template at `pet_deed` `stap_speeder` would match live.
- **BWDL19 / Jinkins.** The closure rests on a screenshot, not on a code change. Treat it as "probably always worked" rather than "fixed".
