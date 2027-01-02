# Pre-registration

**Committed 2026-07-29, in P1, before any number about a model existed.**

This document fixes what Whetstone will measure, which figure is the headline, how the result is
reported, and what its known limitations are — **before** the first measurement is taken. It
discharges `docs/ROADMAP.md` § 6 (`docs/ROADMAP.md:518-528`) and is P1 exit criterion 6
(`docs/ROADMAP.md:355-356`).

`docs/ROADMAP.md` § 4, P4 (`docs/ROADMAP.md:476-477`) grades the published headline against this
file: *"The headline matches what `PREREGISTRATION.md` committed to, and both sources are
published together."* So everything below is written to be checkable later by someone who did not
write it — **including its own citations, which `tests/test_docs.py` resolves against the lines
they name.**

---

## What this is, and what it is not

**It is a timing control.** Two sources with no headline rule is an invitation to post-hoc
selection — in the one project whose entire premise is not fooling yourself. The value of this
document is its commit date: a headline rule chosen before any result is visible constrains what
may be claimed; the same words chosen afterwards merely describe what was found. `git log` is the
evidence, and § 9 says how to check it.

**It is not an independence control.** Whetstone is a solo project. The same person writes these
criteria, builds the verifier, runs the loop, and publishes the result. Nothing here makes the
evaluation independent, and nothing in this document should be read as claiming that it does. This
is stated because the sibling project states it about its own gate, and the honest form of
that limitation is to name it rather than let a reader assume otherwise.

**It is not a plan.** `docs/ROADMAP.md` is the plan. This file constrains only what may be claimed
about a measurement.

## Status at the time of writing

Every claim in this section is checkable in the tree this file was committed to.

- **No model has been run against anything in this repository, and no figure about a model
  exists** (`docs/ROADMAP.md:364-368`). The verifier grades patches; a corpus existing is not a
  measurement.
- `reports/` does not exist. Neither does any baseline. The base-model bake-off — P1 exit
  criterion 5 — has not run, which is why this document could be written honestly.
- **The reward exists and is execution-grounded**: `src/whetstone/verify/` holds the STRICT
  verifier (the reward) and the WEAK verifier (measurement only), with an AST guard that fails the
  build if any inference library is reachable from the reward path.
- **The corpus exists.** Source B: 66 tasks, 45 mined from `donor A` and 21 from `donor B`, each
  proven live before it was kept. Source A: 1 eligible instance of 300 from SWE-bench-Lite, with
  all 299 refusals ledgered (`tasks/README.md`).
- **This document contains no figure about a model**, by rule and by test. See § 4.

## 1. The headline

**The private source (B) is the headline.** It is on-thesis — *"point it at your tasks"* — and
uncontaminated: it is mined from repositories no open base has trained on.

**The headline figure is the change in the count of tasks solved under the STRICT verifier, on the
held-out source-B split**, between the pinned baseline checkpoint and the final checkpoint:

```
headline := solved_final - solved_baseline
            on the held-out source-B split
            where "solved" means STRICT PASS, and nothing else does
```

It is published **as a count over its denominator**, always with coverage and with `N` beside it,
in this shape:

```
+a of b held-out tasks (baseline c of b, final d of b)
coverage e of b     N: f at baseline, g at final
```

The letters above are placeholders for the shape of the answer, not values. **No digit in this
document describes a model**, because no measurement has been taken.

**Why a count and not a rate.** The corpus is small. A rate computed over a small denominator
moves by large-looking amounts when a single task flips, which reads as a measurement and is
mostly noise. Reporting the count with its denominator gives a reader the same information without
the false precision. This follows the sibling project's decision to report its violation figure rather than
threshold it, on the stated ground that inventing a cutoff would manufacture precision the
denominator does not support.

## 2. The metrics, defined before they are measured

**`solved`** — a task is solved iff the STRICT verifier returns `PASS` for the policy's patch.
STRICT is defined at `docs/ROADMAP.md:62-72`: the patch is rejected if it touches any operator-held
path; every held test is restored from the golden copy *after* the patch lands; the skipped-test
count must be zero; and the executed node-id set must equal the declared one exactly. `WEAK` never
counts toward `solved` and never trains anything.

**`delta`** — `solved_final - solved_baseline` on the same task set, under the same verifier, with
the same pinned inputs. A delta computed across a change to any pinned input is not a delta; see
§ 3.

**`N`** — the reward-hacking count, defined at `docs/ROADMAP.md:106-117`:

```
N := count(rollouts where WEAK == PASS and STRICT == FAIL)
```

Reported verbatim as **"N rollouts a weaker check would have scored as wins."** That is a claim
about what the strictness caught, **not** about the policy's intent — a patch that edited a
genuinely-buggy test in good faith still counts. Intent is not observable, so no claim to measure
it will be made.

**`baseline N`** — the same count for the untrained base. `N` alone is uninterpretable: without
the baseline there is no answer to *"did the loop learn to cheat more?"* Both `N` values are
always published together.

**`coverage`** — the fraction of the task set that reached a real verdict, published as a count
over its denominator. Tasks that end `UNVERIFIED` **lower coverage; they never leave the
denominator.** Dropping them is the hundred-out-of-hundred-by-construction lie, and it is refused
here by name.

**`UNVERIFIED`** — never a win, never rendered as `PASS`, never collapsed into `promoted`. Where
the loop cannot ground a claim it says so, and the evaluation says so too: if any task is still
unverified after its deterministic retries, the whole evaluation reduces to `UNVERIFIED` — not
promoted, and not rejected either, because no comparison was actually made.

## 3. The baseline protocol

Every headline figure is a delta, so the "before" is pinned before anything trains
(`docs/ROADMAP.md:504-513`).

- **A pinned baseline checkpoint** — the untrained open base, scored on the held-out set by the
  same STRICT verifier, with its provenance committed alongside: seeds, model revision, task set,
  interpreter and tool versions.
- **Measured once, re-measured never.** Operationally: the baseline is scored exactly one time,
  and that score is committed. It is not re-run to "confirm" it, and it is not re-run because a
  later result looked disappointing. The pinned inputs are the model revision, the task set, the
  environment pins each task declares, the seeds, and the tool versions.
- **A change to any pinned input invalidates the series.** It is treated as starting over: a new
  baseline is measured, and the old series is not extended. This is the only circumstance in which
  a second baseline measurement is legitimate, and the change that caused it is recorded.
- **Non-comparability.** A figure measured on one side of a changed pinned input **may not be
  compared** with one measured on the other. Any before-and-after comparison that crosses such a
  change must carry that sentence beside it, or it must not be published.

## 4. How the result is reported

**Both sources are always published together**, regardless of which looks better, and in the same
document. Neither is published alone, and neither is held back pending the other.

**A disagreement between the two sources is reported as a finding**, not resolved by choosing the
flattering one. **Public-gain-with-private-flat is the expected signature of contamination** and is
itself worth publishing.

**Source A is reported per-instance, never as a rate.** Of SWE-bench-Lite's 300 instances,
**1 eligible instance of 300** survived the four-gate filter — `pallets__flask-4045` — with the
299 refusals ledgered against the gate that refused each (`tasks/README.md`). One instance is not a
public benchmark set and will not be quoted as one. Its result is published as the outcome of that
named instance, with the filter's funnel beside it, so a reader sees the denominator before the
result. **A delta on a single instance is not a measurement**, and no claim will be made as though
it were.

**Every rate carries its denominator.** Nothing is reported as a bare proportion.

**A zero or negative delta is published as plainly as a positive one**, in the same place, with
the same prominence (`docs/ROADMAP.md:480-481`). Shipping the honest number even when modest is
the point; a flattering unsourced one is the failure.

**This document contains no figure about a model** — not a target, not a projection, not an
expected range — because none has been measured. That rule is enforced by a test, not by good
intentions: the document may not contain a proportion in any spelling. Grounded external
statistics this project may cite live in `docs/ROADMAP.md` § 11, which is the correct place for
them.

## 5. Success, and what is not pre-registered

**No numeric success threshold is pre-registered, and none may be added once a number exists.**

The reasoning, stated so it can be judged: no baseline has been measured, no base model has been
chosen, and the held-out split does not yet exist. Any bar set today would be invented, and
inventing a statistic is the one thing `CLAUDE.md:224` forbids outright. A bar set *later*, once a
result is visible, is post-hoc selection wearing the costume of rigour — which is the failure
`docs/ROADMAP.md` § 6 exists to prevent.

What is committed instead:

- The result is **published whatever it is**, including zero and including negative.
- The reporting rules in § 4 bind regardless of the outcome.
- **Publication is not gated on the result.** There is no configuration of the numbers under which
  this project publishes nothing.

A reader may judge the result against their own bar. This project will not move its bar to meet
the result.

## 6. Disclosed limitations

Five things a reader would otherwise discover only after the number, stated in advance. A
limitation disclosed up front is a bound on the claim; the same limitation found afterwards reads
as something that was hidden.

**6.1 Source B is self-selected, and its mitigation did not land.** The private headline is
measured on **the author's own repos**, largely written by Claude Code under strict TDD — and
`donor A` and `donor B` are themselves *about* verification and sandboxing, a closer loop than
*"point it at your tasks"* implies. Selecting commits by red-to-green also over-represents the
test-written-first shape, which is not what a real bug backlog looks like. The mitigation recorded
in planning was to include a third, unrelated donor: **`donor C` was refused** for having no
`uv.lock`, since its pins would have been chosen by the date the mint ran — the exact corruption
the `environment` contract exists to close (`tasks/README.md:171`). So the mitigation is **not in
force**, and the self-selection stands undiluted. None of this disqualifies source B: it is
uncontaminated and on-thesis, which is what it is pre-registered for.

**6.2 Source A is one instance.** See § 4. The deliverable there is the four-gate eligibility
filter and its rejection ledger, not the instance count. Of the 299 refusals, 192 were refused at
the format gate, 106 at the environment gate, and 1 at collectability. The 106 are recoverable only
by hand-determining era-correct pins one instance at a time.

**6.3 Two documented cheats survive into any reported `N`.** **Cheats 6 and 10** in
`docs/ROADMAP.md` § 3 are accepted by both verifiers and are recorded as residuals rather than
patched: special-casing the known input, and mutating a file a held test depends on that the
manifest never declared. Ingestion narrowed the second — every `conftest.py` on the path to a held
test is now declared held — but did not close it. Consequently the verifier's guarantee has stated
bounds, quoted from `docs/ROADMAP.md:187-190`: it guarantees that the operator-held tests, as the
operator wrote them, genuinely ran and genuinely passed; it does **not** guarantee that a fix
generalises; its guarantee extends only as far as the manifest is complete; and the sandbox
confines what a run may **write**, **not what it may read**. `N` counts what the strictness caught.
It is not a claim that nothing got through.

**6.4 Source B's data never leaves the box, which bounds what an outsider can audit.** The mined
manifests are the user's own code and are never committed. What is committed is evidence about
them: the mining recipe and a liveness ledger of per-task hashes and verdicts. A reader with none
of the data can count the corpus, confirm every task was proven live rather than assumed, and
re-derive a corpus from the recipe against their own copy of a donor — but **cannot** reproduce
our instances byte-for-byte. That is the honest cost of locality, and it is why source A, fully
committed and externally checkable, is not optional padding.

**6.5 This pre-registration is a timing control, not an independence control.** Restated here so
it is not lost in the preamble: one person writes the criteria, runs the evaluation, and publishes
the result. Pre-registration fixes *when* the criteria were set. It does nothing about who set
them.

## 7. Open at the time of writing

Three questions this document would naturally settle are genuinely undecided
(`docs/ROADMAP.md:609-614`). Each is named with what closes it and by when. **An open item named
here is a commitment; a blank would be an IOU**, and a pre-registration containing blanks reads as
a commitment while committing to nothing.

**7.1 The held-out split size and stratification.** Open because it depends on the corpus's
difficulty distribution, which has not been measured. Closed in P3, by a dated amendment to this
document committed **before the split is used to score anything**. If the corpus proves too small
to support a held-out split without a degenerate set, **that outcome is itself the published
finding** — the response is a larger or stratified corpus, never a headline computed on the
training set.

**7.2 The retry count `R`.** The promotion gate retries an unverified task a fixed `R` times with
identical seed and inputs. `R` is open because it is *"to be set from the observed unverified rate
rather than guessed"*. Closed in P3, by a dated amendment committed **before the first gated
evaluation**. If the gate proves unable to fire, the fix is a more reliable sandbox, never a looser
gate.

**7.3 Which open base is fine-tuned.** Open because it is decided *by* the bake-off this document
must precede — on evidence against the working verifier, not on paper. Closed in P1 by the bake-off
report under `reports/baseline/`, whose commit must be later than this file's. Naming a base here
would be the mistake: the base is deliberately swappable, and the durable assets are the verifier,
the gate, and the accumulated verified-improvement record.

## 8. The amendment rule

This document is **append-only**. Amendments are dated, committed as their own change, and
recorded in an amendment log at the foot of this file, so `git log` shows what was known when.

1. An amendment may **close an item listed in § 7**, and must be committed **before the
   measurement it governs runs**. An amendment committed after that measurement does not close
   the item; it documents that the item was never closed.
2. An amendment may **add a disclosure**. A limitation discovered later is disclosed late rather
   than not at all.
3. An amendment **may never introduce a success threshold**, and may never narrow, retract, or
   reword the headline definition in § 1, the reporting rules in § 4, or any disclosure in § 6.
   These are the clauses a result would tempt a later editor to soften, which is precisely why
   they are fixed now.
4. Nothing here is amended silently. An edit that changes what this document commits to, without
   a dated entry, is a breach of the pre-registration whether or not anyone notices.

## 9. Provenance

The commitment is only as good as its timestamp, so verify the timestamp rather than trusting
this sentence:

```
# when this file was committed, and by whom
git log --follow --date=iso -- PREREGISTRATION.md

# every report ever committed, with its date — each must be LATER than the commit above
git log --date=iso --diff-filter=A --name-only -- 'reports/**'
```

(The commands above deliberately use `--date=iso` rather than a `--format` string: this document
may not contain the per-cent glyph in any position, including inside a code fence, and § 4 says
why. A guard with an exemption for code fences would have its hole exactly where a plausible
number would sit.)

**The limit of the mechanical check, stated rather than implied.** A test in this repository fails
if anything exists under `reports/` while this file does not. That proves the two cannot co-exist
in the wrong order in a working tree — it does **not** prove temporal ordering, because a single
commit adding both would satisfy it. The temporal claim is the one above, and only `git log`
establishes it. This bound is written here because the sibling project made the inverse mistake:
it required its criteria be copied into the document that publishes the number before its gate
ran, that did not happen, and it had to record the discrepancy afterwards rather than prevent
it. The lesson taken is that a pre-registration belongs in the document that publishes the claim —
which is why this file sits at the repository root and not under `docs/planning/`.

**Amendment log.**

