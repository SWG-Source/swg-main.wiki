← [Game Update 20 (2011) and its hotfixes](Game-Update-20)

# GU20: Space combat, ships, loot and tier 7 duty missions

Besides the battles themselves, Game Update 20 changed space PvP and NPC content. Fighters, POB ships and gunships took 50, 25 and 12.5 points of each 100 points of PvP damage. Players no longer showed as red dots during the load-in grace period; everyone turned red at once when it ended. Kessel lost its Imperial Lancer and Nebulon Frigate spawns. Several ships got collision fixes, the KSE Firespray showed two engines properly, high-tier NPC Y-Wings used their turrets, and the YE-4 gunship got faster. Space stations offered new tier 7 factional duty missions, whose boss rounds spawned an Ace pilot, and NPC ships dropped four new experimental components.

This page covers the `space` lines that are not part of the battle system; see [Space GCW Battles](Game-Update-20-Space-GCW-Battles) for that. Paths are under `sku.0/sys.server/compiled/game/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`.

## Live PvP damage taken (20.0)

| ship class | damage taken per 100 PvP damage (live) | SWG-Source master (`library/space_combat.java:3401-3408`) |
|---|---|---|
| fighter | 50 | 50 (`PVP_MULTIPLIER` 0.5) |
| POB ship | 25 | no POB-specific rule (only the general PvP multiplier) |
| gunship | 12.5 | 25 (x0.25), for non-missile hits only |

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-20.0-007 | 20.0 | New NPC duty missions at many space stations may include an Ace pilot hunting the player. | content; T; 2010: ABSENT, medium, i3, c1 | ABSENT | 330 `spacequest/destroy_duty/*` files, none `*_tier7`; aces spawn only in GCW2 battles (`battle_spawner.java:337` `spawnAcePilot`). | [#731](https://github.com/SWG-Source/qa-testing/issues/731) |
| GU-20.0-026 | 20.0 | During the load-in grace period players do not show as red dots; everyone turns red together when it ends. | mechanic; T; 2010: ABSENT, low, i2, c0 | UNKNOWN | Engine C++ (`ShipObject.cpp` in SWG-Source/src) was not checked. | [#736](https://github.com/SWG-Source/qa-testing/issues/736) |
| GU-20.0-027 | 20.0 | POB ships take less damage in PvP. | balance; T; 2010: ABSENT, high, i3, c0 | ABSENT | `library/space_combat.java:3401-3408`: PvP x0.5 and gunship x0.25 (non-missile); no POB branch. | [#737](https://github.com/SWG-Source/qa-testing/issues/737) |
| GU-20.0-028 | 20.0 | Fighters take 50 per 100 points of PvP damage. | balance; T; 2010: PRESENT, high, i3, c0 | PRESENT | `space_combat.java:3368`, `:3403`. Already in the 2010 code. | [#738](https://github.com/SWG-Source/qa-testing/issues/738) |
| GU-20.0-029 | 20.0 | A POB ship takes 25 per 100 points of damage. | balance; T; 2010: ABSENT, high, i3, c0 | ABSENT | No POB rule in `space_combat.java:3401-3408`. | [#738](https://github.com/SWG-Source/qa-testing/issues/738) |
| GU-20.0-030 | 20.0 | A gunship takes 12.5 per 100 points of damage. | balance; T; 2010: PARTIAL, medium, i3, c0 | PARTIAL | `space_combat.java:3369`, `:3405-3408`: x0.25, and for non-missile hits only (the 2010 rule). | [#738](https://github.com/SWG-Source/qa-testing/issues/738) |
| GU-20.0-031 | 20.0 | Kessel space no longer has the Imperial Lancer or Nebulon Frigate. | mechanic; T; 2010: PRESENT, low, i1, c0 | PRESENT (low confidence) | `space_zones/buildout/space_light1.tab` has no Lancer or Nebulon rows, but the spawner composition was not traced. | [#739](https://github.com/SWG-Source/qa-testing/issues/739) |
| GU-20.0-032 | 20.0 | The JSF collision sphere is enlarged to match the Grievous Starship. | mechanic; T; 2010: UNKNOWN, low, i1, c0 | UNKNOWN | Collision extents live in client appearance assets, not in dsrc. | [#740](https://github.com/SWG-Source/qa-testing/issues/740) |
| GU-20.0-033 | 20.0 | Rihkxyrk Style 1-4 ships use cube collision instead of a sphere. | mechanic; T; 2010: UNKNOWN, low, i1, c0 | UNKNOWN | As GU-20.0-032. | [#730](https://github.com/SWG-Source/qa-testing/issues/730) |
| GU-20.0-034 | 20.0 | Ixiuyen ships use cube collision instead of a sphere. | mechanic; T; 2010: UNKNOWN, low, i1, c0 | UNKNOWN | As GU-20.0-032. | [#730](https://github.com/SWG-Source/qa-testing/issues/730) |
| GU-20.0-035 | 20.0 | Tier 7 factional duty missions are available from space stations. | content; T; 2010: ABSENT, high, i3, c3, R | ABSENT | None of the 330 `destroy_duty` files is tier 7. The Dec 2011 client has the tables needed to rebuild them. | [#731](https://github.com/SWG-Source/qa-testing/issues/731) |
| GU-20.0-036 | 20.0 | Tier 7 duty missions spawn an Ace pilot during boss rounds. | mechanic; T; 2010: ABSENT, high, i3, c1 | ABSENT | No tier 7 duty missions. | [#731](https://github.com/SWG-Source/qa-testing/issues/731) |
| GU-20.0-037 | 20.0 | The T86 Shooting Star and TC-62 engines show properly on the KSE Firespray. | bugfix; T; 2010: ABSENT, high, i1, c2, R | PARTIAL | `space/ship_chassis_player_firespray.tab:288` maps `eng_t86_shooting_star` to `kse_firespray_engine_s03`; no TC-62 row identified. | [#732](https://github.com/SWG-Source/qa-testing/issues/732) |
| GU-20.0-038 | 20.0 | High-tier NPC Y-Wings use their turrets properly. | bugfix; T; 2010: ABSENT, high, i2, c2, R | UNKNOWN | `ship_chassis_ywing_tier8.tab:14-17` hardpoint changed from the 2010 `turretyaw1` to `turret_base`; not compared with the client row. | [#733](https://github.com/SWG-Source/qa-testing/issues/733) |
| GU-20.0-039 | 20.0 | The YE-4 gunship is slightly faster. | balance; T; 2010: UNKNOWN, low, i1, c0 | UNKNOWN | Speed source not located. | [#734](https://github.com/SWG-Source/qa-testing/issues/734) |
| GU-20.0-040 | 20.0 | Space ships drop new loot: a shield, a gun, an engine and a reactor. | mechanic; T; 2010: ABSENT, high, i3, c2, R | PARTIAL | Rows in `space/ship_components.tab` and templates `object/tangible/ship/components/*/{wpn_borstel,shd_cygnus,eng_kuat,rct_kse}_experimental.tpf`; no drop entry found in `space_loot/*`. | [#735](https://github.com/SWG-Source/qa-testing/issues/735) |

## Notes

- **Later change:** GU-20.0-040 is modified by GU-21.3-017 (medium confidence, model-assisted link): the GCW2 component drop chance from tier 3+ ships was raised in GU21.
- **Gunship rule (GU-20.0-030).** Whether live's 12.5 applied to all damage or, like the 2010 code, to non-missile hits only is not settled.
- **Kessel (GU-20.0-031)** rests on absence of rows, not on a traced spawner.
- **Tier 7 duty missions** are the largest missing piece of GU20 space content. The neutral-ace fix in Hotfix 20.1 (GU-20.1-014) only matters once they exist.
- Engine-side (026) and client-asset items (032 to 034, 039) could not be checked from dsrc.
