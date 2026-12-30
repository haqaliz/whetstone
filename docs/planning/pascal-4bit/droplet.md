# Operator sheet — the rented DigitalOcean GPU droplet run (`torch-8b-pascal-4bit-006`)

**Unit:** `do-host` · **Run id:** `torch-8b-pascal-4bit-006` · **Seed:** `20261230` ·
**Host:** DigitalOcean GPU Droplet `RAG-test`, **one NVIDIA RTX 6000 Ada (48 GB, `sm_89`)**, 8
vCPU, 64 GB RAM, Ubuntu 24.04, region `tor1` · **Amendment:** § 10.34.

**The private corpus is on the rented droplet for the duration of this measurement.** The 66
private manifests, the two donor repositories (as git bundles) and the fetched weights live on
the founder's own rented DigitalOcean droplet under the explicit, dated waiver recorded in
`PREREGISTRATION.md` § 10.34 (2026-12-30): the project's `CLAUDE.md` **no data egress** default
and § 10.28's "founder's own host" clause are waived for this run id only. The droplet is
**destroyed** after the measurement; the deletion step at the end of this sheet is part of the
waiver, not an optional cleanup.

The generation contract is § 10.31 (open `diff` fence, `NO_DIFF`), the repair is § 10.32
(apply-error repair, `R = 2`), and the sample is § 10.28's 18 private near-miss tasks plus the
public task, `K = 16`, **304 draws**, `--probe 18`. The 12 held-out tasks are loaded and
excluded. **GO iff at least one of the 304 draws is strict-`PASS`.** No count has been measured
here yet, and the § 3 baseline remains unspent.

## Provisioning (once)

```bash
doctl compute droplet create RAG-test \
  --region tor1 \
  --size gpu-6000adax1-48gb \
  --image gpu-h100x1-base \
  --ssh-keys <founder-key-id> \
  --tag-name whetstone
```

The L40S class (`gpu-l40sx1-48gb`) was unavailable in every region on 2026-12-30; the RTX 6000
Ada (`gpu-6000adax1-48gb`, **48 GB, `sm_89`**) is the same price ($1.57/hr) and is the card this
sheet names. The image is Ubuntu 24.04 with the NVIDIA driver already installed.

## Setup (as `root` on the droplet)

```bash
apt-get update -qq
apt-get install -y -qq bubblewrap curl git ca-certificates gcc g++
curl -LsSf https://astral.sh/uv/install.sh | sh
git clone https://github.com/haqaliz/whetstone /root/whetstone
cd /root/whetstone
uv sync --extra torch
uv pip install --reinstall torch==2.14.1 --index-url https://download.pytorch.org/whl/cu126
```

The base is fetched into `/root/whetstone/weights/Qwen3-8B` at
`b968826d9c46dd6066d109eabc6255188de91218`, and `provenance.json` is written beside it:

```bash
cd /root/whetstone
.venv/bin/python - <<'PY'
from huggingface_hub import snapshot_download
snapshot_download("Qwen/Qwen3-8B", revision="b968826d9c46dd6066d109eabc6255188de91218",
                  local_dir="/root/whetstone/weights/Qwen3-8B")
PY
printf '%s\n' '{"bnb_4bit_quant_type": "nf4", "bnb_4bit_compute_dtype": "bfloat16", "bnb_4bit_use_double_quant": true}' \
  > weights/Qwen3-8B/quantize.json
```

The **`quantize.json` sidecar** and the **4-bit NF4 / bf16 compute** precision are unchanged
from § 10.28–§ 10.33; a run whose provenance is not `nf4/bf16/double` is not this run.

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
  --only Qwen/Qwen3-8B \
  --runs /root/whetstone/runs \
  --checkpoints /root/whetstone/checkpoints \
  --workspace /root/whetstone/runs/torch-8b-pascal-4bit-006-workspace \
  --timeout 900 \
  --recorded-on 2026-12-30 \
  --run-id torch-8b-pascal-4bit-006 \
  --run-seed 20261230 \
  --heldout /root/whetstone/tasks/heldout/source-b.json \
  > /root/whetstone-runs-006.log 2>&1 &
```

The run directory is `/root/whetstone/runs/torch-8b-pascal-4bit-006/`. The probe writes no
checkpoint. **A killed probe is never resumed**: a restart is a fresh run id.

## The decision

When the run completes, read the ledger back:

```bash
cd /root/whetstone && .venv/bin/whetstone check-probe \
  --run /root/whetstone/runs/torch-8b-pascal-4bit-006 \
  --heldout /root/whetstone/tasks/heldout/source-b.json \
  --runtime torch --device cuda --precision bfloat16 --probe 18
```

`check-probe` exit 0 is the harness rule, not the GO. The GO is § 10.28's: at least one of the
304 draws is strict-`PASS`. A zero is a NO-GO and returns the lever to a human.

## Deletion (required by the § 10.34 waiver)

After the ledger and the finding are archived outside the droplet:

1. Copy the sealed **ledger** and the run's documents off the droplet and verify the ledger
   digest on the founder's machine.
2. **Destroy the droplet** — `doctl compute droplet delete RAG-test` — which deletes the
   **manifests**, the **donor bundles**, the **weights** and the workspace with it.
3. Confirm the droplet is gone and no snapshot or backup of it remains.

Nothing private stays on the droplet. What remains is the archived **ledger** and the committed
finding — no manifest, no donor bundle, no weight.
