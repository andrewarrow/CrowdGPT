# CrowdGPT history notes

These notes follow the commit records in `log.txt` from oldest to newest by
reversing their file order. They describe historical source and diffs, separating
implemented behavior from documentation claims and illustrative numbers.

## Current progress

- Source: [`../log.txt`](../log.txt), **1,248 commits**; its verified SHA-256 is
  saved in [progress.json](progress.json).
- Reviewed: **#1–#301**, August 18–September 26, 2026 (recorded `+02:00` dates).
- Latest pass: **100 new entries, #202–#301**, individually checked out in `../c1`
  relative to this `c3` workspace. No historical source files were edited.
- Stopped at: **`8a03218af295d4090add912dcdfd95d0b1508f0e`** (#301),
  `2026-09-26T19:26:37+02:00`.
- Next: **`bb11592a19d2494165349189ef1d94890e8969b0`** (#302),
  `Update labels and descriptions in index.html`.
- Remaining: **947 commits**. No entries after #301 have been reviewed.

`../c1` is clean and detached at #301. Keep this notes checkout in place.
After checking the working-tree status, the next historical checkout from `c3`
is:

```sh
git -C ../c1 status --short --branch
git -C ../c1 checkout bb11592a19d2494165349189ef1d94890e8969b0
```

## Chapters and ledgers

| Chapter | Narrative coverage | Newly counted entries | Ledger |
| --- | --- | --- | --- |
| [First client and public face](001-0101-first-client-and-public-face.md) | #1–#101; #101 points to its continued account | #1–#101 | [001-0101-commits.tsv](001-0101-commits.tsv) |
| [Crowd-v1 and changing data paths](0102-0201-crowdv1-and-changing-data-paths.md) | #101–#185; #186–#201 points to its continued account | #102–#201 | [0102-0201-commits.tsv](0102-0201-commits.tsv) |
| [Engram, rounds, and the desktop client](0202-0301-engram-rounds-and-desktop-client.md) | #186–#301; completes the preceding pass's data/site transition | #202–#301 | [0202-0301-commits.tsv](0202-0301-commits.tsv) |

Narrative ranges can overlap when a story crosses a pass boundary. Ledger rows
do not: together these three ledgers cover exactly #1–#301 once each.

## First chapter at a glance

This is earlier-pass coverage, retained for navigation; the current stopping
point is #301 above.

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
| #293–#301 | Architecture note identifies closed server; GPLv3 text replaces MIT; copy continues | `243491e`, `89da6c8`, `8a03218` |

## Continuation and verification

**The v0.4 rollout and public-description sequence remains open.** The GUI's
required `webview` import lacks a requirements entry, its backend-switch dialog
promises a restart that the handler does not launch, and its `localSteps` counts
micro-steps while the CLI counts optimizer steps. The architecture note says
the coordinator source is closed; no server or publisher appears. README/site
still advertise MIT after the GPLv3 file replacement. Follow these questions
in chapter three before choosing the next narrative boundary.

The latest pass verified the input digest, checkpoint positions, all commit
objects, actual parent chain, exact 100-checkout reflog sequence, unchanged CLI
rename, identical logo copies/reupload, restored trees/page blob, and all six
empty commits in #202–#301. Validation also checks
combined ledger coverage, SHA references, summary groups, local note links,
JSON/TSV readability, and checkpoint arithmetic. There were no context
re-checkouts; earlier source was reread using `git show`.

These are source-history notes. No historical application, browser, desktop
window, installer, coordinator, training job, or remote HF artifact was
run/contacted, and binary asset visuals were not reviewed. Parameter counts are
calculations from source shapes; training totals and performance remain claims.

Use [progress.json](progress.json) as the authoritative resume position, not
`c1`'s HEAD alone. Traverse the exact reversed-file order, inspect each actual
parent, and preserve working-tree changes in both repositories. The old `c2`
location labels in the imported first checkpoint have been corrected here;
new notes and checkpoint updates belong only in this workspace's `summaries/`.