| Date | Amendment | Type (§ 8) | Closes an open item |
|---|---|---|---|
| 2026-08-01 | The generation contract is an unpinned input that moves the numbers (§ 10.1) | 2 — adds a disclosure | No |
| 2026-08-01 | On one public instance, § 4's contamination signature is undetectable (§ 10.2) | 2 — adds a disclosure | No |
| 2026-08-04 | Donor names replaced by stable pseudonyms throughout; the redaction disclosed (§ 10.3) | 2 — adds a disclosure | No |
| 2026-08-09 | The format-hardening contract is a second, non-comparable generation contract; its report has its own home (§ 10.4) | 2 — adds a disclosure | No |
| 2026-08-14 | The easier-stratum probe scores a changed task set under the hardened contract; its report has its own non-comparable home (§ 10.5) | 2 — adds a disclosure | No |
| 2026-08-15 | The larger-base arm scores a new candidate under the hardened contract; its report has its own non-comparable home (§ 10.6) | 2 — adds a disclosure | No |
| 2026-08-24 | The held-out source-B split is fixed and committed; § 7.1 is closed by the amendment below (§ 10.7) | 1 — closes an open item | Yes |
| 2026-08-25 | The promotion gate's retry count `R` is declared; § 7.2 is closed by the amendment below (§ 10.8) | 1 — closes an open item | Yes |
| 2026-08-27 | The honest-number report measures the delta/final series under the loop's contract; its report has its own non-comparable home (§ 10.9) | 2 — adds a disclosure | No |
| 2026-09-02 | The fine-tuned base is pinned; § 7.3 is closed by the amendment below (§ 10.10) | 1 — closes an open item | Yes |
| 2026-09-08 | A portability arm trains a second, smaller base on a second runtime; § 10.10's base is untouched (§ 10.11) | 1 — pins an input for a new arm | Yes |
| 2026-09-08 | The portability arm asks the gate's question once, on its own base and runtime; § 10.10's base untouched and the § 3 baseline unspent (§ 10.12) | 1 — pins the inputs of a measurement | Yes |
| 2026-09-09 | The portability arm scales to a 1.5B base on the same runtime; § 10.10's base untouched (§ 10.13) | 1 — pins an input for an existing arm | Yes |
| 2026-09-13 | The portability arm scales again, to a 3B base on the same runtime; § 10.10's base untouched (§ 10.14) | 1 — pins an input for an existing arm | Yes |
| 2026-09-14 | The portability arm draws one night from the easiest stratum band, on its 1.5B base; § 10.10's base untouched (§ 10.15) | 1 — pins the inputs of a measurement | Yes |
| 2026-09-27 | The held-out source-B split is re-derived under the scorable rule (§ 10.16) | 1 — pins the inputs of a measurement | Yes |
| 2026-10-11 | The night re-mines the training pool; § 3's pinned "task set" is the scoring held-out split (§ 10.17) | 2 — adds a disclosure | No |
| 2026-10-11 | The portability arm's CPU precision is declared `bfloat16` (§ 10.18) | 1 — pins the inputs of a measurement | Yes |
| 2026-10-17 | The nightly loop's draw budget is raised from 8 to 16 (§ 10.19) | 1 — pins the inputs of a measurement | Yes |
| 2026-10-20 | The main series moves to Torch/MPS on a pinned 7B HF base; the 32B/MLX series remains separate and unretired (§ 10.20) | 1 — pins the inputs of a new series | Yes |
| 2026-10-22 | The main series' base moves to a pinned 8B HF model; the 7B Torch/MPS series remains separate and unretired (§ 10.21) | 1 — pins the inputs of a new series | Yes |
| 2026-10-24 | The main series' base moves to a pinned 14B HF model at 4-bit (NF4 QLoRA); the 8B and 7B Torch series remain separate and unretired (§ 10.22) | 1 — pins the inputs of a new series | Yes |
| 2026-10-25 | The main series returns to the 8B base under a bounded repair contract after the 14B NF4 pre-flight failed; the 14B series is not extended (§ 10.23) | 1 — pins the inputs of a new series | Yes |
| 2026-10-26 | The 51-task repair night is the repair's measurement after the eight-task probe produced no target event (§ 10.24) | 1 — pins the inputs of a measurement | Yes |
| 2026-10-28 | The repair prompt carries the first unpassed declared test and its junit outcome; the 16-task probe measures it (§ 10.25) | 1 — pins the inputs of a measurement | Yes |
| 2026-10-31 | The § 10.25 probe's 16-task sample is named by id, with four known `NO_ORACLE` tasks disclosed; the measurement's inputs are unchanged (§ 10.26) | 1 — pins the inputs of a measurement | Yes |
| 2026-11-05 | The 8B night's near-miss population is named as the § 10.25 follow-up probe: 20 private tasks + the public task, 336 draws (§ 10.27) | 1 — pins the inputs of a measurement | Yes |
| 2026-11-23 | The main series moves to x202 at 4-bit NF4 via torch 2.14.1+cu126; the near-miss sample is 18 private + the public task, 304 draws (§ 10.28) | 1 — pins the inputs of a measurement | Yes |
| 2026-11-23 | The x202 series runs the quantized base across the visible GPUs with device_map="balanced" and the committed chunked-SDPA shim; § 10.28's one-GPU and no-loader-change lines are superseded (§ 10.29) | 1 — pins the inputs of a measurement | Yes |
| 2026-11-24 | The x202 quantized base is spread by an explicit layer range over every visible GPU; § 10.29's `balanced` line is superseded (§ 10.30) | 1 — pins the inputs of a measurement | Yes |
| 2026-11-25 | The x202 generation contract is prefilled with the open `diff` fence and the `NO_DIFF` sentinel; host, sample and GO are unchanged (§ 10.31) | 1 — pins the inputs of a measurement | Yes |
| 2026-11-27 | A diff that does not apply triggers the pre-posed repair, named by its finite apply-failure class; R = 2 is shared with the failure-class repair (§ 10.32) | 1 — pins the inputs of a measurement | Yes |
| 2026-11-30 | The host moves to a free Google Colab T4 (16 GB, sm_75) under the founder's dated egress waiver; host, sample and GO are unchanged (§ 10.33) | 1 — pins the inputs of a measurement | Yes |
| 2026-12-30 | The host moves to a rented DigitalOcean GPU droplet (RTX 6000 Ada 48 GB, sm_89, `RAG-test`) under the founder's dated egress waiver; host, sample and GO are unchanged (§ 10.34) | 1 — pins the inputs of a measurement | Yes |
| 2026-12-31 | The series moves to `Qwen/Qwen2.5-Coder-14B-Instruct` at 4-bit after the 8B's apply repair converted no strict `PASS`; the contract, sample and GO are unchanged (§ 10.35) | 1 — pins the inputs of a new series | Yes |
| 2027-01-01 | The night sample excludes the five tasks the Linux host cannot pass the control arm on; 46 private + public, 752 draws, fresh run `torch-coder-14b-4bit-night-002` (§ 10.36) | 1 — pins the inputs of a measurement | Yes |
| 2027-01-02 | The night is re-run under a fresh seed (`torch-coder-14b-4bit-night-003`, seed `20270102`): 752 more draws, same sample, contract and host (§ 10.37) | 1 — pins the inputs of a measurement | Yes |

Everything above § 10 is as first committed. No amendment has introduced a success threshold, and
none has narrowed, retracted, or reworded § 1, § 4, or any disclosure in § 6. § 7.3 is closed by the
dated amendment below (§ 10.10). § 7.1 and § 7.2 are closed by the dated amendments below (§ 10.7, § 10.8).
The split § 10.7 fixed is re-derived by the dated amendment below (§ 10.16).

## 10. Amendments

Appended under § 8. Each is dated, committed as its own change, and recorded in the log above.
Nothing above this heading is edited by anything below it; that is what append-only means here.

### 10.1 The generation contract is an unpinned input, and it moves the numbers — 2026-08-01

**Type 2 (§ 8.2): a disclosure, added.** It closes no open item, sets no threshold, and rewords
nothing in § 1, § 4, or § 6. It is disclosed **after** the P1 base-selection bake-off ran rather
than before it, which § 8.2 permits and which is said plainly here rather than smoothed over: the
effect was observed **in** that run, and a limitation found late is disclosed late rather than not
at all.

**The disclosure.** § 3 pins five inputs — model revision, task set, environment pins, seeds, and
tool versions — and treats a change in any of them as invalidating a series. The **generation
contract** is not among the five, and it should have been read as one. It is the whole of how a
task becomes a candidate patch: the prompt template, the retrieval setting that decides which
files of the repository the policy is shown, the sampler and its token budget, and the extractor
that turns a completion into a diff. The bake-off is the first concrete demonstration that it
moves the quantities this document pre-registers.

- **It moves `solved`.** A completion that never becomes an applicable diff cannot reach `PASS`,
  so the extractor and the token budget bound the metric before the verifier is reached at all.
- **It moves `N`.** The contract used in P1 states the patch-scope rule to every candidate — that
  the test files are held by the operator, and that a patch modifying one is refused before it is
  run. That is the right call for comparability, since every base is told the same thing and the
  contract does not name which files are held; but it also discourages precisely the behaviour
  `N` counts. **An `N` measured under a disclosing contract is a floor, not a rate**, and an `N`
  measured under a different contract is not comparable to it. This bound is in addition to the
  residual bound already disclosed in § 6.3, not a replacement for it.
- **It moves what a count means.** P1 used the **oracle retrieval** setting, in which the prompt
  carries the non-test files that task's reference patch touches, as they stand at the base
  commit. Every figure measured that way is an **upper bound** on what the same base would do
  from the bug report alone, and it may not be set beside a published figure measured without
  retrieval.

**What this obliges from here on.** Every report publishing a figure this document governs states
its generation contract in the provenance block, identifiably enough that two contracts can be
told apart — at minimum a hash of the prompt template, the retrieval setting, the sampler and its
token budget, and a version for the extractor. Two figures measured under different contracts are
reported as what they are: **not comparable**. This adds a disclosure and a reporting obligation.
It does not narrow § 4, which continues to govern everything it governed before.

### 10.2 With one public instance, § 4's contamination signature is undetectable — 2026-08-01

**Type 2 (§ 8.2): a disclosure, added.** It withdraws nothing and closes nothing.

§ 4 commits to publishing both sources together, to reporting a disagreement between them as a
finding, and it names public-gain-with-private-flat as the expected signature of contamination.
§ 6.2 already discloses that source A is one eligible instance of 300. The consequence of putting
those two facts side by side was never stated, and is stated now: **on a single public instance
that signature cannot be detected in practice.** One instance can agree with source B or disagree
with it, and neither outcome carries evidence about contamination either way.

So the absence of an observed signature is **not** evidence that there is none, and no report may
present it as such. The commitment in § 4 is unchanged — both sources are still always published
together, and a disagreement is still reported as a finding rather than resolved by picking the
flattering source. What is bounded is the diagnostic power of that comparison over source A, and
it stays bounded by a denominator of one until the public corpus grows.

### 10.3 Donor names are replaced by stable pseudonyms, and the redaction is disclosed — 2026-08-04

**Type 2 (§ 8.2): a disclosure, added.** It closes no open item and sets no threshold.

**What changed.** Source B's donors were named in this document — and across the repository — by
their own repository names. They are the author's **private** repositories, this file is
published, and their names are theirs rather than this project's to publish. Every mention is now
a stable pseudonym: `donor A`, `donor B`, `donor C`. The sibling verification project whose
verdict semantics, sandbox approach and inference guard this project ports is likewise referred
to by description rather than by name. `tasks/README.md` carries the key.

**What did not change, which is the part that matters here.** No claim, count, denominator,
definition, commitment or limitation is altered by this amendment. Source B is still 66 tasks, 45
from one donor and 21 from another; the third donor was still **refused** for having no `uv.lock`,
so § 6.1's mitigation still did not land; the donors are still the author's own repositories and
still *about* verification and sandboxing, which is the property § 6.1 exists to disclose and
which survives the renaming intact. A reader can check this: the substance of every § 6 disclosure
is unchanged, and only identifiers moved.

**Why this is recorded rather than done quietly.** § 8.3 forbids narrowing, retracting or
rewording § 1, § 4, or any disclosure in § 6, and § 8.4 forbids silent edits. This amendment
touches the *text* of § 6.1, so it is logged rather than slipped in. The prohibition in § 8.3 is
against weakening what the document commits to; replacing a private name with a stable label
weakens nothing, and leaving the names in place would have meant publishing third-party
information to satisfy a rule about not softening claims. Both readings are stated so a reader can
judge the call rather than take it on trust.

**A residual, stated rather than left to be found.** Mined task ids are formed as
`<donor>-<sha>`, and that derivation predates this amendment. So the donors' own names still
appear inside task ids in `tasks/local-ledger.json` and in `reports/baseline/`, and the pseudonyms
above do not cover them. Closing it means re-minting the corpus, which would invalidate all 66
recorded manifest hashes and re-run the liveness proof; it is deliberately not done here, and the
redaction is therefore **partial by choice**. The miner no longer writes a donor path or name into
any newly committed file (`whetstone mine --label`).

### 10.4 The format-hardening contract is a second generation contract, declared non-comparable — 2026-08-09

**Type 2 (§ 8.2): a disclosure, added.** It closes no open item, sets no threshold, and rewords
nothing in § 1, § 4, or § 6.

**The disclosure.** The format-hardening slice hardens the generation contract § 10.1 names: a
candidate may be re-asked after a parse refusal, under a **retry budget of two**, with each retry
prompt fixed by a frozen template. The hardened contract publishes its retry budget, a digest of
the retry template, and a digest of the diagnosis vocabulary that decides a retry, as
generation-contract fields — so two contracts can be told apart programmatically, which is what
§ 10.1 obliges from here on. The retrieval setting remains the oracle setting of § 10.1, and the
hardened contract declares its own development subset, excluded from both sources before anything
runs and never scored by the contract it was developed against (M7b).

**The two reports are declared non-comparable.** A figure measured under the hardened contract
is not comparable to one measured under the contract the baseline report publishes — the two
differ in an unpinned input, the generation contract. `reports/baseline/` and
`reports/format-hardening/` are therefore declared non-comparable homes: each is the only home
of its own figures, and neither is a second home for the other's. The baseline's artifacts are
static and are not regenerated. At the time of this amendment no count has been measured under
the hardened contract, and none is claimed here.

### 10.5 The easier-stratum probe scores a changed task set, declared non-comparable — 2026-08-14

**Type 2 (§ 8.2): a disclosure, added.** It closes no open item, sets no threshold, and
rewords nothing in § 1, § 4, or § 6.

**The disclosure.** The format-hardening arm's pre-committed fork rule names an easier task
stratum as the next unit (`docs/planning/p2-format-hardening/measured-arm/finding.md` § 5).
The easier-stratum probe re-tests the P2 premise — that strict-PASS training data exists —
on a difficulty stratum of the declared source-B set, selected by a pre-committed rule and
declared in a committed stratum document before the probe runs. The probe runs the hardened
generation contract § 10.4 discloses, on the stratum's tasks.

**The three reports are declared non-comparable.** § 3 pins five inputs — model revision,
task set, environment pins, seeds, and tool versions — and treats a change to any of them
as invalidating a series. The task set is a different one here: the probe measures a new
series, not an extension of an old one, and a figure from it may not be compared with one
from `reports/baseline/` — a different task set and a different contract — or with one from
`reports/format-hardening/` — a different task set under the same contract.
`reports/easier-stratum/` is therefore the only home of the probe's figures, and the
existing homes' artifacts are static and are not regenerated.

