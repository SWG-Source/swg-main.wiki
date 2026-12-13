← [Atmospheric Flight (Game Update 21, 2011): how it worked on live](Atmospheric-Flight)

# Atmospheric flight: ranking and confidence schemes

The research behind these pages grades evidence with several schemes, each suited to one kind of source. This page explains each scheme and how its labels were assigned. The topic pages quote these labels on every finding.

## How a finding is labelled

Most findings carry a pair such as **primary / high**:
- the first word is the **evidence strength** (where the claim comes from: see the next section);
- the second is the **confidence** (high / medium / low) that the claim, as worded, describes the final live behaviour. Confidence is lowered when the source names a symptom without a mechanism, leaves numbers out, or depends on the client in ways that could not be checked.

Catalogue IDs such as `GU-21.3-004` identify individual lines of SOE patch notes (patch 21.3, line 4). The catalogue has 71 atmospheric-flight records, all evidence class *primary*, all "extracted, unreviewed". Release dates are based on the dated title in SOE's news-archive month index and/or the SOE forum Announcements board.

## Evidence strength

| label | meaning |
|---|---|
| **primary** | an SOE patch-note line from a Wayback capture of an SOE page |
| **client-data** | a 2011 client file found through the client's table of contents (bundle not verified) |
| **secondary** | an SWG-Source tracker transcription of an SOE note |
| **inferred** | reasoning by the researchers, including anything taken from the 2010 server source alone |

Video footage would be a fifth class, "observed 2011 runtime": like client data it shows the client side, but running against a live server, and it is the only class that preserves 2011 system-message wording.

## Evidence tiers of the history synthesis

The research's history synthesis sorts sources into six tiers:

1. **Published behaviour, high confidence.** SOE *Current Update* and announcement-board captures, checked against retained patch sections for GU21 to 22.1, with source URLs and release-date provenance. These document intended behaviour and fixes, not every live interaction.
2. **Later transcription, medium confidence.** SWG-Source's 19 atmospheric-flight tracker records. Most agree with the preserved official text. Their "open" status describes restoration work, not whether the original game had the feature. GU22.2 bombing depends on this tier.
3. **Contemporaneous experience.** September 2011 player writing, city reporting and an original forum thread: what players could actually do, and when.
4. **Retrospective accounts.** Reddit and Discord memories: useful for symptoms and research leads; weaker for chronology, formulas and universal claims.
5. **Reimplementation evidence.** Later source audits and developer reports. They identify obstacles in particular replacement implementations and must not be relabelled as bugs in SOE's final client.
6. **Client evidence.** Atmospheric command data and executable strings in the shutdown client. Presence of data establishes an interface or a lead, not working server behaviour.

The same synthesis rates SOE engineering testimony relayed in the community as **medium**, and the GU22.2 bombing section as **medium**.

## Source types (primary-evidence sweep)

- **P**: an archived SOE page or official forum post.
- **C**: a verbatim fan repost of SOE notes made at the time.
- **S**: a later wiki (lead only).

## Grades A to D (static client analysis)

Used for claims about the shutdown client's code and data:

| grade | meaning |
|---|---|
| **A** | observed directly in code, bytes, RTTI or a recorded hash |
| **B** | strong static inference, or a match with the leaked source |
| **C** | plausible |
| **D** | lead only |

Client identity was graded the same way: shutdown client 0.0.203.189 = A (three recordings agree); the SWG-Source community client build = B (one recording); the May 2011 Test Center client = B (one recording).

## Enter Space claim confidences

Each static claim about the client's Enter Space path carries a free-text confidence and a limit:

