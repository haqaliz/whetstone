# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Whetstone's contract is that a number appears only where something produced it. That applies
here too: this file records what shipped, not what is planned. Nothing is listed under a
released version until it exists in the code.

## [Unreleased]

### Added

- **The night is re-run under a fresh seed** (2027-01-02, `coder-14b-night-003`). `torch-coder-14b-4bit-night-002` returned zero strict `PASS` in 752 draws, and its ledger names the response: *"the response is to raise the number of draws, never to loosen what counts as a win."* `PREREGISTRATION.md` § 10.37 (Type 1) adds one more night of the same measurement — **752 more draws** of the § 10.36 sample (46 private + the public task, `K = 16`, `--probe`-free, five dev ids, held-out document unchanged) on the same base, § 10.31 contract, § 10.32 repair (`R = 2`) and host — as the fresh run **`torch-coder-14b-4bit-night-003`**, seed `20270102`, recorded-on `2027-01-02`. No other input changes. Operator sheet: `docs/planning/coder-14b/night.md`. **No count has been measured under this run**; a zero returns the lever to a human and the § 3 baseline remains unspent.

- **The Qwen2.5-Coder-14B night is a zero: no checkpoint, no candidate** (2027-01-01, `coder-14b-night-result`). `torch-coder-14b-4bit-night-002` (seed `20270101`, § 10.36's 47-task Linux sample: 46 private + the public task, `K = 16`, **752 draws**) completed with **zero strict `PASS`** — `NO_DIFF` 500 (66.5%), `NO_ORACLE` 160 (21.3%), `NOT_APPLIED` 64 (8.5%), `NOT_SOLVED` 22 (2.9%), `UNVERIFIED` 6 (0.8%) — and every control `INTACT` (752/752). No training set (dataset digest `63861735…`, 0 examples), **no checkpoint**, so nothing to gate, card or fuse; the § 3 baseline remains unspent. The first night, `torch-coder-14b-4bit-night-001`, is void (`HarnessNotProven` on 5 tasks, § 10.36). Ledger `docs/planning/coder-14b/evidence/ledger-night-002.json` (SHA-256 `9d63bf91…`, digest `8594f7ba…`).

- **The night sample excludes the five tasks the Linux host cannot pass the control arm on** (2027-01-01, `coder-14b-night-002`). `torch-coder-14b-4bit-night-001` drew all 832 draws of the 52-task corpus and then refused (`HarnessNotProven`): the control arm found the harness broken on **5 of 51 private tasks**, whose own reference patch fails the strict verifier on this Linux host — the two Darwin-only tasks § 10.28 already names (`donor-b-c57246c7841a`, `donor-b-cc7d3f520f1c`), two belay Seatbelt-only tests (`donor-b-d900ada906a3`, `donor-b-ee0841a837c9`) and one contig test that fails on Linux (`donor-a-10476d50e5e8`). The night wrote no ledger, dataset or checkpoint and is void. `PREREGISTRATION.md` § 10.36 (Type 1) pins the night sample as the 51 private + public corpus **minus those five** — **46 private + the public task = 47 tasks × `K = 16` = 752 draws** — on the same base, contract (§ 10.31), repair (§ 10.32, `R = 2`), `K = 16`, held-out document and host, as the fresh run **`torch-coder-14b-4bit-night-002`** (seed `20270101`, recorded-on `2027-01-01`). Operator sheet: `docs/planning/coder-14b/night.md`. **No count has been measured under this night**, the § 3 baseline remains unspent.

- **The Qwen2.5-Coder-14B probe is a GO** (2026-12-31, `coder-14b-go`). `torch-coder-14b-4bit-001` (seed `20261231`) — `Qwen/Qwen2.5-Coder-14B-Instruct` @ `aedcc2d42b622764e023cf882b6652e646b95671` on the rented droplet `test-RAG` (RTX 6000 Ada 48 GB, § 10.35), 4-bit NF4 / bf16 compute, `torch 2.14.1+cu126`, § 10.31 prefill + § 10.32 apply repair — completed the 304-draw near-miss sample: **304/304 draws, `SOLVED` 1** (`donor-a-4731e32044c5`, attempt 12), `NO_DIFF` 254 (83.6%), `NOT_APPLIED` 33 (10.9%), `NOT_SOLVED` 12 (3.9%), `UNVERIFIED` 4 (1.3%). Every control `INTACT`, `check-probe` `PROCEED`. § 10.28's GO rule — at least one strict `PASS` in 304 draws — is met: **a GO** for the night on this base. Ledger `docs/planning/coder-14b/evidence/ledger.json` (SHA-256 `a98d82c3…`, digest `4decbd72…`), finding `docs/planning/coder-14b/finding.md`; non-comparable to the 8B and MPS series, the § 3 baseline remains unspent.

- **The series moves to Qwen2.5-Coder-14B-Instruct at 4-bit** (2026-12-31, `coder-14b`). After `torch-8b-pascal-4bit-006`'s apply-repair probe converted no strict `PASS` (`NOT_APPLIED` 86.5% → 64.1%, `NOT_SOLVED` 10 → 45, 0 `SOLVED`), `PREREGISTRATION.md` § 10.35 (Type 1) pins the next branch named in § 10.32: a code-specialised base — **`Qwen/Qwen2.5-Coder-14B-Instruct`** at immutable revision `aedcc2d42b622764e023cf882b6652e646b95671` (Apache-2.0, 14.77B parameters, `Qwen2ForCausalLM`, six shards, 29.54 GB bf16). The measurement runs on the § 10.34 host class (one 48 GB CUDA card on a rented DigitalOcean GPU droplet, the dated egress waiver extended), `torch 2.14.1+cu126`, **4-bit NF4 / bf16 compute** through the `quantize.json` sidecar, the § 10.31 prefill contract and § 10.32's apply repair (`R = 2`), on § 10.28's sample (18 private near-miss tasks + the public task, `K = 16`, **304 draws**, `--probe 18`, the 12 held-out excluded), fresh run **`torch-coder-14b-4bit-001`**, seed `20261231`, GO iff at least one strict `PASS`. The Mac cannot host it (weights 29.54 GB > 28.1 GB MPS headroom; the 4-bit path was measured unusable on MPS, § 10.22). Operator sheet: `docs/planning/coder-14b/probe.md`. **No count has been measured under this series**, every figure is **non-comparable** to the 8B Pascal series, the MPS series and any bf16 figure, and the § 3 baseline remains unspent.

- **The § 10.32 apply-repair probe is NO-GO** (2026-12-31, `pascal-4bit-10.32`). `torch-8b-pascal-4bit-006` (seed `20261230`) — run on the rented DigitalOcean droplet `RAG-test` (RTX 6000 Ada 48 GB, § 10.34), 4-bit NF4 / bf16 compute, `torch 2.14.1+cu126`, § 10.31 prefill and § 10.32 apply repair (`R = 2`) — completed the 304-draw near-miss sample: **304/304 draws, 0 strict `PASS`, 4 `UNVERIFIED`** (`NOT_APPLIED` 195 / 64.1%, `NO_DIFF` 60 / 19.7%, `NOT_SOLVED` 45 / 14.8%). Every control `INTACT`, `check-probe` `PROCEED`. The apply repair cut `NOT_APPLIED` from the § 10.31 run's 86.5% and lifted `NOT_SOLVED` from 10 to 45, but converted no draw to a strict `PASS`; § 10.28's GO rule is not met. The ledger is `docs/planning/pascal-4bit/evidence/ledger-10.32.json`, the finding section is `docs/planning/pascal-4bit/finding.md`; the droplet was destroyed after the measurement.

- **The measurement moves to a rented DigitalOcean GPU droplet under a recorded egress waiver** (2026-12-30, `do-host`). The free-Colab and Kaggle paths of § 10.33 could not verify — their containers deny the unprivileged user namespaces `bwrap` needs — so the founder directed the same measurement onto a **rented DigitalOcean GPU Droplet, `RAG-test`**: **one NVIDIA RTX 6000 Ada (48 GB, `sm_89`)**, Ubuntu 24.04, region `tor1`, created with `doctl` (the L40S class was unavailable in every region that day; the RTX 6000 Ada is the same 48 GB at the same $1.57/hr). Because the private corpus now sits on the rented droplet, `PREREGISTRATION.md` § 10.34 (Type 1) records the **explicit, dated waiver** of `CLAUDE.md`'s **no data egress** default and of § 10.28's "founder's own host" clause, granted by the founder on **2026-12-30**: the **66 private manifests**, the **two donor repositories as git bundles** and the fetched **weights** live on the founder's own rented droplet for the duration, and the droplet is **destroyed** after the measurement; only the ledger and documents are archived. The fresh run is **`torch-8b-pascal-4bit-006`** (seed `20261230`); the x202 run stopped at 169 of 304 draws and `-005` never wrote a ledger. On one `sm_89` card the 4-bit base needs neither § 10.30's three-GPU layer range nor § 10.29's chunked-SDPA shim — memory-efficient SDPA exists there — while the `quantize.json` sidecar, the **4-bit NF4 / bf16** precision and **`torch 2.14.1+cu126`** are unchanged. The generation contract is § 10.31, the repair is § 10.32 (`R = 2`), and the sample and GO are § 10.28's: 18 private near-miss tasks + the public task, `K = 16`, **304 draws**, `--probe 18`, GO iff at least one strict `PASS`; the 12 held-out are excluded. The operator sheet is `docs/planning/pascal-4bit/droplet.md`. **No count has been measured on this host**, every figure is **non-comparable** to x202, MPS and any bf16 figure, and the § 3 baseline remains unspent.

- **The measurement moves to a free Google Colab T4 under a recorded egress waiver** (2026-11-30, `colab-host`). The founder stopped the x202 run at 169 of 304 draws, with no ledger and no result, and directed that the same measurement continue on the **Google Colab free tier — one T4, 16 GB, `sm_75`** — as the fresh run **`torch-8b-pascal-4bit-005`** (seed `20261130`). Because the private corpus now leaves the machine, `PREREGISTRATION.md` § 10.33 (Type 1) records the **explicit, dated waiver** of `CLAUDE.md`'s **no data egress** default and of § 10.28's "founder's own host" clause, granted by the founder on **2026-11-30**: the **66 private manifests** and the **two donor repositories as git bundles** are uploaded to the founder's own **Google Drive** for the duration, no third party other than Google hosts them, and the manifests, donor bundles and fetched weights are **deleted** from Drive and the Colab session after the measurement. On one `sm_75` card the 4-bit base needs neither § 10.30's three-GPU layer range nor § 10.29's chunked-SDPA shim — memory-efficient SDPA exists there — while the `quantize.json` sidecar and the **4-bit NF4 / bf16** precision are unchanged. The generation contract is § 10.31, the repair is § 10.32 (`R = 2`), and the sample and GO are § 10.28's: 18 private near-miss tasks + the public task, `K = 16`, **304 draws**, `--probe 18`, GO iff at least one strict `PASS`; the 12 held-out are excluded. Sessions last ~12 h and resume the same run id from the Drive-backed run directory; the local workspace is rebuilt each session. The operator sheet is `docs/planning/pascal-4bit/colab.md`. **No count has been measured on this host**, every figure is **non-comparable** to x202, MPS and any bf16 figure, and the § 3 baseline remains unspent.

- **A diff that does not apply triggers the pre-posed repair, named by a finite apply-failure class** (2026-11-27, `apply-repair`). `PREREGISTRATION.md` § 10.32 (Type 1) adds the second repair trigger the § 10.31 probe exposed: `torch-8b-pascal-4bit-003` cut `NO_DIFF` to 30 of 304 (9.9%) but raised `NOT_APPLIED` to **263 of 304 (86.5%)**, and the existing repair fires only after a patch applies and its tests fail. On `NOT_APPLIED`, the score loop now re-asks up to **`R = 2`** times with a repair prompt frozen into the contract before the run: the first-attempt prompt, a fixed apply-repair instruction, and one fixed sentence for the class. The class is read deterministically from `git apply`'s message into a finite vocabulary — `CONTEXT_MISMATCH`, `PATH_MISSING`, `MALFORMED`, and the `UNRECOGNISED` catch-all — and git's free-form stderr is never copied into a prompt, so the freeze poses every class × task prompt and the seal accepts exactly those. The budget is **shared** with the `NOT_SOLVED` repair: a `(candidate, task)` gets at most two repair prompts in total, each is a draw within the same task recorded as `decision="repair"`, and a repaired diff is applied and verified by the same STRICT verifier — nothing is loosened. The prompt digest and `repair_template_sha256` move, so this is a fresh `torch-8b-pascal-4bit-004`; the host, setup, 4-bit NF4 bf16 compute, base, 304-draw sample, `K`, and the GO (at least one strict `PASS`) are § 10.28–§ 10.31 unchanged. The primary observation is the `NOT_APPLIED` share and whether any repaired draw passes; if repaired diffs still fail, the next lever is **Qwen2.5-Coder-14B at 4-bit**, never a looser verifier. Every figure is **non-comparable** to `-003`, `-002` and the MPS series. **No count has been measured under § 10.32**, and the § 3 baseline remains unspent.

- **The generation contract pre-fills the diff block and offers an explicit `NO_DIFF`** (2026-11-25, `diff-prefill`). `PREREGISTRATION.md` § 10.31 (Type 1) changes only what the base is asked for. The rendered prompt keeps its `diff` example but now ends with `Continue the diff inside this block. If you cannot produce a diff, reply exactly NO_DIFF.` and an **open** `diff` fence — no closing fence — so the completion starts inside the block and prose is not an option. `whetstone.bakeoff.patch.extract_patch` reads a body with no opening fence (a closing fence is optional, and trailing prose after it is ignored as before) and treats a stripped `NO_DIFF` as an explicit no-diff with a named reason; prose is still a no-diff and a malformed diff is still a failure with its reason. The prompt hash and extractor digest move, so this measurement is a fresh `torch-8b-pascal-4bit-003`, not a resume. The host, 4-bit NF4 with bf16 compute, the 256-query chunked-SDPA shim, the per-layer spread, the sample (18 private + the public task, `K = 16`, **304 draws**, `--probe 18`) and the GO (at least one strict `PASS`) are unchanged. The previous run, `torch-8b-pascal-4bit-002`, measured **213 `NO_DIFF` of 304 (70%)**, 86 `NOT_APPLIED`, 5 `NOT_SOLVED` and zero `PASS`; that is the baseline the prefilled contract is read against. Every figure is **non-comparable** to that run and to the MPS series. **No count has been measured under the prefilled contract**, and the § 3 baseline remains unspent.

- **The main series moves to x202 at 4-bit NF4, and the provenance records it** (2026-11-23, `pascal-4bit`). `PREREGISTRATION.md` § 10.28 (Type 1) moves the main series to the founder's host **x202** — 3× GTX 1080 8 GB, one GPU, Pascal `sm_61` — on **`torch 2.14.1+cu126`** (same version, Pascal-capable CUDA build), with the base and revision unchanged: `Qwen/Qwen3-8B` at `b968826d9c46dd6066d109eabc6255188de91218`. The base loads **4-bit NF4 with bf16 compute** through the declared `quantize.json` sidecar, a recorded input accepted beside the 15 recorded files; the measured pre-flight is **6.75 new tokens/s** and **6.07 GB VRAM** of 7.92 GiB. `TorchGenerator.provenance()` gains `"quantization"` — `""` without a sidecar, `"nf4/bf16/double"` with it — so a 4-bit run cannot be read as full-precision bf16. The sample is § 10.27's 20 private tasks + the public task **minus the two macOS-only tasks** `donor-b-c57246c7841a` (three `@darwin_only` declared tests) and `donor-b-cc7d3f520f1c` (module-level Darwin skip): **18 private + 1 public = 19 tasks × `K = 16` = 304 draws**, `--probe 18`. `K`, `R`, `R_repair`, the verifier, the gate and the held-out document are unchanged, and the MPS series is **not retired**; every figure is **non-comparable** to it and to a full-precision bf16 CUDA figure. The x202 operator sheet is `docs/planning/pascal-4bit/night-door/runbook.md`. **No probe or night was run: no count, yield, delta or model is claimed**, and the § 3 baseline remains unspent.

- **The Pascal 4-bit near-miss probe is a NO-GO: 304 draws, zero strict `PASS`** (2026-11-25, `pascal-4bit`). `torch-8b-pascal-4bit-002` on x202 completed the § 10.28 sample — 18 private near-miss tasks + the public task, `K = 16`, **304 draws** — with **213 `NO_DIFF`, 86 `NOT_APPLIED`, 5 `NOT_SOLVED` and 0 `SOLVED`** (`solved: 0`, `unverified: 0`). Every control was `INTACT` (16/16 attempts) and `check-probe` returned **`PROCEED`**, so the zero is a measurement of this host and precision, not a harness failure. It is a **NO-GO** under § 10.28 and is **non-comparable** to the MPS series and to any bf16 figure. The sealed ledger is `bd2ff6c318e710593326810edfc80a9ce70ae9bbdfdf5f4ffb7fd39b723a409d`; the record is `docs/planning/pascal-4bit/finding.md`.

- **The diff-prefill contract cuts `NO_DIFF` 7× and still selects no `PASS`** (2026-11-27, `diff-prefill`). `torch-8b-pascal-4bit-003` ran the § 10.31 contract — the prompt ends with an open `diff` fence and a `NO_DIFF` sentinel — on the same 304-draw sample: **`NO_DIFF` 213 → 30 (70.1% → 9.9%)**, **`NOT_APPLIED` 86 → 263 (86.5%)**, 10 `NOT_SOLVED`, 1 `UNVERIFIED`, **0 `SOLVED`**. Every control `INTACT`; `check-probe` `PROCEED`. The wall is patch application, so § 14's next branch is a base/approach change; the sealed ledger is committed at `docs/planning/pascal-4bit/evidence/ledger-10.31.json`.

## [0.34.1] - 2026-11-05

### Fixed

- **The near-miss probe root also loads the held-out tasks, so the § 10.27 document applies** (2026-11-05, `near-miss-root`). The first § 10.27 probe refused before generating: its root carried only the 20 sample manifests, so the committed held-out document's 12 members matched no loaded task, and the door correctly refused a split that excludes nothing. The prep block now symlinks the 20 sample tasks **and** the 12 held-out manifests; the document's exclusion runs before the probe draws, leaving the 20. The sample, the amendment, the GO and the night block are unchanged. **No probe or night was run; no yield, delta or model is claimed.**

## [0.34.0] - 2026-11-05

### Added

- **§ 10.27 names the 8B night's near-miss sample, and the Torch probe pass draws 336** (2026-11-05, `near-miss-sample`). `PREREGISTRATION.md` § 10.27 (Type 1) corrects the finding's "51 `NOT_SOLVED` across 51 tasks" to **51 private draws across 20 private tasks**, plus 1 on `pallets__flask-4045` — **52** draws in total — and names the 20 private tasks by id. The Torch/MPS sheet symlinks those 20 manifests into `$REPO/tasks/local/near-miss`, draws `--probe 20` on that root without `--dev-subset`, and pins the same sample in `check-probe`: 20 private + 1 public = 21 tasks × `K = 16` = **336 draws**, GO iff at least one is strict-`PASS`. The amendment discloses that the sample is **outcome-selected** — those tasks produced a `NOT_SOLVED` in an already-run night — so a GO is evidence on these 21 tasks, not on the corpus; the 20 are oracle-fittable and the 12 `NO_ORACLE` tasks are outside the sample. The night block is unchanged: the full 52-task corpus with the five dev ids. **No probe or night was run: no yield, delta or model is claimed.**

## [0.33.0] - 2026-11-04

### Added

- **Every repair draw is recorded in the transcript, and the last row is the keyed record** (2026-11-03, `repair-evidence`). `Retry.generate_repair` and the non-retry `Recording.generate_repair` write one `"repair"` row per repair draw — its prompt, completion, digest and task — so a near-miss's repair is evidence instead of being lost. `"repair"` joins `"retry"` and `"graded"` in `diffcheck.Decision` and the transcript's runtime `DECISIONS`; the decoder refuses any other value by name. `Transcript.replay()` keeps last-wins, so a repaired rollout's keyed record is the repair completion the final verdict was computed on; a trailing `"retry"` is still `TranscriptUnreadable`, and a trailing `"repair"` is legal. The seven-field codec is unchanged and every existing transcript replays unchanged. **No probe or night was run: no repair conversion, yield or delta is claimed**, and the § 10.25 probe's own transcript was not rewritten.

## [0.32.0] - 2026-11-02

### Added

- **The § 10.25 probe's sample is pinned in `check-probe` and named by id, and the Torch sheet measures 272 draws; the probe is unrun** (2026-11-01, `probe-sample-pin`). `whetstone check-probe --probe N` compares the probe ledger's declared `task_set.probe` to the sample size the sheet says it drew: without `--probe` the decision is unchanged, a probe whose declared size is not `N` is a named exit-1 violation, and a run that is not a probe at all is still refused by name. `PREREGISTRATION.md` § 10.26 names the § 10.25 probe's 16 private tasks by id in the Torch sheet's roots order, plus the one public task: 17 tasks at `K = 16`, **272 draws**, with the GO unchanged — at least one strict-`PASS`. The sheet now draws `--probe 16`, passes the same pin to `check-probe`, and separates the two decisions: the harness rule (`check-probe` exit 0, never the GO) and the § 10.25 GO. It states that 4 of the 16 are oracle-budget-excluded — 64 expected `NO_ORACLE` draws, counted and neither dropped nor re-drawn — and replaces the withdrawn raise-`K` advice and the stale verdict-only repair description with the failure-class repair (first unpassed declared node id and its junit outcome; no test body, captured output or prior completion). **No probe was run: no yield, delta or model is claimed, and the sample includes 4 known `NO_ORACLE` tasks (64 of the 272 expected draws).**

## [0.31.0] - 2026-10-31

### Added

- **A night can be supervised, so an uninterruptible MPS hang is a recorded stall** (2026-10-30, `mps-stall-supervisor`). `whetstone run --night --supervise --stall-seconds N` runs the night as a child in its own process group; if no journal is written for the interval, the parent kills the group, writes `runs/<id>/stalled.json` (`whetstone-stall/1`), and exits 2; a healthy child's exit code is passed through. A resumed run uses the spawn as the baseline, so yesterday's journals cannot trigger a kill. `--stall-seconds` without `--supervise` is a usage error, and the child argv is stripped so the supervisor cannot recurse. The Torch/MPS sheet wraps both doors. **The root cause is not fixed and no probe or night was run; the reward, gate, corpus, held-out, `K` and `R` are untouched.**

## [0.30.0] - 2026-10-29

### Added

- **`check-probe` can pin the probe's recorded backend, and the Torch sheet uses it** (2026-10-29, `probe-backend-pin`). `whetstone check-probe --runtime {mlx,torch} --device <device> --precision <dtype>` compares the ledger's `whetstone-run/3` backend block to the declared pins: the runtime through `backend.family` (a legacy `torch-*` record is Torch), the device and precision exactly. A mismatch, an unknown recorded runtime, or a missing backend block under a pin is a named exit-1 violation; with no pins the decision is unchanged. The Torch/MPS sheet passes all three on its probe check and keeps the ledger read-back as the cross-check. The § 10.25 measurement, its budget, split and GO rule are untouched; **no probe was run and no number is claimed.**

## [0.29.0] - 2026-10-29

### Added

- **The § 3 baseline door can measure the Torch/MPS main series, and the runtime is sealed provenance** (2026-10-28, `torch-baseline-door`). `python -m whetstone.loop.baseline` gains an optional `--runtime {mlx,torch}`: with no flag it uses the only installed runtime and refuses an ambiguous machine by name, and a named runtime that is unavailable is refused too. The base-only engine is dispatched by identity — MLX's `baseline_engine`, Torch's `torch_gate_engine`, which already loads an untrained checkpoint greedily — and the detected backend is written into the evidence (`whetstone-baseline-run/1`) and the committed artifact (`whetstone-baseline/1`), inside the seal. `tool_versions(backend=...)` names the runtime that actually ran, so a Torch measurement no longer records `mlx-lm` (#33). The measured-once series key is unchanged: the runtime is provenance, not a key, and a same-base measurement under another runtime is refused.
- **The § 3 measurement is unspent, and no number is claimed.** The unit builds the door only; § 12 puts the one-shot measurement last so a base that changes cannot strand it, and the § 10.25 repair probe still decides whether the 8B base survives. The committed declaration at `reports/baseline-measurement/report.json` still reads with no backend and was not rewritten; the honest-number door accepts a measured baseline carrying either runtime. The reward path, the gate rule, `tasks/`, the held-out document and the series key are untouched.

## [0.28.1] - 2026-10-22

### Added

- **Provisioning reliability for the one public task, and a sheet that pre-warms and `caffeinate`s; no night was run** (2026-10-22, `public-task-offline`). For every caller, the public task is provisioned offline: a local mirror, read by `materialise` through `WHETSTONE_REPO_MIRRORS` (canonical URL → bare repo), removes the last network dependency from a night — a missing mirror is a named `CheckoutError`, never a silent fallback, and the verifier's global/system git isolation is unchanged. A clean pre-provisioned checkout at `base_commit` is reused with no clone (another commit is checked out detached when the object is present; a wrong commit, a dirty tree and a populated non-git directory are refused by name), and `_git` neutralises hooks with `core.hooksPath=/dev/null`. The Torch/MPS sheet mirrors flask by hand, exports the mapping in a `printf` form so `$REPO` expands, sets `UV_OFFLINE=1`, copies the probe's `b885fb84763091db` digest dir into the night workspace, and wraps both doors in `caffeinate -dimsu`; the workspace sentence now allows that one pre-warmed dir. The `src/whetstone/verify/repo.py` change is declared in `reward-path-amendments.json` (`2026-10-22-public-task-offline`); it is provisioning, not verdict semantics, and no STRICT/WEAK verdict moved.
- **No night was run, and no number is claimed.** The two lost nights — 832 rollouts each, then `UNVERIFIED` on the public task's clone — are the motivation for this unit, not a base result. A stale mirror fails the detached checkout by name, and `caffeinate -s` holds only on AC power. The reward path, the gate rule, `tasks/` and the held-out document are untouched.

## [0.28.0] - 2026-10-20

### Added

- **The main series moves to Torch/PEFT on MPS, and the artifact is universal** (2026-10-20, `torch-mps-series`). `PREREGISTRATION.md` § 10.20 pins the new series — `Qwen/Qwen2.5-Coder-7B-Instruct` at `c03e6d358207e414f1eca0bb1891e29f1db0e242`, Torch/PEFT on `mps`, `float16`, the held-out document unchanged — and declares every figure non-comparable to the MLX series, which remains separate and unretired. `whetstone run --night --runtime {mlx,torch}` (and `train-arm`) names the runtime; with both installed, the ambiguity is a named exit-2 refusal instead of a traceback. Both Torch loads request `low_cpu_mem_usage=True` to reduce the CPU→MPS transient.
- **A Torch/MPS night sheet and its own guard** (`docs/planning/torch-mps-series/night-door/runbook.md`, `tests/test_torch_mps_runbook_guards.py`) retain the 7B HF base, pin `--runtime torch`, the torch-only environment, the MPS backend read-back, the 7B fit caveat and the 52-task denominator; the MLX sheet and guard are untouched.
- **The series shipped; the Torch/MPS night is unrun.** No yield, checkpoint or gate decision exists under the new series, and no number is claimed. The 7B fit is unmeasured until the `train-arm` pre-flight; the 7B class has historically produced zero strict-`PASS`, and the § 3 baseline/headline remains a follow-up because the baseline door is MLX-only.

## [0.27.0] - 2026-10-19

### Added

- **A finished night's failure partition is a command, and it renders to a page** (2026-10-19, `night-autopsy`). `python -m whetstone.bakeoff.night_autopsy --run runs/nights/<id>` reads one complete night offline and emits a `whetstone-night-autopsy/1` document plus a markdown render: the per-draw, per-task partition, reconciled against the ledger by identity (`run_ledger.counts_of` over the reconstructed journal `Rollout`s must equal the ledger's own `DrawRecord.counts`), with the coarse classes from `scoring.Outcome`, the causes from `attribution.Cause`, the fine shapes from `autopsy.classify_completion` and the solved predicate from `dataset.trainable`.
- **It refuses a run missing its ledger, or a declared draw missing its journal or transcript, by name (exit 2), and writes nothing partial.** `NO_ORACLE`/`UNPROVISIONED` rollouts — a journal row, no transcript row — are counted, never treated as incompleteness, and a `NOT_APPLIED`/`NO_DIFF` row whose completion cannot be found is `UNATTRIBUTED` by name. The document and its render are written only under the documented gitignored roots, and are byte-identical across invocations and `PYTHONHASHSEED` 0/1.
- **The first real partition is the K = 16 night.** The only stored night, night-001, has no ledger (training raised before it was written) and is refused by name, so its partition stays a manual read of its journals rather than a product of this command. **No number about any model is claimed**: the instrument explains a night, it does not measure one and does not increase yield.

## [0.26.0] - 2026-10-19

### Added

- **The K = 16 night's evidence path is hardened and its acceptance pinned; the K=16 night is unrun** (2026-10-18, `k16-night`). The night cannot erase its own evidence: a `write_checkpoint` or `verify_checkpoint` failure is recorded as `checkpoint_absent` with its type and message, and the ledger is still written with every draw recorded. `check-probe` now fails, by identity against `whetstone.loop.sampling.K`, when a probe's `draws` is not the declared budget, and — with the new `--heldout <doc>` flag — when the probe ledger's held-out digest is not the committed document's. `tests/test_k16_night_finding.py` reads a finding's declared run through `ledger.verify_document` and asserts every count it quotes against the ledger, skipping loudly until the finding exists. No number is claimed: the K=16 night is unrun, so no yield, checkpoint or gate decision exists under the new budget, and the finding is a follow-up commit.
- **The finding's confound is stated, not hidden.** The pre-registered held-out split does not move, and the clustered task `donor-a-c6e4d4c4de87` is a held-out member, so the night excludes it; the 12 `NO_ORACLE` tasks remain in the training pool and the finding reports their unverified share rather than filtering them out.

## [0.25.0] - 2026-10-17

### Changed

- **The nightly loop's declared draw budget is raised from `8` to `16`, and the change is pre-registered** (`PREREGISTRATION.md` § 10.19, Type 1, 2026-10-17). `sampling.K` (`src/whetstone/loop/sampling.py`) moves from `8` to `16`, so each task gets twice the seeded draws per night; `K` remains a module constant and never a flag, and the `run` parser offers no option that sets the budget. The budget reaches the run ledger by identity (`Ledger.draws`), and it is deliberately **not** a gate comparability key: the gate must be able to compare a higher-`K` candidate against a lower-`K` incumbent, because that comparison is the experiment.
- **Every loop figure measured under `K = 8` is non-comparable across the change.** The old series is never extended (`PREREGISTRATION.md` § 10.19), and `docs/ROADMAP.md` § 13 carries a dated correction. No number is claimed: no night has run at `16`, so no yield, checkpoint or gate decision exists under the new budget.

## [0.24.0] - 2026-10-13

### Added

- **The portability arm's CPU precision is declared `bfloat16`, and the change is pre-registered** (`PREREGISTRATION.md` § 10.18, Type 1, 2026-10-11). `src/whetstone/loop/torch_runtime.py`'s `DEVICE_PRECISION["cpu"]` moves from `"float32"` to `"bfloat16"` — the one map read by both the trainer and the generator/gate loader — so training, rollouts and gate verdicts all move together, for the reason `docs/ROADMAP.md` § 13 gives: a larger base the arm cannot hold in fp32 may now load.
- **A run's `backend` block records the precision it ran under.** `Backend` gains an optional `precision: str | None`, filled for Torch from `DEVICE_PRECISION` and left `None` for MLX. It reaches the checkpoint's and the run ledger's `backend` block through the single `recorded()` writer, so a `bfloat16` checkpoint and a `float32` one are no longer byte-identical in provenance and the gate's whole-dict comparison refuses the pair. The checkpoint (`whetstone-checkpoint/2`) and ledger (`whetstone-run/3`) schemas do **not** bump: a nested key is a recorded addition, not a version change.

### Changed

- **The portability arm's figures are non-comparable across the change.** Every prior arm figure — training, rollouts, gate verdict — was measured under `float32`; the old series is never extended (`PREREGISTRATION.md` § 10.18). `docs/ROADMAP.md` § 13 carries a dated correction and `reports/portability-arm/report.md` names the declared precision. No number is claimed: no probe or night has run under the new dtype.

## [0.23.0] - 2026-10-13

### Added

- **The night re-mines before it draws.** `whetstone run --night` gains `--remine <donor>`
  (repeatable), `--remine-label <label>`, `--remine-out <dir>` and `--remine-limit <N>`: the
  night mines only commits not already in the corpus, into a separate training-only root, and
  draws against the grown pool. The run ledger's `task_set.remined` records the minted ids and
  donor labels; a night without the flags is byte-identical to before.
- **The night sheet documents the re-mine block**
  (`docs/planning/p2-rollouts/night-door/runbook.md`), held by
  `tests/test_night_runbook_guards.py`.
- **`PREREGISTRATION.md` § 10.17** records that § 3's pinned "task set" is the scoring held-out
  split, so training-pool growth needs no amendment; `docs/ROADMAP.md` § 13 records the
  promotion out of the gap list.

### Changed

- **The reward and the gate are untouched.** Nothing under `src/whetstone/verify/` moves; the
  held-out split's membership and `document_digest` are unchanged.
## [0.22.0] - 2026-10-11

### Added

- **The night runbook is aligned to the post-§ 10.16 corpus** (`docs/planning/p2-rollouts/night-door/runbook.md`): the five declared dev ids in their `donor-b-*` form (`donor-b-2e149603209a`, `donor-b-353359e9ac6e`, `donor-b-3e3051c4192a`, `donor-b-844db07ed482`, `donor-b-9dba3ea557f5`), `--heldout $REPO/tasks/heldout/source-b.json` on both the probe and night command blocks, operator-declared run ids (the literal tokens `<probe-run-id>` / `<night-run-id>`, never the historical `probe-001` / `night-001`), the re-derived denominator (51 private + 1 public = 52 tasks), the § 10.16 pin (Type 1, 2026-09-27) with the ledger digest read-back halt ("must equal the digest of the committed" document), and a post-night `whetstone check-leakage` step that halts a leak at its source, before a checkpoint exists. The guard suite now also pins the five dev ids and the two held-out overlaps to the committed corpus record (`tasks/local-ledger.json`, `tasks/heldout/source-b.json`), so a future re-mint fails the suite in any checkout — no GPU, no primary resolution.

### Changed

- **No runtime behaviour changed.** Nothing under `src/` moved: this unit is the operator's sheet and the suite that holds it.

## [0.21.0] - 2026-10-10

### Added

- **Dataset schema `whetstone-training-set/2`, and the dataset document seals itself.** A night's
  `runs/<id>/dataset.json` now carries a `claims` map and a `digest` over the sorted claim lines,
  domain-separated by the schema tag exactly as `whetstone-checkpoint/2` is; `Dataset.digest` is
  that seal, so the value a checkpoint records as `dataset_digest` names the whole document. The
  verifying reader (`dataset.verify_document`) refuses a moved claim, an unlisted key, an orphaned
  claim, a non-sha256 hash, a newline-bearing claim key or a self-disagreeing digest by name —
  tamper-evidence, not authentication; a writer who recomputes claims and digest together is not
  caught (the documented unkeyed-hash boundary). A `whetstone-training-set/1` document (night-001's
  real file) reads exactly as before, unsealed, and is never rewritten.
- **`whetstone check-leakage` verifies the run's dataset before comparing anything.** A tampered
  v2 dataset is a named refusal (exit 2) before the overlap comparison, with or without
  `--checkpoint`. The link block says each side's seal state: the checkpoint's sealed
  (`whetstone-checkpoint/2`) or recorded (`/1`) as before, and the run's — sealed for a v2 dataset,
  recorded, not sealed, for a v1 — replacing the standing "the run's `dataset.json` is not sealed"
  sentence, which is now true only of v1. Re-sealed and mixed-generation pairs (a v1 checkpoint
  against a v2 document, and the reverse) are refused by the link, explicitly tested. The night's
  own `disclosure` names the dataset's generation, and the gate runbook, `check-leakage --help`,
  the portability-arm report and the leakage finding's prose were corrected in the same commit.
  The no-checkpoint output is byte-identical; the finding's quoted block did not move.
- **Run ledger schema `whetstone-run/3`.** A night's `runs/<id>/ledger.json` now seals every
  top-level key except `schema`, `claims` and `digest`: `claims` maps each body key to the
  sha256 of its canonical JSON, and `digest` reduces from the sorted `key:hash` claim lines,
  domain-separated by the schema tag exactly as `whetstone-checkpoint/2` is. `read` verifies
  a v3 document before any consumer sees it and names the first claim that moved; a
  `whetstone-run/2` ledger still reads, unsealed and byte-unchanged, behind a downgrade guard
  that refuses one carrying the seal's keys. Sealed means tamper-evident against an edit that
  does not recompute `claims` and `digest`; it is not authentication, and a writer who
  recomputes both is not caught (the documented unkeyed-hash boundary). Every consumer
  (`check-probe`, `check-leakage`, the morning report, the honest-number door) reads the
  ledger through the verifying reader by identity, so a tampered v3 ledger is exit 2 before
  any decision, count, link or render. The morning report's seal sentence states both
  generations.

### Changed

- **BREAKING: a `whetstone-training-set/2` dataset is refused by any older reader** by schema
  equality, as is a `whetstone-run/3` ledger — exactly as a v2 checkpoint already is. Both live
  under the gitignored `runs/` root and no existing document is rewritten: night-001's dataset is
  `whetstone-training-set/1` and probe-001's ledger is `whetstone-run/1`, unchanged and still
  unsealed.
- **BREAKING: `Dataset.digest` is the document's seal digest.** For a v2 dataset the value a
  checkpoint records as `dataset_digest` hashes the whole document's claims, not the examples
  alone; the examples list is one claim among them. Committed citations of the v1 value (night
  #1's `3416702298c3…`) describe the v1 file on disk and do not move.

## [0.20.0] - 2026-10-07

### Added

- **Checkpoint schema `whetstone-checkpoint/2`.** `provenance.json` carries a `claims` map, one
  sha256 per top-level key (the per-file hashes are sealed as one claim), and `digest` is the
  sha256 over the schema tag, a NUL, then the sorted `key:hash` claim lines — domain-separated,
  so no v1 file list can reproduce a v2 digest. `verify_checkpoint` names the first claim that
  moved, an unclaimed key, or an orphaned claim; a malformed `files` entry is refused (exit 2
  from `check-leakage --checkpoint`) under either schema. v1 checkpoints stay verifiable and are
  never sealed. Sealed means tamper-evident against an edit that does not also recompute the
  digest; it is not authentication and does not prove the digest is that of the dataset the
  trainer read. A v2 document downgraded to v1 with a recomputed v1 digest verifies, unsealed.
- **No real v2 checkpoint exists yet.** `checkpoints/portability-arm` is v1 and was not
  rewritten, so v2 is exercised against fixtures and the real `sft.write_checkpoint` with fake
  adapter files only.
- **`Checkpoint.sealed`, `base_repo_id`, `base_revision` and `dataset_digest`**, read from the
  verified object. `sealed` is True only for a verified v2.
- **`whetstone check-leakage --checkpoint <checkpoints/id>`** (optional). It verifies the
  checkpoint and compares its recorded `dataset_digest` to the run's before the overlap
  comparison; a mismatch, an untrained checkpoint, or a tampered or missing checkpoint exit 2
  (known defect: four malformed-document shapes still exit 1; see `docs/STATUS.md`). It
  never changes the leakage verdict, and without the flag the output is unchanged. It prints
  whether the link is sealed (v2) or recorded, not sealed (v1), and that the run's `dataset.json`
  is not sealed.

### Changed

- The gate and the card read the verified `Checkpoint` instead of re-reading `provenance.json`.
- The gate runbook's leakage step uses `check-leakage --checkpoint` instead of comparing digests
  by eye.
- **BREAKING: the promotion record is schema `whetstone-promotion/3`.** Each side's `training`
  block carries a required `sealed` bool; `/2` and `/1` records are refused by readers and never
  upgraded. `sealed` is recorded information and never enters the gate's decision.
- **BREAKING: a v2 checkpoint is refused by any older reader** (schema equality).
- **BREAKING: an untrained v2 checkpoint's digest folds in `base`**, so it is no longer the
  constant `sha256(b"")`. A v1 untrained digest still is.
- **BREAKING: `TrainingProvenance.sealed` is required.**

## [0.19.0] - 2026-10-03

### Changed

- **BREAKING: `whetstone check-leakage` exits 2 for a comparison that compared nothing.** A
  training set with no source B examples was exit 0; it is now a refusal, so exit 0 means
  exactly "source B examples were compared and none shared a task identity". Any caller that
  relied on exit 0 there must handle 2. A training set with no examples at all stays exit 0.
- **BREAKING: the promotion record is schema `whetstone-promotion/2`.** `candidate.training`
  and `incumbent.training` carry `dataset_digest`, `base_repo_id` and `base_revision`; an
  untrained incumbent's `dataset_digest` is an explicit `null`. A `/1` record is refused by
  readers and never upgraded. The digest is recorded provenance, not verified.
- The gate runbook orders `check-leakage` before the gate, halts on any non-zero exit, and names
  the candidate's night through the recorded dataset digest; its ROADMAP line citations are
  pinned by a guard.

### Fixed

- `check-leakage` compared exact task-id strings, so a corpus re-mint made a leaked training
  set look disjoint. Identity is now the trailing 12-hex for source B training ids and held-out
  members (source A ids are never parsed); a source B id with no recognisable sha12 is a
  refusal, exit 2. A leak names both causes and asserts neither;
  source A is reported as not compared.
- `check-leakage` refused a run with no `ledger.json`; it now reads `dataset.json` alone and
  says so.
- `whetstone gate` exits 2 and writes no record when a trained side's digest is unreadable.
- The morning report exits 2 with a message on a record the gate reader refuses, instead of a
  traceback.

## [0.18.0] - 2026-10-02

### Added

- **`python -m whetstone.bakeoff.resolvability`: the whole-function measurement instrument.**
  Offline, deterministic, stdlib-only, off the reward path. Classifies a measurement run's
  completions under the whole-function edit contract — worst-first `UNCLASSIFIED` >
  `MALFORMED` > `NO_FILE` > `AMBIGUOUS` > `UNKNOWN_FUNCTION` > `NOT_PARSEABLE` > `RESOLVABLE`,
  the replacement body gated by a wrapped standalone `ast.parse` whose synthetic wrapper
  follows the resolved target's kind (an `IndentationError` is the format's grammar violation,
  `MALFORMED`) — and exits 0 GO / 1 NO-GO / 2 refused under the pre-committed rule
  `GO iff count(RESOLVABLE) * 2 > population`, cross-pinned into every output document. Two
  sub-counts (splice-in-context; outside-shown-set, held-test paths included) are reported
  beside and never decisive; refusals write nothing.
- **`src/whetstone/bakeoff/whole_function.py`: the whole-function renderer.** Poses the
  `EDIT <path>` / `FUNCTION <name>` / `<<<<<<< REPLACE` body block format — the model states a
  name, the harness finds the function's extent — byte-deterministic, held-test sources
  refused by name; the format grammar's single home, with the measurement-side block parser.

### Changed

- **`whetstone.bakeoff.measure` gains a `--renderer` choice** — `line-range` (the default,
  byte-identical to v0.17.0) or `whole-function`. The manifest schema is unchanged: the
  per-task `prompt_sha256` is the format discriminator. A refused renderer value is a named
  refusal (exit 2), never a fallback.

## [0.17.0] - 2026-10-01

### Added

- **`python -m whetstone.bakeoff.measure`: the numbered-listing measurement driver.** Poses
  the line-range edit prompt to a candidate over a population pinned by identity (the
  easier-stratum band minus the held-out members, 16 tasks) — one greedy completion per task,
  retries 0, the verifier never entered, the control arm `INTACT` on every draw required, and
  journal + transcript + manifest written only when the whole run succeeded. A run whose task
  set differs from the pinned list, whose control fold is not `PASS`, or whose workspace is
  relative is refused by name and writes nothing.
- **`python -m whetstone.bakeoff.addressability`: the offline addressability instrument.**
  Classifies a measurement run's completions — worst-first `UNCLASSIFIED` > `MALFORMED` >
  `NO_FILE` > `OUT_OF_RANGE` > `ADDRESSABLE`, replacements gated by a standalone `ast.parse`
  — and exits 0 GO / 1 NO-GO / 2 refused under a rule committed before any rollout ran
  (GO iff `ADDRESSABLE × 2 > population`). Stdlib-only, deterministic, no model, off the
  reward path; two sub-counts (splice-in-context fragility, outside-listing paths) reported
  beside the partition and never decisive.

### Changed

- **`scoring.score` gains an injectable renderer whose default is `render_prompt`** — every
  existing caller's behaviour is byte-identical; only the measurement run supplies the
  numbered-listing renderer.

## [0.16.0] - 2026-09-29

### Fixed

- **The gate can reach a real decision: the held-out split is re-derived under the scorable
  rule.** The old document carried members whose oracles could not be built under the sealed
  budget, so no candidate could ever be promoted against it (`unverified == 0`; `gate-001`
  reduced to `UNVERIFIED`). `PREREGISTRATION.md` § 10.16 (Type 1, 2026-09-27) re-derives the
  split — a member is held out only if its oracle can be built under the declared budget, the
  exclusion by class and sealed in the document's rule digest — over the re-minted corpus
  (the #62 pairing: the same sha12s, label-form ids), and the loader now refuses a
  superseded or doctored document by name. **No gate semantics changed**: the decision table,
  `unverified == 0`, `R = 3`, the three exits and the budget value (80,000) are byte-identical
  to the previous release. No candidate has scored against the new document yet.

### Added

- **The gate runbook names the amendment that re-derives the split.** Step 5's digest
  read-back pins the held-out document to `PREREGISTRATION.md` § 10.16 (Type 1, 2026-09-27)
  and states the scorable rule; a live § 10.7 citation is a guard failure. The
  digest-equality halt stands: a changed document is a halt, never a rerun.

## [0.15.0] - 2026-09-27

### Added

- **`python -m whetstone.bakeoff.locatability`: does a refused diff quote the file it patches?**
  Offline, no model. For one candidate's `NOT_APPLIED` rollouts in a finished run, it checks
  each hunk's quoted text against the file at `base_commit` (line-aligned, overlap-counting,
  byte-exact) and exits 0 GO / 1 NO-GO / 2 refused by a rule fixed before it ran: GO only if more
  than half are `LOCATABLE`. Over the pinned 32B base it exits **NO-GO**, so the search/replace
  edit format proposed in #64 was measured and **not built**
  (`docs/planning/patch-representation/finding.md`). Counts stay in gitignored `runs/`.

### Fixed

- **`NOT_APPLIED` records why git refused the patch.** STRICT's `patch-apply` verdict already
  carried git's report; `scoring._verify` kept only the verdict's kind, so a night's refusals had
  to be diagnosed by joining transcripts to journals by hand. The reason now reaches
  `Rollout.detail` and survives the journal. Nothing on the reward path changed.

### Fixed

- **A night's ledger names the runtime that actually sampled.** `night._contract` hardcoded
  `sampling.SAMPLER` while every sibling — engine, seeder, trainer, `tool_versions` — was
  dispatched on the detected runtime, so `runs/night-002/ledger.json` recorded 408 rollouts as
  drawn by `mlx_lm.sample_utils.make_sampler` and seeded with `mx.random.seed`, on a CPU-only
  Linux host where `mlx_lm` is not installed and every draw went through `transformers` and
  `torch.manual_seed`. `TORCH_SAMPLER` had been correct and unreachable from this path since M6
  landed: the bug was a hardcoded string, never a missing one. `sampler_description_for` joins
  `engine_for` and `seeder_for`, renders rather than returning a template — an unfilled
  `{temperature}` published as evidence is the same defect one notch quieter — and raises
  `UnknownRuntime` rather than defaulting, because defaulting is how the wrong string was written
  down. Asserted negatively on both arms: a Torch contract cannot say `mlx`, an MLX contract
  cannot say `torch.manual_seed`. The claim already published in night #2's ledger is retracted in
  `docs/STATUS.md` rather than silently edited.

### Added

- **`whetstone warm-cache`, so the first mine on a new machine is not a wall of refusals.**
  `tasks/environment.py` runs every installing command with `--offline` by design, and that
  design worked exactly as written on a second host: with a cold uv cache it rejected **45 of
  45** candidates and minted nothing, reporting that network connectivity was disabled — which
  reads as a fault rather than as a precondition nobody had met. The remedy existed only in a
  module docstring. It is now three things instead: a command that syncs one project per
  **distinct** `uv.lock` in a donor's history (664 commits carried 36 distinct locks on the donor
  this was measured against, and 6 on a second — an order of magnitude less work than warming per
  commit), a section in `CONTRIBUTING.md` where someone setting up a machine will meet it, and a
  sentence appended to the failure itself, because nobody reads a setup guide after a command has
  already failed. The walk is newest-first and continues past a failure, naming what did not
  warm; a partial warm exits 1. `--offline` is deliberately absent from its sync and asserted
  absent by a test — copying it from the module next door would produce a warm that exits 0
  having cached nothing.
