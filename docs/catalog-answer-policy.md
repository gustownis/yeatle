# Catalog answers, sources and credits

A song's answer names, playable recording, artist role, release status and era
are separate facts. A shared beat, similar name, matching runtime or era label
does not establish identical vocal performances. Confirm an audio relationship
before merging entries or sharing progress. Linked answers that keep recordings
separate are a maintainer decision (see Linked answers).

The existing 1.11.3 catalog merges are retained. Each merged entry now also retains its individual source records and tracker fingerprints. Public pool variants contain safe metadata and stable audio identifiers; source host data stays on the server. Selecting Released or Unreleased projects the appropriate source rather than playing a leaked file under a released label, and near-identical unreleased alternates (under 5 seconds of difference with identical guest credits, or matched pre-masters) stay out of Unreleased so released songs only appear separately there when a meaningfully different alternate version exists. Stems only selects the installed pack. When a merged song has an eligible Released track, All songs keeps the release unless a local 4-stem pack is installed, using matching OG/Demo/Master pre-masters in place of streaming previews whenever available.

`server/catalog-policy.cjs` handles eligibility. Explicit Production/producer-only
credits and confirmed recordings without Yeat vocals are excluded from future normal rounds, suggestions and the stem
download catalog. Yeat features remain eligible even when another artist is
the primary artist. Missing credits remain unknown and eligible for further
investigation. Unmatched stem folders are not automatically classified as
released. Optional `Status: Released` or `Status: Unreleased` in verified pack
metadata can supply that fact.

`data/catalog-metadata.json` holds narrowly scoped, evidence-described corrections.
It preserves audio files and tracker fingerprints. Administrator display-name
overrides are applied afterward. Now LS remains separate from the released Now
on AftërLyfe; its LYFESTYLE [V2] era and 2024 era year follow the supplied
identification and tracker metadata. Both existing LS source ids are retained.
Full-length decoded comparisons on 2026-10-20 established that the Now LS pack
and tracker Now prod synthetic are the same performance (166.452 s, zero lag,
0.99660 normalized correlation), separate from AftërLyfe's Now.

The Addicited pack likewise matches tracker addicted V2 (163.213 s, zero lag,
0.99545 correlation). Its display spelling is corrected to Addicted; the folder,
both ids and audio mappings remain unchanged. Verified `answerId` relationships
deduplicate future pools and suggestions, preferring installed stems while
respecting each source's own release status. `answerKeys` accepts either spelling.
`equivalentIds` carries completion, Karaoke scores, lyrics and timing to the
preferred playable source without deleting the original saved references.

Cant See has two distinct recordings: the 2:49 Synthetic & Perdu LS V2 song
and the 2:17 Curesful Alivë remix. Both keep their existing tracker ids and
have explicit version labels in suggestions and results. The unqualified
title remains a valid answer to either, but one version label does not answer
the other. The public Cant See pack has no era metadata: its decoded four-stem
sum matches LS V2 at zero lag (169.0905 s, 0.995234 correlation), while Alivë
does not match (0.01085). `stemBindings` binds that folder to its verified
tracker source before title matching. An old cache moves the pack to LS V2
and restores Alivë's original source. A saved practice snapshot using the
pack follows the same files, keeping attempts and clip start. Pinned Daily
snapshots are excluded from this source repair.

The solo Kankan Zaza V1 and solo Yung Kayo Fleek V1 lack Yeat vocals and are excluded; GOONIE's Zaza V2 with Yeat remains eligible. At the maintainer's request, the separate Fleek V2 tracker entry is also excluded, retaining only Yung Kayo's YEET featuring Yeat. Similarly, the unreleased Morë V1 recording is excluded as redundant with the released Morë (the same vocal performance with only a shorter outro), retaining the released album track for gameplay. Likewise, the released Vyne - Ball Wit Us (feat. Yeat) entry is excluded as an unauthorized open-verse SoundCloud hop, retaining Yeat's unreleased solo demo ball w us for gameplay. Likewise, the released $hmoney Exclusives - Personalities (feat. YEAT & Ant Guapo) entry is excluded at the maintainer's request, retaining Yeat's unreleased solo demo personalitys for gameplay (and keeping its Personalities alias as an exact answer). This explicit eligibility decision does not change tracker credits or declare two recordings interchangeable.

The maintainer's 2026-10-22 exclusion list covers 60 tracker rows, including early solo demos, reference tracks, the released Have You Ever without Yeat's verse, Eaters V2 without Yeat, fuëgo's instrumental, and producer-only AMG C63, ATM and Louder. `excludedRecordings` in `data/catalog-metadata.json` scopes the rules to the supplied titles, tabs and tracker versions; the two untitled rows additionally require their Firemane or Houston, Texas alias. Known audio source ids also cover older caches and installed packs with those sources as fallbacks. These are selection exclusions and do not rewrite credits: for example, the tracker describes background vocals on No Clout, which is still excluded at the maintainer's request. Unavailable rows are covered if they acquire playable links later.

The parser retains `trackerVersion` separately from answer titles. Excluding a demo never excludes a later Yeat feature just because their titles match. Merged entries and old caches reselect an eligible source for each pool while retaining every original source, audio id and tracker fingerprint. Full recordings keep their existing preference over streaming previews. Birthday V2, Pull Up V2, Dope Sickk V2, Not Da Same V2, Cop My Style V1 and the original Eaters release with Yeat remain eligible. Existing pinned Daily snapshots and practice audio selections retain their original recordings.

