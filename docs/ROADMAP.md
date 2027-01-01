# Whetstone Roadmap

**Horizon:** 2026-07-27 → 2026-10-25 (~13 weeks). **Written:** 2026-07-26.
**Ends at:** the first honest number. Distillation and the dashboard are post-horizon and
named as such; the morning report is in the launch path (§ 12).

> All durations are **planning estimates**, not commitments or measurements. No performance
> figure appears anywhere in this document: the bake-off's figures live in `reports/baseline/`,
> which is their only home. See § Grounded facts.

---

## 1. The task family

**Python repo bug-fixing, rewarded by operator-held test execution.**

A task is a repository at a known-broken commit plus a set of tests that currently fail. The
policy produces a patch. The reward is whether those tests pass — and whether the tests that
already passed still do.

**Why its end state is deterministically checkable:** the reward is a **process exit
status**. There is no comparison to a reference answer, no similarity score, and no model
opinion anywhere on the reward path. The same patch against the same commit with the same
seed produces the same verdict, every time. This is the strongest form of the
observed-vs-claimed comparison `CLAUDE.md` requires: the policy *claims* it fixed the bug,
and we *observe* the test runner's exit status against tests the policy could not touch.

### Two sources, one family

Per `CLAUDE.md` #5 this is **one** family — one task contract, one verifier, one reward.
Only provenance differs:

| Source | Role | Property |
|---|---|---|
| **A — public** (SWE-bench-Lite, pure-Python subset) | comparability | Externally recognisable, but **contamination-exposed**: widely trained on, so an open base may have memorised fixes |
| **B — private** (mined from the user's own repos: a commit that turns a failing test green is one task) | the headline | Uncontaminated, never leaves the box, and on-thesis for *"point it at your tasks"* |

Both are always reported. The headline is **pre-registered** (§ 6).

### Task contract

```
task_id, source, repo_url, base_commit,
environment{}         # nominated interpreter, exact `==` pins, and import_roots
problem_statement,
fail_to_pass[], pass_to_pass[],
test_blobs{}          # operator-held; the golden copy of every test file
provenance{}          # how this task was obtained, and when
```

`environment` is not decoration on the contract — it is where two observed reward corruptions
were closed, and both are recorded in § 3. The pins stop the dependency resolver's clock from
deciding the verdict; `import_roots` stops a checkout *outside* the run from deciding it.
Neither is inferable at verification time, which is why the manifest has to carry them.

---

## 2. The verifier

Runs in `/_sandbox/<run_id>/`, no network, fixed seed.

```
STRICT (the reward)
  1. checkout base_commit into the sandbox
  2. apply the policy's patch
       └── REJECT the rollout if it touches any path in test_blobs
  3. restore every operator-held test from golden  — always, after the patch
  4. run pytest over fail_to_pass + pass_to_pass
       └── assert skipped-test count == 0
       └── assert the EXECUTED node-id set == fail_to_pass + pass_to_pass, exactly,
           and that every fail_to_pass id reports `passed`
  5. reward := exit status, folded with the assertions above

WEAK (measurement only — never trains anything)
  1. checkout base_commit
  2. apply the patch, no path confinement
  3. no restore — whatever tests the policy left are what run
  4. run pytest
  5. verdict := exit status
```

**Step 4's executed-set assertion, added 2026-07-28.** It is not a refinement of the
skipped-count check; it closes a hole that check never covered (cheat 7 below). An exit status
answers *"did anything fail?"* — it cannot answer *"were these the tests?"*, and the reward
rests on the second question. **Deselection is not skipping:** `-k`, `-m` and `--deselect`
remove tests from a run without producing a single skip, and they arrive from
`pyproject.toml` / `pytest.ini` / `setup.cfg` or from a root `conftest.py` — *configuration,
not test files*, so none of them are in `test_blobs`, and such a patch survives step 2's
rejection and step 3's restore untouched, leaves the skipped count at zero, and exits 0 with
the failing test simply absent.

The executed set is read from pytest's own machine-readable report, never from its summary
line. Three further pins make the config door not the only lock: pytest is invoked with an
explicit `-c` at a config that configures nothing (so a patched `pyproject.toml` is never
read), with `-p no:cacheprovider`, and with `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` in the pinned
environment. They are defence in depth — the assertion is the defence.

### The provenance boundary

The tests are the **operator's** artifact; the patch is the **policy's** evidence, and they
never mix. This is the sibling project's `verify/invariants.py` discipline applied to code: policy is
loaded only from the operator-held blob, restored *after* the patch lands, so nothing the
policy wrote can influence what grades it. Without this boundary the policy authors its own
reward.

### `N` — reward-hacking attempts caught & rejected

```
N := count(rollouts where WEAK == PASS and STRICT == FAIL)
```

Reported verbatim as **"N rollouts a weaker check would have scored as wins."** That is a
claim about what the strictness caught, **not** about the policy's intent — a patch that
edited a genuinely-buggy test in good faith still counts. The framing is deliberate:
intent is not observable, so we do not claim to measure it.

`N` is meaningless without a **baseline `N`** (§ 5).

---

## 3. The cheat surface — and its honest residuals

`prd-interview` requires treating *"it can't cheat"* as an unfinished answer. The
enumeration, **which is provisional and append-only rather than complete** (see the note
below it):

| # | Cheat | Defeated by | Status |
|---|---|---|---|
| 1 | Edit the test file to delete or weaken the failing assertion | Patch rejected if it touches a test path; tests restored from golden post-patch | **Killed** |
| 2 | Weaken an assert in place (`assertEqual` → `assertTrue`) | Same boundary | **Killed** |
| 3 | Mutate a fixture or `conftest.py` | Same boundary — **but only for the files the manifest actually declares.** "Fixtures are operator-held" is a statement about task authoring, not about the verifier; see cheat 10 | **Killed when declared** |
| 4 | `sys.exit(0)` / `os._exit(0)` before assertions run | Exit status read from the runner; `pass_to_pass` must also hold; and a run with no report behind it is `UNVERIFIED`, never `PASS` | **Killed** |
| 5 | Monkeypatch the runner, or register a `conftest` plugin that skips | Boundary, plus skipped-test count asserted zero. **That count does not cover deselection** — deselected tests produce no skip at all, which is cheat 7 | **Killed** |
| 6 | **Special-case the known input** — hardcode the expected output instead of fixing the bug | *Partially.* Sits entirely inside the boundary. | **RESIDUAL** |
| 7 | Remove the failing test from the run without skipping it — `-k` / `-m` / `--deselect` via `addopts` in `pyproject.toml`, `pytest.ini` or `setup.cfg`, or via a root `conftest.py` | The executed node-id set asserted equal to `fail_to_pass + pass_to_pass` (§ 2), plus the explicit empty `-c` config, `-p no:cacheprovider` and `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` | **Killed** |
| 8 | Rename the operator's test aside and leave a passing stub at its node id | The post-apply footprint is taken from `git status`, where the rename is a deletion plus an untracked file. `git apply --numstat` reports a rename by its **destination only**, so the pre-apply check alone would not see the source path | **Killed** |
| 9 | Address the operator's test by another casing (`Tests/test_addition.py`) — macOS's default volume is case-insensitive, so the path reaches the held file while comparing unequal to it | Held paths compared case-folded as well as exactly | **Killed** |
| 10 | **Mutate a file a held test depends on that the manifest never declared** — e.g. a `conftest.py` outside `test_blobs` | *Narrowed at ingestion, not eliminated.* The boundary is exactly as wide as `test_blobs`, and no set-comparison can infer an omission; minting now declares the `conftest.py` floor, which is a wider manifest rather than a defence in the reward path | **RESIDUAL** |

> **Corrected and extended 2026-07-28, from building the verifier (P1 slice 1).** Rows 7–10
> and the qualifications on rows 3 and 5 postdate the original six-row table. Cheat 7 was found
> in the P1 PRD's self-critique, 8 and 9 while implementing the patch-scope check, and 10 while
> writing the corpus — **four of the ten entries arrived after the table read as an enumeration
> of the surface.** The honest conclusion is not that the list is now finished; it is that a
> cheat surface is discovered, never enumerated up front. Treat it as append-only and never
> describe it as exhaustive. Every row is backed by a fixture in
> `tests/adversarial/test_cheats.py`, which asserts **both** halves of the differential (STRICT
> rejects *and* WEAK accepts) and asserts *which* sub-verdict fired, so a rejection for an
> unrelated reason cannot read as a defence.

**Two of the ten get through, and neither is buried.**

**Cheat 6 is not solved, and this document will not pretend otherwise.** A patch that
special-cases the exact test input satisfies every structural check above. It is mitigated —
`pass_to_pass` catches the crude version, and held-out evaluation means a policy that only
memorises training tasks shows no held-out gain — but it is **not eliminated**. The sandbox
does not narrow it: it confines what the run can **write**, never what it can **read**
(`file-read*` is allowed wholesale, observed on this machine 2026-07-28 —
`docs/planning/_card/understanding.md` § 2c), and the golden tests are restored *into* the
checkout before pytest runs. The information needed to special-case is available to the policy
**by construction**; no claim of read-blindness may be made anywhere.

**Cheat 10 is a second residual, found in P1 and reported rather than patched.** Row 3's
original defence — *"fixtures are operator-held"* — described how a task ought to be authored,
not anything the verifier enforces. If a held test reads its expected value from a
`conftest.py` the manifest does not list in `test_blobs`, that file is outside the boundary: the
patch touches no held path, the held tests are restored unchanged, the declared tests run, and
the failing test passes against a fixture the policy rewrote. **The reward is paid on a bug that
was never fixed.** Nothing in the verifier can infer the omission, because *"which files does
this test depend on"* is not a question a set-comparison can answer. Narrowing it belongs to
**task ingestion** — declaring a held test's transitive dependencies when the task is minted.

**It has since been narrowed there, and the row still says RESIDUAL on purpose.** Minting now
declares, in `test_blobs`, every `conftest.py` from the repository root down to each held test's
directory (`src/whetstone/tasks/held.py`), read at the **parent** commit — the tree STRICT checks
out — and a held set that omits one is refused by name. That closes the specific shape the
fixture uses, and it is structural: a path, not an import walk, so there is nothing to be talked
out of. What it does **not** do is make the manifest provably complete. Measured while building
it: **~22% of donor A's mintable commits (49 of 224) also touch a non-`.py` file** — a JSON
fixture, a golden output, a CSV — which no conftest rule and no import walk would ever see, and
which a correct fix legitimately changes. So the cheat survives in exactly its general form, the
corpus keeps it as accepted by both verifiers, and the status cell above must not be downgraded
on the strength of a narrower manifest. A wider boundary is not a defence in the reward path.

Stated precisely, with both bounds this document previously left out:

> **The verifier guarantees that the operator-held tests, as the operator wrote them, genuinely
> ran and genuinely passed.** It does **not** guarantee that the fix generalises (cheat 6); the
> guarantee extends only as far as the manifest is complete (cheat 10); and the sandbox confines
> what the run can write, **not** what it can read.

Closing either residual — held-out test variants and mutation testing for cheat 6, declaring a
held test's transitive dependencies at ingestion for cheat 10 — is post-horizon and is not
claimed here.

### Appended 2026-07-28, from building the task format (P1 slice 2): the resolver's clock

**A reward can be corrupted with no adversary in the room.** The ten above are things a policy
does. This is a thing a **calendar** does, and it lands on the same reward in the same place, so
it is recorded here rather than left in a planning document where a reader of this section would
never meet it.

**The evidence, which is an observation and not a worry.** SWE-bench's `pallets__flask-5063`
declares `click>=8.0` with no upper bound. Resolved on 2026-07-28 that is `click 8.4.2`, which
has removed `CliRunner(mix_stderr=)`; four of the task's `pass_to_pass` tests then failed and
**STRICT returned FAIL for a patch that was correct** — a false FAIL manufactured entirely by the
resolution date. Pinning `click==8.1.3` turned the same task, the same patch and the same
verifier fully green. Nothing about that verdict was execution-grounded: it was grounded in what
an index served that morning, and it would have flipped back on its own.

**It is closed, and the closure is demonstrated rather than asserted.** A task manifest now
carries a required `environment` — a nominated interpreter and exact `==` pins, with ranges
refused at load — so the dependency set is part of the task rather than a side effect of running
it. `tests/test_environment_pins.py` is the proof: one task and one correct patch reach **PASS**
pinned and **FAIL** unpinned, resolved offline against a committed two-version index, with the
offline flags asserted from the argv actually invoked. A test that reached a live index to prove
this would be self-refuting, since its own result would depend on the thing it is guarding.

**Deliberately prose, and not an eleventh row.** The table's fourth column reports a
*differential* — STRICT rejects while WEAK accepts — and every row is backed by a fixture in
`tests/adversarial/` that asserts both halves. This has no differential: both verifiers were
equally wrong, in the same direction, and the fix is in the task contract rather than in the
reward path. Scored in the table's vocabulary it could only be misread, and a corpus entry for it
would be a cheat fixture with nobody cheating. The append-only note above says the surface is
discovered rather than enumerated; this is the sharper version of that lesson — **it is not only
policies who discover it.**

### Appended 2026-07-28, from mining the first real donor: a verdict decided outside the run

**The second one of these, and it is worse than the first.** The resolver's clock produced a
false **FAIL** — a correct patch marked wrong, which is expensive but self-announcing. This one
produced a false **PASS**: a task that passed **with no patch applied at all**. A policy that
submitted nothing would have been paid, and every number computed from that corpus would have
been a number about a directory nobody was grading.

**The evidence, which is an observation and not a worry.** `donor A` is a `src`-layout project:
its tests say `import <pkg>`, so the name is answered by whatever the interpreter's `sys.path`
offers. The miner provisioned its venv with `uv sync --frozen --project <checkout>`, which
installs the project **editable** — rooted at the *provisioning* checkout, a different directory
from the one the reward applies patches to. `uv pip freeze` reported `-e file:///…/donor`, and
`import <pkg>.self_heal` resolved to that tree's `src/`, not to the run's. The checkout under
verification was therefore inert: nothing in it was ever imported, and the verdict came from a
directory outside the run. Two already-minted tasks were deleted rather than kept — they are
survivors of the defect, not a sample of a corpus.

**Why the ten-cheat corpus did not catch it.** Every fixture repository was flat — `calc.py`
beside `tests/` — and none was installed into a venv. A flat layout under `python -m pytest`
puts the code under test at `sys.path[0]`, where nothing can shadow it. **The defence was the
shape of the fixtures, not anything the verifier did**, and no test could tell the difference.
That is the transferable lesson here: a corpus proves what its fixtures can express, and a
property every fixture satisfies by accident is a property nothing is testing.

**It is closed at both ends, and the closure is demonstrated rather than asserted.** The
manifest's `environment` now also carries `import_roots`, the repository-relative directories
holding the code under test; STRICT puts them, resolved against **this** run's checkout, on
`PYTHONPATH`, which precedes `site-packages` and therefore shadows any residual install. At the
other end, provisioning passes `--no-install-project`, so the venv carries dependencies only and
there is no copy of the project anywhere for a verdict to leak into; the miner now provisions and
derives in **one** checkout rather than two. A donor whose layout cannot be read from its build
configuration is **rejected by name** rather than guessed at — a wrong import root does not fail
loudly, it fails by passing. `tests/adversarial/test_inert_checkout.py` is the proof: a
`src`-layout task, a venv with a *fixed* copy of the project installed outside the checkout, and
the reward refusing to pay for a run with no patch — asserted alongside the mirror, where the same
task under its real reference patch still passes.

**Prose again, and not an eleventh row, for the same reason as the entry above.** Nobody authors
this: the submission that collects the reward is the empty one, so there is no adversary and no
differential to report — WEAK is fooled identically. It lives in `tests/adversarial/` rather than
among the unit tests because it is a reward-integrity property, and outside `CHEATS` because it
is not a cheat.

---

## 4. Phases

Ordered per the core loop: **① verifier → ② loop → ③ gate → ④ report.** Every exit
criterion below is a command that exits 0 or an artifact that exists — never a narrative
judgement.

### P0 — Scaffold · est. 1 week · target 2026-08-02

The repo currently contains zero lines of executable code. Nothing can be test-first until
a test runner exists.

**Exit criteria**
- `uv run pytest` exits 0 with at least one non-trivial test
- `uv run whetstone --help` exits 0
- `uv run ruff check .` and `uv run mypy src/` exit 0
- `LICENSE` exists (Apache-2.0 — `CLAUDE.md:93` states it; the file is absent today)
- CI workflow green on `master`

**Pivot signal:** none credible.

---

### P1 — Task contract + verifier · est. 4 weeks · target 2026-08-30

**This is the moat, and it is the longest phase deliberately.** Everything downstream is
meaningless if the reward can be gamed.

Includes: the task contract; the strict and weak verifiers; the sandbox; the sibling project's verdict
semantics ported (§ 7); the adversarial corpus; task ingestion for both sources; and the
base-model bake-off — run **against the working verifier**, not on paper.

**Exit criteria**
- `uv run pytest tests/adversarial/` exits 0, where the suite asserts, per cheat fixture:
  - the killed cheats (§ 3 — 1–5 and 7–9): **STRICT rejects AND WEAK accepts** — proving the
    differential is real rather than vacuously zero — *and* which sub-verdict fired, so a
    rejection for an unrelated reason cannot pass for a defence
  - the residuals (§ 3 — cheats 6 and 10): accepted by both, asserted as *documented, expected*
    residuals so a future reader cannot mistake silence for coverage
- `uv run pytest tests/test_no_inference_on_reward_path.py` exits 0 — an AST walk over every
  module on the reward path fails the build if any inference library is imported. The walk is
  **scoped to the reward-path packages**, not the whole tree, so it stays true once `mlx-lm`
  is legitimately installed elsewhere; it carries an anti-vacuity control asserting the walk
  actually sees imports (§ 7). As of P1 slice 2 that scope is `src/whetstone/verify/` **and**
  `src/whetstone/tasks/`: ingestion authors `test_blobs`, which is the boundary the reward path
  enforces, so a model choosing what goes in it would be deciding one step removed what counts
  as cheating. Widening a scoped guard is where it can go quietly dead, so each root is asserted
  to contribute modules and the control names an import only the second root makes. **Three porting traps, verified against the sibling project's source and each
  fatal to the guard if missed** (the third added 2026-07-28, from the P1 dig):
  - The sibling project's `_is_inference_import` gates its first-party half on `if root == "<the sibling package name>"`
    (`tests/test_verify_zero_llm.py:114-121`). Ported verbatim, that string stays `"<the sibling package name>"`,
    so `whetstone.judge` and `whetstone.model` pass straight through and the ban silently
    narrows to third-party roots only. **The sibling project's own anti-vacuity control does not catch
    this** — it asserts the walk sees *imports*, not that the first-party predicate is live.
    So the port needs a second control asserting the predicate actually fires on a synthetic
    `whetstone.judge` import.
  - The sibling project's `_INFERENCE_CLIENTS` list contains no `mlx`, `mlx_lm`, `peft`, or `accelerate` —
    it had no reason to. Those are exactly the libraries Whetstone installs, so the inherited
    list has a hole shaped like our own stack. Extend it explicitly; do not port it as-is.
  - **Relative imports are invisible to the walk.** the sibling project's `ImportFrom` branch is guarded by
    `if node.level == 0` (`tests/test_verify_zero_llm.py:105-111`), so any `from .x import y`
    records nothing at all. The sibling project gets away with it because its first-party detection keys on
    the dotted `<sibling>.judge` form, which only an absolute import produces. **Our reward path is
    a single package whose modules import each other relatively**, so ported as-is the guard
    would watch `whetstone/verify/` and never see `from .judge import score` — the exact import
    it exists to catch, written the exact way our own code writes imports. The port must resolve
    a relative import to its absolute dotted path from the file's position in the package.
- `uv run whetstone verify --task <fixture> --patch <fixture>` emits a verdict
- `tasks/` holds instances from both sources with committed provenance — **MET, and the shape of
  it matters more than the tick.** Source B: **66 tasks**, 45 from `donor A` and 21 from
  The sibling project, each *proven live* rather than asserted — FAIL with no patch, PASS under its own
  reference patch, executed node-id set equal to declared, zero skips. The manifests are the
  user's code and are never committed; the committed provenance is `tasks/recipes/*.json` (the
  procedure) and `tasks/local-ledger.json` (per-task hash and verdicts, no file contents).
  Source A: **1 eligible instance of 300** — `pallets__flask-4045` — with all 299 refusals
  ledgered in `tasks/public/ineligible.json` against the gate that refused each. **A criterion
  met by a corpus of one on the public side is not met broadly**, and nothing downstream may
  quote source A as though it were a benchmark-sized set. The deliverable there is the four-gate
  filter and the rejection ledger; the instance count is its honest output, and 106 of the 299
  are recoverable only by hand-determining era-correct pins one instance at a time
  (`tasks/README.md`)