- **The CLI docstring's own command count is guarded, and it was wrong.** The existing check
  walked the parser's command *names*, so a forgotten name failed the build while the opening
  sentence's number did not: it read "eight now do" while the parser defined ten. Two commands
  had been added since anyone read the first line. Both halves are asserted now — in the same
  paragraph that already records an earlier miscount of exactly this kind.

- **The verifier runs on Linux.** `sandbox.run_confined` dispatches on a probed mechanism —
  Seatbelt on Darwin, bubblewrap on Linux — enforcing the same three properties by different
  means: `--unshare-all` for network denial, `--ro-bind / /` plus **exactly one** `--bind <scope>`
  for write confinement. Until now the reward could not be computed off macOS **at all**: the
  STRICT verifier is the moat and the sandbox is its boundary. The fifteen containment
  assertions now pass on both platforms — the same tests, the same properties, two mechanisms.
- **Three defects a Mac could not have surfaced,** found by running the suite on a real Ubuntu
  24.04 host. A `--tmpfs /tmp` in the first draft handed the child a *writable* `/tmp`, so a
  write outside its scope succeeded — the host was safe, but the property the sandbox owes the
  reward is "writes land inside the scope or they do not land". The never-started marker matched
  only `sandbox-exec:`, so a command bubblewrap **could not start** came back `FAIL` rather than
  `UNVERIFIED` — a task recorded as solved-wrongly when nothing had executed. And two probes
  demanded Seatbelt's errno (`PermissionError`) where bubblewrap refuses differently:
  `ENETUNREACH` with no interface to deny on, and `EROFS` from the read-only bind. All three are
  fixed; `CONNECTED` and `OUTSIDE WROTE` still fail, which is what those probes are for.
