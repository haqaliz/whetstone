# Finding — the Qwen2.5-Coder-14B series at 4-bit

**Run:** `torch-coder-14b-4bit-001` · `recorded-on` 2026-12-31 · seed `20261231` · base
`Qwen/Qwen2.5-Coder-14B-Instruct` @ `aedcc2d42b622764e023cf882b6652e646b95671` (§ 10.35) · host
`test-RAG`, a rented DigitalOcean GPU droplet (one NVIDIA RTX 6000 Ada 48 GB, `sm_89`, `tor1`) ·
`torch 2.14.1+cu126` · **4-bit NF4 with bf16 compute** through the `quantize.json` sidecar ·
the § 10.31 generation contract and the § 10.32 apply-error repair (`R = 2`).

This is the 304-draw near-miss probe under § 10.35: § 10.28's sample — **18 private near-miss
tasks + the public task**, `K = 16`, `--probe 18`, the 12 held-out tasks loaded and excluded.
The probe draws; it trains nothing.

## The result

**304/304 draws completed. One strict `PASS`. `check-probe` `PROCEED` (exit 0); every control
`INTACT` (304/304).**

| outcome | draws | share |
|---|---:|---:|
| `NO_DIFF` | 254 | 83.6% |
| `NOT_APPLIED` | 33 | 10.9% |
| `NOT_SOLVED` | 12 | 3.9% |
| `UNVERIFIED` | 4 | 1.3% |
| **`SOLVED`** | **1** | **0.3%** |

- **§ 10.28's GO rule — at least one strict `PASS` in 304 draws — is met. This is a GO.**
- The single strict `PASS` is `donor-a-4731e32044c5`, attempt 12 (seed `9453160431739325741`,
  source private). It is the dataset's only example (`whetstone-training-set/2`, digest
  `6cc3041fbf6f8d2ccb3835a0b133805ba7151eaee40951ffaefba561ce4c9109`): `examples: 1`,
  `coverage: 300`, `denominator: 304`, `unverified: 4`, `valid_split: no valid split
  (strict-PASS set below floor)`.
- **153 repair draws** (transcript rows with `decision="repair"`) and 114 retries were issued
  over the 304 first attempts. **254 of 304 (83.6%) are `NO_DIFF`** — the coder base answered in
  prose far more often than the 8B did under the same prefill contract (`-006`: 19.7%) — and
  yet the one solve puts the series over the GO line.
- The four `UNVERIFIED` draws are `donor-a-2f4e497580ff`, `donor-a-34daf85182d5`,
  `donor-a-3326ca8a116d` and `pallets__flask-4045` (one each); nothing was skipped and the
  denominator is 304.
- **A GO is the green light for the night**, not a model: no checkpoint exists from this probe,
  and the § 3 baseline remains unspent.

## Cost and time

- Wall clock **3 h 45 min** (first transcript 15:25 UTC → ledger 19:11 UTC, 2026-12-31), on the
  RTX 6000 Ada at $1.57/hr ≈ **$6**.
- Generation median **12.1 s**, p90 **55.2 s**, **2.2 h** total over 304 draws.
- One 48 GB card holds the 4-bit base whole; `WHETSTONE_PASCAL_SDPA` is unset.

## What this says, and what it does not

- On this base, at this precision, under the § 10.31 prefill and § 10.32 repair, **one of 304
  near-miss draws is strict-`PASS`**: the GO rule is met on this sample.
- Every figure here is **non-comparable** to the 8B Pascal series (`-002`, `-003`, `-006`), the
  MPS series and any bf16 figure: different weights sit between them. It is not a claim about
  the corpus.
- It is a GO for the **night** on this base; it is not a trained candidate, a gain or a
  promotion. The § 3 baseline remains unspent.

## Evidence

- **Ledger:** `docs/planning/coder-14b/evidence/ledger.json` (SHA-256
  `a98d82c3f0ba9dc8bfe8cfc7d5f062bc87dd9dd6508f3fd1677aaa5cd4233d9a`, 42,659 bytes), content
  digest `4decbd72abefa4c05d0b42d017a5c9c12bc60ddea698c89de8e21e5973edfcc2`, sealed.
- **Dataset:** `dataset.json` (`whetstone-training-set/2`, digest
  `6cc3041fbf6f8d2ccb3835a0b133805ba7151eaee40951ffaefba561ce4c9109`) — one example.
