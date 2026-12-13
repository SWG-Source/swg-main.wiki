← [Game Update 18 (2010) and its hotfixes](Game-Update-18)

# GU18: Witches of Dathomir Prologue (18.2) and its fixes (18.3)

Game Update 18.2 (2010-11-04) opened the first part of the Witches of Dathomir (WoD) story. An agent of Warlord Omogg at the Dathomir Trade Outpost recruits players, warns them about the feud between the Nightsister and Singing Mountain clans, and starts them earning trust with one side. Hotfix 18.3 (2010-11-11) clarified quest text and fixed a decoration. A Test Center build of the prologue was announced on 2010-10-29.

The 18.2 Beast Master fix (Flank) is not WoD content; it is on [Chat, Crafting, Loot and Other](Game-Update-18-Chat-Crafting-Loot-and-Other). This page covers the ten catalogued lines in the `wod` subsystem.

The catalogue does not specify WoD behaviour line by line: these lines are reference-only, and the full WoD content was researched separately. For SWG-Source, community WoD work sits mostly on the `feature/wod-integration` branch of [SWG-Source/dsrc](https://github.com/SWG-Source/dsrc), and the master status below was **not checked row by row**: PARTIAL here means "some WoD prologue content exists in SWG-Source, but this specific line was not confirmed on master".

## Requirements

| id | update | live behaviour (paraphrase) | grade | SWG-Source master | evidence | qa-testing |
|---|---|---|---|---|---|---|
| GU-18.2-001 | 18.2 | Overview: Dathomir's rancor-riding, Force-sensitive witches are split into the dark-side Nightsisters and the light-side Singing Mountain Clan. | highlight / announcement; not testable | N/A | Highlight text. | - |
| GU-18.2-002 | 18.2 | The two clans feud with each other and with disrespectful visitors; visitors side with one and trade, while outcasts try to turn them against both. | highlight / announcement; not testable | N/A | Highlight text. | - |
| GU-18.2-003 | 18.2 | Dathomir can only be reached on special charter transports flown by skilled pilots, and it is very dangerous. | highlight / announcement; not testable | N/A | Highlight text. | - |
| GU-18.2-004 | 18.2 | On arrival, Omogg's representative greets players and warns them about the clans' conflict, after which they can earn Nightsister or Singing Mountain trust. | highlight / content; T | PARTIAL (not verified per row) | Community WoD work; master inclusion not confirmed for this line. | [qa#182](https://github.com/SWG-Source/qa-testing/issues/182) |
| GU-18.2-005 | 18.2 | Marketing question: which side will earn your loyalty? | highlight / announcement; not testable | N/A | Marketing line. | - |
| GU-18.2-006 | 18.2 | The Dathomir Trade Outpost now has an agent of Warlord Omogg, who recruits people ready to explore Dathomir's wilds. | content; T | PARTIAL (not verified per row) | As GU-18.2-004. Live placed the agent at the Trade Outpost (around 552, 6, 3074). | [qa#182](https://github.com/SWG-Source/qa-testing/issues/182) |
| GU-18.2-007 | 18.2 | The prologue lets players play the first part of the story and start earning Nightsister or Singing Mountain trust. | content; T | PARTIAL (not verified per row) | `quest_crc` `wod_*` rows were added by community commit `6366bded0`; whether they are on master was not checked. | [qa#182](https://github.com/SWG-Source/qa-testing/issues/182) |
| GU-18.3-001 | 18.3 | Rubina's answer about faction standing is clearer once enough WoD theme park recognition has been earned. | UI text; T | PARTIAL (not verified per row) | Conversation text; not checked on master. | [qa#183](https://github.com/SWG-Source/qa-testing/issues/183) |
| GU-18.3-002 | 18.3 | Journal entries for "Kill Mutant Rancors" and "Kill Spider Clan Members" now say the waypoints mark a general area, not an exact spawn. | UI text; T | PARTIAL (not verified per row) | Live text is in the Dec 2011 client quest task tables (`wod_prologue_kill_rancor`, `wod_prologue_kill_spider_clan`); not checked on master. | [qa#184](https://github.com/SWG-Source/qa-testing/issues/184) |
| GU-18.3-003 | 18.3 | The Nightsister Medium Potted Tree Style I gets its correct appearance. | bugfix; T | UNKNOWN (not verified) | Not checked. | [qa#185](https://github.com/SWG-Source/qa-testing/issues/185) |

## Notes

- All four qa-testing issues (#182 to #185) are open.
- The gameplay of the prologue (quests, NPC placement, trust values) is not described by these patch notes beyond the lines above. Anyone implementing it needs the Dec 2011 client quest and conversation data as the reference.
