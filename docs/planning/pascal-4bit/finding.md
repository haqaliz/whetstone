# Finding — the Pascal 4-bit series on Qwen3-8B

**Run:** `torch-8b-pascal-4bit-002` · `recorded-on` 2026-11-23 · seed `20261123` · base
`Qwen/Qwen3-8B` @ `b968826d9c46dd6066d109eabc6255188de91218` (`PREREGISTRATION.md` § 10.28–§ 10.30) ·
host `x202` (3× NVIDIA GTX 1080 8 GB, Pascal `sm_61`) · `torch 2.14.1+cu126` · **4-bit NF4 with
bf16 compute** through the declared `quantize.json` sidecar · the quantized base spread 12/12/12
over the three cards by an explicit layer range (§ 10.30).

This is the near-miss probe under § 10.28: § 10.27's sample minus the two macOS-only tasks —
**18 private near-miss tasks + the public task**, `K = 16`, **304 draws**. The probe draws; it
trains nothing.

## The result

**304/304 draws completed. Zero strict-`PASS`. The chain is proven: every control `INTACT`,
`check-probe` `PROCEED`.**

| outcome | draws | share |
|---|---:|---:|
| `NO_DIFF` | 213 | 70.1% |
| `NOT_APPLIED` | 86 | 28.3% |
| `NOT_SOLVED` | 5 | 1.6% |
| **`SOLVED`** | **0** | **0%** |

![outcomes](finding-outcomes.svg)

- **91 outputs (29.9%) were real diffs** — 86 were refused by `git apply`, 5 applied and failed
  their declared tests. **213 (70.1%) were prose** and produced no patch.
- **No patch passed the strict verifier**, so § 10.28's GO rule (at least one strict `PASS` in
  304 draws) is **not met**. This is a **NO-GO**.
- The ledger's denominator is **304** with **`solved: 0`, `unverified: 0`**: every draw
  completed, none was skipped, and none timed out.

## Per task

| task | `NO_DIFF` | `NOT_APPLIED` | `NOT_SOLVED` | `SOLVED` |
|---|---:|---:|---:|---:|
| `donor-a-12a1d8e4d766` | 7 | 9 | 0 | 0 |
| `donor-a-2f4e497580ff` | 12 | 1 | 3 | 0 |
| `donor-a-3326ca8a116d` | 14 | 2 | 0 | 0 |
| `donor-a-34daf85182d5` | 10 | 5 | 1 | 0 |
| `donor-a-37a91266029a` | 15 | 1 | 0 | 0 |
| `donor-a-4731e32044c5` | 8 | 8 | 0 | 0 |
| `donor-a-5e25b106874c` | 11 | 4 | 1 | 0 |
| `donor-a-6d35bb3a4d17` | 13 | 3 | 0 | 0 |
| `donor-a-955d9a079c16` | 6 | 10 | 0 | 0 |
| `donor-a-99c0e0464c21` | 15 | 1 | 0 | 0 |
| `donor-a-a93fe36d6e85` | 12 | 4 | 0 | 0 |
| `donor-a-c32d7c672465` | 13 | 3 | 0 | 0 |
| `donor-a-d601ff2d0ec0` | 13 | 3 | 0 | 0 |
| `donor-a-df207b27e82c` | 14 | 2 | 0 | 0 |
| `donor-a-f100a90e47f2` | 13 | 3 | 0 | 0 |
| `donor-b-0fe4582aeac1` | 11 | 5 | 0 | 0 |
| `donor-b-c3e132b7469b` | 7 | 9 | 0 | 0 |
| `donor-b-ce6425d3101a` | 10 | 6 | 0 | 0 |
| `pallets__flask-4045` | 9 | 7 | 0 | 0 |
| **total (19)** | **213** | **86** | **5** | **0** |

## Cost and time

- Generation: median **330.3 s**, p90 **791.6 s**, **35.1 h** total over 304 draws.
- Wall clock: ~17.5 h after the § 10.30 resume, across two days with one pause, one OOM
  (§ 10.30) and one resume that replayed the 160 draws already recorded.
