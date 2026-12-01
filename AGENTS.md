# Continuing the CrowdGPT history review

When the user says **“continue where you left off”**, carry out the next history
review pass described here. Read the saved checkpoint and continue the work;
do not stop at a plan or ask which commit to start with. Default to reviewing
about **100 additional commits** per pass, unless the user gives another scope.

The goal is to relive how this repository was created and leave accurate,
readable notes that can later explain its history. Inspect the actual historical
source, not just commit subjects or the modern application.

## Locations and source of truth

- **Notes workspace:** the repository containing this `AGENTS.md`, currently
  `c3`. Keep its checkout in place; write the notes to its `./summaries/`.
- **Historical checkout:** sibling `../c1`. Run the historical `git checkout
  <sha>` commands there, and leave its source files unchanged.
- **Commit sequence:** `./log.txt` in the notes workspace. Its records are
  newest first; reverse the commit records to review oldest first.
- **Checkpoint:** `./summaries/progress.json` in the notes workspace. This is
  the authoritative resume position. Resolve `source_log`, `narrative`, and
  `commit_ledger` relative to this workspace root.

The initial checkpoint was copied from `c2`, so its `historical_working_copy`
description mentions “relative to c2 repository root.” That is an old label:
use sibling `../c1` from this workspace, and keep new notes/checkpoints here.
Do not continue writing to `../c2` or treat its checkpoint as shared state.

## Start each pass

1. Read the working-tree status and current HEAD of both repositories. Preserve
   unrelated user changes, including untracked files. Never force checkout,
   reset, clean, or silently stash changes to enable the traversal. If `c1` has
   changes that prevent safe traversal, explain the concrete obstacle.
2. Read `summaries/progress.json`, `summaries/README.md`, and the chapter and
   ledger named in the checkpoint. Read the final summary group carefully,
   including its open questions and any unfinished story from the prior pass.
3. Parse the complete commit list from `log.txt` and verify its SHA-256 against
   `source_log_sha256`. Verify the total count and that the checkpoint's
   `last_reviewed_sha`, `reviewed_through_ordinal`, `next_sha`, and `next_ordinal`
   agree with the list. Do not silently accept a changed log or inconsistent
   checkpoint; reconcile against the existing ledgers before advancing.
4. Confirm that the referenced commits exist in `c1`. A clean `c1` may be moved
   back to `last_reviewed_sha` if another session changed its HEAD. HEAD alone
   does not establish how much has been reviewed: follow the checkpoint and
   persisted notes. Do not repeat completed work or skip entries based on HEAD.

Use this ordering logic, with ordinals numbered from **1**:

```python
from pathlib import Path
import hashlib
import json
import re

root = Path.cwd()  # Run from the notes workspace root.
state = json.loads((root / "summaries/progress.json").read_text())
log = root / state["source_log"]
assert hashlib.sha256(log.read_bytes()).hexdigest() == state["source_log_sha256"]
commits = list(reversed(re.findall(
    r"^commit ([0-9a-f]{40})$", log.read_text(), re.MULTILINE
)))
assert len(commits) == state["total_commits"]
reviewed = state["reviewed_through_ordinal"]
assert commits[reviewed - 1] == state["last_reviewed_sha"]
assert state["reviewed_commit_count"] == reviewed
if reviewed < len(commits):
    assert state["next_ordinal"] == reviewed + 1
    assert commits[reviewed] == state["next_sha"]
next_batch = commits[reviewed:min(reviewed + 100, len(commits))]
```

Do not substitute date sorting, `git log --reverse`, or first-parent traversal
for this exact reversed-file order. Merge histories can make them differ.

## Inspect in small batches

Actually check out each new SHA sequentially in `../c1`, beginning with
`next_sha`. Work in manageable batches, typically 10–20 commits, and pause to
read and understand the changes before proceeding. Do not run through the
remaining history in one unattended loop. Keep the user updated on substantive
findings while working.

For every commit, inspect its author date, subject, parents, changed paths,
statistics, and text diff. Read the affected source in the checked-out tree
when the diff needs context. Read substantial new files and major rewrites in
full; a generic message such as “Add files via upload” may hide a milestone.
Use the repository's existing tools and patterns; no new dependencies are
needed for this review.

Compare each commit with its actual parent(s), not automatically with the
previous checkout. Those may be different branches. At merges, inspect the
parents and resulting tree as needed to explain integration without crediting
the same implementation twice or inventing a reversion.

Identify exact file moves, identical reuploads, and commits with no tree change
using Git's file/blob/tree objects where useful. Keep binary asset changes
proportional to their historical importance. Do not describe an image's visual
appearance unless you actually inspected it.

## Group by the story, including across passes

**Stopping after 100 commits is arbitrary; it is not a narrative boundary.**
The last commit from the previous pass may belong with the next commit, the
next several commits, or a larger sequence. Reconsider the preceding summary
as new evidence arrives. Do not assume an upload, feature, or migration was
finished simply because the prior pass stopped there.

