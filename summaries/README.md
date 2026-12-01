# CrowdGPT history notes

These notes follow the commit records in `log.txt` from oldest to newest by
reversing their file order. They describe historical source and diffs, separating
implemented behavior from documentation claims and illustrative numbers.

## Current progress

- Source: [`../log.txt`](../log.txt), **1,248 commits**; its verified SHA-256 is
  saved in [progress.json](progress.json).
- Reviewed: **#1–#401**, August 18–October 10, 2026 (recorded `+02:00` dates).
- Latest pass: **100 new entries, #302–#401**, individually checked out in `../c1`
  relative to this `c3` workspace. No historical source files were edited.
- Stopped at: **`079a1334a520ec19b9d31c45cecef7eb77fcc004`** (#401),
  `2026-10-10T23:10:28+02:00`.
- Next: **`e7bbe62cb8e5eb9c327f001f93f53fe8bd5d7df3`** (#402),
  `Update install.bat`.
- Remaining: **847 commits**. No entries after #401 have been reviewed.

`../c1` is clean and detached at #401. Keep this notes checkout in place.
After checking the working-tree status, the next historical checkout from `c3`
is:

```sh
git -C ../c1 status --short --branch
git -C ../c1 checkout e7bbe62cb8e5eb9c327f001f93f53fe8bd5d7df3
```

## Chapters and ledgers

| Chapter | Narrative coverage | Newly counted entries | Ledger |
| --- | --- | --- | --- |
| [First client and public face](001-0101-first-client-and-public-face.md) | #1–#101; #101 points to its continued account | #1–#101 | [001-0101-commits.tsv](001-0101-commits.tsv) |
| [Crowd-v1 and changing data paths](0102-0201-crowdv1-and-changing-data-paths.md) | #101–#185; #186–#201 points to its continued account | #102–#201 | [0102-0201-commits.tsv](0102-0201-commits.tsv) |
| [Engram, rounds, and the desktop client](0202-0301-engram-rounds-and-desktop-client.md) | #186–#292; #293–#301 points to its continued account | #202–#301 | [0202-0301-commits.tsv](0202-0301-commits.tsv) |
| [v0.5, direct weights, and installed applications](0302-0401-v05-direct-weights-and-installers.md) | #293–#401; completes the preceding public-description group | #302–#401 | [0302-0401-commits.tsv](0302-0401-commits.tsv) |

Narrative ranges can overlap when a story crosses a pass boundary. Ledger rows
do not: together these four ledgers cover exactly #1–#401 once each.

## First chapter at a glance

This is earlier-pass coverage, retained for navigation; the current stopping
point is #401 above.

| Entries | Historical development | Anchor commit(s) |
| --- | --- | --- |
| #1–#4 | Project name and first banner | `da9db6f`, `d52cb68` |
| #5 | Complete first Python training client | `ad90c31` |
| #6–#36 | Banner revisions and initial install/run instructions | `5cebbfa`, `95cfa23` |
| #37–#54 | Four dependency lists and shortcut installation guide | `b3267e1`–`ad36ac7`, `c588840` |
| #55–#60 | README expands into a project introduction | `8883958`, `1d75e05` |
| #61–#78 | Project dataset URL, data contribution guide, move to `docs/` | `c8ec8c6`, `962b142`, `86b1248` |
| #79–#85 | Domain/logo transition and editing corrections | `0ab1bc3`, `4b84e91`, `49c148f` |
| #86–#94 | Light/dark banners and revised positioning | `7394198`, `1c1aa71`, `85b7faf` |
| #95–#100 | Clearer README and progress-display experiment ending in a badge | `42f3241`, `93e6364`, `2cb907f` |
| #101 | Website upload; continued as #101–#118 in chapter two | `eabcf92` |

## Second chapter at a glance

This is earlier-pass coverage; the final group's canonical account continues
in chapter three.

| Entries | Historical development | Anchor commit(s) |
| --- | --- | --- |
| #101–#118 | Website copies unchanged into `docs/`, domain setup, badge zero, blank architecture file | `eabcf92`, `8bf268c`, `3912b06` |
| #119–#139 | Mock leaderboard gives way to six-view public guide and API request code | `d9ff433`, `1bc5998`, `93c1a68` |
| #140–#142 | MIT text added and filename corrected twice | `518beb0`, `20767ec` |
| #143–#160 | Static terminal/chart experiments, asset churn, trust copy | `de28a97`, `44563f4`, `10a86b0` |
| #161–#167 | ~502M client, optional auth, HF weight bootstrap/cache, sequential remote data | `9cdbcf3`, `866a043`, `97f3399` |
| #168–#170 | Website API moves to HTTP port 5006 and gains hosting credit | `6dfb0b3` |
| #171–#185 | v0.2: larger vocabulary, ~657M architecture, token-width corrections, FineWeb URL | `f72c1e1`, `47295d1`, `e58970b`, `d109ab1` |
| #186–#208 | Local chunks, HF status, incomplete page, then restored views and range streaming; continued in chapter three | `0bb3fe8`, `096b281`, `1c9637a`, `8ffd3cd` |

## Third chapter at a glance

This is earlier-pass coverage; the final group's canonical account continues
in chapter four.

| Entries | Historical development | Anchor commit(s) |
| --- | --- | --- |
| #186–#208 | Views/handlers restored; local-only data gives way to prefetched HF ranges | `1c9637a`, `157994e`, `8ffd3cd` |
| #209–#222 | More backends, checkpointing/chunking, 8-bit optimizer option, sparse experiment then dense BF16 uploads | `b065b8e`, `12ea4d8`, `bec13d7`, `5cccbd2` |
| #223–#225 | Mobile menu and HF-first leaderboard | `a81491a`, `1bd7b08` |
| #226–#237 | Engram table and gradient-path repairs; Windows/Unix installers | `508251e`, `6bb4f0a`, `bbf0173`, `41476ae` |
| #238–#252 | Timed rounds, heartbeats, global Engram loading, upload deadlines | `1051a47`, `8e9e457`, `a3fdfeb`, `3809771` |
| #253–#264 | Accumulation experiments and adaptive 128K default; repeated website treatments | `8f55066`, `cb1305c`, `3e7dfd1` |
| #265–#282 | Logo replacements/copies, partial data-guide update, public messaging | `0d5e0d8`, `e632205`, `af24744` |
| #283–#292 | v0.4: unchanged CLI rename plus 1,582-line desktop client and launch-doc edits | `b723fcc`, `9cfcf2d`, `a164ce2` |
| #293–#329 | Architecture note, GPLv3 text, ownership copy, and responsive site follow-ups; continued in chapter four | `243491e`, `89da6c8`, `9afe0b4` |

## Fourth chapter at a glance

| Entries | Historical development | Anchor commit(s) |
| --- | --- | --- |
| #293–#329 | Canonical public-description group; GUI requirements partly repaired; responsive header | `89da6c8`, `aafe560`, `9afe0b4` |
| #330–#345 | Temporary CLI replacement/restoration; GUI deadlines, decoded previews, graph/event iterations | `b86500b`, `ad75068`, `b67bda8`, `da88f73` |
| #346–#357 | Direct reachability display, HTTPS endpoint changes, calibration time and MOTD | `4b9ef2e`, `5429f61`, `b4142a5` |
| #358–#370 except #365 | Hardware wheel selection, GUI setup, desktop integration, version feed | `1700910`, `6836694`, `8ef5af3`, `58dfaa2` |
| #365 and #371 | HF safetensors/cache and chunked submission; CLI adds disk-backed payload handling | `e63f9d9`, `e274fba` |
| #372–#376 | Self-update helpers, truncated GUI tail and immediate repair, CLI opt-out | `4455a14`, `0527904`, `d55f704` |
| #377–#391 | Installer commands replace stale shortcuts; external pending-data route; README onboarding | `d15b9ed`, `ed95b3d`, `707dbb9` |
| #392–#401 | Windows Python/pip/quoting changes, final-location environments, compatibility pins; #401 empty | `4984a3d`, `8640bc5`, `b07a14e`, `89554f6` |

## Continuation and verification

**The installer sequence remains open.** Final-location environments replace
relocation, but the Unix no-rsync copy fallback can remove the new environment,
and its uv fallback lacks the Windows path's pip seeding. Windows quoting,
GUI setup, compatibility checks, and differing 0.5/0.7 version strings need
continuation. The GUI still does not restart after a backend switch; its
anonymous route ignores the visible server field; GUI/CLI `localSteps` differ.
The DirectML requirements misspelling, MIT/GPL presentation mismatch, and data
guide/reader format mismatch remain. No coordinator or publisher source appears.

The latest pass verified the input digest/checkpoint, all new commit metadata
and parents, exactly 100 ordered reflog checkouts, #329/#331's identical trees,
and empty commits #350/#401. All four ledgers cover #1–#401 without gaps or
duplicates. Validation checks metadata/paths, SHA references, narrative groups,
local note links/anchors, JSON/TSV readability, and checkpoint arithmetic.
There were zero context checkouts; earlier source was reread with `git show`.

Compilation-only checks of all 24 changed Python-file snapshots find just
#372's truncated GUI syntax error, repaired in #373. Bash syntax checks pass
at #358/#367/#400/#401. No historical application, browser, desktop window,
installer, updater, coordinator, training job, or remote HF/GitHub artifact
was run/contacted. No packages were installed; binary visuals were not reviewed.
Source checks do not establish target-version compatibility, successful
installation, deployment, measured memory/performance, or successful training.

Use [progress.json](progress.json) as the authoritative resume position, not
`c1`'s HEAD alone. Traverse the exact reversed-file order, inspect each actual
parent, and preserve working-tree changes in both repositories. The old `c2`
location labels in the imported first checkpoint have been corrected here;
new notes and checkpoint updates belong only in this workspace's `summaries/`.