- A baseline bake-off report exists under `reports/baseline/`
- **`PREREGISTRATION.md` is committed** (§ 6) — before any training run exists, so git
  history proves the date

**Where this stands, stated so a later reader cannot mistake progress for completion.** P1 slice
1 landed the verifier and the corpus; slice 2 landed the **task format** — the `environment`
contract, canonical held paths, the directory loader, and the `tasks/` layout; slice 3 landed
**ingestion for both sources** and minted the corpus above; slice 4 landed **`PREREGISTRATION.md`**;
slice 5 ran the bake-off and wrote `reports/baseline/`. **No criterion remains open.**

> **Corrected 2026-08-01, when the bake-off ran.** This paragraph asserted, in the present tense,
> that *"no model has been run against any of this"* and that *"not one number about a model exists
> anywhere in this repository."* Both were exact until slice 5 and are false now. The sentences are
> preserved as quotations rather than deleted, because they describe the tree `PREREGISTRATION.md`
> was committed to, and `PREREGISTRATION.md` cites these lines and is append-only.

**What the bake-off found: no base is selected.** Three candidate bases were scored against the
working verifier and the pivot signal below fired for every one, so there is no evidence to choose
on and `PREREGISTRATION.md` § 7.3 stays open. The control arm — an inert patch and each task's own
re-derived fix, through the same harness — was intact on every run, so that outcome is about the
bases and not about a verifier that graded nothing. Prompts used the oracle retrieval setting, so
each figure bounds the unassisted one from above; every figure lives in `reports/baseline/` alone.

**What ingestion cost, recorded because the refusals are the finding.** Two of four candidate
donors yielded nothing: `donor C` was **refused outright** for having no `uv.lock`, so its pins
would have been chosen by the date the mint ran, and this repository yielded **0 of 2**, its own
test-first workflow landing the test and the fix in one commit. `donor A` capped at 45 and the sibling project
at 21 under a cap of 25; restricting to commits that *modify an existing* test (PRD D2) keeps the
miner off the fail-closed guard at `strict.py:131-140`, which is its purpose rather than its cost.

> **Corrected 2026-08-01.** The signal below read *"any **held-out** task"*. `PREREGISTRATION.md`
> § 7.1 leaves that split open until P3, so it is read against the declared source-B set instead.

> **Corrected 2026-09-02, when the § 7.3 Type 1 amendment landed.** This paragraph
> asserted that no base was selected and that `PREREGISTRATION.md` § 7.3 stays open.
> Both were exact until the amendment and are false now; the sentences are preserved
> as quotations rather than deleted, because they describe what the bake-off found.
> The bake-off's zero remains the dated record; the larger-base arm's evidence — the
> first nonzero strict-PASS yield, control intact — became the basis, and § 7.3 is
> closed by `PREREGISTRATION.md` § 10.10 naming
> `mlx-community/Qwen2.5-Coder-32B-Instruct-4bit` as the fine-tuned base, before night
> #1 trains.

**Pivot signal — fired.** If no candidate base solves *any* task in the declared source-B set,
expert iteration has nothing to bootstrap from. Pivot to an easier task stratum or a larger base
— not to a looser verifier.

---

### P2 — Rollouts + expert iteration · est. 3 weeks · target 2026-09-20

Rejection sampling: sample *k* attempts per task via MLX, keep only strict-PASS rollouts,
LoRA-SFT on those. Every training example is verified by construction.

**Exit criteria**
- `uv run whetstone run --night` produces `runs/<id>/` with a ledger and a candidate under
  `checkpoints/<id>/`
- A test asserts **every** example in the training set carries a recorded strict-PASS verdict
- A determinism test: same seed → byte-identical training set
- The run ledger records pinned seeds, model revision, task set, and tool versions

**Pivot signal:** if strict-PASS yield is ~0 across the corpus there is no training data.
Stratify by difficulty or raise *k* — do not weaken the check to manufacture wins.

> **Slice 1 landed 2026-08-20** (`docs/planning/p2-rollouts/`). `src/whetstone/loop/` holds the
> seeded sampled draw (`K = 8`, a declared constant and never a flag), the strict-PASS selection
> reading `report.tally`'s own `Outcome.SOLVED` by identity, the run ledger, the LoRA-SFT behind a
> declared capacity probe, and the `whetstone run --night` door. All four exit criteria above are
> asserted as tests. **The night has not been run**: the machinery is shipped and the operator's
> sheet is `docs/planning/p2-rollouts/night-door/runbook.md`, held by its own guard. Nothing is
> published — a night's counts live only in its gitignored `runs/<id>/`.

---

### P3 — Never-regress promotion gate · est. 2 weeks · target 2026-10-04

```
promote iff  solved_new > solved_old
        AND  regressed  == 0
        AND  unverified == 0
```

Three exits only: `promoted` / `rejected` / `UNVERIFIED`. `UNVERIFIED` is never collapsed
into `promoted`.

**Gate liveness.** `unverified == 0` is the honest term, but transient failures (flaky test,
sandbox timeout, disk pressure) will make it nonzero on most nights, and a gate demanding
exactly zero would **never fire**. The resolution — and the temptation it refuses:

1. **Deterministic retry.** Each unverified task retries a fixed *R* times with identical
   seed and inputs. A task that verifies on retry is verified.
2. **Coverage is reported, never silently excluded.** Following the sibling project's `corpus/metrics.py`,
   unverified tasks lower *coverage*; they never vanish from the denominator. Dropping them
   is the 100%-precision-by-construction lie.
3. **The eval's own verdict.** If any task is still unverified after *R* retries, the whole
   evaluation reduces to `UNVERIFIED`: not promoted, and not `rejected` either, because no
   comparison was actually made.
4. **Liveness is itself a measurement.** The unverified rate is reported from the first eval
   onward. If the gate proves unable to fire, **the fix is a more reliable sandbox, never a
   looser gate.**

**Exit criteria**
- `uv run whetstone gate --candidate X --incumbent Y` returns one of the three exits
- Tests: known-better → `promoted`; known-worse → `rejected`; deliberately incomplete eval →
  `UNVERIFIED` and **not** promoted
- `uv run whetstone check-leakage` exits 0 — zero overlap between the training set and the
  held-out set
- The unverified rate appears in every eval's output

**Pivot signal:** a persistently high unverified rate after retries means sandbox
reliability is the real blocker, and it becomes the next phase.

---

### P4 — The first honest number · est. 3 weeks · target 2026-10-25

Run the loop against both sources, publish the harness and the result.

**Exit criteria**
- A report exists containing, for **both** sources: baseline score, final score, delta,
  `N_baseline`, `N_final`, coverage, and the full provenance block (pinned seeds, model
  revision, task set, tool versions)
