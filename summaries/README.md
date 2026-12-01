# CrowdGPT history notes

These notes follow the commit records in `log.txt` from oldest to newest by
reversing their file order. They describe historical source and diffs, separating
implemented behavior from documentation claims and illustrative numbers.

## Current progress

- Source: [`../log.txt`](../log.txt), **1,248 commits**; its verified SHA-256 is
  saved in [progress.json](progress.json).
- Reviewed: **#1–#201**, August 18–24, 2026 (recorded `+02:00` dates).
- Latest pass: **100 new entries, #102–#201**, individually checked out in `../c1`
  relative to this `c3` workspace. No historical source files were edited.
- Stopped at: **`12dd3087b8f7c16b8a18a1dc06a60010fe0757cb`** (#201),
  `2026-08-24T23:01:23+02:00`.
- Next: **`d066b87b9064aa2ee4713e81af00be564dfcd9b8`** (#202), `Update client.py`.
- Remaining: **1,047 commits**. No entries after #201 have been reviewed.

`../c1` is clean and detached at #201. Keep this notes checkout in place.
After checking the working-tree status, the next historical checkout from `c3`
is:

```sh
git -C ../c1 status --short --branch
git -C ../c1 checkout d066b87b9064aa2ee4713e81af00be564dfcd9b8
```

## Chapters and ledgers

| Chapter | Narrative coverage | Newly counted entries | Ledger |
| --- | --- | --- | --- |
| [First client and public face](001-0101-first-client-and-public-face.md) | #1–#101; #101 points to its continued account | #1–#101 | [001-0101-commits.tsv](001-0101-commits.tsv) |
| [Crowd-v1 and changing data paths](0102-0201-crowdv1-and-changing-data-paths.md) | #101–#201; combined website rollout starts in the preceding pass | #102–#201 | [0102-0201-commits.tsv](0102-0201-commits.tsv) |

Narrative ranges can overlap when a story crosses a pass boundary. Ledger rows
do not: together these two ledgers cover exactly #1–#201 once each.

## First chapter at a glance

This is earlier-pass coverage, retained for navigation; the current stopping
point is #201 above.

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

| Entries | Historical development | Anchor commit(s) |
| --- | --- | --- |
| #101–#118 | Website copies unchanged into `docs/`, domain setup, badge zero, blank architecture file | `eabcf92`, `8bf268c`, `3912b06` |
| #119–#139 | Mock leaderboard gives way to six-view public guide and API request code | `d9ff433`, `1bc5998`, `93c1a68` |
| #140–#142 | MIT text added and filename corrected twice | `518beb0`, `20767ec` |
| #143–#160 | Static terminal/chart experiments, asset churn, trust copy | `de28a97`, `44563f4`, `10a86b0` |
| #161–#167 | ~502M client, optional auth, HF weight bootstrap/cache, sequential remote data | `9cdbcf3`, `866a043`, `97f3399` |
| #168–#170 | Website API moves to HTTP port 5006 and gains hosting credit | `6dfb0b3` |
| #171–#185 | v0.2: larger vocabulary, ~657M architecture, token-width corrections, FineWeb URL | `f72c1e1`, `47295d1`, `e58970b`, `d109ab1` |
| #186–#201 | Local chunk requirement, HF status reference, partial website rewrite and launch fixes | `d1d8173`, `0bb3fe8`, `096b281`, `12dd308` |

## Continuation and verification

**The final #186–#201 group is open.** The website has lost five views and later
its interaction handlers while retaining their navigation markup. The client
now requires local `chunks/chunk_*.bin`, with no downloader or data in the tree.
Read that group's continuation questions before grouping the next entries.
Do not assume either migration is complete just because this pass stops here.

The latest pass verified the input digest, checkpoint positions, all commit
objects, actual parent chain, exact 100-checkout reflog sequence, identical
website copies and renames, and all four empty commits. Validation also checks
combined ledger coverage, SHA references, summary groups, local note links,
JSON/TSV readability, and checkpoint arithmetic. There were no context
re-checkouts; earlier source was reread using `git show`.

These are source-history notes. No historical application, browser, coordinator,
training job, or remote HF artifact was run/contacted, and binary asset visuals
were not reviewed. The new parameter counts are calculations from source shapes.

Use [progress.json](progress.json) as the authoritative resume position, not
`c1`'s HEAD alone. Traverse the exact reversed-file order, inspect each actual
parent, and preserve working-tree changes in both repositories. The old `c2`
location labels in the imported first checkpoint have been corrected here;
new notes and checkpoint updates belong only in this workspace's `summaries/`.
