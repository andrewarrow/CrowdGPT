# CrowdGPT's first client and public face

This chapter follows entries **#1–#101** of `log.txt`, read from the bottom up:
August 18–21, 2026. Numbers refer to that traversal order, including small and
empty commits. Dates and times below use the commits' recorded `+02:00` offset.
The initial commit was already checked out; entries #2–#101 were then checked
out individually in `../c1` and inspected in small batches.

## #1–#4: A name and an image before the code

**August 18, 22:31–22:32.** `da9db6f` starts with a one-line `README.md`:
`# CrowdGPT`. `d52cb68` uploads `crowdgpt.png`. The next two commits,
`1976fb8` and `0599566`, replace the heading with an image reference, first
incomplete and then pointing to the uploaded file.

There is no application in these four snapshots. The repository begins with
its identity; the training client arrives the following morning.

## #5: The first training client arrives almost fully formed

**August 19, 08:40 — `ad90c31` (`Create client.py`).** This deserves its own
summary: a single commit adds all 423 lines of the first executable source file.
The tree now contains the README, an image, and `client.py`. There is no
incremental construction of this implementation visible before its upload.

The program defines an eight-layer PyTorch language model called `SotaGPT`,
with width 768, 12 query heads, four key/value heads, a 50,257-token vocabulary,
and a maximum sequence length of 64. It includes rotary position embeddings,
grouped-query attention, SwiGLU layers, and tied embedding/output weights.

Its contribution cycle already contains the core training workflow:

1. Request a task and model weights from the coordinator's `/fl/task` endpoint.
   Decode a length-prefixed JSON header followed by compressed BF16/FP16 weights.
2. Fetch a byte range from a tokenized TinyStories dataset on Hugging Face and
   sample next-token-prediction batches.
3. Train locally with AdamW and gradient clipping, showing progress, loss, and
   tokens per second in a Rich terminal table.
4. Subtract the received weights from the trained weights and gzip the FP32
   delta with task metadata for `/fl/submit`.
5. Repeat contribution cycles, or finish after one successful cycle with
   `--single`.

The client detects CUDA or falls back to CPU, estimates a memory budget, and
chooses a batch size when one is not supplied. Its tuning routine selects full
pretraining across all eight layers; the LoRA-related variable names do not
establish a working LoRA training path. Command-line controls cover the server,
backend, batch size, sequence length, step count, precision, and learning rate.
The default server is still `http://127.0.0.1:3000`.

**What this establishes:** the repository's first implementation is a worker
that receives a common model, does local optimization, and submits a weight
delta. Its protocol depends on a coordinator, but this commit does not include
the coordinator's source. The decentralized/swarm terminology in the banner
should not be mistaken for evidence of a peer-to-peer implementation here.

**Limits visible in the snapshot:** the shard object accepts offsets, but the
contribution function constructs it with offset zero and a fixed 1 MiB request.
Only CPU and CUDA are exposed as backends. A calculated task-derived seed is
unused by the training loop. These are observations from the code, not runtime
test results or explanations of the author's intent.

## #6–#36: Making the repository recognizable and runnable

**August 19, 08:40–09:21.** These 31 commits form one presentation and
onboarding sequence; none changes the Python client.

