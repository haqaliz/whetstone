# Operator sheet — the Qwen2.5-Coder-14B night (`torch-coder-14b-4bit-night-002`)

**Unit:** `coder-14b-night-002` · **Run id:** `torch-coder-14b-4bit-night-002` · **Seed:**
`20270101` · **Base:** `Qwen/Qwen2.5-Coder-14B-Instruct` @
`aedcc2d42b622764e023cf882b6652e646b95671` · **Host:** the § 10.35 rented DigitalOcean GPU droplet
(one 48 GB NVIDIA card) · **Amendment:** § 10.36.

**The private corpus is on the rented droplet for the duration of this measurement** under the
§ 10.34 waiver as extended by § 10.35; the droplet is destroyed after the measurement.

The night runs **after the § 10.35 GO** (`torch-coder-14b-4bit-001`, one strict `PASS` in 304
draws). The generation contract is § 10.31 (open `diff` fence, `NO_DIFF`), the repair is
§ 10.32 (apply-error repair, `R = 2`), and the sample is § 10.24's 51 private + 1 public corpus
**minus the five tasks the Linux host cannot pass the control arm on** (§ 10.36):
`donor-b-c57246c7841a`, `donor-b-cc7d3f520f1c`, `donor-b-d900ada906a3`, `donor-b-ee0841a837c9`,
`donor-a-10476d50e5e8` — **46 private + the public task = 47 tasks × `K = 16` = 752 draws**, with
the five declared dev ids and the 12-member held-out document loaded and excluded.

**Why not night-001.** `torch-coder-14b-4bit-night-001` drew its 832 draws and then refused:
the control arm found the harness broken on 5 of 51 tasks (`HarnessNotProven`); the night wrote
no ledger, dataset or checkpoint and its draws are not a result about any base. It is void.

## The sample root

The night loads one training root of symlinks — the 66 manifests minus the five excluded ids:

```bash
cd /root/whetstone/tasks/local
mkdir -p night-linux
for id in $(ls donor-a donor-b | grep '^donor-.*\.json$' | sed 's/\.json$//' | grep -v -x -e donor-b-c57246c7841a -e donor-b-cc7d3f520f1c -e donor-b-d900ada906a3 -e donor-b-ee0841a837c9 -e donor-a-10476d50e5e8); do
  d=donor-a; case "$id" in donor-b-*) d=donor-b;; esac
  ln -sf "$PWD/$d/$id.json" "night-linux/$id.json"
done
ls night-linux | wc -l   # 61 = 66 - 5
```

## The pre-warm

Copy the probe workspace's public-task environment into the night workspace, then leave the
workspace otherwise empty:

```bash
NIGHT=/root/whetstone/runs/torch-coder-14b-4bit-night-002-workspace
mkdir -p "$NIGHT/environments"
cp -a /root/whetstone/runs/torch-coder-14b-4bit-001-workspace/environments/b885fb84763091db \
  "$NIGHT/environments/"
```

## Running the night

Run with CWD at `/root/whetstone`, detached:

```bash
cd /root/whetstone && nohup .venv/bin/whetstone run --night \
  --runtime torch \
  --repair 2 \
  --supervise \
  --stall-seconds 5400 \
  --tasks /root/whetstone/tasks/local/night-linux \
  --public /root/whetstone/tasks/public/instances \
  --pool /root/whetstone/tasks/public/pool.json \
  --weights /root/whetstone/weights \
  --only Qwen/Qwen2.5-Coder-14B-Instruct \
  --runs /root/whetstone/runs \
  --checkpoints /root/whetstone/checkpoints \
  --workspace /root/whetstone/runs/torch-coder-14b-4bit-night-002-workspace \
  --timeout 900 \
  --recorded-on 2027-01-01 \
  --run-id torch-coder-14b-4bit-night-002 \
  --run-seed 20270101 \
  --heldout /root/whetstone/tasks/heldout/source-b.json \
  --dev-subset donor-b-2e149603209a \
  --dev-subset donor-b-353359e9ac6e \
  --dev-subset donor-b-3e3051c4192a \
  --dev-subset donor-b-844db07ed482 \
  --dev-subset donor-b-9dba3ea557f5
```

The environment is the § 10.35 one: `PATH=/root/.local/bin:$PATH`, the
`WHETSTONE_REPO_MIRRORS` JSON, `TORCHDYNAMO_DISABLE=1`, `TORCH_COMPILE_DISABLE=1`,
`WHETSTONE_PASCAL_SDPA` unset.

The run directory is `/root/whetstone/runs/torch-coder-14b-4bit-night-002/`; a checkpoint, when
one is written, is `/root/whetstone/checkpoints/torch-coder-14b-4bit-night-002/`. A zero-yield
night writes no checkpoint and is a legitimate outcome.

## After the night

1. `check-leakage` over the night (and the checkpoint when one exists).
2. Materialize the untrained incumbent and run `whetstone gate` (the gate runbook,
   `docs/planning/p3-promotion-gate/gate-runbook/runbook.md`, Step 2–4), with `--tasks
   /root/whetstone/tasks/local/night-linux` and the night's `--heldout` / `--public` / `--pool`.
3. If promoted: `whetstone card`, `whetstone fuse`.
4. **Destroy the droplet** — `doctl compute droplet delete <droplet>` — after archiving the
   ledger and documents.

## The night-003 re-run (§ 10.37)

Same command as above with `--run-id torch-coder-14b-4bit-night-003`, `--run-seed 20270102`,
`--recorded-on 2027-01-02`, a fresh workspace
(`/root/whetstone/runs/torch-coder-14b-4bit-night-003-workspace`) and the same
`--tasks /root/whetstone/tasks/local/night-linux` root.
