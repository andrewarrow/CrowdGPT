# v1, memory placement, ROCm integration, and a unified client

This pass reviews **100 new entries, #402–#501**, from **October 10,
23:13:23 to October 20, 12:30:11, 2026**, following the exact reversed
`log.txt` record order. Dates below retain their recorded offsets: most are
`+02:00`; #453–#455 and #495 use `Z`. Authors are Vxtzq, Vxtzq2, and blaich.
Every new SHA was checked out sequentially in sibling `../c1`, in eight batches
of 10–17. No historical source was edited.

The first section completes the installer group left open in
[chapter four](0302-0401-v05-direct-weights-and-installers.md#392430-installer-compatibility-continued-in-chapter-five).
Its canonical account is now here, including the earlier #392–#401 evidence.
The [new ledger](0402-0501-commits.tsv) counts only #402–#501.

## #392–#430: Installer compatibility and the first Windows ROCm experiment

**October 7, 16:35–October 10, 23:10.** `4984a3d` (#392), under a misleading
`fmt.Println` subject, changes Windows installation to uv-managed Python 3.11,
tries CUDA 12.1 then 11.8 with CPU fallback, and moves PowerShell integration
helpers into temporary script files. `73a757b` (#393) rewrites torch installation
as goto branches and desktop integration as a subroutine, reducing batch-file
parenthesis/echo interactions. #394 adds `uv venv --seed`, checks pip, and
tries `ensurepip` when necessary. #395 fixes doubled-backslash path replacement
and adds a torch/transformers compatibility warning.

`0cddf8d` (#396), another “Hello”/“Goodbye” subject, adds an `amd-rocm` Windows
choice, an AMD-hosted wheel URL, GPU-name heuristics, and a persistent
`TRANSFORMERS_DISABLE_TORCH_CHECK` environment variable for DirectML. The URL,
GPU support text, and proposed override are contemporary implementation choices,
not independently verified vendor support facts. #397 repairs delayed expansion
of the temporary requirements path inside a batch block.

`8640bc5` (#398) makes a more substantial correction: create the Windows
environment directly at its final location instead of moving it and rewriting
files. It narrows the ROCm-name heuristic, emits filtered requirements as ASCII,
reworks PowerShell helpers, generates a delayed external deletion command for
uninstall, and scopes the DirectML environment variable to launchers instead of
setting it persistently. `b07a14e` (#399) then removes that override mechanism,
pins DirectML installs to `transformers>=4.45,<5.0`, and asserts that transformers
recognizes torch before launch. It also checks for a DirectML device. Existing
user environment changes from older installers are not automatically rolled
back by the new installation path.

`89554f6` (#400) applies the final-location environment approach to Unix,
requires Python 3.10 or newer with a uv/Python 3.11 fallback, refines ROCm
index selection, uses CPU for detected Jetson/aarch64 rather than generic CUDA
wheels, pins transformers when detected torch is 2.0–2.4, and adds a linkage
check. It quotes the Linux desktop command path and keeps the existing GTK/Qt
fallback and OS integration. Installer labels now say v7, the Windows registry
and macOS bundle say 0.7, but clients/version feed/README/site still say 0.5.
Those differing strings do not establish a synchronized v0.7 application release.

**#401 is empty:** `079a133` has exactly #400's tree despite its conditional-fix
subject. Important installer questions remain. In particular, Unix `copy_tree`
uses an rsync path that excludes `.venv`, but its no-rsync fallback deletes
destination entries other than `.git` before copying. After #400, that includes
the just-created final `.venv`, which the subsequent existence check requires.
The uv fallback also lacks the Windows path's new `--seed`. These are source
limits to follow, not historical bugs repaired by this review. `bash -n` passes
for the reviewed installer milestones; that does not execute these branches.

**Continuation, October 10, 23:13–October 11, 17:03 (`+02:00`).**
#402 escapes the Windows echo parentheses that #401's empty commit did not
change. #403 puts Unix compatibility verification inside `if ! ...`, allowing
its explanatory error to run under `set -e`. Neither changes Unix's no-rsync
copy deletion or uv pip seeding yet.

#404/#405 capture AMD GPU names through a temporary file, normalize whitespace,
and move DirectML notes/checks into subroutines. #406 broadens name-based ROCm
selection and adds an availability check; #407 adds HIP SDK detection and a
browser prompt, plus a default fresh installation that temporarily preserves
`checkpoints/` and `pending_uploads/`. These comments' hardware-support claims
are evidence of the installer's assumptions, not verified vendor guarantees.

`23ebbfd` (#419), despite its “Hello”/“Goodbye” subject, substantially rewrites
Windows installation: it syncs files before creating the final environment,
uses Python 3.12 for ROCm, tries AMD wheels with `--find-links`, and replaces
the DirectML transformers pin/linkage check with persistent `USE_TORCH=1`.
#420 adds explicit wheel URLs and a DirectML fallback/pin, repairing delayed
expansion of the requirements path; #421 adjusts the filtering regex and
escapes an echo `<`. These are temporary implementations.

`6e27d69` (#422) returns to #407's structure while adding HIP override flags,
launcher environment variables, and a ROCm matrix-operation check. It therefore
loses #419–#421's Python-3.12 and direct-wheel changes. **#423 is empty**, with
exactly #422's tree. #427 reintroduces Python 3.12 for ROCm and updates the
backend after CPU fallback. #428 pins pip below 25 on the AMD-wheel path and
reworks nested batch branches and diagnostic messages. These snippets were
read, not executed on Windows.

`115f64d` (#430) then removes this entire `amd-rocm` path: HIP detection,
overrides, wheel installation, and ROCm launcher variables disappear. AMD on
Windows now selects DirectML; transformers pinning depends on installed torch
version rather than the backend label. A DirectML matrix-operation check
replaces the ROCm test. This closes the first experiment; a different,
explicitly experimental TheRock path arrives later in this chapter.

## #408–#431, plus #493: Public navigation, assets, and five website languages

**October 11, 10:31–17:04; #493 October 19, 00:15 (`+02:00`).** #408 corrects
README's installation spelling. #409 relabels “protocol” as “about” while
retaining the internal protocol identifier. `b389fd1` (#410) adds actual hash
links, initial hash handling, `hashchange` routing, and keyboard activation of
the home logo. This lets the selected view survive a URL reload and participate
in browser history. It also replaces numbered feature/installation markers
with inline SVGs and reorganizes requirements copy. #411 removes the new
unmeasured assertion about negligible heat, noise, and power draw, and drops
its assertion that every aggregated update is publicly pushed.

#412–#418 replace `test.png` with `logo.jpeg`, revise that JPEG, delete/reupload
it, and remove unused `greet.png`. **#415 and #417 contain the same JPEG blob**;
the intervening deletion is not a new image design. #424–#426 add `logo.png`,
delete the JPEG, and change the page reference. These are binary object and
reference observations; their visual appearance was not inspected.

`b244cf9` (#431) supplies English, French, German, Spanish, and Turkish
translation dictionaries across the site's views, a language menu, browser-
language detection, saved preference, and text/HTML replacement attributes.
It sets the document language and selected-option state, and includes the
selector in header-overflow measurement. It also changes the actual route to
`#about` and removes the visible v0.5 logo label. Translations carry forward
the existing safety, statistics, disk-space, and MIT-license claims; adding
languages does not substantiate those claims. #493 changes only a leaf-shaped
inline SVG path and indentation. No website was rendered during this review.

## #429–#441: GUI rewrites, exact restoration, and incomplete uploads

**October 11, 16:37–21:47 (`+02:00`).** `38c5be2` (#429) removes GUI self-update,
HF weight acquisition/cache helpers, chunked submission, and MOTD, reverting
to coordinator downloads, single-request uploads, and the older HTTP endpoint.
It changes the tokenizer candidate to Qwen3-0.6B and preview interval to 15.
This is a real source regression relative to #428, independent of its heading
calling the file a final unified edition.

`a55f7da` (#432) attempts a new HF-first acquisition implementation, including
manual safetensors-header extraction and disk-backed gzip uploads in 50 MiB
chunks. The file ends before the HTML, API class, or startup block: it parses,
but supplies no GUI entry point. Its upload helper also deletes `si` before
using it in the init metadata. `d21a0c2` (#433), under another generic print
subject, **restores the exact `client.py` blob from #428**. Thus the #432
transport is a temporary attempt, not a feature retained alongside the older
HF/cache/chunking implementation.

#434 mirrors log/status events to the console; #435 selects Qwen3-0.6B again.
#436 adds traceback output in backend setup, briefly losing the early return;
#437 restores #435's complete tree. #438 moves traceback reporting into the
round loop but introduces an indentation error; #439 repairs it.

`05294e4` (#440) keeps the restored transport/update machinery while adding
inline-download length checks, chunk progress logs, weight probes, and a
contiguous cloned safetensors conversion. It declares 0.6, but removes the
`HTML` assignment while startup still references it. Python compilation alone
passes this snapshot. #441 adds a shorter HTML/JavaScript interface and restores
that definition, with five languages, MOTD, plots, and previews. It initially
omits the backend selector's change handler; #447 restores that connection.
These incomplete snapshots are material to the sequence, not runtime tests.

## #442–#452: DirectML workarounds, backend persistence, and v1 labels

**October 11, 21:58–October 12, 12:54 (`+02:00`).** #442 calculates parameter
sizes from shapes and loads weights before moving the model to its device,
addressing a failure described in comments as zero `numel` on DirectML.
#443 moves Engram deduplication to CPU; #444 keeps the entire lookup and table
there after the model move, dropping the asynchronous copy path. #445 performs
chunked attention on CPU for DirectML and transfers its result back. #446 makes
loss slices contiguous on that backend, excludes DirectML from automatic
selection, and persists the selected backend to
`checkpoints/selected_backend.json`. #447 wires selection changes back to Python.
Changing backend still stops an active worker without automatically starting
a replacement; persistence is not a worker-restart implementation.

The client advances through 0.7–0.12; #448 changes `docs/version.txt` to 0.12.
#449 announces v1 in README, #450 changes the feed to `1`, and #451 matches
`CLIENT_VERSION` to it. #452 changes only the introductory label to v2 and sends
small direct uploads as bytes rather than the progress generator, allowing a
known request length. The literal client version stays `1`. These are recorded
version strings and source changes, not evidence of deployed releases or
successful DirectML training.

## #453–#468: Layer placement, memory fallback, cache pruning, and desktop icons

**October 15–18. #453–#455 record 18:20–18:43 `Z`; later entries use `+02:00`.**
`f34cfea` (#453) introduces a planner that assigns leading transformer blocks
to an accelerator, leaving other computation on CPU. DirectML is capped at two
blocks. Forward/loss now follow per-block devices, and selected accelerator
errors trigger a CPU fallback and optimizer rebuild. #454 changes its literal
version from `3` back to `1`; #455 normalizes embedding-input devices.

A significant consequence is visible in source: this new `forward_features`
never adds `self.engram(idx)` to the embedding, whereas the preceding `_fwl`
did. The Engram table is still allocated, downloaded, loaded, and submitted.
That unused path persists until #488 explicitly suppresses those costs; the
review does not assume Engram continued training merely because its class and
optimizer remain present.

#458 builds a larger icon-resolution path: existing ICOs, SVG rasterizers,
PNG-to-ICO conversion, temporary-file cleanup, and a Windows native window/icon
swap with explicit ctypes signatures. It also adds a country-flag font URL.
These optional renderer imports and external font references were not exercised.
#467 later moves non-Windows icon passing from `create_window` to
`webview.start`, keeping native Windows handling separate.

`779d45c` (#459) installs allocator settings before importing torch, adds a
CUDA-style per-process memory-fraction call, revises placement estimates, and
introduces a six-stage `DegradeLadder`: move the head, reduce accelerator
blocks, shrink loss chunks, then CPU-only fallback. Training retries the same
micro-batch through forward and backward, rebuilding optimizers after changes.
The docstring's absolute memory-safety guarantees exceed what this source
review can establish. Model-construction OOM retries still clamp batch size at
one without terminating that retry loop.

#459 also ends inside its HTML string and fails Python compilation. #460
completes the interface/API/startup tail and actually wires the memory-cap call.
`72feb56` (#461) adds best-effort HF cache pruning: retain one revision, aim for
six GiB total, remove aged partial/update files, and prune after downloads.
Calibration becomes at most 20 micro-steps with a 90-second condition checked
**between** steps; a single slow step can exceed that time. #461 again truncates
the HTML string, so its code cannot run in that snapshot. #462–#464 change other
files and inherit that syntax failure; #465 completes the tail.

`fad46f1` (#466) changes the placement model more deeply: CPU holds master
weights for nonresident blocks, but differentiable copies execute on the
accelerator through `torch.func.functional_call` and checkpointing. It replaces
manual attention with SDPA (DirectML uses CPU SDPA), groups optimizers by storage
device, adds XPU memory/autocast handling, and stores initial weights as BF16.
Base deltas are assembled per parameter; Engram rows are scored in slices.
Gzip writes arrays piecewise into `BytesIO`: it avoids a giant concatenated
uncompressed payload but still retains the complete compressed result in RAM.
#468 updates MOTD to v1 and advertises lower memory requirements, without
measuring them in this repository review.

## #456–#464 (installer entries): Windows bootstrap and dependency reconciliation

**October 15, 21:09–October 17, 13:37 (`+02:00`).** Vxtzq2's `65c2fac` (#456)
refreshes the running PATH after bootstrapping uv/Git, probes known executable
locations, and resolves the Git installer asset through the GitHub API instead
of a fixed download name. It puts non-integrated environments inside the located
repository, revises requirements filtering, removes Python percent-formatting
from batch-embedded diagnostics, restricts shortcut icons to ICO, and changes
uninstaller generation. #457 merges this patch with exactly #456's tree; it
adds no second implementation.

#462 removes requirements filtering and makes missing/failed project requirements
fatal, then ensures transformers exists. #463 raises the default torch minimum
to 2.6. #464 moves the NVIDIA install attempt to `cu126`, adjusts the transformers
compatibility threshold, and reinstates torch-line filtering for DirectML to
preserve its pinned torch. Comments explain contemporary compatibility choices;
wheel existence, drivers, and installation success were not checked. Hardware
requirements variants are not all brought into agreement by this sequence.

## #469–#492 (code entries): ROCm contributions, integration repairs, and VRAM controls

**October 18, 23:03–October 19, 00:06 (`+02:00`).** blaich's `10c034e` (#469)
selects an RX 7800 XT preferentially, uses that device for memory queries,
limits initial ROCm batch size (default one), tries ROCm SDPA with a fallback,
and pauses self-update on HIP builds unless `CROWDGPT_ROCM_AUTOUPDATE=1`.
It also replaces #466's streamed computation and several memory/icon changes
with the earlier CPU/GPU placement implementation. Those removals are part of
the patch, not separate changes inferred from checkout order.

blaich's #470 branches from #468 independently of #469. It adds an opt-in
Windows `--backend rocm` profile restricted to RX 7800 XT, an optional bundled
`client_rocm.py` overlay, pinned TheRock wheel installation, and HIP/matrix
checks. No overlay file is actually added. The tree references a specific
`torch[device-gfx1101]==2.13.0+rocm10.1.0` artifact; that is a historical command,
not a claim that this review verified the external package.

#471 integrates #469 with exactly its tree. #472 combines that client with
#470's installer: its first-parent diff changes only `install.bat`; relative
to its second parent it changes only `client.py`. Checking out #470 between
#469 and #471 therefore is not evidence of a mainline client rollback.

`188ff2c` (#473) restores streamed blocks, device-grouped optimizers, compact
BF16 deltas, XPU handling, and non-Windows icon passing while retaining ROCm
selection/update controls. It calls `_plan_placement` but still defines only
`_plan_gpu_layers`: the default model-construction path is incomplete
until #488. This is a static name-resolution observation, not a training result.

`5759c72` (#488) restores that planner with a loss-chunk hint, adds a saved
VRAM-budget selector and `CROWDGPT_VRAM_GB` override, reuses streamed head weights
for embeddings, and loads safetensors directly as flat tensors rather than
promoting every initial weight to float32. It sets `ENGRAM_ACTIVE=False`, keeps
a one-row placeholder table, skips HF Engram acquisition/loading/delta work,
and submits no Engram rows. This acknowledges the unused forward path introduced
in #453. It does not implement Engram again. Inline download's earlier combined
base-plus-Engram length check still remains, despite later conditional decoding.

#489 generalizes ROCm selection to discrete Radeon RX cards with the most VRAM,
adds DirectML device-name preference, restores DirectML to automatic selection,
and rejects unavailable saved backends. #490 broadens Windows automatic ROCm
selection to recognized cards with a helper-derived gfx target; failed install
or matrix checks recreate the environment for DirectML. #491 supplies the
44-line `detect_amd_gpu.ps1`: explicit model-name rules, scored candidates,
whitelisted outputs, and a `TestNames` input. #490 alone references a helper it
has not yet added. The installer looks beside its own downloaded file for that
helper; the later one-file download command does not fetch it.

#492 merges #489–#491 with exactly #491's complete tree. No Windows, PowerShell,
HIP, or DirectML branch was executed; the gfx mapping and smoke-test code are
implementation evidence, not supported-hardware or successful-training results.

## #474–#487: An architecture illustration and changing server disclosure

**October 18, 23:29–23:53 (`+02:00`).** #474/#475 add and embed
`docs/architecture.jpeg`; #476 deletes it, #477 replaces it with a smaller
blob, #478 deletes that, and #479 reuploads the **same** smaller blob. #480/#481
remove the old name and add that identical blob as `docs/diagram.jpeg`.
This is an exact-content move across separate commits, not a visual redesign.
#482 repairs the reference; #485/#486 switch to HTML image markup, briefly
setting then removing a width. #487 replaces the diagram blob again. The
images' actual depicted content was not inspected.

#483 removes the sentence saying server source is closed for security reasons.
No coordinator source is added with it or elsewhere in this pass. #484 says the
client trains for one hour before returning a weight delta; actual client
scheduling still uses coordinator round settings and upload buffers. Removing
the disclosure and adding timing prose do not establish a new server license,
public server implementation, or fixed one-hour runtime.

## #494: Unix synchronization, provenance, and icon installation

**October 19, 00:31 (`+02:00`).** `74a0e0a` replaces permissive
`pull --ff-only` failure handling with enforced origin URL, fetch, current/default
branch resolution, and **`git reset --hard origin/<branch>`** inside the installer.
It warns before discarding tracked local changes. This is historical installer
behavior; none of those commands were executed by the review.

Installed copies gain `.installed-version` with source commit, branch, commit
date/subject, and build timestamp, plus a source/client comparison. The no-rsync
copy fallback finally preserves the final `.venv`, addressing the open question
from #400, but still deletes destination caches while excluding source caches
from the subsequent tar copy. The uv fallback still lacks `--seed`.
Linux icons gain a scalable-directory fallback; Linux/macOS conversion paths
preserve aspect and report failures. These are source changes, with only
`bash -n` validation, not an installation or visual inspection.

## #495–#501: One client for desktop and headless use

**October 20: #495 at 10:11:36 `Z`; #496–#501 at 12:12–12:30 `+02:00`.**
Vxtzq2's `7b5f23b` (#495) makes webview import optional and adds `--headless`
to `client.py`, sharing backend setup, updates, and the training loop with GUI.
Arguments cover server, login/token/anonymous auth, backend, VRAM budget,
round count, tokenizer opt-out, update opt-out, metadata dry-run, and logging.
Console output throttles progress/statistics; SIGINT/SIGTERM set the shared stop
event. #496 merges the patch with exactly #495's tree; #497 removes the entire
2,526-line `client_nogui.py`, completing the source consolidation rather than
renaming it. Earlier CLI-specific switches and registration are not all
reimplemented in the unified parser.

#498 corrects password/token environment names from `CROWDBPT_` to `CROWDGPT_`
and accepts the misspelled VRAM name as a deprecated alias. It leaves the
docstring's partial-upload claim unchanged. In actual shared training code,
stop during calibration returns, and a stop after training logs “Skipping
upload” and returns; the claim that signals upload a partial delta is therefore
not established and contradicts those branches. Headless mode still performs
some module-level icon/cache setup before parsing arguments. GUI does not
apply every new CLI option; for example, its between-round updater remains
unconditional even when startup `--no-update` is used.

#499 changes README's Windows command to
`cmd /c "curl.exe -fsSL -o install.bat ... && install.bat"`; #500 merges it with
exactly #499's tree, and #501 copies the command into the website's PowerShell
tab. `docs/easy_install.md` still has the older command. The single download
also leaves the sibling AMD helper absent unless supplied separately.

## Handoff and verification

Stopped at **#501, `95a4db208389a24482bea71317f29c0eb38da9de`**, authored
**2026-10-20T12:30:11+02:00**. Next is **#502,
`f648882fbfe18063fd7afb661a21980ff24b5779`**, `Update client.py`.
**747 entries remain.** `../c1` is clean and detached at #501; the notes
workspace stayed at its original HEAD. No commit, push, or publication was made.

**The unified-client rollout remains open.** Follow headless stop/upload
semantics, GUI handling of CLI flags, optional-GUI startup work, and the stale
legacy/docs commands. Follow the Windows helper's delivery and ROCm wheel
selection, the inline Engram-size check after disabling Engram, cache retention,
model-build OOM retry floor, and actual streamed-placement behavior. Current
source still lacks coordinator/publisher/dataset-production code and tests.
MIT presentation versus GPLv3 text, the DirectML requirements typo, and old
data-format descriptions remain unresolved at this stopping point.

Validation verified the log digest/count, incoming checkpoint, all commit
objects/metadata/parents/first-parent paths, and **100 ordered reflog checkouts**
with **zero context checkouts**. Six merge entries were compared to both parents;
five match their second parent's entire tree and #472 combines the independent
client/installer changes. The combined ledgers cover exactly #1–#501 once each.
Checks cover note SHA references, group coverage, local links/heading anchors,
TSV/JSON readability, and checkpoint arithmetic. Blob/tree checks confirm the
restorations/reuploads/move above, #435/#437's restored tree, and empty #423.

Compilation-only checks of **38 changed Python-file snapshots** using local
Python **3.15.1** find syntax errors at #438, #459, and #461, repaired in #439,
#460, and #465 respectively. Inherited errors persist through intervening
non-Python commits. Syntax passes do not catch #432's absent entry point,
#440's missing `HTML`, or #473's undefined planner. **41 extracted JavaScript
blocks** from changed valid GUI and website snapshots pass `node --check`;
this does not establish DOM behavior or translation quality. `bash -n` passes
for #403 and #494. No PowerShell interpreter was available for syntax checking.
No historical module, application, installer, updater, browser, desktop window,
training/coordinator service, or external HF/GitHub/package artifact was run
or contacted. No packages were installed; binary visuals were not reviewed.