| id | claim | confidence | limit |
|---|---|---|---|
| ES-C01 | `AtmoFlightEnterSpace` constructs `GenericValueTypeMessage<std::string>` with one application value. | high, direct bytes and RTTI | Exact wire serialization and server receiver not recovered. |
| ES-C02 | The value is the popup's selected point name; no explicit ship or target ID field at this construction site. | high, source-correlated layout and calls | No matching shutdown PDB; source layout and constructor corroborate field identity. |
| ES-C03 | `GameNetwork::send(message, true)` requests reliable delivery. | high, diagnostic and source-correlated control flow | No delivery or server acceptance demonstrated. |
| ES-C04 | The selection gate requires a ship, a non-space scene, the current piloted ship, in-world and world-cell state, and world Y strictly greater than 6000. | high static; helper identities source-correlated | Client selection eligibility only; full button visibility and server rules unverified. |
| ES-C05 | The popup uses `space_` + scene, remaps Rori to Naboo and Talus to Corellia, and filters point entries by a nonempty required-command field before adding localized labels. | high static mapping; source-correlated point layout | Exact player command predicate and effective table need follow-up. |
| ES-C06 | CRC `0xfe06e8eb` follows the client rejection path; the unique indexed name is `object/ship/player/shared_player_snow_speeder_s01.iff`. | high source and asset-index correlation | No further server restrictions inferred; a CRC/index match is not publisher authentication. |
| ES-C07 | `buttonEnterSpace` binds member +0x228; a candidate click callback compares +0x188 from an adjusted callback base consistent with +0xa0. | high binding; candidate callback linkage | Full virtual dispatch and visibility-update path still to trace. |

## Web-verification verdicts

A web-verification pass (13 October 2026) checked earlier claims against written sources with four verdicts: **corroborated**, **contradicted**, **narrowed**, **no source**, and recorded whether each claim derived from official text, recollection or an emulator.

## Community messages

Every finding drawn from the SWG Source Discord carries the class "community message: historical testimony, prototype observation or proposal, as qualified". These pages do not link individual messages; they cite them as "community report (SWG Source Discord)".

## Video evidence

See [Video evidence](Atmospheric-Flight-Video-Evidence), section 1.

- **Per observation** (assigned by the AI reviewer, gpt-6.3-astra): **HIGH** directly clear; **MED** likely or partly legible; **LOW** inference.
- **Per video-only finding:** **V-A** seen clearly (HIGH) in two or more independent videos; **V-B** one video at HIGH, or several at MED; **V-C** MED or LOW, single source. Agreement counts count uploaders, not videos.
- **Cross-reference verdicts:** **CONFIRMS**, **CONTRADICTS**, **REFINES**, **NO EVIDENCE-SEEN**, kept separate from the web-verification verdicts because they judge footage, not text.
- Video is stronger than player writing and memories for *what appeared on screen and in what order*, and weaker than SOE notes for *intended rules, effective dates and anything server-side*. Test Center footage (August 2011) needs live corroboration before it stands for the shipped build.

## Priority ranking of the community `atmo` branch audit

An October 2026 audit of the SWG-Source community `atmo` branch ranked its gaps. This ranks work on that branch, not 2011 behaviour, and predates the December 2026 dsrc work described on the hub.

| priority | finding | required work |
|---|---|---|
| 1 | Ordinary outsiders cannot see ground-scene ships | `ShipObject` visibility excludes ordinary non-contained observers, while gods and occupants bypass it. Restore observer visibility and test pilot, passenger, friendly and enemy ground observers separately. |
| 1 | Ground-scene reconciliation packs the ship | The authority callback follows a non-space cleanup path. Add explicit atmospheric state across launch, authority change, landing and recovery. |
| 1 | Launch/landing lifecycle incomplete | The prototype ignores failed unpack, lacks return-location setup, and lands through a generic pack-at-current-position. Handle failure atomically and place all occupants safely. |
| 2 | Ground scenes do not select space command tables | Make the needed ship commands available under validated atmospheric occupancy without granting space commands to pedestrians. |
| 2 | Terrain/building collision unfinished | Portal and building prevention remains diagnostic or commented-out code. |
| 2 | Inherited engine defects complicate testing | Terrain cleanup reads erased iterators; movement validation has reversed acceleration/deceleration subtraction. Both exist beyond atmospheric flight. |
| 3 | Air-ground combat and scoring need integration | Existing non-ship hit hooks are only part of the chain: damage, eligibility, missiles, warnings, collections, faction scoring and client targeting, respecting later patch corrections. |
