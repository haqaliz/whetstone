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

Build one zip on the founder's machine:

```
bundle/
  colab.sh                      # the one entry point the cell calls
  COLAB-STEPS.md                # the same steps a reader can follow in Colab
  tasks/donor-a/, tasks/donor-b/  # the 66 private manifests; each repo_url already points at
                                  # /content/whetstone-donors/<donor>
  donors/contig.bundle          # `git bundle create … --all` of the private donor checkout
  donors/belay.bundle           # the same for the second donor
  weights/provenance.json       # the 8B-only weights provenance (15 recorded files)
  weights/quantize.json         # the § 10.28 sidecar, byte-for-byte
```

The **public** repository — the code, `tasks/public/` and `tasks/heldout/source-b.json` — is
cloned from GitHub at the recorded commit by `colab.sh`; it is not in the zip. The 16 GB base is
fetched per session from Hugging Face at `b968826d9c46dd6066d109eabc6255188de91218`. The Flask
mirror is public and is cloned from GitHub in the session, outside the private egress. Nothing
private is committed; the zip lives on the founder's Drive only for the duration.

`colab.sh` clones the repository at `b7898b1` (the § 10.32 commit), installs `torch 2.14.1`
`cu126` and the 4-bit loader dependencies with `uv`, downloads the base into
`/content/whetstone/weights/Qwen3-8B`, copies `provenance.json` and `quantize.json` beside it,
clones both donors from the bundles into `/content/whetstone-donors`, copies the 66 manifests into
`tasks/local/`, rebuilds the 30-link near-miss root (18 sample + 12 held-out, excluded at the
door), clones the public Flask mirror, symlinks `runs` to Drive, and runs the probe. Every local
path is rebuilt on the next session; the Drive run directory is never cleared.

## The cell (the exact entry point)

```python
from google.colab import drive
drive.mount('/content/drive')
!cp /content/drive/MyDrive/whetstone-colab-bundle.zip /content/
!unzip -q /content/whetstone-colab-bundle.zip -d /content/
!bash /content/bundle/colab.sh
```

The run directory is
`MyDrive/whetstone-runs/torch-8b-pascal-4bit-005/` — `--runs` is the Drive directory and the run
id is the folder. The ledger, the transcripts and the run's documents are the only things that
live there. The workspace, the donor checkouts and the weights are local and disposable. About
30–40 draws fit in a 12-hour session; the same cell re-run resumes from Drive.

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
3. Delete the same from the Colab session: `/content/whetstone`,
   `/content/whetstone-donors`, `/content/workspace-torch-8b-pascal-4bit-005`,
   `/content/bundle`, and the downloaded zip.
4. Empty the Drive trash so the deleted objects are not retained there.

Nothing private stays on Drive. What remains is the archived **ledger** and the committed
finding — no manifest, no donor bundle, no weight.