The README switches to a centered HTML image in `4b89317` (#6). The brief
heading “The open-source LLM torrent” appears in `ac1f840` (#10), then disappears
in `b06d8a5` (#15). Numerous intervening commits delete and upload the banner
again. Some reuploads restore the exact previous blob; these should not be
presented as separate product milestones. The asset ends this sequence named
`logo.png` (#26, `7f77412`), with the README adjusted in #27 (`3150446`).

The first install/run headings appear at #16 (`48720dd`). Actual commands arrive
at #28 (`5cebbfa`): `pip install -r requirements.txt` and `python client.py`.
Entries #29–#35 work through Markdown spacing and code-fence fixes. Finally,
#36 (`95cfa23`) splits installation guidance into NVIDIA CUDA, AMD ROCm,
DirectML-compatible GPUs, and CPU.

This is the first visible effort to turn a code upload into something another
person can use. At #36, however, those four referenced requirements files have
not yet been committed. The next four commits supply them.

## #37–#54: Dependency lists and a shortcut installation guide

**August 19, 09:26–09:34.** Four consecutive commits add the dependency files:
`b3267e1` (#37, CPU/default), `7fcb678` (#38, CUDA), `9009f5d` (#39, ROCm),
and `ad36ac7` (#40, DirectML). The common packages are PyTorch, NumPy, Requests,
Rich, and psutil. The CUDA and ROCm files contain comments with wheel-index
instructions; the DirectML list additionally installs `torch-directml`.

These commits document intended hardware coverage. They do not change backend
selection in `client.py`, which still exposes only `auto`, `cuda`, and `cpu`.
ROCm may use PyTorch's CUDA-facing API, but DirectML is not wired into this
client. The presence of a dependency file alone does not prove backend support.

The README gains a clone command at #41 (`16c9b0d`). Entries #42–#45 move the
logo into `res/` by creating a placeholder, uploading `res/logo.png`, updating the
reference, and removing the root copy. `a8cc51b` (#46) has the same tree as its
parent despite its `Update README.md` message.

The more consequential addition is #48, `c588840`: `easy_install.md` provides
one-command instructions for Linux/macOS and Windows PowerShell. The Unix
snippet chooses a requirements file by checking for NVIDIA or ROCm tools; the
Windows snippet chooses DirectML. Both invoke **`python crowdgpt.py`**, although
the committed executable is **`client.py`**. Record this as an early onboarding
mismatch, rather than describing the shortcut as a verified working installer.

Entries #47 and #49–#54 adjust the README's link and emphasis around this guide.
They are one attempt to make installation help easier to find, not eight
separate features.

## #55–#60: The README becomes a project introduction

**August 19, 09:43–09:58.** `8883958` (#55) and `1d75e05` (#56) replace the
short install page with a fuller public explanation: website and status badges,
the permissionless-training pitch, manual installation, a CLI table, data
contribution links, and an account of coordinator/worker interaction.

This is a significant documentation milestone even though it makes no runtime
changes. The README describes coordinate-wise median aggregation, Byzantine
fault tolerance, MPS and DirectML detection, and power-of-two constraints. The
checked-in client does not establish all those claims, and no aggregation
server is present. In particular, its CLI only accepts the CPU/CUDA backend
choices described above. The README also adopts the uncommitted filename
`crowdgpt.py` for launch commands.

The next four commits trim the introduction. `5ddafc5` (#57) removes “anarchic”
and the claim that power-of-two sizes ensure consensus; `192e8c3` (#59) removes
the coordinator/consensus walkthrough and some community/footer copy. Treat
the expansion and these immediate edits as one effort to explain the project,
not as an implementation and subsequent removal of consensus machinery.

## #61–#78: Data contribution becomes part of the project

**August 19, 10:02–10:18.** Two related changes connect the client to a
project-specific data effort:

- `c8ec8c6` (#62) changes the fallback dataset URL from
  `Vxtzq/TinyStoriesBIN` to `Vxtzq/CrowdGPT`, keeping the filename
  `tinystories_tokens.bin`. This is the only edit to `client.py` after its
  introduction in this batch. A coordinator-supplied dataset URL can still
  override that fallback.
- `962b142` (#63) replaces the placeholder `DATA.md` with a 105-line guide.
  It describes GPT-2 tokenization into raw `uint16` binary, end-of-text token
  50256, contributor submissions through Hugging Face, and maintainer review of
  source quality. An included Python example converts text files to `dataset.bin`.

The guide initially also supplies a maintainer sharding script.
`3eca990` (#64) removes that entire section two minutes later, retaining the
tokenization/submission guidance and its description of 1 MiB shards. This is
a narrowing of the guide's scope; the commits do not show a new data-processing
service or prove a change in deployed dataset contents.

Entries #65–#71 adjust the README's language and server table, eventually naming
`api.crowdgpt.ai`. They do not change the client's localhost default.
Entries #72–#78 move the two guides into `docs/`: create a placeholder directory
entry, copy both files unchanged, remove the placeholder, and delete the root
copies. `86b1248` (#74) and `0ef2866` (#75) have exactly the same file contents
as the guides they replace. The several create/delete commits are one directory
reorganization, not discarded and independently rewritten documentation.

## #79–#85: A domain and asset transition, with some editing debris

**August 19, 10:26–10:35.** `0ab1bc3` (#79) changes the README's public links
and documented API hostname from `.ai` to `.org`. `48d3609` (#80) uploads
`res/logo_org.png`; #82 (`76566c4`) points the banner at it. The old `res/t`
directory placeholder disappears in #81.

`4b84e91` (#83) then changes some text back toward `.ai` and the old logo.
Its diff also replaces `com` inside unrelated words and hostnames, producing
`aipute`, `superaiputer`, `github.ai`, and `raw.githubusercontent.ai`.
That pattern looks like an overbroad text replacement, but the mechanism is an
inference: the diff records the resulting edits, not how they were made.
`a314333` (#84) is another empty-tree-change commit. `49c148f` (#85) repairs
the GitHub and raw-content hostnames while leaving some garbled prose behind.

Group these as a branding/link revision with follow-up corrections. They do not
show an API migration or a change to the training protocol.

## #86–#94: New banners and a clearer description of the project

**August 21, 12:23–16:08.** After the gap in the recorded commits,
`7394198` (#86) introduces light/dark README banner selection with `<picture>`
and makes the banner link target `crowdgpt.net`. `1c1aa71` (#87) supplies the
two PNGs, and #88 removes the original logo. Some other links still say `.org`
until the later README rewrite.

`eceaa04` (#89) repairs the main description to “BitTorrent-style compute
framework,” also fixing two of the corrupted words. `85b7faf` (#90) changes
the fault-tolerance claim from coordinate-wise median aggregation to
cross-client verification. That is a change in the explanation, with no
corresponding implementation in this batch.

Entries #91–#94 move and refine the slogan from “The best ChatGPT 0$ can buy”
to “The best ChatGPT 0$ can train. No datacenters at all.” These belong with
the banner and positioning work rather than separate technical milestones.

## #95–#100: A simpler README and an experiment in showing progress

**August 21, 16:29–16:41.** `42f3241` (#95) is substantial enough to anchor
this group. It rewrites the README around a more direct description:
distributed LLM training using volunteered compute. An ASCII diagram shows a
coordinator, three GPU workers, and a shared model. Installation and CLI
instructions become more compact, links consistently use `crowdgpt.net`, and
the earlier slogans and fault-tolerance bullets give way to the new explanation.

Alongside that rewrite is the first attempt to show network progress in the
README. The sequence is useful to preserve as one small design experiment:

1. #95 references a remote `/api/status-image`; a hidden comment contains example
   token/worker counts. Those example numbers are not measured network activity.
2. `09531dd` (#96) replaces the image with inline JavaScript fetching
   `res/tokens.txt`, including a hardcoded fallback of 1000. That text file is
   absent from this snapshot.
3. `004b2a1` (#97) removes the script and panel.
4. `93e6364` (#98) adds `res/tokens.json` in the Shields endpoint format, with
   the static message `1000`; `268200c` (#99) embeds a badge that reads it.
5. `2cb907f` (#100) moves the badge into the existing badge row and removes the
   separate Network Status section.

The final artifact is a checked-in counter value exposed as a badge. This
batch has no updater or evidence that 1000 is an independently verified total.
The README's `crowdgpt.py` commands and its architecture-document links also
still point to files absent from the tree.

## #101: A standalone public website appears

**August 21, 17:36 — `eabcf92` (`Add files via upload`).** This is the second
large source addition and gets its own summary. The generic commit message
hides 639 new lines across three files: a 545-line `res/index.html` and black
and white SVG logos. No Python source changes.

The HTML is a complete static landing page with embedded CSS and JavaScript.
Its headline is “Every device. One AI.” It introduces the project, explains
reasons to contribute, provides a terminal-style quickstart, and links to the
repository and documentation. The branding is now `CrowdGPT.net`, with a
`v0.1-beta` label.

There is real presentation behavior here: a light/dark toggle persisted in
local storage, matching logo changes, scroll-triggered reveals, animated
counters, and responsive layouts. The page references Google Fonts but has no
package/build setup in this commit.

**Separate the presentation from evidence of a running network.** The “1B+”
parameter counter, zero datacenters, 100% open source, infinity scalability,
RTX 4090/shard #1284 terminal output, and “network healthy” footer are literal
values in the HTML. Its JavaScript does not fetch training telemetry. There is
no model change here that establishes a billion-parameter configuration. The
quickstart again uses the absent `crowdgpt.py`, and “Read the paper” points to
the still-absent `docs/ARCHITECTURE.md`.

This is the repository's first committed standalone website source. Its
presence does not establish when or whether that site was deployed.

## Where this first chapter leaves the project

The visible arc is a name and image, a substantial client upload, and then a
concerted effort to recruit contributors through installation guidance, data
instructions, clearer explanations, and a public website. All 101 entries in
this chapter are authored by Vxtzq. Apart from the fallback dataset URL, the
Python client remains the implementation uploaded at #5.

At `eabcf92`, the tree contains 15 files: the README, `client.py`, four
requirements files, two guides under `docs/`, the HTML page, five logo assets,
and `res/tokens.json`. There is no committed coordinator, test suite, LICENSE
file, `crowdgpt.py`, or architecture document in this snapshot. References to
those capabilities or documents should be attributed to the contemporary
presentation rather than filled in from the modern repository.

**Questions to carry into the next chapter:** When do the launch instructions
match the executable? When does architecture documentation arrive? When do
additional hardware paths or coordinator implementation become visible? Does
the public counter acquire an automated source? These remain open at this
stopping point.

### Evidence and inspection limits

Each new snapshot was checked out in `../c1`; each commit's file statistics and
text diff were read. The large client and website additions were read in full.
Binary image revisions were identified from paths, sizes, and blob identities;
their visual contents were not reviewed. File moves and empty commits were
checked against Git objects. No historical dependencies were installed, no
training/coordinator services were contacted, and no model-training or browser
runtime checks were performed. These are repository-history notes, not a
certification that the historical programs or public services worked.
