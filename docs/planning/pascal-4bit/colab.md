# Operator sheet — the free Colab T4 run (`torch-8b-pascal-4bit-005`)

**Unit:** `colab-host` · **Run id:** `torch-8b-pascal-4bit-005` · **Seed:** `20261130` ·
**Host:** Google Colab free tier, **one T4 (16 GB, `sm_75`)** · **Amendment:** § 10.33.

**The private corpus is on Google Drive for the duration of this measurement.** The 66 private
manifests and the two donor repositories travel to the founder's own Drive as a bundle, under
the explicit, dated waiver recorded in `PREREGISTRATION.md` § 10.33 (2026-11-30): the project's
`CLAUDE.md` **no data egress** default and § 10.28's "founder's own host" clause are waived for
this run id only. No third party other than Google hosts the data. The deletion step at the end
of this sheet is part of the waiver, not an optional cleanup.

The generation contract is § 10.31 (open `diff` fence, `NO_DIFF`), the repair is § 10.32
(apply-error repair, `R = 2`), and the sample is § 10.28's 18 private near-miss tasks plus the
public task, `K = 16`, **304 draws**, `--probe 18`. The 12 held-out tasks are loaded and
excluded. **GO iff at least one of the 304 draws is strict-`PASS`.** No count has been
measured here yet, and the § 3 baseline remains unspent.

## The bundle

Build one zip on the founder's machine, from the repository at the commit the run records:

```
bundle/
  colab.sh                    # the one entry point the cell calls
  whetstone.whl               # the project wheel (public code) for this commit
  PROVENANCE.json             # repo commit, base revision, torch wheel, sidecar digest,
                              # manifest count (66), run id, seed, waiver date (2026-11-30)
  quantize.json               # the § 10.28 sidecar, byte-for-byte
  tasks/local/                # the 66 private manifests, by donor and by id
  tasks/local/near-miss/      # the 30-file probe root: 18 sample + 12 held-out (excluded, not drawn)
  tasks/public/               # instances + pool.json for pallets__flask-4045
  tasks/heldout/source-b.json # the committed held-out document
  donors/contig.bundle        # git bundle of the private donor repository
  donors/belay.bundle         # git bundle of the private donor repository
  donors/flask.git.bundle     # public Flask mirror; not part of the private egress
```

The two donor bundles are made with `git bundle create donors/<name>.bundle --all` from each
private checkout. The Flask mirror is public and is bundled only so the session needs no
network beyond the wheel index. `quantize.json` is exactly:

```json
{"bnb_4bit_quant_type": "nf4", "bnb_4bit_compute_dtype": "bfloat16", "bnb_4bit_use_double_quant": true}
```

`colab.sh` unpacks the donor bundles into `/content/donors`, writes the `WHETSTONE_REPO_MIRRORS`
mapping, installs the bundled `whetstone.whl` and the pinned `torch 2.14.1` `cu126` wheel with
the 4-bit loader dependencies, downloads the base
at `b968826d9c46dd6066d109eabc6255188de91218` into local `/content/weights/Qwen3-8B`, copies
`quantize.json` beside it, and runs the probe below with `--runs` on Drive. Nothing it writes
locally is state: every local path is rebuilt on the next session. The local workspace is
scratch, so `colab.sh` clears it before invoking the door; the Drive run directory is never
cleared.

## The cell (the exact entry point)

```python
from google.colab import drive
drive.mount('/content/drive')

!mkdir -p /content/whetstone
!cp "/content/drive/MyDrive/whetstone-bundle/torch-8b-pascal-4bit-005.zip" /content/
!unzip -q /content/torch-8b-pascal-4bit-005.zip -d /content/whetstone
!bash /content/whetstone/bundle/colab.sh
```

The run directory is
`MyDrive/whetstone-runs/torch-8b-pascal-4bit-005/` — `--runs /content/drive/MyDrive/whetstone-runs`
plus the run id. The ledger, the transcripts and the run's documents are the only things that
live there. The workspace, the donor checkouts and the weights are local and disposable.

The probe `colab.sh` runs:

```bash
whetstone run --night \
  --probe 18 \
  --runtime torch \
  --repair 2 \
  --supervise \
  --stall-seconds 5400 \
  --tasks /content/whetstone/bundle/tasks/local/near-miss \
  --public /content/whetstone/bundle/tasks/public/instances \
  --pool /content/whetstone/bundle/tasks/public/pool.json \
  --weights /content/weights \
  --only Qwen/Qwen3-8B \
  --runs /content/drive/MyDrive/whetstone-runs \
  --checkpoints /content/checkpoints \
  --workspace /content/whetstone-run-workspace \
  --timeout 900 \
  --recorded-on 2026-11-30 \
  --run-id torch-8b-pascal-4bit-005 \
  --run-seed 20261130 \
  --heldout /content/whetstone/bundle/tasks/heldout/source-b.json
```

`WHETSTONE_PASCAL_SDPA` is **unset**: `sm_75` has memory-efficient SDPA, so the § 10.29 shim is
not imported. The loader keeps its single-GPU path; the § 10.30 layer range needs three cards.

## Resume

A free session ends at **~12 h**. If the session stops at the time limit, **re-run the same
cell**: `colab.sh` remounts Drive, rebuilds the local workspace, and resumes
`torch-8b-pascal-4bit-005` from the run directory on Drive. The run id, the seed and the drive
path are unchanged. A session boundary is a scheduled stop, not a failed run; a run stopped by
an actual error is not resumed under this id.

The expected rate on this card gives **~30–40 draws per session**, so the 304 draws need
**~9 sessions**. That is a scheduling estimate for the operator, not a change to the sample or
the GO.

## The decision

When the run completes, archive the ledger and read it back:

```bash
whetstone check-probe \
  --run "/content/drive/MyDrive/whetstone-runs/torch-8b-pascal-4bit-005" \
  --heldout /content/whetstone/bundle/tasks/heldout/source-b.json \
  --runtime torch --device cuda --precision bfloat16 --probe 18
```

`check-probe` exit 0 is the harness rule, not the GO. The GO is § 10.28's: at least one of the
304 draws is strict-`PASS`. A zero is a NO-GO and returns the lever to a human.

## Deletion (required by the § 10.33 waiver)

After the ledger and the finding are archived outside Drive:

1. Copy the sealed ledger and the run's documents out of
   `MyDrive/whetstone-runs/torch-8b-pascal-4bit-005/` and verify the ledger digest.
2. **Delete** the Drive run directory and the bundle zip; delete the **manifests** and the
   **donor bundles** from Drive, and the fetched **weights** wherever they were staged.
3. Delete the same from the Colab session: `/content/whetstone`, `/content/donors`,
   `/content/weights`, `/content/whetstone-run-workspace`, and the downloaded zip.
4. Empty the Drive trash so the deleted objects are not retained there.

Nothing private stays on Drive. What remains is the archived **ledger** and the committed
finding — no manifest, no donor bundle, no weight.