Admin uses the same `isGuessingEligible` result as gameplay. Its counts and filters distinguish manual Hidden state from catalog Excluded state, and combined tracker rows show each recording's version and eligibility. An excluded entry cannot be added to the manual hide list or activated through Play in game. Older local duplicate hides can be cleared explicitly without making their recordings eligible. Six redundant default hides for already-excluded Hercules, Rino Hercules, Lil Uzi Vert Hehe/Panic, Ski Mask Look At She and Future/ATL Jacob Millionaire entries have been removed; unrelated hides, including hidden entries that still have eligible recordings, remain unchanged.

Audio preparation caches use `audioId` when supplied, falling back to `id`
for older records. Pool projections with different playable sources cannot
share a preparation job merely because their progress id is the same. All
songs and a pool selecting the very same source can reuse that job.

The public The Coste V2 and V5 files align throughout (0.96201 correlation);
the released THE COSTËS pack aligns with V2 (0.96429), and the official Apple
preview aligns at 84.985 seconds (0.98150). Together with the tracker filenames
and version notes, this supports retaining 1.11.3's existing answer grouping.
The official preview checks only its available 29.976-second excerpt.

Popout's playable source is byte-identical to tracker Popout OPEN prod juju
(181.499 s). It is labeled open verse and links its relationship to KillBunk's
Pop Out (feat. Yeat) in information and results. The released feature retains
its own credits, status and audio; the unrelated SUBZEROSWIZ snippet receives
no such label.

## Linked answers

At the maintainer's request (2026-11-01), open-verse demos and the features they became answer for each other, and so do songs listed under both Yeat's and a collaborator's name or as an earlier and later version. These are listed in `answerGroups` in `data/catalog-metadata.json`. A guess naming any member of a group, including its exact dropdown name such as "Yung Bans - Yea Yea (feat. Yeat)" for the Yea! demo, is right for every member. Each member stays its own recording with its own credits, status, audio, eligibility and progress; the link adds answer names only, so excluded recordings such as Fleek V2 stay out of rounds. The Popout open verse and KillBunk's Pop Out are linked this way; the unrelated Popout snippets are not.

`sameRecordings` lists one recording that appears in more than one entry, such as two tracker rows that link the same pillows.su file or an earlier release reissued on a later compilation. These share an `answerId` (one entry in pools and suggestions) and `equivalentIds` (shared progress) as well as their names. The released Krank and its Lyfë OG file row are listed this way (the separate 2 Alivë Chains demo is hidden), and so are Countup (Luh Leakyz Vol. 1) and Summrs - Countup (feat. Yeat) (2 Alivë).

## Pre-masters and OG files for released tracks

Released tracks that stream Apple's 30-second preview play a full audio file instead when a verified pre-master exists on pillows.su or another direct audio host. Entries in `premasters` in `data/catalog-metadata.json` define verified standalone pre-masters, such as the Yung Kayo - fleek [V2] pre-master file replacing the 30-second preview for Yung Kayo - YEET (feat. Yeat). In addition, merged catalog entries whose unreleased variants include an OG File, Master, or `<2s` matching OG/Demo pre-master with matching guest credits automatically use that pre-master file in place of the streaming preview and keep the `All songs` entry `Released`. Unreleased variants that differ from the released song by less than 5 seconds with identical guest credits (or match a pre-master) stay out of `Unreleased`, while genuinely different versions (`>=5s` difference or changed featured artists, except explicit exclusions such as Morë V1) remain playable in `Unreleased`. The preview stays the recorded source, so exclusions and saved references are unaffected, while `preview: false` removes the 30s preview badge and gameplay plays the full audio file.

At the maintainer's request (2026-11-26), the separate unreleased OG entries for five SeptembersRich collaborator songs (`2 much`, `5 2 A 60`, `Hello`, `Tesla`, and `Xtra Krazy`) are excluded from future rounds while retaining their released SeptembersRich entries (`Met Tha Devil`, `5 2 Üh 60`, `Hello`, `Tesla`, and `Xtra Krazy`) playing their verified OG pre-master files (`preferOverRelease: true` so they play the pre-master even over a direct release file), linked via `sameRecordings` for shared answer names and saved progress. Similarly, `Anyma - Work (feat. Yeat)` (`anymawork`) is consolidated into `Anyma & Yeat - Work` (`anymaandyeatwork`) via `sameRecordings` while keeping its verified pre-master audio file (`5f909c4a2080182e4e0277c9dd85aef1`). `dailyOverrides` in `data/catalog-metadata.json` can additionally pin or upgrade a specific Daily date to a target song and pre-master audio file while preserving its existing challenge id, seed, and clip start.

Links apply when the server sends a song, including pinned Daily challenges, without changing a stored challenge. Feature titles also accept their aliases with the lead artist in front. `scripts/answer-groups-check.cjs` checks every group against a running server with the real tracker, and `tests/answer-groups.test.cjs` checks them against saved tracker records.

Guess matching is exact after accent, case and punctuation normalization.
Maintained aliases can be combined with this recording's actual featured
artist, using feat., ft. or with. A suggestion click still only fills the input.
No fuzzy title or arbitrary featured-artist matching is introduced.

Saved Daily entries retain their original song, audio and clip start. The new
eligibility rule affects future choices. Retired entries remain separately
available to restore existing practice rounds; they are excluded from future
selection and suggestion lists. Old mixed-source caches keep their ids and
audio but await a tracker refresh before claiming a release-specific source.
New practice snapshots retain their public source selection across reloads;
old snapshots resolve their original id before deduplication, including retired
producer-only records. Metadata can add correct answer keys without changing
the stored source or clip.

For instrumental-only hints, an alternate answer must be supported by a
verified relationship between the actual stems of two eligible songs. No
blanket same-beat acceptance is registered here. The reported AMG C63 case is
handled by its Production credit, without making it an alias of Expensive
Taste. Verification of any additional indistinguishable-stem relationship is
required before enabling ambiguity handling for it.