- VRAM at prefill: 5.9 / 4.7 / 5.9 GB on the three cards.

## What this says, and what it does not

- On this host, at this precision, the 8B base clears the **format** wall on ~30% of near-miss
  draws and the **verifier** on none. The near-miss hypothesis is not confirmed here.
- The result is **non-comparable** to the MPS series (§ 10.20–§ 10.25) or to any bf16 CUDA figure:
  4-bit weights, a Pascal device and an 18-task sample sit between them. No figure here may be
  restated as either.
- It is not a claim about the base in bf16, and not a claim about the 51-task corpus. The two
  macOS-only tasks were excluded before the measurement (§ 10.28).
- A NO-GO returns the lever to a human, never to a loosened verifier (§ 10.28).

## Evidence

- **Ledger:** `docs/planning/pascal-4bit/evidence/ledger.json` (committed; 28 KB, SHA-256
  `63b1ac3361eb19f8812cdb8eea7d0afa5c0290185c5ea819d35fe3924d4fc30c`), content digest
  `bd2ff6c318e710593326810edfc80a9ce70ae9bbdfdf5f4ffb7fd39b723a409d`, sealed. It carries no
  code, prompt or private path — only ids, counts, digests and the backend.
- **Draws:** 16 attempt journals + transcripts, 304 rollout records, archived under
  `runs/torch-8b-pascal-4bit-002/`.
- **`check-probe`:** `PROCEED` (exit 0); `probe 18`, `runtime torch`, `device cuda`,
  `precision bfloat16`.
- **Controls:** 16/16 attempts `private PASS`, `public PASS`; no non-`INTACT` probe in 304.
- The x202 files added for the measurement are removed after this finding; the ledger and the
  draws above are the archived evidence.

---

## The § 10.31 diff-prefill probe — 2026-11-27

**Run:** `torch-8b-pascal-4bit-003` · `recorded-on` 2026-11-25 · seed `20261125` · the same base,
host, 4-bit precision, shim and 304-draw sample as the probe above. **The only changed input is the
generation contract** (§ 10.31): the rendered prompt ends with an **open `diff` fence** and a
`NO_DIFF` sentinel, so prose is not an option.

**Result: 304/304 draws, 0 strict `PASS`, 1 `UNVERIFIED`, `check-probe` `PROCEED`.** The contract
did exactly what it was meant to do — and it did not produce a passing patch.

| outcome | `-002` no prefill | `-003` prefill |
|---|---:|---:|
| `NO_DIFF` | 213 (70.1%) | **30 (9.9%)** |
| `NOT_APPLIED` | 86 (28.3%) | **263 (86.5%)** |
| `NOT_SOLVED` | 5 (1.6%) | 10 (3.3%) |
| `UNVERIFIED` | 0 | 1 (0.3%) |
| **`SOLVED`** | **0** | **0** |

![contract comparison](finding-contract-comparison.svg)

**What it says.** The prefill removed the prose answer: `NO_DIFF` fell **7×**, from 70% to 9.9%.
The failure moved, it did not disappear — the model now writes unified diffs whose context lines and
offsets do not match the checkout, and `git apply` refuses 86.5% of them. That is the same wall the
three earlier representation findings measured, arriving from the other side: this base cannot
transcribe a patch that applies. Nine draws got past `git apply` and failed their tests; one never
reached a verdict.

**So the decision-tree branch is the base/approach change**, not a fifth representation and not a
larger `k` (§ 14). The representation axis is now spent in four forms — quoting, line-range
addressing, whole-function, and an imposed diff prefill.

**Evidence.** Ledger `docs/planning/pascal-4bit/evidence/ledger-10.31.json` (SHA-256
`4020aab178b7924916863a53773967d17cc87812fda9b4a56833832716902d03`), content digest
`45f46f7781a5f5e3a39b09669bc90c41ceeba95bbbcaf94ace5e9b334633e715`, sealed; the 16 attempt
journals/transcripts (304 rollouts) are archived locally. `check-probe`: `PROCEED`; every control
`INTACT`.