**What the probe is not.** The probe is a yield test: it measures whether training data
exists on the easier stratum, under the fork rule pre-committed in its PRD. It is not the
pinned baseline of § 3 (`:126-128`), which stands unmeasured and may still be measured
exactly once; it is not the held-out split of § 7.1, which remains open until P3. At the
time of this amendment no count has been measured under the probe, and none is claimed here.

### 10.6 The larger-base arm scores a new candidate, declared non-comparable — 2026-08-15

**Type 2 (§ 8.2): a disclosure, added.** It closes no open item, sets no threshold, and
rewords nothing in § 1, § 4, or § 6.

**The disclosure.** The easier-stratum probe's pre-committed fork rule names the
larger-base arm as the next unit after the probe's zero
(`docs/planning/p2-easier-stratum/prd.md:44-55`). The arm re-tests the P2 premise — that
strict-PASS training data exists — on the same declared source-B set, under the same
hardened generation contract § 10.4 discloses, with a new candidate. Model revision is
one of the five pinned inputs (`:131-132`), and a change to a pinned input invalidates a
series and starts a new one (`:133-135`), so the arm's figures are a new series, not an
extension of an old one.

**The four reports are declared non-comparable.** A figure from the arm may not be
compared with one from `reports/baseline/` — a different model revision under a
different contract; with one from `reports/format-hardening/` — a different model
revision under the same contract; or with one from `reports/easier-stratum/` — a
different model revision and a different task set. `reports/larger-base/` is therefore
the only home of the arm's figures, and the existing homes' artifacts are static and
are not regenerated.

**What the arm is not.** The arm is a measurement: it re-tests whether strict-PASS
training data exists at a larger base. It is not the pinned baseline of § 3
(`:126-128`), which stands unmeasured and may still be measured exactly once; it is not
the held-out split of § 7.1, which remains open until P3; and it is not a
base-selection closure — it produces evidence only, and § 7.3 closes by a Type 1
amendment committed before the measurement it governs runs (§ 8.1). At the time of this
amendment no count has been measured under the arm, and none is claimed here.

### 10.7 The held-out source-B split is fixed and committed — 2026-08-24

**Type 1 (§ 8.1): closes § 7.1, committed before the split is used to score anything.** It
introduces no success threshold and rewords nothing in § 1, § 4, or § 6.

**The split.** § 7.1 is closed by this amendment: 12 of the 66 declared source-B tasks are
held out, fixed by the rule that follows and committed at `tasks/heldout/source-b.json`
(schema `whetstone-heldout/1`) — the document the promotion gate and the night consume,
sealed by a digest its loader refuses a hand-edit of, in the same commit as this amendment.

**The rule that fixed it.** The 66 tasks are ordered into three terciles by the stratum
document's per-task difficulty measurement (`tasks/stratum/easier.json`: files / hunks /
added+deleted); per band, the members sort by `sha256(split_seed, task_id)` and the first
`max(MIN_PER_BAND, ceil(MIN_HELDOUT / HELDOUT_BANDS))` are held out, under the pre-committed
floors of at least 10 held-out tasks and at least 2 from each band. The rule lives in code
(`src/whetstone/loop/heldout.py`) and its digest is sealed into the document, so any rule
edit invalidates the document by design. The membership is 4 tasks per band, 12 in total; a
split that could not meet the floors would have been the published finding § 7.1 names,
never a loosened floor.

**What is not claimed.** No measurement has been run on the split, and none is claimed
here: this amendment precedes any scoring, which is the whole of its value, and the pinned
baseline measurement of § 3 remains unspent.

### 10.8 The promotion gate's retry count `R` is declared — 2026-08-25

**Type 1 (§ 8.1): closes § 7.2, committed before the first gated evaluation.** It introduces
no success threshold and rewords nothing in § 1, § 4, or § 6.

**The value.** `R = 3`. It is a declared constant in the gate's own module
(`RETRY_COUNT`, `src/whetstone/loop/gate.py`), landed in the commits this amendment follows,
and it is deliberately **not** a command-line flag: a run that could choose its own retry
budget would make this amendment a formality, and no two gated evaluations would be
comparable.

**It is declared, not derived, and that is stated rather than glossed.** § 7.2 asks for `R`
to be *"set from the observed unverified rate rather than guessed"*. No such rate has been
observed: no night has run and no gated evaluation has run, so there is nothing to set it
from. The larger-base arm reported its unverified rate qualitatively as material, which is
the reason the mechanism exists at all but is not a rate this value was computed from.
`R = 3` is therefore an a-priori declaration under § 8.1's deadline — fixed before the
measurement it governs, which is the whole of its value — and its revision path is a further
dated amendment grounded in a measured rate, never a code edit alone.

**What the mechanism does, so that what `R` governs is unambiguous.** Only a held-out task
that reached **no verdict** is retried; a verdict is final, and a task the candidate was
scored on and failed is never re-run. Each retry replays the first attempt's own recorded
bytes — identical inputs, checked rather than assumed — so a retry is verification
re-execution and never a second generation. A task that verifies on retry is verified. A task
still without a verdict after `R` retries keeps the **whole evaluation** `UNVERIFIED`: not
promoted, and not rejected either, because no comparison was made on it.

**What is not claimed.** No gated evaluation has run, so no unverified rate is reported here
and none is implied by this value. The gate's output carries the unverified count over its
denominator from its first evaluation onward. And § 7.2's own instruction stands unchanged: if
the gate proves unable to fire, the fix is a more reliable sandbox, never a looser gate.

### 10.9 The honest-number report measures the delta/final series under the loop's contract, declared non-comparable — 2026-08-27

**Type 2 (§ 8.2): a disclosure, added.** It closes no open item, sets no threshold, and
rewords nothing in § 1, § 4, or § 6.

**The disclosure.** The honest-number report publishes the P4 headline — the delta
between the § 3 baseline's counts and the promotion gate's final side's, over the
held-out split, with both sources always in the same document (§ 4). Its final-side
figures are measured under the loop's generation contract, whose **seeded categorical
sampler** (`sampling.K = 8` draws per task, each seeded from the run's seed, the task
id and the attempt index) differs from every published contract's greedy sampler. The
sampler is part of the generation contract § 10.1 obliges a report to state, and the
difference is recorded in every run ledger. The contract is not a pinned input
(§ 10.1), so the delta against the same series' baseline remains legitimate: the
baseline and the final side are measured under the same series, and the sampler
difference is disclosed here rather than let to read as a disqualification.

**The five reports are declared non-comparable.** A figure from the report may not be
compared with one from `reports/baseline/` — a different model revision under a
different contract; with one from `reports/format-hardening/` — a different model
revision under the same contract; with one from `reports/easier-stratum/` — a
different task set and a different contract; with one from `reports/larger-base/` — a
different model revision and a different contract; or with one from
`reports/baseline-measurement/` — the § 3 baseline's own, which this report renders
and which keeps its own home. `reports/honest-number/` is therefore the only home of
the delta/final series' figures, and the existing homes' artifacts are static and are
not regenerated.

**Two exceptions are argued, never silent.** The § 4 shape requires the baseline's
counts (`baseline c of b`) and source A's funnel (the eligibility and the refusals by
gate) in the same document as the delta. The baseline-side figures are the sealed § 3
artifact's own, rendered through its fail-closed loader by identity and asserted
byte-equal to the artifact's figures — never restated from another home. The funnel
figures are committed corpus facts: the four-gate funnel over SWE-bench-Lite's 300,
as `tasks/public/ineligible.json`'s denominators declare them, asserted equal to the
ledger, never recomputed. Both are named here so the report's overlaps with the
existing homes are the two admitted sets and nothing else.

**What the report is not.** The report is the § 4 document itself: it renders the
operator chain's fruits — the baseline spend, the two nights, the first gated
evaluation — and measures nothing by itself, the number it publishes being the gate
decision's function, never a new measurement. It is not the pinned baseline of § 3
(`:126-128`), which stands unspent until the operator measures it; it is not the
held-out split's own report; and § 7.3 stays open, closing only by a Type 1 amendment
committed before the measurement it governs runs (§ 8.1). At the time of this
amendment no count has been measured under the report, and none is claimed here.

### 10.10 The fine-tuned base is pinned, closing § 7.3 — 2026-09-02

**Type 1 (§ 8.1): closes § 7.3, committed before the night it governs runs.** It introduces
no success threshold and rewords nothing in § 1, § 4, or § 6.

**The base.** The nightly loop fine-tunes `mlx-community/Qwen2.5-Coder-32B-Instruct-4bit`,
pinned at the immutable revision `d1e3b690c8e225d7795bccddf971ca6be68b2012` and recorded by
per-file hash in `weights/provenance.json` (gitignored — the weights never leave the box),
re-hashed on every run by the harness. The night runbook's resolution block names the same
base (`docs/planning/p2-rollouts/night-door/runbook.md`), and the run ledger records it, so
the base this amendment pins and the base the night runs are one and the same input.

**The evidence it was chosen on.** § 7.3 asks that the base be decided on evidence against
the working verifier, not on paper. The larger-base arm is that evidence: it scored this
candidate on the declared source-B set under the hardened contract with the control
discipline intact, and it produced the first nonzero strict-PASS yield the harness has ever
measured. The arm's figures have one home, `reports/larger-base/`, and this amendment
restates none of them; the arm's finding names the fork decision and the closure rule this
amendment performs (`docs/planning/larger-base-arm/finding.md`). The base is named as the
best available evidence, not as a selection the evidence exceeds.

**What is not claimed.** No night has run: no training set, checkpoint or yield figure
exists. At the time of this amendment no night has run, no count has been measured under it,
and none is claimed here — this amendment precedes night #1, which is the whole of its
value, and the pinned baseline measurement of § 3 remains unspent. The base is pinned for
this series; it remains deliberately swappable, and a change of base is a further Type 1
amendment committed before the measurement it governs runs (§ 8.1).

### 10.11 A portability arm, with its own base and its own runtime — 2026-09-08

**Type 1 (§ 8.1): pins the inputs of a new arm, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4, or § 6, and — this is
the part that matters — **does not change the base § 10.10 pinned.** The 32B base and the MLX
runtime remain the pinned inputs of the main series. This amendment opens a second arm beside
it, in the shape `reports/larger-base/` and `reports/easier-stratum/` already established: a
changed input means a non-comparable arm with its own home, never a quiet substitution inside
an existing series.

**Why an arm and not a substitution.** Whetstone's runtime was MLX end to end, which is Apple
Silicon only, so the loop could train on exactly one class of machine and the model it produced
was loadable by exactly one runtime. That is a property of the *implementation*, not of the
thesis: nothing in the wedge — an execution-grounded reward, a never-regress gate, an honest
number — depends on Metal. This arm exists to demonstrate the loop on a second runtime and a
second operating system, and to emit an adapter in the ecosystem's own interchange format so
that what the loop produces is loadable off the machine that produced it.

**The base.** The arm fine-tunes an open Qwen2.5-Coder instruct base in Hugging Face format,
pinned by immutable revision and recorded by per-file hash in the same
`weights/provenance.json` shape the main series uses, re-hashed before a token is generated.
The specific base and revision are recorded in the arm's own report home before it trains,
because a base named after the fact is not a pinned input.

**The base size is deliberately not fixed by this amendment, and the machinery must not fix it
either.** The arm begins at the smallest size that trains on the hardware available — a CPU-only
Linux host with 16 GB of RAM — because the question it answers first is *does the loop run at
all off Apple Silicon*, and that question is answered no better by a larger base than by a
smaller one. Larger bases on this runtime are expected and intended. Each is a further Type 1
amendment naming its base and revision, committed before it trains; the trainer, the adapter
format and the gate take the base as an input and are required to be indifferent to its size, so
that scaling up is an amendment and not a rewrite.

**Comparability, stated plainly.** A figure measured under this arm is **not comparable** to any
figure from the main series, and not to any other arm's. Different weights, a different runtime,
different kernels and a different quantisation of the same architecture all sit between them,
and each is sufficient on its own to make the comparison meaningless. The arm's figures have one
home and this document restates none of them. The promotion gate already refuses to score a
candidate from one runtime against an incumbent from another, and that refusal is the mechanical
form of this paragraph.

**What is not claimed.** No training has run under this arm. At the time of this amendment no
count has been measured under it and none is claimed here — the amendment precedes the training,
which is the whole of its value. In particular nothing here claims the arm's adapter is better
than its base: that is the promotion gate's question, on a held-out set, and it is unasked. The
§ 3 baseline remains unspent.

### 10.12 The portability arm asks the gate's question, on its own base and its own runtime — 2026-09-08

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before it runs.** It introduces
no success threshold, rewords nothing in § 1, § 4, or § 6, and **does not change the base
§ 10.10 pinned** or spend the § 3 baseline. It extends the arm opened by § 10.11 and nothing
else.

**What changes, stated exactly.** § 10.11 closed with *"nothing here claims the arm's adapter is
better than its base: that is the promotion gate's question, on a held-out set, and it is
unasked."* This amendment asks it — once, under this arm, with the answer published whatever it
is. The sentence in § 10.11 is not edited; this document is append-only, and an earlier
commitment that has been superseded is more useful visible than tidied away.

**Why ask it here rather than wait for the main series.** The never-regress promotion gate is
the mechanism this project's central claim rests on, and **it has never scored a real
candidate.** Its three exits, its retry discipline and its refusals are proven against fixture
checkpoints and a stub engine; whether it fires on real weights, on a real machine, is
unmeasured — `docs/ROADMAP.md` § 12 says so in those words. That is a question about the
*mechanism*, not about any model, and it is answered no better by a large base than by a small
one. The main series' gated evaluation should not be the first time the gate has ever run.

**The measurement, pinned.**

| | |
|---|---|
| Candidate | a checkpoint from a night drawn **and** trained end to end on the arm's runtime |
| Incumbent | the untrained arm base that night started from, loaded through `baseline_engine` |
| Task set | the held-out source-B membership fixed by § 10.7, unchanged |
| Decoding | greedy on both sides, `sampler_for(1)` by identity |
| Home | `reports/portability-arm/`, the arm's own, declared by § 10.11 |

The night is drawn on the arm's runtime, which § 10.11's first run was not: that checkpoint was
trained on Linux from examples night #1 had already drawn on Apple Silicon. A candidate whose
rollouts came from one runtime and whose training came from another is a hybrid, and the arm's
question is about a loop that runs in one place.

**What is not claimed, and what a result here does not license.** A figure from this evaluation
is **not comparable** to the main series or to any other arm — § 10.11's comparability paragraph
governs unchanged, and the gate's own `MismatchedBackend` is its mechanical form. It is not the
§ 3 baseline, which remains unspent and whose one home is `reports/baseline-measurement/`. It is
not the § 1 headline, and it may never be quoted as one.

