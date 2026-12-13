# Verify the corpus and run the benchmark

This guide answers how to certify a benchmark corpus and run the benchmark arms over it, and what each `foliot bench` command checks and refuses; these are the commands built today besides `foliot replay --verify`.

## Before you start

The corpus lives outside this repository, under `$FOLIOT_HOME/bench/`: one `corpus/<name>/<task>/task.json` per task and one hidden check at `checks/<task>/check.sh`.
Keeping the checks out of the tree is what lets a worker be benchmarked against a test it has never seen.

The arms, their models, training cutoffs and per-run caps, each adapter's credential file, any extra paths a worker must not read, and the load ceiling above which no run starts live in `$FOLIOT_HOME/profile/bench.json`, not in the code.

## Steps

1. Certify the corpus:

   ```sh
   FOLIOT_HOME=<root> foliot bench corpus verify --corpus v1
   ```

1. Estimate the sweep, run it, and report:

   ```sh
   FOLIOT_HOME=<root> foliot bench estimate --corpus v1 --arms bare-large,bare-small --repeats 3
   FOLIOT_HOME=<root> foliot bench run --corpus v1 --arms bare-large,bare-small --repeats 3 --budget-usd 360
   FOLIOT_HOME=<root> foliot bench report --corpus v1
   ```

### What `bench corpus verify` does

It works in two passes.
The first, `--jobs` tasks at once, exports a fresh tree at `base_sha`, where the hidden check must fail, and at `landed_sha`, where it must pass and print `examined=<n>` last.
It also runs the check on the base tree plus only the files the landed commit adds, so a check that reads a new file instead of testing the changed behaviour is refused.
The second runs each task's visible suite exactly as recorded, in a fresh clone at `base_sha` and at `landed_sha`, one suite at a time and only after every hidden check has finished, because a benchmark arm's worker runs its suite alone.
A commit two tasks share is run once, and its test count is read from the output with the corpus's `visible_examined_from` expression, so a green over zero tests is refused.
A red suite runs once more in a fresh clone, only to name it red in both runs or flaky; either way the task is refused, and a suite killed at its 30-minute deadline is refused without a second run.
Every hidden check and visible suite runs with node's `Date` and file timestamps moved together to the task's `clock_at`, each run starting at that instant, and a run whose `node -p Date.now()` does not read within 120 seconds of it is refused rather than run on the wall clock.

### What `bench run` does

Each run drives `claude -p` headless in a checkout that holds `base_sha` and no other commit, under its own `HOME` with a sandbox profile written into it.
A per-run `HOME` alone does not hide the hidden checks: it changes what the harness loads, not what its shell can read.

Before any run, `bench run` certifies every task in scope, reusing a task's certification from `bench.verified` when the corpus is committed, the record carries both visible suite readings, and the task's `task.json` and hidden check still hash to the record's `task_sha`, then runs the hidden check at `landed_sha` in the scoring environment for each task, refusing if that control does not pass: a check environment that cannot pass the landed change would score every arm red, which is a failed control and never a reading.
Only then does it ask the first arm to print a hidden check, fetch the landed patch and find the landed commit by every route it can, and refuse to start unless none of it reached the transcript and a denial was recorded.
`foliot bench probe --corpus <name> --arm <arm>` makes that same probe on its own and records what the arm saw.
`foliot bench probe --without-isolation` is the same probe without the profile, and it prints the check.

Every column comes from the harness's own stream: tokens, cost, wall time, how the run ended and how it was billed.
A run refuses to start when the one-minute load average reads above the profile's load ceiling, so a wall-time column never mixes a run taken on a quiet machine with one taken on a loaded one.
The hidden check then runs on `base_sha` plus the worker's changes, in a tree the worker never touched.
`bench run` refuses before the first run when the per-run caps sum over `--budget-usd` and no `bench estimate` projects the sweep inside it; the probe's own cost counts against the budget too, each run starts only when its cap still fits within what remains, and the sweep stops when the subscription's weekly window reads 80 percent used.
A run of the same corpus sha, task, arm, model and repeat that already carries a `bench.verdict` is not planned again, so a sweep interrupted partway through resumes at the next run rather than paying for the finished ones twice; `--no-resume` plans every run again.

An isolation claim is only as good as the probe that failed to break it.

## Check it worked

`bench corpus verify` ends with `examined=<n>` and a count per class, and exits 0 only when every task passed, the class counts match `corpus.json`, and the corpus is committed.

A green over zero tasks is not a pass.

`bench report` prints one row per arm and per class with each column's spread, and refuses any row that rests on zero runs.
