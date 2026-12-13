← [Game Update 18 (2010) and its hotfixes](Game-Update-18)

# GU18: Free holiday week, Fedora and Whip (Hotfixes 18.5 and 18.6)

Hotfix 18.5 (2010-11-23) opened a free holiday return weekend. Returning players received a decorative Fedora and Whip for house decoration, with the promise that paying accounts could later wear them. Hotfix 18.6 (undated, between 2010-11-23 and 2010-12-14) delivered that: a radial-menu option converts each item into wearable clothing, for paying accounts that log in after November 30th, until December 31st 2010; converted items are tradable and can be recoloured up to two times.

This page covers the `veteran_rewards` lines and the free-week welcome messages (catalogued under `events`).

**Key finding:** most of SWG-Source's Fedora and Whip work is **only on the `3.1` branch**, not on `master`. Master has the decorative and wearable templates (from the v1.1 delta, `4ee6a7598`). The conversion radial (`295424b47`), appearance rows (`cba17b1d5`), recolour script (`5de11136e`, two uses), a `base_player` fix (`7aabb3b24`) and the no-trade-removable rows are all on `origin/3.1` only. [dsrc#314](https://github.com/SWG-Source/dsrc/issues/314) was closed on 2021-08-14 on the strength of the 3.1 work.

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence | tracker |
|---|---|---|---|---|---|---|
| GU-18.5-001 | 18.5 | Welcome-back greeting for returning players during the free weekend. | announcement; not testable | N/A | Greeting text. | - |
| GU-18.5-002 | 18.5 | Welcome message for returning players listing new content: the WoD Prologue, GCW and fishing leaderboards, rare loot, invasions, heroic loot and anniversary items. | announcement; not testable | N/A | Welcome text. | - |
| GU-18.5-003 | 18.5 | Returning players get a decorative Fedora and Whip for house decoration; those who convert to paying accounts and join after November 30th can wear them. | reward item; not testable; 2010: ABSENT, high, i2, c2 | PARTIAL | `decorative_fedora_hat.tpf`, `decorative_whip_belt.tpf`, `hat_fedora_s01.tpf`, `belt_whip_s01.tpf` and their shared templates (v1.1 delta `4ee6a7598`). No free-week grant found. | [dsrc#314](https://github.com/SWG-Source/dsrc/issues/314) (closed) |
| GU-18.5-004 | 18.5 | Closing welcome-back message wishing returning players a good adventure. | announcement; not testable | N/A | Closing text. | - |
| GU-18.6-001 | 18.6 | Welcome-back greeting. | announcement; not testable | N/A | Greeting text. | - |
| GU-18.6-002 | 18.6 | Thank-you message to returning players. | announcement; not testable | N/A | Thank-you text. | - |
| GU-18.6-003 | 18.6 | The free-week Fedora and Whip gain an option to convert them into wearable clothing. | reward item; T; 2010: ABSENT, high, i2, c2 | PARTIAL | Decorative and wearable templates are on master; the conversion radial (`295424b47`) and appearance rows (`cba17b1d5`) are only on `origin/3.1`. | [dsrc#314](https://github.com/SWG-Source/dsrc/issues/314) (closed) |
| GU-18.6-004 | 18.6 | Conversion is only for paying accounts logging in after November 30th; converted items become tradable and can be recoloured up to two times. | mechanic; T; 2010: ABSENT, high, i2, c2 | ABSENT (master) | Recolour script `5de11136e` (two uses), `base_player` fix `7aabb3b24` and the no-trade-removable rows are on `origin/3.1` only. No paying-account or November 30th gate exists on any branch. | [dsrc#314](https://github.com/SWG-Source/dsrc/issues/314) (closed) |
| GU-18.6-005 | 18.6 | The conversion option ends after December 31st 2010. | mechanic; T; 2010: ABSENT, high, i1, c1 | ABSENT | No 2010-12-31 cutoff found, including on `3.1`. | [dsrc#314](https://github.com/SWG-Source/dsrc/issues/314) (closed) |
| GU-18.6-006 | 18.6 | All conversion options are reached from the item's radial menu. | UI; T; 2010: ABSENT, high, i1, c2 | ABSENT (master) | The "Convert to Wearable" radial exists only on `origin/3.1` (`295424b47`, with hard-coded English text). | [dsrc#314](https://github.com/SWG-Source/dsrc/issues/314) (closed) |

## Later changes

The catalogue links (model-assisted, unreviewed):

- GU-18.5-003 is extended by GU-18.6-003 (high confidence): the conversion to wearable clothing.
- GU-18.5-003 is modified by GU-19.2-018 (medium): the Decorative Whip Belt and Fedora become No Trade Removable.

## Cautions about the 3.1 branch work

A review of the `3.1` commits found differences from live that should be fixed before anyone merges them to master:

- The confirmation text is invented English, not a client string.
- There is no paying-account or November 30th gate, and no December 31st cutoff (which is moot today, but the gate matters if the event is re-run).
- Some appearance rows differ from the Dec 2011 client's rows.