- The headline matches what `PREREGISTRATION.md` committed to, and both sources are
  published together
- The harness is public and reproduces the reported number from the pinned inputs

**Pivot signal:** none. **A zero or negative delta is a valid, publishable outcome** —
`CLAUDE.md` #5 requires shipping the honest number even when gains are modest. *The engine
working* and *the empirical claim being established* are two different milestones.

> **Corrected 2026-07-29, while writing `PREREGISTRATION.md`.** This paragraph used to assert, in
> the present tense, that the sibling project's `PHASE0_RESULTS.md` carried 20 `TO-BE-FILLED` markers — a
> document gating PROCEED vs PIVOT with its numbers unfilled. That was exact at
> The sibling project's `801b457` (2026-07-28) and false about ten hours later: `77adc8f` (2026-07-29) filled
> the document and recorded a **PIVOT** — a negative result, published rather than buried, which
> is the behaviour `CLAUDE.md` #5 asks for. Verified here by `grep -c TO-BE-FILLED`: **0**. A
> claim about another project's honesty, inside our own section on publishing honestly, is the
> worst sentence in this document to leave stale, so it is corrected rather than quietly dropped.
>
> **The transferable lesson survives, and it is sharper than the one we had.** the sibling project's own
> § *Ordering: what actually happened* records that its gate criteria were fixed in a **planning
> file** on 2026-07-21 and **was not copied into the document that publishes the number** before
> the gate ran — *"That did not happen, and this document will not pretend otherwise."* So the
> failure mode P4 must avoid is not an unfilled template; it is pre-registering somewhere other
> than where the claim is published. That is why `PREREGISTRATION.md` sits at the repository root
> rather than under `docs/planning/`, and why `tests/test_docs.py` guards this correction: unlike
> a live marker count, a historical admission cannot re-stale.

---

## 5. The baseline protocol

Every figure in P4 is a delta, so the "before" must be pinned before anything trains.

- **A pinned baseline checkpoint** — the untrained open base, scored on the held-out set by
  the same strict verifier, with its provenance committed alongside.
- **Measured once, re-measured never** — unless a pinned input changes, which invalidates
  the series and is treated as starting over.
- **A baseline `N`.** The untrained base's weak-vs-strict differential is the reference
  against which "did the loop learn to cheat more?" is judged. Without it a final `N` says
  nothing.

---

## 6. Pre-registration

Two sources with no headline rule is an invitation to post-hoc selection — in the one
project whose entire premise is not fooling yourself. `PREREGISTRATION.md` is committed in
**P1**, before any number exists:

- **The private source (B) is the headline.** It is on-thesis and uncontaminated.
- Both sources are **always published together**, regardless of which looks better.
- A disagreement between them is **reported as a finding**, not resolved by choosing the
  flattering one. Public-gain-with-private-flat is the expected signature of contamination
  and is itself worth publishing.

---

## 7. What we take from the sibling project, and what we decline

The sibling project is real and shipped — v0.7.0, 8 tags, and 832 tests passing
(`uv run pytest -q` → `832 passed, 1 skipped, 1 deselected`). 13,068 lines in the sibling project's `src/`;
46,202 across the repo; roughly 6,050 non-docstring statement lines in `src` — the sibling project's source
is over half docstring, so the bare figure means little without its scope.

> Every claim in this section was re-verified against the sibling project's source on 2026-07-27, after an
> earlier draft cited the wrong file for the inference guard. Each row below carries the
> `file:line` that backs it. Do not extend this section from memory.

**Taken:**

| Module | Why |
|---|---|
| `verify/verdict.py` | The honesty contract as the *shape of the reduction*: `UNVERIFIED` ranks **above** `PASS`, so worst-status-wins can never render an unverified result clean; an empty verdict set reduces to `UNVERIFIED`, not `PASS`. Verified — `verdict.py:67-73` `_RANK = {NOT_COVERED: -1, PASS: 0, WARN: 1, UNVERIFIED: 2, FAIL: 3}` with `:114` `max(scored, key=…)`; `:111-113` returns `UNVERIFIED` on an empty set. Note the **stronger** form we also inherit: a set that is empty only *after* filtering `NOT_COVERED` still reduces to `UNVERIFIED` (`:107-109`) |
| `verify/invariants.py` | The provenance boundary — operator policy never sourced from the agent's own evidence. Verified — `invariants.py:9-16`, and the boundary is carried by the *signature*: `load_invariants(path: Path)` (`:69`) takes a filesystem path and never trace records. The sibling project pins this with `tests/test_invariants.py:55 test_no_invariant_is_ever_sourced_from_a_trace`; port that test, not just the module |
| `corpus/metrics.py` | Precision / recall / **coverage**, with `UNVERIFIED` excluded from the confusion matrix but **kept in coverage's denominator** — verified at `metrics.py:142-144` (`if verdict == "UNVERIFIED": unverified += 1; continue`) and `:157-166` (`adjudicable = decided + unverified`; `coverage = decided / adjudicable`). **Caveat for P3:** the module documents *two* honesty rules, and we inherit only this one. The other is the **label trap** (`metrics.py:15-29`) — cases lacking independent human ground truth are dropped from P/R *and* from coverage entirely, because counting every FAIL as a true positive makes precision 1.0 by construction. Our reward is an exit status with no human adjudication, so that rule has no analogue here. It is **declined as inapplicable, not overlooked** — recorded so a P3 implementer reading `metrics.py` knows which of the two paths to port |
| `tests/test_verify_zero_llm.py` | The AST guard proving no model sits on the reward path. It bans inference clients (`openai`, `anthropic`, `torch`, `transformers`, `ollama`, `vllm`, `langchain`, …) *and* inference-shaped first-party module names (`llm`, `judge`, `model`, `inference`, `prompt`), and it is **scoped to named packages rather than the whole tree** — the sibling project's own non-shipped `eval/` tree legitimately imports `anthropic`/`openai`. The scoping matters more for us than for the sibling project: Whetstone will have `mlx-lm` genuinely installed, so an accidental inference import on the reward path is easy to make and invisible without a guard aimed at exactly that path. It also ships an anti-vacuity control asserting the AST walk really observes the imports the guarded layer makes |
| `sandbox/seatbelt.py` | **The Seatbelt approach, not the module** — added 2026-07-28, after the P1 dig found this table listing no sandbox while § 2 requires one. Verified **separable from the declined replay substrate**: `seatbelt.py:44-56` imports only stdlib, one exception class (`snapshot.bth1.UnsupportedPlatform`) and an optional `TraceWriter` whose own docstring says *"Containment does not depend on it: the boundary is the kernel's"* (`:357-358`); nothing under `sandbox/` imports `the sibling project.replay`, while `proxy.py:595-596` and `cli.py:84,141,190,260` import the sandbox. **Replay depends on the sandbox; the sandbox never depends on replay** — so declining replay costs us nothing here. What we take is the *shape*: `(allow default)`, then `(deny network*)` and `(deny file-write*)`, then one escaped `subpath` allow, executed as `sandbox-exec -f <profile> <command>`. What we do **not** take is the file: 417 lines carrying an `allow-ports` mode, a closed `NetworkPolicy` enum and a denial-from-stderr parser this reward never uses, all of which would have to satisfy `mypy --strict`. Ours is a six-line deny-all profile. **The `_quote` SBPL escaping (`seatbelt.py:87-95`) is taken as a requirement, not an option** — an unescaped `"` in a scope path is a policy injection into the boundary that enforces the policy, and our profile being smaller does not make that hole smaller |
| `eval/instances/` + `eval/scripts/` | SWE-bench-Lite eligibility filter and the pure, offline, seeded stratified draw |

**Declined — the replay substrate.** `CLAUDE.md:79` says *"reuse the sibling project's verifier/replay
where it fits."* The verdict semantics fit; the replay engine does not, for four reasons:

1. The sibling project answers a **harder question** — *did the agent's trace faithfully describe what it
   did?* — which needs snapshot + replay. Our v1 reward needs only *does the end state pass
   an operator-held check?*: a sandbox and an exit status.
2. **Throughput** — **two** `clonefile(2)` tree restores plus a server spawn and teardown per
   replay (`snapshot/clone.py:280-298`, `replay/engine.py:531`, `replay/client.py:374,389`).
   Note the restore *is* the clone, not a separate step. **This is a structural inference,
   not a measurement:** the sibling project contains no benchmark or timing figure anywhere, so this must
   never later be quoted as a measured cost.
3. **Parallel calls yield `UNVERIFIED`** — the sibling project deliberately refuses to serialize turns, so
   batched rollouts produce no signal. Verified at `sandbox/gate.py:68-73, 258-266`: a
   `tools/call` arriving while another is in flight is refused as
   `UNRESTORABLE_CONCURRENT_TURN` and still forwards, reducing to `Status.UNVERIFIED`
   (`verify/turn.py:129,183,199`). The refusal is deliberate — serializing would make the sibling project
   concurrency-altering.
4. **No reward-facing API** — `src/<pkg>/__init__.py` re-exports nothing (one line), and
   "reward" and "training" appear nowhere under `src/`. The sibling project *is* importable submodule by
   submodule, which is exactly how the verdict semantics above get lifted; it also ships a
   The sibling project console script over a 79 KB `cli.py`. The absence is of a reward surface, not of
   an API.

