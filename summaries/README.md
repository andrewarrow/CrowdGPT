# CrowdGPT history notes

These notes follow the commit records in `log.txt` from oldest to newest by
reversing their file order. They describe historical source and diffs, separating
implemented behavior from documentation claims and illustrative numbers.

## Current progress

- Source: [`../log.txt`](../log.txt), **1,248 commits**; its verified SHA-256 is
  saved in [progress.json](progress.json).
- Reviewed: **#1–#501**, August 18–October 20, 2026 (recorded `+02:00` and `Z` dates).
- Latest pass: **100 new entries, #402–#501**, individually checked out in `../c1`
  relative to this `c3` workspace. No historical source files were edited.
- Stopped at: **`95a4db208389a24482bea71317f29c0eb38da9de`** (#501),
  `2026-10-20T12:30:11+02:00`.
- Next: **`f648882fbfe18063fd7afb661a21980ff24b5779`** (#502),
  `Update client.py`.
- Remaining: **747 commits**. No entries after #501 have been reviewed.

`../c1` is clean and detached at #501. Keep this notes checkout in place.
After checking the working-tree status, the next historical checkout from `c3`
is:

```sh
git -C ../c1 status --short --branch
git -C ../c1 checkout f648882fbfe18063fd7afb661a21980ff24b5779
```

## Chapters and ledgers

| Chapter | Narrative coverage | Newly counted entries | Ledger |
| --- | --- | --- | --- |
| [First client and public face](001-0101-first-client-and-public-face.md) | #1–#101; #101 points to its continued account | #1–#101 | [001-0101-commits.tsv](001-0101-commits.tsv) |
| [Crowd-v1 and changing data paths](0102-0201-crowdv1-and-changing-data-paths.md) | #101–#185; #186–#201 points to its continued account | #102–#201 | [0102-0201-commits.tsv](0102-0201-commits.tsv) |
| [Engram, rounds, and the desktop client](0202-0301-engram-rounds-and-desktop-client.md) | #186–#292; #293–#301 points to its continued account | #202–#301 | [0202-0301-commits.tsv](0202-0301-commits.tsv) |
| [v0.5, direct weights, and installed applications](0302-0401-v05-direct-weights-and-installers.md) | #293–#391; #392–#401 points to its continued account | #302–#401 | [0302-0401-commits.tsv](0302-0401-commits.tsv) |
| [v1, memory placement, ROCm, and a unified client](0402-0501-v1-memory-rocm-and-headless.md) | #392–#501; completes the preceding installer group | #402–#501 | [0402-0501-commits.tsv](0402-0501-commits.tsv) |

Narrative ranges can overlap when a story crosses a pass boundary. Ledger rows
do not: together these five ledgers cover exactly #1–#501 once each.

## First chapter at a glance

This is earlier-pass coverage, retained for navigation; the current stopping
point is #501 above.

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

This is earlier-pass coverage; the final installer group now has its canonical
account in chapter five. The old #401 handoff is retained as a dated record.

| Entries | Historical development | Anchor commit(s) |
| --- | --- | --- |
| #293–#329 | Canonical public-description group; GUI requirements partly repaired; responsive header | `89da6c8`, `aafe560`, `9afe0b4` |
| #330–#345 | Temporary CLI replacement/restoration; GUI deadlines, decoded previews, graph/event iterations | `b86500b`, `ad75068`, `b67bda8`, `da88f73` |
| #346–#357 | Direct reachability display, HTTPS endpoint changes, calibration time and MOTD | `4b9ef2e`, `5429f61`, `b4142a5` |
| #358–#370 except #365 | Hardware wheel selection, GUI setup, desktop integration, version feed | `1700910`, `6836694`, `8ef5af3`, `58dfaa2` |
| #365 and #371 | HF safetensors/cache and chunked submission; CLI adds disk-backed payload handling | `e63f9d9`, `e274fba` |
| #372–#376 | Self-update helpers, truncated GUI tail and immediate repair, CLI opt-out | `4455a14`, `0527904`, `d55f704` |
| #377–#391 | Installer commands replace stale shortcuts; external pending-data route; README onboarding | `d15b9ed`, `ed95b3d`, `707dbb9` |
| #392–#430 (installer entries) | Final-location environments, AMD experiments, quoting, and transition to DirectML; continued in chapter five | `4984a3d`, `8640bc5`, `6e27d69`, `115f64d` |

## Fifth chapter at a glance

| Entries | Historical development | Anchor commit(s) |
| --- | --- | --- |
| #392–#430 (installer entries) | Canonical combined installer account; first Windows ROCm experiment ends in DirectML | `4984a3d`, `23ebbfd`, `6e27d69`, `115f64d` |
| #408–#431 and #493 (site/docs entries) | Hash navigation, exact image reupload, asset references, five website languages | `b389fd1`, `b244cf9` |
| #429–#441 (GUI entries) | Removed transport/update features, incomplete replacement, exact restoration, missing HTML and repair | `38c5be2`, `a55f7da`, `d21a0c2`, `3c842b3` |
| #442–#452 | DirectML workarounds, saved backend, v1 labels, known-length direct submission | `d88724e`, `6946a74`, `c6177da`, `7b4ebc3` |
| #453–#468 (client/MOTD entries) | Layer placement, unused Engram path, memory fallback, bounded calibration, cache pruning, streamed weights, icon handling | `f34cfea`, `72feb56`, `fad46f1` |
| #456–#464 (installer/requirements entries) | PATH/bootstrap fixes, first merge, requirements reconciliation, CUDA wheel change | `65c2fac`, `52664ea` |
| #469–#492 (code entries) | ROCm branches and merges, streaming integration, planner repair, disabled Engram, VRAM selector, AMD helper | `10c034e`, `188ff2c`, `5759c72`, `bf530d7` |
| #474–#487 | Exact-content illustration reuploads/move; server-source disclosure removed without source addition | `8cb3038`, `9800036`, `7541159` |
| #494 | Unix origin synchronization/reset, installed-version stamp, final-venv copy preservation, icons | `74a0e0a` |
| #495–#501 | Unified headless mode, separate CLI deletion, environment-name repair, Windows install-command update | `7b5f23b`, `bdfd829`, `16ed989`, `95a4db2` |

## Continuation and verification

**The unified-client rollout remains open.** Headless signals claim partial-delta
upload, but the shared loop skips submission on stop. GUI does not honor all CLI
options between rounds. Windows' one-file installer download omits the sibling
AMD helper; its package/driver paths remain untested. Engram is now explicitly
disabled after its forward contribution disappeared in #453, but inline weight
acquisition still expects the old combined payload size. Follow memory placement,
model-build OOM retries, cache retention, and stale legacy/docs commands next.
The MIT/GPL presentation mismatch, DirectML requirements typo, and data-format
mismatch remain; no coordinator or publisher source enters this pass.

The latest pass verified the log digest/checkpoint, all new commit metadata and
actual parents, both parents of six merges, and exactly 100 ordered reflog
checkouts (#402–#501) with zero context checkouts. Git objects confirm empty
#423, client/tree restorations, identical reuploads, and the diagram's exact
content move. All five ledgers cover #1–#501 without gaps or duplicate rows.
Validation checks paths, SHA references, narrative groups, local note links and
heading anchors, JSON/TSV readability, and checkpoint arithmetic.

Compilation-only checks of 38 changed Python-file snapshots find syntax failures
at #438/#459/#461, repaired at #439/#460/#465; non-Python commits can inherit the
same failure. Static inspection also identifies #432's missing entry point,
#440's missing HTML, and #473's undefined planner, later supplied in #488.
All 41 extracted JavaScript blocks from changed valid GUI/site snapshots pass
`node --check`; `bash -n` passes for #403/#494. No PowerShell interpreter was
available. These are source checks, not application, installation, browser,
training, transport, performance, or deployment results. No historical runtime,
installer/updater, live service, or remote HF/GitHub/package artifact was run or
contacted. No packages were installed; binary visuals were not reviewed.

Use [progress.json](progress.json) as the authoritative resume position, not
`c1`'s HEAD alone. Traverse the exact reversed-file order, inspect each actual
parent, and preserve working-tree changes in both repositories. The old `c2`
location labels in the imported first checkpoint have been corrected here;
new notes and checkpoint updates belong only in this workspace's `summaries/`.
