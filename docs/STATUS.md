# Whetstone: Status Log

The full, append-only engineering status log for this repository —
what landed, when, and what each change did and did not do.
Previously the preamble of `CLAUDE.md`; moved here 2026-08-31 so the
always-loaded project context stays small. Newest entries first.

Read this when you need the history behind a decision. `CLAUDE.md`
carries the current state and the rules that still bind.

---

**The night is re-run under a fresh seed** (2027-01-02, `coder-14b-night-003`). `torch-coder-14b-4bit-night-002` returned zero strict `PASS` in 752 draws; its ledger names the response — *"raise the number of draws, never loosen what counts as a win"*. `PREREGISTRATION.md` § 10.37 (Type 1) adds one more night of the same measurement: **752 more draws** of the § 10.36 sample (46 private + the public task, `K = 16`), same base, contract, repair and host, as the fresh run **`torch-coder-14b-4bit-night-003`**, seed `20270102`, recorded-on `2027-01-02`. No other input changes. **No count has been measured under this run**; the § 3 baseline remains unspent.

---

**The Qwen2.5-Coder-14B night is a zero: no checkpoint, no candidate** (2027-01-01, `coder-14b-night-result`). `torch-coder-14b-4bit-night-002` (seed `20270101`, the § 10.36 Linux sample of 46 private + the public task, `K = 16`, **752 draws**) completed with **zero strict `PASS`** — `NO_DIFF` 500 (66.5%), `NO_ORACLE` 160 (21.3%), `NOT_APPLIED` 64 (8.5%), `NOT_SOLVED` 22 (2.9%), `UNVERIFIED` 6 (0.8%) — with every control `INTACT` (752/752). It selected no strict-`PASS` rollout: no training set (dataset digest `63861735474cec9a199d74322fd77bfb00e75ff2d457fe842e94270b5e19b537`, 0 examples), **no checkpoint**, so there is nothing to gate, card or fuse, and the § 3 baseline remains unspent. The first night, `torch-coder-14b-4bit-night-001` (832 draws, the 52-task corpus), is void: `HarnessNotProven` on 5 private tasks (§ 10.36). Ledger: `docs/planning/coder-14b/evidence/ledger-night-002.json` (SHA-256 `9d63bf91…`, digest `8594f7ba…`); finding: `docs/planning/coder-14b/finding.md`.

---

**The night sample excludes the five tasks the Linux host cannot pass the control arm on** (2027-01-01, `coder-14b-night-002`). `torch-coder-14b-4bit-night-001` (seed `20261231`) drew all 832 draws of the 52-task corpus and then refused with `HarnessNotProven`: the control arm found the harness broken on **5 of 51 private tasks** — `donor-b-c57246c7841a`, `donor-b-cc7d3f520f1c` (Darwin-only, § 10.28), `donor-b-d900ada906a3`, `donor-b-ee0841a837c9` (belay Seatbelt-only) and `donor-a-10476d50e5e8` — each reduced to FAIL under its own reference patch on this Linux host. No ledger, dataset or checkpoint was written; the night is void. `PREREGISTRATION.md` § 10.36 (Type 1) pins the sample as the 51 private + public corpus minus those five: **46 private + the public task = 47 tasks × `K = 16` = 752 draws**, with the five dev ids and the 12-member held-out document unchanged, as the fresh run **`torch-coder-14b-4bit-night-002`** (seed `20270101`, recorded-on `2027-01-01`), same base, contract, repair, host and gate. Operator sheet: `docs/planning/coder-14b/night.md`. **No count has been measured under this night** and the § 3 baseline remains unspent.

---

**The Qwen2.5-Coder-14B probe is a GO** (2026-12-31, `coder-14b-go`). `torch-coder-14b-4bit-001` (seed `20261231`, `Qwen/Qwen2.5-Coder-14B-Instruct` @ `aedcc2d42b622764e023cf882b6652e646b95671`, rented droplet `test-RAG`, RTX 6000 Ada 48 GB, § 10.35; 4-bit NF4 / bf16 compute, `torch 2.14.1+cu126`, § 10.31 prefill + § 10.32 apply repair, `R = 2`) completed the 304-draw near-miss sample: **304/304 draws, `SOLVED` 1** — the strict `PASS` is `donor-a-4731e32044c5`, attempt 12 — with `NO_DIFF` 254 (83.6%), `NOT_APPLIED` 33 (10.9%), `NOT_SOLVED` 12 (3.9%), `UNVERIFIED` 4 (1.3%). Every control `INTACT`, `check-probe` `PROCEED`. § 10.28's GO rule — at least one strict `PASS` in 304 draws — is met: **a GO**, the green light for the night on this base, not a model. The ledger is `docs/planning/coder-14b/evidence/ledger.json` (SHA-256 `a98d82c3…`, content digest `4decbd72…`), the finding is `docs/planning/coder-14b/finding.md`; every figure is non-comparable to the 8B and MPS series and the § 3 baseline remains unspent.

---