- Combine related formatting fixes, image replacements, small corrections,
  copy/delete moves, and implementation follow-ups into a coherent account.
- Give a large or consequential single commit its own account when warranted.
- Extend or regroup the preceding summary when new commits complete its story.
  You may revise that chapter, or put the combined account in the new chapter
  and leave a clear pointer in the earlier one. Keep one canonical account of
  the combined story and fix affected index links and filenames if needed.
- Narrative groups may cross or overlap review-pass ranges. **Commit ledgers
  must not overlap:** a previously reviewed SHA stays counted exactly once.
  Re-reading the previous group for context does not count toward the next 100.
- Aim for 100 new reviewed entries, allowing a modest adjustment to finish a
  clear, nearby boundary. Do not chase a long sequence indefinitely. An open
  group with explicit continuation notes is a valid stopping point.
- Preserve statements that were true at an earlier snapshot as dated facts.
  Add the later development rather than rewriting history to imply that the
  later behavior existed sooner. Correct earlier mistakes when evidence does.

The first pass ended just after a standalone website upload. Treat that final
website summary as potentially part of a larger rollout when resuming, rather
than automatically making every immediate follow-up a separate milestone.
The checkpoint, rather than this historical example, determines the next SHA.

## Write useful historical notes

Follow the existing Markdown narrative and TSV ledger conventions under
`summaries/`. Prefer connected explanations of what changed, why it matters,
and what the next changes reveal. Include entry ranges, anchor SHAs, recorded
dates/timezones, affected files, and concrete before/after behavior where useful.
Do not produce 100 disconnected paraphrases of commit subjects.

Distinguish source evidence, contemporary documentation claims, and inference.
For example, a badge or static website counter is not proof of measured network
activity; a requirements file is not proof of an implemented hardware backend;
references to a server are not evidence that its source is in the tree.
Do not infer deployment dates, performance results, contributor intent, or
runtime correctness from presentation copy. Avoid importing capabilities from
the modern checkout into descriptions of early snapshots.

This is a history task, not an instruction to repair historical bugs. Leave
historical code untouched. Installing old environments, running training, or
contacting live coordinators is generally unnecessary. Record meaningful limits
of inspection without turning the notes into an exhaustive bug audit.

## Persist and verify the handoff

Before stopping, save the following in the current notes workspace:

1. **Narrative:** add the next chapter and revise earlier grouping if needed.
   Leave explicit open questions or an unfinished-group note for continuation.
2. **Ledger:** record every newly reviewed entry, including tiny and empty
   commits, using the existing TSV columns: `ordinal`, `sha`, `author_date`,
   `author`, `subject`, `tree_sha`, `changed_paths`, `summary_group`. Use a TSV
   writer. Preserve full SHAs and original subjects. Name each new ledger for
   its actual newly reviewed range; never duplicate older rows.
3. **Index:** update `summaries/README.md` with the chapters, reviewed coverage,
   stopping point, next SHA, and remaining count. Clearly label earlier-pass
   information when retaining it so stale progress cannot look current.
4. **Checkpoint:** update `summaries/progress.json` only after the corresponding
   notes and ledger are saved. Preserve the schema and unrelated fields; update
   the following using the actual result, not the planned batch size:
   - `reviewed_through_ordinal`, `reviewed_commit_count`;
   - `additional_checkouts_this_pass` (newly reviewed entries this pass);
   - `last_reviewed_sha`, `last_reviewed_author_date`;
   - `next_ordinal`, `next_sha`, `next_subject`, `remaining_commit_count`;
   - `historical_working_copy`, `historical_working_copy_head`,
     `historical_working_copy_clean`, `narrative`, and `commit_ledger`.
   Retain the verified log digest and total unless a log change was explicitly
   reconciled. At the end of the log, set next-entry fields to `null` and the
   remaining count to zero. Verification fields must describe checks actually
   performed for this pass; do not copy prior `true` flags as new evidence.
   Write the completed JSON through a temporary file and atomic rename.

Validate that all ledgers together cover exactly the reviewed prefix of the
reversed log, without gaps or duplicate SHAs/ordinals. Check the new full SHA
and short-SHA references, summary coverage, local Markdown links, JSON/TSV
readability, and final checkpoint arithmetic. Do not require disjoint narrative
ranges when a story spans passes. Verify moves or empty commits that the prose
asserts and confirm the recorded checkout order using the reflog. Revisited
context checkouts must be distinguished from new entries in that verification.

Leave `../c1` clean and detached at the last reviewed SHA. Verify the notes
workspace's diff/status and preserve unrelated edits. Do not commit, push,
publish, or advance into another roughly 100-commit pass unless requested.

End with a concise report linking the notes, stating the newly reviewed count
and range, identifying the final and next SHAs, and noting any story that remains
open across the boundary and the relevant verification limits.
