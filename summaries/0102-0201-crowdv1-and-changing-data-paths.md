# Crowd-v1, the public guide, and changing data paths

This pass reviews **100 new entries, #102–#201**, from August 21, 17:38 to
August 24, 23:01, 2026. All recorded author dates use **`+02:00`**, and all
100 entries are authored by Vxtzq. The order is the reversed commit-record
order in `log.txt`, not a date sort. Each new SHA was checked out individually
in `../c1`, in batches of 10–15, and compared with its actual parent.

The first account below deliberately starts at **#101**, the previous pass's
last entry: the website upload was the beginning of a rollout, not a completed
milestone at that stopping point. Its canonical account now lives here. The
[new ledger](0102-0201-commits.tsv) contains only #102–#201; #101 remains counted
once in the [first ledger](001-0101-commits.tsv).

## #101–#118: The website upload becomes a docs-hosted public face

**August 21, 17:36–August 22, 00:16.** The initial upload, `eabcf92` (#101),
adds a complete 545-line static page at `res/index.html` and two SVG logos.
Embedded CSS and JavaScript provide responsive layouts, a persistent light/dark
toggle, matching logos, scroll reveals, and animated counters. The headline is
“Every device. One AI.”; the terminal quickstart and documentation links invite
people to contribute compute. There is no package/build setup or Python change.

The next upload, `8bf268c` (#105), copies all three files into `docs/` **without
changing their blobs**. Entries #111–#113 then delete the `res/` originals.
This copy/delete sequence relocates the previous pass's website upload; it does
not introduce an independently developed site. In between, `4de17f6` (#106) creates
`docs/CNAME` containing `crowdgpt.net`, #107 deletes it, and `3912b06` (#109)
recreates it as `www.crowdgpt.net`. This is evidence of hosting configuration,
not proof of a deployment date or successful domain setup.

The badge work also continues immediately from the preceding chapter.
`6a58dce` (#102) repairs the Shields URL encoding and image markup in the README.
`82e48e0` (#103) resets the committed token message from `1000` to `0`; #104
briefly changes `schemaVersion` to 2, and `6e50098` (#108) restores 1. No counter
updater appears. The final badge value in this pass is still a checked-in zero.

`2ad6956` (#110) creates `docs/ARCHITECTURE.md`, resolving the absent path, but
the file contains only a newline. It supplies no architecture explanation.
The page's “Read the paper” link therefore acquires a target without acquiring
a paper. This distinction remains true at #201.

The remaining edits add theme-specific favicon links (#114), change the title
to “The 0$ AI.” (#115), refine the pitch and terminal username (#116), and remove
some small headings (#117). #114 defines an `updateFavicon` helper without
wiring it into the theme toggle. `a23cd45` (#118) replaces the literal build and
“network healthy” footer with informal copy.

The initial billion-parameter counter, RTX 4090/shard example, zero-datacenter
counter, and health footer are static presentation values. The original page
does not request training telemetry, and its `crowdgpt.py` launch command names
a file absent from the tree. Later commits begin addressing these gaps; they
should not be projected backward onto this first upload.

## #119–#139: From a demonstration leaderboard to a public guide

**August 22, 01:07–17:51.** `d9ff433` (#119) adds 809 lines to `docs/index.html`.
The first leaderboard has a three-person podium, searchable contributor table,
trust scores, period controls, and a 30-second refresh. It requests
`http://localhost:3000/api/leaderboard`, but an unreachable **or empty** response
falls back to 24 invented contributors. A demonstration UUID identifies “YOU.”
Month/week totals are simulated by multiplying all-time values by 0.3/0.08;
compute hours are estimated from training steps. The “network live” wording
does not establish that any of those people or totals came from a live service.

`ee22ed5` (#124) reorganizes the page into separate home and leaderboard views.
It removes the mock records, country display, and hours estimate, replacing the
latter with steps. The period multipliers remain at this snapshot. This is a
follow-up to the leaderboard introduction, not a separate network milestone.

The larger change is `1bc5998` (#125): a 1,758-line replacement organized around
six views—home, install, protocol, status, contributors, and contact. It replaces
the podium/search/period presentation with a top-ten table and introduces real
request code for `https://api.crowdgpt.net/api/stats` and `/api/leaderboard`.
Stats refresh every 15 seconds, leaderboard every 30; usernames are escaped
before insertion. Failure/empty handling replaces invented contributor data.
The initial `500M` model label is still literal until a response overrides it.
`52f926b` (#126), despite its missing-newline subject, has **exactly its parent's
tree** and changes no file.

The protocol view is the first substantial architecture explanation committed
in this sequence, even though the standalone Markdown architecture file is
still blank. It describes a central coordinator, local optimization and delta
submission, sequential aggregation, norm/size checks, optional accounts, LoRA,
compressed weights, and checkpoints. These are **contemporary documentation
claims**. At #125 the only executable remains the early eight-layer client;
there is no coordinator source, account implementation, MPS path, LoRA adapter,
or FP8 path in the tree. For example, the page initially calls the coordinator
FastAPI; #127 changes that description to a small Python application. Neither
wording establishes what server was running elsewhere.

The README edits #120–#123 belong with this effort: remove the ASCII diagram,
repair an initially placeholder architecture URL, and clarify optional accounts.
The standalone architecture target remains blank throughout these edits.

`1041c5d` (#127) and `93c1a68` (#130) then revise the site's presentation around
system fonts, italic Fraunces headings, system light/dark colors, a two-column
home page, larger text, and terminal examples. #130 connects both the logo and
favicon to system-theme changes, adds clipboard failure feedback and five-second
request timeouts, and stops polling after repeated failures using shared API
state. These are source changes, not browser-verified behavior.

The page references `docs/greet.png` at #127; #128 supplies it, and #131, #132,
and #138 replace its binary contents. Entries #129 and #133–#137 adjust image
placement, corners/outlines, and footer/offline copy. The outline experiment
at #134 is reversed by #135. Their visual results were not inspected.

Finally, `8746ca6` (#139) changes the manual launch command and protocol filename
from `crowdgpt.py` to `client.py`. This answers part of the prior pass's launch
question. It does not yet repair the separate shortcut-install guide or README.

## #140–#142: The advertised license gets a file

**August 22, 18:48–18:49.** `518beb0` adds the 21-line MIT text, with 2026 Vxtzq
copyright, as `LISCENCE`. `393bb59` corrects it to `LICENCE`; `20767ec` changes
it to `LICENSE`. Both renames preserve the exact blob. This is one addition and
two filename corrections, making the previously advertised license text present
in the repository. It is not a change to the training implementation.

## #143–#160: Terminal and chart experiments, then a trust explanation

**August 22, 18:51–21:01.** `de28a97` (#143) rewrites the site's static terminal
example around the earlier client's dashboard: quick mode, batch eight, eight
layers, a loss value, throughput, and delta upload. Entries #144–#148 refine its
colors, English labels, image corners, and duplicate markup. These examples
remain literal HTML, including the claimed successful contribution.

`d15b5c1` (#149) replaces the coordinator-log illustration with example JSON
from a `curl` command. That example contains step 1284, 247 contributors, and
billions of tokens; it is not a captured API response. #150 adds chart styles,
#151 removes the JSON example but briefly leaves `.hero-terminal` as visible
text, and #152 removes that text. `44563f4` (#153) adds a fixed SVG loss curve
and literal loss/norm/step numbers. There is no history-fetching chart code.

The `infos.jpg` uploads/deletions (#154–#158) are a short asset experiment:
two different JPEG blobs appear, the second is renamed unchanged from
`infos (2).jpg`, and both are gone by #158. That last tree equals #153's tree.
These images were not visually reviewed, and the intervening HTML does not
establish a use for them.

`10a86b0` (#159) removes the fixed chart and introduces a trust explanation and
contribution call to action. It asserts server-side numeric validation and
immunity to attacks. Record this as site copy: there is still no server source
with which to substantiate those assurances. The same edit lowers the stated
Python/storage requirements to 3.8/~2GB. `18d05c9` (#160) is another commit with
no tree change. The sequence is a changing public explanation, not evidence of
measured loss improvement or a newly audited security system.

## #161–#167: Crowd-v1 and a more connected training client

**August 22, 21:10–August 23, 19:05.** After many website commits,
`9cdbcf3` (#161) makes the first large client change since the original upload.
Its default model becomes width 1536, 24 layers, 16 query heads/four KV heads,
head dimension 96, and SwiGLU hidden size 2560. The vocabulary remains 50,257
and maximum sequence length 64. Counting the declared tied embedding, linear
weights, and LayerNorm parameters gives **502,018,560 parameters**. That is
source arithmetic, not a loaded-model or training test; the “500M” description
now has corresponding client architecture.

The same commit changes the default coordinator from localhost to
`https://api.crowdgpt.net`, detects an available `nvidia-smi` when PyTorch does
not expose CUDA, and prints install guidance. It adds credentials through CLI
flags or `CROWDGPT_USERNAME`/`CROWDGPT_PASSWORD`, tries login then registration,
and attaches a returned Bearer token to task and submission requests. Failed
authentication falls back to anonymous contribution. The client side of
optional accounts is now present; the server side is still external to the tree.

`866a043` (#162) adds Hugging Face weight bootstrapping from `Vxtzq/Crowd-v1`.
An in-file safetensors reader takes a flat `weights` tensor (or the first tensor),
decodes F32/BF16/F16, and validates its element count against the architecture.
The client caches raw FP32 weights under `checkpoints/`. The first cycle tries
that cache/download route and asks the coordinator for `skip_weights=true` if
successful; failure falls back to coordinator-supplied weights. Later cycles
normally return to coordinator weights, while `--from-hf` requests the HF path
every cycle (the helper can still satisfy it from cache). The dashboard records
the chosen source. No remote weight file or server support was tested.

The data path is initially still the fixed first-megabyte sampler. That changes
in `97f3399` (#166): `StreamingShardDataset` honors coordinator dataset fields
for starting chunk, chunk size, total chunks, and tokens per sample. It reads
sequential samples, requests the next byte range when exhausted, and wraps at
the dataset boundary. This is a concrete change from repeatedly sampling the
same initial region. It does not establish distributed deduplication or
coordinator consensus. #164–#165 fix download-progress rendering; `39228cf`
(#167) has no tree change.

Between those client changes, `3a9a902` (#163) adds OS tabs and one-command
installation to the website, copying the older guide's backend-selection
snippets. They still launch the absent `crowdgpt.py` at this point. The website
advertises DirectML/MPS support; the client's backend choices remain
`auto`, `cuda`, and `cpu`. It also still trains the full model and submits an
FP32 delta with `loraRank: 0`, rather than implementing the site's LoRA/FP8 claims.

## #168–#170: Public API address and hosting credit

**August 23, 20:06–20:35.** `6dfb0b3` changes the website's request base to
`http://api.crowdgpt.net:5006` and credits xevex. The next two edits narrow that
credit to hosting the API. This records a new public address and attribution
in the frontend; it neither adds the coordinator nor proves service availability.
The Python client's HTTPS default does not change with the website address.

## #171–#185: The v0.2 vocabulary and dataset transition

**August 23, 21:30–23:22.** `f72c1e1` (#171) increases the model's rotary-table
maximum sequence length from 64 to 2048. This one-line change expands that
capacity; it does not change the fallback task sequence length of 64 or show
a completed long-context run. #172 updates the website version to v0.2.

`47295d1` (#173) expands the vocabulary from 50,257 to 151,669 and changes the
dataset reader from `uint16` to `uint32`. With the rest of the model unchanged,
the declared parameter count becomes **657,787,392**. The README announcement
at `8b2747c` (#174), formatted by #175–#176 and refined at #181, calls this a
Qwen3.6-tokenizer switch and ~650M, later ~657M, model. The source establishes
the larger vocabulary and wider stored token IDs. No tokenizer implementation
or tokenizer files are added here, so the tokenizer's identity and the remote
dataset contents remain documentation claims.

The integer-width edits need to be read as a sequence. #173 also changes
16-bit weight-decoding buffers to `uint32`. #177 restores those weight buffers
to `uint16`; #178 reverses that repair; #179 changes both dataset and weight
buffers to `uint16`; `e58970b` (#180) restores **only the dataset** to `uint32`.
The final distinction is 32-bit dataset token IDs and 16-bit BF16/FP16 storage.
These are follow-up corrections in one format transition, not four independent
model migrations. The alternating commits restore earlier exact trees/blobs.

#182 revises the README slogan. `de994c0` (#183) repairs the website's two
one-command snippets to launch `client.py`, following the manual correction at
#139. #184 changes the client's fallback dataset URL toward
`fineweb_qwen3.bin.bin`; `d109ab1` (#185) removes the doubled extension. This is
evidence of a new intended data source, not an inspection of that external file.
The separate `docs/DATA.md` and `docs/easy_install.md` remain unchanged.

## #186–#201: Local chunks and CDN status, with an unfinished website rewrite

**August 24, 19:55–23:01.** Two changes proceed together: where the worker gets
training data, and where the public page gets progress information. This group
is **open across the pass boundary**; #201 is not a completed rollout.

The website first changes its home-page model description to 0.6B (#186).
`d1d8173` (#187) introduces a five-number strip with literal values—4,281
participants, 73 active GPUs, 1.82T tokens, a 4.3% loss decline, and 0.004%
personal contribution—and uses those numbers as API-field fallbacks. Those
numbers do not establish actual training activity. `ddfe8aa` (#188) replaces
initial values with dashes and missing API fields with zero, removing the
invented positive fallbacks.

There is also a consequential omission in #187: the install, protocol, status,
contributors, and contact view markup disappears. Literal comments say to
paste the omitted views back. #188 compresses the HTML/CSS and retains a comment
claiming those views remain, but **only `view-home` actually exists**. The nav
still names all six views. At #188 the router can hide home without finding a
replacement, and stats code still references removed status elements. This is
a source-visible incomplete rewrite, not merely cosmetic cleanup. Nothing in
this pass restores those views.

Meanwhile, `0bb3fe8` (#189) replaces HTTP dataset range fetching with local
`chunks/chunk_*.bin` discovery. Files are sorted, interpreted as `uint32`, and
read sequentially from the requested starting index, wrapping through the local
list. A missing collection raises `FileNotFoundError`. #190 temporarily makes
the now-unused dataset URL a directory URL; #191 explicitly passes `chunks_dir`;
`cb49b18` (#192) removes the URL and HTTP retry helper and updates the description
to local shards. #193 is empty. This reverses the previous network-streaming
data acquisition while retaining sequential local sampling. The tree contains
neither chunk files nor a chunk downloader at this stopping point.

`096b281` (#194) changes website global stats to request
`https://huggingface.co/Vxtzq/Crowd-v1/resolve/main/status.json`, with direct
`/api/stats` fallback. It briefly computes personal contribution through
`/auth/me` using an assumed storage token. The source does not include a login
UI, a `status.json` publisher, or evidence of that remote file's contents.
This is the first reference to a CDN status feed in the inspected history;
the README's separate Shields JSON remains a static zero.

That script replacement also removes the view router, theme-asset updater, OS
tab handlers, and terminal-copy function while leaving their markup/styles in
place. #196–#197 remove personal contribution from the main display and fetch
path; #198 changes the strip to four columns. The direct-API fallback still
references the removed contribution element. At `12dd308` (#201), the home
connection-status line and its updates are removed too. The remaining homepage
requests data, but these diffs do not establish a fully restored site or working
navigation. No browser runtime check was performed.

On the worker side, `1e6028b` (#195) separates model/dataset repository constants
without implementing dataset downloads. It also accidentally drops `parser.`
from the sequence-length argument declaration; `7116b79` (#200) restores it.
`f2e1cf3` (#199) finally repairs both README launch examples to `python client.py`.
The older shortcut guide still uses `crowdgpt.py`, so onboarding is only partly
reconciled at the end of this pass.

## Handoff and evidence

The last reviewed entry is **#201,
`12dd3087b8f7c16b8a18a1dc06a60010fe0757cb`**, dated
**2026-08-24T23:01:23+02:00**. The next entry is **#202,
`d066b87b9064aa2ee4713e81af00be564dfcd9b8`**, `Update client.py`.
There are **1,047 entries remaining**. `../c1` is clean and detached at #201;
the notes checkout stays in `c3` and no commit or push was made.

The original questions now have partial answers: a substantive protocol account
appears inside HTML, credentials gain a client implementation, model scale
changes, and several launch examples are repaired. The standalone architecture
file remains blank, the installer guide remains stale, CPU/CUDA are still the
only explicit client backends, and no coordinator source has appeared. The last
tree has 19 files, including `LICENSE`, the docs-hosted page/assets, and the
local-data client, but no tests, tokenizer files, data chunks, or status publisher.

**Continue the final group before choosing a new narrative boundary.** Does
the worker regain automatic data acquisition, and how are chunks/tokenization
provisioned? Are the removed website views and interaction handlers restored?
Does a status publisher or coordinator enter the repository? Is HF/cache model
versioning made explicit as architecture and vocabulary change? These are open
questions, not claims about what the next commit implements.

Verification for this pass checked the log's SHA-256 and all checkpoint
positions, the existing ledger prefix, and all 100 new commit objects/parents.
The new range is a linear chain, so each actual parent also happens to be the
preceding file-order entry. The reflog confirms **exactly #102–#201 in order**,
with no additional context checkouts. Earlier source was reread with `git show`.

Git objects verify the three identical website copies; both license renames;
the JPEG rename; restoration of the pre-JPEG tree at #158; and the four
empty-tree-change entries **#126, #160, #167, #193**. All ledgers together,
narrative SHA references, summary-group coverage, local note links, and final
checkpoint arithmetic were checked. The application was not run, old packages
were not installed, and no live API, Hugging Face file, training job, or browser
was contacted. Binary images were tracked by paths/sizes/blob identity without
visual inspection. Parameter counts above are calculations from source shapes.
