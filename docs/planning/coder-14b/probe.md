# Operator sheet — the Qwen2.5-Coder-14B probe (`torch-coder-14b-4bit-001`)

**Unit:** `coder-14b` · **Run id:** `torch-coder-14b-4bit-001` · **Seed:** `20261231` ·
**Base:** `Qwen/Qwen2.5-Coder-14B-Instruct` @ `aedcc2d42b622764e023cf882b6652e646b95671` ·
**Host:** a rented DigitalOcean GPU droplet, one 48 GB NVIDIA card (RTX 6000 Ada
`gpu-6000adax1-48gb` or L40S `gpu-l40sx1-48gb`) · **Amendment:** § 10.35.

**The private corpus is on the rented droplet for the duration of this measurement.** The
§ 10.34 waiver is extended to this run id: the 66 private manifests, the two donor repositories
(as git bundles) and the fetched weights live on the founder's own rented droplet, and the
droplet is **destroyed** after the measurement. The deletion step at the end of this sheet is
part of the waiver, not an optional cleanup.

The generation contract is § 10.31 (open `diff` fence, `NO_DIFF`), the repair is § 10.32
(apply-error repair, `R = 2`), and the sample is § 10.28's 18 private near-miss tasks plus the
public task, `K = 16`, **304 draws**, `--probe 18`. The 12 held-out tasks are loaded and
excluded. **GO iff at least one of the 304 draws is strict-`PASS`.** No count has been measured
under this series yet, and the § 3 baseline remains unspent.

## Provisioning (once)

```bash
doctl compute droplet create <droplet> \
  --region <region-where-the-size-is-available> \
  --size gpu-6000adax1-48gb \
  --image gpu-h100x1-base \
  --ssh-keys <founder-key-id> \
  --tag-name whetstone
```

The L40S class (`gpu-l40sx1-48gb`) is the same 48 GB at the same $1.57/hr; on 2026-12-30 it was
unavailable in every region and the RTX 6000 Ada was used. The image is Ubuntu 24.04 with the
NVIDIA driver already installed. On 2026-12-30 a 304-draw run took **14 h 54 min** on this card
(§ 10.34 finding); a 336-draw run takes proportionally longer.

## Setup (as `root` on the droplet)

```bash
apt-get update -qq
apt-get install -y -qq bubblewrap curl git ca-certificates gcc g++ python3-dev
curl -LsSf https://astral.sh/uv/install.sh | sh
git clone https://github.com/haqaliz/whetstone /root/whetstone
cd /root/whetstone
uv sync --extra torch
uv pip install --reinstall torch==2.14.1 --index-url https://download.pytorch.org/whl/cu126
```

`python3-dev` is required: torch 2.14's eager kernels compile a Triton helper with `gcc`, which
needs `Python.h`. `uv` lives in `/root/.local/bin` — the launcher must put it on `PATH`, because
the verifier builds each task's environment with `uv`.

The base is fetched into `/root/whetstone/weights/Qwen2.5-Coder-14B-Instruct` at
`aedcc2d42b622764e023cf882b6652e646b95671`, and `provenance.json` is written beside it:

```bash
cd /root/whetstone
.venv/bin/python - <<'PY'
from huggingface_hub import snapshot_download
snapshot_download("Qwen/Qwen2.5-Coder-14B-Instruct",
                  revision="aedcc2d42b622764e023cf882b6652e646b95671",
                  local_dir="/root/whetstone/weights/Qwen2.5-Coder-14B-Instruct")
PY
printf '%s\n' '{"bnb_4bit_quant_type": "nf4", "bnb_4bit_compute_dtype": "bfloat16", "bnb_4bit_use_double_quant": true}' \
  > weights/Qwen2.5-Coder-14B-Instruct/quantize.json
```

The **`quantize.json` sidecar** (4-bit NF4 / bf16 compute / double quant) and the provenance
record (per-file SHA-256, `Qwen/Qwen2.5-Coder-14B-Instruct` at the pinned revision) are the same
shape as § 10.28–§ 10.34; a run whose provenance is not `nf4/bf16/double` is not this run.

