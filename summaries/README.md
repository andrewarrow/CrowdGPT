# CrowdGPT history notes

Read [the first chapter](001-0101-first-client-and-public-face.md) for the
story of the first client, installation guidance, data contribution workflow,
and standalone website. Small related commits are grouped; the two large
source uploads receive their own summaries.

## Progress

- Source: `../log.txt`, containing **1,248 commits** in newest-first order.
- Reviewed: **#1–#101**, August 18–21, 2026, in reverse file order.
- This pass: the existing initial snapshot plus **100 individual checkouts**
  in `../c1`, relative to the `c2` repository root.
- Stopped at: **`eabcf922db88836f46502274da57d30e0ae160ee`** (#101).
- Next: **`6a58dcebf8e7a76fa04f70967e47730eea6c28b5`** (#102).
- Remaining: **1,147 commits**. No later snapshots have been reviewed.

`../c1` was left clean, detached at #101. The next checkout, **run from the
`c2` repository root**, is:

```sh
git -C ../c1 status --short --branch
git -C ../c1 checkout 6a58dcebf8e7a76fa04f70967e47730eea6c28b5
```

Check for local changes before continuing; do not force checkout or discard
changes if another session has modified that working copy.

## First chapter at a glance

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
| #101 | First standalone HTML website and SVG logos | `eabcf92` |

The main observation is how little the training code changes while the public
project takes shape: after the 423-line upload at #5, its only edit in this
chapter is a dataset URL. The notes distinguish contemporary descriptions and
static demo values from capabilities or activity established by the source.

## Evidence and continuation

[001-0101-commits.tsv](001-0101-commits.tsv) records every reviewed entry's
full SHA, author date, original subject, changed paths, tree identity, and
summary group. [progress.json](progress.json) records the stopping point and
the SHA-256 of the input log for a future pass.

Number entries by reversing the `commit <40-character SHA>` records in
`log.txt`. Keep that exact order; do not substitute date sorting or
`git log --first-parent`. This first batch is a linear parent chain. If merges
appear later, distinguish the traversal's neighboring snapshots from each
commit's actual parents so branch changes are not misdescribed as reversions.

For each subsequent small batch, check out each SHA in `../c1`, inspect the
changed files and actual source, then write a coherent account of the important
changes. Read large additions in full. Combine formatting fixes, image uploads,
copy/delete moves, and follow-up corrections when they form one story. Preserve
the original messages and full SHAs in a ledger, even for empty commits.

Historical files can be read without disturbing the current stopping point:

```sh
git -C ../c1 show ad90c311db8f7b0943d49f0da3477e3f88bad544:client.py
git -C ../c1 show eabcf922db88836f46502274da57d30e0ae160ee:res/index.html
```

Verification for this pass confirmed the exact 100-checkout sequence using
`c1`'s reflog, the parent chain, both empty commits, identical blobs for the
documentation moves, all narrative SHA references, and the clean final working
copy. Application runtime behavior was not tested; these notes describe the
historical source and diffs.