- **`check-probe`:** `PROCEED`; `probe 18`, `runtime torch`, `device cuda`, `precision bfloat16`.
- **Controls:** `INTACT` 304/304.
- The 16 attempt journals and transcripts (304 rollouts) are archived locally under
  `runs/torch-coder-14b-4bit-001/`; the droplet `test-RAG` is destroyed after the measurement
  completes (§ 10.34–§ 10.35).

---

## The night — 2027-01-01

**Run:** `torch-coder-14b-4bit-night-002` · `recorded-on` 2027-01-01 · seed `20270101` · the
§ 10.35 base, contract and host · the § 10.36 night sample — § 10.24's 51 private + public corpus
**minus the five tasks the Linux host cannot pass the control arm on**: **46 private + the public
task = 47 tasks × `K = 16` = 752 draws**, the five dev ids and the 12-member held-out document
loaded and excluded.

**Result: 752/752 draws, 0 strict `PASS`, no checkpoint. Every control `INTACT` (752/752).**

| outcome | draws | share |
|---|---:|---:|
| `NO_DIFF` | 500 | 66.5% |
| `NO_ORACLE` | 160 | 21.3% |
| `NOT_APPLIED` | 64 | 8.5% |
| `NOT_SOLVED` | 22 | 2.9% |
| `UNVERIFIED` | 6 | 0.8% |
| **`SOLVED`** | **0** | **0%** |

- **The night selected zero strict-`PASS` rollouts.** No training set (`examples: 0`, coverage
  586, denominator 752, unverified 166; dataset digest
  `63861735474cec9a199d74322fd77bfb00e75ff2d457fe842e94270b5e19b537`), **no checkpoint**, no
  candidate. There is nothing to gate, card or fuse: those doors refuse a night with no
  checkpoint. The ledger's own sentence: *"this night selected no strict-PASS rollout, so there
  is nothing to train on. The response is to raise the number of draws, never to loosen what
  counts as a win."*
- Of the 592 draws that reached a generation (752 − 160 `NO_ORACLE`), **300 repair draws** and
  247 retries were issued.
- The probe's one strict `PASS` (`donor-a-4731e32044c5`, probe attempt 12) did not repeat at the
  night's seed: its 16 night draws are 12 `NO_DIFF` and 4 `NOT_APPLIED`.
- **The void first night.** `torch-coder-14b-4bit-night-001` (832 draws, the 52-task corpus) was
  refused with `HarnessNotProven` on 5 of 51 private tasks and is void (§ 10.36); it wrote no
  ledger and its draws are not a result about any base.
- **What the zero says.** On this host, under the § 10.31 contract and § 10.32 repair, this base
  converts none of the 752 corpus draws into a strict `PASS` — so there is no candidate and the
  § 3 baseline remains unspent. The next lever is a human decision, never a loosened verifier.

## Cost and time

- `night-002`: **6 h 55 min** wall clock (08:14 → 15:09 UTC, 2027-01-01); generation median
  **10.6 s**, p90 **53.7 s**, **4.1 h** total.
- Probe + nights on `test-RAG` (created 2026-12-31 15:20 UTC, destroyed 2027-01-01): **24 h ×
  $1.57/hr ≈ $38**.

## Evidence

- **Ledger (night-002):** `docs/planning/coder-14b/evidence/ledger-night-002.json` (SHA-256
  `9d63bf91a080dbcaa85752bc967b798c3ec57e7b82d1dcbdec6421b9f58bbdac`, 74,308 bytes), content
  digest `8594f7ba22799b6f4d01be6d87f00d22b4a7f833a551d810eec0dc3a0b4a85d2`, sealed.
- **Dataset (night-002):** `docs/planning/coder-14b/evidence/dataset-night-002.json` (SHA-256
  `b53b07614f8c5ab7118d84f2764fe163aae86803c431710ced3016ea02c235b2`), digest
  `63861735474cec9a199d74322fd77bfb00e75ff2d457fe842e94270b5e19b537` — 0 examples.
- **Controls:** `INTACT` 752/752.
- The 16 attempt journals and transcripts (752 rollouts) are archived locally under
  `runs/torch-coder-14b-4bit-night-002/`; the droplet `test-RAG` is destroyed after the
  measurement (§ 10.34–§ 10.36).