The corpus is the 66 private manifests (each `repo_url` already points at
`/root/whetstone-donors/<donor>`), the two donor repositories cloned from their git bundles,
the public Flask mirror, and the 30-link near-miss root (18 sample + 12 held-out, the held-out
loaded and excluded):

```bash
mkdir -p /root/whetstone-donors
git clone /root/whetstone-donors/contig.bundle /root/whetstone-donors/contig
git clone /root/whetstone-donors/belay.bundle  /root/whetstone-donors/belay
git clone --mirror https://github.com/pallets/flask.git /root/whetstone-donors/flask.git
# then the 30 near-miss links, each to /root/whetstone/tasks/local/<donor>/<id>.json
```

## Environment

```bash
export PATH="/root/.local/bin:$PATH"
export WHETSTONE_REPO_MIRRORS='{"/root/whetstone-donors/contig": "/root/whetstone-donors/contig", "/root/whetstone-donors/belay": "/root/whetstone-donors/belay", "https://github.com/pallets/flask.git": "/root/whetstone-donors/flask.git"}'
export TORCHDYNAMO_DISABLE=1
export TORCH_COMPILE_DISABLE=1
```

`WHETSTONE_PASCAL_SDPA` is **unset**: `sm_89` has memory-efficient SDPA, so the § 10.29 shim is
not imported. The loader keeps its single-GPU path; the § 10.30 layer range needs three cards.

## The probe (the § 10.28 measurement)

Run with CWD at `/root/whetstone`, detached:

```bash
cd /root/whetstone && nohup .venv/bin/whetstone run --night \
  --probe 18 \
  --runtime torch \
  --repair 2 \
  --supervise \
  --stall-seconds 5400 \
  --tasks /root/whetstone/tasks/local/near-miss \
  --public /root/whetstone/tasks/public/instances \
  --pool /root/whetstone/tasks/public/pool.json \
  --weights /root/whetstone/weights \
  --only Qwen/Qwen2.5-Coder-14B-Instruct \
  --runs /root/whetstone/runs \
  --checkpoints /root/whetstone/checkpoints \
  --workspace /root/whetstone/runs/torch-coder-14b-4bit-001-workspace \
  --timeout 900 \
  --recorded-on 2026-12-31 \
  --run-id torch-coder-14b-4bit-001 \
  --run-seed 20261231 \
  --heldout /root/whetstone/tasks/heldout/source-b.json \
  > /root/whetstone-runs-001.log 2>&1 &
```

`--only` matches the repo id of the pinned candidate: `Qwen/Qwen2.5-Coder-14B-Instruct`. The run
directory is `/root/whetstone/runs/torch-coder-14b-4bit-001/`. The probe writes no checkpoint.
**A killed probe is never resumed**: a restart is a fresh run id.

## The decision

When the run completes, read the ledger back:

```bash
cd /root/whetstone && .venv/bin/whetstone check-probe \
  --run /root/whetstone/runs/torch-coder-14b-4bit-001 \
  --heldout /root/whetstone/tasks/heldout/source-b.json \
  --runtime torch --device cuda --precision bfloat16 --probe 18
```

`check-probe` exit 0 is the harness rule, not the GO. The GO is § 10.28's: at least one of the
304 draws is strict-`PASS`. A zero is a NO-GO and returns the lever to a human.

## Deletion (required by the § 10.34 waiver, extended by § 10.35)

After the ledger and the finding are archived outside the droplet:

1. Copy the sealed **ledger** and the run's documents off the droplet and verify the ledger
   digest on the founder's machine.
2. **Destroy the droplet** — `doctl compute droplet delete <droplet>` — which deletes the
   **manifests**, the **donor bundles**, the **weights** and the workspace with it.
3. Confirm the droplet is gone and no snapshot or backup of it remains.

Nothing private stays on the droplet. What remains is the archived **ledger** and the committed
finding — no manifest, no donor bundle, no weight.
