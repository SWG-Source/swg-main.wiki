← [Game Update 20 (2011) and its hotfixes](Game-Update-20)

# GU20: Ground GCW (invasion generals and base-busting rewards)

Game Update 20 made both factions' invasion generals always use 64 m ranged rifles, and changed the GCW points for destroying a factional base: if more than eight players are eligible, each extra player shrinks everyone's share. SOE's example: a 2000-point base pays 2000 each to one to eight eligible players, and 1600 each when ten are eligible. Hotfix 20.1 fixed an incorrect calculation in that reward.

Paths are under `sku.0/sys.server/compiled/game/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`.

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | qa-testing |
|---|---|---|---|---|---|---|
| GU-20.0-023 | 20.0 | Invasion generals of both factions always use 64 m ranged rifles. | mechanic; T; 2010: ABSENT, high, i2, c0 | ABSENT | `datatables/mob/creatures.tab:6592-6595`: `gcw_city_*general` primary and secondary weapons are `imperial_carbine` / `rebel_carbine`. | [#741](https://github.com/SWG-Source/qa-testing/issues/741) |
| GU-20.0-024 | 20.0 | GCW points for destroying a factional base shrink per extra player when more than eight players are eligible. | balance; T; 2010: ABSENT, high, i2, c0 | ABSENT | `script/library/gcw.java:1665-1744` (`grantBaseDestructionPoints`) pays the full value to every eligible player; no scaling above eight. | [#728](https://github.com/SWG-Source/qa-testing/issues/728) |
| GU-20.0-025 | 20.0 | Example: a 2000-point base pays 2000 each to 1-8 eligible players; with 10 players each gets 1600. | balance; T; 2010: ABSENT, high, i2, c0 | ABSENT | As GU-20.0-024. | [#728](https://github.com/SWG-Source/qa-testing/issues/728) |
| GU-20.1-008 | 20.1 | Fix an incorrect calculation of GCW points for destroying a GCW base. | bugfix; T; 2010: ABSENT, medium, i2, c0 | ABSENT | As GU-20.0-024. | [#728](https://github.com/SWG-Source/qa-testing/issues/728) |

## Working out the live formula

SOE gave only one data point. A share of `value × 8 / players` fits it: 2000 × 8 / 10 = 1600. That is an inference from the example, not a stated formula, and the 20.1 refix may have changed it. Catalogue link (model-assisted, medium confidence): GU-20.0-024 and -025 are refixed by GU-20.1-008.