- **`confinement()` probes rather than infers.** Ubuntu 24.04 ships `bwrap` and sets
  `kernel.apparmor_restrict_unprivileged_userns=1`, so the binary is present, executable, and
  confines nothing — measured on a real host, where it exits `setting up uid map: Permission
  denied`. A check that stopped at `which bwrap` would hand back a sandbox that fails **open**,
  and a reward with no boundary behind it still reads as verified. The probe runs the mechanism
  against `/bin/true` and requires success; the refusal names the sysctl and how to lift it.
- **A `sandbox (Linux)` CI job** holding the macOS job's standard: it asserts the boundary
  *works* rather than that a package is installed, and treats a skipped containment assertion as
  a failure. It supersedes `p0-scaffold` decision 2 for the sandbox claim only — the mlx step
  stays macOS-only for exactly the reason that decision gave.

- **A Torch/PEFT trainer beside the MLX one** (`whetstone.loop.torch_runtime`), so the loop is
  not Apple Silicon's alone. Same `sft.Trainer` seam, same `TrainingRequest`, same
  `write_checkpoint` — no branch inside the night. The device is probed in a declared order
  (`cuda`, `mps`, `cpu`) with a stated precision each, because a CUDA-compiled wheel on a
  GPU-less host answers "CUDA" to what it was built for and `cpu` to what it has.
- **`write_checkpoint` merges an existing adapter config** instead of overwriting it. PEFT
  writes `target_modules` — knowledge only the trainer has — and clobbering it would leave every
  Torch-trained checkpoint loadable under MLX and not under the runtime that produced it.
- **`reports/portability-arm/`**, the seventh sanctioned home, declaration-only, with its base
  and revision pinned before the arm trained (`PREREGISTRATION.md` § 10.11).