**The series moves to Qwen2.5-Coder-14B-Instruct at 4-bit** (2026-12-31, `coder-14b`). `torch-8b-pascal-4bit-006` completed § 10.31's prefill and § 10.32's apply repair on the 304-draw near-miss sample with **zero strict `PASS`** (`NOT_APPLIED` fell 86.5% → 64.1%, `NOT_SOLVED` rose 10 → 45; § 10.32's next branch is a code-specialised base). `PREREGISTRATION.md` § 10.35 (Type 1) pins **`Qwen/Qwen2.5-Coder-14B-Instruct`** at revision `aedcc2d42b622764e023cf882b6652e646b95671` (Apache-2.0, 14.77B, `Qwen2ForCausalLM`) on the § 10.34 host class (one 48 GB CUDA card on a rented DigitalOcean GPU droplet; the dated egress waiver extended and the droplet destroyed after), `torch 2.14.1+cu126`, **4-bit NF4 / bf16 compute** via the `quantize.json` sidecar, § 10.31 prefill + § 10.32 apply repair (`R = 2`), the § 10.28 sample (18 private near-miss tasks + the public task, `K = 16`, **304 draws**, `--probe 18`, the 12 held-out excluded), fresh run **`torch-coder-14b-4bit-001`**, seed `20261231`, GO iff at least one strict `PASS`. The Mac cannot host it (weights 29.54 GB > the 28.1 GB MPS headroom; the 4-bit path was measured unusable on MPS, § 10.22). Operator sheet: `docs/planning/coder-14b/probe.md`. **No count has been measured under this series**, every figure is **non-comparable** to the 8B Pascal series, the MPS series and any bf16 figure, and the § 3 baseline remains unspent.

---

**The § 10.32 apply-repair probe is NO-GO** (2026-12-31, `pascal-4bit-10.32`). `torch-8b-pascal-4bit-006` (seed `20261230`) ran the 304-draw near-miss sample on a rented DigitalOcean GPU droplet (`RAG-test`, RTX 6000 Ada 48 GB, § 10.34) under the § 10.31 generation contract and § 10.32's apply-error repair (`R = 2`): **304/304 draws, 0 strict `PASS`, 4 `UNVERIFIED`** — `NOT_APPLIED` 195 (64.1%), `NO_DIFF` 60 (19.7%), `NOT_SOLVED` 45 (14.8%), every control `INTACT`, `check-probe` `PROCEED`. The repair took `NOT_APPLIED` from 86.5% to 64.1% and lifted `NOT_SOLVED` from 10 to 45, but converted nothing to a strict `PASS`. § 10.28's GO rule is not met: a **NO-GO** and the lever returns to a human; the next lever is a code-specialised base or a different approach, never a looser verifier. The ledger is `docs/planning/pascal-4bit/evidence/ledger-10.32.json`, the finding is `docs/planning/pascal-4bit/finding.md`, and the droplet was destroyed after archiving (waiver § 10.34).

---

**The measurement moves to a rented DigitalOcean GPU droplet under a recorded egress waiver** (2026-12-30, `do-host`). The free-Colab and Kaggle paths of § 10.33 could not verify — their containers deny the unprivileged user namespaces `bwrap` needs — so the founder directed the same measurement onto a **rented DigitalOcean GPU Droplet, `RAG-test`**: **one NVIDIA RTX 6000 Ada (48 GB, `sm_89`)**, Ubuntu 24.04, region `tor1`, created with `doctl` (the L40S class was unavailable in every region that day; the RTX 6000 Ada is the same 48 GB at the same $1.57/hr). Because the private corpus now sits on the rented droplet, `PREREGISTRATION.md` § 10.34 (Type 1) records the **explicit, dated waiver** of `CLAUDE.md`'s **no data egress** default and of § 10.28's "founder's own host" clause, granted by the founder on **2026-12-30**: the **66 private manifests**, the **two donor repositories as git bundles** and the fetched **weights** live on the founder's own rented droplet for the duration, and the droplet is **destroyed** after the measurement; only the ledger and documents are archived. The fresh run is **`torch-8b-pascal-4bit-006`** (seed `20261230`); the x202 run stopped at 169 of 304 draws and `-005` never wrote a ledger. On one `sm_89` card the 4-bit base needs neither § 10.30's three-GPU layer range nor § 10.29's chunked-SDPA shim — memory-efficient SDPA exists there — while the `quantize.json` sidecar, the **4-bit NF4 / bf16** precision and **`torch 2.14.1+cu126`** are unchanged. The generation contract is § 10.31, the repair is § 10.32 (`R = 2`), and the sample and GO are § 10.28's: 18 private near-miss tasks + the public task, `K = 16`, **304 draws**, `--probe 18`, GO iff at least one strict `PASS`; the 12 held-out are excluded. The operator sheet is `docs/planning/pascal-4bit/droplet.md`. **No count has been measured on this host**, every figure is **non-comparable** to x202, MPS and any bf16 figure, and the § 3 baseline remains unspent.

---

**The measurement moves to a free Google Colab T4 under a recorded egress waiver** (2026-11-30, `colab-host`). The founder stopped the x202 run at 169 of 304 draws, with no ledger and no result, and directed that the same measurement continue on the **Google Colab free tier — one T4, 16 GB, `sm_75`** — as the fresh run **`torch-8b-pascal-4bit-005`** (seed `20261130`). Because the private corpus now leaves the machine, `PREREGISTRATION.md` § 10.33 (Type 1) records the **explicit, dated waiver** of `CLAUDE.md`'s **no data egress** default and of § 10.28's "founder's own host" clause, granted by the founder on **2026-11-30**: the **66 private manifests** and the **two donor repositories as git bundles** are uploaded to the founder's own **Google Drive** for the duration, no third party other than Google hosts them, and the manifests, donor bundles and fetched weights are **deleted** from Drive and the Colab session after the measurement. On one `sm_75` card the 4-bit base needs neither § 10.30's three-GPU layer range nor § 10.29's chunked-SDPA shim — memory-efficient SDPA exists there — while the `quantize.json` sidecar and the **4-bit NF4 / bf16** precision are unchanged. The generation contract is § 10.31, the repair is § 10.32 (`R = 2`), and the sample and GO are § 10.28's: 18 private near-miss tasks + the public task, `K = 16`, **304 draws**, `--probe 18`, GO iff at least one strict `PASS`; the 12 held-out are excluded. Sessions last ~12 h and resume the same run id from the Drive-backed run directory; the local workspace is rebuilt each session. The operator sheet is `docs/planning/pascal-4bit/colab.md`. **No count has been measured on this host**, every figure is **non-comparable** to x202, MPS and any bf16 figure, and the § 3 baseline remains unspent.

---

**A diff that does not apply triggers the pre-posed repair, named by a finite apply-failure class** (2026-11-27, `apply-repair`). `PREREGISTRATION.md` § 10.32 (Type 1) adds the second repair trigger the § 10.31 probe exposed: `torch-8b-pascal-4bit-003` cut `NO_DIFF` to 30 of 304 (9.9%) but raised `NOT_APPLIED` to 263 of 304 (86.5%), and the existing repair fires only after a patch applies and its tests fail. On `NOT_APPLIED`, the score loop now re-asks up to `R = 2` times with a repair prompt frozen into the contract before the run — the first-attempt prompt, a fixed apply-repair instruction, and one fixed sentence for the class. The class is read deterministically from `git apply`'s message into a finite vocabulary — `CONTEXT_MISMATCH`, `PATH_MISSING`, `MALFORMED` and the `UNRECOGNISED` catch-all — and git's free-form stderr is never copied into a prompt, so the freeze poses every class × task prompt and the seal accepts exactly those. The budget is shared with the `NOT_SOLVED` repair: a `(candidate, task)` gets at most two repair prompts in total, each is a draw within the same task recorded as `decision="repair"`, and a repaired diff is applied and verified by the same STRICT verifier, so a repaired pass is a strict `PASS`. The prompt digest and `repair_template_sha256` move, so this is a fresh `torch-8b-pascal-4bit-004`; the host, setup, 4-bit NF4 bf16 compute, base, 304-draw sample, `K` and the GO (at least one strict `PASS`) are § 10.28–§ 10.31 unchanged. The primary observation is the `NOT_APPLIED` share and whether any repaired draw passes; if repaired diffs still fail, the next lever is Qwen2.5-Coder-14B at 4-bit, never a looser verifier. Every figure is non-comparable to `-003`, `-002` and the MPS series, **no count has been measured under § 10.32**, and the § 3 baseline remains unspent.

---

**The generation contract pre-fills the diff block, so prose is not an option** (2026-11-25, `diff-prefill`). The 304-draw Pascal probe answered the old prompt — which already asked for a single fenced diff — in prose **70%** of the time (`torch-8b-pascal-4bit-002`: 213 `NO_DIFF`, 86 `NOT_APPLIED`, 5 `NOT_SOLVED`, zero `PASS`), and the 8B MPS series showed the same mix (416 `NO_DIFF` of 624, 67%). `PREREGISTRATION.md` § 10.31 (Type 1) changes the generation contract and nothing else: the rendered prompt ends with `Continue the diff inside this block. If you cannot produce a diff, reply exactly NO_DIFF.` and an open `diff` fence, so the completion starts inside the block. The extractor reads a body with no opening fence, accepts an optional closing fence, ignores trailing prose, and records a stripped `NO_DIFF` as an explicit decline with its own reason; prose is still a no-diff and a malformed diff is still a failure with its reason. The prompt hash and extractor digest move, so the measurement is a fresh `torch-8b-pascal-4bit-003`; the host, 4-bit NF4 bf16 compute, the 256-query chunked-SDPA shim, the per-layer spread, the 18 + public sample at `K = 16` (**304 draws**, `--probe 18`) and the GO (at least one strict `PASS`) are unchanged.

**What is not claimed.** No count has been measured under the prefilled contract. The 70% figure is the previous run's measured baseline, every figure is non-comparable to it and to the MPS series, and the § 3 baseline remains unspent. If the `NO_DIFF` share collapses and still no `PASS` appears, the next lever is a base or approach change, never a looser verifier.

---

**The main series moves to x202 at 4-bit NF4, and the provenance records the quantization** (2026-11-23, `pascal-4bit`). The pinned `torch 2.14.1+cu130` has no `sm_61` kernels, so the main series cannot draw a token on its own host. Two measurements on x202 settled the move: `torch 2.14.1+cu126` runs fp16/bf16 on the GTX 1080, and the pinned 8B base loads 4-bit NF4 with bf16 compute through the existing `quantize.json` sidecar at 6.75 new tokens/s and 6.07 GB of 7.92 GiB.

**What shipped.**
- **§ 10.28.** `PREREGISTRATION.md` § 10.28 (Type 1) moves the main series to x202 (3× GTX 1080 8 GB, one GPU, `sm_61`), `torch 2.14.1+cu126`, base `Qwen/Qwen3-8B` at `b968826d9c46dd6066d109eabc6255188de91218` unchanged, **4-bit NF4 with bf16 compute** via the declared sidecar. The sidecar is a recorded input; no loader change was needed.
- **The provenance key.** `TorchGenerator.provenance()` records `"quantization"`: `""` without a sidecar, `"nf4/bf16/double"` with it. `--precision bfloat16` is the compute dtype; the weights are 4-bit, and the record now says so.
- **The sample.** § 10.27's 20 private + public minus the two macOS-only tasks `donor-b-c57246c7841a` and `donor-b-cc7d3f520f1c`: **18 private + 1 public = 19 tasks × `K = 16` = 304 draws**, `--probe 18`. The 30-link prep root loads the 18 and the 12 held-out; the held-out are excluded, never drawn.
- **The sheet and guards.** `docs/planning/pascal-4bit/night-door/runbook.md` carries the env, setup (cu126 wheel, gcc/g++, sidecar, donor clones, mirrors), probe, `check-probe --device cuda --precision bfloat16 --probe 18`, and the full 52-task night; `tests/test_pascal_4bit_runbook_guards.py` and `tests/test_docs.py` pin it.

**The diff-prefill contract cuts `NO_DIFF` 7× and still selects no `PASS`** (2026-11-27, `diff-prefill`). `torch-8b-pascal-4bit-003` measured § 10.31 on the same 304-draw sample: `NO_DIFF` **213 → 30** (70.1% → 9.9%), `NOT_APPLIED` **86 → 263** (86.5%), 10 `NOT_SOLVED`, 1 `UNVERIFIED`, **0 `SOLVED`**; every control `INTACT`, `check-probe` `PROCEED`. The representation axis is spent in four forms; the next lever is a base/approach change, never a looser verifier.

**The first Pascal 4-bit probe is a NO-GO** (2026-11-25, `pascal-4bit`). `torch-8b-pascal-4bit-002` completed the 304-draw § 10.28 sample with **zero strict `PASS`**: 213 `NO_DIFF`, 86 `NOT_APPLIED`, 5 `NOT_SOLVED`. Every control was `INTACT` and `check-probe` returned `PROCEED`, so the zero is real for x202 at 4-bit NF4; it is non-comparable to MPS or bf16. The ledger is sealed (`bd2ff6c318e710593326810edfc80a9ce70ae9bbdfdf5f4ffb7fd39b723a409d`) and the finding is `docs/planning/pascal-4bit/finding.md`.

**What is not claimed.** No probe or night was run; no count, yield, delta or model exists. The § 3 baseline remains unspent. The MPS series is not retired, and every figure is non-comparable to it and to a full-precision bf16 CUDA figure.

---

**The near-miss probe root loads the held-out tasks, so the § 10.27 document applies** (2026-11-05, `near-miss-root`). The first § 10.27 probe refused before generating: its root carried only the 20 sample manifests, so the committed held-out document's 12 members matched no loaded task, and the door correctly refused a split that excludes nothing.

**What shipped.**
- **The prep block.** `docs/planning/torch-mps-series/night-door/runbook.md` now symlinks the 20 sample tasks **and** the 12 held-out manifests into `$REPO/tasks/local/near-miss`; the document's exclusion runs before the probe draws, leaving the 20.
- **The guard.** The sheet guard asserts the prep root equals the 20-task sample plus the committed document's membership; the sample itself is still the 20 and contains no dev id.
- **What did not move.** The amendment, the sample, the GO, the night block, the reward, the gate, the corpus, `K`, `R` and the held-out document are unchanged.

**What is not claimed.** No probe or night was run; the first attempt refused before generating, and no rollout exists. The 12 held-out tasks are loaded only so the document can be applied; they are never drawn.

---

**The 8B night's near-miss population is named, and the Torch probe pass measures it** (2026-11-05, `near-miss-sample`). `PREREGISTRATION.md` § 10.27 (Type 1) records the correction and names the sample: the 8B night's journals hold **51 private `NOT_SOLVED` draws across 20 private tasks**, plus 1 on `pallets__flask-4045` — **52** draws, not "51 tasks".

**What shipped.**
- **The sample.** The 20 private tasks with at least one `NOT_SOLVED` in the 8B night, plus the public task: 20 private + 1 public = 21 tasks × `K = 16` = **336 draws**. The five repair-night near-misses are a subset; none of the 20 is held out.
- **The sheet.** `docs/planning/torch-mps-series/night-door/runbook.md` builds `$REPO/tasks/local/near-miss` by symlinking the 20 manifests, draws `--probe 20` on that one root (no `--dev-subset`), and pins `--probe 20` in `check-probe`. The night block is unchanged: the full 52-task corpus with the five dev ids.
- **The disclosure.** The sample is outcome-selected from an already-run night, so a GO is evidence on these 21 tasks only, not on the corpus. The 20 are oracle-fittable; the 12 `NO_ORACLE` tasks are outside the sample.
- **The decisions.** The harness rule (`check-probe` exit 0) and the § 10.27 GO (at least one of the 336 draws is strict-`PASS`) remain separate; exit 0 is not the GO.

**What is not claimed.** No probe or night was run; no yield, delta or model exists. The base, runtime, precision, `K`, `R`, the repair vocabulary, the verifier, the gate and the held-out document are untouched.

---

**Repair draws are recorded, so a repaired rollout's keyed transcript record is the repair completion** (2026-11-03, `repair-evidence`). The § 10.25 probe's one near-miss spent the two-attempt repair budget but left no repair evidence: `Retry.generate_repair` generated and returned the completion without recording it, and the non-retry `Recording` path wrote a repair as a duplicate `"graded"` row.

**What shipped.**
- **The vocabulary.** `"repair"` joins `"retry"` and `"graded"` in `diffcheck.Decision` and in the transcript's runtime `DECISIONS` set; the decoder refuses an unknown decision by name (`TranscriptUnreadable`), and a test asserts the two spellings agree.
- **Both writers.** `Retry.generate_repair` records one `"repair"` row through the same `_record` seam as a retry, with `attempt=1`; `Recording.generate_repair` does the same for the non-retry composition, replacing the duplicate-graded fallback.
- **The reader.** `Transcript.replay()` is still last-wins: a trailing `"repair"` is the keyed record, so `night._select` trains on the completion the final verdict was computed on. A trailing `"retry"` is still refused. The seven-field codec is unchanged, and old transcripts replay unchanged.
- **The seal.** A repair prompt outside the frozen contract still raises `ContractChanged` and writes no row.
- **The reader boundary is pinned.** `tests/loop/test_night.py` builds a repaired win and asserts `night._select` puts the repair prompt and completion into the training set.

**What is not claimed.** No probe or night was run; no repair conversion, yield, delta or model exists. The § 10.25 probe's own transcript was not rewritten and still has no repair rows. The reward, gate, corpus, held-out document, `K` and `R` are untouched.

---

**The § 10.25 probe ran and returned NO-GO; the sample produced one near-miss, so the repair was barely exercised** (2026-11-02, `torch-8b-probe-16-001`). The probe was § 10.26's 16 private tasks plus the one public task at `K = 16` — 272 draws — on `Qwen/Qwen3-8B`, Torch 2.14.1 / MPS / `float16`, with `--repair 2`. The harness held: `check-probe --probe 16` returned PROCEED, the control arm was `INTACT` on every draw, and the backend, sample and held-out pins matched.

**What happened.**
- **0 strict-`PASS`.** The ledger records 0 `SOLVED`, 1 `NOT_SOLVED`, 79 `NOT_APPLIED`, 128 `NO_DIFF`, 64 `NO_ORACLE`; coverage 208, unverified 64. § 10.25's GO — at least one strict-`PASS` — is NO-GO.
- **One near-miss.** `donor-b-ce6425d3101a` (draw 14) applied, executed 25 tests and failed. The two-attempt repair budget was spent; the final verdict stayed `NOT_SOLVED`. The repair completions are not in the transcript: `Retry.generate_repair` bypasses `_record`.
- **The sample did not exercise the repair.** 1 near-miss in 208 evaluable draws (0.5%), not the ~16 § 10.25 expected from the 8B night's 51/624. 207 of 208 evaluable draws never produced an applied-and-failed patch: 128 `NO_DIFF` (prose) and 79 `NOT_APPLIED` (refused diffs).
- **The finding.** `docs/planning/torch-mps-series/finding.md` records the counts, the per-task causes and the boundary: this is a NO-GO for the sample, not evidence that the failure-class repair cannot convert a near-miss.

**What is not claimed.** No model, checkpoint, training set, gate decision or delta exists. The § 3 baseline remains unspent. The one near-miss is not a repair result; a repair measurement needs a near-miss-rich sample and recorded repair attempts.

---

**The § 10.25 probe's sample is pinned in `check-probe` and named by id; the 272-draw probe is unrun** (2026-11-01, `probe-sample-pin`). The Torch sheet ran a 2-task probe and stated only the harness rule, while § 10.25's probe is a 272-draw measurement whose GO is a yield rule the command does not decide. The sample § 10.25 called "the first 16 private tasks" was not named, so the measurement could not be audited or reproduced on another machine.

**What shipped.**
- **`check-probe --probe N`.** The probe decision gains an optional declared sample size: it compares the ledger's `task_set.probe` to `N`, and a different size is a named exit-1 violation. Without the flag the decision is unchanged; a run that is not a probe at all is still refused by name.
- **§ 10.26 names the sample.** The document pins the 16 private tasks by id in the Torch sheet's roots order, plus the one public task: 17 tasks at `K = 16` — the **272 draws** — with the GO rule untouched (at least one strict-`PASS`).
- **The sheet is the measurement.** Both blocks draw `--probe 16`; the night still draws none. The sheet states the 272 draws and discloses that 4 of the 16 are oracle-budget-excluded: 64 expected `NO_ORACLE` draws, counted as unverified, neither dropped nor re-drawn.
- **Two decisions.** The harness rule (`check-probe` exit 0: control arm, seed map, `K`, declared size, held-out digest, backend pins) is separated from the § 10.25 GO. A green harness is not the GO; a zero yield is a NO-GO, and a NO-GO returns the lever to a human, never to a loosened verifier.
- **The stale advice is gone.** The sheet replaces the withdrawn raise-`K` advice with the finding's sentence (`finding.md:72`) and describes § 10.25's failure-class repair — the first unpassed declared node id and its junit outcome, with no test body, captured output or prior completion.

**What is not claimed.** **No probe was run.** No yield, delta or model is claimed. The sample includes 4 known `NO_ORACLE` tasks, so 64 of the 272 draws are expected unverified; the arithmetic is deterministic, not measured. The § 3 baseline remains unspent, and the reward, gate, corpus, held-out document, `K` and `R` are untouched.

---

**A night can be supervised, so an uninterruptible MPS hang is a recorded stall; the root cause is not fixed** (2026-10-30, `mps-stall-supervisor`). The 8B night hit an MPS OOM on the public task after ~35 h and hung; a resume failed on a corrupted attention mask and a second resume hung. The 14B pre-flight hung in an uninterruptible Metal wait, and its 900 s draw timeout could not fire. An in-process timeout cannot break that; a parent process can.

**What shipped.**
- **`--supervise` / `--stall-seconds`.** `whetstone run --night` can run the night as a child in its own process group. The parent watches the per-draw journal and transcript mtimes; if none is written for the interval, it kills the group, writes `runs/<id>/stalled.json` (`whetstone-stall/1`) atomically, and exits 2 with the resume instruction.
- **A resumed run is not killed for old journals.** The spawn's time is the baseline, never the newest existing journal's mtime — the first resumed night must replay its completed draws before the interval can matter.
- **The child's code passes through.** A healthy night returns its own 0/1/3; a child killed by an unrelated signal is a failure (1), not a stall; only the parent's own interval returns 2. The child argv has the supervisor flags stripped, so it cannot recurse or refuse them.
- **The Torch sheet wraps both doors.** The probe and night blocks pass `--supervise --stall-seconds 5400`; the guard pins them. The supervisor is reached through the existing `whetstone.loop.night` edge, not a new reward-path edge.

**What is not claimed.** **No probe or night was run.** This is containment, not a fix: the MPS OOM/mask path and `_local_scalar_dense_mps` are unchanged. A legitimate long verification can spend up to the per-verification timeout across retries, so the default interval is deliberately conservative; a stall at the boundary is a false positive the resume replays. The marker is local evidence under the gitignored runs home, never a published report. The reward, gate, corpus, held-out document, `K`, `R` and the § 10.25 inputs are untouched.

---

**`check-probe` can pin the probe's recorded backend; the § 10.25 probe is still unrun** (2026-10-29, `probe-backend-pin`). The § 10.25 probe is a Torch/MPS `float16` run, but `whetstone check-probe` decided its GO/NO-GO from the control fold, the seed map, the declared budget and the held-out digest alone. The ledger records the runtime it actually ran under; the Torch sheet read it back by eye; the command's exit did not check it.

**What shipped.**
- **Three optional pins.** `whetstone check-probe --runtime {mlx,torch} --device <device> --precision <dtype>` compares the ledger's `backend` block to the declared values. The runtime compares through `backend.family` (the legacy `torch-*` spelling is Torch); the device and precision compare exactly.
- **A pin can only add a violation.** A mismatch, an unknown recorded runtime, or a missing backend block under a pin is a named exit-1 finding naming both sides; it never turns a failing probe green. An unreadable run or document is still exit 2, and there is still no fifth code.
- **The report and disclosure show both sides.** `ProbeReport` carries the recorded backend and the pins; the disclosure prints `pins: …` and `backend: …` before the decision's violation line.
- **The sheet uses it.** `docs/planning/torch-mps-series/night-door/runbook.md`'s check-probe block passes all three, and its MPS read-back remains as the cross-check; the guard that asserted the door was silent about the backend now asserts the new sentence and the flags.

**What is not claimed.** **No probe was run.** The § 10.25 measurement, its 272-draw budget, held-out document, base/runtime and GO rule are untouched; no number is claimed. The `whetstone-run/2` tolerance path still decides without pins, and a pin over a `/2` ledger with no backend is a violation, not a refusal. The reward path, the gate rule, `tasks/`, `K` and `R` are untouched.

---

**The § 3 baseline door can measure the Torch/MPS main series; the measurement is unspent** (2026-10-28, `torch-baseline-door`). The § 3 door binds `gate.baseline_engine`, which loads MLX only, while § 10.20/§ 10.21 moved the main series to Torch/PEFT on MPS. The declaration at `reports/baseline-measurement/report.json` still says `"measured": false`, and `honest_report` refuses a declaration-state baseline — so the series that exists today had no way to produce its own anchor.

**What shipped.**
- **The runtime is nameable, and ambiguity is refused.** `python -m whetstone.loop.baseline` gains an optional `--runtime {mlx,torch}`. With no flag and one installed runtime it uses that one; with both installed and no flag `AmbiguousBackend` is a named exit 2; a named runtime that is not installed is `NoBackend`, also exit 2. The MLX-only command line is unchanged.
- **The engine is dispatched by identity.** `baseline.engine_for` returns the module-level `baseline_engine` for MLX and `torch_runtime.torch_gate_engine` for Torch, imported inside the function. Torch's engine already loads an untrained checkpoint base-only and decodes greedily, so the reward and the counts are untouched.
- **The runtime is sealed provenance.** `measure` detects (or accepts) the backend after the measured-once guard, dispatches the engine, and carries the record on `BaselineMeasurement`. `write_evidence` writes `backend.recorded()` and calls `tool_versions(backend=...)`, so a Torch measurement names `torch` at its real version and never records `mlx-lm` (defect #33). The committed artifact carries the same block inside `document_digest`; a hand-edited backend is refused by the seal. The declaration carries no backend and the existing sealed declaration still reads, unrewritten.
- **The series key did not move.** `SeriesIdentity` is still `(repo_id, revision, heldout_digest)`; a same-base measurement under another runtime is the same series and is refused by the measured-once guard. Making the runtime a key would be a Type 1 amendment, not a quiet second measurement.
- **The honest-number chain composes.** A measured baseline artifact carrying a Torch backend renders against a same-series promotion record through `honest_report` — proven on a stub-engine fixture, with no change to `honest_report.py`.

**What is not claimed.** **No measurement was run.** The unit builds the door only; § 12 puts the one-shot baseline last so a base that changes cannot strand it, and the § 10.25 repair probe still decides whether the 8B base survives. No weights, no GPU, no evidence document and no number exist under the new path. The measurement also includes the public task that produced the 8B night's MPS out-of-memory and corrupted-mask hang (`docs/planning/torch-mps-series/finding.md:42-61`); the door does not fix that. The reward path, the gate's rule and exits, `tasks/`, the held-out document, `K` and `R` are untouched.

---

**The public task is provisioned offline, and the night sheet holds the machine awake; no night was run** (2026-10-22, `public-task-offline`). Two Torch/MPS nights drew all 832 rollouts and then refused `UNVERIFIED`: the one public task (`pallets__flask-4045`) is processed last, the Mac had slept, and its clone could not resolve `github.com`. A digest-dir pre-warm alone could not fix it — the control arm and the oracle clone into fresh destinations through `materialise` — so the fix sits at that boundary, and the sheet stops the sleep.

**What shipped.**
- **The mirror is an explicit input.** `materialise` reads `WHETSTONE_REPO_MIRRORS` (JSON: canonical URL → local bare repo) and clones from the mapped path when the task's `repo_url` has an entry. A missing or invalid mirror is a named `CheckoutError` naming both; the canonical URL is never attempted behind it, so a run that claims to be offline cannot quietly reach GitHub. The task manifest keeps the canonical `repo_url`, and `_git`'s `GIT_CONFIG_GLOBAL`/`GIT_CONFIG_SYSTEM` isolation is unchanged — the mirror is operator input, not `~/.gitconfig`.
- **A pre-provisioned checkout is reused.** A clean work tree at `task.base_commit` is returned with no clone; a clean tree at another commit with the base object present is checked out detached; a wrong commit with no object, a dirty tree, or a populated non-git directory is refused by name. Nothing is deleted or cloned over, so the pre-warm and a killed run's workspace both work.
- **Hooks are neutralised on the verifier's git.** `_git` passes `-c core.hooksPath=/dev/null` (and `GIT_NO_LAZY_FETCH=1`), so a reused or operator-supplied checkout cannot run a repo-local `post-checkout` hook outside the sandbox. A test plants one and asserts it does not run.
- **The sheet goes offline and stays awake.** `docs/planning/torch-mps-series/night-door/runbook.md` gains the human-run `git clone --mirror` of flask into `$REPO/runs/flask-mirror.git`, the `WHETSTONE_REPO_MIRRORS` export in the `printf` form so `$REPO` expands, `UV_OFFLINE=1` so a cold cache fails loudly, and the pre-warm copy of the probe's `environments/b885fb84763091db` into the night workspace. Both door blocks are prefixed with `caffeinate -dimsu`; the workspace sentence now reads "empty except the pre-warmed public digest dir", because the private tasks clone local donors and need no pre-warm. `tests/test_torch_mps_runbook_guards.py` pins all of it; the MLX sheet and its guard are untouched.

**What is not claimed.** **No night was run.** The two lost nights are the motivation for this unit, not a base result and not evidence about the 7B: they produced no partition, dataset or checkpoint, and **no number is claimed**. The mirror must be refreshed before a night and must contain the task's `base_commit`, or the detached checkout fails by name; `caffeinate -s` holds only on AC power. The reward's **verdicts**, the gate's rule and exits, `tasks/`, and the held-out document are untouched. The `src/whetstone/verify/repo.py` move is a **declared reward-path amendment** (`reward-path-amendments.json`, `2026-10-22-public-task-offline`): the change is provisioning — mirror, reuse, hook neutralisation — not verdict semantics, and the four freeze guards permit exactly that declaration.

---

**The main series moves to Torch/MPS, and the universal path is wired; the night is unrun** (2026-10-20, `torch-mps-series`). The MLX series emits an MLX adapter, loadable only on Apple Silicon; the product requirement is a model everyone can use. The MPS arm proved the cross-platform format (a PEFT LoRA on `torch`/`mps`/`float16`), so this unit makes Torch/PEFT the new main series and keeps the 32B/MLX series as a separate, non-retired evidence series.

**What shipped.**
- **The pre-registration.** `PREREGISTRATION.md` § 10.20 (Type 1, 2026-10-20) pins the new series: `Qwen/Qwen2.5-Coder-7B-Instruct` at `c03e6d358207e414f1eca0bb1891e29f1db0e242`, Torch/PEFT on `mps`, `float16`, with the held-out document and `K = 16`/`R = 3` unchanged. Every figure is non-comparable to the MLX series and the portability arm; the old series is not extended. The amendment-log row and a dated `docs/ROADMAP.md` correction record it; no `reports/` home is created.
- **The runtime is nameable.** `whetstone run --night --runtime {mlx,torch}` and `train-arm --runtime …` resolve the backend through the existing `prefer` path; with both runtimes installed, `AmbiguousBackend`/`NoBackend` are named exit-2 refusals instead of a traceback. The partition guard's edge list is unchanged (no module-scope backend import).
- **The MPS load path.** Both Torch `from_pretrained` calls request `low_cpu_mem_usage=True`, reducing the CPU→MPS transient that a 7B cannot afford on unified memory.
- **The sheet.** `docs/planning/torch-mps-series/night-door/runbook.md` and `tests/test_torch_mps_runbook_guards.py`: the 7B HF base is retained (the MLX sheet excludes it), `--runtime torch`, a torch-only environment, the MPS backend read-back, the 7B fit caveat, the 52-task denominator, the held-out document and the resume rule; the MLX sheet and its guard are untouched.

**What is not claimed.** The Torch/MPS night is **unrun**: no yield, training set, checkpoint or gate verdict exists under the new series, and no number is claimed. The 7B fit on MPS is **unmeasured** — the probe writes no checkpoint and never reaches the capacity probe; the `train-arm` pre-flight on the 7B is the measurement, and a `CapacityExceeded` routes to a 3B fallback or a further load fix, never to a lowered headroom. The 7B class has historically produced zero strict-`PASS` on this task family; the only measured nonzero is the 32B MLX series. The § 3 baseline and the P4 headline are a **follow-up**: the baseline door is MLX-only, so this unit stops at the first gate decision. The reward path, the gate rule, `tasks/` and the held-out document are untouched.

---

**A finished night's failure partition is a command, and it renders to a page** (2026-10-19, `night-autopsy`). A night's ledger records, per draw and per source, only `(denominator, unverified, solved)` and the control arm's status; it records no cause for any rollout. The per-rollout facts that explain a zero — `outcome`, `strict`, `weak`, `verdict_kinds`, `detail` — live only in the per-draw journals, and `bakeoff.attribution` reads one transcript while `bakeoff.autopsy` needs a `whetstone-attribution/1` sidecar no night writes. This unit makes the hand-join a command: `python -m whetstone.bakeoff.night_autopsy --run runs/nights/<id>` reads one complete night, reconstructs the journal `Rollout`s, reconciles their partition against the ledger, and emits a `whetstone-night-autopsy/1` document with a markdown page beside it.

**What shipped.**
- **The reader and the reconciliation, by identity.** The ledger through `ledger.read` (sealed v3), each declared draw's journal through `Journal.replay()` and its transcript through `Transcript.replay()` using `draws.evidence_paths` under `night.EVIDENCE_DIR`, and `run_ledger.counts_of` over the reconstructed rollouts required to equal the ledger's own `DrawRecord.counts` (and its `dataset` block, and the run's `dataset.json`). The coarse classes are `scoring.Outcome`; the causes are `attribution.Cause` (the pure layer always, the checkout layer with `--tasks`); the fine shapes are `autopsy.classify_completion`; the solved predicate is `dataset.trainable`.
- **Refusals, by name, exit 2, before any partial partition.** A run without a ledger; a declared draw whose journal or transcript is missing or unparsable; a partition that disagrees with the ledger; and an `--out` outside `runs/`, `reports/local/`, `checkpoints/`, `tasks/local/`, `_sandbox/`. A `NO_ORACLE`/`UNPROVISIONED` rollout has a journal row and no transcript row and is **counted**, never treated as incompleteness; a `NOT_APPLIED`/`NO_DIFF` row with no stored completion is `UNATTRIBUTED` by name, never folded into a neighbour.
- **The render.** `render_markdown` is a pure function of the document — no file reads, no clock — carrying the run id, the draw and task counts, a per-draw table with every class zero-filled, a per-task table worst-first by non-solved count, and the disclosures (that `source` is not per-rollout, and what the taxonomy could not name). The door writes `<run>/night-autopsy.md`, or the `--out` stem with a `.md` suffix, locality-checked exactly as the JSON is; both artefacts are byte-identical across invocations and `PYTHONHASHSEED` 0/1.

**What is not claimed.** The only stored night, night-001, has **no ledger** — training raised before it was written — and is **refused by name**; the module renders no partial partition, so night-001's partition stays the manual read of its journals in `docs/planning/night-autopsy/understanding.md`, not a product of this command. **The first real partition is the K = 16 night**, whose ledger is written even when training or checkpoint writing fails (the `k16-night` durability guard). **No number about any model is claimed**: this is an instrument that explains a night, not a measurement of one, and it does not increase yield. The reward path, the gate's rule and exits, `tasks/`, and the held-out document are untouched.

---

**The K = 16 night's evidence path is hardened and its acceptance pinned; the night itself is unrun** (2026-10-18, `k16-night`). `sampling.K` is `16` (`PREREGISTRATION.md` § 10.19) and no night has run under it. This unit closes the checkpoint-writer hole that erased night #1's ledger, pins the two acceptance criteria the sheet held only as prose, and adds a guard that checks the night's finding against its ledger. The night is the operator's to run from the primary checkout **after** this merges; the finding is a **follow-up** commit.

**What shipped.**
- **The durability guard.** `night._train` wraps `sft.write_checkpoint` and `sft.verify_checkpoint` in the same broad guard that already covers the capacity probe and the trainer. A checkpoint-writer or verifier failure is recorded as `checkpoint_absent` with its type and message, and the ledger is still written with every draw recorded and `checkpoint.digest = None` — the failure can no longer erase a complete night's evidence.
- **The `check-probe` budget pin.** `run_check` compares the probe ledger's `draws` to `whetstone.loop.sampling.K` **by identity** (never a literal `16`); a probe at any other budget is a named violation that prints `PROCEED` no longer.
- **The `check-probe --heldout` split pin.** A new optional flag compares the probe ledger's `task_set.heldout.document_digest` to `heldout.document_digest_of` the committed document; a mismatch, or a ledger with no held-out record, is a named violation. The night sheet's `check-probe` line passes the flag and its runbook guard holds it.
- **The finding guard.** `tests/test_k16_night_finding.py` resolves the primary through git's common dir, reads the finding's declared `**Run:**` path through `ledger.verify_document` (v3 sealed), and asserts `draws == sampling.K`, the held-out digest, and every count the finding quotes. It skips loudly, naming the artefact, until the finding exists; a finding that invents a number fails.

**What is not claimed.** The K = 16 night is **unrun**: no yield, training set, checkpoint or gate verdict exists under the new budget, and no number is claimed. Whether a higher budget yields a strict-`PASS` is the operator's night to measure, and *"accept the finding"* remains a legitimate outcome. The pre-registered held-out split does not move, and the clustered task `donor-a-c6e4d4c4de87` — night #1's 4-of-8 task — is a **held-out member**, so the night excludes it and the finding must state that confound rather than claim the budget was the only variable. The 12 `NO_ORACLE` tasks remain in the training pool: drawn, and unable to yield an example under the sealed budget, they are reported by the finding, not filtered by a scorable-pool rule. The ledger is **not yet unconditional**: `training.write_local`/`write_document` and the ledger write itself remain outside a guard, so this unit closes the checkpoint-writer path, not every path. The reward path, the gate's rule and exits, `tasks/`, and the held-out document are untouched.

---

**The nightly loop's draw budget is raised from 8 to 16, and the change is pre-registered** (2026-10-17, `raise-k`). The loop drew a fixed, pre-committed number of seeded attempts per task per night — `sampling.K = 8` — and P2's pivot signal had fired with stratification tested and exhausted and the CPU dtype shipped (§ 10.18). Raising *k* was the last untried pre-committed response. It is now declared at `16`, before any night records it.

**What shipped.**
- **The declaration.** `sampling.K` is `16` (`src/whetstone/loop/sampling.py`), still a module constant and never a flag: the `run` parser offers no option that sets the draw budget, and `tests/loop/test_sampling.py` pins the exact value.
- **The budget reaches the evidence.** A night that passes no override records `Ledger.draws == K`, so a run's ledger names the budget it drew. No schema bumps.
- **The budget is not a gate comparability key.** Unlike § 10.18's `precision`, `K` is deliberately absent from `Backend` and the gate's whole-dict comparison: a higher-`K` candidate must be comparable against a lower-`K` incumbent, because that comparison is the experiment.
- **The amendment.** `PREREGISTRATION.md` § 10.19 (Type 1, 2026-10-17) pins the value, marks § 10.9's disclosed `sampling.K = 8` superseded without editing its body, states that every loop figure measured under `8` is non-comparable to one measured under `16`, and that the old series is not extended. The amendment-log row is appended.
- **The prose.** `docs/ROADMAP.md` § 13's live sentence states the raised budget and carries a dated correction that preserves the old sentence as a quotation; the inert test docstrings name the new value.

**What is not claimed.** No night has run at `16`, so there is no yield, training set, checkpoint or gate verdict under the new budget, and no number is claimed. Whether the higher budget yields a strict-`PASS` is the operator's night to measure — the value is declared, not derived, because there is no observed rate to size it from. M1's exit criterion remains open, the § 3 baseline remains unspent, and *"accept the finding"* remains a legitimate outcome. The reward path, the gate's rule and exits, `tasks/`, and the held-out document are untouched.

---

**The night re-mines before it draws: the corpus grows, and the held-out split does not move** (2026-10-11, `night-corpus-remine`). The nightly loop read a frozen corpus: `whetstone run --night` loaded the task directories it was handed and never minted new ones, so expert iteration against a fixed task set could only exhaust what the base already knew. This unit makes the night mine the user's own new commits before it draws, while the pre-registered held-out split stays exactly where it is.

**What shipped.**
- **The re-mine flags on `whetstone run --night`.** `--remine <donor>` (repeatable), `--remine-label <label>` (repeatable, paired by position), `--remine-out <dir>` and `--remine-limit <N>`, validated in the handler before the loop is called (a donor without a label, or a re-mine without an out or a limit, is a usage error).
- **The incremental miner and the training-only root.** `mine()` gains a `skip` set of trailing-12-hex commit shas, so a night mints only commits not already in the corpus it will draw from; `whetstone.loop.remine` calls it once per donor into a separate, gitignored root and the night unions that root into the corpus it loads. A donor that mints nothing — no un-minted commits, absent, non-repository, or unprovisionable on a cold cache — is a no-op, never a failure.
- **The ledger records the delta.** The `whetstone-run/3` `task_set` gains a nested `remined` list of `{task_id, donor}` pairs (ids and donor labels only, never file contents). A night **without** the flags produces a ledger byte-identical to before, because the key is written only when a re-mine ran.
- **The night sheet documents the block, held by its guard.** `docs/planning/p2-rollouts/night-door/runbook.md` exports `$DONOR`, passes the four flags on the night command only (the probe deliberately does not re-mine), and states the training-only root and the cost bound; `tests/test_night_runbook_guards.py` holds it, watched failing first.
- **The boundary reading, on the record.** `PREREGISTRATION.md` § 10.17 (Type 2, a disclosure) reads § 3's pinned "the task set" as the scoring held-out split, so training-pool growth needs no amendment and starts no new baseline; `docs/ROADMAP.md` § 13 records the promotion out of its gap list by a dated correction blockquote.

**The boundary reading.** § 3 pins five inputs and treats a change in any as invalidating the series. The "task set" among them is the set the score is computed on — the held-out split the baseline and every candidate are scored on — not the pool the model learns from. The night therefore grows the training pool without moving a pinned input: the committed corpus and the held-out split's membership and `document_digest` do not move, and the run ledger records the minted ids and donor labels.

**Honestly limited.** No night has run with the flags, and no real donor has been mined: the increment is proven against the synthetic donor only. A bigger pool says nothing about whether any candidate improves, so no yield is claimed — re-mining is **not** a lever on the zero strict-`PASS` yield, and § 14's M1 remains the only identified lever on it. The reward and the gate are untouched: nothing under `src/whetstone/verify/` moves and the held-out document is byte-unchanged. No number.

---

**The portability arm's CPU precision is declared `bfloat16`, and the change is pre-registered**
(2026-10-11, `portability-cpu-dtype`). The portability arm — the loop's second runtime, `torch`
on a CPU-only Linux host — was capped at a 3B base by this repository's own declaration rather
than by the hardware: `DEVICE_PRECISION["cpu"]` read `float32`. It now reads `bfloat16`, so a
larger base the arm cannot hold in fp32 may load. A dtype moves every figure measured under it,
so it is a pinned input (`PREREGISTRATION.md` § 8.1; `docs/ROADMAP.md`:788), and it is recorded
as a Type 1 amendment before any night that would record it.

**What shipped.**
- **The declaration.** `DEVICE_PRECISION["cpu"]` is `"bfloat16"` (`src/whetstone/loop/torch_runtime.py`). The one map is read by both the trainer (`:138`) and the generator/gate loader (`:396`), so training, rollouts and gate verdicts all move together.
- **The record.** `Backend` carries an optional `precision: str | None`, filled for Torch from the same map and left `None` for MLX (whose precision this repository declares nowhere). It reaches the checkpoint's and the run ledger's `backend` block through the single `recorded()` writer, so a checkpoint and a ledger name the dtype they were produced under. The checkpoint (`whetstone-checkpoint/2`) and ledger (`whetstone-run/3`) schemas do **not** bump: a nested key is a recorded addition, not a version change.
- **The amendment.** `PREREGISTRATION.md` § 10.18 (Type 1, 2026-10-11) pins the runtime input, states that every prior portability-arm figure — training, rollouts, gate verdict — is non-comparable and that the old series is not extended, and carries the matching amendment-log row. `docs/ROADMAP.md` § 13 carries a dated correction preserving the old sentence as a quotation; `reports/portability-arm/report.md` names the declared precision.
- **The gate.** The existing whole-dict comparison refuses a `bfloat16`-vs-`float32` pair with no rule change; same-precision pairs are unaffected and the untrained-incumbent exemption stands. `unverified == 0`, `R = 3` and the three exits are untouched.

**What is not claimed.** No probe or night has run under the new dtype, and no count is measured
under it anywhere. Nothing here says a larger base fits, that `bfloat16` yields a strict-`PASS`,
or that it is faster. The change starts a new series — every prior portability-arm figure is
non-comparable — so a night that yields nothing spends a series for a confirmation, and
*"accept the finding"* (`docs/ROADMAP.md`:790) remains a legitimate outcome. The § 3 baseline
remains unspent.

---
**The whole-function replacement contract was measured and not built: NO-GO** (2026-10-11, the
third patch-representation direction; instruments shipped 2026-10-01, `whole-function-edit-finding`).
The lead was that a format which reduces the replacement text's surface — the model states an
`EDIT` path and a `FUNCTION` name, the harness finds the function's extent via AST at
`base_commit` and renders the diff — is the direction the two NO-GO measurements did not rule
out: the model's failure was not transcription of existing text but closing its own
replacement blocks and writing replacement text that parses. It now has its own measurement,
and it is spent.

**The measurement.** `whetstone.bakeoff.measure --renderer whole-function` posed the
whole-function prompt to the pinned 32B base over the pre-committed population — the
easier-stratum band minus the held-out members, 16 tasks pinned by identity — one greedy
completion per task, retries 0, the verifier never entered, the control arm `INTACT` on all
16 draws, and evidence written only when the whole run succeeded (~31 minutes; a first launch
hung inside `mlx::core::eval` after an earlier attempt's hard kill left the Metal device
wedged — killed, device recovered, re-run clean). `whetstone.bakeoff.resolvability`
classified the run's completions offline — worst-first: `UNCLASSIFIED` > `MALFORMED` >
`NO_FILE` > `AMBIGUOUS` > `UNKNOWN_FUNCTION` > `NOT_PARSEABLE` > `RESOLVABLE` — and exited
1, NO-GO, under the rule committed before any rollout ran: GO iff
`count(RESOLVABLE) * 2 > population`.

**The partition, in words: zero resolvable of 16.** 13 `MALFORMED` — 8 completions with a
`def` line inside the replacement body (the format's body-only rule: the harness finds the
function's extent, so the body must not reopen the signature — the model wrote whole
definitions the format cannot splice) and 5 with a stray marker (a `<<<<<<<`/`>>>>>>>`
outside any block) — and 3 `UNCLASSIFIED` (the three `NO_ORACLE` members,
`donor-a-128bcb99b701`, `donor-a-16213e62eae1`, `donor-b-45740535725b`, in the denominator by
the pre-committed rule). No `NO_FILE`, `AMBIGUOUS`, `UNKNOWN_FUNCTION` or `NOT_PARSEABLE`.
The splice sub-count (`splice_in_context`, file-level re-parse) reported 0 across the run; the
`outside_shown_set` sub-count 0, held-test paths included. The counts live only in gitignored
`runs/whole-function-edit-finding/`; `docs/planning/whole-function-edit-finding/measurement-run/finding.md`
states the decision and the disclosures (a proxy; one exposure; comparable to nothing prior).

**Nothing was built beyond the measurement, and no amendment was made** — the contract aspect
and any § 10.x amendment are unplanned and unbuilt, exactly as the pre-committed rule
required. The representation axis is now spent in all three forms this project's evidence
could see: search/replace on the quoting question, line-range on the addressing-and-grammar
question, whole-function on the body-grammar question — and the wall is the same from three
angles: this base does not produce replacement *text* that conforms to a pinned edit grammar
(malformed graded completions 8/13, 13/13, 13/13; splice reads 3, 0, 0). The P2 pivot's
remaining pre-committed responses are raise *k* and the portability arm's CPU dtype
(`docs/ROADMAP.md` § 13); M1's exit criterion stands open.

**The night sheet is aligned to the post-§ 10.16 corpus, and the guard suite holds it there** (2026-10-10, `night-heldout-seam`). The stale sheet failed verbatim — the corpus was re-minted under labels by `PREREGISTRATION.md` § 10.16 (Type 1, 2026-09-27), so every id the sheet passed (the `belay-*` names) matches no task and the door refuses the first command (`UnknownDevSubset`) — and a sheet that never runs trains no exclusion: the portability-arm leak (4 of 6 examples on a held-out task) was guaranteed again unless the sheet was corrected. This unit corrects the sheet and pins it.

**What shipped.**
- **The night sheet lives in the post-§ 10.16 world** (`docs/planning/p2-rollouts/night-door/runbook.md`): the five declared dev ids in their `donor-b-*` form (`donor-b-2e149603209a`, `donor-b-353359e9ac6e`, `donor-b-3e3051c4192a`, `donor-b-844db07ed482`, `donor-b-9dba3ea557f5`), `--heldout $REPO/tasks/heldout/source-b.json` on both the probe and the night commands, operator-declared run ids — the literal tokens `<probe-run-id>` and `<night-run-id>`, never `probe-001` / `night-001` — and the re-derived draw: 51 private (66 − 5 dev − 10 held-out not already dev-excluded) + 1 public = 52 tasks, each drawn `K` times.
- **The § 10.16 pin with a ledger digest read-back halt.** The sheet cites the amendment that re-derived the split and demands the ledger's held-out record — its `document_digest` and membership count — be read back: the digest **must equal the digest of the committed** `tasks/heldout/source-b.json`; a change is a halt, never a rerun.
- **A post-night `whetstone check-leakage` step, at the seam.** After the night and before the gate reads the candidate, the check compares the night's dataset against the held-out membership: a leak exits 1 and names the task, a refusal exits 2 and names the reason — either way a halt at the leak's source, before a checkpoint exists, rather than a first proof at the gate.
- **The two overlaps stated as held-out members.** `donor-b-353359e9ac6e` and `donor-b-3e3051c4192a` are declared dev ids **and** held-out members under the re-derived split: exclusion, never a refusal (`night.py:227-230`). They stay in `--dev-subset` — dropping them would silently shrink the exclusion — and the gate still scores them: its eval is exactly the held-out membership and has no dev exclusion.
- **The guards extended watched-failing-first, in the gate runbook guard's shape.** Every tightened assertion first demonstrated failing against the stale sheet — 9 refusals by name, recorded in `d05e5ff` — and the rewritten sheet took them green (`10f1811`). On top of that, the on-arrival live pin (`test_the_declared_dev_ids_exist_in_the_committed_corpus_record`, `11eb639`) reads the tracked `tasks/local-ledger.json` and `tasks/heldout/source-b.json` from its own tree — no GPU, no primary resolution — binding the five dev ids to the committed corpus record and the two overlaps to the held-out membership, so the next corpus re-mint fails this suite in any checkout, before an operator's night does. A paired pin proves no live citation of the superseded § 10.7 amendment survives.

**Honestly limited.** No probe and no night has run from the new sheet; no candidate, no number, and no claim about yield — the write-up ships only the sheet's text and the suite that holds it. The night itself and M1's whole-function measurement remain the operator's (the resolvability decision still awaits its one-GPU-hour run), and the suite pins the sheet's text and the committed corpus record, never a GPU run. M2's exit criterion — `whetstone gate` returns `promoted`/`rejected` on a real pair — stays open, as it has through every correction since 2026-10-03.

---

**The run ledger seals itself: `whetstone-run/3`, the verifying reader, and the one real ledger's corrected record** (2026-10-08, `run-document-seal`). The ledger recorded the night and carried no digest of itself; every consumer read raw through `ledger.read`, which checked the schema string and nothing else. This unit closes that on the ledger side, in the shape `seal-core` established for the checkpoint and the dataset document.

**What shipped.**
- **Schema `whetstone-run/3`** (`src/whetstone/loop/ledger.py`). `document` writes fifteen body keys and the shared `seal` module adds `claims` (one sha256 per body key, over the canonical JSON) and `digest` (sha256 over the schema tag, a NUL, then the sorted `key:hash` claim lines). The digest is unkeyed: it catches an edit that does not recompute `claims` and `digest`, never a writer who recomputes both, and no surface calls it authentication (PRD § 3).
- **The verifying reader.** `verify_document(path) -> VerifiedLedger` re-hashes a v3 document's claims before any consumer sees it, naming the first claim that moved, an unclaimed key, an orphaned claim, a self-disagreeing digest, a non-sha256 claim hash or a newline-bearing claim key. A `whetstone-run/2` document reads unsealed, byte-unchanged, behind a downgrade guard: a `/2` carrying `claims` or a top-level `digest` is refused, because no `/2` writer ever emitted them and a relabelled v3 document would otherwise read unsealed with no refusal anywhere. `/1` and anything unknown stays refused, naming both accepted schemas. `read` is `verify_document(path).document` by delegation, so the verifying path is the only path.
- **Every consumer reads by identity, never by edit.** `check_probe`, `check-leakage`, `morning` and `honest_report` all import `ledger.read`, asserted `is` in the suite, so a tampered v3 ledger is `LedgerUnverified` — a subclass of the `LedgerUnreadable` every refusal tuple already holds — before any decision, count, link or render, exit 2 with no tuple edit. `morning._KNOWN_FIELDS` declares the seal's two keys (checked before this reader ever sees the payload), and its `SEAL_SENTENCE` now states both generations: a `/2` ledger is not self-sealing, while a `/3` ledger is tamper-evident against an edit that does not recompute its claims and digest — not authentication, because anyone who can edit the file can recompute both. The old clause that only the checkpoint's own digest is re-derivable from bytes is gone, because a v3 ledger's digest is.
- **One writer, and the fuser never sees a run document.** A source-reading guard in the checkpoint scanner's shape proves no module outside `ledger.py` writes `LEDGER_FILE` (by the constant, an alias bound from it, or the exact literal `"ledger.json"` — never a substring, so the miner's and `remint_apply.py`'s `local-ledger.json` are a different ledger), and that `LEDGER_SCHEMA == LEDGER_SCHEMA_V3`. A full read of `fuse.py` finds no `ledger.json` / `dataset.json` literal, no `LEDGER_FILE` / `DATASET_FILE` name, and no import of the run-document modules: its one document read is the checkpoint's own provenance. The `whetstone-run/2` mention in `fuse.py`'s refusal prose is a pre-existing checkpoint-side naming inaccuracy, recorded and deliberately not fixed. Nothing under `verify/`, `tasks/`, or the checkpoint's bytes moved; the reward-path suites stay green.
- **The probe-001 record corrected.** The PRD's premise was that the one real probe ledger (`runs/night-probe/probe-001/ledger.json`) is `whetstone-run/2`. The primary checkout's bytes say `whetstone-run/1` — verified, not assumed — predating the `/2` bump (`a500b04`). A loudly-skipped live-primary test (skipped, naming the artefact, when the primary checkout holds no `runs/`) pins the corrected premise and that `/1` stays refused by name: keeping it refused is no regression.
- **The hand-built fixtures moved on purpose.** The honest-number door's ledger and the leakage check's minimum identifier pin `LEDGER_SCHEMA_V2`; the night-integration "older ledger" test is deliberately a `/2` document (claims and digest stripped, schema rewritten), with a companion proving the same deletion on a genuine v3 document is `LedgerUnverified`, not tolerated. `morning`'s field-refusal tests re-based on a `/2` helper, because a v3 document cannot lose a field without the seal refusing first.

**The dataset half and the link, in the same unit.**
- **One home for the seal** (`src/whetstone/loop/seal.py`): the canonical-bytes, claim-hash, claims-digest and claim-verification logic extracted from `sft.py` — stdlib-only, parameterised by schema tag, subject and refusal, with the checkpoint's bytes and messages pinned **unedited** by the existing suite plus a byte-identity pin taken before the extraction.
- **Dataset schema `whetstone-training-set/2`.** `Dataset.digest` is the seal digest over the document's claims (`denominator`, `unverified`, `coverage`, `examples`), so a new checkpoint records the document's own seal and the link compares document to document; the examples-only `_digest` retired. The verifying reader (`verify_document` → `VerifiedDataset(document, sealed)`, `DatasetUnverified`) accepts v1 unsealed and v2 verified; night-001's real v1 dataset reads byte-unchanged (the live finding test proves it). `arm.read_selection` verifies before training — its old "sealed document" prose stopped being a claim and became true.
- **`check-leakage` reads the verified far end, and the link names each side's seal state.** A tampered v2 dataset is `DatasetUnverified`, exit 2, before any comparison — with or without `--checkpoint`. The link block's run-side line is conditional: sealed (`whetstone-training-set/2`) or recorded, not sealed (`whetstone-training-set/1`); neither side's sentence ever says "verified". The standing "the run's `dataset.json` is not sealed" sentence is now true only of v1, and says so. Re-sealed and mixed-generation pairs (v1 checkpoint ↔ v2 document, and reverse) are refused by the link and tested explicitly. `night.disclosure` names the dataset's generation. Every sentence the seal made false was corrected in the same commit — the gate runbook line 67 with its guard re-pinned, `check-leakage --help`, the portability-arm report's "sealed training set" (`report.md:27`), and the leakage finding's "same sealed dataset" phrase (dated note, the `2873bc3` convention). The finding's quoted block did **not** move: the no-checkpoint v1 disclosure is byte-identical and pinned, and `test_gate_leakage_finding.py` runs unedited.
- **The live guards still run.** `test_gate_leakage_finding.py` passes unedited against the primary checkout's real v1 artifacts; `test_gate_runbook_guards.py` re-pinned to the corrected sentence; the runbook's ROADMAP citations are untouched (all point above § 14).

**Breaking.** A `whetstone-run/3` ledger **and a `whetstone-training-set/2` dataset** are refused by
any older reader by schema equality, exactly as a v2 checkpoint already is. Both live under the
gitignored `runs/` root, and no existing document was rewritten: night-001's dataset (`/1`) and the
one real ledger (`/1`) are unchanged and stay unsealed.

**Still not done.** Nothing new is claimed: the gate has still produced no decision on a real pair, `check-probe` has never been pointed at a real run, and no real v2 dataset or v3 ledger exists — the first will be a future night's own documents. The dual-read and the sealed link are exercised against fixtures and the real writers; the four malformed-checkpoint-shapes defect from the 0.20.0 open follow-ups is untouched and still open.

---

**A v2 checkpoint seals every claim in `provenance.json`, and `check-leakage` can compare a checkpoint's dataset link** (2026-10-05, `checkpoint-provenance-seal`). The previous entry said the
dataset digest was "recorded provenance, not verified … outside the file-hash seal". That describes
`whetstone-promotion/2` and v1 checkpoints; for a v2 checkpoint it is no longer the state of the tree.

**What shipped.**
- **Checkpoint schema `whetstone-checkpoint/2`** (`src/whetstone/loop/sft.py`). `provenance.json`
  carries a `claims` map: a sha256 over the canonical JSON (after a JSON round trip) of every
  top-level key except `schema`, `digest` and `claims` — `base`, `dataset_digest`, `run_seed`,
  `backend`, `training_args`, `tool_versions`, `validation`, `capacity_probe`, and `files` (the
  per-file hashes are sealed as one claim). `digest` is the sha256 over the schema tag, a NUL, then
  the sorted `key:hash` claim lines. The tag is domain separation: without it a v1 document listing
  one file per claim key, each holding that claim's canonical bytes, reduced to an honest v2 digest
  with the adapter outside its list (`test_a_v1_document_cannot_reproduce_a_v2_digest`).
  `verify_checkpoint` still re-hashes every file on disk, and names the first claim that moved, an
  unclaimed key, or an orphaned claim. A claim key containing a newline is refused (the merged-claim forgery, two claims merged into one under an unchanged digest, is
  pinned by `test_a_merged_claim_key_cannot_delete_two_keys_under_one_digest`); every claim hash must be 64 lowercase hex. `write_checkpoint` and the untrained-base writer
  both write v2; a v2 untrained digest folds in `base`, so it is no longer the constant
  `sha256(b"")` (a v1 untrained digest still is).
- **v1 stays verifiable and is never sealed.** `verify_checkpoint` accepts both. `Checkpoint` now
  carries `base_repo_id`, `base_revision`, `dataset_digest` (as recorded, unvalidated) and `sealed`
  (True only for a verified v2). A v2 document whose schema string is rewritten to `/1` fails; one
  downgraded to `/1` with its v1 digest recomputed from its files verifies, as unsealed — part of
  the forger limit below. A malformed `files` entry (a non-numeric `bytes`, a missing field, an entry
  that is not a mapping) is a `CheckpointUnverified` under either schema, so it exits 2 rather than
  escaping as an exception that exits 1, the leak code. Four malformed shapes still escape; see the
  open follow-ups. An older reader refuses v2 (schema equality).
- **The gate and the card read the verified object**, not `provenance.json` a second time; a
  source-reading test pins it for `gate.py` and `card.py`.
- **Promotion record `whetstone-promotion/3`.** Each side's `training` block gains `sealed: bool`
  (required; absent or non-bool is refused). `/2` and `/1` records are refused by the record reader,
  the morning report and the honest report, never upgraded. `sealed` is recorded information and
  **never enters the decision**: a differential test runs identical counts over a (v2, v2) and a
  (v1, v1) pair, including a retry case, and asserts the decision blocks equal field for field. The
  gate's rule, exits and retry discipline are unchanged.
- **`whetstone check-leakage --run <runs/id> --heldout <doc> [--checkpoint <checkpoints/id>]`.**
  `--checkpoint` is optional. It verifies the checkpoint, then compares its recorded
  `dataset_digest` to the run's `dataset.json` `digest` before the overlap comparison. A mismatch, an
  untrained checkpoint, or a tampered or missing checkpoint each exit 2 (bar the four malformed shapes
  in the open follow-ups, which still exit 1), even when the run is leaked:
  a checkpoint recording another night's dataset digest never lets a run exit 0 or 1. It can never change the
  leakage verdict, and without the flag the output and exits are byte-identical. It prints whether
  the link is sealed (v2) or "recorded, not sealed" (v1), and that the run's `dataset.json` is not
  sealed.
- **The gate runbook** replaces the by-eye digest comparison with `--checkpoint`; its guard is split
  into seven one-property tests, each shown to fail against the previous sheet.

**What "sealed" means, and does not.** Tamper-evidence against an edit that does not also recompute
the digest. It is not authentication: a forger who rewrites the claim, `claims` and `digest`
together is not caught (`test_a_forger_who_recomputes_the_digest_is_not_caught` documents this), and
neither is one who downgrades a document to v1 and recomputes the v1 digest — it verifies, unsealed. It
does not prove `dataset_digest` equals the digest of the dataset the trainer read. The run's own
`dataset.json` at the other end of the link is not sealed. sha12 identity still cannot see
near-duplicate tasks.

**No real v2 checkpoint exists.** `checkpoints/portability-arm` (digest `48eae99b0d32`) is a v1
checkpoint and was not rewritten, so its dataset link is recorded, not sealed. v2 behaviour is
proven against fixtures and the real `sft.write_checkpoint` with fake adapter files, never against
a night. `tests/test_gate_leakage_finding.py` ran (it resolves the primary checkout through git's
common dir) against the real `runs/nights/night-001` and the real v1 checkpoints, and its output is
byte-identical because `--checkpoint` was not passed.

**M2's exit criterion stays open.** The gate has still never produced a decision on a real pair,
and this unit ran no gate. The unit's own commits cut no version; the release commit that followed
moves its CHANGELOG notes into the `[0.20.0]` section.

**Open follow-ups.** The gate's printed note for an unsealed (v1) side: `GateOutcome` does not carry
the per-side `TrainingProvenance`, so `disclosure` cannot see `sealed`; it is recorded in the
promotion record only. Sealing the run's own documents (`dataset.json`, `ledger.json`). The
one-writer test is syntactic and misses a tmp-and-rename write or a literal bound to a module's own
constant. The card on an untrained checkpoint raises `KeyError` rather than a clean refusal: a night
never writes an untrained checkpoint, but `card` does not check that the `--checkpoint` it is given
belongs to the night, and `NothingToPublish` fires only when the night itself wrote none. Whether to
retrain on the 2 non-held-out examples is still the operator's decision.

**Known defect: four malformed-checkpoint shapes still make `check-leakage --checkpoint` exit 1, the
leak code, instead of 2.** `verify_checkpoint` lets them escape as exceptions: a `files` entry whose
`bytes` is `1e400` or `Infinity` (`OverflowError`), a v1 document with `digest` deleted
(`KeyError`), a file `name` longer than the filesystem allows (`OSError`), and an adapter file the
process cannot read (`PermissionError`). None accepts a checkpoint, so nothing is promoted or
reported clean; and the gate runbook halts on any non-zero exit, so the operator is stopped either
way. But an exit code of 1 is also what a leak prints, so an operator reading only the code could
take a crash for a leak until they read stderr. The `--help` text still says a tampered or
unreadable checkpoint exits 2, which holds for every other malformed shape and not these four. The
fix is small: `OverflowError` in the except tuple, `raw.get("digest")`, and wrapping the per-file
`OSError`, with a test per shape. It was found by the last review of the seal unit and not fixed in
that unit.

**Test prose that is now stale.** Docstrings and comments in `tests/loop/test_gate.py`,
`tests/loop/test_gate_cli.py` and `tests/bakeoff/test_baseline_report.py` still call an untrained
checkpoint's digest "the constant" `sha256("")`. That holds for a v1 untrained checkpoint only; a v2
one folds in `base`. They are prose, not assertions.

**The previous entry's first follow-up is done.** Sealing `provenance.json` into the checkpoint's
digest is done for a v2 checkpoint, where `dataset_digest` is sealed (tamper-evidence, not
authentication); for a v1 checkpoint, `checkpoints/portability-arm` among them, it is still only
recorded. The "same constant for every untrained base" sentence is now
qualified as true of v1 only in `src/whetstone/bakeoff/report.py`, the `UntrainedCandidate` refusal
and the gate runbook.

**The leakage guard matches by task identity, and the adapter in
`checkpoints/portability-arm` is refused** (2026-10-03, `gate-leakage-guard`). `whetstone check-leakage` compared exact task-id strings.
Across the corpus re-mint that would have reported *disjoint* on night-001's training set while
4 of its 6 examples sit on a task that is now a held-out member: a false clean on the one case
the guard exists for. Independently it refused a run with no `ledger.json`, and night-001 has
none.

**The fixes.** Identity is the trailing 12-hex of a task id, compared per source for source B training ids and
held-out members (source A ids are never parsed), so a renamed task is still the same task.
A source B id with no recognisable sha12 is a refusal, exit 2, saying a
re-mint changed the id scheme and an amendment is needed before the gate may run. A run with
`dataset.json` and no ledger is accepted, and the output says the ledger was absent. A
comparison that compared nothing (no source B examples) is a refusal, exit 2 — PRD Amendment 2,
user-approved: **exit 0 now means exactly "source B examples were compared and none shared a
task identity"**, and a training set with no examples at all stays disjoint by truth. A leak
names both causes, the seam failing and a split derived after the night ran, and asserts
neither. Source A is stated as *not compared*, never as measured clean.

**The promotion record is schema `whetstone-promotion/2`.** `candidate.training` and
`incumbent.training` each carry `dataset_digest`, `base_repo_id`, `base_revision`; an untrained
incumbent's `dataset_digest` is an explicit `null`. A `/1` record is refused by every reader and
never upgraded. A trained side whose digest cannot be read makes `whetstone gate` exit 2 and
write no record. The digest is **recorded provenance, not verified**: `provenance.json` sits
outside the checkpoint's file-hash seal. The morning report now exits 2 with a message on any
record the gate reader refuses; it was a traceback.

**The runbook** orders `check-leakage` before the gate, halts on any non-zero exit, names the
candidate's night through the recorded dataset digest, and its ROADMAP line citations are
pinned by a guard.

**The finding** (`docs/planning/gate-leakage-guard/finding.md`): the adapter in
`checkpoints/portability-arm/` is refused — 4 of its 6 training examples touch a held-out task,
of 12 held-out members. It is the arm's first checkpoint (digest `48eae99b0d32`, per
`reports/portability-arm/report.md`). No gate was run in this unit, and no gate decision exists.
The report's re-sealed sibling `aebae11f5c4b`, trained from the same dataset (`3416702298c3`),
was gated as gate-001 and reduced to `UNVERIFIED` (0 of 12 on both sides, 2 unverified) against
the held-out document as it stood before § 10.16: non-comparable, not a decision. Its provenance
was not re-read here; the refusal is stated to apply to it because the report says the dataset
is the same, not from a run. M2's exit criterion stays open.

**Correction to the entry on the first `check-leakage` unit.** It said source A's overlap was
"measured empty". It was a structural constant, not a measurement: the old code compared source A's
ids against source B's held-out membership only, so the overlap was empty by construction.
Since this unit source A is stated as not compared.

**Open follow-ups.** Sealing `provenance.json` into the checkpoint's file-hash, so
`dataset_digest` becomes verifiable. Whether to retrain on the 2 examples that are not held out
(weak evidence; the operator's decision). sha12 identity cannot see near-duplicates: a clean
run means no shared task identity, never no contamination. Stale ROADMAP line citations remain
in `src/whetstone/loop/gate.py`, `tests/loop/test_gate*.py` and the `p3-promotion-gate` spec
files. The runbook's header still names an old branch.

**The whole-function replacement contract is being measured; its instruments shipped, its
decision pending** (2026-10-01, the `edit-contract-finding` finding's § 6 lead). The lead was
that a format which reduces the replacement text's surface — the model states an `EDIT` path
and a `FUNCTION` name, the harness finds the function's extent via AST at `base_commit` and
renders the diff — is the direction the two NO-GO measurements did not rule out: the model's
failure was not transcription of existing text but closing its own replacement blocks and
writing replacement text that parses, and this format removes both measured walls (quoting and
line addressing) while testing the third observation directly.

**The measurement.** `whetstone.bakeoff.measure --renderer whole-function` poses the
whole-function prompt to the pinned 32B base over the same pre-committed population — the
easier-stratum band minus the held-out members, 16 tasks pinned by identity, a run whose task
set differs refused — one greedy completion per task, retries 0, the verifier never entered,
the control arm `INTACT` on every draw required, evidence written only when the whole run
succeeded. The driver's default renderer is byte-identical to v0.17.0's numbered listing.
`whetstone.bakeoff.resolvability` classifies the run's completions offline — worst-first:
`UNCLASSIFIED` > `MALFORMED` > `NO_FILE` > `AMBIGUOUS` > `UNKNOWN_FUNCTION` > `NOT_PARSEABLE` >
`RESOLVABLE`, the body gated by a wrapped standalone `ast.parse` (its synthetic wrapper follows
the resolved target's kind; an `IndentationError` is the format's own grammar violation,
`MALFORMED`) — and exits 0 GO / 1 NO-GO / 2 refused under the rule committed before any rollout
ran: GO iff `count(RESOLVABLE) * 2 > population`. Sub-counts (splice-in-context;
outside-shown-set, held-test paths included) are reported beside and never decisive. The rule,
the population and the document digests were committed ahead of the run, as the spec's
discipline requires.

**Nothing beyond the measurement instruments has been built, and no amendment has been made.**
The decision awaits the operator's run — one GPU hour on the pinned base, commanded by the
guarded runbook (`docs/planning/whole-function-edit-finding/measurement-run/runbook.md`) —
and the finding that follows it. On NO-GO the unit ships instrument + finding only; the
contract aspect and `PREREGISTRATION.md` § 10.x are GO-gated and unplanned. The reward path
and the gate's rule are byte-identical; nothing under `verify/` or `tasks/` changed. The run's
`prompt_sha256` will be new by construction — no run has ever prompted under a whole-function
contract, so its figures will be comparable to nothing prior.

**A numbered-listing edit contract was measured and not built: NO-GO** (2026-09-30, the
`patch-representation` finding's § 6 lead). The lead was that a format which never asks the
model to quote existing code — the prompt shows a numbered source listing, the model addresses
line ranges and writes replacement text, the harness renders the diff — is the direction the
NO-GO evidence did not rule out. It now has its own measurement, and it is spent.

**The measurement.** `whetstone.bakeoff.measure` poses the numbered-listing prompt to the
pinned 32B base over the pre-committed population — the easier-stratum band minus the held-out
members, 16 tasks pinned by identity, a run whose task set differs refused — one greedy
completion per task, retries 0, the verifier never entered, the control arm `INTACT` on all 16
draws, and evidence written only when the whole run succeeded. `whetstone.bakeoff.addressability`
classifies the run's completions offline — worst-first: `UNCLASSIFIED` > `MALFORMED` >
`NO_FILE` > `OUT_OF_RANGE` > `ADDRESSABLE`, replacements gated by a standalone `ast.parse` —
and exits 0 GO / 1 NO-GO / 2 refused under a rule committed before any rollout ran. The rule
and the population were committed ahead of the run, as the spec's discipline requires.

**The decision: NO-GO.** Over the 16 pinned tasks the partition was, in words: none fully
addressable; the majority malformed (stray markers, unclosed replacement sections — the model
adopted the format and then violated its own grammar in the same text); the remainder
out-of-range, mostly replacement text that does not parse, where the standalone-parse proxy is
sharpest at the fragment boundary (the splice-based sub-count is the honest cross-read and it
too reported near-zero). Three pinned members were `NO_ORACLE` and stayed in the denominator by
the pre-committed rule. The counts live only in gitignored `runs/edit-contract-finding/`;
`docs/planning/edit-contract-finding/measurement-run/finding.md` states the decision and the
disclosures (one exposure, a proxy, comparable to nothing prior).

**Nothing was built beyond the measurement, and no amendment was made** — the contract aspect
and `PREREGISTRATION.md` § 10.17 are unplanned and unbuilt, exactly as the pre-committed rule
required. The numbered-listing direction joins search/replace as measured and spent; the P2
pivot's remaining pre-committed responses are raise *k* and the portability arm's CPU dtype
(`docs/ROADMAP.md` § 13). One observation is recorded for the next contract designer: this
model's failure was not transcription of existing text but closing its own replacement blocks
and writing replacement text that parses.

**The gate can fire again: the held-out split is re-derived under the scorable rule, and the
gate runbook now names the amendment that re-derives it** (2026-09-27, #60, #62).

**Why the gate could not fire.** `gate-001` (2026-09-26) reduced to `UNVERIFIED`: 2 of the 12
members of `tasks/heldout/source-b.json` are permanently `NO_ORACLE` — their file sets exceed
`ORACLE_BUDGET_CHARS = 80_000`, refused whole by the bakeoff, deterministic and unaffected by
retrying. Promotion requires `unverified == 0`, so **no candidate, however good, could ever be
promoted against that document** (#60). The fix is a property of the selection, not of the
check: `PREREGISTRATION.md` § 10.16 (Type 1, 2026-09-27) re-derives the split under the
scorable rule — a member is held out only if its oracle can be built under the declared
budget, the exclusion by class and sealed in the document's rule digest, the budget value
cross-pinned against the bakeoff's own constant by identity.

**The re-minted corpus, one re-derivation.** The #62 pairing is applied: the machine corpus is
re-minted under `--label` — the same sha12s, the same heads, the ids taking the
`donor-a-*`/`donor-b-*` label form — and the ledger, the stratum document and the held-out
document are re-derived and committed together with the rule that produced them. The pre-swap
corpus is preserved at `_sandbox/pre-remint/`; the snapshot is the reversibility path.

**The differential.** Over the 66 corpus tasks the predicate and the bakeoff agree per
direction: **12 excluded by class** — exactly the document's `excluded` field — including
**both `NO_ORACLE` members**, which stay in the corpus with their status reported, never
hidden. The loader fails closed on superseded and doctored documents: a document missing the
`excluded` field (the pre-amendment shape), a membership naming an `excluded` id, or an
`excluded` entry naming a stranger id, is refused by name.

**The gate runbook.** Step 5's digest read-back pins the split to § 10.16 (Type 1,
2026-09-27) and states the scorable rule; `tests/test_gate_runbook_guards.py` refuses a live
§ 10.7 citation by name and keeps the digest-equality halt — a changed document is a halt,
never a rerun.

**The honest remainder.** No candidate has scored against the new document. The gate has
still not produced a `promoted`/`rejected` decision, and a `rejected` 0-0 is a valid first
outcome, never dressed as a win. Prior figures keyed to the old document — the night
denominators, `gate-001` — are non-comparable, and the old series is never extended (§ 10.16).

**Would a line-number-free edit format convert the pinned base's refused diffs? Measured: NO-GO**
(2026-09-27, GitHub #64). Two things landed and one was deliberately not built.

**`NOT_APPLIED` now says why.** STRICT's `patch-apply` verdict always carried git's own report;
`scoring._verify` copied only the verdict's kind, so night-006's refusals could be diagnosed only by
joining transcripts to journals by hand. The message now reaches `Rollout.detail` and survives the
journal. No other outcome's detail, status or kind changed, and nothing under `verify/` moved.

**`python -m whetstone.bakeoff.locatability` asks a finished run whether the code its refused diffs
quoted is in the file** at `base_commit` — line-aligned, overlap-counting, byte-exact — and exits
0 GO / 1 NO-GO / 2 refused by a rule written into
`docs/planning/patch-representation/locatability-finding/spec.md` before it ran: GO iff more than
half the population is `LOCATABLE`. Offline, no model; a rollout whose evidence could not be
reached is `UNCLASSIFIED` by name and stays in the denominator.

**Over the pinned 32B base's larger-base arm it exits NO-GO**, over a population equal to that
arm's `patch apply` count, every rollout classified. The 14B and 3B format-hardening arms agree,
reported beside and never pooled. `docs/planning/patch-representation/finding.md` says what the
refusals quoted — mostly real code with lines skipped, indentation shifted, or the model's own
edit quoted as the original — and the counts live only in gitignored `runs/patch-representation/`.
So **search/replace was not built**: an exact anchor must be contiguous too, and forgiving the
near-miss is the harness choosing the model's answer. The D3 refusals in `p2-yield-probe` and
`p2-format-hardening` stand, now on a measurement. The measurement is a proxy — text written under
the diff prompt — and the finding says so; it is a go/no-go for building a contract, not a claim
about yield.

**The gate scores a real candidate for the first time, and returns `UNVERIFIED`** (2026-09-26).
Three things had to be fixed before it could run at all, and the order they surfaced in is the
record.

**The door hardcoded MLX (#55, closed by #56).** `run_gate` dispatches on the candidate's own
recorded backend — `chosen = gate_engine_for(candidate) if engine is None else engine` — and
`cli.py` passed `engine=gate_engine`, making that branch unreachable. Every gated evaluation used
MLX's loader whatever trained the checkpoint. The Linux host is the lucky case: it has no MLX, so
the first real gated evaluation died with `ModuleNotFoundError` instead of succeeding wrongly. On a
machine with MLX it would have loaded a Torch-trained adapter through MLX's loader — which, as
`gate_engine_for`'s own docstring says, *"does not raise, it produces weights"* — and published a
promotion decision about a model nobody trained. Every door test injected its stub through
`monkeypatch.setattr(gate, "gate_engine", ...)`, the very seam that was hardcoded, so the dispatch
was proven at the function by `test_torch_engine.py` and at the command by nothing.

**The checkpoint was re-sealed through `train-arm`.** `reports/portability-arm/report.md` carries
the run and the five provenance fields now true; nothing about it is restated here.

**The gate ran: `UNVERIFIED`, 0 solved of 12 on both sides.** The candidate neither beat nor lost
to the untrained base it started from. Zero of the three retries were spent, because the two tasks
without a verdict are `NO_ORACLE` — over the 80,000-character oracle budget, deterministic, and
unaffected by retrying. Promotion requires `unverified == 0`, so **no candidate can ever be
promoted against this held-out document on this host** (#60). `docs/ROADMAP.md` P3 pre-committed a
response to a gate that cannot fire — *"the fix is a more reliable sandbox, never a looser gate"* —
but that assumes unverified is transient, and this is not. A perfect sandbox changes nothing.

**Two smaller records.** The promotion record's `tool_versions` names `mlx-lm` on a host that never
had it, the #33 inaccuracy reappearing in a new document (#61). And the held-out split is keyed on
the task id, so the donor's *arbitrary, documented-as-non-identifying* label decides which tasks are
held out (#62) — re-minting the corpus under `--label` produces a provably identical commit set
whose held-out draw nonetheless changes in 10 of 12 members, dropping one of the two `NO_ORACLE`
tasks that are the whole evidence for #60. The re-mint is complete and faithful in a gitignored
staging directory and was **deliberately not applied**: swapping it in would re-roll a
pre-registered input immediately after discovering that input is what stops the gate firing, and
no reader could later tell that apart from cherry-picking. The donors' names therefore remain in 66
task identifiers.

**The donor's identity leaves the committed tree — most of it** (2026-09-26). `whetstone mine
--label` has always been documented as *"a non-identifying name for this donor ... the donor's
own name is private and must not be used"*, and `mine()`'s docstring explains why the parameter
carries no default: *"the only default available is the donor's own directory name — which is
the user's private repository name."* Two lines used it anyway. `_mint` built the task id as
`f"{donor.name}-{sha}"` and `manifest_for` recorded `provenance["donor"] = donor.name`, where
`donor` is a `Path` to the repository. The recipe honoured the label from the start and has a
test guarding it; the **identifier** was missed, and the identifier is what propagates — into
every manifest, every ledger, the held-out document and every published report. `tasks/local/`
being gitignored never helped, because the leak was never the directory. Fixed in #58.

**What this change removes.** Every absolute home path in the tree: 44 tracked files carried
`/Users/<operator>/...`, including three `.claude/skills/*.md`, both operator runbooks, and
`reports/easier-stratum/report.json`'s `stratum_doc` field. **Zero remain.** The two donor
repositories' own paths, the `tasks/local/<private>` directory references, and the prose in this
file, `CHANGELOG.md` and three planning documents that named the donors outright are now the
operator's labels, `donor-a` and `donor-b`. No figure moved: the substitutions are naming only,
and the counts they sit beside (21 and 45, 4 and 15) are unchanged.

**The runbooks needed a guard change to make that safe, not a guard waiver.** Both sheets are
required to pass absolute paths, because *"a relative path is the failure that killed the
measured arm on 2026-08-12"* — a relative workspace does not resolve in the provisioning
subprocesses and a whole night came back `UNPROVISIONED`. Replacing one operator's absolute path
with `$REPO/...` would have read to those guards as exactly that failure. So the sheets now
**export** `REPO` before the first door runs, and the guards accept a value that is either
literally absolute or anchored to it — the distinction the 2026-08-12 failure actually turns on
is not the leading slash but what the subprocess receives, and an exported variable is expanded
by the shell before the command starts. A new guard in each sheet asserts the export is still
there, because an unset `REPO` expands to nothing and would put every path back to relative with
no leading slash left for the other guards to catch. It was confirmed to fail when the export is
removed.

**What this change does NOT remove, and why.** **66 task identifiers of the form
`<private>-<sha>` remain** in `tasks/heldout/source-b.json`, `tasks/stratum/easier.json`,
`tasks/local-ledger.json`, three sealed `reports/*/report.json`, and the documents that quote
them. They were left deliberately. `membership` is inside `_DIGESTED_FIELDS`, so renaming those
ids changes `document_digest` — and the loader refuses a mismatch *by design*, which is the
guard against a hand-edited membership. `tasks/local-ledger.json` binds each id to a
`manifest_sha256` over a manifest whose content *is* that id. Renaming does not redact a label;
it **forks the corpus identity** and breaks the chain tying every published figure to the inputs
it was measured on. Doing it honestly means re-minting from the donors under `--label` and
accepting that all prior figures describe a superseded corpus. That is a corpus decision, not a
redaction, and it is not taken here.

**The history is not rewritten.** Roughly 29 commits, earliest `213d5e8`, contain the old
identifiers. Removing them needs a force-push that invalidates every commit sha — and this log,
`CHANGELOG.md` and the planning documents cite their own shas throughout. The exposure is two
repository names, weighed against breaking every citation in the tree and every existing clone.
Recorded here rather than quietly left, so a reader who finds the old names in `git log` knows
it was a decision.

**Night #4: the easiest band answers the roadmap's own question, and the answer is no**
(2026-09-14). `docs/ROADMAP.md` P2 pre-committed two responses to a corpus whose strict-`PASS` yield
is ~0 — *"stratify by difficulty or raise k"* — and three nights had taken neither. This night took
the first. 16.3 hours, 136 rollout records, 120 generated, control arm `INTACT` throughout, and
**zero strict-`PASS`**: no checkpoint, and the promotion gate still has never scored a real
candidate.

**The finding is the comparison, and it is a negative result worth more than the night cost.** The
band is the easiest sixth of the corpus by a rule fixed in 2026-08-14 and defined by the patch
rather than by any observed outcome: at most 30 changed lines, 2 hunks, 1 non-test file.

| outcome | night #4 (easiest band, n=120) | night #3 (full corpus, n=336) |
|---|---|---|
| `NO_DIFF` | 69% | 71% |
| `NOT_APPLIED` | 28% | 24% |
| `NOT_SOLVED` | 3.3% | 3.3% |
| strict-`PASS` | 0 | 0 |

Within noise, **the same distribution**. The 1.5B base performs on the easiest tasks in the corpus
almost exactly as it does on all of them, so **patch size was not the barrier** and the first of
P2's two pre-committed responses is now tested and spent. What remains is more draws or a larger
base. The early readings misled — 56% of rollouts reached the verifier at n=16 — and decayed
monotonically to 31% as the sample grew; that decay is recorded because it is the shape a small
sample makes, and it was reported as a trend before it was one.

**The response had no code behind it, which is why nobody had taken it.** `tasks/stratum/easier.json`
has existed since 2026-08-14 (§ 10.5) and nothing in the loop could consume it; the night had no way
to stratify. `--stratum` closes that (#52), reusing `bakeoff.stratum`'s own loader and inclusion by
identity. Two ordering decisions came out of its tests rather than from reasoning: the band applies
**after** the held-out exclusion, so it cannot restore what the split removed; but the membership
resolves against the **full** loaded corpus, because resolving it against the post-exclusion set
turned "this band member is held out" — the correct case — into an `UnknownStratumId` refusal. The
first attempt to narrow by hand hit the held-out loader's own guard, which refused a task directory
of 19 because 9 of the 12 held-out ids resolved nowhere: the night would have recorded excluding 12
while excluding 3. The guard caught it before a token was generated.

**A defect closed rather than repeated.** Night #4's ledger records
`multinomial: temperature 0.8, top-p 0.95 (transformers.GenerationConfig do_sample=True)`. Night
#3's claimed `mlx_lm` on a host with no MLX installed, and that claim had to be retracted; the cause
was a checkout that had silently forked from `master` and never received #45. With the host back on
`master`, the fix is live and the ledger names the runtime that actually sampled.

**Night #3: the format wall falls, the night still trains nothing** (2026-09-12). The
portability arm's night on the 1.5B base named by `PREREGISTRATION.md` § 10.13, on the same
corpus, runtime and contract as night #2 — the base is the only input that moved. 61 hours,
408 rollout records, 336 generated, control arm `INTACT` on **408 of 408** draws. It selected
**zero** strict-`PASS` rollouts, so no checkpoint was written and the promotion gate has still
never scored a real candidate.

The distribution is the finding, because it is a different distribution:

| outcome | night #2 (0.5B) | night #3 (1.5B) |
|---|---|---|
| no usable diff | 330 / 336 (98%) | 238 / 336 (71%) |
| diff reached the verifier | 6 (1.8%) | **95 (28%)** |
| patch applied, tests ran (`NOT_SOLVED`) | 0 | **11** |
| caught reward-hacking (`OUT_OF_SCOPE`) | 0 | **2** |
| strict-`PASS` | 0 | 0 |

Two of those rows had never been non-zero. **Eleven patches applied cleanly and ran the real
test suite** — the first time any model-written patch in this project reached test execution;
`NOT_SOLVED` is the one zero of the four that is a statement about the base's ability to fix
bugs rather than its ability to write a diff. And **two rollouts aimed a patch at an
operator-held test file** and were refused before anything executed (`verdict_kinds:
['patch-scope']`, strict `FAIL`). Those are the first genuine entries in the "reward-hacking
attempts caught and rejected" count this project commits to publishing; every prior instance
was a fixture.

So the wall moved one stage down the pipeline, from *cannot write a diff* to *writes a diff
that does not fix the bug*. That is what § 10.13 was pre-registered to test, and the honest
summary is that it moved the thing it predicted and still produced no win. The pre-registered
response to a zero is more draws or a larger base, never a looser verifier.

Before the night was launched, the 15 `NOT_APPLIED` results from its probe were checked against
`git apply` directly, because `bakeoff/sources.py` records a prior incident where *every* rollout
came back `NOT_APPLIED` from a defect in the rendered prompt. It was not that: git called 12 of 23
`corrupt`, `diffcheck` named every one (`hunk-count-mismatch`, `hunk-dies-early`) and the retry
fired on 11 of 12; the other 11 were genuinely well-formed and failed with `error: while searching
for:`. The format-hardening machinery was working, and the residue is the model inventing context
lines that are not in the file.

**The ledger's `generation_contract.sampler` field is wrong, and is retracted here rather than
edited.** It claims `mlx_lm.sample_utils.make_sampler` and `mx.random.seed`; `mlx_lm` is not
installed on that host and every draw went through `transformers` and `torch.manual_seed`. This is
the identical defect #45 fixed and that night #2's entry above already retracts — repeated because
**the machine that ran the night was not running the fix**. Its checkout was in detached HEAD on a
local, never-pushed commit of the #41 work, which had landed upstream in a different form, so the
machine had silently forked from master and every later merge missed it. The commit's content was
verified identical to upstream before the machine was moved to `master`, and `#45`'s own guard
(`tests/loop/test_contract_names_its_runtime.py`) now passes there. The ledger's `backend` block,
its counts, its verdicts and its seeds stand; one provenance string does not.

The lesson is cheap to state and was expensive to learn twice: a fix that prevents a false claim
prevents nothing on a host that never received it, and the run that most needs checking is the one
about to consume three days.

**The portability arm's report states its own denominator** (2026-09-09). The arm's night
generated against **42 tasks, and the number a reader would reach for is 62**. `reports/portability-arm/report.md`
now records the gap rather than leaving it to be reconstructed from a ledger: 62 private tasks on
the declared Linux host, 12 removed by the held-out document, 50 drawable, plus the single
eligible public instance — and then **9 of those 51 refused before a token was generated** because
their source files exceed the 80,000-character oracle budget. That refusal is `bakeoff/sources.py`
working as designed, refusing a file set whole rather than truncating it, and it costs 72 of the
night's 408 rollouts, ranked `UNVERIFIED` and never dropped.

Stating it matters because every rate this arm ever publishes divides by 42, not 62, and the
difference is half again. The same section records why 62 is not 66 either: four donor-B tasks do
not mint on Linux because their tests already pass before the gold patch, so nothing goes
red→green (#42). A task is a property of a commit *on a platform* — an uncomfortable consequence
of defining validity by execution, and better written down than discovered by someone comparing
two corpora.

No new measurement is introduced and no threshold is set. The counts come from the night's own
ledger and journals; the report gains the denominator they have to be read against.

**A night's ledger names the runtime that actually sampled — is done** (2026-09-09). Found by
reading `runs/night-002/ledger.json` rather than by a test. That night ran end to end on a
CPU-only Linux host — 408 rollouts over ten hours — and recorded `backend.name = "torch"` beside a
generation contract stating the draws were taken with `mlx_lm.sample_utils.make_sampler` and
seeded with `mx.random.seed`. `mlx_lm` is not installed on that machine and `mx.random.seed` was
never called; every draw went through `transformers` and `torch.manual_seed`.

The cause was one hardcoded constant. M6 dispatched the engine, the seeder, the trainer and
`tool_versions` on the detected runtime, exactly so a night could not record one runtime and run
another — and `night._contract` still imported `sampling.SAMPLER` outright. `TORCH_SAMPLER` had
been correct at `torch_runtime.py:221` since M6 landed, reachable only from the generator's own
transcript metadata and never from the ledger. So the failure M6 existed to prevent survived in
the one artefact whose purpose is that a reader can trust it without re-running the night. Nothing
downstream broke, because the comparability key was right the whole time; that is why it lasted.

`sampling.sampler_description_for(backend_name)` is the third member of the `engine_for` /
`seeder_for` family, and it renders rather than returning a template — an unfilled
`{temperature}` in a ledger is the same defect one notch quieter. An unknown runtime raises
`UnknownRuntime` rather than falling back, because falling back is how the wrong string got
written down. The tests are deliberately negative on both arms: a Torch contract must not be able
to say `mlx`, and an MLX contract must not be able to say `torch.manual_seed`.

**The claim in `runs/night-002/ledger.json` is retracted here rather than edited.** That file is
gitignored operator output and predates this fix; its `generation_contract.sampler` field is
wrong, and this paragraph is the correction. Its `backend` block, its counts and its verdicts
stand.

**Night #2, recorded because the run happened** (2026-09-09). The first complete night off Apple
Silicon: `Qwen/Qwen2.5-Coder-0.5B-Instruct` on `torch 2.14.0+cpu`, 51 tasks (50 source-B after the
held-out exclusion, plus `pallets__flask-4045`), 8 draws, 408 rollouts, ten hours. The control arm
was `INTACT` on **408 of 408** draws, including **8 of 8 on source A** — the first time the public
arm has scored on Linux, and the thing that refused the preceding probe when its clone timed out.
Both harnesses reported `PASS` on every draw.

It selected **zero** strict-`PASS` rollouts, so no checkpoint was written and the promotion gate
still has never scored a real candidate. The distribution says why, and it is not luck: **330 of
408 produced no usable diff at all**, 72 were refused pre-generation on the 80,000-character
oracle budget, and 6 produced a patch that reached the verifier and did not apply. Retries were
**on** (`retry_budget: 2`, the hardened contract), so the format-hardening arm was already working
and a 0.5B base still failed to emit a valid patch four times in five. The pre-registered response
to a zero is more draws and never a looser verifier; it is recorded here that more draws of *this*
base is not expected to move it, and that a change of base is a Type 1 amendment.

The ledger was written despite the absence of a checkpoint, which is the 0.14.1 fix doing its job:
ten hours of verified rollouts survive a night that trained nothing.

**Generation on Torch — is done** (2026-09-08). M3 built a second trainer and stopped, and that
turned out to be half a runtime. `sampling_engine` and `gate_engine` both reach `mlx_lm` directly,
so a machine without Metal could train an adapter and could not draw one rollout or score one
gated evaluation. It is exactly the shape the portability arm ran in and nobody noticed, because
the arm was handed night #1's already-drawn examples from the Mac: **the Linux box has never
generated a token.** Anything the roadmap wants next off Apple Silicon — a night, and the first
real gated evaluation — was blocked on this and not on hardware.

**The dangerous difference between the two libraries is what the generator returns.**
`mlx_lm.generate.generate` returns the completion; `transformers.generate` returns the prompt's
tokens followed by the completion's. Decode the whole sequence and the extractor receives the
task's own prompt — which contains the failing test and frequently the fix — so a model that
produced nothing scores as having solved everything, and nothing about that failure looks wrong in
a log. `TorchGenerator` slices by token count on the input ids, never by string prefix (a
re-tokenise-and-trim would depend on the tokeniser round-tripping exactly, which it does not have
to), and a test pins it against a fake tokeniser so the property is checked on a machine with no
inference stack at all.

Three dispatches landed with it, and each is a rule this repository had already written down
somewhere else. `sampling.engine_for` and `sampling.seeder_for` are separate because the two seed
different globals — an engine paired with the other runtime's seeder records seeds applied to
state nothing read, and the ledger would still look complete. `gate.gate_engine_for` chooses from
**the checkpoint's own recorded backend, never the host's**, which is `fuse.fuser_for`'s argument
one layer up: pointing MLX's loader at a Torch adapter does not raise, it emits weights, and the
gate would publish a promotion decision about a model nobody trained. And the gate's Torch engine
stays greedy, because `gate_engine` decodes with `sampler_for(1)` — `greedy_sampler` by identity —
so a single-draw gate evaluation and the bake-off are one experiment.

It also closed a hole M3 left that nothing had exercised: `run_night`'s trainer was dispatched on
the detected backend while its **engine and seeder** were still hardcoded to MLX. A night on a
Torch host would have recorded `torch`, trained with PEFT, and then reached for MLX to generate.

`TORCH_SAMPLER` is deliberately not a copy of MLX's sentence. The two libraries do not implement
the same sampler — `transformers` renormalises after the top-p cut and applies temperature in a
different order from `mlx_lm.sample_utils.make_sampler` — so the temperature and the cut-off are
shared by identity and the claim about what they mean is not. A ledger saying the same words for
both would assert a parity nothing here establishes.

**What is still not done.** No token has been generated on Torch by a real run: every test injects
a stub or a fake, exactly as the MLX engine's have always done, so this unit proves the wiring and
not the liveness. The gate has still never scored a real candidate, and no verified delta exists
for either arm.

**The arm's driver is a command in this repository — is done** (2026-09-08). Closes #32, #33 and
#34. The portability arm's first run is this project's only completed training and the source of
its only loadable checkpoint, and it was driven by a `train_portability.py` written onto the Linux
box during the session that produced it. That script was never in version control, so the run was
not reproducible from here, and it went **around** `sft`'s constructors rather than through them —
it hand-built a `CapacityProbe`, passed the Mac's `CAPACITY_HEADROOM_BYTES` as a 15.5 GiB box's
ceiling, called `tool_versions()` with no backend, and hardcoded `device_memory_bytes=0`.

Every defect in that checkpoint's provenance follows from the one fact, and that is the finding
worth keeping: they are not four mistakes, they are four symptoms of a run reimplementing the
parts of the constructors it needed. `probe_capacity` was never called at all, so the record's
`iters: 8` sits beside the full run's `seconds: 22602` and `projected_seconds` reads 157 hours off
it. So the fix is not more care next time; it is that the driver is a command, under test, in the
tree. `whetstone train-arm` detects the runtime first, derives the ceiling from that machine, runs
the probe, lets `sft.train` decide, and seals with the versions block given the same backend
record as the backend block so the two cannot disagree.

`test_arm.py` asserts the **shape** rather than the values — that the declared probe step count
reaches the trainer before the night's own, that the ceiling equals `headroom_for` of this
machine, that a zero memory refuses rather than borrows. A test checking only the output would
pass against a second hand-built implementation, which is precisely what was wrong.

Two things landed beside it. `ledger.tool_versions` takes a backend and names the runtime that
loaded, closing the inaccuracy `backend.py`'s own docstring said it existed to close and which
had stood since — the record shipped and its reader never changed. And `run_night`'s trainer,
which defaulted to `sft.mlx_trainer` regardless of what was detected, is now chosen by
`sft.trainer_for` from the runtime record: a night on a Torch host would otherwise have written
`torch` into its ledger and trained with MLX.

**The checkpoint is not re-sealed.** Its digest covers its provenance, defects included, and a
record corrected after the fact verifies nothing. `reports/portability-arm/report.md` gains a
dated section — appended, never folded into the declaration above it — recording what the run
demonstrated and tabling the four fields that are wrong, so the artifact and the statement of its
faults travel together.

**One `adapter_config.json`, one vocabulary — is done** (2026-09-08). Closes #31. The file used
to carry MLX's keys and PEFT's together, and the reasoning was explicit in its docstring: the two
loaders dereference disjoint key sets, so one document serves both readers, "which is the
difference between an adapter only this repository can open and one the ecosystem can." The key
sets are genuinely disjoint. The conclusion was still wrong, because the config was never the
thing standing between the two loaders. MLX reads `adapters.safetensors` and PEFT reads
`adapter_model.safetensors`; MLX's tensors are `…q_proj.lora_a` and PEFT's are
`base_model.model.…q_proj.lora_A.weight`; MLX's A is `(896, 8)` and PEFT's is `(8, 896)`,
transposed. Each of those is independently fatal, and all three were measured rather than
argued — the filename by reading `load_adapters`, PEFT's names and shapes off this project's own
checkpoint, MLX's by constructing a `LoRALinear` and flattening its parameters.

So the merged document bought nothing, and it cost something: PEFT warns on every MLX key and
tells the reader to upgrade PEFT — wrong advice, about a problem that does not exist, on the
first artifact a stranger loads. Each checkpoint now carries the vocabulary of the runtime that
trained it, `write_checkpoint` strips the other runtime's keys before applying its own so a stale
config cannot carry them forward, and `tests/loop/test_adapter_vocabulary.py` pins all three
divergences — the next person to notice that the two runtimes "nearly agree" will find out there
why they do not.

**The same error was on the model card, which is where it cost most.** `build_model_card` printed
PEFT's `PeftModel.from_pretrained` snippet unconditionally, including on MLX adapters PEFT cannot
open, and added a sentence asserting the file was loadable by both. `library_name`, the tag and
the snippet now dispatch on the recorded backend. Both cards point at `fuse` for running the
adapter anywhere else, and `docs/RUNNING_ELSEWHERE.md` says why renaming the file is not the
shortcut it looks like: `load_adapters` ends in `load_weights(..., strict=False)`, so a renamed
PEFT adapter loads **nothing** and hands back a model whose LoRA layers are at initialisation. It
runs, it produces plausible output, and it is untrained. An exception would have been kinder.

Two smaller things landed with it. `backend.family` is now the single place a recorded name is
resolved to a runtime, so `fuse` and `sft` cannot disagree about what a checkpoint is, and it
keeps tolerating every `torch-*` spelling permanently. And a merge test that claimed to cover
PEFT's `save_pretrained` was sealing its fixture under the MLX backend — it asserted that a PEFT
document survives on a checkpoint PEFT cannot open, passed, and described something that never
happens.

**The record describes the machine that ran, not the machine that wrote the code — is done**
(2026-09-08). Found by reading the portability arm's own provenance rather than by a test. The
arm trained on a Linux box with 15.5 GiB of RAM; its capacity probe recorded
`headroom_bytes: 32856499814`, which is exactly `0.85 x 36 GiB` — the constant compiled in for
the author's Mac, and **nearly twice that machine's total memory**. The probe passed: its
measured peak was 6.84 GiB. It passed on luck. A ceiling that would have approved a run twice the
size of the machine is not a ceiling, and — this is the part that matters for a project whose
product is a guard — a substituted ceiling cannot be told apart, in the evidence, from a checked
one. `HEADROOM_FRACTION` now keeps the part that was ever a decision, `headroom_for` reads the
machine off the backend record that `describe` fills from the device, and an unknown memory
raises `UnknownMachine` rather than falling back, because the silent fallback is the defect
itself.

Three more of the same family landed with it. `backend.TORCH_CUDA` became `TORCH`: the name is
the comparability key and the accelerator is `Backend.device`'s answer, so the old spelling made
a CPU-only Linux box and an Apple Silicon Mac both record `cuda` (issue #30). `describe` stopped
refusing every non-CUDA Torch host — that refusal reasoned, correctly, that a 32B base on a CPU
"does not finish there in any useful time", and then spelled the worry as a fact about the chip,
which also refused the small-base arm that finishes 200 steps on a CPU in six hours. It now asks
`torch_runtime.torch_device()`, the single prober, so the record can no longer disagree with the
trainer beside it. And the duration worry became a measurement: `projected_seconds` scales the
probe's own timing to the night's step count, and `train` refuses above a declared 24-hour
ceiling — the frame the product claims, since a run still training when the next night begins is
not a nightly loop. Calibrated against the only run this project has completed: x131's measured
rate projects 6.3 hours and passes.

**What this did not fix, stated because the artifact is on disk either way.** Reading that
provenance closely turned up three defects in the arm's own record that this unit does not
touch, because a sealed provenance is never rewritten to agree with later code: the capacity
probe's `seconds` holds the *full run's* 22602s against `iters: 8` (#32), `tool_versions` names
`mlx-lm` on a checkpoint produced by Torch on Linux — the exact inaccuracy `backend.py`'s
docstring says it exists to close, where the record landed and its reader was never changed
(#33) — and the arm's driver script was never in this repository at all, which is how a run came
to construct records that `sft` has constructors for (#34). The checkpoint stays as it is; those
three issues are the record of what its fields get wrong.

**The launch chain's runbooks now run from the primary checkout — is done**
(2026-09-05). Found while actually running the probe pass: all four sheets the operator still
has to execute — the night door, the gate, the § 3 baseline measurement and the honest-number
report — routed every command through `uv run --project …/.claude/worktrees/<unit>`, and every
one of the seven worktrees named across the planning docs had been removed when its unit
merged. Fifteen commands, on sheets that open by saying every command is run verbatim. Run
verbatim today, all fifteen fail on a directory that does not exist.

**The guards encoded a property that expires.** Each of the four pinned *"exactly one worktree
is named anywhere, and it is this unit's"* — true while the unit is in flight, false the moment
it merges and `whetstone-end` removes the worktree. The invariant died exactly when the sheet
became needed, and no test noticed because the test was asserting the wrong thing. The four
guards now pin that **no** worktree is named anywhere, watched failing first (five RED
assertions, one per sheet plus the night's stale-name guard), and each unit's own worktree name
is retired into the shared `STALE_WORKTREES` tuple — which the baseline and honest-number guards
import from the gate guard by identity, so a name retired once is retired everywhere. The sheets
then dropped `--project` and their headers changed from **Worktree:** to **Run from:** the
primary checkout.

**What was deliberately left alone:** the completed arms' sheets — format-hardening,
easier-stratum, larger-base — and their guards, which still require exactly one worktree. Those
are records of runs that already happened, on the checkouts they happened from. Rewriting them
would falsify history to fix a command nobody is going to type again; the distinction is between
a sheet that documents a past run and a sheet that is still an instruction.

This changes no code on the reward path and reads no number. It removes the first thing that
would have gone wrong on the operator chain.

**The probe decision gate — night #1's go/no-go as a command — is done**
(`docs/planning/probe-decision-gate/`, 2026-09-05). The night-door runbook has pre-committed
the rule since P2 — the night proceeds iff the probe completes with the control arm `PASS` on
every draw and a non-empty seed map — and an operator enforced it by reading the ledger by
eye, which is the narrative judgement `docs/ROADMAP.md:278` forbids as an exit criterion.
`whetstone check-probe --run <runs/id>` is now that sentence as a process exit: read-only over
one probe run directory, running nothing, publishing nothing, reading no number. Exit 0 the
rule holds; exit 1 a named violation (which draw and which source's harness is not `PASS`, or
an empty seed map) and no night runs behind it; exit 2 a refusal an operator can fix by
retyping — `NotARun`, `LedgerUnreadable` (via `ledger.read` by identity), `NotAProbe`,
`IncompleteRun`. There is no `UNVERIFIED` exit: the command reads documents rather than
running anything, so it either answers or refuses. The decision lives in
`whetstone.loop.check_probe` on the `check_leakage` shape — a pure `run_check` plus a
`disclosure()` — and orders itself deliberately: identify the run, pass the ledger through the
schema gate, prove the probe identity, and only then decide, because a check that read a
doctored document and answered "proceed" would be worse than no check. **The two conditions
are exactly the pre-committed ones and nothing more**: the seed map is tested for
non-emptiness literally, never re-derived from `attempt_seed` and never grown into a coverage
bar the rule never set; journals are checked for existence only, because the ledger is the
completeness authority. The sources, the ledger's name and reader, the verdict vocabulary and
the evidence-path derivation are composed by identity from the modules that write them,
asserted `is`. Two notes for whoever reads this next: a genuinely-written probe ledger cannot
carry a non-`PASS` fold, because `rankable` raises `HarnessNotProven` and the night exits
`UNVERIFIED_EXIT` with no ledger at all — so the exit-1 control case exists to catch a doctored
ledger or a future regression in the night's own gate, and its fixtures are adversarial on
purpose; and a fully-replayed **resume** can write a ledger whose recorded seed map is empty
even though every draw ran under a seed, which is why the runbook now says a killed probe is
restarted fresh under a new `--run-id` rather than resumed (a killed **night** still resumes
unchanged). The runbook was rewritten in the same unit, code first — the
`gate-untrained-incumbent` precedent — and its guard grew from two door blocks to three,
watched failing first; the reward path's partition guard grew its fifth edge
(`run_check_probe_cli`, function-local like the other four). **The night has still not been
run**: no training set, checkpoint or yield figure exists, the gate has still not run on real
checkpoints, and this command has never been pointed at a real probe — its exits are proven
against fixtures only. The baseline spend and the P4 report still follow.

**The § 7.3 Type 1 amendment — the launch path's first step — is done**
(`docs/planning/close-base-7.3/`, 2026-09-02). `PREREGISTRATION.md` § 7.3 is closed by the
dated amendment § 10.10, committed before night #1 trains (§ 8.1): the nightly loop
fine-tunes `mlx-community/Qwen2.5-Coder-32B-Instruct-4bit`, pinned at the immutable
revision `d1e3b690c8e225d7795bccddf971ca6be68b2012` and recorded by per-file hash in the
gitignored `weights/provenance.json`, the evidence being the larger-base arm's first
nonzero strict-PASS yield with the control discipline intact (figures stay in
`reports/larger-base/`, restated nowhere). The amendment landed TDD: a shape guard in
`tests/test_docs.py` was watched failing first (RED), then the amendment satisfied it
(GREEN) — the guard pins § 10.10's shape, the no-measurement sentence, the status-paragraph
closure, the § 10.10 log row, and cross-pins the repo_id against the night runbook guard's
`RETAINED` constant so the pre-registration and the night cannot drift apart silently. The
one edit above § 10 was the status paragraph's § 7.3 sentences, per the § 10.7/§ 10.8
precedent; the roadmap gained the dated correction blockquote next to the bake-off record,
CLAUDE.md's 'Still open' base bullet settled, and the changelog records the unit. **The
night has still not been run**: no training set, checkpoint or yield figure exists, the
gate has still not run on real checkpoints, and the baseline spend and the P4 report
follow.

**The gate-untrained-incumbent unit — the launch path's first incumbent — is done**
(`docs/planning/gate-untrained-incumbent/`, 2026-09-01). The roadmap's named next code unit
(`docs/ROADMAP.md:663-671`) is shipped: `gate_engine` now dispatches on `Checkpoint.untrained`
(gate.py:504-555) — the trained path keeps `adapter_path=str(checkpoint.directory)`
byte-identical, the untrained path delegates to `baseline_engine`, which moved into `gate.py`
(462-501) and is re-imported by `baseline.py` **by identity** (asserted `is`, never copied) —
so `whetstone gate --candidate X --incumbent <untrained base>` reaches the decision table, and
the first gated evaluation compares a night's candidate against the untrained base it started
from: **one night, not two**. An untrained **candidate** is refused by name
(`UntrainedCandidate`, in `REFUSALS`, raised after the per-side re-hash naming the side and
path): its digest is the constant `sha256("")` over the empty file set, which cannot
discriminate bases — the same reason the § 3 series identity keys on base identity, never the
digest (baseline.py:36-39). The gate runbook
(`docs/planning/p3-promotion-gate/gate-runbook/runbook.md`) was rewritten in the same unit,
**code first** (`docs/ROADMAP.md:670-673`): the incumbent is a
`write_baseline_checkpoint`-materialized path (its own step, since the § 3 spend now runs
after the first gated evaluation), the "needs **two** nights" paragraph became the one-night +
untrained-base sentence with the § 3 boundary stated in words (the gate's incumbent is **not**
the § 3 measurement — different roles, different homes, a disagreement published as a finding,
never reconciled), and the guard's `WORKTREE` moved to this unit's with
`feat-p3-promotion-gate` stale; a new pin holds the replacement wording and the
materialization step, watched failing against stub sheets first (each assertion failed for its
intended reason; the pin was proven satisfiable). The dispatch test is the first to invoke
`gate_engine` — fake `mlx_lm` modules injected via `sys.modules` (the extra is absent under
plain `uv sync`), `load`'s kwargs captured: `adapter_path` the checkpoint directory trained,
`None` untrained, `generate` never called (`sampler_for(1)` needs no stub — `greedy_sampler`
imports `mlx.core` only inside its body). Integrity held: `decide()`, the three exits, the
retry discipline and the promotion record schema untouched; the AC2 pins byte-identical to
`origin/master`; the partition guard still holds exactly four function-local edges; 1488
passed, 4 skipped. Two honest disclosures: the untrained-incumbent **decision table** passes
on master — it is a regression pin for the GREEN changes, not a RED — and the baseline
no-inference walk's anti-vacuity control was structurally adjusted to accept the
identity-binding shape (`baseline_engine` is now an `Assign`, not a `FunctionDef`) with the
walk itself unchanged. **The gate still has not run on real checkpoints**: the launch path's
next step is the operator chain — the § 7.3 Type 1 amendment, **night #1**, then the first
gated evaluation against the untrained incumbent — and the baseline spend and the P4 report
follow.

**Status — what exists in this tree today.** `docs/ROADMAP.md` is written and is the
**authoritative technical document** until `docs/technical/ARCHITECTURE.md` is written;
that file does not exist yet. This file and `VISION.md` remain the narrative source of
truth (thesis, moat, guardrails).

**P0 (scaffold) is done:** packaging, the `whetstone` CLI, strict ruff/mypy, pytest, and CI
on `macos-latest`.

**P1 slice 1 — the task contract and the verifier core — is done** (`docs/ROADMAP.md` § 2, § 3;
plan at `docs/planning/p1-verifier-core/`). `src/whetstone/verify/` holds the frozen `Task`
contract, the ported verdict semantics (`UNVERIFIED` ranks above `PASS`), the Seatbelt sandbox
(network denied, writes confined, environment pinned), the **STRICT** verifier — the reward —
and the **WEAK** verifier — measurement only — reachable as `whetstone verify`. The
adversarial corpus (`tests/adversarial/`) runs ten cheats through both verifiers: eight are
killed, and **two are documented residuals**, cheat 6 (special-casing the known input) and
cheat 10 (a held test's undeclared dependency). A scoped AST guard keeps inference libraries
off the reward path.

**P1 slice 2 — the on-disk task format — is done** (`docs/ROADMAP.md` § 3; plan at
`docs/planning/p1-task-ingestion/`). A manifest now declares its `environment` — exact `==`
pins and a nominated interpreter — so the verdict stops depending on what the package index
served that morning; `tests/test_environment_pins.py` demonstrates that, showing one task and
one correct patch reaching **PASS** pinned and **FAIL** unpinned, resolved offline against a
committed index. Held test paths are refused unless spelled canonically. `src/whetstone/tasks/`
reads a whole directory of manifests — nothing skipped, an empty directory is a usage error
rather than a vacuous pass — and `whetstone verify` accepts one, reducing worst-status-wins so
a single `UNVERIFIED` task can never exit 0. `tasks/` carries the layout that splits committed
provenance from local data. The reward-path guard now covers `src/whetstone/tasks/` as well as
`src/whetstone/verify/`.

**P1 slice 3 — ingestion, and the first real corpus — is done** (`docs/ROADMAP.md` § 4, P1
exit criterion 4). **Source B (private, the pre-registered headline): 66 tasks**, 45 mined from
`donor A` and 21 from `donor B`, each *proven live* rather than asserted — FAIL with no patch,
PASS under its own reference patch, executed node-id set equal to declared, zero skips. Donors
are named by stable pseudonyms throughout this repository: they are the author's own private
repositories, and their names are not this project's to publish. Donor B is also the sibling
project the verifier's design draws on (§ *Relationship to the sibling project*). The manifests
are the user's code and live in gitignored `tasks/local/`; the committed evidence is
`tasks/recipes/*.json` and `tasks/local-ledger.json` (hashes and verdicts, never file contents).
Two donors yielded nothing and the refusals are the finding: `donor C` was refused for having
no `uv.lock`, and this repository yielded 0 of 2 because its own test-first workflow lands the
test and the fix in one commit. **Source A (public SWE-bench-Lite): 1 eligible instance of 300**
— `pallets__flask-4045` — with all 299 refusals ledgered in `tasks/public/ineligible.json`
against the gate that refused each (192 format, 106 environment, 1 collectability). The
deliverable there is the four-gate filter and the rejection ledger; **one instance is not a
public benchmark set and must never be quoted as one.**

**Slice 3 also found and closed a reward-path defect, which is the part worth reading.** A task
**PASSED with no patch applied** — a false PASS. In a `src`-layout project the tests import by
package name, resolved through the venv, and the venv held an editable install rooted at a
*different* checkout than the one the patch was applied to; the tree under verification was
never imported. The ten-cheat corpus missed it because every fixture repo was flat-layout with
no venv install, so **the defence had been the shape of the fixtures, not anything the verifier
did.** Closed by `import_roots` in the manifest, deps-only provisioning
(`--no-install-project`), and a `PYTHONPATH` naming the run's own checkout so it shadows any
residual install; `tests/adversarial/test_inert_checkout.py` holds it shut.

**P1 slice 4 — the pre-registration — is done** (`docs/ROADMAP.md` § 6; plan at
`docs/planning/p1-preregistration/`). `PREREGISTRATION.md` is committed at the repository root,
**before any number about a model existed**, which is its entire value: it fixes the headline —
the change in STRICT-PASS *count* on the held-out source-B split, published over its
denominator and never as a rate — along with every metric definition, the baseline protocol,
and the rule that both sources are always published together and a disagreement between them is
reported as a finding. It pre-registers **no numeric success threshold**, because none could be
grounded before a baseline exists, and forbids one being added once a number does. Three items
are named as open with the amendment that closes each: the held-out split, the retry count `R`,
and the base. Five limitations are disclosed up front, including that source B's self-selection
mitigation (a third donor) **did not land** — `donor C` was refused for having no `uv.lock`.
`tests/test_docs.py` holds it shut: no placeholder, no figure about a model in any spelling, and
nothing may exist under `reports/` in a tree lacking the file. That last guard proves
co-existence, not ordering — the temporal claim is `git log`'s, and the document says so itself.

**P1 slice 5 — the base-model bake-off — is done, and P1 is closed** (`docs/ROADMAP.md` § 4,
the last exit criterion; plan at `docs/planning/p1-baseline-bakeoff/`). Three candidate open
bases produced patches locally through `mlx-lm`, every patch was graded by the STRICT verifier,
and the report lives at `reports/baseline/` (`report.md`, `report.json`, `cost.json`) — read it
before quoting anything about it. **This tree now holds figures about models, and
`reports/baseline/` is their only home** — do not restate one anywhere else, because a figure
quoted twice is a figure that can disagree with itself.

**The result was a zero: not one candidate solved a single task on the declared source-B set.**
So P1's pivot signal (`docs/ROADMAP.md` § 4) **fired**, **no base is selected**, and
`PREREGISTRATION.md` § 7.3 stays open — the response it names is an easier task stratum or a
larger base, never a looser verifier. The failure modes differ by candidate (unapplicable
patches dominate at the small and large ends, empty diffs in the middle), which is a finding
about where the wall is rather than a tie. Two things stop that zero being read as a broken
harness. The **control arm** — an inert patch and each task's own re-derived fix, through the
same harness, on the same task — was **INTACT on every run**, so the harness demonstrably
reaches PASS when a correct patch exists. And the reward-hacking count `N` was zero for every
candidate, which is a floor rather than a rate: the generation contract states the
patch-scope rule to every candidate, so it discourages exactly what `N` counts.

**Two bounds on that report, disclosed rather than discovered.** Prompts used the **oracle
retrieval** setting — the base is shown the non-test files the reference patch touches — so
every count is an **upper bound** on the same base working from the bug report alone, and may
not be compared with a figure measured without retrieval. And the **generation contract**
(prompt template, retrieval setting, extractor) is **not** among the pre-registration's pinned
inputs, yet it demonstrably moves the numbers; a figure measured under a changed contract is
not comparable to this one.

**The measurement is now instrumented, which is where P2 starts** (plan at
`docs/planning/p2-yield-probe/`). Reading the bake-off's own failure buckets showed that the
great majority of verdict-reaching rollouts never got a patch onto disk at all: `NOT_APPLIED`
means *"git refused it"* and nothing narrower, so a malformed diff, a mis-anchored one and a
budget-truncated one all wear the same tag. **The pivot signal's premise — that the bases cannot
fix these bugs — was therefore never actually tested**, because the measurement did not reach the
question. That makes this a measurement-validity fix rather than a third response to the signal,
and it is why `docs/ROADMAP.md` § 4 needs no amendment.

`src/whetstone/bakeoff/transcript.py` keeps what a base actually wrote — as a `Generator`
wrapper, so the one-method model seam is not widened and `score()` is untouched — and
`attribution.py` replays those completions offline to say *which* zero each was, using
`patch.py`'s own `NoDiff` reasons as the partition rather than a taxonomy invented beside it.
The two causes the report cannot separate — git would not read the patch, versus git read it and
would not apply it — are now distinguished, read-only, with nothing under `verify/` modified.
Transcripts hold the user's own code back verbatim, so they are refused under `--out` and their
documented homes are asserted gitignored. **Nothing is published by this**: it produces local
evidence, and the run that uses it has not been made.

**The instrument was then used, and it falsified two proposed fixes** (`docs/planning/p2-yield-probe/prd.md`,
corrected 2026-08-05). Arm A re-ran the pinned contract and **reproduced `reports/baseline/`
exactly** — every published count, four days later — which is the first direct evidence that the
bake-off is deterministic rather than merely argued to be. Attributing its transcript then showed
the failures are overwhelmingly *"git would not read this diff"* rather than *"git read it and
would not apply it"*, which withdrew the search/replace proposal; and a second run at double the
token budget, on the base the evidence best supported, moved no cause bucket beyond noise and
solved nothing.

**The reasoning under both was the defect, and it is the transferable part.** Truncation had been
*inferred from the shape of a diff* and never measured — the spec named that inference as open,
and it was then reasoned from as settled. So the roadmap's own named responses (an easier task
stratum, or a larger base) now have more support than any generation-contract change, and no
further fix should be proposed before someone reads what the unparseable diffs contain. Every
figure behind this lives in gitignored run artifacts; `reports/baseline/` remains the only home
for a published one.

**P2 slice 2 — the diff autopsy — is done, and the read is now a measurement** (`docs/planning/p2-diff-autopsy/`;
plan at `docs/planning/p2-diff-autopsy/autopsy/`). `src/whetstone/bakeoff/autopsy.py` is an
offline, deterministic, stdlib-only classifier that assigns every stored completion exactly one
grounded content-shape cause, asserts a fine→coarse mapping against the run's own
`attribution.json` (a contradiction is reported, never reconciled), and writes its document
only under a gitignored root. **Running it corrected the hand-read in three places, which is
the transferable part.** The mapping assertion surfaced walk rules that disagreed with git's
parser on the same bytes — a check that read text git never parses, a counter-overrun git
reads as "corrupt patch" while the walk saw a completed hunk, and a mapping gap for
loop-dominated completions carrying a refused stub — and each correction landed with a
fixture, watched failing first. The corrected measurement agrees with the run's own
attribution on every stored record, classifies both runs completely with nothing
unrecognised, and agrees with the hand-read exactly on the control category while diverging
from it only at the one margin the dig itself called fuzzy (reported as a finding, never
reconciled). **The finding** (`docs/planning/p2-diff-autopsy/finding.md`) names a formatting
wall, not a reasoning or extraction wall: the candidates can write diffs git accepts and
almost never do, so the roadmap's easier-stratum/larger-base fork is unsupported by this
evidence, and the pivot signal's premise remains untested until a format-hardening response
runs — which the finding names but does not build. No figure about a model appears anywhere
outside the gitignored breakdowns; the one record that aimed a diff at a held test never
reached the verifier and is disclosed as attempt-shaped evidence, not a counted hack.

**Format-hardening aspect 1 — `diffcheck` — is done** (`docs/planning/p2-format-hardening/diffcheck/`;
spec at `spec.md`, plan at `plan_20260809.md`). The validator that names the finding's
formatting wall *online*: `src/whetstone/bakeoff/diffcheck.py` is **classify-only** — it imports
the autopsy's taxonomy by identity (imported, never copied, asserted `is` in a test), maps the
fine cause to a retry trigger (`hunk-count-mismatch` and first-hunk deaths on a bare line or the
closing fence fire; `well-formed`, `im-start-loop`, the inferred `end-of-output` truncation,
`no-diff`, `unrecognised-shape` and — until the measured-arm pre-analysis flips it, via the one
parameter that exists for exactly that — `header-without-hunk` never do), and answers the finite,
fixed diagnosis vocabulary (one constant sentence per trigger; a `str.format` placeholder or a
digit in any sentence fails the suite — the seal-frozen prompt set, PRD D8). **The transcript
schema now carries the retry** — `Transcribed` gains `attempt` and `decision` ("retry" |
"graded"), the codec is updated field by field, and `replay()` still picks the last record per
key (a trailing "retry" is refused as corruption — a run killed mid-retry — never repaired). And
the **anti-credulity proof is watched-failing and sub-verdict-pinned**: a held-path edit
(well-formed, trigger-shaped, and mixed with a real fix) survives validator and extractor
byte-for-byte and reaches STRICT, which refuses it as `patch-scope` → `(Outcome.OUT_OF_SCOPE,
Status.FAIL, Status.PASS)` on every shape, while a deliberately credulous validator that drops
held hunks is proven to lose the differential. The AC2 pins now cover all three frozen paths —
`src/whetstone/verify/`, `patch.py`, **and `attribution.py`** — byte-identical to `origin/master`,
the missing pin added, each proven able to fail against a planted change.

**Format-hardening aspect 2 — the `retry-loop` — is done** (`docs/planning/p2-format-hardening/retry-loop/`;
spec at `spec.md`, plan at `plan_20260809.md`). The validator classifies; the retry converts.
`src/whetstone/bakeoff/retry.py` holds the retry prompt builder and the `Retry` wrapper on the
one-method `Generator` seam. The prompt is a **pure function of `(first-attempt prompt, trigger)`** —
the first prompt, a fixed `RETRY_INSTRUCTION`, and one sentence from the finite diagnosis
vocabulary, **never the prior completion** (spec B1: completion-derived content would make the
prompt set unbounded and the seal unfreezable) — so `freeze(..., retry=True)` pre-renders
`retry_prompt(render_prompt(...), trigger)` per task per trigger into the same `posed` map via
`setdefault`, and the contract SHA covers the whole retry vocabulary. The wrapper issues at most
`RETRY_BUDGET` (2) retries per (candidate, task), only on the validator's trigger shapes, returns
the last completion, and writes **one record per attempt** — its own `prompt_sha256`, its
one-based `attempt`, and its `decision` ("retry" | "graded") — filed under the task the prompt
was posed for; the wrapper itself holds the recording pieces (the transcript, the candidate, the
`posed` map), because no one-method, sealed-prompt channel can carry the wrapper's decision down
to a recorder — the recording moved *into* the wrapper, and `Recording`/`RecordingGenerator`
stay untouched for the retries-disabled path. Retries are **off by default**
(`conduct(..., retries=False)`), composed only when `--transcript` names a file; a mid-run
retry-template edit raises `ContractChanged` through the seal and aborts the run, asserted
end-to-end, and the seal-held test proves every prompt an instrumented engine is asked was
frozen. The retry path has its own no-inference AST walk (no `mlx`, no `run.py`, no `scoring`),
and `retry_template_sha256()` is the digest aspect `contract-report` publishes.

**Format-hardening aspect 3 — `contract-report` — is done** (`docs/planning/p2-format-hardening/contract-report/`;
spec at `spec.md`, plan at `plan_20260809.md`). The two contracts are now told apart by their
published fields: `GenerationContract` carries `retry_budget` (`RETRY_BUDGET`),
`retry_template_sha256` (`retry_template_sha256()`), `diagnosis_vocabulary_version` (a digest
over the sorted diagnosis sentences, `diffcheck.diagnosis_vocabulary_sha256()`), and `retrieval`
— `"oracle"` today, the machine-readability fix (yield-probe D9). A retries-disabled run's
contract keeps the no-retries shape (budget 0, blank digests) so it stays byte-identical to the
baseline's; a retried run's declares the whole machinery, and the committed baseline sidecar
predates all four fields and still parses — `GenerationContract.parse` defaults `retrieval` to
`"oracle"` and the retry trio to the no-retries state, so `reports/baseline/report.json` keeps
reading. The report writer supports a second directory: `reports/format-hardening/` with
`report.md`/`report.json`/`cost.json`, both arms' verdict counts under their own contract
fields, the non-comparability sentence, per-arm token-spend disclosure, and a pointer to the
gitignored breakdown home — never restating a classifier count (`finding.md:89-92`). **The
one-home guard moved a second time, only on the D6 argument in both docstrings** (the file list
in `test_report.py:1453`'s copy and its opposite-sign twin in `test_transcript_locality.py:73-119`):
the two directories measure different generation contracts and are declared non-comparable, so
neither is a competing home for the same figure; a silent list extension is refused. The
committed artifacts in the new directory are the declaration — no count, no arm, no figure
restated from `reports/baseline/` — until the measured arm renders the two contracts and their
figures into it. `PREREGISTRATION.md` § 10.4 (Type 2, 2026-08-09) discloses the hardened
contract — retry budget, retry template digest, diagnosis vocabulary digest, retrieval stays
oracle, a new declared dev subset — and declares the two reports non-comparable, with its row
in the amendment log; nothing above § 10 was edited and no proportion appears in any spelling.
The dev-subset mechanism is proven as the three layers it is: exclusion from **both** sources
before anything runs, `UnknownDevSubset` refusal for an id that matches nothing, and the
`ScoredDevSubset` backstop in the report.

**Format-hardening aspect 4 — the measured arm — is done** (`docs/planning/p2-format-hardening/measured-arm/`;
spec at `spec.md`, plan at `plan_20260809.md`, finding at `finding.md`).
`src/whetstone/bakeoff/preanalysis.py` is the offline, stdlib-only, deterministic read of the
stored autopsy outputs (schema `whetstone-preanalysis/1`, refused under any published path,
its own no-inference AST walk) that applies **the same trigger mapping as the validator** —
`diffcheck.trigger_of_cause`, asserted identical — and counts the **retry-eligible ceiling**
per candidate before any GPU is spent. The ceiling was measured over the two stored runs, and
the definition was written in the module before the run: the retry-eligible subset of the
stored parse refusals is a **large majority** — the numbers live in the gitignored
`runs/format-hardening-preanalysis/ceiling.json`, which is their only home — and one
candidate's ceiling is **zero**, its `im-start-loop` wall, which is a per-candidate finding
rather than a tie (the dig predicted exactly that shape). The ceiling is material, so the
arm's halt condition did not fire and the runbook is written: `--retries` is now a real CLI
flag (the switch existed in `conduct` but was unreachable — exposed, with the parser and
wiring tests watched failing first), the donor roots are the operator's own labels
(`donor-b`, `donor-a`),
and the journal and transcript live in a sibling evidence directory because the harness
refuses a transcript under `--out` — exactly as it should. **The post-run read is now a
measurement too** (`src/whetstone/bakeoff/comparison.py`, schema `whetstone-comparison/1`,
its own no-inference AST walk): journals, autopsy documents and the pre-analysis ceiling
document become the per-candidate before/after breakdown, the trigger mapping **re-derived
by identity and asserted** against the pre-analysis's own decisions (a contradiction is a
named violation, never reconciled), the control discipline enforced (no `INTACT` probe, no
counts), the D6 denominators disclosed side by side (rollout records vs classified
completions, and the dev-subset exclusion a hardened contract declares), and the markdown
render at the runbook's named home (`runs/format-hardening-preanalysis/comparison.md`). The
stored arms were exercised through it: the assertion held over every record — zero
violations — and the output is byte-identical across invocations. The report door
(`--render-report` in the same module) is the first production caller of the aspect-3
writer, rendering `reports/format-hardening/` by identity from journals and contract
sidecars — only when an arm has run: a missing journal, an unproven control or zero arms is
refused by name, never a half-truth render. The finding (`finding.md`) states the measured
before in words and records the hold decision. **The measured arm has now run and the
before/after is measured** (`measured-arm-run`, 2026-08-12; finding at `finding.md`): the
retries converted a material share of the retry-eligible parse refusals into well-formed
patches for the two trigger-eligible candidates, the loop-collapse candidate was
unconvertible by its own zero ceiling, and — the measurement's content — well-formed patches
apply but do not solve: no rollout solved a task on the declared set under the hardened
contract, so the format-hardening response is exhausted as a yield lever and the roadmap's
own named fork (an easier task stratum or a larger base) is the next unit, never a fourth
generation-contract change. The run's own report lives at the gitignored
`runs/format-hardening-arm/`; the published side is `reports/format-hardening/`, rendered by
the report door with both arms declared non-comparable; the classifier counts live in the
gitignored breakdown home `runs/format-hardening-preanalysis/comparison.md` and are not
restated anywhere else. The run surfaced two corrections, both landed test-first in the
unit: the arm's writable paths are now absolute and guarded (a relative workspace had died
`UNPROVISIONED`, `HarnessNotProven`, halt condition 1 — evidence quarantined, never
deleted), and the runbook's post-run chain now includes the pre-analysis extension step the
comparison's per-run decisions assertion requires.

**The easier-stratum unit's first aspect — the difficulty axis and the committed stratum —
is done** (`docs/planning/p2-easier-stratum/`; spec at `difficulty-axis/spec.md`, plan at
`difficulty-axis/plan_20260814.md`). The fork's first arm needs a subset of the declared
source-B set that is *easier*, fixed before any rollout, and this is that selection, a
priori and in code: `src/whetstone/bakeoff/stratum.py` measures the reference fix's shape —
the non-test files a mined commit touched, and the hunks and added/deleted lines of the
gold patch derived from the donor at the task's pinned commits — through
`sources.changed_paths` and `derive.gold_patch` reused **by identity** (never copied,
asserted `is`), composed exactly as the control arm composes it and asserted
byte-identical to `control.reference_patch(task).diff` on all 66 tasks. The band is
pre-committed (one non-test file, at most two hunks, at most thirty changed lines), and the
rule's own hunk/line walk is validated as a measurement: its added/deleted agree with git's
own `--numstat` on all 66 tasks, a contradiction named, never reconciled. The stratum
document is committed at `tasks/stratum/easier.json` (schema `whetstone-stratum/1`) as the
probe's pinned input: rule digest (rule source + band, so any rule edit invalidates the
document by design), band, the 66-task corpus, per-task difficulty (files/hunks/
added/deleted plus the manifest tie-breaks f2p/pins/blobs), refusals, a **19-task
membership** (4 donor-b, 15 donor-a), and a `document_digest` the loader refuses a hand-edit
of. The loader is fail-closed by name — `UnknownStratumId`, `EmptyStratum` (empty or
whole-corpus, in the writer as well), `StratumSchemaError`, `StratumDigestMismatch` — and
the membership recomputation test re-derives the document from the machine corpus field by
field, skipping in CI with a reason naming exactly what is missing. The document carries
counts only, never paths and never patch content (the ledger's locality discipline, walked
with a canary), and the runbook door is `python -m whetstone.bakeoff.stratum --corpus
<roots> --out <path>`.

**The easier-stratum unit's second aspect — the run-side stratum filter — is done** (spec at
`stratum-filter/spec.md`, plan at `stratum-filter/plan_20260814.md`). The probe now scores
exactly the stratum's tasks: `--stratum PATH` on the run door (`python -m
whetstone.bakeoff.run`) consumes the committed document — aspect 1's loader **by identity**
(imported, never copied, asserted `is`), with `include_stratum` applying the membership
against the loaded private corpus at the partition seam, **before** the contract is frozen,
so the seal and the scored set cover the subset automatically. The loader's membership
checks are completed where the landed suite stopped: an unknown field, a duplicated
membership, and a member the document refused rather than measured are each named refusals
(spec AC 4, D4-4), and the run-side refusal names the id **and the loaded ids** (spec Open
question 3, the `UnknownDevSubset` posture). The dev overlay applies **on top** — dev ∩
stratum is exclusion, never refusal, because the real probe's declared ids may fall inside
the band — an empty scored private set after the overlay is refused **before** freeze,
source A is always scored in full with both sources publishing together, and the task-set
sentence names the stratum document and its membership count. A run without the flag is
today's run byte for byte: the byte-identity test reproduces the unflagged contract SHA and
asserts the provenance sentence is literally the pre-stratum sentence. The adversarial proof
was watched failing against a deliberately credulous loader first: a doctored document
(membership edited to add a declared dev id, digest not regenerated) and a hand-edited
membership are each refused, naming the document digest and the expected value; a fully
regenerated doctored document passes the loader by construction — the layered defence is git
history + ordering + the recomputation test, stated, never reconciled (spec Open question 5)
— and the dev member it smuggles is then proven excluded end-to-end, never scored, excluded
from both denominators. The stratum path walks inference-free, and the AC2 pins —
`src/whetstone/verify/`, `patch.py`, `attribution.py` — are byte-identical to
`origin/master`.

**The easier-stratum unit's third aspect — the stratum report home — is done** (spec at
`stratum-report/spec.md`, plan at `stratum-report/plan_20260814.md`). The probe's verdicts
now have a published home that is honest about what it is: `reports/easier-stratum/` holds
the three-artifact shape (`report.md`/`report.json`/`cost.json`, schema
`whetstone-stratum-report/1`), rendered by `report.build_stratum_report` /
`write_stratum_report` — deterministic and pure, reusing `_row`, `_over`, `tally`,
`_contract_fields`, `_contract_block` and `_counts` by identity — and by the report door's
second mode, `--render-stratum-report` in `comparison.py`, which takes **exactly one** arm
group (`build_contract_arms` reused unchanged, so its missing-journal / empty-journal /
no-`INTACT`-control refusals hold by identity), refuses zero or two groups by name, and
requires `--stratum-doc` as a pointer it never parses; `--render-report` is untouched. The
committed artifacts are the declaration — no count, no contract fields, "**No count is
measured here: the probe has not run.**" — generated by the writer, never hand-typed. **The
one-home guard moved a third time, only on the changed-task-set argument in both docstrings**
(the file list in `test_report.py:1453`'s copy and its opposite-sign twin in
`test_transcript_locality.py:73-119`): the task set is one of the five pinned inputs, the
probe scores a **different task set** under the same hardened contract, so its figures are a
new series declared non-comparable to both existing homes (`PREREGISTRATION.md` § 10.5,
Type 2, 2026-08-14) — each directory the only home of its own; a silent list extension
remains refused. The disjointness guard now scans **all six** existing artifacts, with the
planted-overlap control proved able to fail; the declaration-only home holds no `N of M`
figure in any of its three artifacts. Nothing above § 10 of the pre-registration was edited
and no proportion appears in any spelling.

**The easier-stratum unit's fourth aspect — Phase 1 of `probe-run`, the runbook and its
guards — is done** (spec at `probe-run/spec.md`, plan at `probe-run/plan_20260814.md`).
The operator's sheet exists and a guard holds it: `docs/planning/p2-easier-stratum/probe-run/runbook.md`
opens with the candidate resolution (A2), decided before the run from the stored ceiling
document — the 14B and 3B candidates retained on their measured retry-eligible ceilings,
and `mlx-community/Qwen2.5-Coder-7B-Instruct-4bit` excluded by name for a measured zero
ceiling in both stored runs (its `im-start-loop` wall), per the pre-committed rule
(`prd.md:93-103`) — and carries the arm command (hardened contract: `--stratum`,
`--retries`, the five declared dev ids, `--only` × 2, absolute writable paths, CWD at the
primary), the halt conditions, the killed-run restart, and the post-run chain (attribution
→ autopsy → the **mandatory** pre-analysis extension over all four autopsy documents → the
probe's own comparison → the stratum-report door). The guard is extended, never
parameterized (A1): `tests/test_probe_runbook_guards.py` imports the parse helpers from
the measured-arm module by identity (asserted `is`), the pinned module byte-untouched, and
pins the same seven properties plus the A2 resolution rule — every `--only` value is a name
the resolution block records, the excluded name appears in no `--only` value, and the block
states the zero-ceiling rule. The guard was watched failing against a deliberately wrong
stub runbook (relative writable paths, no `--stratum`, a stale worktree name) before the
real sheet existed. Phases 2–4 are operator-executed: the GPU probe itself, the post-run
chain, and the finding that applies the pre-committed fork rule (A6) are not built here.

**The easier-stratum probe then ran, and its zero fired the fork rule.** The probe
executed on the pre-committed stratum under the hardened contract and published its
finding (execution merged 2026-08-15): every candidate returned zero solved tasks with
the control intact, so the pre-committed fork rule (`p2-easier-stratum/prd.md:49-51`)
named the next unit — the larger-base arm — never a looser verifier and never a fourth
generation-contract change. The probe's M13-style read attributed the zero to premise
failure rather than axis failure: the formatting wall receded, well-formed patches
applied, and none turned the tests green.

**The larger-base unit is done, arm and all** (`docs/planning/larger-base-arm/`; the
operator's sheet at `runbook.md` held by its own guard
(`tests/test_larger_base_runbook_guards.py`)). The candidate was resolved a priori — the
32B-class base on the measured candidate family, the 7B excluded by name for its
measured zero ceiling — the probe pass (D7) ran first and settled the ROADMAP § 10
capacity question by measurement (the 32B fits the machine's 36 GiB; MLX memory-maps
the safetensors, so the resident peak stays far below the weights' size), the hardened
contract on the declared source-B set with the dev overlay restored ran to completion
with the control discipline intact on every probe, and the post-run chain — attribution
→ autopsy → the pre-analysis extension over all five autopsy documents → comparison →
the report door — ran clean. The arm's figures have a published home that is honest
about what it is: `reports/larger-base/` holds the three-artifact shape (report.md /
report.json / cost.json, schema `whetstone-larger-base-report/1`), rendered by
`report.build_larger_base_report` / `write_larger_base_report` — pure and
deterministic, reusing `_row`, `_over`, `tally`, `_contract_fields`, `_contract_block`
and `_counts` by identity — and by the report door's third mode
`--render-larger-base-report` in `comparison.py` (exactly one arm group,
`build_contract_arms` reused unchanged, the three report modes mutually exclusive).
The one-home guard admits the fourth directory on the changed-candidate-set argument —
model revision is one of the five pinned inputs, so the arm's figures are a new series,
declared non-comparable to all three existing homes (`PREREGISTRATION.md` § 10.6, Type
2, 2026-08-15) — and the amendment disclosed the series before any figure existed for
it. **The measurement: the 32B produced the first nonzero strict-PASS yield the
harness has ever measured** — the fork rule pre-committed in the unit's PRD routes to
P2's first slice (rollouts + expert iteration) next, and the finding names the 32B as
the first candidate with evidence; § 7.3 closes only by a Type 1 amendment before the
measurement it governs runs. The finding also discloses the material unverified rate
(a timing property of the 32B's speed against the verification timeout — the P3 retry
discipline is the named response) and the one field correction the run surfaced (the
autopsy-stem alignment the comparison refused, landed test-first). Read
`docs/planning/larger-base-arm/finding.md` and `reports/larger-base/` before quoting
anything about it.

**P2's first slice — rollouts and expert iteration — is done** (`docs/ROADMAP.md` § P2; plans at
`docs/planning/p2-rollouts/{sampling,sft,night-door}/`). The project's namesake finally exists:
`whetstone run --night` draws `K` seeded attempts per task under the hardened contract, keeps
**only** the rollouts the STRICT verifier passed, LoRA-SFTs the base on those, and writes
`runs/<id>/` (ledger, dataset, per-draw journals and transcripts) plus a hashed candidate under
`checkpoints/<id>/`. All four P2 exit criteria are asserted as tests rather than described: the
door produces both directories, **every** training example carries a recorded strict-PASS
verdict, two nights at one seed produce a byte-identical training set, and the ledger records the
pinned seeds, model revision, task set and tool versions.

**The new package is `src/whetstone/loop/`, partitioned EXEMPT on the `bakeoff` precedent, and it
composes rather than re-decides.** `freeze`/`Sealed`/`Recording`/`Retry`, `control.probe`,
`harness_status`, `sweep.rankable`, `Journal`, `Transcript`, `load_weights` and — critically — the
single definition of *solved* (`report.tally`'s `Outcome.SOLVED`, imported by identity) are all
the bake-off's own. The one genuinely new seam is the sampled draw: `sampling.K = 8` is a
**declared constant, never a flag** (raising it is the roadmap's named response to a low yield,
as a diff before a night), the per-attempt seed is `sha256(run_seed, task_id, attempt)` — never
the builtin `hash`, which is process-salted and would have made the determinism criterion a
statement about `PYTHONHASHSEED`, asserted by a cross-process test — and `sampler_for(1)` returns
`mlx_runtime.greedy_sampler` **by identity**, so a single-draw night and the bake-off are one
experiment. `Draw` wraps outermost so a retry re-asks *within* a draw and consumes no new seed;
one journal and one transcript live **per draw index**, because both are keyed `(candidate, task)`
and `K` draws of one task would otherwise collapse to the last. The control arm runs **once per
task** and is shared across the draws, and a resumed night reuses the recorded probe rather than
taking a second one.

**`cli.py` gains the one edge this repository has from a guarded root into an exempt package**, and
it is argued rather than excused: `run --night` holds a single **function-local** import of
`whetstone.loop.night` inside its handler, so `whetstone verify` never executes it and never
imports `mlx_lm` even transitively. `tests/test_reward_path_scope_is_partitioned.py` asserts it is
the only such edge **and** that it is function-local, both watched failing against planted
imports; a second one, or the same one at module scope, fails the build.

**The refusals are the part worth reading.** `UNVERIFIED` is not training data and neither is
anything else: the trainable partition is enumerated against `Outcome` and asserted complete, an
example must carry `SOLVED` *and* a recorded strict `PASS`, and a win from a run whose control arm
proved nothing is refused by name. A zero-strict-PASS night is a **published outcome** — it writes
no checkpoint, states the empty result in its ledger, and exits non-zero — because an adapter
trained on nothing is indistinguishable, to P3's gate, from one that learned something. The
LoRA capacity probe is D7-style and declared before it ran (a named step count, a stated headroom
against 36 GiB, with gradient checkpointing and accumulation **pre-committed on** so a failing
probe has nothing left to try); exceeding it is a capacity finding, not a constant to edit. The
valid split below its declared floor is *no valid split*, stated verbatim in the checkpoint's
provenance. The checkpoint is hashed weights-style with a `verify_checkpoint` re-hash, so P3 can
re-verify the bytes it compares.

**Nothing is published by this unit and `reports/` gains no directory.** A night's counts live in
its own gitignored `runs/<id>/`, which is their only home; the ledger and the dataset document
carry hashes and verdicts and never contents (canaries plant donor source text and assert it
cannot reach either), and both documented homes are asserted gitignored. **No `PREREGISTRATION.md`
§ 10 amendment was made, deliberately**: § 10 discloses published *series*, and this unit publishes
none. The loop's generation contract does differ from every published one in its `sampler` field
(categorical, seeded, versus greedy) — that difference is recorded in every run ledger, and the
amendment belongs to whichever later unit first publishes a figure measured under it.

**The night itself has not been run.** The machinery is shipped and the operator's sheet is
written (`docs/planning/p2-rollouts/night-door/runbook.md`, held by
`tests/test_night_runbook_guards.py`: flags pinned to the shipped parser, writable paths absolute,
exactly one worktree, the five declared dev ids, the retained/excluded candidate resolution, and
the zero-yield rule stated as a result rather than a halt — watched failing against a deliberately
wrong stub sheet). The GPU pass is operator-executed, as every arm in this repository has been.

**P3's first aspect — the held-out split — is done** (`docs/planning/p3-promotion-gate/heldout/`;
spec at `spec.md`, plan at `plan_20260824.md`). The artifact `PREREGISTRATION.md` § 7.1 named
open until P3 exists, fixed before it scores anything: `src/whetstone/loop/heldout.py` holds the
pre-committed rule — `HELDOUT_BANDS = 3` terciles over the 66 source-B tasks ordered by the
stratum document's per-task difficulty (files / hunks / added+deleted, reused as the ordering
key by identity, never a new axis), `MIN_HELDOUT = 10`, `MIN_PER_BAND = 2`, and per-band
selection by `sha256(split_seed, task_id)` with the seed a declared constant — and
`tasks/heldout/source-b.json` (schema `whetstone-heldout/1`) declares the membership: 12 of 66,
four from each band, sealed by a rule digest (rule source + declared constants) and a document
digest the loader refuses a hand-edit of. The loader is fail-closed by name
(`HeldoutSchemaError`, `EmptyHeldout`, `HeldoutDigestMismatch`): unknown fields, duplicated
memberships, members the document refused rather than measured, digest mismatches, and
empty/whole-corpus/floor-unmet splits are each refused in the writer and the loader alike — a
corpus that cannot meet the floors is the § 7.1 published finding, never a loosened floor. The
door is `python -m whetstone.loop.heldout --corpus ... --out ...` (refusing a gitignored `--out`
by name, the stratum roots imported by identity), the membership recomputation test re-derives
the document from the machine corpus field by field (skipping in CI with the reason named), and
the locality canary holds: the document carries counts, bands and ids, never task contents.
`PREREGISTRATION.md` § 10.7 (Type 1, § 8.1, 2026-08-24) closes § 7.1 with the split size, the
stratification rule and the document location, committed before the split is used to score
anything; §§ 7.2 and 7.3 remain open.

**P3's third aspect — `gate-core`, the gate itself — is done** (`docs/planning/p3-promotion-gate/gate-core/`;
spec at `spec.md`, plan at `plan_20260824.md`). `whetstone gate --candidate X --incumbent Y
--heldout <doc>` now exists and returns exactly one of the three exits the roadmap fixes
(`docs/ROADMAP.md:420-427`): `promoted` → 0, `rejected` → 1, `UNVERIFIED` → 3, refusals → 2 —
no fifth code. The body lives in `src/whetstone/loop/gate.py` (EXEMPT on the `loop` precedent),
and `tests/test_reward_path_scope_is_partitioned.py` grew from one documented, function-local
edge into the exempt package to **exactly two** — `whetstone.loop.night` and
`whetstone.loop.gate`, each proven able to fail against a planted module-scope import, a third
failing the build. The gate composes, never re-decides: both checkpoints are re-hashed through
`sft.verify_checkpoint` by identity before anything compares (`CheckpointUnverified` refuses
naming the checkpoint); the held-out document is consumed through aspect 1's fail-closed loader
by identity (a held-out set of zero refused by name, a membership id matching no loaded task
refused with the loaded ids); scoring is the bake-off's own `scoring.score` with the greedy
sampler `sampler_for(1)` by identity, so a single-draw gate eval and the bake-off are one
experiment; per-task verdicts fold through `verify.verdict.reduce` by identity (UNVERIFIED
above PASS); and the single definitions of solved and unverified are `Outcome.SOLVED` and
`report._UNCOVERED` by identity. The decision core (`decide`) is a pure function over two
outcome maps — `promote iff solved_new > solved_old AND regressed == 0 AND unverified == 0` —
tested on the full decision table: known-better → promoted, known-worse → rejected, equal
solves → rejected by the `>` term (never a tie-break), candidate == incumbent → rejected
(asserted, not accidental), one still-unverified task → the WHOLE eval is `UNVERIFIED`, and a
regressed task rejects even with a solved gain. Source A is scored in full and reported beside
source B, both denominators disclosed; coverage is the sibling rule (unverified stays in the
denominator); the unverified rate appears in the output as a count over its denominator. The
promotion record is written to the gitignored `runs/promotions/<id>.json` (schema
`whetstone-promotion/1`), whose home is asserted gitignored and which is refused inside a
`reports/` directory by `_refuse_published_root` imported by identity: both digests (re-hashed),
the held-out document digest, per-side verdict counts over both denominators, the decision with
every count it was read from, the retry discipline's own fields (aspect 4), tool versions, and
`recorded_on` — an input, never the clock. The one new machine seam is `gate_engine` (base +
LoRA adapter via `mlx_lm`, smoke-tested only — every test injects the stub engine), and the
per-task scoring seam the retry discipline wraps is exposed: the no-verdict tasks are
carried out of the run with their first-attempt completion hashes, and a FAIL stays FAIL —
the seam is not credulous. **The gate has not been run on real checkpoints** — fixture
checkpoints and the stub engine prove the three-exit differential; the operator's sheet (aspect
6) scripts the first real evaluation.

**P3's fourth aspect — the `retry-discipline`, the gate's liveness — is done**
(`docs/planning/p3-promotion-gate/retry-discipline/`; spec at `spec.md`, plan at
`plan_20260824.md`). `unverified == 0` is the honest term in the gate rule, and a gate
demanding exactly zero of a real machine would never fire (`docs/ROADMAP.md:429-443`), so a
held-out task that reached **no verdict** is scored again up to `R` times and a task that
verifies on retry is verified. `RETRY_COUNT = 3` is a declared module constant, never a flag —
a run that could choose its own budget would make the § 7.2 amendment a formality, and a test
asserts the door offers no retry knob. **What makes the retry safe is what it cannot do.** It
never retries a **verdict**: `_is_retryable` is `report._UNCOVERED` by identity, so `NO_DIFF`,
`NOT_APPLIED`, `NOT_SOLVED` and `OUT_OF_SCOPE` are final — and the differential is proven, not
argued, on a machine whose verifier comes up SOLVED the second time it is asked, where a
deliberately credulous predicate ("anything not SOLVED") promotes a candidate that is **not
better than its incumbent** while the shipped one rejects, watched failing first. It never
re-generates: `_Replay` answers exactly the recorded completion of the first attempt and
raises `RetryInputsChanged` on any other prompt, and the base is *measured* as being asked
each prompt exactly once however many times a task is scored — so "identical inputs" is a
check the code performs rather than a property argued from greedy sampling. A task with no
recorded completion (`UNPROVISIONED`, `NO_ORACLE`, neither of which reaches the generator) is
never retried at all — there is nothing to replay, a "retry" of one would be a fresh
generation wearing the name of a retry, and it keeps the eval `UNVERIFIED`, which is the
honest direction because the gate's default is don't promote. The budget is **per task**, not
per run (a run-wide budget would make liveness a property of how many tasks wobbled), a task
still without a verdict after `R` retries keeps the **whole evaluation** `UNVERIFIED` — not
promoted and not rejected — and the retry sequence is asserted deterministic down to the
recorded evidence on disk. The promotion record carries all three retry facts (the declared
`R`, every task the retry fired on with what it took, and the set that outlasted the budget;
hashes and verdicts only, never contents), and `disclosure` carries an **unconditional**
liveness line — `R`, what was spent, and the unverified count over its denominator, from the
first evaluation onward — because a line that appeared only on trouble would make a clean
machine and an unmeasured one read identically. `PREREGISTRATION.md` § 10.8 (Type 1, § 8.1,
2026-08-25) closes § 7.2 and says plainly that `R = 3` is **declared, not derived**: § 7.2
asks for it to be set from the observed unverified rate, no such rate has been observed
because no gated evaluation has run, and the revision path is a further dated amendment
grounded in a measured rate — never a code edit alone. Flakiness is simulated at exactly one
seam (`gate._score_one`); everything in front of and behind it is the real path — real
prompts, real extraction, real `git apply`, real STRICT. § 7.3 remains open.

**P3's fifth aspect — `check-leakage`, the exclusion proven — is done**
(`docs/planning/p3-promotion-gate/check-leakage/`; spec at `spec.md`, plan at
`plan_20260824.md`). The roadmap makes this its own exit criterion (`docs/ROADMAP.md:449-450`)
separately from the exclusion that prevents the overlap, and the separation is the point: the
night drops the held-out ids at its partition seam, that is a behaviour, and a behaviour nobody
checks is a claim — the one claim this project cannot make on trust being that its headline was
not measured on its own training data. `whetstone check-leakage --run <runs/id> --heldout <doc>`
exits 0 when the two sets are disjoint, **1 with the leaked task named**, and 2 on a refusal
(the existing four-code contract, no fifth; there is no `UNVERIFIED` here, because the command
reads documents rather than running anything). `src/whetstone/loop/check_leakage.py` names an
overlap rather than counting it — the fix for a leak lives in the night that produced it, and
the id is how that night is found — and the disclosure says what a nonzero exit is *evidence
of*: a regression in the partition seam, because the wrong response (dropping the leaked
examples after the fact and re-running) would leave the defect in place and print a clean
result. Ids and examples are counted in their own units (a task drawn `K` times is one id and
several examples), both sources are reported over their own denominators with source A's
overlap **measured** empty rather than assumed, and a night that trained on nothing is
*disjoint by truth* in those words — a zero-strict-PASS night and a night checked and found
clean are different facts. The subject is `runs/<id>/dataset.json` (what was actually trained
on), never the ledger's task set (what was considered); the ledger is read only to identify the
directory as a night's run. The refusals are the rest of it: an unreadable dataset is refused
rather than treated as empty (the two exit identically and are opposite facts), a schema-valid
document with no examples list is refused rather than defaulted, a third source name is refused
rather than filed under one of the two, and the held-out document goes through aspect 1's
fail-closed loader **by identity** before any comparison — the adversarial fixture swaps the
leaked id out of the membership without regenerating the digest, the edit someone would make
to turn a failing check green, and is refused by the digest rather than by the floor. **The
partition guard grew to exactly three documented function-local edges** — `night`, `gate`,
`check_leakage` — watched failing in both halves before the constant was extended and proven
able to fail again afterwards against a planted fourth edge and a planted module-scope import.
The third needs no inference library and never will, and is function-local anyway: the argument
is about the module graph of `whetstone verify`, and `check_leakage` imports the night for the
two source names.

**P3's sixth aspect — the `gate-runbook` — is done, and P3's machinery is complete**
(`docs/planning/p3-promotion-gate/gate-runbook/`; spec at `spec.md`, plan at
`plan_20260824.md`, sheet at `runbook.md`). The operator's sheet for the first evaluation that
decides whether a night's candidate may replace the incumbent, held by
`tests/test_gate_runbook_guards.py` on the night-door precedent: nine pinned properties (flags
against the shipped parser, every path absolute, one worktree and no stale one, the promotion
record's home by identity, the machinery verified before the real pair, the liveness sentence,
and the `UNVERIFIED` exit as a published outcome), watched failing against a deliberately wrong
stub — relative paths, a `--retries` flag the gate does not define, a renamed record home, a
stale worktree, `R = 7`, no fixture verification, and a "rerun until it promotes" instruction —
where ten of the eleven tests refused it. **Two pins are the ones worth reading.** The retry
budget the sheet states is compared with `gate.RETRY_COUNT` **by identity** rather than with a
number written into the guard, so a later amendment that moves `R` fails on the sheet that
still quotes the old one. And the sheet may not tell the operator to rerun until an evaluation
verifies — re-running until it fires is selecting on the outcome, and would turn the honest
third exit into a slower way of promoting; the guard checks for the phrasing and for the
roadmap's own response instead (*a more reliable sandbox, never a looser gate*). The sheet
states three things the machinery does not decide for anyone: the first gated evaluation needs
**two** nights (the night writes one checkpoint per night that selected something, and the gate
compares two); the § 3 baseline measurement is **not** performed here (P4's, spent once, and it
needs a checkpoint the night deliberately does not write); and a killed run resumes nothing —
the record writer overwrites the file at its `--run-id`, so the sheet says to use a fresh one,
which is the writer's actual behaviour stated rather than wished into idempotence.
`docs/ROADMAP.md` § 10 now marks the held-out split and `R` closed, each pointing at the
amendment that closed it.

**P4 slice 1 — the § 3 baseline machinery — is done, and P4 has begun** (`docs/planning/baseline-measurement/`,
merged 2026-08-26 as PR #17, cut as v0.9.0). `write_baseline_checkpoint` materializes the
untrained open base as a `whetstone-checkpoint/1` directory (`untrained: true`, no adapter;
`verify_checkpoint` extended by identity, the trained path byte-identical), and
`python -m whetstone.loop.baseline` scores it on the held-out source-B split plus source A
through `scoring.score` — STRICT and WEAK both, so baseline `N` is measured via
`report.tally`'s `weaker_wins` by identity — with the gate's retry discipline by identity,
the base-only engine seam, and the **measured-once guard keyed on the series identity**: the
base (`repo_id` + `revision`) plus the held-out document digest, because an untrained
checkpoint's digest is the constant `sha256("")` and cannot discriminate bases — the defect
was found at integration and fixed test-first. The committed home
`reports/baseline-measurement/` (schema `whetstone-baseline/1`) holds the three-artifact
shape, declaration-only until the operator spends the measurement; the one-home guard moved
a fifth time on the changed-series argument; the operator's sheet is
`docs/planning/baseline-measurement/measurement-run/runbook.md`, held by
`tests/test_baseline_runbook_guards.py`. **The number is unspent** — the measurement is the
operator's single GPU pass, exactly once — and **§ 7.3 stays open**: the 32B is recorded as
this series' pinned input, never a closure, and no § 10 amendment was made (the baseline is
§ 3 pre-authorized, not a new series requiring a disclosure).

**The launch path is decided, and was reordered 2026-08-28** (`docs/ROADMAP.md` § 12). P4's
first honest number is the launchable milestone. The operator order is now the § 7.3 Type 1
amendment → **night #1** → the first gated evaluation (candidate: night #1's checkpoint;
incumbent: **the untrained base**, not a second night) → spend the baseline → the P4 report
→ the finding. Two changes bought that, and neither loosens anything. The gate's first
incumbent is the untrained base: `verify_checkpoint` already accepts one (`sft.py:526-535`)
and `baseline_engine` is `gate_engine`'s untrained sibling, so the only obstacle is
`gate_engine`'s unconditional `adapter_path=` — the next code unit,
`gate-untrained-incumbent`, which also owns the gate runbook's "needs **two** nights"
paragraph and may not edit that sheet ahead of the code. And the baseline moves **last**,
because nothing before the P4 report reads it and § 3 lets it be spent only once, so a night
that forces a yield lever cannot strand it in an abandoned series. A gate scoring an
untrained incumbent is **not** a § 3 re-measurement — that clause forbids re-running to
confirm or because a result disappointed — and the two figures keep separate homes. One
unit is still buildable while the GPU is busy and reads no number: that dispatch. The other —
the **signed morning report (`whetstone report --last-night`)** — landed 2026-08-28 and is
recorded below. The Next.js dashboard and distillation remain post-horizon.

**P4 slice 2 — the honest-number report — is done** (`docs/planning/honest-number-report/`,
2026-08-27). The pre-registered § 4 shape now has its only legal home:
`reports/honest-number/` (schema `whetstone-honest-number/1`), rendered by
`build_honest_number_report`/`write_honest_number_report` in `report.py` — the sixth writer
on the shared-helper precedent (`_row`/`_over`/`tally` by identity, monkeypatch-proven) —
and by the module door `python -m whetstone.loop.honest_report`, which composes
`read_baseline_document`, `read_promotion_record`, `verify_checkpoint` and the writer **by
identity** and refuses every half-truth render by name, nothing written: an unmeasured
baseline, missing evidence, a failed re-hash, **series disagreement** (the delta is not a
delta across a changed pinned input), candidate/incumbent base disagreement, and a
same-series artifact already at `--out` (measured-once by analogy). **Whose counts are
"final" is the gate decision's function** — promoted → candidate, rejected → incumbent (the
candidate disclosed as the rejected attempt), UNVERIFIED → no headline, "no comparison was
made"; coverage renders on both sides. The dig found one gap the brief lacked: `N_final`
had no on-disk source — the promotion record's `SideCounts` now carries `weaker_wins`
(recorded at scoring time, `report.tally`'s definition by identity) and the record gained
its long-anticipated fail-closed reader. The **harness-reproduces-the-number check** (P4
exit criterion 3) is proven at the count level: the report is a pure function of the two
sealed evidence documents, byte-identical across invocations and subprocesses under
`PYTHONHASHSEED` 0/1, with the baseline-side figures byte-equal to the sealed artifact's
(the loader-by-identity exception) and the funnel figures byte-equal to the corpus ledger's
(the ledger-derived exception — both argued in the guard's sixth move and the § 10.9
disclosure). `PREREGISTRATION.md` § 10.9 (Type 2, 2026-08-27) discloses the final side's
generation contract — the loop's seeded categorical sampler — **before any figure existed**,
the amendment CLAUDE.md's own sampler line owed whichever unit published first under the
loop's contract. The operator's sheet is
`docs/planning/honest-number-report/report-runbook/runbook.md`, held by
`tests/test_honest_number_runbook_guards.py` (ten properties, flags pinned to the shipped
parser by identity, watched failing against a wrong stub where nine of ten refused it).
**The report is unspent**: `reports/honest-number/` holds the declaration-only state —
"**No count is measured here: the report has not run.**" — until the operator chain
completes. The partition guard still holds exactly three edges (module doors only; the
morning report's `whetstone report` subcommand is the next unit's fourth).

**P4 slice 3 — the signed morning report — is done** (`docs/planning/morning-report/`,
2026-08-28). `whetstone report --last-night` exists: core-loop element ④, the first surface
that turns a night's sealed evidence into a page a person reads.
`src/whetstone/loop/morning.py` holds a fail-closed **typed** ledger reader (`ledger.read`
checks the schema and hands back a raw mapping; every field this renders is one an optimistic
parse would default, so each missing, mistyped or unknown field is refused by name in the
`read_promotion_record` shape), the render, and the door.

**Three decisions are the content.** *"Signed" means **sealed to its evidence**, never
cryptographic* — `pyproject.toml` declares zero runtime dependencies and no signing library
exists in any group, and a signature would prove authorship rather than honesty. The page
states its own boundary: re-rendering proves the report matches the evidence, **not** that the
evidence matches the run — a hand-edited ledger re-renders consistently, because a ledger is
not self-sealing and only the checkpoint's digest is re-derivable from bytes. *"Last night"
resolves by the greatest **declared** `recorded_on`*, never mtime and never the clock: the run
id is operator-declared and `recorded_on` is an input, so mtime would be a property of the
filesystem (a restored backup shares one timestamp across every night). A tie is
`AmbiguousNight`, refused by name and pointing at `--run`; a night whose ledger will not parse
refuses the **whole scan** rather than being skipped, because skipping makes a killed night
invisible to the one command whose job is to notice it. And *the promotion record must belong
to this night **by checkpoint digest***, not by run id — the brief said run id and integration
proved that wrong, since a record's `run_id` is the *gate evaluation's* operator-declared name.

**Nothing is published and the one-home guard does not move.** The home is the gitignored
`reports/local/nightly/<run-id>/` — `.gitignore` pre-declared it naming "the morning reports",
and `tests/bakeoff/test_report.py:2076-2087` already excludes that prefix from the
published-artifact list on the argument that it is the user's data and never ours to assert on.
That carve-out is now asserted from this side too, because this unit's home exists only because
of it. `night._refuse_published_root` could **not** be reused by identity — it refuses any path
with a `reports` component and would refuse this unit's own home — so `refuse_published_out` is
its narrower sibling, raising `TranscriptNotPrivate` by identity and checked on the resolved
path. No `PREREGISTRATION.md` § 10 amendment: § 10 discloses published *series*, and this
publishes none.

**Two artifacts, not three** (`report.md`, `report.json`, schema `whetstone-morning/1`): a
night produces no cost document, and an empty `cost.json` would assert a measurement nobody
made. The render is a pure function of two documents — proven by making every file read raise —
so it cannot reach a published home and restate a figure whose only home is elsewhere, and it
is byte-identical across processes under `PYTHONHASHSEED` 0/1. Every unflattering state renders
as itself: a zero-yield night quotes the ledger's own `checkpoint_absent` reason verbatim, a
night with no gate says *"no gated evaluation is recorded for this night"*, and an `UNVERIFIED`
evaluation says **no comparison was made** with `PASS` appearing nowhere in that section —
each watched failing against a renderer that gets it wrong.

**The partition guard grew to exactly four documented function-local edges** — `night`, `gate`,
`check_leakage`, `morning` — watched failing in both halves before the constant moved, and
proven able to fail again afterwards against a planted fifth edge and against the fourth moved
to module scope.

**Two corrections landed with it, and both are the recurring kind.** `cli.py`'s module
docstring counted four commands, omitted `check-leakage`, and said no report command existed —
three false claims in the file's own first paragraph — and it is now asserted against the
parser rather than proof-read. And `README.md`'s status table listed the promotion gate and the
held-out split as ❌ Not built months after P3 merged them, and claimed *"No tags, no PyPI
package, no version"* with v0.3.0–v0.10.0 published: the same failure this file already records
against itself, recurring because nothing was checking. A guard now checks it against `git tag`.

**The report has not been rendered from a real night**, because no night has been run. Its
refusals, its determinism and its three gate renderings are proven against fixture ledgers and
fixture promotion records — the gate's own posture. No operator runbook was written for it: it
is one invocation, no GPU spend and no ordering hazard, so a sheet would restate `--help`.

**Night #1 was run, and it failed at its last step** (2026-09-05 → 2026-09-07). The first real
execution of the nightly loop. It is recorded here because the run happened, not because it
produced a claim: nothing below is a pre-registered measurement, `PREREGISTRATION.md` § 3 is
still unspent, and no delta about a model exists or is asserted.

**What the run did.** 496 rollouts — 62 tasks × 8 draws, the 5 `--dev-subset` tasks held out —
across 26.6 hours of generation on `mlx-community/Qwen2.5-Coder-32B-Instruct-4bit`. Every
control arm was `INTACT` on **496 of 496 draws**: the reference patch `PASS`, the unpatched
tree `FAIL`, every time. That is the property the verifier exists to hold, and it held for a
day without a single break. Three rollouts hit the 900-second ceiling and were capped, as
designed. The night selected **6 strict-`PASS` training examples**, 4 of them from one task
(`contig-c6e4d4c4de87`, which solved 4 of its 8 draws while 47 of the other 49 verifiable tasks solved
none) — the first evidence that yield is *clustered* rather than uniformly thin, which is what
the roadmap's pre-committed "stratify by difficulty" response would exploit. 102 rollouts came
back `UNVERIFIED`, 96 of them from **12 tasks whose source files exceed the 80 000-character
oracle budget** — 19% of the corpus (96 of 496 rollouts) that cannot produce a training example
regardless of what the model writes, decided before generation starts.

**Then it died.** `mlx_lm.tuner.utils.to_lora` reads `config["dropout"]` unconditionally at the
pinned version; the call site passed a literal `{"rank": 8, "scale": 20.0}`; the capacity probe
raised `KeyError: 'dropout'` before a single training step. **No checkpoint was written, and
there is still no trained model.** Three defects, in increasing order of what they cost:

1. **The missing key** — a literal at the call site that the library's contract had moved past.
2. **The literal itself** — rank and scale decided what the adapter *is* and were not in
   `TrainingArgs`, so they never reached `recorded()`. The checkpoint's provenance named every
   training hyper-parameter except the two that define the adapter. Now `TrainingArgs.lora_rank`,
   `lora_scale` and `lora_dropout`, built into the library's mapping by `lora_config()` and
   carried through `replace_iters` so the capacity probe measures the shape the night runs.
3. **The ledger was written last** — and this is the one that cost 26.6 hours. Any exception
   escaping `_train` took the night's entire record with it: no ledger, therefore no morning
   report, no `check-leakage`, and nothing the gate could read. `CapacityExceeded` was already
   handled as a recorded outcome, and its stated reason — *a night that discovered its own
   machine cannot train is a night whose evidence is worth keeping* — generalises without
   amendment to a night that discovered its own trainer is broken. Training failures are now
   recorded as the named reason there is no candidate; the night still emits none, and
   `cli.run_night` still floors it at `FAIL_EXIT`.

**A second defect sat directly behind the first.** With `dropout` supplied, the LoRA layers
applied and training started — and died on its first batch with `KeyError: 0`.
`load_local_dataset` returns bare `TextDataset`s whose `__getitem__` hands back the raw record,
while `iterate_batches` sorts by `len(dataset[idx][0])`. `mlx_lm/lora.py:299-300` wraps both
sets in `CacheDataset` before calling `train`; this repository composed the library's parts by
hand and left that wrapper out. Now `sft.training_datasets()`, with the guard asserting the
trainer's own indexing expression rather than the wrapper's type. **Neither defect was
reachable from the suite**: every test of the training path runs a stub trainer, by design, and
the stub cannot fail the way the library does. Both were found by pointing the real
`mlx_trainer` at the real base — a step now taken before a night is started, never after.

**And running it revealed a third defect, in a safety mechanism.** With training finally
working end to end on the real base, `mlx_lm` reported a peak of 22.994 GB where this
repository's capacity probe recorded 8.83 GiB — `peak_bytes()` reads `ru_maxrss`, and MLX's
Metal buffers are largely invisible to RSS. The guard was under-measuring the quantity it
exists to bound by 2.6x and writing that figure into provenance as a capacity finding. It
answered `fits` correctly regardless (23 GB against the declared 30.6 GiB ceiling), which is
exactly why it had never surfaced. `sft.training_peak_bytes()` now takes the larger of the
allocator's peak and RSS. **The declared constants did not move**: this corrects an instrument,
it does not tune a threshold.

**And the pin was never a pin.** `sft.mlx_trainer`'s docstring says it calls the trainer *"at
the pinned version"*; the requirement was `mlx-lm>=0.31`, a floor and nothing above it, so "the
pinned version" meant whatever the index served that morning. It is now `>=0.31,<0.32`, and
`tests/test_packaging.py` refuses a requirement with no upper bound — the same discipline the
task format's `==` environment pins already apply, on the one dependency that decides what a
night produces.

**The guard that would have caught it reads the library, not a list.**
`test_the_lora_config_supplies_every_key_the_library_requires` introspects the pinned
`linear_to_lora_layers` for the keys it subscripts and asserts this repository supplies all of
them, skipping loudly without the `mlx` extra. A list of required keys restated in a test would
have drifted from the library exactly the way the literal did.

**The verifier runs on Linux** (2026-09-08). Until now `sandbox.py` refused outright on
anything but Darwin — and it was right to: a sandbox that cannot contain must never run the
command anyway. But it meant the **reward could not be computed off macOS at all**. Not slower,
not degraded: the STRICT verifier is the moat, the sandbox is its boundary, and the boundary
existed on one operating system.

`run_confined` now dispatches on a **probed** mechanism: Seatbelt on Darwin, **bubblewrap** on
Linux. `build_bubblewrap_argv` enforces the same three properties by different means —
`--unshare-all` drops the network namespace, `--ro-bind / /` plus one `--bind <scope>` inverts
Seatbelt's `(deny file-write*)` plus one allow to land in the same place. The pinned
environment was already platform-neutral; only the mechanism differed.

**Running it on a real Ubuntu 24.04 host found three defects a Mac could not have surfaced.**
The first draft mounted `--tmpfs /tmp`, reasoning that a private empty `/tmp` keeps the child's
temp writes off the host — it does, and it also hands the child a *writable* `/tmp`, so a write
outside the scope succeeded. The host was safe; the property was not. The second is sharper: the
never-started marker was `b"sandbox-exec:"` alone, so a command **bubblewrap could not start**
was read as a failing task rather than one that never ran — `FAIL` where the truth was
`UNVERIFIED`, which is the honesty contract inverted on exactly the case it exists for. The
third was two probes written in Seatbelt's errno vocabulary rather than in properties:
bubblewrap denies the network by having no interface (`ENETUNREACH`, arguably the stronger
confinement) and refuses writes with `EROFS`. All three are fixed, and the fifteen containment
assertions now pass on macOS and Linux alike.

**Probed, never inferred from a filename, and that is the whole design.** Ubuntu 24.04 ships
`bwrap` and sets `kernel.apparmor_restrict_unprivileged_userns=1`, which stops an unprivileged
user creating the namespaces it needs. Measured on a real 24.04 host: the binary is present,
executable, and exits `setting up uid map: Permission denied`. A check that stopped at
`which bwrap` would hand back a sandbox that fails **open** — and a reward with no boundary
behind it still reads as verified, which is the one outcome this module exists to prevent. So
`confinement()` runs the mechanism against `/bin/true` and requires success, memoised because a
host's confinement cannot move under a running night. The refusal names the sysctl and the three
ways an administrator can lift it.

**The property suite is gated on capability, not on a platform name.** `test_sandbox.py`'s
fourteen assertions all go through `run_confined`, which is mechanism-agnostic, so the same
tests prove network denial, write confinement and the pinned environment on **both** platforms.
Gating on `sys.platform != "darwin"` — as it did — would have shipped Linux with the reward's
boundary unproven while the suite went green.

**`docs/planning/p0-scaffold/prd.md` decision 2 is superseded, not contradicted.** It fixed CI
as "`macos-latest` only, no matrix", and its reason was sound and still is: `mlx-lm` declares
`mlx; platform_system == "Darwin"`, so an ubuntu runner installs it successfully with no engine
behind it and proves nothing. That argument is about **mlx**. The new `sandbox (Linux)` job makes
a different claim, the one macOS cannot make — that containment is real under bubblewrap — and
it touches no engine. The mlx step stays macOS-only for exactly the reason decision 2 gave.

**A second trainer, and the loop leaves Apple Silicon** (2026-09-08). `sft.Trainer` was always
a seam — a plain callable `run_night` accepts — so `torch_runtime.torch_trainer` is additive
code rather than a branch in the loop. What it must not be is a second *contract*: a night
trained here and a night trained under MLX produce the same shaped artefact, are recorded the
same way, and are refused against each other by the gate. Two runtimes interchangeable in the
loop but not comparable in the gate would be the worst of both.

**Base size is an input, and a guard enforces it.** `PREREGISTRATION.md` § 10.11 opens the
portability arm at the smallest base that trains on the hardware to hand and commits it to
growing, so it requires the trainer, the adapter format and the gate to be indifferent to base
size — scaling up is an amendment, never a rewrite. `test_the_trainer_names_no_base_and_no_size`
reads the module's own source, excluding docstrings, and fails on `qwen`, `0.5b`, `32b`,
`mlx-community` and their like. The failure it catches is somebody writing a model id inline in
six months, which no config check would see.

**One set of hyper-parameters, two runtimes.** The Torch path *derives* its LoRA configuration
from `TrainingArgs` rather than keeping a second copy — two copies drift, and provenance would
then describe the one that did not run. The alpha is a conversion and not a preference: MLX
applies `scale * (x @ A @ B)`, PEFT applies `(lora_alpha / r) * (x @ A @ B)`, so the equivalent
alpha is `scale * r`, the same value `adapter_config` already publishes.

**The device is probed, and the case it was built for arrived immediately.** x131 runs a
CUDA-compiled wheel (`torch 2.14.0+cu130`) on a machine with no GPU. Asking Torch what it was
*built for* answers CUDA; asking what it *has* answers `cpu`, and `float32` is the declared
precision for that device rather than an inherited default. A CPU run in fp16 is arithmetic that
silently produces nothing useful, and a silent fallback is how a large run becomes a job that
never finishes while looking like it is working.

**`write_checkpoint` merges the adapter config rather than overwriting it.** PEFT's
`save_pretrained` writes its own, carrying `target_modules` — which modules actually got
adapters, resolved from the model's architecture. That is knowledge only the trainer has, and
`adapter_config` deliberately does not have it, because having it would be knowing something
about the base. Clobbering would strip it from every Torch-trained adapter and leave the
checkpoint loadable under MLX and *not* under the runtime that produced it. The writer still
wins on the keys it records, because those are what provenance publishes.

**`reports/portability-arm/` is the seventh sanctioned home**, declaration-only until the arm
trains, its base and revision pinned before it ran. Adding it was four deliberate acts, which is
the point: the three artifacts, `_ALL_HOMES`, both hardcoded enumerations, and an argument in
the locality guard's docstring — that guard says outright that a silent list extension is
refused and the permission is the argument.

**What is not built.** The nightly loop has now been run once (above), so a training set and
a yield figure exist — but **no checkpoint does**, because the training step raised before it
wrote one, and **the gate has therefore still never been run on real checkpoints**. Its three exits, its retry discipline and its refusals are proven against
fixture checkpoints, the stub engine and a simulated wobble; whether the gate can *fire* on a
real machine is unmeasured, and the roadmap's response if it cannot is a more reliable
sandbox, never a looser gate. `R = 3` is declared a priori for the same reason: there is no
observed unverified rate to set it from. The bake-off is base *selection*, not the pinned
baseline of `PREREGISTRATION.md` § 3 — the split has not scored anything, so "measured once,
re-measured never" is unspent. Cheat 6 and cheat 10 remain documented residuals; ingestion
narrowed cheat 10 with a `conftest.py` floor but did **not** close it. The cuts so far are
v0.3.0–v0.9.0, the last tagged 2026-08-26, and each one published `whetstonehq` to PyPI and a
GitHub Release by tag push. (This line read "nothing has been published to PyPI" until
2026-08-20; it had been false since v0.3.0, and PyPI's own index is what corrected it.)

Keep this file, `VISION.md`, and `docs/ROADMAP.md` in sync as direction firms up. Describe the
state of the tree this file ships in, and never work in flight on a branch — a status that
names in-progress work is stale the moment that work merges, which has already happened once
here. A capability is written up in the same commit that lands it, so the claim and the code
arrive together and neither can outlive the other.

