# Engram memory, timed rounds, and the desktop client

This pass reviews **100 new entries, #202–#301**, from **August 24,
23:06:24 to September 26, 19:26:37, 2026**, all authored by Vxtzq with
recorded **`+02:00`** offsets. Every new SHA was checked out in `../c1`, in
reversed `log.txt` record order, in batches of 11–15. Each has one parent,
which in this range is also the preceding file-order entry.

The first group starts at **#186** because the previous pass stopped inside
the local-data and website transition. Its canonical account is now here;
[chapter two](0102-0201-crowdv1-and-changing-data-paths.md) points forward.
The [new ledger](0202-0301-commits.tsv) counts only #202–#301. Previously
reviewed entries remain counted once in their original ledgers.

## #186–#208: Local chunks prove temporary; the website regains its missing views

**August 24, 19:55–August 25, 12:28.** The previous pass's last snapshot,
`12dd308` (#201), has a worker requiring local `chunks/chunk_*.bin` and a
partly rewritten public page. Neither is the completed form of this transition.

The website first describes a 0.6B model (#186). `d1d8173` (#187) adds a
five-number strip with literal positive activity values and matching API
fallbacks. `ddfe8aa` (#188) changes initial values to dashes and missing fields
to zero. These edits do not establish measured network activity. More
consequentially, #187 removes the install, protocol, status, contributors, and
contact view markup, leaving comments about pasting it back. #188 retains
their navigation links but only the home view exists.

`096b281` (#194) makes the page request HF-hosted `status.json`, falling back
to the coordinator's `/api/stats`, and briefly adds personal contribution
lookup through `/auth/me`. The replacement removes the router, theme-asset
updater, OS-tab handlers, and terminal-copy function. Entries #196–#198 remove
the personal display and return the strip to four columns; #201 removes the
home connection-status line. At that dated snapshot, navigation markup has
outlived the code and views it needs.

`1c9637a` (#204) supplies the missing five views and restores the router,
theme/logo/favicon updates, OS tabs, and clipboard handlers. It guards status
element updates and also briefly restores the personal-contribution column
and home status line. #205 removes the personal column again; #206 removes
the status line again. Their repetition belongs to one repair sequence. The
install view now has clone/install/run instructions and a Docker-image example;
no Dockerfile or image-build source accompanies that example. The protocol
and simulated coordinator logs describe server behavior, rather than supplying
its implementation. Restoration is established by source, not a browser run.

The worker's data path changes just as sharply. `0bb3fe8` (#189) had replaced
remote range fetching with sorted local `uint32` chunk files, sequential
sampling, and wraparound. #190–#192 adjust and remove the now-unused URL;
#193 is empty. #195 separates model/dataset repository constants without adding
a downloader; #200 repairs a malformed argument declaration introduced there.
#199 repairs README launch commands to `client.py`. `d066b87` (#202) aligns the
worker's default coordinator with the website's `http://api.crowdgpt.net:5006`;
#203 has exactly its parent's tree.

`157994e` (#207) restores automatic acquisition through HTTP Range requests
to `fineweb_qwen3.bin`. It randomly samples sequences inside the downloaded
range, replacing the local reader's sequential cursor, and requests another
assignment after 500 batches with `skip_weights=true`. This avoids deliberately
requesting model weights during data rotation; server support is untested.

`8ffd3cd` (#208) then changes the remote object layout to
`chunks/chunk_XXXX.bin`. HEAD requests discover file size and try padded and
unpadded filenames. The worker reads nominal 10 MiB slices, staggers the
starting offset by assignment slot, and prefetches the next slice on a daemon
thread. After 500 batches it advances within the same file; at its end it asks
the coordinator for a new chunk index. The docstring's ~400 MB shard size is
descriptive; the code uses the remote length. No remote file was inspected.
Automatic data acquisition is back, while tokenization and dataset production
remain outside this tree.

## #209–#222: More backends, smaller training intermediates, and a short sparse-delta experiment

**August 25, 13:06–August 27, 00:14.** `b065b8e` (#209) adds actual backend
detection paths for ROCm, MPS, Intel XPU, and DirectML alongside CUDA/CPU.
It distinguishes HIP builds, adds platform memory estimates, and enables
BF16/FP16 autocast on appropriate CUDA/ROCm paths. Earlier dependency lists
and website claims are no longer the only evidence of these backend choices.
This does not verify that every backend can execute the full training loop.

`12ea4d8` (#213) changes training policy and memory handling together:
2048 becomes the default sequence length instead of the server's fallback 64;
batch size is selected locally unless explicitly overridden. It adds
checkpointed transformer blocks, 64-query attention chunks, 256-token loss
chunks, allocator configuration, and optional `bitsandbytes` AdamW8bit with
standard AdamW fallback. The loss chunks are summed before backward, so this
version should not be described as having eliminated every retained logits
intermediate. Its comments' ~5 GB savings and percentage reductions are not
measurements from this review; #263 later checkpoints the head/loss itself.

#216 mainly edits comments. `ba5cfc7` (#217) converts much console output to
logging and simplifies the dashboard. It also removes the `zlib` import while
the decoder still references it; #226 restores an import inside that decoder.
Entries **#218, #219, and #220 are all empty tree changes**.

`bec13d7` (#221) introduces incomplete-read retry handling and a sparse upload
format: magnitude bisection targets 99.99% delta energy, a separate cap retains
at most 25% of parameters, and ascending `uint32` indices accompany FP16
values. The cap can override the energy target, so the comments are not an
unconditional error guarantee. A retrying HTTP session handles selected server
errors and POST connection failures. Four minutes later, `5cccbd2` (#222)
removes sparsification and sends the entire dense delta as BF16 instead of
FP32, keeping upload retries. This is a one-commit experiment, not a sustained
sparse base-model protocol.

The public display is adjusted alongside the worker: #210 counts contributions
instead of participants; #215 shows `lastLoss` to four decimals instead of a
weekly percentage. README badge edits #211–#212 move from the repository's
static `res/tokens.json` to HF `tokens.json`, correcting `blob` to `raw`;
#214 changes the remote filename to `badge_tokens.json`. No publisher is added.

## #223–#225: Mobile navigation and a second CDN feed

**August 27, 00:47–22:39.** `a81491a` (#223) adds a mobile menu overlay with
open/close controls, Escape handling, scroll locking, and active-link syncing.
Responsive rules adjust grids, terminals, tables, and content sizes. This is
source evidence of mobile-specific work, without device/browser verification.

`1bd7b08` (#224) moves leaderboard reads to HF `leaderboard.json`, retaining
direct API fallback and a concise unavailable state. Leaderboard failures no
longer share the stats failure counter or stop both polling intervals. Stats
remain HF-first too. #225 updates two stale 500M labels to 650M. Neither the
feeds nor those labels prove service availability, measured usage, or training.

## #226–#237: Engram memory arrives, then its training path is repaired

**August 27, 22:58–August 28, 21:14.** `508251e` (#226) adds `EngramMemory`:
a sparse embedding table indexed by a deterministic hash of previous and
current token IDs, added to the token embedding residual stream. Base weights
are flattened/loaded separately from `engram.*`; a second optimizer handles
the table, and submission appends changed row indices and BF16 row deltas to
the dense base delta. The table is randomly initialized at this point; loading
its global weights arrives later in #240.

The table initially has `350_000_000 // 1536` rows, or **349,999,104**
parameters, alongside the unchanged **657,787,392** base parameters. The README
announces v0.3 and “1B” including 350M CPU parameters (#227); #228–#229 update
the website. These rounded labels describe a combined architecture, not a
new one-billion-parameter dense transformer. The initial whole-model device
move also means the intended CPU residence is not established merely by the
table constructor's comments.

The follow-ups are essential to the account. #226's custom training forward
does not call the new fusion, despite its `SotaGPT.forward` doing so.
`6bb4f0a` (#230) inserts Engram into that actual training path and adds explicit
device/offload handling. `9328a13` (#232) moves toward a CPU-resident table with
unique-row transfers, but reads through `.weight.data` (and on CUDA detaches
the result), disconnecting table gradients. It also removes an attribute still
referenced at initialization; #233 removes that stale conditional.
`41476ae` (#236) replaces the detached lookup with `self.table(unique_cpu)`,
restoring an autograd path, and adds table-change logging and autocast handling.
It tries non-reentrant block checkpointing; #237 changes that flag back.
These are code-level corrections, not proof of successful learning or speedup.

`2f806c5` (#231) replaces the manual HF model download with
`huggingface_hub.hf_hub_download` and retains a size-validated raw FP32 cache.
The helper does not acquire explicit global-step/version validation; #238 soon
removes this bootstrap route. #234 changes website examples from `python3` to
`python`.

The generic upload `bbf0173` (#235) adds complete `install.sh` and `install.bat`
scripts, 255 and 248 lines. They locate Python/Git, attempt installation when
missing, clone/reuse the repository, choose hardware requirements, create a
`.venv`, install dependencies, and launch `client.py`. Unix includes ROCm wheel
index handling; Windows includes winget/direct-download Git paths and DirectML
selection. Missing XPU/MPS requirement files fall back to the default list.
These are new installer sources, distinct from `docs/easy_install.md`, which
still launches absent `crowdgpt.py`. Neither installer was executed.

## #238–#252: Contribution cycles become timed rounds

**August 29, 19:34–September 6, 18:34.** `1051a47` (#238) replaces much of the
worker with a continuous round loop. It waits on `/fl/round_status`, obtains
fresh weights from `/fl/task`, calibrates throughput with 15 training steps,
and estimates how much further work fits before a deadline. A 12-minute upload
reserve, a 0.85 throughput factor, and an eight-second data-advance allowance
are constants in that calculation, not measured network facts.

A heartbeat thread polls `/fl/heartbeat` and round status, requesting an early
stop if the round changes or at most three minutes remain. Upload now caps
Engram rows at the largest 10% by absolute-delta row sum; the base delta stays
dense BF16. The rewrite removes manual `--steps`, `--mode`, and `--from-hf`,
along with the HF weight bootstrap/cache reader. It also loses XPU selection
from the CLI detector. The data path still streams from HF. Thus “weights from
HF” in later website prose is not the worker's implemented model-fetch route
at this snapshot.

`3fff9e3` (#239) waits explicitly for aggregation as well as cooldown and
handles the task response's `X-Status: wait`. `8e9e457` (#240) splits downloaded
weights into base and Engram sections and actually loads the global Engram
table. It sets the table to 227,865 rows: **350,000,640** table parameters and
**1,007,788,032** total declared parameters. These counts are arithmetic from
source shapes. #241–#243 remove, restore, then remove the decoder's first-byte
zlib heuristic; #242 also gives task downloads a one-hour read timeout.

`a3fdfeb` (#244) starts heartbeats before weight download and puts their cleanup
in `finally`. Its batch-halving retry now surrounds model setup, with optimizer
creation and calibration outside that retry. This narrows what the fallback
actually protects; edition names such as “OOM-Proof” and “Final Verified” are
self-descriptions. #245 changes block checkpointing to non-reentrant;
`660baaf` (#246) computes chunked attention only against the valid key/value
prefix and constructs each chunk's causal mask, replacing the full square mask.

`1017d1a` (#250) checks for an ended round after download and during calibration.
`3809771` (#252) passes the heartbeat into task fetching, shortens wait retries,
polls heartbeat every 15 seconds instead of 120, reserves 25 minutes for upload,
and skips submission when no main-training steps completed. Upload failures
are logged instead of rethrown. These changes explain the evolving client-side
round contract; the coordinator remains external, so its handling is unverified.

Between these changes, #247 adds website overflow constraints and narrower
mobile spacing; #251 changes headline emphasis. #248–#249 add
`huggingface_hub` and `transformers` only to default `requirements.txt`.
Those dependency additions do not establish an inference/tokenizer feature.

## #253–#264: Accumulation is added, removed, and restored adaptively; the website experiments too

**September 12, 21:36–September 13, 09:48.** `8f55066` (#253) targets
262,144 tokens per dense optimizer update by accumulating micro-batches.
Calibration now measures complete accumulation windows, and `localSteps`
counts optimizer updates. A shared forward/loss helper keeps calibration and
training aligned. Interrupted windows initially discard their gradients.

`ce23647` (#257) changes the two optimizers' cadence: Engram steps and clears
its sparse gradient every micro-batch, while the base model accumulates and
averages dense gradients at the window boundary. Comments attribute the
change to sparse-gradient memory growth; no crash trace is committed here.
#261 instead scales loss before backward, removes the final dense division,
and periodically clears the CUDA cache. Its suggestion that changing gradient
magnitude changes allocated gradient size is a comment, not a result verified
by inspection. `cb1305c` (#262) then removes accumulation entirely and returns
both optimizers to one update per batch.

`3e7dfd1` (#263) restores accumulation with a **131,072-token default** exposed
as `--tokens-per-step`. It checkpoints each `lm_head` plus cross-entropy chunk,
in addition to transformer blocks, and halves the accumulation window on an
out-of-memory exception. Engram still steps per micro-batch. Unlike #253's
discard rule, the main loop can apply a nonempty partial dense window with the
full-window scale. Halving bottoms out at one and retries, so the “cannot
crash” description is not a guarantee of bounded recovery. #264 is an identical
tree. This is a substantive training-policy experiment with follow-up work,
not a demonstrated stability or quality improvement.

The website edits interleave with that experiment. #254 expands trust,
hardware, disk, and RAM copy; #255 highlights it and removes Docker instructions
and simulated server logs. #256 reduces the copy and uses square callouts.
`754dca2` (#258) adds a telemetry ticker, animated stats, reveal effects, a
backend-information selector, and a large trust band, briefly labeling the site
v0.4. `754e1cc` (#259) removes that treatment and returns to a v0.3 page with
small notes; #260 expands its formatting and trust/requirements details.
The temporary version label is not evidence of the later GUI release arriving
early. These are source-level presentation changes; no visual rendering was
reviewed.

Several statements outrun the contemporaneous worker: under-4-GB RAM,
disk-streamed uploads, automatic checkpoint cleanup, universal safety, and
ten-hour HF publishing are page claims. The worker holds large arrays and
constructs/compresses its submission in memory, and no status/checkpoint
publisher or coordinator source is introduced. The notes record the claims
without adopting them as verified properties.

## #265–#282: Asset refresh and a less technical introduction

**September 18, 22:57–September 19, 09:57.** The `res/` dark and light PNGs
are replaced. #267 is empty; #269 deletes the new light PNG and #270 reuploads
the **identical blob**, restoring #268's exact tree. #273 copies both new PNGs
into `docs/` unchanged, retaining the `res/` copies. #274 points README picture
sources at `docs/` but leaves its fallback image at `res/`, which still exists.
No appearance is inferred from those binaries.

The homepage briefly uses `logo-light.png` in place of `greet.png` (#272),
removes the image (#276), restores it (#277, exactly restoring #275's tree),
then returns to `greet.png` (#278). The final HTML blob at #278 equals #260's.
This is an asset-placement experiment, not a lasting new site implementation.

`e632205` (#271) updates the data guide's introductory size to 10 MB and sample
length to 2048, but leaves a one-MB-per-file bullet and GPT-2/`uint16` format
description. The actual reader remains `uint32`; data documentation is only
partly reconciled. #275 updates the README coordinator address while retaining
an obsolete `--mode` example. #279–#282 move the site's headline from training
with a GPU toward building AI together and simplify its explanation. These
are messaging edits, without a model change.

## #283–#292: v0.4 preserves the CLI and adds a desktop application

**September 20, 15:13–17:54.** #283 changes the website to v0.4; #284 announces
a GUI, a 280B-token dataset, and 1.6B tokens trained. Only the GUI gets source
in this sequence; the two token totals are announcement claims, not locally
measured or externally verified quantities.

`b723fcc` (#285) renames the existing `client.py` to `client_nogui.py` with
**100% blob identity**. #286 supplies `docs/logo-app.svg`. The upload
`9cfcf2d` (#287) then adds a new **1,582-line `client.py`** combining a Python
training worker with embedded HTML/CSS/JavaScript and a `pywebview` bridge.
The whole file was read. This is a separate GUI implementation alongside the
preserved CLI, not merely a wrapper that imports it.

The application has login, explicit registration with email, anonymous entry,
server address fields, backend selection, Start/Stop, download/wait overlays,
loss/throughput metrics, round progress, and a canvas loss history. It supplies
English, French, Spanish, German, and Turkish UI dictionaries, light/dark logo
swapping and saved theme preference, and screen-relative window sizing.
Authentication and training run in background threads; Python emits events
through `evaluate_js`. These capabilities are visible in source, without
opening a desktop window or contacting a service.

The GUI repeats the architecture, range-prefetched data, checkpointed loss,
CPU Engram table, and adaptive 128K-token accumulation approach. It fixes
sequence length at 2048, requests BF16 weights from the coordinator, calibrates
for three dense optimizer steps instead of the CLI's 15, and displays/reports
**micro-steps**. Its submission assigns that micro-step counter to `localSteps`,
unlike the CLI's optimizer-step counter; compatibility with the external
coordinator is not established. Download progress is streamed to the UI, but
the chunks are accumulated in a list and joined in memory. Submission is also
built and gzip-compressed in memory. The GUI uses a single `requests.post`
rather than the CLI's retry-configured upload session.

There are concrete unfinished integration points. The GUI imports `webview`
unconditionally, yet none of the four requirements lists gains `pywebview` in
this pass. CairoSVG is optional for icon conversion. The backend-switch dialog
promises a restart, but `Api.set_backend` only changes the selection and sets
the current stop event; it does not launch a replacement thread. Anonymous
entry does not pass the visible server-address field to Python. These are
source limits to follow, not reasons to modify the historical code.

#288–#289 update the README version badge. #290–#291 remove obsolete CLI
configuration sections from README and website; #292 changes the website's
launch examples to plain `python client.py`. The existing installer scripts
now target the GUI filename, while the old shortcut guide still targets
`crowdgpt.py`. Onboarding and dependency packaging remain unfinished.

## #293–#301: An architecture note, GPL text, and broader public positioning

**September 20, 21:11–September 26, 19:26.** #293–#294 change the README slogan
and describe a project for training arbitrarily large LLMs using volunteered
compute. `243491e` (#295) finally fills the previously blank
`docs/ARCHITECTURE.md`; #296 formats it and #297 adds an audit/safety assertion.
It identifies a central coordinator and a PyTorch training client, and explicitly
says the server code is closed source for security reasons. This supplies a
contemporary explanation for its absence, not server implementation evidence
or proof of the document's safety claims.

`80f0e11` (#298) changes just the license heading from MIT to GPL while leaving
the MIT body intact. `89da6c8` (#299) replaces that inconsistent file with the
674-line GNU GPL version 3 text. The README badge and website footer still say
MIT at #301. This records the exact text transition and remaining presentation
mismatch, without inferring intent beyond the commits or offering a legal
interpretation.

#300–#301 revise website positioning again: collaborative training, an aim of
a zero-dollar/datacenterless/open AI, and comparisons to Qwen3.8. “Run your own
coordinator” is removed from one feature paragraph. There is no accompanying
architecture or training code change. These claims should be read beside the
new statement that coordinator source is closed, not as evidence of a fully
open end-to-end system.

## Handoff and verification

Stopped at **#301, `8a03218af295d4090add912dcdfd95d0b1508f0e`**, authored
**2026-09-26T19:26:37+02:00**. Next is **#302,
`bb11592a19d2494165349189ef1d94890e8969b0`**, `Update labels and descriptions
in index.html`. **947 entries remain.** The notes checkout stays at its
original HEAD; `../c1` is clean and detached at #301. No commit or push was made.

**The v0.4 rollout and public-description group remains open.** Before choosing
the next narrative boundary, follow the GUI's dependency/setup changes,
backend-switch behavior, and the different meanings of `localSteps`. Does the
CLI remain in sync? Does documentation reconcile the GPL file, data widths,
stale shortcut commands, and the closed coordinator? Do server or publisher
sources ever enter the tree? The final snapshot contains 25 files and still
has no tests, tokenizer/data production code, coordinator, or status publisher.
No capability from a later checkout has been imported into this account.

Verification checked the source-log SHA-256, total count, checkpoint positions,
existing ledger prefix, all new commit objects/metadata/parent comparisons,
and **exactly 100 consecutive new checkout reflog records, #202–#301**, with
**zero context checkouts**. Earlier snapshots were reread using `git show`.
All ledgers cover exactly #1–#301 once each. Metadata, changed paths, group
coverage, full/short SHA references, local note links, JSON/TSV readability,
and checkpoint arithmetic were checked.

Git objects confirm the unchanged CLI rename, identical logo copies and
reupload, restored trees at #270/#277, restored page blob at #278, and six
empty entries: **#203, #218, #219, #220, #264, #267**. Parameter counts above
were calculated from source shapes. No packages were installed; no historical
training, installer, desktop/browser application, coordinator request, or remote
HF artifact was run/contacted. Binary images were examined by path, size, and
blob identity, not by visual appearance. Runtime correctness, hardware support,
deployment, training totals, and performance remain unverified.
