← [Game Update 18 (2010) and its hotfixes](Game-Update-18)

# GU18: Housing, player cities and guilds

Hotfixes 18.4, 18.5 and 18.6 fixed several mail and permission problems that players had raised through SOE's Galactic Senate issue list: mayor mail that never arrived, structure access locks that would not take offline players, wrong city mails, and a stray `%TU` in guild sponsorship mail. This page covers the `housing_cities` and `guilds` lines.

The key finding: **the access-lock fix exists in SWG-Source, but only on the `3.1` branch.** Commit `4eac2bfb9` (2021-06-05) closed [dsrc#304](https://github.com/SWG-Source/dsrc/issues/304), but it is not an ancestor of `master`, so master still requires the target player to exist (be loaded) before adding or removing them.

Paths are under `sku.0/sys.server/compiled/game/` in [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc) at master `3ed6a44e8`.

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence on master | tracker |
|---|---|---|---|---|---|---|
| GU-18.4-003 | 18.4 | Mayor mail about a citizen leaving the city, or a structure being removed, reaches the mayor whether online or offline. | bugfix; T; 2010: ABSENT, low, i2, c1 | UNKNOWN | `city.java:585,1012,1062` use the same mail-by-name calls as 2010. The `base_class` `sendMail` null-message guard `c3a2f3a3d` (2017, "mayors not getting mails") is related. Offline delivery was not tested. | [qa#413](https://github.com/SWG-Source/qa-testing/issues/413) |
| GU-18.4-006 | 18.4 | Issue heading: structure access locks did not add people properly. | announcement (issue heading); not testable | N/A | Heading for GU-18.4-007. | [dsrc#304](https://github.com/SWG-Source/dsrc/issues/304) |
| GU-18.4-007 | 18.4 | Access lock permission lists accept any character for addition or removal, whether that character is online, offline or nearby. | bugfix; T; 2010: ABSENT, low, i2, c1 | ABSENT (master) | `locked_container.java:77` and `:85` still require `exists(player)`. The fix `4eac2bfb9` is on `origin/3.1` only and is not an ancestor of master. | [dsrc#304](https://github.com/SWG-Source/dsrc/issues/304) (closed 2021-06-05, "Implemented via 4eac2bfb") |
| GU-18.5-005 | 18.5 | The "Inactive Citizen - 60 Days Offline" mail goes only to inactive citizens, not to non-citizens, which also removes stray `%TT` text from it. | bugfix; T; 2010: ABSENT, high, i2, c1 | ABSENT | `permanent_structure.java:1772-1820` sends the 60-day mail with no citizenship check. | [qa#405](https://github.com/SWG-Source/qa-testing/issues/405) |
| GU-18.5-006 | 18.5 | The City Maintenance Paid mail includes the updated treasury balance. | mechanic; T; 2010: ABSENT, high, i2, c1 | ABSENT | `city_hall.java:20` and `:412` use `city_maint_body`; there is no `city_maint_body_with_balance` key. | [qa#404](https://github.com/SWG-Source/qa-testing/issues/404) |
| GU-18.6-007 | 18.6 | Fix `%TU` sometimes appearing in the Guild Sponsorship mail. | bugfix; T; 2010: ABSENT, low, i1, c1 | ABSENT | `guild.java:282-294` and `:485` have the 2010 logic (a single `%TU` substitution); the root cause of the stray token was not found. | [qa#398](https://github.com/SWG-Source/qa-testing/issues/398) |

## Later changes

- GU-18.5-005 is modified by GU-19.23-006 (low confidence, model-assisted link): the inactive citizen removal timer later became 180 days after last login.

## Notes for implementers

- **Access locks (GU-18.4-007):** cherry-picking or re-applying `4eac2bfb9` from `3.1` onto master is the obvious route. dsrc#304 is closed, so nothing on the tracker shows that master still lacks the fix.
- **Mayor mail (GU-18.4-003):** there were reports that the community briefly disabled some of these mails; the current master behaviour for an offline mayor should be tested in game before changing anything.
- Related non-GU18 issue: [qa#220](https://github.com/SWG-Source/qa-testing/issues/220) (GU 17.9 guild sponsorship message).