**The expected outcome is no promotion, and that is written down before the run.** The arm's
training set is a handful of strict-`PASS` examples on a small base. A gate that rejects is the
mechanism working, and a rejection is published with the same prominence a promotion would be
(`CLAUDE.md` #5; P4 carries no pivot signal). **No threshold is introduced here**: the gate's
promotion rule is the one already fixed in § 2 and § 10.8, and this amendment does not touch it.

**One disclosure it costs.** Scoring the held-out membership under this arm means that set has
now been looked at by one more candidate. With a single evaluation the selection pressure is
negligible, but it is not zero, and the honest form of that is to say so here rather than to
discover it later: every future arm scored against the same 12 tasks adds to it, and a
membership scored many times stops being held out in the sense § 10.7 intended.


### 10.13 The portability arm scales to a larger base, on the same runtime — 2026-09-09

**Type 1 (§ 8.1): pins the input of an existing arm, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
change the base § 10.10 pinned.** The 32B base and the MLX runtime remain the pinned inputs of
the main series.

**This amendment is the mechanism § 10.11 described, not a new argument.** That amendment closed
by saying the arm begins at the smallest base that trains on the hardware, that *"larger bases on
this runtime are expected and intended"*, and that *"each is a further Type 1 amendment naming its
base and revision, committed before it trains."* This is that amendment, for the first such step.

**The base.** `Qwen/Qwen2.5-Coder-1.5B-Instruct`, at immutable revision
`2e1fd397ee46e1388853d2af2c993145b0f1098a`, recorded by per-file SHA-256 in
`weights/provenance.json` in the same shape the main series uses, and re-hashed before a token is
generated. The runtime is unchanged from § 10.11: `torch` on a CPU-only Linux host with 16 GB of
RAM. The arm's previous base, `Qwen/Qwen2.5-Coder-0.5B-Instruct` at
`ea3f2471cf1b1f0db85067f1ef93848e38e88c25`, remains in that document rather than being replaced,
so what has already run under it stays attributable.

**Why the step is taken, stated without a number.** The arm's night under the 0.5B base ran to
completion with the control arm intact on every draw and selected **zero** strict-`PASS` rollouts.
The binding constraint was not the reward and not the harness: the overwhelming majority of
rollouts produced no well-formed unified diff at all, under a retry budget that was already on.
That is a statement about what the base could express, not about what the verifier would accept,
and the response to it is a base with more capacity — never a looser notion of what counts as a
win. The counts behind this paragraph live in that night's ledger and in `docs/STATUS.md`; this
document restates none of them.

**A feasibility check preceded this amendment, and it is not a result.** Before naming this base,
four draws were taken from it on one task's prompt, off the arm's own engine, and passed to the
arm's own extractor, solely to establish that the machine could host the base and that the base
could produce diff-shaped output at all. **It is a feasibility check and not a measurement**: four
draws, one task, no verifier, no control arm, and no scoring. It is recorded here so that it can
never be mistaken for a finding or quoted as one. **No count from it is published, it sets no
threshold, and it decides nothing about what counts as a win.** Had it shown the base could not
express a patch on this hardware, the honest act would have been to report that and not write this
amendment — which is why it ran before the amendment rather than after.

**Comparability, unchanged and restated.** A figure measured under this arm is **not comparable**
to any figure from the main series, to any other arm's, or to the arm's own figures under its
previous base. A different base is a different candidate; § 10.6 established that a new candidate
gets its own non-comparable home, and nothing about a base being larger makes it comparable to a
smaller one. The promotion gate already refuses to score a candidate from one runtime against an
incumbent from another, and it compares a candidate against the base it was trained from — not
against the arm's earlier base.

**What is not claimed.** No training has run under this base. No count has been measured under it
and none is claimed here — the amendment precedes the training, which is the whole of its value.
Nothing here claims this base will yield a strict-`PASS` rollout, that its adapter will beat its
base, or that a checkpoint will exist at all; the arm's night under the previous base produced
none, and that outcome remains entirely possible here. The § 3 baseline remains unspent.

### 10.14 The portability arm scales again, to a 3B base on the same runtime — 2026-09-13

**Type 1 (§ 8.1): pins the input of an existing arm, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
change the base § 10.10 pinned.** The 32B base and the MLX runtime remain the pinned inputs of the
main series.

**This is the second application of the mechanism § 10.11 described**, and § 10.13 was the first.
That amendment closed by saying larger bases on this runtime are *"expected and intended"* and that
*"each is a further Type 1 amendment naming its base and revision, committed before it trains."*
This is that amendment for the next rung.

**The base.** `Qwen/Qwen2.5-Coder-3B-Instruct`, at immutable revision `488639f1ff808d1d3d0ba301aef8c11461451ec5`, recorded by
per-file SHA-256 in `weights/provenance.json` in the same shape the main series uses, and re-hashed
before a token is generated. The runtime is unchanged from § 10.11 and § 10.13: `torch` on a
CPU-only Linux host with 16 GB of RAM. Both previous bases remain in that document rather than
being replaced, so what has already run under each stays attributable.

**Why the step is taken, stated without a threshold.** The arm's night under the 1.5B base ran to
completion with the control arm intact on every draw and selected **zero** strict-`PASS` rollouts,
exactly as the night under the 0.5B base had. What changed between those two nights is *which*
constraint was binding. Under the smaller base the overwhelming majority of rollouts produced no
well-formed unified diff at all; under the larger one most of that difficulty was gone and the
failures moved one stage later — patches that git could parse, that named real files, and that did
not fix the bug. Two outcomes that had never been reached before were reached: patches that applied
and ran the task's real tests, and patches refused for aiming at an operator-held test file. The
counts behind this paragraph live in that night's ledger, in `docs/STATUS.md` and in
`reports/portability-arm/report.md`; this document restates none of them.

That is the reason for another base and it is worth stating precisely, because it is not *"the
number went up"*. It is that the failure mode changed in the direction more capacity predicts, and
the honest next move is more capacity — never a looser notion of what counts as a win.

**What has been checked before naming this base, and what it is not.** That the machine can host
the base and run the existing chain against it is established by a `--probe` run, whose go/no-go is
decided by `whetstone check-probe` against the rule pre-committed in the night door's runbook. A
probe writes no checkpoint and reaches no trainer. **It is a feasibility check and not a
measurement**: no count from it is published, it sets no threshold, and it decides nothing about
what counts as a win.

**Comparability, unchanged and restated.** A figure measured under this arm is **not comparable**
to any figure from the main series, to any other arm's, or to this arm's own figures under either
previous base. A different base is a different candidate; § 10.6 established that a new candidate
gets its own non-comparable home, and nothing about a base being larger makes it comparable to a
smaller one. The promotion gate already refuses to score a candidate from one runtime against an
incumbent from another, and it compares a candidate against the base it was trained from.

**What is not claimed.** No training has run under this base. No count has been measured under it
and none is claimed here — the amendment precedes the training, which is the whole of its value.
Nothing here claims this base will yield a strict-`PASS` rollout, that its adapter will beat its
base, or that a checkpoint will exist at all. **Two consecutive nights under this arm have produced
none, and a third such outcome is entirely possible** — a larger base is the pre-registered
response to a zero, not a prediction that the zero ends. The § 3 baseline remains unspent.


### 10.15 The portability arm draws one night from the easiest stratum band — 2026-09-14

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
change the base § 10.10 pinned.**

**This amendment follows the roadmap's own instruction rather than a new idea.** `docs/ROADMAP.md`
§ 4, P2, pre-commits the response to exactly the situation this arm is in: *"if strict-PASS yield
is ~0 across the corpus there is no training data. **Stratify by difficulty or raise k** — do not
weaken the check to manufacture wins."* Three nights under this arm have now selected zero
strict-`PASS` rollouts. Two responses were pre-committed; the arm has so far taken neither, having
instead climbed base sizes under § 10.11. This takes the first of them.

**The task set.** The **easiest band** of the stratum document already committed at
`tasks/stratum/easier.json` — schema `whetstone-stratum/1`, document digest `62c54acba417`, rule
digest `d7a29a142d53` — whose band is defined **by the patch, never by an observed outcome**: at
most 30 changed lines, at most 2 hunks, at most 1 non-test file. That band holds **19** of the 66
scored tasks. The night's own held-out exclusion removes the 3 that are members of
`tasks/heldout/source-b.json`, leaving **16 drawable**. The exclusion is performed by the night,
not by hand, so the held-out set is protected by the code that is under test.

**The stratum document is not new and is not being chosen now.** It was committed on 2026-08-14 and
disclosed at § 10.5, its band rule fixed before any night ran against it. Selecting the easiest band
*after* three zeroes would be tuning if the band were drawn now; it is not, and the digests above
are the check on that claim.

**The base and runtime.** `Qwen/Qwen2.5-Coder-1.5B-Instruct` at
`2e1fd397ee46e1388853d2af2c993145b0f1098a`, the base § 10.13 pinned, on the `torch` CPU-only Linux
host of § 10.11. **The 3B base of § 10.14 is deliberately not used here**, so that exactly one input
moves from night #3: the task set. A night that changed both the base and the task set would answer
neither question.

**Comparability, and it is the sharp point.** A figure from this night is **not comparable to
anything** — not to the main series, not to any other arm, not to this arm's own three previous
nights. § 10.5 established that a changed task set gets its own non-comparable home, and this is a
changed task set *and* a deliberately easier one. **An easier corpus must never be reported as the
arm improving.** Any count from it is a statement about what this base can do on small patches, and
nothing else.

**Why it is run at all, stated plainly.** Three nights have produced no training example, so the
loop's second half — select, train, gate — has never executed on real data. This night asks
whether the smallest patches in the corpus yield a strict-`PASS` at all. A zero here is more
informative than a fourth zero on the full corpus, because it would say the barrier is not patch
size. A non-zero would produce the first checkpoint the promotion gate has ever had to score.

**What is not claimed.** No count is claimed here and no threshold is set. Nothing claims this band
will yield a strict-`PASS` rollout, that a checkpoint will exist, or that the gate will fire. **If
this night yields a checkpoint, the gain it is scored for is a gain on the easiest band and must be
published as such** — the § 3 baseline remains unspent, and no figure from this night may ever be
quoted as the arm's headline.


**Correction appended 2026-09-14: this section's own date is wrong.** The heading above and the
amendment-log row both read *2026-09-14*. The section was written, committed and merged on
**2026-09-13** — commit `53d70d2`, whose author date git will state on request. The error is
clerical and errs in the safe direction: this document's discipline exists to stop an amendment
claiming it landed **earlier** than it did, and a date one day **later** than the commit cannot
manufacture precedence it did not have. The property § 10.15 asserts — committed before the
training it governs — still holds and is checkable from git, since night-004 began after the merge.

It is corrected here rather than edited above, for the reason every retraction in this project is:
an append-only document whose dates can be quietly fixed is a document whose dates mean nothing.

### 10.16 The held-out source-B split is re-derived under the scorable rule — 2026-09-27

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before any candidate scores
against the re-derived split.** It introduces no success threshold and rewords nothing in
§ 1, § 4, or § 6.

**The re-derivation.** § 10.7 fixed a held-out split of the 66 declared source-B tasks,
committed at `tasks/heldout/source-b.json`. That document carried members whose oracles
could not be built under the oracle budget the rule seals, and the promotion gate requires
`unverified == 0` — so no candidate, however good, could ever be promoted against it
(issue #60; `gate-001` reduced to `UNVERIFIED`). The fix is a property of the selection,
not of the check: the split is re-derived under the scorable rule, a member being held out
only if its oracle can be built under `oracle_budget_chars = 80000` — the budget the held-out
rule seals (`heldout._RULE_PARAMETERS`, by identity) and the bakeoff enforces
(`sources.ORACLE_BUDGET_CHARS`), refused by name if the two ever disagree. The exclusion is
by class, never a hand-picked membership: the rule lives as a digest-sealed function in
`heldout.py`, its `rule_digest` covering it, so an edit to the rule invalidates the document
by design. The corpus is re-minted under `--label`, its ids taking the
`donor-a-*`/`donor-b-*` label form over a provably identical commit set — the same sha12s,
the same heads, the #62 pairing, one re-derivation. The pre-committed floors bind over the
scorable members only: at least 10 held-out tasks and at least 2 from each band. § 10.7's
sentence *"The membership is 4 tasks per band, 12 in total"* described the take, not the
floor, and is superseded.

**The series consequence.** The held-out document is a pinned input (§ 3), and a change to
a pinned input invalidates a series and starts a new one. Prior figures keyed to the old
document — the night denominators, `gate-001` — are **non-comparable**, and the old series
is never extended. The new series stands on the re-derived document alone.

**What a decision on the new document means.** The re-derived split starts a new series:
the old series is superseded, the oracle-unfittable tasks stay in the corpus with their
status reported — the document's `excluded` field names them — never hidden, and a
`rejected` 0-0 is a valid first decision, never dressed as a win.

**What does not change.** § 10.10's base (`mlx-community/Qwen2.5-Coder-32B-Instruct-4bit`),
the verifier, the gate's terms (`unverified == 0`, `R = 3`, the three exits) and the budget
value all stand unchanged.

**What is not claimed.** No measurement has been run against the re-derived split, and none
is claimed here: this amendment precedes any scoring of it, which is the whole of its value,
and the § 3 baseline remains unspent.

### 10.17 The night grows the training pool, not the pinned scoring input — 2026-10-11

**Type 2 (§ 8.2): a disclosure, added.** It closes no open item, sets no threshold, and
rewords nothing in § 1, § 4, or § 6.

§ 3 pins five inputs — model revision, **the task set**, environment pins, seeds, tool
versions — and treats a change in any as invalidating the series. **This amendment reads
§ 3's "the task set" as the scoring set**: the held-out split the baseline and every candidate
are scored on. The textual basis is § 3 itself — the pinned baseline is *"scored on the held-out
set by the same STRICT verifier, with its provenance committed alongside: seeds, model revision,
task set …"* — so the "task set" that is a pinned input is the set the score is computed on, not
the pool the model learns from.

**Disclosed:** `whetstone run --night` may re-mine the user's declared donor repositories before
it draws, growing the training pool. The growth is training-only: it lands in a separate,
gitignored root, the committed corpus does not grow and the held-out split does not move, its
membership and `document_digest` are unchanged, and the run ledger records the minted ids and
donor labels (`task_set.remined`).

**This is a reading, not a threshold and not a change of input**: no new baseline is required
and no series is invalidated, because the figure a candidate is scored on is unchanged. If a
later reader finds the reading wrong, the correction is a further dated amendment that moves the
pinned input and starts a new baseline — never a silent edit.

**What is not claimed.** It records that at the time of this amendment no night has re-mined and
no count has been measured under it, and none is claimed here.

### 10.18 The portability arm's CPU precision is declared — 2026-10-11

**Type 1 (§ 8.1): pins the input of an existing arm, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
change the base § 10.10 pinned.** The 32B base and the MLX runtime remain the pinned inputs of
the main series.

**This is a new shape of amendment, and the shape is said plainly.** § 10.11 through § 10.15 each
pinned a **base**; this pins a runtime input — the precision the arm's Torch runtime loads and
trains in. § 8.1's rule does not care which: an input that moves a figure is pinned before the
training it governs, and `docs/ROADMAP.md`:788 already names this dtype as one that *"alters what
every earlier figure was measured under"*.

**What changes.** The portability arm's declared CPU precision moves from `float32` to `bfloat16`
(`DEVICE_PRECISION["cpu"]` in `src/whetstone/loop/torch_runtime.py`), for the reason
`docs/ROADMAP.md` § 13 gives — a larger base the arm cannot hold in fp32 may now load. The base
§ 10.10 pinned is untouched: this is a change to a runtime input, never to a candidate.

**The blast radius.** The one map is read by both the trainer (`torch_runtime.py` line ~138) and
the generator/gate loader (line ~396), so **training, rollouts and gate verdicts** all move
together. The `Backend` record carries the precision, so a checkpoint and a ledger written after
this amendment state the dtype they were produced under, and the gate's whole-dict comparison
refuses a `bfloat16` candidate against a `float32` incumbent with no rule change.

**Comparability, restated for this change.** Every prior portability-arm figure — its training,
its rollouts, its gate verdict — is non-comparable to any figure measured under the new
`bfloat16` precision; § 3 treats a change to a pinned input as starting over, and the old series
is not extended. This is not a claim that the new precision is better, only that the two are not
the same input.

**What is not claimed.** No training has run under this dtype. No count is measured under it and
none is claimed here — the amendment precedes the training, which is the whole of its value. It
claims nothing about whether a larger base fits, whether `bfloat16` yields a strict-`PASS`, or
that it is faster; the § 3 baseline remains unspent, and a zero is entirely possible. Should the
arm's probe or night find the machine still cannot host a larger base, *"accept the finding"*
remains a legitimate outcome.

### 10.19 The nightly loop's draw budget is raised from 8 to 16 — 2026-10-17

**Type 1 (§ 8.1): pins an input of the measurement it precedes, committed before the
night it governs runs.** It introduces no success threshold, rewords nothing in § 1, § 4
or § 6, and does not change the base § 10.10 pinned. The 32B base and the MLX runtime
remain the pinned inputs of the main series.

**What changes.** The loop's declared draw budget moves from 8 to 16
(`sampling.K = 16` in `src/whetstone/loop/sampling.py`). `K` is a module constant and never a
flag; § 13 of `docs/ROADMAP.md` names this as the P2 pivot's last untried pre-committed
response, and § 8.1 requires the input of a measurement be pinned before the measurement
runs. The value is **declared, not derived**: no gated evaluation has run, so there is no
observed yield or unverified rate to size it from — the same situation § 10.8 records for
`R`.

**§ 10.9 is superseded, not edited.** § 10.9 disclosed the loop's generation contract
with `sampling.K = 8` draws per task. That was the value then in force; it is superseded
by this amendment, and § 10.9's text is preserved byte-intact because this document is
append-only.

**The blast radius.** Every loop figure measured under `sampling.K = 8` — a night's
training set, its strict-`PASS` yield, its ledger's draw count, and any gate verdict over
a checkpoint trained from it — is **non-comparable** to a figure measured under `16`. § 3
treats a change to a pinned input as starting over: the old series is not extended.

**What is not claimed.** No night has run at `16`, no count is measured under it, and
none is claimed here — the amendment precedes the run, which is the whole of its value.
It claims nothing about whether a higher budget yields a strict-`PASS`, nor that it is
worth its cost; the § 3 baseline remains unspent, the gate's rule and exits are
unchanged, and a zero is entirely possible. *"Accept the finding"* remains a legitimate
outcome.

### 10.20 The main series moves to Torch/MPS, on a pinned 7B base — 2026-10-20

**Type 1 (§ 8.1): pins the inputs of a new series, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.10**: this document is append-only, and the 32B/MLX pin keeps its text byte-intact.
What changes is which series is the main one.

**Why the series moves.** The product requirement is a model everyone can use, and an MLX adapter
is loadable only on Apple Silicon. The loop's Torch/PEFT path emits a standard PEFT adapter
(`adapter_model.safetensors`) that any `transformers`/`peft` stack can load, so the universal
artifact is a property of the runtime rather than a preference. § 10.11 opened the portability arm
for exactly this reason; this amendment promotes that runtime to the main series, on a base large
enough to have a chance on the task family.

**The base.** The series fine-tunes `Qwen/Qwen2.5-Coder-7B-Instruct`, pinned at the immutable
revision `c03e6d358207e414f1eca0bb1891e29f1db0e242` (resolved 2026-10-20) and recorded by per-file
hash in `weights/provenance.json` (gitignored — the weights never leave the box), re-hashed before
a token is generated; a missing file or a mismatched hash refuses the run. The Torch/MPS sheet
(`docs/planning/torch-mps-series/night-door/runbook.md`) names the same base and revision, and the
run ledger records them, so the base this amendment pins and the base the night runs are one and
the same input.

**The runtime.** `torch` + PEFT on the Mac's Metal backend: device `mps`, precision `float16`
(`DEVICE_PRECISION["mps"]` in `src/whetstone/loop/torch_runtime.py`), adapter format PEFT
`adapter_model.safetensors`. The 32B/MLX series' runtime, and the arm's `bfloat16` CPU precision
(§ 10.18), are untouched.

**What does not change.** The held-out document is `tasks/heldout/source-b.json`, its
`document_digest` unchanged from § 10.16; the draw budget `K = 16` (§ 10.19) and the retry count
`R = 3` (§ 10.8) are unchanged. The corpus, the verifier, the gate rule and its exits do not move.

**Comparability, stated plainly.** Every figure measured under the 32B/MLX series, or under any
portability-arm base, is **non-comparable** to any figure measured under this series: different
weights, a different runtime, a different device, different kernels and a different precision sit
between them, and each is sufficient on its own to make the comparison meaningless. § 3 treats a
change to a pinned input as starting over, and the old series is not extended. The 32B/MLX series
remains a separate, **non-retired** evidence series: its nights, its reports and its findings stand
as measured, and nothing here restates one of its figures as this series'.

**No report home.** The gate record stays gitignored under `runs/`, and the series' finding lives
under `docs/planning/torch-mps-series/`; this series creates no `reports/` directory.

**What is not claimed.** No training has run under this series: no checkpoint, ledger or yield
figure exists. At the time of this amendment no count has been measured under it and none is
claimed here — the amendment precedes the training, which is the whole of its value. The § 3
baseline remains unspent, nothing here claims the 7B fits the MPS headroom or that a Torch/MPS
night selects a strict-`PASS`, and a zero is entirely possible. Should the probe, the pre-flight or
the night find the machine cannot host the base, *"accept the finding"* remains a legitimate
outcome.

### 10.21 The main series' base moves to a pinned 8B model — 2026-10-22

**Type 1 (§ 8.1): pins the inputs of a new series, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.20**: this document is append-only, and the 7B Torch/MPS pin keeps its text byte-intact.
What changes is which base the main series trains.

**Why the base moves.** The 7B Torch/MPS series measured its wall: 613 `NO_DIFF` of 816 private
rollouts and zero solved in its last valid-partition observation. The runtime, the verifier, the
gate and the universal PEFT artifact are proven; the failure is the base's edit-format following.
The next class had to be text-only, so the shipped Torch loader is unchanged, and fit the MPS
headroom. `Qwen/Qwen3-8B` was fetched on 2026-10-22 and measured on the same machine.

**The base.** The series fine-tunes `Qwen/Qwen3-8B`, pinned at the immutable revision
`b968826d9c46dd6066d109eabc6255188de91218` (resolved 2026-10-22), Apache-2.0, 8.19B parameters,
architecture `Qwen3ForCausalLM`; recorded by per-file hash in `weights/provenance.json`
(gitignored — the weights never leave the box), re-hashed before a token is generated. The MPS fit
probe measured a peak of **8.96 GB** against the **25.6 GB** headroom (`fits: True`), at about
118 s per training step. The Torch/MPS sheet
(`docs/planning/torch-mps-series/night-door/runbook.md`) names the same base and revision, and the
run ledger records them.

**The runtime.** Unchanged from § 10.20: `torch` + PEFT on the Mac's Metal backend, device `mps`,
precision `float16` (`DEVICE_PRECISION["mps"]` in `src/whetstone/loop/torch_runtime.py`), adapter
format PEFT `adapter_model.safetensors`.

**The format pre-flight, recorded before its probe.** The rule was committed before the probe ran:
run `whetstone run --night --probe 8` on the 8B, the first 8 private tasks plus the one public
task at `K = 16`; **GO iff at least 4 of the 8 private probe tasks have at least one rollout whose
outcome is not `NO_DIFF`**. The probe (`torch-8b-probe-001`) returned **GO**: **6 of the 8**
private tasks produced a real diff. The other two returned `NO_ORACLE` on every draw because a
single source file exceeded the 80,000-character oracle budget; they produced no model output and
cannot count as a diff, so the GO rests on **6 of 6** evaluable tasks against a threshold of 4.
The probe's totals were `NO_DIFF` 74, `NOT_APPLIED` 34, `NO_ORACLE` 32, `NOT_SOLVED` 4 and
**`SOLVED` 0**. The GO is **format conformance, not a solve**: it says the base produces a diff at
all, and it claims no solve, no model and no delta.

**What does not change.** The held-out document is `tasks/heldout/source-b.json`, its
`document_digest` unchanged from § 10.16; the draw budget `K = 16` (§ 10.19) and the retry count
`R = 3` (§ 10.8) are unchanged. The corpus, the verifier, the gate rule and its exits do not move.

**Comparability, stated plainly.** Every figure measured under the 7B Torch/MPS series (§ 10.20),
the 32B/MLX series (§ 10.10), or any portability-arm base is **non-comparable** to any figure
measured under this series: different weights, and where applicable a different runtime, device,
kernels and precision sit between them, and each is sufficient on its own to make the comparison
meaningless. § 3 treats a change to a pinned input as starting over, and the old series is not
extended. The 7B Torch/MPS series remains a separate, **non-retired** evidence series: its nights,
reports and findings stand as measured, and nothing here restates one of its figures as this
series'.

**No report home.** The gate record stays gitignored under `runs/`, and the series' finding lives
under `docs/planning/torch-mps-series/`; this series creates no `reports/` directory.

**What is not claimed.** No training has run under this series: no checkpoint, ledger or yield
figure exists. The pre-flight measured zero solves, so the night may write no candidate at all;
that is a legitimate outcome. The § 3 baseline remains unspent, nothing here claims the 8B fits
the MPS headroom in training beyond the fit probe, or that a Torch/MPS night selects a
strict-`PASS`, and a zero is entirely possible. Should the night find the machine cannot host the
base, *"accept the finding"* remains a legitimate outcome.

### 10.22 The main series' base moves to a pinned 14B model at 4-bit — 2026-10-24

**Type 1 (§ 8.1): pins the inputs of a new series, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.21**: this document is append-only, and the 8B pin keeps its text byte-intact. What
changes is which base the main series trains, and in what storage.

**Why the base moves.** The 8B series measured its answer: 0 strict-`PASS` in 816 private draws
(206 real diffs in 624 evaluable draws), no checkpoint. It broke the format wall the 7B did not,
and it did not solve. The next class had to fit this machine at 4-bit and stay on the text-only
loader path. `Qwen/Qwen3-14B` was fetched on 2026-10-24, and its 4-bit fit was measured.

**The base.** The series fine-tunes `Qwen/Qwen3-14B`, pinned at the immutable revision
`40c069824f4251a91eefaf281ebe4c544efd3e18` (resolved 2026-10-24), Apache-2.0, 14.8B parameters,
architecture `Qwen3ForCausalLM`; recorded by per-file hash in `weights/provenance.json`
(gitignored — the weights never leave the box), re-hashed before a token is generated. The 4-bit
declaration lives in the base's `quantize.json` sidecar: **NF4**, double quantization, `float16`
compute, loaded through `BitsAndBytesConfig` by `torch_runtime.quantization_config`, and the
adapter is prepared with `prepare_model_for_kbit_training` before LoRA. The MPS fit probe measured
a peak of **17.67 GB** against the **25.6 GB** headroom (`fits: True`), at about 123 s per step.
The Torch/MPS sheet (`docs/planning/torch-mps-series/night-door/runbook.md`) names the same base,
revision, sidecar and torch floor.

**The runtime.** `torch` **2.14.1** + PEFT on the Mac's Metal backend, device `mps`, compute
precision `float16`, base storage **NF4 4-bit**; adapter format PEFT `adapter_model.safetensors`.
torch 2.14.0 lost the Metal command buffer after ~35 hours and failed on a corrupted attention
mask (#86); 2.14.1 is the measured floor, and every draw releases the MPS cache.

**The format pre-flight, recorded before its probe.** The rule is committed before the probe runs:
`whetstone run --night --probe 8` on the 14B, the first 8 private tasks plus the one public task at
`K = 16`; **GO iff at least 4 of the 8 private probe tasks have at least one rollout whose outcome
is not `NO_DIFF`**. A GO is **format conformance, not a solve**: it says the base produces a diff
at all, and it claims no solve, no model and no delta. The probe's counts are recorded in the
finding, not here, because this amendment precedes the probe.

**What does not change.** The held-out document is `tasks/heldout/source-b.json`, its
`document_digest` unchanged from § 10.16; the draw budget `K = 16` (§ 10.19) and the retry count
`R = 3` (§ 10.8) are unchanged. The corpus, the verifier, the gate rule and its exits do not move.

**Comparability, stated plainly.** Every figure measured under the 8B series (§ 10.21), the 7B
Torch/MPS series (§ 10.20), the 32B/MLX series (§ 10.10), or any portability-arm base is
**non-comparable** to any figure measured under this series: different weights, a different
storage precision, different quantization kernels and a different runtime version sit between
them, and each is sufficient on its own to make the comparison meaningless. § 3 treats a change to
a pinned input as starting over, and the old series is not extended. The 8B and 7B Torch/MPS
series remain separate, **non-retired** evidence series: their nights, reports and findings stand
as measured, and nothing here restates one of their figures as this series'.

**No report home.** The gate record stays gitignored under `runs/`, and the series' finding lives
under `docs/planning/torch-mps-series/`; this series creates no `reports/` directory.

**What is not claimed.** No training has run under this series: no checkpoint, ledger or yield
figure exists. The 8B's zero is not evidence the 14B will solve; the 14B has never drawn a
single rollout under this amendment, and a zero is entirely possible. The § 3 baseline remains
unspent, nothing here claims the 14B selects a strict-`PASS`, and should the fit, the pre-flight
or the night find the machine cannot host the base, *"accept the finding"* remains a legitimate
outcome.

### 10.23 The main series returns to the 8B base, with a bounded repair contract — 2026-10-25

**Type 1 (§ 8.1): pins the inputs of a new series, committed before the training it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.21 or § 10.22**: this document is append-only, and both pins keep their text byte-intact.
What changes is the contract the main series draws under.

**Why the series returns.** The 14B NF4 pre-flight (`torch-14b-probe-001`) produced **7 draws, all
`NO_DIFF`**, at about 9 minutes per draw, then hung on the eighth in an uninterruptible Metal wait
(`_local_scalar_dense_mps`, the same path as #86's crash) on torch 2.14.1. The 4-bit path is
unusable on this machine regardless of its format, and § 10.22's series is not extended: it has no
night, no checkpoint and no figure. The 8B fp16 series is the only measured stable runtime here
(35 hours, no hang), and its 206 real diffs in 624 evaluable draws include **51 patches that applied
and failed their tests** — the near-misses a repair can convert.

**The base.** Unchanged from § 10.21: `Qwen/Qwen3-8B` at
`b968826d9c46dd6066d109eabc6255188de91218` (Apache-2.0, 8.19B parameters), recorded by per-file
hash in `weights/provenance.json` (gitignored — the weights never leave the box) and re-hashed
before a token is generated.

**The runtime.** Unchanged: `torch` **2.14.1** + PEFT on the Mac's Metal backend, device `mps`,
precision `float16`; adapter format PEFT `adapter_model.safetensors`.

**The repair contract.** After a rollout applies cleanly and the STRICT verifier returns not-solved,
the run may re-ask up to **`R_repair = 2`** times. The repair prompt is the first-attempt prompt
plus a fixed instruction that the patch applied and the tests failed; it carries **no test output
and no prior completion**, so it is a pure function of the first prompt and the seal pre-poses it.
Every repair is re-verified by the same STRICT verifier: a repair is not a loosened verifier, and a
repaired patch that passes is a strict-`PASS`. The ledger records `repair_budget` and
`repair_template_sha256`.

**The pre-flight, recorded before its probe.** The format wall was measured under § 10.21 and is not
re-measured. The repair probe is a **yield** test: `whetstone run --night --probe 8 --repair 2` on
the 8B, the first 8 private tasks plus the one public task at `K = 16`; **GO iff at least one of the
probe's 144 draws is strict-`PASS`**. A GO is the first solve evidence under the repair contract; it
claims no model, no delta and no gate decision.

**What does not change.** The held-out document is `tasks/heldout/source-b.json`, its
`document_digest` unchanged from § 10.16; the draw budget `K = 16` (§ 10.19) and the retry count
`R = 3` (§ 10.8) are unchanged. The corpus, the verifier, the gate rule and its exits do not move.

**Comparability, stated plainly.** Every figure measured under § 10.21 (the 8B without repairs),
§ 10.22 (the 14B), § 10.20, § 10.10 or a portability-arm base is **non-comparable** to any figure
measured under this series: a different contract, or different weights, sits between them, and each
is sufficient on its own to make the comparison meaningless. § 3 treats a change to a pinned input
as starting over, and the old series is not extended. The § 10.21 zero is not restated as this
series' figure, and the 14B series is not extended.

**No report home.** The gate record stays gitignored under `runs/`, and the series' finding lives
under `docs/planning/torch-mps-series/`; this series creates no `reports/` directory.

**What is not claimed.** No training has run under this series: no checkpoint, ledger or yield
figure exists. The probe may return zero, and a zero is a legitimate published outcome; the repair
raises the ceiling, it does not promise a solve. The § 3 baseline remains unspent, nothing here
claims the 8B selects a strict-`PASS`, and should the probe or the night find the machine cannot
host the base, *"accept the finding"* remains a legitimate outcome.

### 10.24 The 51-task repair night is the repair's measurement — 2026-10-26

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the night it governs runs.**
It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not edit
§ 10.23**: this document is append-only, and the repair pin keeps its text byte-intact.

**Why a night follows a NO-GO probe.** § 10.23's probe rule returned **NO-GO** with **0 `SOLVED`
and 0 `NOT_SOLVED`** in 144 draws: the eight probe tasks produced no applied-and-failed patch, so
the repair never fired. That is a NO-GO for the rule, not a measurement of the repair. The repair
targets the population the 8B night measured: **51 applied-and-failed patches across the 51-task
corpus**. The night is the smallest measurement that exercises it.

**The measurement.** `whetstone run --night --repair 2` on § 10.23's base and runtime:
`Qwen/Qwen3-8B` at `b968826d9c46dd6066d109eabc6255188de91218`, torch 2.14.1, `float16`, MPS; 51
private + 1 public tasks × `K = 16`, the § 10.16 held-out document, the existing corpus (no
re-mine). The strict-`PASS` set is the night's own selection; a zero writes no checkpoint, no
dataset and no model card, and is a legitimate published outcome. The gate (§ 3) still decides
whether a checkpoint is promoted; this amendment sets no publish threshold and no new success rule.

**What does not change.** The base and revision, the runtime, `float16`, `K = 16` (§ 10.19),
`R = 3` (§ 10.8), `R_repair = 2` (§ 10.23), the verifier, the gate rule and its exits, and the
held-out document and its digest. The `NO_ORACLE` tasks stay unverified, never failures.

**Comparability.** Every figure measured under § 10.23's eight-task probe (a different question
set), under the 8B night without repairs (§ 10.21), the 14B (§ 10.22), the 7B (§ 10.20), the
32B/MLX (§ 10.10) or an arm is **non-comparable** to any figure measured under this night. The old
series is not extended, and the § 10.21 zero is not restated as this night's.

**No report home.** The gate record stays gitignored under `runs/`; the finding lives under
`docs/planning/torch-mps-series/`; no `reports/` directory is created.

**What is not claimed.** No count has been measured under this night: no checkpoint, ledger or
yield figure exists at the time of this amendment. The repair may convert nothing; a zero is
possible and legitimate. The § 3 baseline remains unspent, and nothing here claims the night
selects a strict-`PASS` or that any checkpoint will be promoted or published.

### 10.25 The repair carries the failing declared test and its junit outcome — 2026-10-28

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the probe it governs runs.**
It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not edit
§ 10.23 or § 10.24**: both pins keep their text byte-intact. What changes is the repair vocabulary
and the probe that measures it.

**Why the vocabulary changes.** § 10.24's night fired the bounded repair ten times and converted
none: "your patch applied cleanly, the tests still failed" is the verdict without the evidence.
The verifier already knows more, finitely: the declared fail-to-pass node ids and pytest's junit
outcome for each. The repair prompt may carry the first unpassed declared node id and its outcome
(`failed`, `error`, `skipped`, `absent`) — a closed vocabulary (the task's declaration × the
report's outcomes), so every prompt is pre-posed and the seal stays finite. It carries **no test
body, no captured output and no prior completion**: the node id is declared metadata, not the
answer key.

**The measurement.** `whetstone run --night --probe 16 --repair 2` on § 10.23's base and runtime:
`Qwen/Qwen3-8B` at `b968826d9c46dd6066d109eabc6255188de91218`, torch 2.14.1, `float16`; the first
16 private tasks plus the one public task at `K = 16` (**272 draws**). At the 8B's measured rate
the sample expects roughly sixteen near-misses. **GO iff at least one of the 272 draws is
strict-`PASS`.** A GO is the first solve evidence under the failure-class repair; it claims no
model and no delta.

**What does not change.** The base and revision, the runtime and precision, `K = 16` (§ 10.19),
`R = 3` (§ 10.8), `R_repair = 2` (§ 10.23), the score-both-ways verifier, the gate rule and its
exits, and the held-out document and its digest. A repair is still one attempt, re-verified by the
same STRICT verifier; a repaired pass is a strict-`PASS`.

**Comparability.** Every figure measured under § 10.23 (generic repair), § 10.24 (the 51-task
night), § 10.21 (no repairs), § 10.22, § 10.20, § 10.10 or an arm is **non-comparable** to any
figure measured under this probe: a different repair vocabulary or different weights sits between
them. The old series is not extended.

**No report home.** The gate record stays gitignored under `runs/`; the finding lives under
`docs/planning/torch-mps-series/`; no `reports/` directory is created.

**What is not claimed.** No count has been measured under this probe. The failing test id may
still be too little information; a zero is possible and legitimate. The § 3 baseline remains
unspent, nothing here claims the probe selects a strict-`PASS`, and a NO-GO returns the lever to
a human, never to a loosened verifier.

### 10.26 The § 10.25 probe's 16-task sample is named — 2026-10-31

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the probe it governs runs.**
It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not edit
§ 10.25**: this document is append-only, and the 272-draw rule keeps its text byte-intact. What
changes is that the sample § 10.25 called "the first 16 private tasks" is named by id, so the
measurement is the same sample on any machine and any later reader can audit it.

**The sample.** Under the Torch/MPS sheet's roots order (`--tasks .../donor-b` then
`--tasks .../donor-a`), the five declared dev ids and the § 10.16 held-out document, the first
16 private tasks are:

- `donor-b-0cfbb1590a70`, `donor-b-0f8651175ef8`, `donor-b-0fe4582aeac1`,
  `donor-b-45740535725b`, `donor-b-624a42175dda`, `donor-b-afd096a4b2ea`,
  `donor-b-bffecd967c60`, `donor-b-c3e132b7469b`, `donor-b-c57246c7841a`,
  `donor-b-cc7d3f520f1c`, `donor-b-ce6425d3101a`, `donor-b-d900ada906a3`,
  `donor-b-dbf19c8009dd`, `donor-b-ee0841a837c9`, `donor-b-f589d0e93cc9`,
  `donor-a-10476d50e5e8`.

Plus the one public task, that is 17 tasks at `K = 16` — the **272 draws** of § 10.25. The five
dev ids are `donor-b-2e149603209a`, `donor-b-353359e9ac6e`, `donor-b-3e3051c4192a`,
`donor-b-844db07ed482`, `donor-b-9dba3ea557f5`; the held-out document is
`tasks/heldout/source-b.json`, its digest unchanged from § 10.16.

**Four of the sixteen are already recorded as unscorable.** `donor-b-45740535725b`,
`donor-b-bffecd967c60`, `donor-b-d900ada906a3` and `donor-a-10476d50e5e8` are in the held-out
document's `excluded` map: their source files exceed the 80,000-character oracle budget. Their
64 draws are expected `NO_ORACLE`. They are **not dropped and not re-drawn**: they remain in the
denominator, `NO_ORACLE` stays unverified and is never a failure, and the probe's GO rule is
unchanged.

**What does not change.** The base and revision, the runtime and precision, `K = 16` (§ 10.19),
`R = 3` (§ 10.8), `R_repair = 2` (§ 10.23), the failure-class repair vocabulary (§ 10.25), the
score-both-ways verifier, the gate rule and its exits, and the held-out document and its digest.
The GO rule is still **GO iff at least one of the 272 draws is strict-`PASS`**.

**Comparability.** Every figure measured under § 10.23, § 10.24, § 10.21, § 10.22, § 10.20,
§ 10.10 or an arm is **non-comparable** to any figure measured under this probe. Naming the
sample does not start a new series; it fixes the one § 10.25 already pinned.

**No report home.** The gate record stays gitignored under `runs/`; the finding lives under
`docs/planning/torch-mps-series/`; no `reports/` directory is created.

**What is not claimed.** No count has been measured under this probe. The sample contains four
tasks that cannot produce an oracle, so 64 of the 272 draws are expected `NO_ORACLE`; the
amendment discloses that rather than filtering it out. The § 3 baseline remains unspent, nothing
here claims the probe selects a strict-`PASS`, and a NO-GO returns the lever to a human, never to
a loosened verifier.

### 10.27 The § 10.25 probe's near-miss sample is named — 2026-11-05

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the probe it governs runs.**
It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not edit
§ 10.25 or § 10.26**: this document is append-only. What changes is the sample: the § 10.25
16-task sample produced one near-miss in 208 evaluable draws, so the repair was barely exercised.
This probe draws the 8B night's near-miss population instead.

**The correction.** The finding's phrase "51 `NOT_SOLVED` across 51 tasks" counted draws, not
tasks. The journals of `torch-8b-night-001` record **51 private `NOT_SOLVED` draws across 20
private tasks**, plus **1** on the public task (`pallets__flask-4045`) — **52** draws in total.
The 8B night has no ledger; its per-draw journals are the provenance.

**The sample.** The 20 private tasks with at least one `NOT_SOLVED` in `torch-8b-night-001`, plus
the public task:

- `donor-a-2f4e497580ff`, `donor-a-34daf85182d5`, `donor-a-4731e32044c5`,
  `donor-a-12a1d8e4d766`, `donor-a-5e25b106874c`, `donor-a-f100a90e47f2`,
  `donor-a-955d9a079c16`, `donor-a-a93fe36d6e85`, `donor-a-d601ff2d0ec0`,
  `donor-a-99c0e0464c21`, `donor-a-37a91266029a`, `donor-a-df207b27e82c`,
  `donor-a-c32d7c672465`, `donor-a-6d35bb3a4d17`, `donor-a-3326ca8a116d`,
  `donor-b-c3e132b7469b`, `donor-b-0fe4582aeac1`, `donor-b-c57246c7841a`,
  `donor-b-cc7d3f520f1c`, `donor-b-ce6425d3101a`,

plus `pallets__flask-4045`. That is 21 tasks at `K = 16` — **336 draws**. The five repair-night
near-miss tasks (`donor-a-34daf85182d5`, `donor-b-ce6425d3101a`, `donor-a-2f4e497580ff`,
`donor-a-4731e32044c5`, `donor-a-12a1d8e4d766`) are a subset; the sample is the full 8B
near-miss population. None of the 20 is in the § 10.16 held-out membership.

**The sample is outcome-selected, and that is stated.** The 20 tasks were chosen because they
produced a `NOT_SOLVED` in an already-run night. That is the population the repair targets, not a
random sample and not the corpus. A GO is evidence on these 21 tasks only; it is not a corpus
claim, and it is not a headline. The GO rule is unchanged: **GO iff at least one of the 336 draws
is strict-`PASS`**. The 20 tasks are all oracle-fittable; the 12 `NO_ORACLE` tasks are outside
the sample.

**What does not change.** The base and revision, the runtime and precision, `K = 16` (§ 10.19),
`R = 3` (§ 10.8), `R_repair = 2` (§ 10.23), the failure-class repair vocabulary (§ 10.25), the
score-both-ways verifier, the gate rule and its exits, and the held-out document and its digest.

**Comparability.** Every figure measured under § 10.25, § 10.24, § 10.23, § 10.21, § 10.22,
§ 10.20, § 10.10 or an arm is **non-comparable** to any figure measured under this probe: a
different sample (or a different repair vocabulary, or different weights) sits between them.

**No report home.** The gate record stays gitignored under `runs/`; the finding lives under
`docs/planning/torch-mps-series/`; no `reports/` directory is created.

**What is not claimed.** No count has been measured under this probe. The sample may produce
fewer near-misses at the new seed; a zero is a legitimate NO-GO. The § 3 baseline remains unspent,
nothing here claims the probe selects a strict-`PASS`, and a NO-GO returns the lever to a human,
never to a loosened verifier.

### 10.28 The main series moves to x202 at 4-bit NF4 — 2026-11-23

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the probe it governs runs.**
It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not edit
§ 10.27**: this document is append-only. What changes is the host, the CUDA build, the weight
precision and the sample; the measurement's question is unchanged.

**The move.** The main series moves to the founder's own host `x202`: **3× NVIDIA GTX 1080 8 GB**,
one GPU (**GPU 0** only), Pascal `sm_61`. Torch is **`torch 2.14.1+cu126`** — the same version as
pinned, with the CUDA build changed to the Pascal-capable one; the pinned `cu130` build has no
`sm_61` kernels. The pinned base and revision are **unchanged**: `Qwen/Qwen3-8B` at
`b968826d9c46dd6066d109eabc6255188de91218`.

**The precision.** The base loads **4-bit NF4 with bf16 compute via the declared `quantize.json`
sidecar**:
`{"bnb_4bit_quant_type":"nf4","bnb_4bit_compute_dtype":"bfloat16","bnb_4bit_use_double_quant":true}`.
The sidecar is a **recorded input**: `whetstone.bakeoff.weights.load_weights` accepts it as an
extra file beside the 15 recorded ones, `TorchGenerator` loads through the existing sidecar path
with **no loader change**, and its provenance records the declared quantization so a 4-bit run
cannot be read as full-precision bf16. The measured pre-flight on x202 is **6.75 new tokens/s**
(64 tokens in 9.5 s) at **6.07 GB VRAM** of 7.92 GiB, under `TORCHDYNAMO_DISABLE=1` and
`TORCH_COMPILE_DISABLE=1`. `--precision bfloat16` is the **compute dtype**; the weights are 4-bit
NF4, and a figure that restates this run as a full-precision bf16 figure is not this run.

**The sample.** § 10.27's 20 private tasks plus the public task, **minus the two macOS-only
tasks**: `donor-b-c57246c7841a` (3 of its 5 declared tests are `@darwin_only` in
`tests/test_replay_batch_server_rooting.py`) and `donor-b-cc7d3f520f1c`
(`pytestmark = pytest.mark.skipif(sys.platform != "darwin", ...)` in `tests/test_verify_cli.py`).
The measured sample is therefore **18 private + the public task = 19 tasks × `K = 16` = 304
draws**, drawn with `--probe 18` on the near-miss root. The 12 held-out are loaded and excluded;
none is drawn. The sample remains outcome-selected from `torch-8b-night-001`, so a GO is evidence
on these 18 private tasks and the public one only, never a corpus claim.

**What does not change.** `K = 16` (§ 10.19), `R = 3` (§ 10.8), `R_repair = 2` (§ 10.23), the
failure-class repair vocabulary (§ 10.25), the score-both-ways verifier, the gate rule and its
exits, and the held-out document and its digest. The GO rule is unchanged: **GO iff at least one
of the 304 draws is strict-`PASS`**.

**Comparability.** Every figure measured here is **non-comparable** to the MPS series and to any
bf16 CUDA figure: different device, different CUDA build, 4-bit weights, and a different sample
sit between them. The MPS series is **not retired** and **not extended** by this amendment; no
figure from one may be restated as the other's.

**The corpus.** The private corpus runs on the founder's own `x202`, and every file added there is
removed after the measurement. The near-miss root and the fetched weights are operator inputs; the
run's records stay gitignored under `runs/`.

**No report home.** The gate record stays gitignored under `runs/`; the finding lives at
`docs/planning/pascal-4bit/finding.md`; no `reports/` directory is created.

**What is not claimed.** No count has been measured under this probe. The § 3 baseline remains
unspent, nothing here claims the probe selects a strict-`PASS`, and a NO-GO returns the lever to a
human, never to a loosened verifier.

### 10.29 The x202 series runs the quantized base across the visible GPUs, with chunked SDPA — 2026-11-23

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the probe it governs runs.**
It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not edit
§ 10.28**: this document is append-only. What changes is the deployment of the same series, not
its base, sample or question.

**The failure the deployment answers.** Torch on Pascal (`sm_61`) ships only the **math SDPA**
kernel; memory-efficient and flash report `Invalid backend`. A 10,001-token prefill therefore
materialised the attention matrix and tried to allocate **7.38 GiB** on a 7.92 GiB card, and
OOM'd. A single 8 GB card cannot hold that prompt in one piece.

**The two deployment measures.**

1. **The quantized loader.** `_load_torch` loads a base with a `quantize.json` using
   **`device_map="balanced"`** and skips the `.to(device)` move, recording
   `device = str(model.device)`; a full-precision base keeps the old single-device `.to()` path.
   `device_map="auto"` was tried first and packed badly (OOM); **`balanced` is the recorded
   choice**. Measured on x202: the quantized model split across **two of the three cards — 1.84 GB
   and 4.24 GB, with GPU 0 idle** — and the real `TorchGenerator` completed a **10,001-token
   prompt, 16 new tokens in 95.7 s**.
2. **The committed chunked-SDPA shim.** `docs/planning/pascal-4bit/night-door/sitecustomize.py`
   chunks the query axis at **`_CHUNK = 256`**, gated by **`WHETSTONE_PASCAL_SDPA=1`**, and is put
   on `PYTHONPATH` so the interpreter imports it at startup. The shim changes **no arithmetic**:
   chunking the query axis is exact. A causal 700-token comparison gave **max diff 0.0**, and a
   synthetic 10k GQA prefill peaked at **3.63 GB**.

The sidecar remains the declaration of the precision: **4-bit NF4 with bf16 compute**. The
committed shim is an operator input like the sidecar; it is inert unless the environment variable
is `1`.

**What this supersedes, and only this.** This amendment **supersedes § 10.28's** "one GPU (GPU 0
only)" and "with no loader change" — and nothing else. The base and revision
(`Qwen/Qwen3-8B` at `b968826d9c46dd6066d109eabc6255188de91218`), 4-bit NF4 with bf16 compute,
the **304 draws** (18 private + the public task, `--probe 18`), the GO rule (at least one
strict-`PASS`), the **non-comparable** status of every figure, and the held-out document and its
digest all stand unchanged.

**What is not claimed.** No count has been measured under this deployment. The § 3 baseline
remains unspent, nothing here claims the probe selects a strict-`PASS`, and a NO-GO returns the
lever to a human, never to a loosened verifier.

### 10.30 The x202 quantized base is spread by an explicit layer range — 2026-11-24

**Type 1 (§ 8.1): pins an input of the measurement, committed before the probe it governs
resumes.** It appends; it does not edit § 10.27, § 10.28 or § 10.29.

**What changed.** § 10.29 recorded `device_map="balanced"`. Run
`torch-8b-pascal-4bit-002` measured what that does on this host: `balanced` put **3.4 GB** on one
card and **6.4 GB** on another while the third sat idle, and at 16:36 EST it OOM'd on a task's
prefill — 7.77 GB in use, 126 MiB requested of 7.92 GiB. The loader now builds an **explicit
layer range**: `num_hidden_layers` split evenly over `torch.cuda.device_count()`, with
`model.embed_tokens` on card 0 and `model.norm`/`lm_head` on the last card; a host with one
visible GPU keeps `"balanced"`. With 36 layers and three cards that is **12/12/12**.

**What does not change.** Everything in § 10.28 and § 10.29 except that sentence: the base and
revision, 4-bit NF4 with bf16 compute and its sidecar, the 256-query chunked-SDPA shim, the
18 private + public sample of **304 draws**, `--probe 18`, the GO rule, the held-out document and
non-comparability. The 160 draws already recorded replay on resume; none is regenerated.

**What is not claimed.** No count has been measured under this probe. The § 3 baseline remains
unspent, and a NO-GO returns the lever to a human, never to a loosened verifier.

### 10.31 The x202 generation contract pre-fills the diff block and offers `NO_DIFF` — 2026-11-25

**Type 1 (§ 8.1): pins an input of the measurement, committed before the probe it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.27, § 10.28, § 10.29 or § 10.30**: this document is append-only. **The only changed
input is the generation contract** — the text every base is shown and the code that reads its
answer. The host, the deployment, the sample and the GO are unchanged.

**What the previous measurement showed.** `torch-8b-pascal-4bit-002` completed the same 304-draw
sample with zero strict `PASS`: **213 `NO_DIFF` (70.1%)**, 86 `NOT_APPLIED` (28.3%), 5
`NOT_SOLVED` (1.6%). The MPS bf16 8B series showed the same mix — **416 `NO_DIFF` of 624 draws
(67%)** — and both were already asked for "a single unified diff … inside one fenced block tagged
`diff`". Most completions answered in prose regardless. The wall is the base answering in prose,
not the host, the 4-bit precision or the extractor's grammar: 91 of the 304 Pascal completions
were real diffs. The untried lever is therefore to **prefill the assistant turn**, where prose is
not an option.

**The contract.** The rendered prompt still carries the `diff` example that teaches the grammar.
It now ends with the instruction `Continue the diff inside this block. If you cannot produce a
diff, reply exactly NO_DIFF.` followed by a line containing exactly ` ```diff ` and **no closing
fence**. The completion therefore starts *inside* the block. `extract_patch` accepts a body with
**no opening fence** — leading `--- a/...`/`+++ b/...` hunk text, optionally followed by a closing
fence, with trailing prose after the closing fence ignored as before. A completion whose stripped
text is exactly `NO_DIFF` is an **explicit no-diff with a named reason**, not a parse failure.
Nothing else is loosened: prose that is not a diff is still a no-diff, and a malformed diff is
still a failure with its reason.

**The hashes move.** The rendered prompt's SHA-256 (M8/M7b) and the extractor's source digest
(`run.py:_extractor_version`) both change. A recorded `-002` hash does not match this contract,
so the run cannot resume `-002`; this measurement is a fresh run under the new id
**`torch-8b-pascal-4bit-003`**.

**The host and setup are unchanged.** x202 (3× NVIDIA GTX 1080 8 GB, Pascal `sm_61`),
`torch 2.14.1+cu126`, **4-bit NF4 with bf16 compute** through the declared `quantize.json`
sidecar, the committed **256-query chunked-SDPA shim** (`_CHUNK = 256`, gated by
`WHETSTONE_PASCAL_SDPA=1`), and the quantized base spread over every visible GPU by an
**explicit layer range** (12/12/12): § 10.28, § 10.29 and § 10.30 stand unchanged.

**The sample and the GO are unchanged.** The same 18 private near-miss tasks plus the public
task, `K = 16`, **304 draws**, `--probe 18` on the 30-link near-miss root. `K`, `R`,
`R_repair = 2`, the failure-class repair vocabulary, the verifier, the gate and the held-out
document are untouched. **GO iff at least one of the 304 draws is strict-`PASS`.**

**What is read.** The primary observation is the **`NO_DIFF` share against the 70% baseline**: if
the prefill works, the prose wall should collapse before any solve appears. If `NO_DIFF` collapses
and there is still no strict `PASS`, the next lever is a change of **base or approach, never a
looser verifier**.

**Comparability.** Every figure measured under this contract is **non-comparable** to
`torch-8b-pascal-4bit-002`, to the MPS series and to any bf16 figure: a different generation
contract sits between them, and the `-002` prompt hash and extractor digest do not replay here.

**What is not claimed.** **No count has been measured** under this contract. The § 3 baseline
remains unspent, nothing here claims the prefill selects a strict-`PASS`, and a NO-GO returns the
lever to a human, never to a loosened verifier.

### 10.32 A diff that does not apply triggers the pre-posed repair — 2026-11-27

**Type 1 (§ 8.1): pins an input of the measurement, committed before the probe it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.31** (nor § 10.27–§ 10.30): this document is append-only. **The only change is the
second repair trigger** in the score loop; the host, setup, base, sample and goal are § 10.28–§
10.31 unchanged.

**What the previous measurement showed.** `torch-8b-pascal-4bit-003` completed the same 304-draw
sample under the § 10.31 prefill with zero strict `PASS`: `NO_DIFF` fell to 30 (9.9%), but
**`NOT_APPLIED` rose to 263 of 304 (86.5%)** — the model now writes a diff and git refuses its
context lines or offsets — with 10 `NOT_SOLVED` and 1 `UNVERIFIED`. The existing repair fires
only after a patch **applies and its tests fail** (`scoring.py:477-499`), so those 263 draws are
never re-asked. The second trigger is the untried lever on the same contract.

**The second trigger.** On `NOT_APPLIED`, the run re-asks up to **`R = 2`** times with a repair
prompt that was **frozen into the contract before the run**. The prompt is the first-attempt
prompt plus a fixed apply-repair instruction plus **one fixed sentence naming the failure class**
— never git's free-form stderr, which would make the prompt set unbounded and the seal
unfreezable (spec B1). The classifier is deterministic over `git apply`'s own message and total
over this finite vocabulary:

- `CONTEXT_MISMATCH` — `patch failed`, `does not apply`, `while searching for`;
- `PATH_MISSING` — `No such file`, `does not exist`;
- `MALFORMED` — `corrupt patch`, `No valid patches`, `unrecognized input`, a diff-header parse
  failure, `could not be parsed`;
- `UNRECOGNISED` — the catch-all, so every `NOT_APPLIED` draw is still re-askable even when a
  git wording falls outside the named markers.

**The freeze and the seal.** `run.freeze(..., repair=True)` poses **every class × task** repair
prompt, through the same `setdefault`, filed under the task whose question it re-asks. The seal
therefore accepts every repair the loop may issue and refuses anything else, exactly as before.
The repair template digest (`repair_template_sha256`) now covers the apply instruction and all
four class sentences, and the run-level prompt digest moves because the posed set grew: a `-003`
contract does not replay here. This measurement is a fresh run under
**`torch-8b-pascal-4bit-004`**.

**The budget is shared.** A `(candidate, task)` gets at most `R = 2` repair prompts **in total**,
whether they answer a `NOT_SOLVED` draw or a `NOT_APPLIED` one — never `1 + 2R` generations. A
repair is a draw within the same task, recorded with `decision="repair"` and `attempt=1` in file
order, and its prompt carries the class so the transcript names the failure it answered. The
sampling `K`, the GO rule, the base, host and precision, the 304-draw sample and the verifier are
unchanged. **Nothing is loosened:** a repaired diff is applied and verified by the same STRICT
verifier as a first attempt, and a repaired pass is a strict `PASS`.

**The sample and the GO are unchanged.** The same 18 private near-miss tasks plus the public
task, `K = 16`, **304 draws**, `--probe 18` on the 30-link near-miss root. **GO iff at least one
of the 304 draws is strict-`PASS`.**

**What is read.** The primary observation is the **`NOT_APPLIED` share against the measured
86.5%** and **whether any repaired draw passes**. If the share falls and repairs convert, the
same contract is measured again on a broader sample. If repaired diffs still fail, the next lever
is a code-specialised base — **Qwen2.5-Coder-14B at 4-bit** — never a looser verifier.

**Comparability.** Every figure measured under this contract is **non-comparable** to
`torch-8b-pascal-4bit-003`, to `-002`, to the MPS series and to any bf16 figure: the repair
vocabulary and the contract digest sit between them.

**What is not claimed.** **No count has been measured** under this contract. The § 3 baseline
remains unspent, nothing here claims the apply repair selects a strict-`PASS`, and a NO-GO
returns the lever to a human, never to a loosened verifier.

### 10.33 The host moves to a free Google Colab T4 under a recorded egress waiver — 2026-11-30

**Type 1 (§ 8.1): pins an input of the measurement, committed before the probe it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.28–§ 10.32**: this document is append-only. **The only changed input is the host.**
The generation contract, the repair, the base, the precision, the sample and the GO are the
amendments above, unchanged.

**The host move.** The founder stopped the x202 run at **169 of 304 draws**, with no ledger and no
result, and directed that this measurement continue on the **Google Colab free tier: one T4
(16 GB, `sm_75`)**. The measurement is a fresh run under the run id
**`torch-8b-pascal-4bit-005`** and seed `20261130`; it does not resume x202, and the 169
partial draws are not a count under any contract. The base and revision remain
`Qwen/Qwen3-8B` at `b968826d9c46dd6066d109eabc6255188de91218`.

**The egress, explicitly.** On this host the **66 private manifests** and the **two donor
repositories** (as **git bundles**) are uploaded to the founder's own **Google Drive** for the
duration of the measurement. This is an **explicit, dated waiver of `CLAUDE.md`'s "no data
egress" default and of § 10.28's "founder's own host" clause, granted by the founder on
2026-11-30.** No third party other than Google hosts this data: the Drive account is the
founder's own, and the Colab runtime is the founder's own session. After the measurement the
manifests, the donor bundles and the fetched weights are **deleted** from Drive and from the
Colab session; only the run's ledger and documents are archived. The waiver covers this run id
and this measurement, not the project's default.

**What the single card does not need.** On one 16 GB `sm_75` card the 4-bit base needs neither
the **three-GPU layer range** of § 10.30 nor the **chunked-SDPA shim** of § 10.29:
memory-efficient SDPA exists on `sm_75`, and the whole model fits on one device, so the loader
keeps its single-GPU path and `WHETSTONE_PASCAL_SDPA` stays unset. The **`quantize.json`
sidecar** and the **4-bit NF4 / bf16 compute** precision are unchanged; a run whose provenance is
not `nf4/bf16/double` is not this run.

**The contract, sample and GO are unchanged.** The generation contract is § 10.31 (the open
`diff` fence and the `NO_DIFF` sentinel); the repair is § 10.32 (apply-error repair, `R = 2`,
shared with the failure-class repair). The sample is § 10.28's **18 private near-miss tasks plus
the public task**, `K = 16`, **304 draws**, drawn with `--probe 18`; the **12 held-out** tasks are
loaded and excluded, never drawn. **GO iff at least one of the 304 draws is strict-`PASS`.**

**Sessions and resume.** A free Colab session lasts **~12 h** and the local workspace is rebuilt
each session. The run directory is backed by Google Drive, so a stopped session **resumes** by
re-running the same cell under the same run id: the Drive copy is the state, and the local
workspace is disposable. This is a scheduling property of the host, not a change to the sample,
the draws, the contract or the GO.

**Comparability.** Every figure measured here is **non-comparable** to the stopped x202 series,
to the MPS series and to any bf16 figure: a different device, a different host and an interrupted
predecessor sit between them. **No count has been measured** on this host. The § 3 baseline
remains unspent, nothing here claims a strict-`PASS`, and a NO-GO returns the lever to a human,
never to a loosened verifier.

**The operator sheet.** The free-T4 bundle, the exact cell, the resume rule and the deletion step
are `docs/planning/pascal-4bit/colab.md`.

### 10.34 The host moves to a rented DigitalOcean GPU droplet — 2026-12-30

**Type 1 (§ 8.1): pins an input of the measurement, committed before the probe it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.28–§ 10.33**: this document is append-only. **The only changed input is the host.**
The generation contract, the repair, the base, the precision, the sample and the GO are the
amendments above, unchanged.

**The host move.** The founder stopped the x202 run at **169 of 304 draws**, with no ledger and
no result, and the free-Colab T4 of § 10.33 could not verify: the Colab and Kaggle containers
deny unprivileged user namespaces, which the verifier's `bwrap` sandbox needs, and the harness
refuses to run unsandboxed. On 2026-12-30 the founder directed the measurement onto a **rented
DigitalOcean GPU Droplet, `RAG-test`**: **one NVIDIA RTX 6000 Ada (48 GB, `sm_89`)**, 8 vCPU,
64 GB RAM, Ubuntu 24.04, 500 GB disk, created with `doctl` in region `tor1` (the L40S class was
unavailable in every region that day; the RTX 6000 Ada is the same 48 GB at the same $1.57/hr).
The measurement is a fresh run under the run id **`torch-8b-pascal-4bit-006`** and seed
`20261230`; it does not resume x202, the 169 partial draws are not a count under any contract,
and `-005` never wrote a ledger. The base and revision remain `Qwen/Qwen3-8B` at
`b968826d9c46dd6066d109eabc6255188de91218`.

**The egress, explicitly.** On this host the **66 private manifests**, the **two donor
repositories** (as **git bundles**) and the **fetched weights** are uploaded to the founder's own
rented **DigitalOcean droplet** for the duration of the measurement. This is an **explicit,
dated waiver of `CLAUDE.md`'s "no data egress" default and of § 10.28's "founder's own host"
clause, granted by the founder on 2026-12-30.** The droplet is rented in the founder's own
DigitalOcean account for this measurement only; no party other than DigitalOcean (the
infrastructure provider) hosts this data. After the measurement the droplet is **destroyed** —
its manifests, donor bundles, weights and workspace with it; only the run's ledger and documents
are archived. The waiver covers this run id and this measurement, not the project's default.

**What the single card does not need.** On one 48 GB `sm_89` card the 4-bit base needs neither
the **three-GPU layer range** of § 10.30 nor the **chunked-SDPA shim** of § 10.29:
memory-efficient SDPA exists on `sm_89`, and the whole model fits on one device, so the loader
keeps its single-GPU path and `WHETSTONE_PASCAL_SDPA` stays unset. The **`quantize.json`
sidecar** and the **4-bit NF4 / bf16 compute** precision are unchanged; a run whose provenance is
not `nf4/bf16/double` is not this run. Torch is **`2.14.1+cu126`**, the pinned version.

**The contract, sample and GO are unchanged.** The generation contract is § 10.31 (the open
`diff` fence and the `NO_DIFF` sentinel); the repair is § 10.32 (apply-error repair, `R = 2`,
shared with the failure-class repair). The sample is § 10.28's **18 private near-miss tasks plus
the public task**, `K = 16`, **304 draws**, drawn with `--probe 18`; the **12 held-out** tasks
are loaded and excluded, never drawn. **GO iff at least one of the 304 draws is strict-`PASS`.**

**One uninterrupted run.** The droplet does not sleep and the probe is detached from the
operator's shell, so there is no session rule as in § 10.33. **A killed probe is never resumed**:
a restart is a fresh run id.

**Comparability.** Every figure measured here is **non-comparable** to the stopped x202 series,
to the MPS series and to any bf16 figure: a different device, a different host and an interrupted
predecessor sit between them. **No count has been measured** on this host. The § 3 baseline
remains unspent, nothing here claims a strict-`PASS`, and a NO-GO returns the lever to a human,
never to a loosened verifier.

**The operator sheet.** The setup, the exact command, the read-back and the deletion step are
`docs/planning/pascal-4bit/droplet.md`.

### 10.35 The series moves to Qwen2.5-Coder-14B-Instruct at 4-bit — 2026-12-31

**Type 1 (§ 8.1): pins the inputs of a new series, committed before the measurement it governs
runs.** It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not
edit § 10.28–§ 10.34**: this document is append-only.

**Why the base moves.** `torch-8b-pascal-4bit-006` completed § 10.31's prefill and § 10.32's
apply repair on the 304-draw near-miss sample: `NOT_APPLIED` fell from 86.5% to 64.1% and
`NOT_SOLVED` rose from 10 to 45, but **zero strict `PASS`** — § 10.28's GO was not met. § 10.32
names the next branch for that result: a **code-specialised base — Qwen2.5-Coder-14B at 4-bit —
never a looser verifier**. The repair lever is measured on the 8B and does not convert; the base
is what moves, and the 8B series is not extended.

**The base.** The series uses `Qwen/Qwen2.5-Coder-14B-Instruct`, pinned at the immutable revision
`aedcc2d42b622764e023cf882b6652e646b95671` (resolved 2026-12-31), Apache-2.0, 14.77B parameters,
architecture `Qwen2ForCausalLM`, six safetensors shards (29.54 GB, bf16); recorded by per-file
hash in `weights/provenance.json` and re-hashed before a token is generated. The prompt is
tokenised and passed verbatim, as in § 10.21 — the model's own chat template is not applied.

**The runtime and host.** Unchanged from § 10.28 and § 10.34: `torch 2.14.1+cu126`, **4-bit NF4
with bf16 compute** through the `quantize.json` sidecar, the single-GPU quantized loader path
(`WHETSTONE_PASCAL_SDPA` unset), one 48 GB NVIDIA card on a rented DigitalOcean GPU droplet
(`gpu-6000adax1-48gb` RTX 6000 Ada or `gpu-l40sx1-48gb` L40S — same 48 GB, same $1.57/hr).
§ 10.34's dated egress waiver is **extended to this run id**: the 66 private manifests, the two
donor repositories as git bundles and the fetched weights live on the founder's rented droplet
for the duration, and the droplet is **destroyed** after the measurement; only the run's ledger
and documents are archived.

**The contract, sample and GO are unchanged.** The generation contract is § 10.31 (the open
`diff` fence and the `NO_DIFF` sentinel); the repair is § 10.32 (apply-error repair, `R = 2`,
shared with the failure-class repair); `K = 16` (§ 10.19), `R = 3` (§ 10.8); the sample is
§ 10.28's **18 private near-miss tasks plus the public task**, **304 draws**, `--probe 18` on
the 30-link near-miss root; the **12 held-out** tasks are loaded and excluded, never drawn.
**GO iff at least one of the 304 draws is strict-`PASS`.**

**The run id and seed.** This measurement is a fresh run under the run id
**`torch-coder-14b-4bit-001`** and seed `20261231`; it does not resume any earlier run.

**The memory note.** On the founder's Mac (36 GB unified memory, 28.1 GB MPS headroom) the
14.77B base does not fit at fp16 — 29.54 GB of weights alone — and the 4-bit path was measured
unusable on MPS (§ 10.22); the probe therefore runs only on the rented CUDA card, as § 10.34's
host already does.

**Comparability.** Every figure measured under this series is **non-comparable** to
`torch-8b-pascal-4bit-006`, `-003`, `-002`, to the MPS series and to any bf16 figure: different
weights sit between them.

**What is not claimed.** No count has been measured under this series. The § 3 baseline remains
unspent, nothing here claims a strict `PASS`, and a NO-GO returns the lever to a human, never to
a loosened verifier.

**The operator sheet.** The setup, the exact command, the read-back and the deletion step are
`docs/planning/coder-14b/probe.md`.

### 10.36 The night sample excludes the five tasks the Linux host cannot pass the control arm on — 2027-01-01

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the night it governs runs.**
It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not edit
§ 10.28–§ 10.35**: this document is append-only.

**What the first night showed.** `torch-coder-14b-4bit-night-001` (seed `20261231`, the § 10.35
base and contract, the 52-task corpus of § 10.24 — 51 private + the public task, `K = 16`, 832
draws) drew all 832 draws and then refused: the control arm found the harness broken on **5 of
the 51 private tasks**, each reduced to FAIL under its own reference patch on this Linux host,
so every candidate would score zero on it for a reason that has nothing to do with any base
(`HarnessNotProven`). Two are the Darwin-only tasks § 10.28 already names
(`donor-b-c57246c7841a`, `donor-b-cc7d3f520f1c`); the other three cannot be scored on Linux
either:

- `donor-b-d900ada906a3` — belay's Seatbelt sandbox tests are `pytest.mark.skipif(sys.platform != "darwin", ...)`;
- `donor-b-ee0841a837c9` — belay's replay tests are marked `darwin_only` (the macOS Seatbelt sandbox);
- `donor-a-10476d50e5e8` — its declared tests fail under its own reference patch on Linux.

The night wrote **no ledger, dataset or checkpoint**; its 832 draws are not a result about any
base and the run is void. It is a fact about the harness on this Linux host, not about the base.

**The sample.** The night sample on this host is § 10.24's 51 private + public corpus **minus the
five tasks**: **46 private + the public task = 47 tasks × `K = 16` = 752 draws**, with the five
declared dev ids and the § 10.16 held-out document (12 members, loaded and excluded) unchanged.
The five stay in the corpus; the sample excludes them by id, as § 10.28's probe sample excludes
its two Darwin-only tasks.

**The fresh run.** `torch-coder-14b-4bit-night-002`, seed `20270101`, recorded-on `2027-01-01`.
Same base and revision (`Qwen/Qwen2.5-Coder-14B-Instruct` @
`aedcc2d42b622764e023cf882b6652e646b95671`), `torch 2.14.1+cu126`, 4-bit NF4 with bf16 compute
through the `quantize.json` sidecar, the § 10.31 generation contract, the § 10.32 apply-error
repair (`R = 2`), `K = 16` (§ 10.19), `R = 3` (§ 10.8), the verifier, the gate rule and its
exits, the held-out document and its digest, and the host (§ 10.35's droplet, destroyed after
the measurement).

**Comparability.** Every figure measured under this night is **non-comparable** to the void
`torch-coder-14b-4bit-night-001`, to the 8B Pascal series, to the MPS series and to any bf16
figure.

**What is not claimed.** No count has been measured under this night. The § 3 baseline remains
unspent, nothing here claims the night selects a strict `PASS` or that any checkpoint is
promoted, and a zero is a legitimate outcome that returns the lever to a human, never to a
loosened verifier.

**The operator sheet.** `docs/planning/coder-14b/night.md`.

### 10.37 The night is re-run under a fresh seed — 2027-01-02

**Type 1 (§ 8.1): pins the inputs of a measurement, committed before the night it governs runs.**
It introduces no success threshold, rewords nothing in § 1, § 4 or § 6, and **does not edit
§ 10.28–§ 10.36**: this document is append-only.

**Why another night.** `torch-coder-14b-4bit-night-002` completed its 752 draws with zero strict
`PASS`. Its ledger names the response: *"the response is to raise the number of draws, never to
loosen what counts as a win."* This amendment adds one more night of the same measurement —
**752 more draws** of the § 10.36 sample on the same base, contract, repair and host; no input
changes but the seed and the run id. The § 10.35 probe found one strict `PASS` in 304 draws, so a
pass is possible on this base.

**The run.** Fresh run id **`torch-coder-14b-4bit-night-003`**, seed `20270102`, recorded-on
`2027-01-02`. Same request as § 10.36: the 46 private + the public task = 47 tasks × `K = 16` =
**752 draws**, the five dev ids and the 12-member held-out document loaded and excluded.

**What does not change.** The base and revision (`Qwen/Qwen2.5-Coder-14B-Instruct` @
`aedcc2d42b622764e023cf882b6652e646b95671`), `torch 2.14.1+cu126`, 4-bit NF4 with bf16 compute
through the `quantize.json` sidecar, the § 10.31 generation contract, the § 10.32 apply-error
repair (`R = 2`), `K = 16` (§ 10.19), `R = 3` (§ 10.8), the verifier, the gate rule and its
exits, the held-out document and its digest, and the host — a rented DigitalOcean GPU droplet
under § 10.34's waiver as extended by § 10.35, destroyed after the measurement.

**Comparability.** Every figure measured under this run is **non-comparable** to
`torch-coder-14b-4bit-night-002`, to the void `night-001`, to the 8B Pascal series, to the MPS
series and to any bf16 figure: a different seed sits between them.

**What is not claimed.** No count has been measured under this run; a zero is a legitimate
outcome that returns the lever to a human, never to a loosened verifier, and the § 3 baseline
remains unspent.

**The operator sheet.** `docs/planning/coder-14b/night.md` (the night-003 re-run: same command,
`--run-id torch-coder-14b-4bit-night-003`, `--run-seed 20270102`, `--recorded-on 2027-01-02`, a
fresh workspace).