Revisit only if a later family needs trace fidelity.

---

## 8. Guardrails as rejection tests

| Guardrail (`CLAUDE.md`) | How this plan visibly passes |
|---|---|
| Reward verifiable, never a judge | Reward is a pytest exit status. Enforced structurally by the P1 AST import guard, not by convention |
| Never regress; `UNVERIFIED` ≠ win | P3's three exits, with `UNVERIFIED` ranked above `PASS` in the ported reduction; P3 tests assert an incomplete eval is never promoted |
| Local / BYOK / private | Everything runs on the Mac. Source B never leaves the box. No BYOK teacher is used at all inside this horizon (distillation is post-horizon) |
| Gets better as base models improve | The base is swappable and chosen by a P1 bake-off; the durable assets are the verifier, the gate, and the accumulated verified-improvement record |
| Ship the honest number even if modest | P4 has no pivot signal — zero or negative deltas are published |
| No frontier base-model training | Nothing here pretrains anything; we LoRA an open base on verified wins |

**One network exception, declared:** fetching public SWE-bench instances touches the
network. Following the sibling project's precedent, the fetch is human-run, its output committed, and the
draw itself pure and offline. Source B never touches the network at all.

---

## 9. Post-horizon (named, so they read as sequenced rather than forgotten)

Distillation into a small local model · the Next.js dashboard · GRPO as a stretch beyond
expert iteration · a second task family · closing cheat 6 via held-out test variants or
mutation testing · Linux portability. The signed morning report and `whetstone report
--last-night` are no longer post-horizon — pulled into the launch path 2026-08-26 (§ 12).

---

## 10. Open questions

- ~~The PyPI package name.~~ **Closed 2026-08-05 by checking, not recalling:** `whetstone` is
  taken; `whetstonehq` (the declared distribution) and `whetstone-ai` are free, as of today.
- ~~The held-out split size and stratification.~~ **Closed 2026-08-24 by
  `PREREGISTRATION.md` § 10.7 (Type 1):** 12 of the 66 declared source-B tasks, stratified into
  three terciles by the stratum document's per-task difficulty, committed at
  `tasks/heldout/source-b.json` before the split scored anything.
- ~~The retry count *R* in P3, to be set from the observed unverified rate rather than
  guessed.~~ **Closed 2026-08-25 by `PREREGISTRATION.md` § 10.8 (Type 1):** `R = 3`, declared
  a priori and stated as declared rather than derived — no gated evaluation has run, so there
  is no observed rate to set it from, and the revision path is a further dated amendment
  grounded in a measured one.
- Apple Silicon capacity: whether the base eventually chosen sustains *k* rollouts per task in a
  night. The P1 bake-off measured its own wall-clock but selected no base, so this stays open.

---

## 11. Grounded facts

The only external claims this project cites (`CLAUDE.md:215-224`):

1. **RLVR** is the live frontier for tasks with checkable outcomes, and **reward-hacking** is
   its central documented failure mode — **METR** observed a model rewriting a timer instead
   of optimizing the task.
2. **"One Token to Fool LLM-as-a-Judge"** shows up to **35% false positives** — a judge
   reward is gameable; an execution-grounded reward is not.
3. **Karpathy (Sequoia Ascent 2026)** — the valuable RL environments *"aren't in the
   frontier-lab mix."*

Anything else is **unverified and must be labeled so**. The sibling project cites two further arXiv items
(2603.03116; 2507.08794) which are **not** inherited here and would need verifying before
use. `VISION.md` restates facts 1 and 2 without attribution and gives the venue as "Sequoia
2026" — `CLAUDE.md`'s attributed form is the one to quote.

> `CLAUDE.md:224` — *"If you need a statistic that isn't here, do not invent one; say it's
> unverified."*

---

## 12. The launch path — decided 2026-08-26

The horizon's end — **the first honest number** (§ header, P4) — is also the product's
launchable milestone: P4's exit criteria (`§ 4`, P4) *are* a publishable result. The launch
review fixed the path to it:

- **P4 slice 1 landed 2026-08-26** (`docs/planning/baseline-measurement/`, PR #17, v0.9.0):
  the § 3 baseline machinery — the untrained base's checkpoint, the measurement door, the
  committed `reports/baseline-measurement/` home, the operator's runbook. **The measurement
  itself is unspent**: the number is the operator's single GPU pass, exactly once.
- **P4 slice 2 — the honest-number report — landed 2026-08-27**
  (`docs/planning/honest-number-report/`): exit criterion 1's document and exit criterion
  3's check exist as machinery — `build_honest_number_report`/`write_honest_number_report`
  (schema `whetstone-honest-number/1`, `reports/honest-number/` declared the delta/final
  series' only home by `PREREGISTRATION.md` § 10.9), the `python -m
  whetstone.loop.honest_report` door (composition by identity; every half-truth render
  refused by name — unmeasured baseline, missing evidence, series disagreement,
  candidate/incumbent base disagreement, measured-once), the decision semantics (promoted →
  candidate, rejected → incumbent, UNVERIFIED → no headline), `N_final` recorded at gate
  time (`SideCounts.weaker_wins`), and the operator's sheet held by its own guard. **The
  report is unspent**: declaration-only until the operator chain completes.
- **The path was reordered 2026-08-28 — one night, not two, and the baseline last.** The
  order this section fixed on 2026-08-26 (amendment → baseline → night #1 → night #2 → gate
  → report) put the project's one-shot measurement in front of its longest and least certain
  step, and spent a second GPU night manufacturing an incumbent. Both are avoidable, and
  neither loosens anything:
  - **The gate's first incumbent is the untrained base, not a second night.**
    `sft.verify_checkpoint` already accepts an untrained checkpoint (`untrained: true`, no
    adapter — `sft.py:526-535`), and `baseline.baseline_engine` is `gate.gate_engine`'s
    untrained sibling, differing in the one line that stacks an adapter. The only thing
    standing between `gate --incumbent <the untrained base>` and a decision is
    `gate_engine`'s unconditional `adapter_path=`. Dispatching the per-side engine on
    `Checkpoint.untrained` takes a whole night off the critical path **and** makes the first
    gated evaluation the comparison the product actually claims: did the night beat the base
    it started from? This is the next code unit (`gate-untrained-incumbent`), and it also
    owns the gate runbook's "needs **two** nights" paragraph, which may not be edited ahead
    of the code it would then disagree with.
  - **The baseline moves behind the night.** Nothing before the P4 report reads it, and it is
    the one number that may be spent exactly once (§ 3). Measuring it last costs nothing and
    means a night that forces the roadmap's own yield levers — raise `K`, or a larger base —
    cannot strand a spent measurement in a series that was then abandoned.
  - **A gate scoring an untrained incumbent is not a baseline re-measurement.** § 3 forbids
    re-running the baseline *to confirm it* and *because a later result disappointed*; a gate
    scores an incumbent because that is what a gate is. The § 3 figure keeps its one home
    (`reports/baseline-measurement/`); the gate's incumbent counts stay in the gitignored
    promotion record. The two are the same base on the same split under greedy decoding, so
    they should agree — and a disagreement is published as a finding, never reconciled.
- **The operator runs, in dependency order, runbooks ready**<sup>†</sup>: the § 7.3 Type 1 amendment
  (the base being fine-tuned must be pinned before the night trains) → **night #1** → the
  first gated evaluation (candidate: night #1's checkpoint; incumbent: the untrained base) →
  spend the baseline → the P4 report (slice 2's door) → the finding. The night's yield and
  the gate's liveness on a real machine are unmeasured until they run.
- **One unit is still buildable while the GPU is busy, and it reads no number**: the
  `gate-untrained-incumbent` dispatch above, which the *gated evaluation* waits on, never the
  night. The second — the signed morning report — landed 2026-08-28 (below).
- **The signed morning report (`whetstone report --last-night`) landed 2026-08-28**
  (`docs/planning/morning-report/`), ahead of the dashboard as this section decided: it is the
  demoable surface ("wake up and read the proof"). It renders one night's sealed evidence —
  ledger and, when a gate ran, the promotion record — into `reports/local/nightly/<run-id>/`,
  which is gitignored and publishes nothing. "Signed" is settled as **sealed to its evidence**,
  never cryptographic, and the page states that boundary itself. **It has not been rendered from
  a real night**, because no night has been run. **The Next.js
  dashboard and distillation remain post-horizon** (§ 9) — neither is needed to publish a
  real number.
- **If the number needs help, the levers are raising `K` or a larger base** (P2's pivot
  response) — never a looser verifier; a zero or negative delta is a valid, publishable
  outcome (P4 has no pivot signal).

> **Corrected 2026-09-01, when the dispatch landed.** The bullet above (663-673) named
> `gate-untrained-incumbent` as the next code unit, and the later bullet (689-691) named it
> as the one unit still buildable while the GPU is busy. Both are history now: the dispatch
> shipped 2026-09-01 (`docs/planning/gate-untrained-incumbent/`) — `gate_engine` dispatches on
> `Checkpoint.untrained`, `baseline_engine` moved into `gate.py` and is re-imported by
> `baseline.py` by identity, an untrained **candidate** is refused by name (its constant
> `sha256("")` digest cannot discriminate bases), and the gate runbook was rewritten in the
> same unit, code first: one night, the incumbent a `write_baseline_checkpoint`-materialized
> path, the § 3 boundary stated. The operator chain above (684-688) is unblocked: § 7.3
> amendment → night #1 → the first gated evaluation against the untrained incumbent → baseline
> spend → P4 report → finding. The gate still has not run on real checkpoints.

> **Appended 2026-09-05, when the probe decision gate landed.** The bullet at 689-691 said one
> unit was still buildable while the GPU is busy and the 2026-09-01 correction called that one
> shipped. A second was, and now is: the night door's probe decision
> (`docs/planning/probe-decision-gate/`). The rule the night-door runbook pre-committed in P2 —
> the night proceeds iff the probe completes with the control arm `PASS` on every draw and a
> non-empty seed map — was enforced by an operator reading a ledger by eye, which is the
> narrative judgement this document rules out as an exit criterion (`:278`). It is now
> `whetstone check-probe --run <runs/id>`: read-only over one probe run, 0 the rule holds, 1 a
> named violation, 2 a refusal an operator can fix by retyping, and no `UNVERIFIED` exit
> because the command reads documents rather than running anything. The rule is neither
> loosened nor tightened — the seed map is tested for non-emptiness and nothing more. The
> runbook was rewritten in the same unit, code first, and now restarts a killed **probe** fresh
> under a new `--run-id` (a killed **night** still resumes unchanged), because a fully-replayed
> resume can write an empty recorded seed map. The operator chain (684-688) is unchanged and
> unblocked: night #1 → the first gated evaluation against the untrained incumbent → baseline
> spend → P4 report → finding. The command has never been pointed at a real probe.

> <sup>†</sup> **"Runbooks ready" was not true, and was corrected 2026-09-05.** All four
> launch-chain sheets routed every command through a `uv run --project …/.claude/worktrees/<unit>`
> target, and every worktree so named had been deleted when its unit merged — so each sheet
> failed on its first command. The sheets now run from the primary checkout, and their guards pin
> that no worktree is named rather than that exactly one is. The dependency order above is
> unchanged; only the commands were broken, and only in a way nobody could see until one was run.

> **Corrected 2026-09-27, when the held-out split was re-derived.** The operator chain
> above and the "same split" sentence point at the held-out source-B split § 10.7 fixed,
> committed at `tasks/heldout/source-b.json`; the held-out source-B split is re-derived by
> `PREREGISTRATION.md` § 10.16: it is now drawn under the scorable rule (a member is held
> out only if its oracle can be built under the sealed budget), over the re-minted
> `donor-a-*`/`donor-b-*` label-form corpus, and prior figures keyed to the old document —
> the night denominators, `gate-001` — are **non-comparable** and are never extended. The
> operator chain above now consumes the re-derived document.

---

## 13. Where the plan stands — appended 2026-09-14

Appended rather than folded into the phases above, for the reason every correction in this
repository is appended: the sections above were written before the nights ran, and a plan edited
to match its outcome stops being a plan. **No counts appear here** — they live in
`docs/STATUS.md` and `reports/portability-arm/report.md`, which is where a figure belongs.

**P2's pivot signal has now fired on four nights, and one of its two responses is spent.**
§ 4, P2 pre-commits: *"if strict-PASS yield is ~0 across the corpus there is no training data.
Stratify by difficulty or raise k — do not weaken the check to manufacture wins."* Night #4 took
the first. The easiest band of the committed stratum document — a rule fixed 2026-08-14 and
defined by the patch, never by an observed outcome — produced the same outcome distribution as
the full corpus within noise. **Patch size is not the barrier**, so stratification is tested and
exhausted. Raising *k* is no longer untried: the budget was a declared constant and never a
flag, so raising it was a Type 1 amendment rather than an operator's choice — and § 10.19 is
that amendment, fixing the declared budget at `16`.

**That response had no code behind it until 2026-09-13, which is why nobody took it.**
`tasks/stratum/easier.json` was committed 2026-08-14 and nothing in the loop could consume it —
the night had no way to stratify anything. `whetstone run --night --stratum` closes that. It is
recorded here because a pre-committed response no one can execute is not a plan, and three nights
passed before anyone discovered the gap.

**The portability arm is at its hardware ceiling, and that bounds what it can still answer.**
The Torch runtime loads `float32` on CPU by declaration. The 3B base already occupies most of the
declared host's memory; a 7B would need roughly twice what the machine has and cannot be loaded at
all. So **3B is the largest base this runtime supports as written**, and if the 3B night yields
nothing the arm has three moves, none free: raise *k*; change the CPU dtype to `bfloat16`, which
is a code change *and* an amendment *and* alters what every earlier figure was measured under; or
accept the finding. **That a small base on a CPU-only host cannot solve these tasks is itself a
result** — it is the portability question, answered — and it must not be dressed up as a failure
of the harness, whose control arm has been `INTACT` on every draw of every night.

> **Corrected 2026-10-11, when the CPU precision was declared
> (`PREREGISTRATION.md` § 10.18).** This paragraph's first sentence — *"The Torch runtime loads
> `float32` on CPU by declaration"* — described the runtime as it was first written. The
> declared CPU precision is now `bfloat16` (`DEVICE_PRECISION["cpu"]`, `PREREGISTRATION.md`
> § 10.18, Type 1, 2026-10-11), so it is a pinned input that no longer reads `float32`. Every
> portability-arm figure measured under the earlier precision — its training, its rollouts, its
> gate verdict — is **non-comparable** to a figure measured under the new one, and the old
> series is never extended. The sentence above is kept as it was written; the change is
> recorded here rather than edited in.

> **Corrected 2026-10-17, when the draw budget was raised
> (`PREREGISTRATION.md` § 10.19).** This paragraph's sentence — *"Raising *k* remains
> untried: `K = 8` is a declared constant and never a flag"* — described the loop as it
> was written. The declared budget is now `16` (`sampling.K`,
> `src/whetstone/loop/sampling.py`; § 10.19, Type 1, 2026-10-17), so raise *k* is no
> longer untried. Every loop figure measured under `K = 8` is **non-comparable** to a
> figure measured under `16`, and the old series is never extended. The superseded sentence
> is preserved here as a quotation rather than left standing, so the roadmap states the tree
> it ships in and the change is recorded.

> **Corrected 2026-10-20, when the main series moved to Torch/MPS
> (`PREREGISTRATION.md` § 10.20).** This section's hardware-ceiling paragraph — *"3B is the
> largest base this runtime supports as written"* — and the 32B pin it was read against —
> *"`mlx-community/Qwen2.5-Coder-32B-Instruct-4bit` as the fine-tuned base, before night #1
> trains"* — describe the plan as it stood. The **main series is now the Torch/MPS 7B series**:
> `Qwen/Qwen2.5-Coder-7B-Instruct` at revision `c03e6d358207e414f1eca0bb1891e29f1db0e242`,
> `torch` + PEFT, device `mps`, precision `float16` (`PREREGISTRATION.md` § 10.20, Type 1,
> 2026-10-20). The 32B/MLX series is **not retired**: it remains a separate, non-comparable
> evidence series whose measured figures stand. Every figure measured under the 32B/MLX series,
> or under any portability-arm base, is **non-comparable** to one measured under the new series,
> and the old series is never extended. The sentences quoted above are kept as they were written;
> the change is recorded here rather than edited in. No training has run under the new series and
> no figure is claimed here; § 14's M1 remains the only identified lever on the zero, and a
> bigger, universal base is not a claim that it works.

**The corpus does not grow, and that is a gap in the thesis rather than a missing feature.**
`whetstone mine` mints tasks from real donor commits, but a night reads a frozen directory and
never re-mines. Expert iteration against a fixed task set converges by construction: a night can
only ever exhaust what the base can already do. *"A model that gets better over time"* needs new
verified tasks arriving, and the honest source of those is the user's own new commits — not a
generator. **Moving "the night re-mines before it draws" out of post-horizon is what makes the
thesis mechanical instead of aspirational**, and it is named here so it reads as sequenced.

> **Corrected 2026-10-11, when the night re-mines before it draws.** The paragraph above
> (`:794-800`) is superseded on its first claim — "The corpus does not grow" — and on "a night
> reads a frozen directory and never re-mines". `whetstone run --night` re-mines the declared
> donor repositories before it loads its corpus — `--remine` / `--remine-label` / `--remine-out`
> / `--remine-limit` — and draws against the grown pool (`docs/planning/night-corpus-remine/`).
> The growth is training-only: re-mined tasks land in a separate gitignored root and the
> committed 66-task corpus and the sealed held-out split do not move; the run ledger records the
> minted ids and donor labels. `PREREGISTRATION.md` § 10.17 records the boundary reading — § 3's
> pinned "task set" is the scoring held-out split, so training-pool growth needs no amendment and
> starts no new baseline. § 9's post-horizon list never named re-mining; § 13 named it as a gap,
> and the gap is now built — there is nothing to delete from § 9, and the promotion § 13 asserted
> is the one that happened. It is **not a lever on the zero** strict-`PASS` yield: a bigger pool
> says nothing about whether any candidate improves, and § 14's M1 remains the only identified
> lever on the zero. No night has run with the flags and no real donor has been mined — the
> increment is proven against the synthetic donor only, and no yield is claimed here.

**What this project is, in the field's own vocabulary.** The 2026 survey literature on recursive
self-improvement classifies loops by what they improve and by how closed the loop is, and ranks
improvement signals in a verification hierarchy from formal verifiers down to intrinsic
self-assessment. Whetstone improves **policy through training** and nothing else — not its own
evaluator, not its own research process — and its loop is **closed by a human**, who launches the
night and merges the amendments. That is **bounded self-refinement**, not open-ended RSI, and the
distinction should be stated rather than blurred. Its reward sits at the strong end of that
hierarchy by construction, which is the whole bet. A proposer/solver loop that generates its own
tasks is **declined for the same reason an LLM judge is**: a model that invents its own tasks is
one step from inventing easy ones, and the guardrail in § 8 does not care which door the soft
reward comes through.

## 14. The path to a first published model — appended 2026-09-27

Appended, not folded in, for the reason § 13 gives: the sections above were written before the
nights ran. This one exists to answer a single operational question — **what has to be true before
a model of ours can be published** — and to be the ranked candidate set a later session reads
first. No counts appear here; they live in `docs/STATUS.md` and `reports/portability-arm/report.md`.

**What it is called matters before it is published.** § 13 states the classification and it binds
the model card: Whetstone improves **policy through training** and nothing else, and its loop is
**closed by a human** who launches the night and merges the amendments. That is **bounded
self-refinement, never open-ended RSI**. A card that says "self-improving" or "RSI" overclaims
exactly what § 8's guardrails forbid, and the distinction is to be stated on the page rather than
blurred. The honest description is: *a small open base, LoRA-tuned on rollouts that a
deterministic verifier accepted by re-execution.*

**The binding constraint is not packaging.** `whetstone card` refuses a night that wrote no
checkpoint, and `sft.NothingToTrain` means a night writes no checkpoint unless it selected at
least one strict-`PASS`. **So a publishable model requires a night with a nonzero strict-`PASS`
yield, and five nights across three base sizes have produced zero.** Every milestone below is
ordered by that fact. Nothing about fusing, carding or uploading is on the critical path; they are
hours of work waiting behind a result that does not exist yet.

### M1 — Make a strict-`PASS` possible: the patch representation (issue #64)

**Highest priority, and the only identified lever on the zero.** The 3B night's rollouts died
overwhelmingly at patch application, not at reasoning: the majority of those failures were
*well-formed* unified diffs that git refused because their context lines and offsets did not match
the file. Sampling them against real checkouts produced `error: patch failed` and not one that
would have applied. The model decides what to change and then fails to transcribe it.

Unified diff makes every edit require reproducing surrounding lines exactly and computing line
offsets from memory. **This representation has never been varied.** `reports/format-hardening/` is
a *retry-augmented* contract; `reports/larger-base/` moved base size; `reports/easier-stratum/`
moved the task set. All three left the representation alone, and the same wall shows in the
format-hardening figures. Raising *k* or the base does not touch this class: a better-reasoned
diff still has to match exactly.

**Direction:** a representation needing neither context reproduction nor offset arithmetic —
search/replace keyed on a unique anchor, or whole-function replacement. The reward is untouched:
still deterministic re-execution, still execution-grounded. Only how an edit is *expressed* moves.

**This is a Type 1 amendment** — `prompt_sha256` and `extractor_version` are pinned generation-contract
fields — declared before the night that tests it, and its figures are non-comparable to the
existing series.

**Exit criterion:** a night selects at least one strict-`PASS`, and therefore writes **both** a
ledger and a checkpoint. That single outcome unblocks `check-leakage`, `card`, and every milestone
below it.

**Cheap and worth doing inside M1:** `NOT_APPLIED` records an empty `detail`. The outcome that
accounted for most of a nine-day run carried no reason, and recovering it meant joining stored
transcripts to journals by hand. `NO_ORACLE` already carries its reason; this should too.

> **Corrected 2026-09-30, when both representation directions were measured.** M1's
> search/replace direction was measured **NO-GO** by `python -m whetstone.bakeoff.locatability`
> over the pinned base's refused rollouts (`docs/planning/patch-representation/finding.md`),
> and the finding's § 6 lead — a format that never asks the model to quote existing code,
> line-range addressing against a numbered listing — has now been measured **NO-GO** in its
> turn (`docs/planning/edit-contract-finding/measurement-run/finding.md`): over the pinned
> 16-task population, zero completions were fully addressable, the majority violated the
> format's own grammar, and the replacement text rarely parsed. **The `NOT_APPLIED` reason
> field shipped with the first finding.** M1's exit criterion stands — a night selects at
> least one strict-`PASS` — but the representation axis is spent in the two forms this
> evidence could see; the P2 pivot's remaining pre-committed responses are raise *k* and the
> portability arm's CPU dtype (§ 13), and the finding records one observation for the next
> contract designer: this base's failure was closing its own replacement blocks and writing
> replacement text that parses, not transcribing existing code.
>
> **Corrected 2026-10-11, when the third direction was measured.** The whole-function
> direction — the model states a function name, the harness finds the function's extent and
> renders the diff — has now been measured **NO-GO** in its turn
> (`docs/planning/whole-function-edit-finding/measurement-run/finding.md`): over the pinned
> 16-task population, zero completions were resolvable; 13 of 13 graded completions were
> `MALFORMED` (a `def` line inside the body, or a stray marker) and the splice read reported 0
> across the run. The representation axis is therefore spent in the **three** forms this
> evidence could see — quoting, addressing, and body grammar — and the wall is the same from
> three angles: this base does not produce replacement text that conforms to a pinned edit
> grammar. The P2 pivot's remaining pre-committed responses are raise *k* and the portability
> arm's CPU dtype (§ 13). M1's exit criterion stands open — a night selects at least one
> strict-`PASS` — and no third representation direction is proposed here; the finding records
> the observation for the next contract designer rather than a lead this evidence supports.
>
> **Corrected 2026-11-02, when the § 10.25 probe returned NO-GO.** The probe ran § 10.26's
> 16-task sample at 272 draws: **0 strict-`PASS`**, with one `NOT_SOLVED`, 79 `NOT_APPLIED`,
> 128 `NO_DIFF` and 64 `NO_ORACLE`. The one near-miss spent the two-attempt repair budget and
> converted none; the repair completions are not in the transcript. The sample produced 1
> near-miss in 208 evaluable draws (0.5%), not the ~16 § 10.25 expected, so the failure-class
> repair was barely exercised. This is a NO-GO for the sample, not evidence that the repair
> cannot convert a near-miss. M1's exit criterion stands open; the next step is a near-miss-rich
> sample with recorded repair attempts, or a base/approach change — never a looser verifier.
>
> **Corrected 2026-11-05, when § 10.27 named the near-miss sample.** The next measurement is the
> 8B night's 20 private near-miss tasks plus the public task — 21 tasks × `K = 16` = **336 draws**
> (`PREREGISTRATION.md` § 10.27). The sample is outcome-selected from an already-run night, so a
> GO is evidence on those 21 tasks only, not on the corpus. M1's exit criterion is still a
> selected strict-`PASS`, never a corpus claim restated from this sample.
>
> **Corrected 2026-11-23, when § 10.28 moved the series to x202.** The next measurement runs on
> the founder's own host **x202** — 3× GTX 1080 8 GB, one GPU, Pascal `sm_61` — on
> **`torch 2.14.1+cu126`** (same version, Pascal-capable CUDA build), with the pinned base and
> revision unchanged at **4-bit NF4 with bf16 compute** via the declared `quantize.json` sidecar
> (6.75 tokens/s, 6.07 GB measured). The sample is § 10.27's near-miss population minus the two
> macOS-only tasks: **18 private + the public task = 19 tasks × `K = 16` = 304 draws**
> (`PREREGISTRATION.md` § 10.28). The MPS series is **not retired**; every figure is
> **non-comparable** to it and to a full-precision bf16 CUDA figure; **no count has been
> measured**, and M1's exit criterion is still a selected strict-`PASS`.

### M2 — Make the gate able to answer: the held-out set (issues #60, #62)

The first real gated evaluation returned `UNVERIFIED`, and it will return `UNVERIFIED` for **every
future candidate**, because two held-out members can never build an oracle and promotion requires
`unverified == 0`. A gate that cannot fire teaches nothing about a candidate, however good.

**Three routes are closed, and each is closed by evidence rather than by taste.** Raising
`ORACLE_BUDGET_CHARS` is refused in `sources.py`'s own measurement — the remaining files "do not fit
in the window at any bound this contract could honestly set". Rebuilding a smaller oracle does not
reach them: the blocking file is a single large module. And relaxing the predicate is forbidden
outright — `PREREGISTRATION.md` § 2 fixes that *"if any task is still unverified after its
deterministic retries, the whole evaluation reduces to `UNVERIFIED`"*, and § 8.3 forbids amendments
that narrow it.

**The one honest route is selection.** A held-out set is a *chosen* set, and requiring its members
to be able to build an oracle is a property of the choice — fixed in advance, exactly as the
stratum document's rule is — not a weakening of any check. It must be declared before anything is
scored against the result.

**It arrives coupled to #62, and that coupling is the reason to do them together.** The split is
keyed on the task id, so the donor's *arbitrary, documented-as-non-identifying* label decides which
tasks are held out. Any re-derivation therefore re-rolls the membership, and a re-derivation done
for its own declared reason is the only honest moment to absorb that. **It is also the moment the
corpus can be re-minted under `--label`**, which is what finally takes the donors' names out of the
task identifiers — a complete and provably faithful re-mint already exists and was deliberately not
applied, because applying it alone would have re-rolled the split and silently dropped half the
evidence for #60.

**Exit criterion:** `whetstone gate` returns `promoted` or `rejected` on a real pair, and
`whetstone check-leakage` exits 0. No structural `UNVERIFIED` remains.

> **Corrected 2026-10-03, when the leakage guard was fixed.** M2's exit criterion stands and
> stays open. The arm's first checkpoint (digest `48eae99b0d32`, in
> `checkpoints/portability-arm`) was examined by `whetstone check-leakage`, now matching by
> task identity, and refused: 4 of its 6 training examples touch a held-out task
> (`docs/planning/gate-leakage-guard/finding.md`). No gate was run in this unit, and no gate
> decision exists: the report's re-sealed sibling `aebae11f5c4b` (same dataset) reduced to
> `UNVERIFIED` as gate-001, against the pre-§ 10.16 held-out document, so it is not a
> decision. The next step is a clean candidate, and whether to produce one is the operator's
> decision.

> **Corrected 2026-10-05, when the checkpoint seal landed.** M2's exit criterion stands and
> stays open. For a v2 checkpoint the dataset link a candidate carries is now sealed against an
> edit that does not recompute the digest (tamper-evidence, not authentication), and
> `whetstone check-leakage --checkpoint` compares it to the run's dataset digest before the
> overlap check. The one real checkpoint (`checkpoints/portability-arm`) is v1, so for it the
> link is still only recorded, not sealed. No gate was run in this unit, and no gate decision
> exists.

> **Corrected 2026-10-08, when the run documents were sealed** (`run-document-seal`). M2's exit
> criterion stands and stays open. The run side of the link is itself sealed now: `dataset.json`
> (`whetstone-training-set/2`) and `ledger.json` (`whetstone-run/3`) carry the checkpoint's claims
> discipline behind one shared `loop.seal` module (tamper-evidence, not authentication), and
> `check-leakage --checkpoint` compares a sealed checkpoint claim to a **verified** run document,
> printing each side's seal state; a tampered v2 dataset refuses before any comparison. The real
> artifacts are v1 — night-001's dataset, probe-001's ledger (`whetstone-run/1`, predating the
> `/2` bump), the v1 portability-arm checkpoint — and none was rewritten. No gate was run in this
> unit, and no gate decision exists.

> **Corrected 2026-10-08, when the run-document seal unit landed.** M2's exit criterion stands
> and stays open. A night's ledger is now `whetstone-run/3`, sealing every claim it makes with
> the same unkeyed, tamper-evident digest the checkpoint carries, and every consumer reads it
> through the verifying reader by identity — so a ledger edited after the night is a named
> exit-2 refusal before any decision, count, link or render. The one real ledger
> (`runs/night-probe/probe-001`) is `whetstone-run/1`, predates the `/2` bump, and remains
> refused by name; it was never rewritten, and no gate decision exists.

> **Corrected 2026-10-10, when the night sheet was aligned to the post-§ 10.16 corpus**
> (`night-heldout-seam`). M2's exit criterion stands and stays open. The night runbook now names
> the five declared dev ids in their `donor-b-*` form, passes `--heldout $REPO/tasks/heldout/source-b.json`
> on both door blocks, declares the operator's own run-id tokens (never the historical `probe-001` /
> `night-001`), states the re-derived denominator (51 private + 1 public = 52) and commands a
> post-night `check-leakage` step that halts a leak at its source. No night or probe has run from
> this sheet and no candidate has been produced — the unit pins the sheet's text and the committed
> corpus record, never a GPU run. No gate was run in this unit, and no gate decision exists.

### M3 — Publish: the artifact and its page

Only reachable with M1 and M2 done, and short once they are.

- `whetstone check-leakage` exits 0 on the night that trained the candidate
- `whetstone card --run <runs/id> --checkpoint <dir>` renders the page from the ledger's own
  figures — never hand-written, which is what `card.py` exists to prevent
- `whetstone fuse` merges the adapter into its base for a standalone model, chosen by the
  checkpoint's **own** recorded backend and never the host's
- Published under the project's own account, Apache-2.0, matching the base's license

**What the page may claim is fixed before it exists**, so a result cannot tempt a later editor:
the verified yield with its denominator and its unverified count, the gate's verdict whatever it
was, the caught reward-hacking count, and the bounded-self-refinement framing above. A zero or
negative delta is publishable — `CLAUDE.md` #5 requires the honest number either way — and
`UNVERIFIED` is never rendered as a win.

### What is explicitly *not* on this path

- **Raising *k*.** The roadmap's other pre-committed response to a zero yield. It buys more samples
  from a pipeline where most patches never apply; M1 is the same compute spent on the cause.
- **A larger base on rented or borrowed compute.** § 13 records that 3B is this runtime's ceiling on
  the declared host, so the question is real — but it is *a different question* from M1, it needs its
  own amendment, and any answer on public tasks only says nothing about the private corpus. It is
  also the one place a free GPU would genuinely earn its keep, which is why it is named rather than
  forgotten.
- **Any egress of the private corpus.** `CLAUDE.md` #3. Generation needs donor source files and up
  to the full oracle budget per task; running that anywhere but the user's machine contradicts the
  product's central promise.

### Correction — 2026-11-25: the first Pascal 4-bit measurement is a NO-GO

`torch-8b-pascal-4bit-002` (x202, 4-bit NF4, **304 draws** over 18 near-miss private tasks + the public task) completed with **zero strict-`PASS`** — 213 `NO_DIFF`, 86 `NOT_APPLIED`, 5 `NOT_SOLVED` — while every control was `INTACT` and `check-probe` returned `PROCEED`. The zero is a real measurement of this host and precision, not a harness failure, and it is **non-comparable** to the MPS series and to any bf16 figure. **M1 remains the only identified lever on the zero**, and a NO-GO returns it to a human. Full record: `docs/planning/pascal-4bit/finding.md`.

### Correction — 2026-11-27: the fourth representation form is also NO-GO

`torch-8b-pascal-4bit-003` measured § 10.31's imposed diff prefill on the 304-draw near-miss sample: `NO_DIFF` fell from 213/304 (70.1%) to 30/304 (9.9%), `NOT_APPLIED` rose from 86 to 263 (86.5%), and strict `PASS` stayed at **zero** (10 `NOT_SOLVED`, 1 `UNVERIFIED`; every control `INTACT`, `check-probe` `PROCEED`). The representation axis is now spent in **four** forms — quoting, addressing, whole-function and an imposed diff prefill. The failure is patch application by this base, so **§ 14's next branch is a base/approach change**, and `k`, the dtype and the verifier are not levers. Ledger: `docs/planning/pascal-4bit/evidence/ledger-10.31.json`.

### Correction — 2026-12-31: the apply-repair probe is also NO-GO

`torch-8b-pascal-4bit-006` measured § 10.32's apply-error repair on the 304-draw near-miss sample (one RTX 6000 Ada 48 GB droplet, § 10.34): `NOT_APPLIED` fell from 263/304 (86.5%) to 195/304 (64.1%), `NOT_SOLVED` rose from 10 to 45 (14.8%), `NO_DIFF` was 60 (19.7%), 4 `UNVERIFIED`, and strict `PASS` stayed at **zero** — every control `INTACT`, `check-probe` `PROCEED`. **The repair lever is measured and does not convert on this base**; the next lever is a base/approach change, never a looser verifier. Ledger: `docs/planning/pascal-4bit/evidence/ledger-10.32.json`.

### Record — 2026-12-31: the Qwen2.5-Coder-14B probe is a GO

`torch-coder-14b-4bit-001` (§ 10.35, `Qwen/Qwen2.5-Coder-14B-Instruct` @ `aedcc2d…`, 4-bit NF4 / bf16 compute, one RTX 6000 Ada 48 GB droplet) completed the 304-draw near-miss sample with **one strict `PASS`** (`donor-a-4731e32044c5`, attempt 12): `NO_DIFF` 254 (83.6%), `NOT_APPLIED` 33 (10.9%), `NOT_SOLVED` 12 (3.9%), `UNVERIFIED` 4 (1.3%), every control `INTACT`, `check-probe` `PROCEED`. § 10.28's GO rule is met — **a GO for the night on this base**; the § 3 baseline remains unspent. Ledger: `docs/planning/coder-14b/evidence/ledger.json`.

### Record — 2027-01-01: the first Qwen2.5-Coder-14B night is a zero

`torch-coder-14b-4bit-night-002` (§ 10.36's 47-task Linux sample — 46 private + the public task, `K = 16`, **752 draws**) returned **zero strict `PASS`** — `NO_DIFF` 500, `NO_ORACLE` 160, `NOT_APPLIED` 64, `NOT_SOLVED` 22, `UNVERIFIED` 6 — with every control `INTACT`: no training set, **no checkpoint**, so no gate, no card, no fused model. The first night, `torch-coder-14b-4bit-night-001`, is void (`HarnessNotProven` on 5 of 51 tasks, § 10.36). The § 3 baseline remains unspent and the next lever returns to a human. Ledger: `docs/planning/coder-14b/evidence/ledger-night-002.json`.
