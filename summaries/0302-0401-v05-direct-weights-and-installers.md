# v0.5, direct weight downloads, and installed applications

This pass reviews **100 new entries, #302–#401**, from **September 26,
19:31:34 to October 10, 23:10:28, 2026**, all authored by Vxtzq with
recorded **`+02:00`** offsets. Each SHA was checked out in sibling `../c1`,
in the exact reversed `log.txt` record order, in eight batches of 10–15.
Every entry has one parent, also the preceding entry in that order.

The first group begins at **#293** to finish the public-description sequence
left open in [chapter three](0202-0301-engram-rounds-and-desktop-client.md).
Its canonical account is here. The [new ledger](0302-0401-commits.tsv) counts
only #302–#401; earlier entries stay in their original ledgers.

## #293–#329: Ownership language, GPL text, and the rest of the v0.4 presentation

**September 20, 21:11–September 27, 17:39.** The previous pass's final edits
belong to the same public-facing sequence as the next day's copy and layout
changes. #293–#294 broaden the README's description to training arbitrarily
large LLMs with volunteered compute. `243491e` (#295) fills the previously
blank `docs/ARCHITECTURE.md`; #296 formats it and #297 adds an audit/safety
assertion. It describes a central coordinator and a PyTorch client, explicitly
identifying the server source as closed for security reasons. This explains
its absence in contemporary documentation; it does not supply or validate
that server.

`80f0e11` (#298) changes only the license heading from MIT to GPL while
retaining the MIT body. `89da6c8` (#299) replaces that inconsistent file with
the 674-line GNU GPL version 3 text. README and website still advertise MIT,
both at the earlier #301 stopping point and at this pass's final #401 snapshot.
These are recorded text states, without a legal interpretation.

#300–#314 repeatedly reshape the site's introduction: collaborative training,
then AI without datacenters, then ownership by everyone. #301 also removes
running one's own coordinator from a feature paragraph. Punctuation, spacing,
and spelling corrections accompany the changes. #302 relabels contributed
tokens as processed tokens and changes the trust paragraph to claim peer
cross-validation of updates. #308/#314 rename the protocol view, and #312
replaces technical gradient language with a simpler description of local
training, submission, and aggregation. The absolute safety assertions,
zero-dollar aim, Qwen3.8 comparison, and peer-validation description remain
presentation claims. No corresponding coordinator or validation implementation
enters the tree.

`f044adf` (#315), despite its generic upload subject, adds only the 648,319-byte
`docs/test.png`. #316 uses it in place of `greet.png`; #317 changes its alt text
and corner radius. The binary was identified by object and size, not visually
inspected, so its depicted content is not characterized here.

The GUI dependency question from chapter three gets a partial answer.
#318–#321 add `pywebview` to default, CUDA, and ROCm requirements, but the
DirectML list receives the literal misspelling **`pywebvuew`**. That spelling
persists through #401. CUDA requirements gain a `cu130` extra index; ROCm
requirements gain explicit ROCm/PyPI indexes. These files are installation
instructions, not evidence that those combinations installed successfully.

#322–#325 add and repeatedly restyle/reorder a Hugging Face model link beside
the install action. `5d7fcf7` (#326) substantially expands the site's compact
CSS into multiline rules while adding actual responsive handling: safe-area
padding, flexible grids and type, wrapping, smaller-screen table priorities,
and revised mobile spacing. #327 changes header sizing and button treatment.
`9afe0b4` (#328) adds focus outlines, 44px menu controls, fluid header values,
and a hidden header measurement copy. JavaScript compares that copy with the
available width and switches to hamburger navigation on overflow, including
after resize, font loading, and `ResizeObserver` notifications. #329 stacks
the hero actions when their own container becomes narrow. These are source
changes; the page was not rendered to establish their visual result.

## #330–#345: A temporary CLI replacement, then training previews and graph repairs

**October 3, 20:19–October 4, 00:15.** `b86500b` (#330) replaces the desktop
`client.py` with a modified version of the existing command-line worker.
It adds SIGINT/SIGTERM stop-event handling, interruptible waits, skipping upload
after a user stop, and explicit round-result logging. It does not change
`client_nogui.py`. `ad75068` (#331) then restores **#329's entire tree exactly**.
Thus that command-line replacement is a temporary snapshot, not a lasting
migration or a CLI feature delivered to the separate CLI file.

`8934024` (#332) resumes work on the GUI. Main training now loops until its
time deadline rather than stopping at the estimated micro-step count; the
displayed target is still an estimate. A user Stop skips submission. A
128 KiB generator reports upload progress, but the complete binary delta and
gzip result are still built in memory first. The round loop logs retries and
starts another cycle after a ten-second wait. Its header says v0.5.

`6b5c7db` (#333) adds a model-head hook and a preview of the five highest
probabilities every 30 micro-steps, initially displaying token IDs. It also
sanitizes displayed scalar values and edits the translations. The hook's
captured logits are a temporary implementation: `b67bda8` (#338) replaces it
with explicit preview extraction from selected hidden states during forward.
Up to six examples combine short contexts, target tokens, top predictions,
probabilities, and match flags. They are examples from training batches,
not an independent evaluation set or a conversational generation feature.

#334–#337 add `sentencepiece` and `tiktoken` to all four dependency lists and
`transformers` to the hardware lists. #338 actually uses `AutoTokenizer` in a
background loader, trying Qwen2.5 repositories and then Crowd-v1, with a
vocabulary-length check and token-ID fallback. This introduces readable
preview decoding; a length check alone does not establish that every token
mapping matches the dataset. No tokenizer artifacts were fetched during review.

#338 also restructures round cleanup, permits cancellation while yielding an
upload, adds loss-history handling, and reduces the interface to English.
`a577b47` (#340) briefly replaces Python-to-JavaScript event pushes with a
locked metrics store polled by the page every 300ms, alongside a more decorated
interface and time-left display. `65c2b3f` (#342) removes that store and restores
event pushes with JSON sanitization, a simpler interface, five languages,
text prediction rows, and a two-column dashboard above 800px. These are
successive implementations, not simultaneous mechanisms.

`da88f73` (#343) gives the graph a fixed-height container, uses opacity rather
than removing its canvas from layout, guards numerical updates, and requests
redraws when dimensions become available. It also enables a preview on the
first batch and changes the interval from 18 to four micro-steps. #344/#345
settle the interval at ten after briefly trying fifteen. No browser or desktop
window was run, so the commits' assertions that the graph is fixed are not
treated as runtime results.

Internal GUI headers briefly say v1.0 and v1.2 (#333/#338), then return to
v0.5 (#340); README #339 and website #341 announce v0.5. These labels do not
establish separate externally deployed releases. The original GUI/CLI
`localSteps` distinction also remains: GUI micro-steps versus CLI optimizer
updates, including their calibration work.

## #346–#357: Reachability display, endpoint churn, and a system notice

**October 4, 11:20–15:36.** `4b9ef2e` (#346) adds a site health indicator
that requests the direct coordinator's `/api/stats` every 30 seconds,
independently of the HF-first statistics feed. It tracks latency and failure
counts and supports a tap-revealed tooltip. The first success can mark it
online; subsequent transitions use consecutive observations. This measures
an HTTP response in the page's code, not the health of every training component.

#347 announces HTTPS in README. #348 changes the website API base from
`http://api.crowdgpt.net:5006` to `https://app.crowdgpt.net`; #349 changes all
three GUI defaults and #351 changes the CLI default. **#350 has exactly its
parent's tree**, despite its newline-fix subject. #354/#355 return the clients
to the old HTTP address, then #356/#357 move them to
`https://server.crowdgpt.net`. The website catches up in #364, including the
health tooltip and footer. This is a recorded configuration sequence, not a
verified account of service cutovers or TLS availability.

#352 creates `docs/motd.txt` with a three-line v0.5 announcement.
`5429f61` (#353) fetches it from raw GitHub into a dismissible GUI notice,
using text content rather than inserting fetched HTML. It also supplies
time-left estimates during calibration after enough timing information exists.
#365 later restricts the notice to once per UTC calendar day through local
storage. Neither notice source nor coordinator was contacted here.

## #358–#370, excluding #365: Installers become installed desktop applications

**October 4, 16:21–17:43.** `1700910` (#358) and `e1ffd55` (#359) replace
much of the Unix and Windows installers. They expose backend/directory/no-launch
options, bootstrap missing Python through uv, acquire Git, clone or reuse the
repository, choose hardware-specific PyTorch indexes, then install the default
requirements with torch lines removed. Hardware selection now includes Apple
MPS, Intel XPU, Windows DirectML, CUDA driver branches, and Linux ROCm paths.
The wheel indexes and driver thresholds are source policy, not a tested
compatibility matrix. #360–#363 add `safetensors` to all requirements lists.

#364 makes one-line installer commands the website's main onboarding route,
with a manual-install link, scoped OS-tab behavior, and more backend explanation.
Some copy overstates the script: opening the GUI is not automatically starting
training, and the assertion that every default PyPI torch wheel is CPU-only
is not established by this repository review. Later #387 changes the stated
disk requirement from about 4 GB to 6 GB and describes launching the app more
accurately. These figures remain documentation estimates.

`6836694` (#367) adds per-user Unix app locations, a `crowdgpt` command,
Linux desktop/icon entries, a macOS app bundle, and generated uninstallers.
It creates a build environment, copies source, moves that environment into the
installed location, and rewrites small text files containing the old path.
It tries system GTK bindings, then PyQt6/WebEngine and PyQt5 fallbacks.
This addresses more of pywebview setup than a requirements entry alone;
it does not prove that a working GUI backend was found.

`8ef5af3` (#368), whose subject says only “Hello” to “Goodbye,” performs the
Windows counterpart: source copying, environment relocation, command/VBS
launchers, user PATH changes, Start Menu shortcut, Add/Remove Programs entry,
and an uninstaller. It also checks registry locations for WebView2 and warns
when missing. #369 advertises easy installation; #366 aligns the README
version badge with v0.5. #370 adds `docs/version.txt` containing `0.5`, preparing
the next client-update sequence. The relocation approach is revised later
in #398/#400, so this is an intermediate installer design.

## #365 and #371: HF weights and a chunked submission contract

**October 4, 16:53 and 18:07.** `e63f9d9` (#365) changes the GUI's model
acquisition route. It first requests `/fl/task?format=bf16&skip_weights=true`,
accepting JSON or the older length-prefixed metadata. When metadata advertises
Hugging Face weights, it downloads separate `model_bf16.safetensors` and
`engram_bf16.safetensors`, using provided URLs/revision or defaults. Downloads
go to revision-keyed cache files through `.part` files and atomic replacement.
It validates available byte lengths and the loaded tensor's element count,
accepting `weights`, `flat`, or a sole tensor key. It falls back to the
coordinator binary stream when HF loading fails or is not advertised.

This is a new direct-weight path, distinct from the earlier HF bootstrap
removed in #238. It makes some previously aspirational website prose correspond
to client source. Cache reuse still checks size rather than content identity;
`main` is allowed as a revision, and there is no local global-step match check.
Neither the metadata contract nor actual remote files were verified.

Submission gains `/fl/submit/init`, `/fl/submit/chunk`, and
`/fl/submit/finalize`. Init supplies metadata, compressed length, chunk size,
chunk count, and SHA-256; each chunk includes its own hash. The initial chunk
size is 64 MiB, with retries and halving toward 8 MiB after a 413 response.
Compressed payloads up to 80 MiB can still use direct `/fl/submit`, with chunked
fallback in selected failure cases. The GUI retains the complete compressed
payload in memory; network chunking is not disk streaming. Its base update
remains dense BF16, with at most the largest 10% of Engram rows by delta norm.
The coordinator implementation of these endpoints is absent.

`e274fba` (#371) brings the protocol to the **2,368-line CLI**, with additional
memory changes. Its coordinator fallback writes the binary weights to a
temporary file before conversion. It computes base deltas parameter by
parameter, scores Engram row deltas in 8,192-row slices, writes gzip payloads
to disk, hashes the file, and reads bounded pieces for chunk submission.
Small direct submissions still read their complete compressed file into memory.
It releases optimizers/model references before upload and deletes temporary
payloads afterward; revision-cached HF files remain.

The CLI also restores XPU selection, adds Apple memory estimation, optional
registration email and `HF_TOKEN` support for weight GETs, and exposes
`--no-hf-weights`, `--chunk-size-mb`, and `--max-direct-mb`. OOM retries now
raise when batch size or accumulation is already one rather than retrying
that same setting indefinitely. Dataset-pause budgeting counts estimated
micro-steps, not only optimizer steps. The model architecture is unchanged;
these are acquisition, transport, memory, and control-flow changes. Neither
training stability nor peak memory was measured.

## #372–#376: Self-updating clients, with a broken upload repaired immediately

**October 4, 18:10–18:13.** `4455a14` (#372) introduces GUI self-update helpers:
compare `docs/version.txt` with `CLIENT_VERSION`, fetch the newer client source,
compile-check it, require a matching literal version declaration, write a backup
and temporary replacement, then atomically replace the running file. It also
changes GUI gzip compression from level two to six and makes its visible
version a substitution token.

That commit ends inside `log.warning(f"Emit failed for` and removes the rest
of the API/startup tail. A source-only Python compilation confirms a syntax
error at line 2567. `0527904` (#373), about a minute later, repairs the string,
restores the tail, and wires update checks before UI creation and between
rounds. Describing #372 alone as a working updater would miss this essential
follow-up.

`d55f704` (#374) adds corresponding CLI startup/between-round checks and a
`--no-update` switch. #375 removes the CLI's long introductory docstring;
#376 shortens the GUI's. Both clients still declare **0.5** at #401, matching
the version file. These are source-replacement mechanisms with syntax/version
checks, not signed package updates or dependency updates. Restart uses the
same interpreter and command-line arguments; GUI authentication is held in
memory and is not explicitly restored by the new process. No update was
downloaded, applied, or executed during review.

## #377–#391: Onboarding catches up; data production stays external

**October 4, 19:46–October 5, 23:04.** #377/#378 replace stale
`python crowdgpt.py` shortcuts in `docs/easy_install.md` with downloads of the
actual Unix/Windows installers. #379/#384 relabel manual README instructions
as installation, then legacy installation. #389–#391 put the one-line commands
in README and mark the older path deprecated. The site's manual-install link
still targets `#manual-installation`, which is not the resulting README heading.

#380–#383 remove the data guide's GPT-2/`uint16` tokenization script and replace
submission instructions with a pull request to the external
`CrowdGPT-Pending` dataset, where the text is promised later tokenization and
merging. The guide's retained format bullets still describe GPT-2/`uint16`
and one-MB files beside the earlier 10-MB/2048-token introduction; the clients
read `uint32`. Removing the obsolete script does not finish reconciling those
format descriptions, and no dataset-production pipeline enters the tree.

#385 fixes architecture-document spelling while retaining its closed-server
statement and safety assertion. #386 adjusts site notes and health-indicator
alignment; #387/#388 shorten installation explanations. These are documentation
and presentation follow-ups, not evidence of new coordinator capabilities.

## #392–#401: Installer compatibility, quoting, and final environment locations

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

## Handoff and verification

Stopped at **#401, `079a1334a520ec19b9d31c45cecef7eb77fcc004`**, authored
**2026-10-10T23:10:28+02:00**. Next is **#402,
`e7bbe62cb8e5eb9c327f001f93f53fe8bd5d7df3`**, `Update install.bat`.
**847 entries remain.** `../c1` is clean and detached at #401; this notes
checkout's HEAD was retained. No commit, push, or publication was made.

**The installer sequence remains open across this boundary.** Follow final-path
copy behavior, pip bootstrap, Windows batch/PowerShell quoting, actual GUI
backend setup, and the version mismatch before choosing a new boundary.
The GUI still changes backend by setting its stop event without launching a
replacement thread; anonymous entry still ignores the visible server field.
GUI and CLI `localSteps` still mean different things. HF cache freshness,
chunk-endpoint compatibility, and restart behavior remain inspection questions.
The final 28-file tree contains no coordinator, status publisher, dataset
production pipeline, or tests. MIT presentation still disagrees with the GPLv3
license text; the data guide still disagrees with the reader format.

Verification checked the source-log SHA-256/count and checkpoint positions,
existing ledger prefix, all 100 commit objects/metadata/actual parents, and
**exactly 100 ordered checkout records in the reflog, #302–#401**. There were
**zero context checkouts**; earlier source was read with `git show`. Git objects
confirm #329/#331's identical trees and the two empty entries, #350/#401.
All four ledgers cover exactly #1–#401 once each. Metadata, paths, narrative
groups, SHA references, local note links/heading anchors, JSON/TSV readability,
and checkpoint arithmetic were checked.

All 24 changed Python-file snapshots received compilation-only checks using
the available local Python: only #372 fails, and #373 repairs it. Bash syntax
checks passed for #358, #367, #400, and #401. These checks neither import the
historical clients nor establish compatibility with their advertised Python
versions. No historical application, installer, updater, training job, browser,
desktop window, coordinator, or remote HF/GitHub artifact was run/contacted.
No packages were installed; binary image appearance was not reviewed. Runtime
correctness, deployment, measured memory/performance, and successful training
or transport remain unverified.