---

## The § 10.32 apply-repair probe — 2026-12-31

**Run:** `torch-8b-pascal-4bit-006` · `recorded-on` 2026-12-30 · seed `20261230` · base
`Qwen/Qwen3-8B` @ `b968826d9c46dd6066d109eabc6255188de91218` · **4-bit NF4 with bf16 compute**
through the `quantize.json` sidecar · `torch 2.14.1+cu126` · one **NVIDIA RTX 6000 Ada (48 GB,
`sm_89`)**, DigitalOcean GPU Droplet `RAG-test`, region `tor1` (§ 10.34) · the § 10.31
generation contract and the § 10.32 apply-error repair (`R = 2`) · the 304-draw sample of
§ 10.28: **18 private near-miss tasks + the public task**, `K = 16`, `--probe 18`, the 12
held-out excluded.

**Result: 304/304 draws, 0 strict `PASS`, 4 `UNVERIFIED`; `check-probe` `PROCEED` (exit 0);
every control `INTACT` (304/304).**

| outcome | `-002` no prefill | `-003` prefill (§ 10.31) | **`-006` prefill + apply-repair (§ 10.31–§ 10.32)** |
|---|---:|---:|---:|
| `NO_DIFF` | 213 (70.1%) | 30 (9.9%) | **60 (19.7%)** |
| `NOT_APPLIED` | 86 (28.3%) | 263 (86.5%) | **195 (64.1%)** |
| `NOT_SOLVED` | 5 (1.6%) | 10 (3.3%) | **45 (14.8%)** |
| `UNVERIFIED` | 0 | 1 (0.3%) | **4 (1.3%)** |
| **`SOLVED`** | **0** | **0** | **0** |

- **The ledger's denominator is 304**, coverage 300, unverified 4, `solved: 0`; no draw was
  skipped.
- **529 repair draws** (transcript rows with `decision="repair"`) were issued over the 304
  first attempts, alongside 277 completion retries. The apply repair took `NOT_APPLIED` from
  86.5% to 64.1% and lifted `NOT_SOLVED` from 3.3% to 14.8% (10 → 45): some refused diffs
  became applied-and-failed patches. **None passed the strict verifier.** `NO_DIFF` sits
  between the two — 60 of 304 (19.7%), not the 9.9% of `-003`.
- **§ 10.28's GO rule — at least one strict `PASS` in 304 draws — is not met. This is a NO-GO.**

**What it says.** On this base, the apply repair does not convert a near-miss into a strict
`PASS`: the failure moves from git refusing a diff to the tests failing, and still ends in
zero. The repair lever is measured; the next lever is a code-specialised base or a different
approach, never a looser verifier (§ 10.32).

**Cost and time.** 304 draws in **14 h 54 min** wall clock on the droplet (first transcript
23:26 UTC Dec 30 → ledger 14:20 UTC Dec 31), at $1.57/hr ≈ **$23**. Generation median **48.2 s**,
p90 **50.2 s**, **4.5 h** total; the rest is verification and provisioning.

**Comparability.** Every figure under this contract is **non-comparable** to `-003`, `-002`
and the MPS series: the repair vocabulary and the host sit between them.

**Evidence.** Ledger `docs/planning/pascal-4bit/evidence/ledger-10.32.json` (SHA-256
`234e32bc0df01f89cfea5dcb9c0823d0e61757fc5208064adf2b32bc2ec6ecd6`), content digest
`3d772cf8bf8f68088d72ba5f39885b51ae8f11b173be8628428cc190966fb796`, sealed. `check-probe`:
`PROCEED`; `probe 18`, `runtime torch`, `device cuda`, `precision bfloat16`. The 16 attempt
journals and transcripts (304 rollouts) are archived locally under
`runs/torch-8b-pascal-4bit-006/`. The droplet `RAG-test` is destroyed after the measurement
(§ 10.34).