- **A documented CPU-only install path.** The default `torch` wheel bundles CUDA: roughly 8 GB
  of `nvidia-*` packages on a machine with no GPU. `--index-url https://download.pytorch.org/whl/cpu`
  skips it. The manifest does not pin the CPU build, because a CUDA host wants the CUDA wheel.

- **`whetstone fuse`** merges a checkpoint's adapter into its base and emits one standalone
  model — the form llama.cpp converts to GGUF, which is what Ollama, LM Studio, Jan and GPT4All
  load on every operating system. **The fuser is chosen by the checkpoint's own recorded backend,
  never by the host's**: a Torch adapter and an MLX adapter are different tensor layouts behind
  one filename, and the wrong fuser does not raise — it emits weights nobody can tell from
  correct ones. A checkpoint recording no backend is refused rather than guessed at; an untrained
  one is refused because merging nothing into a base yields the base while presenting as a
  trained model; and the destination is refused inside the checkpoint (whose digest covers that
  directory) or under `reports/`.
- **`fusion.json`** records the base, the revision, the adapter's digest and the runtime that
  merged them. Fusing destroys the distinction the checkpoint made — afterwards there is no
  adapter left to inspect — so the record is written at the one moment it is still knowable.
- **`docs/RUNNING_ELSEWHERE.md`** — the path from a night's adapter to a model running in Ollama.
  The GGUF step is **documented, not wrapped**: llama.cpp owns that format and its converter, and
  a wrapper would mean this repository silently owning its bugs while appearing to own its
  quality. It also states what the last step is most tempting to ignore — every quantisation is a
  *different model* from the one the gate scored.

### Fixed

- **The documented CPU install is one a reader can paste on a clean clone.** `pyproject.toml`
  and the portability arm's report both published
  `uv sync --extra torch --index-url https://download.pytorch.org/whl/cpu`, which cannot work:
  `--index-url` *replaces* PyPI, so `mlx-lm` — locked for the other extra — becomes unresolvable
  and the sync aborts having installed nothing. The obvious repair is worse, not better:
  `--extra-index-url` resolves and then fails to *build* this project, because uv's default
  `first-index` strategy consults the extra index first for build dependencies too and the
  pytorch index serves `hatchling 1.25.0` against PyPI's 1.32.0 — old enough to reject
  `license-files` as a list, so the error names this project rather than the index that caused
  it. Both were executed on a clean clone; what replaces them is the three-command sequence that
  scopes the CPU index to the one package needing it, run end to end on a clean clone on a
  CPU-only Ubuntu 24.04 host. The arm's original machine had a hand-assembled environment, which
  is the whole reason a command that was never executed as written could be published as though
  it had been — the same root cause as the arm's driver living off-repo (#34).
- **The capacity ceiling is now a fraction of the machine that is running, not of the author's.**
  `CAPACITY_HEADROOM_BYTES` was `0.85 x MACHINE_BYTES` with `MACHINE_BYTES = 36 GiB` compiled in.
  The portability arm trained on a Linux box with **15.5 GiB**, and its probe was checked against
  **30.6 GiB** — nearly twice the machine's total RAM. It passed, on a measured peak of 6.84 GiB,
  but it passed on luck rather than on fit, and a guard that would have approved a run twice the
  size of the machine is not a guard. `HEADROOM_FRACTION` keeps the part that was ever a decision;
  `headroom_for(device_memory_bytes)` reads the machine off the backend record, which `describe`
  fills from the device itself. An unknown memory raises `UnknownMachine` rather than falling back
  to the constant, because the silent fallback *is* the defect.
- **`backend.TORCH_CUDA` is `backend.TORCH`.** The name is the comparability key — which runtime
  generated this — and the accelerator belongs in `Backend.device`, which is filled from the
  device. The old spelling made a CPU-only Linux box and an Apple Silicon Mac both record `cuda`.
  Evidence already sealed is **not** rewritten: `fuse.fuser_for` keeps resolving every `torch-*`
  spelling, permanently, because this repository's only real checkpoint records `torch-cpu` inside
  its digest. A guard asserts no declared backend name contains an accelerator.
- **`describe` no longer refuses every non-CUDA Torch host.** It raised `NoBackend` unless
  `torch.cuda.is_available()`, on the stated grounds that a 32B base "does not finish there in any
  useful time" — a worry about *duration* spelled as a fact about *the chip*, which also refused
  the small-base portability arm that finishes 200 steps on a CPU in about six hours. The device
  is now asked of `torch_runtime.torch_device()`, the single prober, so the record cannot disagree
  with the trainer beside it.
- **The duration worry is now measured.** `projected_seconds` scales the capacity probe's own
  timing to the night's step count, and `train` raises `TrainingTooLong` above a declared
  24-hour ceiling — the frame the product itself claims, since a run still training when the next
  night starts is not a nightly loop. Calibrated against the one run this project has completed:
  x131's measured rate projects 6.3 hours and is not refused.
- **`/fused/` is gitignored.** `whetstone fuse` emits a standalone model; the first is 988 MB and a
  32B base's would be tens of gigabytes. It was untracked and one `git add -A` from the history.

### Fixed

- **`adapter_config.json` is written in one vocabulary — the trainer's own (#31).** It used to
  carry MLX's keys and PEFT's together, on the reasoning that the two loaders dereference disjoint
  key sets so one document could serve both. The key sets are disjoint; the conclusion did not
  follow. The config was never what stopped the other loader:

  | | MLX | PEFT |
  |---|---|---|
  | weights file | `adapters.safetensors` | `adapter_model.safetensors` |
  | tensor key | `…q_proj.lora_a` | `base_model.model.…q_proj.lora_A.weight` |
  | shape of A | `(896, 8)` = `(in, r)` | `(8, 896)` = `(r, in)` |

  All three measured rather than inferred — the filename by reading `load_adapters`, PEFT's names
  and shapes off this project's own checkpoint, MLX's by building a `LoRALinear` and flattening
  its parameters. So neither loader could ever open the other's checkpoint, both vocabularies
  present or not. What the merged document did buy was PEFT reporting `Unexpected keyword
  arguments ['fine_tune_type', 'lora_parameters', 'num_layers'] … It is highly recommended to
  upgrade the PEFT version` — wrong advice, about a problem that does not exist, on the first
  artifact a stranger loads. The cross-runtime bridge is `fuse`, and always was.
- **`write_checkpoint` strips the other runtime's keys before applying its own.** A directory
  holding a config from the merged-vocabulary scheme would otherwise carry the dead keys forward
  and keep emitting the warning. Only keys this writer owns under the other vocabulary are
  removed; `target_modules` and anything else the trainer knows is untouched, as before.
- **The model card names the loader that can actually open the checkpoint.** It printed PEFT's
  `PeftModel.from_pretrained` snippet unconditionally — including on MLX adapters, which PEFT
  cannot load — and stated that the adapter was "also loadable by `mlx-lm`, whose loader reads the
  same `adapter_config.json`". `library_name`, the tag and the snippet now dispatch on the
  recorded backend, and both cards say to fuse rather than to reach for the other runtime.
- **`backend.family` is the one place a recorded backend name is resolved to a runtime**, so
  `fuse` and `sft` cannot disagree about what a checkpoint is. It keeps tolerating every `torch-*`
  spelling permanently, and raises `UnknownRuntime` rather than guessing.
- **`docs/RUNNING_ELSEWHERE.md`** gains the divergence table and one warning worth its space:
  `mlx_lm.tuner.utils.load_adapters` ends in `model.load_weights(..., strict=False)`, so pointing
  it at a renamed PEFT adapter loads **nothing** and returns a model whose LoRA layers are still
  at their initialisation. It runs, it produces plausible output, and it is untrained.

### Added

- **`whetstone train-arm`** (`whetstone.loop.arm`) — the door an arm's training runs through.
  Detects the runtime before a weight is read, derives the ceiling from that machine's own memory,
  runs `probe_capacity` rather than constructing a record, lets `sft.train` decide, and seals with
  `write_checkpoint`. It is not portability-specific despite the issue it closes: base, revision,
  dataset and destination are all arguments, so a larger base on a CUDA host is the same call with
  different ones. The eighth documented edge from `cli.py` into an exempt package, function-local
  and declared in `tests/test_reward_path_scope_is_partitioned.py`.

### Fixed

- **The arm's driver is in the repository (#34).** The portability arm's first run — this
  project's only completed training — was driven by a `train_portability.py` written onto the
  Linux box during the session and never committed. It went **around** `sft`'s constructors and
  reimplemented the parts of each it needed, and every defect in the resulting provenance follows
  from that single fact. `reports/portability-arm/report.md` now carries a dated section recording
  the run and tabling what its four fields get wrong; the checkpoint itself is **not** re-sealed.
- **`ledger.tool_versions(backend=…)` names the runtime that actually loaded (#33).** It recorded
  `"mlx-lm": PINNED_MLX_LM` unconditionally, so the arm's checkpoint states `mlx-lm 0.31.3` beside
  `platform: Linux …` on a host that ran PyTorch and never had MLX installed — the exact
  inaccuracy `backend.py` was written to close, where the record landed and its reader never
  changed. Given a backend, every runtime this repository knows is dropped and the one that ran is
  named at its real version. Left optional so the bake-off's and the miner's published figures do
  not move.
- **A night's trainer is chosen by the runtime it detected.** `run_night` defaulted to
  `sft.mlx_trainer` outright, so a night on a Torch host would detect `torch`, write it into the
  ledger, and then train with MLX — evidence describing a run that did not happen.
  `sft.trainer_for` is the one source, and the Torch import stays function-local.
- **The capacity probe is run rather than constructed (#32).** The arm's record holds the full
  run's 22602 s against `iters: 8`, because no probe was ever taken; `projected_seconds` reads
  157 hours off it. `test_arm.py` asserts the shape rather than the values — that the declared
  step count reaches the trainer *before* the night's — because a test checking only the output
  would pass against a second hand-built implementation.

### Added

- **Generation on Torch, so the loop is not Apple Silicon's alone (M6).** M3 gave this repository
  a second *trainer* and stopped there, which turned out to be half a runtime: `sampling_engine`
  and `gate_engine` both reach `mlx_lm` directly, so on a machine without Metal the loop could
  train an adapter and could not draw a single rollout or score a single gated evaluation. That is
  the shape the portability arm actually ran in — it trained on Linux from examples night #1 had
  drawn **on the Mac**, and has never generated a token.
  - `TorchGenerator` — the `Generator` protocol on `transformers`, with an optional adapter so the
    gate can stack one. **The prompt is sliced back off by token count on the input ids**, which is
    the whole correctness argument: `mlx_lm.generate` returns the completion alone while
    `transformers.generate` returns the prompt's tokens followed by the completion's, so decoding
    the whole sequence would hand the extractor the task's own prompt — the failing test, often the
    fix — and a model that produced nothing would score as having solved everything, silently.
  - `torch_seeder`, dispatched **separately** from the engine because they seed different globals.
    An engine paired with the other runtime's seeder records seeds applied to state nothing read,
    and the ledger would look complete.
  - `torch_sampling_engine` and `torch_gate_engine`. The gate's stays **greedy**: `gate_engine`
    decodes with `sampler_for(1)`, which is `greedy_sampler` by identity, so a single-draw gate
    evaluation and the bake-off are one experiment. A sampled gate would make a promotion decision
    depend on a draw.
  - `sampling.engine_for` / `sampling.seeder_for` / `gate.gate_engine_for` — the dispatch. The
    gate's is chosen by **the checkpoint's own recorded backend, never the host's**,
    `fuse.fuser_for`'s rule: pointing MLX's loader at a Torch adapter does not raise, it emits
    weights, and the gate would publish a promotion decision about a model nobody trained.
  - `TORCH_SAMPLER` is deliberately **not** a copy of MLX's sentence. The two libraries do not
    implement the same sampler — `transformers` renormalises after the top-p cut and orders
    temperature differently — so the temperature and the cut-off are shared by identity and the
    claim about what they mean is not.

### Fixed

- **A night's engine and seeder follow the runtime it detected.** The trainer was already
  dispatched; these two were still `sampling_engine` and `mlx_seeder` outright, so a night on a
  Torch host would record `torch` in its ledger, train with PEFT, and then reach for MLX to
  generate — which on a machine without the extra is not a wrong number, it is no night at all.

### Changed

- **`test_sandbox.py` is gated on capability, not on a platform name.** Its fourteen assertions
  go through the mechanism-agnostic `run_confined`, so the same tests now prove network denial,
  write confinement and the pinned environment on both platforms. `skipif(sys.platform !=
  "darwin")` would have shipped Linux with the reward's boundary unproven while CI went green.

## [0.14.1] - 2026-09-07

> Never tagged or published: its fixes first ship in 0.15.0.

### Fixed

- **Night #1's training step, and the three defects behind it.** The first real run of the
  nightly loop generated 496 rollouts over 26.6 hours with every control arm `INTACT` on 496 of
  496 draws, selected 6 strict-`PASS` training examples — and then raised `KeyError: 'dropout'`
  inside the capacity probe, before a single training step. No checkpoint was written.
  `mlx_lm.tuner.utils.to_lora` subscripts `config["dropout"]` unconditionally at the pinned
  version and the call site passed a literal `{"rank": 8, "scale": 20.0}`.
- **The training sets are wrapped the way the trainer indexes them.** A second defect, hidden
  directly behind the first and reachable only once the `KeyError: 'dropout'` was gone.
  `load_local_dataset` returns bare `TextDataset`s whose `__getitem__` hands back the raw record,
  while `mlx_lm.tuner.trainer.iterate_batches` sorts by `len(dataset[idx][0])` — indexing a dict
  with `0`, which raises `KeyError: 0` on the first batch. The library's own entry point never
  meets this because `mlx_lm/lora.py:299-300` wraps both sets in `CacheDataset`, which applies
  `process()` and yields the `(tokens, offset)` pairs the trainer expects; this repository
  composed the library's parts by hand and left the wrapper out. Now `sft.training_datasets()`,
  extracted so the shape is assertable without weights — the seam drawn exactly where the
  untestable part begins.
- **The LoRA shape is now recorded, because it decides what is trained.** `rank` and `scale`
  lived as a literal beside the call rather than in `TrainingArgs`, so they never reached
  `recorded()` — a checkpoint's provenance named every training hyper-parameter except the two
  that define the adapter, and two candidates trained at different ranks would have produced
  provenance documents that agree in every field. Now `lora_rank`, `lora_scale` and
  `lora_dropout` are fields, assembled into the library's mapping by `TrainingArgs.lora_config()`
  and carried through `replace_iters()` so the capacity probe measures the shape the night runs.
- **A night's evidence now outlives its training step.** The ledger is written after training,
  so any exception escaping `_train` took the whole night's record with it: no ledger, therefore
  no morning report, no `check-leakage`, and nothing the promotion gate could read. 26.6 hours of
  verified rollouts became unrenderable because a library call in the final minutes raised the
  wrong exception type. `CapacityExceeded` was already handled as a *recorded outcome* for a
  reason that generalises without amendment — *a night that discovered its own machine cannot
  train is a night whose evidence is worth keeping* — and so is a night that discovered its own
  trainer is broken. The failure's type and message are now the stated reason there is no
  candidate. Nothing is absorbed: the night still emits no checkpoint, and `cli.run_night` still
  floors a candidate-less night at `FAIL_EXIT`.
- **The capacity probe measured the wrong memory.** `peak_bytes()` reads `ru_maxrss` — the
  process's *resident* bytes — and MLX allocates through Metal, where the buffers are largely
  invisible to RSS. On the first real run of the fixed trainer `mlx_lm` reported a peak of
  **22.994 GB** while the probe recorded **8.83 GiB**: a 2.6x under-measurement of the one
  quantity the guard exists to bound, written into a checkpoint's provenance as a capacity
  finding. It answered `fits` correctly anyway — 23 GB against a declared 30.6 GiB ceiling — which
  is precisely why nothing had surfaced it: the guard was wrong and the decision was right. A
  wider adapter or a longer sequence would have had it answer `fits` on the way into swap.
  `sft.training_peak_bytes()` now reports the larger of the allocator's peak and RSS, and
  `mlx_trainer` resets the allocator's counter before the step so the reading belongs to that
  run. **This corrects an instrument, it does not tune a threshold**: `CAPACITY_HEADROOM_BYTES`
  and `CAPACITY_PROBE_ITERS` are unchanged and still declared before any run.
- **`mlx-lm` is pinned at both ends.** `sft.mlx_trainer`'s docstring says it calls the trainer
  *"at the pinned version"*; the requirement was `mlx-lm>=0.31`, which named whatever the index
  served that morning. Now `>=0.31,<0.32`, with `tests/test_packaging.py` refusing a requirement
  that has no upper bound — the discipline the task format's `==` environment pins already apply,
  on the one dependency that decides what a night produces.

### Added

- **A guard that reads the library rather than restating it.**
  `test_the_lora_config_supplies_every_key_the_library_requires` introspects the pinned
  `linear_to_lora_layers` for the keys it subscripts and asserts this repository supplies every
  one, skipping loudly without the `mlx` extra. A list of required keys restated in a test drifts
  from the library the same way the literal did — silently, and only on the night that matters.

## [0.14.0] - 2026-09-05

### Added

- **The probe decision gate — night #1's go/no-go as a command exit**
  (`docs/planning/probe-decision-gate/`). The night-door runbook pre-commits the rule in prose
  — *"the night proceeds iff the probe completes with the control arm `PASS` on every draw and
  a non-empty seed map"* — and until now an operator enforced it by reading the probe's ledger
  by eye, which is exactly the narrative judgement `docs/ROADMAP.md:278` forbids as an exit
  criterion. `whetstone check-probe --run <runs/id>` is that sentence as a process exit:
  read-only over one probe run directory, nothing generated, nothing published, no number
  read. Exit 0 — the rule holds, the night proceeds. Exit 1 — a named violation (which draw
  and which source's harness is not `PASS`, or an empty seed map), and no night runs behind
  it. Exit 2 — a refusal an operator can fix by retyping, each by name: a directory holding no
  ledger (`NotARun`), a ledger that fails the schema gate (`LedgerUnreadable`, via
  `ledger.read` by identity), a run whose `task_set.probe` is not an int and so is a full
  night (`NotAProbe`), and a run missing a recorded draw, a declared source or a draw's
  journal (`IncompleteRun`). There is no `UNVERIFIED` exit: the command reads documents rather
  than running anything, so it either answers or refuses.
- **`whetstone.loop.check_probe`** — the decision itself, modelled on `check_leakage`: a pure
  `run_check(run) -> ProbeReport` plus a `disclosure()` that prints the decision and the
  counts it was read from. The run is identified before it is read, the ledger goes through
  the schema gate before anything is decided, and the probe identity is proven before the rule
  is applied — a check that read a doctored document and answered "proceed" would be worse
  than no check. The two conditions are exactly the pre-committed ones and nothing more: the
  seed map is tested for non-emptiness only, never re-derived and never grown into a coverage
  bar. The two source names, the ledger's filename and reader, the verdict vocabulary and the
  evidence-path derivation are all composed **by identity** from the modules that write them,
  asserted `is` in the suite.

### Changed

- **The night-door runbook's decision step is now the command**
  (`docs/planning/p2-rollouts/night-door/runbook.md`). The sheet's "read the ledger before
  going further" sentence is replaced by the `check-probe` invocation and its three exits; the
  pre-committed rule itself is reworded in neither direction. The sheet is guard-pinned, so it
  was rewritten in the same unit, code first — the `gate-untrained-incumbent` precedent — and
  `tests/test_night_runbook_guards.py` was extended from two door blocks to three, watched
  failing first.
- **The reward path's partition guard grew its fifth edge.**
  `tests/test_reward_path_scope_is_partitioned.py` now pins five function-local imports from
  the guarded CLI root into the exempt `whetstone.loop` package — `run_night`, `run_gate_cli`,
  `run_check_leakage_cli`, `run_report_cli` and `run_check_probe_cli`. A sixth such import, or
  any one moved to module scope, fails the build. `check-probe` needs no inference library and
  never will; the edge is function-local anyway, because the argument is about the module
  graph of `whetstone verify` and not about what one handler happens to need today.

### Fixed

- Two `cli.py` docstring paragraphs (`run_night`, `run_gate_cli`) had lost their indentation
  and sat at column 0 inside the string. Cosmetic only — no behaviour, no rendered help text.

- **Every runbook on the launch chain pointed the operator at a deleted directory.** All four
  sheets the operator still has to run — the night door, the gate, the § 3 baseline measurement
  and the honest-number report — routed each command through
  `uv run --project …/.claude/worktrees/<unit>`, and all seven worktrees named across the
  planning docs were removed when their units merged. Fifteen commands, on sheets whose own
  opening line is *"every command here is run verbatim"*. The four sheets now run from the
  primary checkout with a plain `uv run whetstone …`.

  The guards had the right idea and the wrong invariant: each pinned *"exactly one worktree is
  named, and it is this unit's"*, which is false the moment the unit merges and `whetstone-end`
  removes the worktree — the property expired exactly when the sheet started being needed. The
  four guards now pin that **no** worktree is named anywhere, and each unit's own name is
  retired into the shared `STALE_WORKTREES` list (imported by identity by the baseline and
  honest-number guards, so a name retired once is retired everywhere).

  The completed arms' sheets — the format-hardening, easier-stratum and larger-base runs — keep
  their worktree paths and their existing guards on purpose. Those sheets are records of runs
  that already happened, on the checkouts they happened from; rewriting them would falsify
  history rather than fix a command anyone is going to type.

## [0.13.0] - 2026-09-02

### Added

- **The § 7.3 Type 1 amendment — the launch path's first step** (`docs/planning/close-base-7.3/`).
  `PREREGISTRATION.md` § 7.3 is closed by the dated amendment § 10.10, committed before night
  #1 trains (§ 8.1): the nightly loop fine-tunes `mlx-community/Qwen2.5-Coder-32B-Instruct-4bit`
  at the immutable revision `d1e3b690c8e225d7795bccddf971ca6be68b2012`, recorded by per-file
  hash in the gitignored `weights/provenance.json`, on the larger-base arm's evidence (first
  nonzero strict-PASS yield, control intact — figures stay in `reports/larger-base/`). The
  amendment landed TDD: a shape guard in `tests/test_docs.py` was watched failing first and
  now pins § 10.10's shape, the no-measurement sentence, the status-paragraph closure, the
  § 10.10 log row, and cross-pins the repo_id against the night runbook guard's `RETAINED`
  constant. The roadmap gained a dated correction blockquote next to the bake-off record, and
  CLAUDE.md's "Still open" base bullet is settled.

### Not claimed

- **The night has not been run.** No training set, checkpoint or yield figure exists; the gate
  has still not run on real checkpoints; the baseline spend and the P4 report follow. Nothing
  is published by this unit — the amendment reads no number.

## [0.12.0] - 2026-09-01

### Added

- **The gate's untrained incumbent — the launch-path unit `docs/ROADMAP.md:663-671` names as
  next** (`docs/planning/gate-untrained-incumbent/`). `gate_engine` dispatches on
  `Checkpoint.untrained`: the trained path is byte-identical, the untrained path loads the
  base alone — delegating to `baseline_engine`, which moved into `gate.py` and is re-imported
  by `baseline.py` **by identity** (asserted `is`). `whetstone gate --candidate X --incumbent
  <untrained base>` now reaches the decision table: the first gated evaluation compares
  night #1's candidate against the untrained base it started from, taking a whole night off
  the launch path.
- **`UntrainedCandidate`, refused by name.** A night's candidate is always trained; an
  untrained candidate's digest is the constant `sha256("")` that cannot discriminate bases,
  so passing one as `--candidate` is exit 2 with the side and path named. An untrained
  **incumbent** is the point of the unit and is not refused.
- **The gate runbook, rewritten in the same unit, code first.** The first gated evaluation
  now needs **one** night: candidate = night #1's checkpoint, incumbent = the untrained base
  materialized by `write_baseline_checkpoint` (its own step, since the § 3 spend runs after
  the first gated evaluation). The replacement paragraph states the § 3 boundary in words —
  the gate's incumbent is not the § 3 measurement, and a disagreement between the two figures
  is published as a finding. A new guard pin holds the wording and the materialization step,
  watched failing against stub sheets first; the guard's worktree moved to this unit's, with
  `feat-p3-promotion-gate` stale.

### Fixed

- **Prose that claimed the gate always stacks an adapter**: `gate.py`'s module and engine
  docstrings, the `NoBaseWeights` refusal, the `GateEngine` alias and `cli.py`'s `--weights`
  help now state the untrained shape is loaded bare.
- **The gate runbook's "needs two nights" paragraph** — the launch-path reorder
  (`docs/ROADMAP.md` § 12) made the first incumbent the untrained base; the sheet now says
  one night, and the record-read step notes the incumbent digest is the constant untrained
  digest, so the record is read by role and base identity, never by digest equality.

### Not claimed

- **The gate still has not run on real checkpoints.** The three exits, the retry discipline
  and the new dispatch are proven against fixture checkpoints and the stub engine; whether
  the gate can fire on a real machine remains unmeasured, and the roadmap's response if it
  cannot is a more reliable sandbox, never a looser gate. The launch path's next step is the
  operator chain: the § 7.3 Type 1 amendment, night #1, the first gated evaluation against
  the untrained incumbent, the baseline spend, and the P4 report.
- **Nothing is published.** `reports/` gains no directory and no `PREREGISTRATION.md` § 10
  amendment is owed — this publishes no series.

## [0.11.0] - 2026-08-29

### Added

- **The signed morning report — P4's third slice** (`docs/planning/morning-report/`, merged as
  PR #19). `whetstone report --last-night` renders one night's sealed evidence into a page a
  person reads: core-loop element ④, and the first surface between a terminal disclosure that
  scrolls away and the published P4 report. Pulled ahead of the dashboard, as `docs/ROADMAP.md`
  § 12 decided. Four aspects:
  - **night-evidence**: a fail-closed **typed** reader for the run ledger — `ledger.read` checks
    the schema and hands back a raw mapping, and every field a report renders is one an
    optimistic parse would default — plus the rule that decides which night "last night" was.
  - **report-writer**: the render itself, two artifacts (`report.md`, `report.json`, schema
    `whetstone-morning/1`) and not three, because a night produces no cost document.
  - **local-home**: the `reports/local/` carve-out predicate, the gitignored-home assertion and
    the locality canary.
  - **cli-door**: the `report` subcommand, the partition guard's fourth documented edge, and two
    stale-claim corrections in the repository's own front door.

### Decided

- **"Signed" means sealed to its evidence, never cryptographic.** `pyproject.toml` declares zero
  runtime dependencies and no signing library exists in any group, and a signature would prove
  authorship rather than honesty. The page states its own boundary: re-rendering proves the
  report matches the evidence, **not** that the evidence matches the run — a hand-edited ledger
  re-renders consistently, because a ledger is not self-sealing and only the checkpoint's digest
  is re-derivable from bytes.
- **"Last night" resolves by the greatest *declared* `recorded_on`**, never mtime and never the
  clock: the run id is operator-declared and `recorded_on` is an input, so mtime would be a
  property of the filesystem rather than of the run. A tie is refused by name, pointing at
  `--run`; a night whose ledger will not parse refuses the whole scan rather than being skipped.

### Fixed

- **`cli.py`'s module docstring** counted four subcommands, omitted `check-leakage` entirely, and
  said no report command existed — three false claims in the file's own first paragraph. It is
  now asserted against the parser rather than proof-read.
- **`README.md`'s status table** listed the never-regress promotion gate and the held-out split
  as ❌ Not built months after P3 merged them, and claimed *"No tags, no PyPI package, no
  version"* with v0.3.0–v0.10.0 tagged and published. This is the same failure `CLAUDE.md`
  already records against itself; a guard now checks the table against `git tag`.
- **A no-inference guard that had been passing vacuously since it landed**, earlier in this same
  unit: it banned first-party imports by name suffix — a rule invented rather than this tree's,
  since `check_leakage.py` does the same thing soundly — and never noticed the module already
  reached `mlx_runtime` through a gate import. Replaced with a direct ban plus a cold-start
  measurement in a fresh interpreter, itself given an anti-vacuity control.

### Not claimed

- **Nothing is published.** The report's home is the gitignored `reports/local/nightly/<run-id>/`,
  which `.gitignore` pre-declared naming "the morning reports". The one-home guard does **not**
  move — it already excludes that prefix by name — and no `PREREGISTRATION.md` § 10 amendment is
  owed, because § 10 discloses published *series* and this publishes none.
- **The report has never rendered a real night**, because no night has been run. Its refusals,
  its determinism and its three gate renderings are proven against fixture ledgers and fixture
  promotion records.

## [0.10.0] - 2026-08-27

### Added

- **The honest-number report — P4's second slice** (`docs/planning/honest-number-report/`,
  merged as PR #18). The pre-registered § 4 shape now has machinery and a home: the document
  the launch path's "first honest number" lives in, built before the operator chain renders
  into it (`docs/ROADMAP.md` § 12). Five aspects:
  - **promotion-record-n**: the gate's promotion record now carries the final side's `N` —
    `SideCounts.weaker_wins`, recorded at scoring time as `report.tally`'s definition by
    identity — and gained its long-anticipated fail-closed reader (`read_promotion_record`):
    wrong schema, unknown fields, counts that don't sum to the denominator,
    `weaker_wins > denominator`, and a record missing the field are each refused by name,
    never defaulted.
  - **report-writer**: `build_honest_number_report`/`write_honest_number_report` (schema
    `whetstone-honest-number/1`) render the § 4 shape — `+a of b held-out tasks (baseline c
    of b, final d of b) / coverage e of b / N: f at baseline, g at final` — for both sources,
    source A per-instance never a rate, every rate carrying its denominator, zero or negative
    deltas rendered as plainly as positive ones. Whose counts are "final" is the gate
    decision's function: promoted → candidate, rejected → incumbent (the candidate disclosed
    as the rejected attempt), UNVERIFIED → no headline, "no comparison was made". The shared
    helpers are reused by identity, the output is byte-identical across invocations and
    processes, and the declaration state ("No count is measured here: the report has not
    run.") is writer-generated.
  - **report-door**: `python -m whetstone.loop.honest_report` composes the baseline loader,
    the record reader, `verify_checkpoint` and the writer by identity, and refuses every
    half-truth render by name — an unmeasured baseline, missing evidence, a failed re-hash,
    series disagreement (a delta across a changed pinned input is not a delta),
    candidate/incumbent base disagreement, a same-series artifact already at `--out`, and a
    gitignored `--out`. The harness-reproduces-the-number check (P4's exit criterion 3) is
    proven at the count level: the report is a pure function of the two sealed evidence
    documents, byte-equal to the baseline artifact's own figures.
  - **amendment-and-home**: `PREREGISTRATION.md` § 10.9 (Type 2, 2026-08-27) discloses the
    final side's generation contract — the loop's seeded categorical sampler — before any
    figure existed, and declares `reports/honest-number/` the only home of the delta/final
    series; the one-home guard moved a sixth time on the changed-series argument, with both
    disjointness exceptions argued (the loader-by-identity baseline figures and the
    ledger-derived funnel figures); the home holds the declaration-only artifacts, committed
    before any count.
  - **report-runbook**: the operator's sheet for the render step (behind the first gated
    evaluation, after the baseline spend and the two nights), held by
    `tests/test_honest_number_runbook_guards.py` — ten properties, flags pinned to the
    shipped parser by identity, watched failing against a wrong stub where nine of ten
    refused it.

  **The report is unspent**: `reports/honest-number/` holds the declaration-only state until
  the operator chain completes (§ 7.3 amendment → baseline spend → night #1 → night #2 →
  first gated evaluation → render → finding). The reward path (`src/whetstone/verify/`,
  `patch.py`, `attribution.py`) is byte-untouched and the partition guard still holds exactly
  three edges.

## [0.9.0] - 2026-08-26

### Added

- **The § 3 baseline measurement — P4's first slice** (`docs/planning/baseline-measurement/`,
  merged as PR #17). `PREREGISTRATION.md` § 3's baseline protocol — pinned baseline
  checkpoint, measured once, re-measured never, with a baseline `N` — now has machinery, built
  before the night trains anything (`docs/ROADMAP.md` § 5). Four aspects:
  - **baseline-checkpoint**: `write_baseline_checkpoint` materializes the untrained open base
    as a `whetstone-checkpoint/1` directory whose provenance declares `untrained: true` over
    an empty adapter set (the checkpoint the night deliberately does not write —
    `gate-runbook/runbook.md:25-28`); `verify_checkpoint` is extended by identity to accept
    the untrained shape — a trained checkpoint with no files stays refused, and
    `untrained: true` with files is the contradiction, refused by name — and the trained
    path is byte-identical.
  - **measurement-door**: `python -m whetstone.loop.baseline` scores the single checkpoint on
    the held-out source-B split (12 of 66, `tasks/heldout/source-b.json`, through the
    fail-closed loader by identity) plus source A in full, through the bake-off's own
    `scoring.score` — STRICT and WEAK both, so the baseline `N` is measured via
    `report.tally`'s `weaker_wins` by identity — with the gate's retry discipline by identity
    (`RETRY_COUNT`, replay-first-attempt, no-verdict-only), the one new machine seam
    (`baseline_engine`: base-only load, greedy by identity, smoke-tested; every test injects
    the stub), and the evidence document (hashes and verdicts, never contents — the locality
    canary holds) in a gitignored runs home. Exits 0 whatever the score, 2 on a refusal.
  - **baseline-report**: the committed home `reports/baseline-measurement/` (schema
    `whetstone-baseline/1`) holds the three-artifact shape — declaration-only ("No count is
    measured here: the baseline has not run.") until the operator spends the measurement —
    rendered by a deterministic pure writer and read by a fail-closed loader that seals the
    payload by document digest. The **measured-once guard** keys on the series identity — the
    base (`repo_id` + `revision`) plus the held-out document digest — because an untrained
    checkpoint's digest is the constant `sha256("")` and cannot discriminate bases; the
    defect (a changed base revision refused as "same series") was found at integration and
    fixed test-first. A changed pinned input is § 3's legitimate new series, with the change
    recorded. The one-home guard moved a fifth time, on the changed-series argument.
  - **measurement-run**: the operator's sheet (`runbook.md`) held by
    `tests/test_baseline_runbook_guards.py` — ten properties (flags against the door's own
    parser, absolute writable paths, one worktree, the measured-once discipline as a refusal
    never a rerun, the machinery verified on fixtures first, the 32B resolution with § 7.3
    open, the publishable zero/coverage outcomes, the killed-run behavior), watched failing
    against a deliberately wrong stub sheet first.
- **The number is unspent.** The measurement itself is the operator's single GPU pass, exactly
  once, per the runbook — no figure about a model appears anywhere this unit produced.
  `PREREGISTRATION.md` § 7.3 stays open: the 32B is recorded as this series' pinned input,
  never a closure, and no § 10 amendment is made — the baseline is § 3 pre-authorized, not a
  new series requiring a disclosure.

## [0.8.0] - 2026-08-25

### Added

- **The held-out source-B split — P3's first aspect**
  (`docs/planning/p3-promotion-gate/heldout/`). The artifact `PREREGISTRATION.md` § 7.1 named
  open until P3 exists, fixed before it scores anything: `src/whetstone/loop/heldout.py` holds
  the pre-committed rule — three terciles over the 66 source-B tasks ordered by the stratum
  document's per-task difficulty (files / hunks / added+deleted, reused as the ordering key,
  never a new axis), a floor of 10 held-out tasks and 2 per band, and per-band selection by
  `sha256(split_seed, task_id)` with the seed a declared constant — and
  `tasks/heldout/source-b.json` (schema `whetstone-heldout/1`) declares the membership — 12 of
  66, four from each band — sealed by a rule digest and a document digest the loader refuses a
  hand-edit of. The loader is fail-closed by name (unknown fields, duplicated memberships,
  members the document refused rather than measured, digest mismatches, and
  empty/whole-corpus/floor-unmet splits), the door is
  `python -m whetstone.loop.heldout --corpus ... --out ...` with a gitignored `--out` refused
  by name, the membership recomputation test re-derives the document from the machine corpus
  field by field (skipping in CI with the reason named), and the locality canary holds — the
  document carries counts, bands and ids, never task contents. `PREREGISTRATION.md` § 10.7
  (Type 1, dated 2026-08-24) closes § 7.1 with the split size, the stratification rule and the
  document location, committed before the split is used to score anything; §§ 7.2 and 7.3
  remain open.

- **The never-regress promotion gate — `whetstone gate`, P3's third aspect**
  (`docs/planning/p3-promotion-gate/gate-core/`). The core-loop element ③ now exists:
  `whetstone gate --candidate X --incumbent Y --heldout <doc>` scores both checkpoints on the
  held-out source-B membership (plus source A in full) through the STRICT verifier and returns
  exactly one of the three exits the roadmap fixes (`docs/ROADMAP.md:420-427`): `promoted` → 0,
  `rejected` → 1, `UNVERIFIED` → 3, refusals → 2 — no fifth code. The body lives in
  `src/whetstone/loop/gate.py` (EXEMPT on the `loop` precedent), the decision core is a pure
  function over two per-task outcome maps (`promote iff solved_new > solved_old AND regressed
  == 0 AND unverified == 0`), and everything it relies on is composed by identity: both
  checkpoints re-hashed through `sft.verify_checkpoint` (`CheckpointUnverified` refuses naming
  the checkpoint), the held-out document through aspect 1's fail-closed loader, scoring through
  `bakeoff.scoring.score` with `sampler_for(1)`'s greedy sampler (a single-draw gate eval and
  the bake-off are one experiment), per-task verdicts through `verify.verdict.reduce`
  (UNVERIFIED above PASS), and the single definitions of solved and unverified
  (`Outcome.SOLVED`, `report._UNCOVERED`). The decision table is asserted, not described:
  known-better → promoted; known-worse → rejected; equal solves → rejected by the `>` term;
  candidate == incumbent → rejected; one still-unverified task → the whole eval is `UNVERIFIED`;
  a regression rejects even with a solved gain. Source A is reported beside source B with both
  denominators disclosed, coverage is the sibling rule (unverified stays in the denominator),
  and the unverified rate appears as a count over its denominator. The promotion record is the
  gitignored `runs/promotions/<id>.json` (schema `whetstone-promotion/1`): both re-hashed
  digests, the held-out document digest, per-side verdict counts over both denominators, the
  decision with its counts, the retry discipline's fields (see the entry below), tool versions,
  `recorded_on` (an input, never the clock); a runs root inside `reports/` is refused by
  `_refuse_published_root` imported by identity. The partition guard grew test-first from one
  documented function-local edge into the exempt package to exactly two — `whetstone.loop.night`
  and `whetstone.loop.gate` — each watched failing against a planted module-scope import, a
  third failing the build. `gate_engine` (base + LoRA adapter via `mlx_lm`) is the one new
  machine seam, smoke-tested only — every test runs the stub engine against fixture
  checkpoints. **The gate has not been run on real checkpoints** — the fixture pair proves the
  three-exit differential, and the operator's sheet (a later aspect) scripts the first real
  evaluation.

- **The gate's retry discipline — P3's fourth aspect**
  (`docs/planning/p3-promotion-gate/retry-discipline/`). `unverified == 0` is the honest term
  in the gate rule, and a gate demanding exactly zero of a real machine would never fire, so a
  held-out task that reached **no verdict** is scored again up to `R` times — `RETRY_COUNT = 3`
  in `src/whetstone/loop/gate.py`, a declared module constant and never a flag — and a task
  that verifies on retry is verified. What makes it safe is what it cannot do. It never retries
  a **verdict**: the predicate is `report._UNCOVERED` by identity, so `NO_DIFF`, `NOT_APPLIED`,
  `NOT_SOLVED` and `OUT_OF_SCOPE` are final, and a deliberately credulous predicate
  ("anything not SOLVED") is proven to promote a candidate that is not better than its
  incumbent, watched failing first. It never re-generates: `_Replay` answers exactly the
  recorded completion of the first attempt and raises `RetryInputsChanged` on any other prompt,
  and the base is measured as being asked each prompt exactly once however many times a task is
  scored — so *identical inputs* is a check the code performs rather than a property argued
  from greedy sampling. A task with no recorded completion (`UNPROVISIONED`, `NO_ORACLE` —
  neither reaches the generator) is never retried at all: there is nothing to replay, and it
  keeps the eval `UNVERIFIED`, which is the honest direction. The budget is per task, not per
  run; a task still without a verdict after `R` retries keeps the **whole evaluation**
  `UNVERIFIED` — not promoted, not rejected; and the retry sequence is asserted deterministic
  down to the recorded evidence on disk. The promotion record now carries all three retry facts
  (the declared `R`, every task the retry fired on with what it took, and the set that outlasted
  the budget — hashes and verdicts only, never contents), and `whetstone gate`'s output carries
  an **unconditional** liveness line: `R`, what was spent, and the unverified count over its
  denominator, from the first evaluation onward. `PREREGISTRATION.md` § 10.8 (Type 1, dated
  2026-08-25) closes § 7.2, stating that `R = 3` is declared a priori rather than derived — no
  unverified rate has been observed, because no gated evaluation has run — and that its revision
  path is a further dated amendment grounded in a measured rate, never a code edit alone; § 7.3
  remains open.

- **`whetstone check-leakage` — P3's fifth aspect**
  (`docs/planning/p3-promotion-gate/check-leakage/`). The roadmap's own exit criterion
  (`docs/ROADMAP.md:449-450`), kept separate from the exclusion it proves: the night drops the
  held-out ids at its partition seam, and a behaviour nobody checks is a claim.
  `whetstone check-leakage --run <runs/id> --heldout <doc>` exits 0 when a night's training set
  and the held-out membership are disjoint, 1 with the leaked task **named**, and 2 on a refusal
  — no fifth code, and no `UNVERIFIED` exit, because the command reads documents rather than
  running anything. A leak is a named violation and the disclosure says what it is evidence of —
  a regression in the partition seam, not something to fix by dropping the examples after the
  fact. Ids and examples are counted in their own units, both sources are reported over their own
  denominators with source A's overlap measured rather than assumed, and a night that trained on
  nothing is "disjoint by truth" in those words. The subject is `runs/<id>/dataset.json` — what
  was actually trained on — and the ledger is read only to identify the directory as a night's
  run. An unreadable dataset is refused rather than treated as empty, a third source name is
  refused rather than filed under one of the two, and the held-out document goes through its
  fail-closed loader before any comparison: a membership edited without regenerating the digest
  is refused. The reward-path partition guard grew to exactly three documented function-local
  edges (`night`, `gate`, `check_leakage`), proven able to fail against a planted fourth and a
  planted module-scope import.

- **The gate runbook — P3's sixth aspect, completing the unit's machinery**
  (`docs/planning/p3-promotion-gate/gate-runbook/`). The operator's sheet for the first gated
  evaluation, held by `tests/test_gate_runbook_guards.py`: flags checked against the shipped
  parser, every path absolute, one worktree and no stale one, the retry budget compared with
  `gate.RETRY_COUNT` **by identity**, the promotion record's home by identity, the machinery
  verified on the fixture suites before the real pair, the liveness sentence stated as a count
  over its denominator, and the `UNVERIFIED` exit stated as a published outcome — with the sheet
  forbidden from telling the operator to rerun until an evaluation verifies. Watched failing
  against a deliberately wrong stub first. The sheet also records what the machinery leaves to
  the operator: the first gated evaluation needs two nights, the § 3 baseline measurement is not
  performed here, and a killed run resumes nothing (the record writer overwrites at its
  `--run-id`, so a re-run uses a fresh one). **The gate has not been run on real checkpoints** —
  the three exits, the retry discipline and the refusals are proven against fixture checkpoints
  and the stub engine, and whether the gate can fire on a real machine is unmeasured.
  `docs/ROADMAP.md` § 10 marks the held-out split and `R` closed, each pointing at its amendment.

## [0.7.0] - 2026-08-20

### Added

- **The nightly improvement loop — P2's first slice, and the project's namesake.**
  `whetstone run --night` (`docs/planning/p2-rollouts/`) draws `K` seeded attempts per task
  under the hardened generation contract, keeps **only** the rollouts the STRICT verifier
  passed, and LoRA-SFTs the base on those, writing `runs/<id>/` (a ledger of the pinned
  seeds, model revision, task set and tool versions; the selected dataset; the per-draw
  journals and transcripts) and — when the night selected anything and the declared capacity
  probe fits — a hashed candidate under `checkpoints/<id>/`. All four P2 exit criteria are
  asserted as tests rather than described: the door produces both directories, **every**
  training example carries a recorded strict-PASS verdict, two nights at one seed produce a
  byte-identical training set, and the ledger records the pinned inputs. The new package
  `src/whetstone/loop/` is partitioned `EXEMPT` on the `bakeoff` precedent and **composes
  rather than re-decides**: `freeze`/`Sealed`/`Recording`/`Retry`, `control.probe`,
  `harness_status`, `sweep.rankable`, `Journal`, `Transcript`, `load_weights` and the single
  definition of *solved* (`report.tally`'s `Outcome.SOLVED`) are all imported by identity.
  The one new seam is the sampled draw: `K = 8` is a declared constant and never a flag
  (raising it is the roadmap's named response to a low yield, as a diff before a night), the
  per-attempt seed is `sha256(run_seed, task_id, attempt)` — never the builtin `hash`, which
  is process-salted and would have made the determinism criterion a statement about
  `PYTHONHASHSEED`, asserted by a cross-process test — and `sampler_for(1)` returns
  `mlx_runtime.greedy_sampler` by identity, so a single-draw night and the bake-off are one
  experiment. `Draw` wraps outermost, so a retry re-asks *within* a draw and consumes no new
  seed; one journal and one transcript live **per draw index**, because both are keyed
  `(candidate, task)` and `K` draws of one task would otherwise collapse to the last; the
  control arm runs once per task and is shared across the draws, and a resumed night reuses
  the recorded probe rather than taking a second one. `cli.py` gains this repository's one
  edge from a guarded root into an exempt package — a single **function-local** import of
  `whetstone.loop.night` inside the night handler, so `whetstone verify` never loads a model
  — and `tests/test_reward_path_scope_is_partitioned.py` asserts it is the only such edge
  **and** that it is function-local, both watched failing against planted imports. The
  refusals are the substance: `UNVERIFIED` is not training data and neither is anything else
  (the trainable partition is enumerated against `Outcome` and asserted complete), an example
  must carry `SOLVED` *and* a recorded strict `PASS`, a win from an unproven control arm is
  refused by name, a zero-strict-PASS night writes no checkpoint and states the empty outcome,
  the LoRA capacity probe is declared before it ran with the memory fallback pre-committed on
  (exceeding its headroom is a published capacity finding, not a constant to edit), a valid
  split below its declared floor is *no valid split* stated verbatim in the checkpoint's
  provenance, and the checkpoint is hashed weights-style with a re-verify so P3's gate can
  check the bytes it compares. **Nothing is published**: a night's counts live only in its
  gitignored run directory, the ledger and dataset documents carry hashes and verdicts and
  never contents (canaries plant donor source text and assert it cannot reach either),
  `reports/` gains no directory, and no `PREREGISTRATION.md` § 10 amendment is made because
  § 10 discloses published series and this unit publishes none. **The night has not been
  run** — the operator's sheet is `docs/planning/p2-rollouts/night-door/runbook.md`, held by
  `tests/test_night_runbook_guards.py` and watched failing against a deliberately wrong stub
  sheet.

### Added

- **The larger-base arm ran, and the fork has its first positive result.** The roadmap's
  named second response (`docs/ROADMAP.md:387-389`), executed end to end
  (`docs/planning/larger-base-arm/`): the probe pass (D7) settled the ROADMAP § 10 capacity
  question by measurement, the arm scored
  `mlx-community/Qwen2.5-Coder-32B-Instruct-4bit` on the declared source-B set under the
  hardened contract § 10.4 discloses, and the 32B produced the **first nonzero strict-PASS
  yield the harness has ever measured** — so the pre-committed fork rule routes the next
  unit to P2's first slice (rollouts + expert iteration), and the finding names the 32B as
  the first candidate with evidence (base selection itself closes § 7.3 only by a Type 1
  amendment before P3's baseline). The published home is `reports/larger-base/` (schema
  `whetstone-larger-base-report/1`), rendered by the report door's third mode
  `--render-larger-base-report`; the one-home guard admitted it on the changed-candidate-set
  argument, and `PREREGISTRATION.md` § 10.6 (Type 2, 2026-08-15) declared the series
  non-comparable before any figure existed for it. Two disclosures in the finding: the
  material unverified rate (a timing property of the 32B's ~6 tokens/second against the
  verification timeout — the P3 retry discipline is the named response) and the one field
  correction the run surfaced (the post-run chain's autopsy stem did not match the
  journal's run name, the comparison refused it by name, and the guard now pins the
  alignment, watched failing first). No figure about a model appears anywhere outside the
  report home and the gitignored breakdown home.

## [0.6.0] - 2026-08-14

### Added

- **The stratum-probe runbook and its guards.** The fourth aspect of the easier-stratum
  probe (`docs/planning/p2-easier-stratum/probe-run/`), Phase 1: the operator's sheet for
  the stratum probe — `runbook.md` — opens with the candidate resolution (A2), decided
  before the run from the stored pre-analysis ceiling document: the 14B and 3B candidates
  retained on their measured retry-eligible ceilings, and
  `mlx-community/Qwen2.5-Coder-7B-Instruct-4bit` — retry-eligible 0, ceiling 0 in both
  stored runs, its `im-start-loop` wall — excluded by name under the pre-committed rule
  (`prd.md:93-103`); the arm command runs the hardened contract (`--stratum`, `--retries`,
  the five declared dev ids, `--only` × 2, absolute writable paths) from the primary
  checkout; and the post-run chain is written out — attribution → autopsy → the mandatory
  pre-analysis extension over all four autopsy documents → the probe's own comparison → the
  stratum-report door. The guard is extended, never parameterized (A1):
  `tests/test_probe_runbook_guards.py` imports the parse helpers from
  `tests/test_runbook_guards.py` by identity (asserted `is`; the pinned module is
  byte-untouched) and re-binds only `RUNBOOK` and `STALE_WORKTREES`, pinning the same seven
  properties (absolute writable paths, every arm flag in `build_parser`, worktree-shaped
  project targets, exactly one worktree everywhere, arm CWD at the primary, no stale worktree
  names, an anti-vacuity parse) plus the A2 resolution property — every `--only` value is a
  name the resolution block records, the excluded name appears in no `--only` value, and the
  block states the zero-ceiling rule. Watched failing first against a deliberately wrong stub
  runbook (relative writable paths, no `--stratum`, a stale worktree name) before the real
  sheet existed. The probe itself is operator-executed (Phases 2–4); no figure about a model
  appears anywhere outside the report home and the gitignored breakdowns.

- **The easier-stratum probe's report home.** The third aspect of the easier-stratum probe
  (`docs/planning/p2-easier-stratum/stratum-report/`): `report.build_stratum_report` /
  `write_stratum_report` render the probe's three-artifact document (schema
  `whetstone-stratum-report/1`) — the declared source-B set scored under the hardened
  contract, restricted to the pre-committed stratum; per-candidate rows over the harness's
  own denominator (via `_row`, by identity); the `_NON_COMPARABILITY` sentence beside the
  changed-task-set declaration; the contract's fields (retry budget, retry template digest,
  diagnosis vocabulary digest, retrieval, dev subset); both pointer sentences (the committed
  stratum document and the gitignored breakdown home — named, never restated); the token
  spend; and the declaration-only state ("**No count is measured here: the probe has not
  run.**"), generated by the writer, never hand-typed. The report door's second mode
  (`--render-stratum-report` in `comparison.py`) takes exactly one arm group, reuses
  `build_contract_arms` unchanged so its refusals (missing journal, empty journal, no
  `INTACT` control probe) hold by identity, refuses zero or two groups by name, and requires
  `--stratum-doc` as a pointer it never parses; `--render-report` and its refusals are
  untouched, and the two modes are mutually exclusive in effect. The one-home guard moved a
  third time, only on the changed-task-set argument in both docstrings: the task set is one
  of the five pinned inputs, the probe scores a different task set under the same hardened
  contract, so its figures are a new series declared non-comparable to both existing homes,
  and each directory is the only home of its own. The disjointness guard now scans all six
  existing artifacts, with the planted-overlap control proven able to fail.
- **`PREREGISTRATION.md` § 10.5** (Type 2, dated 2026-08-14): the easier-stratum probe
  scores a changed task set under the hardened contract; the three reports are declared
  non-comparable (the baseline differs in task set and contract, the hardened arm in task
  set alone); `reports/easier-stratum/` is the only home of the probe's figures, and the
  probe is a yield test — not the pinned baseline, not the held-out split. With its row in
  the amendment log; nothing above § 10 was edited, no placeholder, no proportion in any
  spelling. The committed `reports/easier-stratum/` artifacts are the declaration, holding
  no count until the probe runs and the door renders figures into it.

- **The run-side stratum filter.** The second aspect of the easier-stratum probe
  (`docs/planning/p2-easier-stratum/stratum-filter/`): the bake-off run now accepts
  `--stratum PATH` and scores exactly the committed stratum's tasks from the loaded source-B
  corpora. The document is a pinned input, consumed through aspect 1's loader by identity
  (imported, never copied, asserted `is`), and `include_stratum` applies the membership
  against the loaded private corpus at the partition seam, before the contract is frozen, so
  the sealed prompt set and the scored set cover the subset automatically. The loader's
  membership checks are completed where they stopped: unknown fields, duplicated membership
  entries, and members the rule refused rather than measured are each named refusals, and a
  membership id matching no loaded private task is refused with the loaded ids. The dev-subset
  overlay applies on top (dev ∩ stratum is exclusion, never refusal), an empty scored private
  set after the overlay is refused before freeze, source A is always scored in full, and the
  report's task-set sentence names the stratum document and its membership count. A run
  without the flag is byte-identical to today's run, reproduced by the byte-identity test.
  Doctored documents — membership edited with a stale digest — are refused rather than
  trusted, watched failing against a deliberately credulous loader first; a fully regenerated
  document passes by design, with the dev member it smuggles proven excluded end-to-end.

- **The pre-committed difficulty rule and the easier-stratum document.** The first aspect of
  the easier-stratum probe (`docs/planning/p2-easier-stratum/`) is the task-side test of the
  fork's first arm: select the declared source-B corpus's easier tasks, pre-committed before
  any rollout. `src/whetstone/bakeoff/stratum.py` is the a priori axis — the reference fix's
  shape, measured from the donor at the task's pinned commits, reusing `sources.changed_paths`
  and `derive.gold_patch` by identity (never copied, asserted `is`, and byte-identical to the
  control arm's own composition on all 66 tasks) — with a pre-committed band of one non-test
  file, at most two hunks and at most thirty changed lines, and the rule's own hunk/line walk
  validated as a measurement against git's `--numstat` on the whole corpus. The committed
  stratum document (`tasks/stratum/easier.json`, schema `whetstone-stratum/1`) is the pinned
  input: rule digest, band, the 66-task corpus, per-task difficulty counts, refusals, a
  19-task membership, and a document digest that refuses a hand-edited payload. The loader is
  fail-closed by name (unknown ids, degenerate memberships in both writer and loader, unknown
  schema, digest drift), and the membership recomputation test re-derives the document from
  the machine corpus field by field, skipping in CI with the reason named. The document
  carries counts only — never paths, never patch content — walked structurally with a canary.

## [0.5.0] - 2026-08-12

### Added

- **The measured format-hardening arm ran, and the before/after is measured.** The slice's
  unspent deliverable (`docs/planning/p2-format-hardening/measured-arm/`) is spent: the
  operator's GPU pass completed (`--retries`, the two donor roots, the five declared
  dev-subset ids, evidence in the sibling gitignored directory), the post-run chain ran clean
  (attribution → autopsy → comparison, zero mapping violations, the trigger mapping asserted
  by identity over every record), and `reports/format-hardening/` was rendered by the report
  door with both arms under their own contract fields and the non-comparability sentence. The
  finding (`finding.md`) records the measurement and the fork decision; no classifier count is
  restated anywhere outside the gitignored breakdown home
  (`runs/format-hardening-preanalysis/comparison.md`).
- **The arm's writable paths are absolute, and a guard holds them there.** The first launch
  died with `HarnessNotProven`: a relative `--workspace` made every environment build fail
  (`FileNotFoundError` on `workspace/digest/checkout` — provisioning subprocesses do not share
  the run's CWD), every rollout `UNPROVISIONED`, zero controls `INTACT` — halt condition 1,
  the worktrees skill's documented pitfall, hit in the field. The correction landed
  test-first: `tests/test_runbook_guards.py` now refuses a relative `--out`/`--workspace`/
  `--journal`/`--transcript` in the runbook's arm command (RED on the shipped runbook, GREEN
  after), and the runbook commands absolute paths under the primary's `runs/`. The dead run's
  evidence is quarantined by name, never deleted.
- **The runbook's post-run chain now includes the pre-analysis extension step.** The
  comparison asserts the trigger mapping against the pre-analysis document's per-run
  decisions, and a run without declared decisions is refused by name (exit 2, nothing
  written) — the stored ceiling document covered only the two stored runs, so the comparison
  could not run as the runbook first wrote it. The corrected chain re-runs the pre-analysis
  over all three autopsy documents (`ceiling-with-arm.json`) before the comparison, and the
  runbook names the step mandatory.
- **A refreshed runbook, guarded against the parser and against stale worktrees.** The
  operator sheet now names exactly one worktree everywhere (the previous correction had
  missed the arm command's CWD line), runs from the primary checkout via `uv run --project`,
  carries the before-you-run block (mlx extra, empty workspace, machine-level evidence),
  the killed-run restart procedure (fresh paths, quarantine by name, a `ContractChanged`
  void is not recovered), and run-time-declared `--recorded-on` values. `tests/test_runbook_guards.py`
  pins the flag surface to `build_parser` and the single-worktree structure, RED on the
  pre-refresh runbook and GREEN after.

## [0.3.0] - 2026-08-09

### Added

- **The online diff validator** (`src/whetstone/bakeoff/diffcheck.py`): the autopsy's taxonomy
  consulted at grading time, by identity — `classify_completion` and the cause and death enums
  are the autopsy's own objects, imported never copied and asserted `is` in a test, so the
  online trigger decision and the offline autopsy cannot disagree about the same bytes. The
  trigger mapping is the taxonomy, not a second git pass: `hunk-count-mismatch` and a first-hunk
  death on a bare line or the closing fence fire a retry; `well-formed`, `im-start-loop`, the
  inferred `end-of-output` truncation, `no-diff`, `unrecognised-shape`, and — until the
  measured-arm pre-analysis flips it through the one parameter that exists for exactly that —
  `header-without-hunk` never do. The diagnosis vocabulary is finite and fixed: one constant
  sentence per trigger, no format argument, no digit — a sentence with a hole would make the
  retry prompt set unbounded and the seal unfreezable — and the finiteness rule is asserted in
  the suite. The validator is classify-only: it has no authoring power and no task context, its
  own no-inference AST walk forbids `mlx`/`torch`/`transformers`/`run`, and nothing it does can
  change a byte of the diff it decides on.
- **The transcript now carries the retry.** Every attempt is a record: `Transcribed` gains
  `attempt` (one-based within the run) and `decision` (`"retry"` when a later record follows,
  `"graded"` when it is the decided record for its key), the codec is updated field by field so
  an old-schema line fails decode rather than defaulting, and `replay()` still selects the last
  record per (candidate, task) — the frozen consumers (`attribution.py`, `autopsy.py`) read the
  same transcript as ever. A last record declaring `"retry"` is refused as corruption (a run
  killed between the retry and its completion), raised, never repaired.
- **The anti-credulity proof, watched failing and sub-verdict-pinned.** A held-path edit —
  well-formed, trigger-shaped (the shape a retry fires on), and mixed with a real source fix —
  survives validator and extractor byte-for-byte and reaches STRICT, which refuses it at the
  `patch-scope` sub-verdict specifically while WEAK accepts it: the differential
  `(Outcome.OUT_OF_SCOPE, Status.FAIL, Status.PASS)` is asserted per shape, and a deliberately
  credulous validator that drops held-path hunks (using `test_blobs` as a sanitisation list,
  exactly what R4 forbids) is proven in the suite to lose that differential.
- **The AC2 pins now cover the whole reward path**: `src/whetstone/verify/`, `patch.py` and
  `attribution.py` are asserted byte-identical to `origin/master` — the `attribution.py` pin
  that was missing, added — and the pin is proven able to fail against a synthetic tree with a
  planted change in each path.
- **The autopsy** (`python -m whetstone.bakeoff.autopsy`): an offline, deterministic,
  stdlib-only classifier that reads a bake-off transcript and says which zero each rollout
  was — the content-level read the yield-probe correction demanded before a fourth fix.
  One primary cause per completion (`im-start-loop`, `hunk-dies-early` with its three
  deaths, `hunk-count-mismatch`, `header-without-hunk`, `well-formed`, the inherited
  `no-diff`, and `unrecognised-shape` named and never folded), markers as observations, and
  a fine→coarse mapping asserted per record against the run's own `attribution.json` — a
  contradiction is reported as a divergence, never reconciled. The document is written only
  under a gitignored root (refused otherwise, before anything is read), byte-deterministic,
  schema `whetstone-autopsy/1`.
- **The measurement corrected the hand-read, which is the part worth reading.** Run over
  the two stored runs (arm-a, budget-2048), the mapping assertion surfaced walk rules that
  disagreed with git's parser on the same bytes: a check that read text past the extracted
  diff (which git never parses) and misflagged applied patches; a blind spot where git's
  counter-overrun keeps parsing into "corrupt patch" while the walk saw a completed hunk;
  and a mapping gap for loop-dominated completions carrying a refused stub. Each correction
  has a fixture and was watched failing first. The corrected instrument agrees with the
  run's own attribution on every stored record and classifies both runs completely.
- **The finding** (`docs/planning/p2-diff-autopsy/finding.md`): the wall is formatting, not
  reasoning, not extraction — the candidates can write diffs git accepts and almost never
  do, so the roadmap's easier-stratum/larger-base fork is unsupported by this data, and a
  format-hardening response is what the evidence names. No figure about a model appears
  anywhere outside the gitignored breakdowns.
- **A `verify/`-untouched guard**: the first test asserting the reward path does not move
  (`git diff --stat origin/master -- src/whetstone/verify/` empty), proven able to fail
  against a synthetic tree with a staged `verify/` change, plus the autopsy's own
  no-inference AST walk over module and tests.
- **The retry prompt and the budgeted retry wrapper** (`src/whetstone/bakeoff/retry.py`):
  the convert half of the format-hardening response, on top of the aspect-1 validator. The
  retry prompt is a pure function of `(first-attempt prompt, trigger)` — the first prompt,
  a fixed retry instruction, and exactly one sentence from the finite diagnosis vocabulary,
  never the prior completion — so every retry prompt a retried run may issue is pre-rendered
  at freeze time (`freeze(..., retry=True)` folds `retry_prompt(render_prompt(...), trigger)`
  per task per trigger into the same `posed` map via `setdefault`) and the contract SHA
  covers the whole retry vocabulary. `Retry` is a `Generator` wrapper — the one-method seam
  is not widened — that issues at most two retries per (candidate, task) (`RETRY_BUDGET`,
  three generations total), only on the trigger shapes the validator names, and returns the
  last completion; the decision is `trigger_of(classify_completion(text))` by identity, pure
  and replayable. Every attempt is recorded: the wrapper writes one record per attempt with
  its own `prompt_sha256`, its one-based `attempt`, and its `decision` (`"retry"` when a
  later attempt follows, `"graded"` for the decided record), filed under the task the prompt
  was posed for. A mid-run edit of the retry vocabulary raises `ContractChanged` through the
  seal and aborts the run, like any other template edit — asserted end-to-end through
  `freeze` + the wrapper, with the retry prompts proven sealed by an instrumented engine.
  Retries are off by default (`conduct(..., retries=False)`), composed only when
  `--transcript` names a file, and a retries-disabled run's contract is byte-identical to
  the baseline's. The retry path has its own no-inference AST walk (no `mlx`, no `run.py`,
  no `scoring`), and `retry_template_sha256()` is the digest aspect `contract-report`
  publishes.
- **The generation contract now tells two contracts apart by their published fields.**
  `GenerationContract` gains `retry_budget` (`RETRY_BUDGET`), `retry_template_sha256` (a
  digest of the retry instruction plus the sorted diagnosis sentences), a
  `diagnosis_vocabulary_version` (a digest over the sorted sentences alone, computed by the
  validator's own `diagnosis_vocabulary_sha256()`), and `retrieval` — today `"oracle"`, the
  machine-readability fix (yield-probe D9). A retries-disabled run's contract keeps the
  no-retries shape (budget 0, blank digests), so it stays byte-identical to the baseline's;
  a retried run's declares the whole machinery. The committed baseline sidecar predates all
  four fields and still parses: `GenerationContract.parse` defaults `retrieval` to
  `"oracle"` and the retry trio to the no-retries state, and the baseline report.json keeps
  reading unchanged.
- **The format-hardening report** (`reports/format-hardening/`): a second home, on the D6
  argument. `report.build_contract_comparison` renders both arms' verdict counts under their
  own contract fields, the non-comparability sentence, per-arm token spend, and a pointer to
  the gitignored breakdown home — never restating a classifier count (`finding.md:89-92`).
  The committed artifacts are the declaration: no count, no arm, until the measured arm
  renders them. The one-home guard moved a second time, only with the D6 argument in both
  docstrings (`test_report.py` and its opposite-sign twin in `test_transcript_locality.py`):
  the two directories measure different generation contracts and are declared non-comparable,
  so neither is a competing home for the same figure. `reports/baseline/` is untouched.
- **`PREREGISTRATION.md` § 10.4** (Type 2, dated 2026-08-09): discloses the hardened
  contract — retry budget of two, retry template digest, diagnosis vocabulary digest,
  retrieval stays oracle, a new declared dev subset — and declares the two reports
  non-comparable, with its row in the amendment log. Nothing above § 10 was edited, no
  placeholder, no proportion in any spelling; the dev-subset mechanism is proven as three
  layers (exclusion from both sources before anything runs, `UnknownDevSubset` refusal,
  `ScoredDevSubset` backstop).
- **The retry-eligible pre-analysis** (`src/whetstone/bakeoff/preanalysis.py`): the offline,
  stdlib-only, deterministic read of the stored autopsy outputs (schema
  `whetstone-preanalysis/1`, refused under any published path, its own no-inference AST
  walk) that applies the validator's own trigger mapping by identity and counts the
  retry-eligible ceiling per candidate before any GPU is spent. Run over the two stored
  runs: the retry-eligible subset of the stored parse refusals is a large majority, and one
  candidate's ceiling is zero — its `im-start-loop` wall, a per-candidate finding. The
  numbers live in the gitignored `runs/format-hardening-preanalysis/ceiling.json`, their
  only home. The ceiling is material, so the arm's halt condition did not fire.
- **`--retries` on the run CLI**: the retry switch existed in `conduct` but was unreachable;
  the flag is exposed with parser and wiring tests watched failing first, off by default so
  an unflagged re-run stays the baseline contract.
- **The hardened-arm runbook** (`docs/planning/p2-format-hardening/measured-arm/runbook.md`):
  the operator's command for the arm — the donor roots (`donor-b`, `donor-a`), five
  declared dev-subset ids verified against the corpus, the journal and transcript in a
  sibling evidence directory (the harness refuses a transcript under `--out`), the halt
  conditions, and the post-run attribution/autopsy commands. The arm itself has not run;
  the measured before/after cause breakdown is unspent until it does, and nothing here
  claims a figure it didn't produce.

## [0.4.0] - 2026-08-10

### Added

- **The before/after comparison** (`src/whetstone/bakeoff/comparison.py`): the runbook's
  Phase 3 tooling, now existing — journals, autopsy documents and the pre-analysis ceiling
  document into the per-candidate before/after breakdown (schema `whetstone-comparison/1`,
  refused under any published path, its own no-inference AST walk). The trigger mapping is
  re-derived by identity and asserted against the pre-analysis's own decisions — a
  contradiction is a named violation with a nonzero exit, never reconciled — the control
  discipline is enforced (no `INTACT` probe, no counts), and the D6 denominators are
  disclosed side by side (rollout records vs classified completions, plus the dev-subset
  exclusion a hardened contract declares), never fused. Run over the two stored arms, the
  assertion held over every record — no violations — byte-identical on re-invocation; the
  markdown render lives at the runbook's named home
  (`runs/format-hardening-preanalysis/comparison.md`), gitignored, the only home of the
  numbers.
- **The report door** (`--render-report` in the same module): the first production caller of
  the shipped two-contract writer — journals and contract sidecars into
  `build_contract_comparison`/`write_comparison` by identity, so the post-run assembly of
  `reports/format-hardening/` is one command. A missing journal, an unproven control, or
  zero arms is refused by name — the committed declaration is never re-rendered, and a
  half-truth render is refused; `--recorded-on` is declared by the operator, never read from
  a clock.
- **The measured-arm finding** (`docs/planning/p2-format-hardening/measured-arm/finding.md`),
  closing the slice: the before/after read is now a measurement end to end — the per-candidate
  walls in words, the numbers in the gitignored breakdowns — and the pre-committed hold: the
  arm itself has not run, the before/after stays unspent until it does, and nothing published
  claims a figure the arm didn't produce.


## [0.2.0] - 2026-08-06

**The first published release.** P1 complete — the reward, the contract it grades against, the
first corpus of real tasks, and the bake-off that closes the phase — plus the measurement
instrumentation that followed it. Figures about a model now exist, and `reports/baseline/` is
their only home: nothing in this file restates one, because a figure quoted twice is a figure that
can disagree with itself.

`0.1.0` below was the scaffold. It was never tagged and never published, so this is the first
version anyone can install.

### Added

- The verifier core (`src/whetstone/verify/`): the frozen `Task` contract, verdict semantics in
  which `UNVERIFIED` ranks above `PASS`, a Seatbelt sandbox that denies the network and confines
  writes, and the STRICT verifier — the reward — alongside the WEAK one, which is measurement
  only. Both reachable as `whetstone verify`.
- An adversarial corpus (`tests/adversarial/`) putting ten cheats through both verifiers: eight
  killed, and two reported rather than patched — special-casing the known input, and mutating a
  file a held test depends on that the manifest never declared.
- An AST guard that fails the build if any inference library is reachable from the reward path,
  scoped to the reward-path packages so it stays true once `mlx-lm` is legitimately installed
  elsewhere. Extended in this cycle to cover `src/whetstone/tasks/`, because ingestion authors
  the very boundary the reward path enforces; each guarded root is now asserted to contribute
  modules, so widening the scope cannot leave a root silently watching nothing.
- `environment` on every task manifest — a nominated interpreter and exact `==` pins, with
  ranges refused at load rather than defaulted. Without it a verdict depends on the resolution
  date: `pallets__flask-5063` declares `click>=8.0`, today's `click 8.4.2` has removed
  `CliRunner(mix_stderr=)`, four `pass_to_pass` tests fail, and a correct patch is scored FAIL.
  `tests/test_environment_pins.py` shows one task and one correct patch reaching PASS pinned and
  FAIL unpinned, resolved offline against a committed two-version index.
- A per-task interpreter, so a task is verified under the Python era it was written for instead
  of whichever one happens to be running the verifier.
- Non-canonical held test paths are refused at load — `./tests/x.py`, `tests//x.py`, a trailing
  slash, a bare `.` component, an empty path. Each is a second spelling of a held file that the
  patch-scope refusal compares against git's canonical output and never matches. Refused, never
  silently rewritten: the error names the canonical spelling and stops.
- `whetstone verify --task` accepts a directory of manifests, reducing worst-status-wins through
  the existing verdict semantics, so one `UNVERIFIED` task among passes can never exit 0. No new
  exit code. Nothing is skipped — a non-manifest entry fails the invocation loudly — and an empty
  directory is a usage error rather than a set of zero tasks that all passed.
- The `tasks/` layout, splitting what may be committed from what may not: public benchmark
  instances and the mining recipe and liveness ledger are committed; the user's own mined tasks
  never are. `tasks/README.md` states the rule and `tests/test_tasks_layout.py` asserts git's own
  answer in both directions.
- A miner for source B — the user's own repositories — turning a commit that takes an existing
  test from red to green into a task. **66 tasks minted, 45 from `donor A` and 21 from the sibling project,
  each proven live before it was kept**: FAIL with no patch, PASS under its own reference patch,
  the executed node-id set equal to the declared one, zero skips. A task that cannot be shown to
  discriminate is not written out. The manifests are the user's code and stay in gitignored
  `tasks/local/`; what ships is `tasks/recipes/<donor>.json` — the procedure — and
  `tasks/local-ledger.json`, a per-task manifest hash with the two verdicts and the tool versions
  behind them. A reader with none of the data can still count the corpus, check that every task
  was proven rather than assumed, and re-derive it against their own copy of the donor.
- The `conftest.py` floor at mint time: every `conftest.py` from the repository root down to each
  held test's directory is declared held, read at the parent commit, and a held set that omits one
  is refused by name. This **narrows** cheat 10 and does not close it — ~22% of `donor A`'s
  mintable commits (49 of 224) also touch a non-`.py` file no conftest rule would ever see — so
  the cheat stays a documented residual in the corpus and in `docs/ROADMAP.md` § 3.
- A four-gate eligibility filter for source A (SWE-bench-Lite) — format, environment,
  collectability, liveness — proving eligibility per instance instead of assuming it. **One of 300
  instances is eligible** (`pallets__flask-4045`), and all 299 refusals are committed in
  `tasks/public/ineligible.json` against the gate that refused each: 192 format, 106 environment,
  1 collectability. The rejection ledger is the deliverable; the count is its honest output, and
  one instance is not a benchmark-sized set.
- `environment.import_roots` on every manifest — the repository-relative directories holding the
  code under test — put on `PYTHONPATH` by STRICT, resolved against the run's own checkout.
- Donors whose layout cannot be read from their build configuration, and donors with no lockfile,
  are refused **by name** rather than guessed at. A wrong import root does not fail loudly; it
  fails by passing, and an unpinned donor would have its versions chosen by the date the mint ran.
- `PREREGISTRATION.md`, committed at the repository root **before any number about a model
  existed** — which is the whole of its value, since a headline rule chosen once results are
  visible describes them rather than constraining them. It fixes the headline as the change in
  STRICT-PASS **count** on the held-out source-B split, published over its denominator with
  coverage and `N` beside it and never as a rate; defines every metric before any is measured;
  carries the baseline protocol, including what it means for a changed pinned input to invalidate
  a series; and commits to publishing both sources together, with a disagreement between them
  reported as a finding rather than resolved by picking the flattering one.
- **No numeric success threshold is pre-registered, and none may be added once a number exists.**
  No baseline has been measured and no base chosen, so any bar set today would be invented — and
  one set later would be post-hoc selection wearing the costume of rigour. Three items are named
  as open instead of guessed, each with the dated amendment that closes it and the measurement it
  must precede: the held-out split, the retry count `R`, and which open base is fine-tuned.
- Five limitations disclosed in advance rather than discovered in the result: source B's
  self-selection — **and that its stated mitigation did not land**, since `donor C` was refused
  for having no `uv.lock`; source A being 1 eligible instance of 300 and reported per-instance;
  cheats 6 and 10 surviving into any reported `N`, with the verifier's bound that it confines what
  a run may write and not what it may read; source B's data never leaving the box, which limits
  what an outsider can audit; and that pre-registration is a timing control and **not** an
  independence control, this being a solo project.
- Guards in `tests/test_docs.py` holding the document shut: every section present, **no
  placeholder in any spelling** — the sibling project's `PHASE0_RESULTS.md` carried `TO-BE-FILLED` for ten days
  — **no figure about a model**, banned as glyph and as word so the rule cannot be spelled around,
  and nothing under `reports/` in a tree lacking the file. That last guard is exercised against
  two synthetic trees, because `reports/` does not exist yet and a guard nobody has watched fail
  may be passing vacuously. It proves co-existence, not ordering: a single commit adding both
  would satisfy it, and the document states that limit itself rather than letting the test read
  as stronger than it is.

- **Every `docs/ROADMAP.md` citation the pre-registration makes is resolved against the lines it
  names**, each paired with an anchor that must appear inside that exact range, and the pairing
  asserted exhaustive in both directions so a new citation cannot be added without an anchor. This
  guard exists because the slice broke it: the same commit corrected a paragraph in § 4, which
  pushed every later section down by about twenty lines, and five citations written against the
  pre-edit file pointed into the wrong section by the time it landed. An adversarial review caught
  it and nothing in the suite did, because a substring assertion does not know what line it is on.
  **A document whose stated value is that a stranger can check it cannot ship pointers that
  dissolve when their target moves.**

- **The P1 base-model bake-off** (`python -m whetstone.bakeoff.run`, deliberately not a
  `whetstone` subcommand — it is an operator tool, not part of the product surface), which closes
  the last P1 exit criterion. Three candidate open bases each produce one greedy patch per task
  through `mlx-lm`, every patch is graded by the **STRICT** verifier, and both sources are scored
  and published together. The output is `reports/baseline/report.md` with its machine-readable
  `report.json` and `cost.json`, and it is **the only place in this repository where a figure
  about a model may live**.
- **No base is selected, and the zero is published rather than re-run until it flattered someone.**
  Not one candidate solved a single task on the declared source-B set, so P1's pivot signal fired,
  `PREREGISTRATION.md` § 7.3 stays open, and the response it names is an easier task stratum or a
  larger base — never a looser verifier. The failure modes differ by candidate, which locates the
  wall rather than reporting a tie.
- **A control arm, so that a zero is a statement about a base and not about a harness.** Every
  scored task is also run with an inert patch and with its own re-derived reference fix, through
  the same harness under the same environment pins, and a run whose control arm proved nothing is
  refused before it can reach the report. It was intact on every source-B run. This is the direct
  descendant of the false PASS recorded below: the lesson there was that a verdict can come from
  outside the run, and an uncontrolled zero has exactly the same shape.
- **Two bounds disclosed in the report rather than left to be found in it.** Prompts use the
  **oracle retrieval** setting — each base is shown the non-test files the reference patch
  touches — so every count is an upper bound on what the same base would do from the bug report
  alone, and may not be compared with a figure measured without retrieval. And the **generation
  contract** (prompt template, retrieval setting, sampler, token budget, extractor) is **not**
  among the pre-registration's five pinned inputs while demonstrably moving the numbers, `N`
  included; the contract states the patch-scope rule to every candidate, which makes `N` a floor
  under a disclosing contract rather than a natural rate.

### Fixed (documentation)

- **`docs/ROADMAP.md:387` stated P1's pivot signal over a set that does not exist.** It read *"any
  held-out task"*, while `PREREGISTRATION.md:242-247` leaves the held-out split open until P3 — so
  there was no such set for the signal to be read against. The wording now names the declared
  source-B set, the change is dated in place rather than made silently, and `reports/baseline/`
  publishes the disagreement between the two documents as a finding.
- **`docs/ROADMAP.md` § 4, `CLAUDE.md`, `README.md` and this file each asserted, in the present
  tense, that this repository held no figure about a model.** The bake-off makes that false, and a
  status block
  that denies the measurement it ships beside is the failure `docs/ROADMAP.md` § 4 already records
  this project committing once. All four are corrected in the commit that lands the report. The
  roadmap's copy could not simply be deleted: `PREREGISTRATION.md` is **append-only** and cites
  `docs/ROADMAP.md:364-368` on that exact sentence, so the sentence is kept inside those five
  lines as a **quoted, dated correction** — the precedent § 4 already sets for its claim about
  The sibling project — the § 4 rewrite is line-count-neutral so no later citation shifts, and all ten pinned
  citations still resolve. `tests/test_docs.py` now asserts the claim survives in the roadmap only
  inside a blockquote and nowhere in its running prose, and that P1 records **no** criterion still
  open, both spellings of the older count being forbidden.

- Five stale `docs/ROADMAP.md:NNN-MMM` citations in `PREREGISTRATION.md`, and three
  `CLAUDE.md:NNN` citations — one in `PREREGISTRATION.md`, two in `docs/ROADMAP.md` § 11 — that
  this cycle's own insertion into `CLAUDE.md` pushed further out of place. Two further stale
  citations are **left standing and reported rather than quietly fixed**: `docs/ROADMAP.md:289`
  cites `CLAUDE.md:93` for the licence in a P0 block whose parenthetical *"the file is absent
  today"* is separately stale, and `docs/ROADMAP.md:536` quotes a `CLAUDE.md` sentence that no
  longer exists anywhere in that file — it was removed as a stale claim and `tests/test_docs.py`
  now forbids its return. Both need a decision about historical framing rather than a new line
  number, which is a different change from this one.
- **`docs/ROADMAP.md` § 4, P4 overstated a sibling project's failure.** It asserted that the sibling project's
  `PHASE0_RESULTS.md` carried 20 `TO-BE-FILLED` markers; that was exact on 2026-07-28 and false
  about ten hours later, when the document was filled and recorded a **PIVOT** — a negative
  result, published. Verified by `grep -c`: 0. A claim about another project's honesty, inside our
  own section about publishing honestly, is the worst sentence in the document to leave stale. The
  transferable lesson replaces it and is sharper: the sibling project's criteria were fixed in a **planning
  file** and never copied into the document that publishes the number before the gate ran — which
  is why `PREREGISTRATION.md` sits at the repository root and not under `docs/planning/`.

### Added

- **The bake-off keeps what a base actually wrote** (`src/whetstone/bakeoff/transcript.py`), so a
  later question about a run costs a file read instead of another night of generation. It is a
  `Generator` wrapper rather than a new parameter: the model seam is one method on purpose, and
  widening it would let implementations disagree about which one a caller uses. Composed outside
  the contract seal, so a prompt the frozen contract does not carry raises without leaving a
  completion-less row behind. `--transcript` is undefaulted and is **refused under `--out`** — a
  completion quotes the user's own private repository back verbatim, and `--out` is committed.
- **An offline attributor** (`src/whetstone/bakeoff/attribution.py`) that replays stored
  completions and says which zero each rollout was. `NOT_APPLIED` in a report means only *"git
  refused it"*, which is where a malformed diff, a mis-anchored one, a wrong path prefix and a
  budget-truncated patch all end up wearing one tag; the two that matter most — git would not read
  it, versus git read it and would not apply it — are now told apart, read-only, with nothing
  under `verify/` modified. The partition is read out of the extractor's own reasons, and a
  bijection test fails the suite if a new reason appears without a bucket, so nothing drifts into
  an "other" bin.
- **A reproduction check with its limit stated in the code.** The committed report carries
  per-candidate counts and no per-task field, and the run's journal was never committed, so a
  replay can be compared only on counts — necessary, not sufficient, since one task moving between
  two buckets while another moves back cancels exactly. A run invoked with both `--journal` and
  `--transcript` is per-task checkable afterwards, which is the reason to pass both.

- `python -m whetstone.bakeoff.run --max-tokens` and `--only`. The budget was a constant compiled
  into the runtime until a transcript measurement showed it had decided an earlier answer; it is
  already a `GenerationContract` field, so a run at a different budget discloses that in its own
  provenance block rather than resembling the run before it. Both flags refuse rather than
  resolve: a budget below one token, a `--only` name matching nothing, and one matching several
  are all errors, because each would produce a clean-looking sweep that says nothing.
- `python -m whetstone.bakeoff.attribution`, the operator end of the attributor — a transcript in,
  a per-candidate cause breakdown out, offline and with no model loaded.
- A release workflow (`.github/workflows/release.yml`). `RELEASING.md` had described tag-push as
  the mechanism while stating that pushing a tag "does nothing but create a tag"; it now exists,
  and applies this project's own promotion rule to itself — a `verify` job gates both publishing
  jobs, so a red tag publishes nothing anywhere.
- `SECURITY.md` and `CODE_OF_CONDUCT.md`, and a README that states what the reward does **not**
  guarantee at the same length as what it does.

### Changed

- **Donor repositories are named by stable pseudonym, never by name or path.** Source B is mined
  from the author's own private repositories, and their names — and in two committed files an
  absolute path from the author's machine — had reached documents this project publishes. They are
  now `donor A`, `donor B` and `donor C` throughout, with the key in `tasks/README.md`; the
  sibling verification project this repository ports its verdict semantics, sandbox approach and
  inference guard from is referred to by description. No claim, count, denominator or disclosure
  changed — only identifiers — and the redaction is logged as an amendment in `PREREGISTRATION.md`
  § 10.3 rather than made silently, because that document is append-only and the edit touched
  § 6.1's text.
- `whetstone mine` now requires `--label`, and the committed recipe is named and filled by it.
  The recipe previously recorded the donor's resolved path, which published a private repository
  name and a home directory to no reader's benefit — an outside reader re-deriving a corpus
  supplies their own donor. The flag has no default on purpose: the only default available is the
  donor's own directory name, and a leak into a committed file is not undone by deleting the line
  later. `tests/test_mine_cli.py` asserts the recipe carries neither the donor's path nor a home
  path. **A residual is disclosed rather than closed:** mined task ids are `<donor>-<sha>`, so the
  donors' own names still appear in `tasks/local-ledger.json` and `reports/baseline/`; closing
  that means re-minting the corpus and invalidating all 66 recorded manifest hashes.

### Fixed

- **A false PASS on the reward path: a task passed with no patch applied at all.** For a
  `src`-layout project the tests import by package name, resolved through the venv — and the venv
  carried an editable install rooted at the *provisioning* checkout, a different directory from
  the one the reward applies patches to. The tree under verification was never imported, so the
  verdict came from outside the run and a policy submitting nothing would have been paid. Closed
  at both ends: `import_roots` on `PYTHONPATH` ahead of `site-packages`, and provisioning with
  `--no-install-project` so no copy of the project exists for a verdict to leak into. The
  ten-cheat corpus had missed it because every fixture repository was flat-layout and none was
  installed into a venv — **the defence was the shape of the fixtures, not anything the verifier
  did.** `tests/adversarial/test_inert_checkout.py` is the regression, and it asserts the mirror
  too: the same task under its real reference patch still passes.

## [0.1.0] - 2026-07-27

The scaffold. No verifier, no reward, no loop, no gate, and no model code — P0 exists so that
everything after it can be built test-first.

### Added

- Python packaging: distribution `whetstonehq`, import package and CLI `whetstone`, built with
  hatchling. Zero runtime dependencies — the CLI is stdlib-only.
- `whetstone` console script exposing exactly two behaviours: `--help` and `--version`. No
  subcommand stubs; a command appears only when something stands behind it.
- `whetstone.__version__`, resolved at runtime from installed package metadata rather than
  written as a literal, so it cannot drift from what was built.
- A test suite (`pytest`) covering the CLI's exit codes and output, the version boundary
  between distribution and import package, the wired console script exercised in a real
  subprocess, and an anti-vacuity control over the parser's flags.
- Strict tooling from day one: `ruff` (line length 100) and `mypy --strict` over `src/`.
- Apache-2.0 `LICENSE`.
- CI on `macos-latest`, running ruff, mypy, and pytest, plus a step that installs the optional
  `mlx` extra and asserts `import mlx` actually succeeds — not merely that installation
  exited 0.

[Unreleased]: https://github.com/haqaliz/whetstone/compare/v0.2.0...HEAD
[0.17.0]: https://github.com/haqaliz/whetstone/compare/v0.16.0...v0.17.0
[0.2.0]: https://github.com/haqaliz/whetstone/releases/tag/v0.2.0
<!-- 0.1.0 has no link: it was never tagged and never published. -->
