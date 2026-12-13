# <picture><source media="(prefers-color-scheme: dark)" srcset=".github/brand/header-dark.svg"><img alt="foliot" src=".github/brand/header-light.svg"></picture>

A Claude Code benchmark scored on hidden tests, first part of a planned coding-agent orchestrator.

For developers comparing coding agents on their own tasks (the project's task set is private).
Agents report "done" in their own words, and the words can be wrong: in one run, three claimed a task done with no branch pushed.
Two parts work today, from source ([try it](#usage)):

- `foliot bench` scores Claude Code on tasks from real repositories with tests it never saw. On macOS a sandbox hides them, and a benchmark starts only once the agent fails to print one. A test that checked nothing counts as a failure.
- `foliot replay --verify` checks an event log, the record foliot will keep of every task, for missing or out-of-order events. Here, event 5 is deleted:

```text
foliot replay --verify: log seq 5: expected seq 5, found 6 after seq 4 and 0 unreadable lines
```

The goal is an orchestrator that hands tasks to agents and accepts only passing tests; that part is design ([Limits](#limits)).

## Requirements

Go 1.27; foliot uses only the standard library.
The benchmark needs more; see [Benchmark coding agents](#benchmark-coding-agents).

## Install

This builds the `foliot` binary in the clone and installs nothing else.

```sh
git clone https://github.com/Abhijeet34/foliot.git
cd foliot
go build -trimpath ./cmd/foliot
```

## Usage

### Check an event log

`$FOLIOT_HOME` names foliot's data folder and must be an absolute path; the repository ships a sample one:

```sh
FOLIOT_HOME="$PWD/cmd/foliot/testdata/home" ./foliot replay --verify
```

It computes the state from the log twice, prints it as JSON, and ends with:

```text
replay --verify: events=12 folds=2 identical=true state_sha256=8dcbb01e543309b3df1a0b9ab8da29ffe41e68b170b823948c4a9458e880d6b1
```

A missing event, an unreadable or torn line, or two passes that disagree exits 1 and names the line, in a message that starts with `foliot`.

### Benchmark coding agents

The benchmark also needs the `claude` command line (Claude Code) and Node.js.
With a task corpus under `$FOLIOT_HOME/bench/` and the arms described in `$FOLIOT_HOME/profile/bench.json`, certify the corpus, estimate the cost, run, and report:

```sh
FOLIOT_HOME=/abs/path ./foliot bench corpus verify --corpus v1
FOLIOT_HOME=/abs/path ./foliot bench estimate --corpus v1 --arms bare-large,bare-small --repeats 3
FOLIOT_HOME=/abs/path ./foliot bench run --corpus v1 --arms bare-large,bare-small --repeats 3 --budget-usd 360
FOLIOT_HOME=/abs/path ./foliot bench report --corpus v1
```

`bench run` uses real Claude usage: each run is a headless Claude Code session on your own account.
[How to run the benchmark](docs/how-to/run-the-benchmark.md) says how the corpus is laid out and what each step refuses.

### See what is built

`./foliot --help` lists the built commands. The other 17 top-level commands ("command families" below) are planned, and each exits 2:

```sh
./foliot status
```

```text
foliot status: planned, not built (AGENTS.md section 8)
built today: foliot replay, foliot bench (2 of 19 command families)
```

## Limits

- No release and no binary to download; build from source.
- Task intake, dispatch, status and the rest of the orchestrator are design only; [AGENTS.md](AGENTS.md) section 8 marks each command built or planned.
- The benchmark drives Claude Code only.
- The benchmark's hidden checks are sandboxed on macOS only; elsewhere a run records that its check ran unconfined.
- `replay --verify` catches a missing, unreadable or out-of-order event, not an edited value: a changed number yields a different state hash, not a refusal.

## Documentation

- [What the finished foliot is designed to do](docs/explanation/design.md): one log, isolated agents, verdicts from evidence, and when it interrupts you.
- [Certify a task corpus and benchmark agents on it](docs/how-to/run-the-benchmark.md): the corpus layout and what each `foliot bench` step checks and refuses.
- [Build and test foliot before sending a change](docs/how-to/develop.md), including the Linux run CI depends on.
- [The full operating manual](AGENTS.md), written for an agent driving foliot, with every planned command and the rule behind it.

## Contributing, security and support

[CONTRIBUTING.md](CONTRIBUTING.md) says how to propose a change and what every pull request needs.
Report a vulnerability privately, never in an issue: [SECURITY.md](SECURITY.md) gives the route and the response times.
[SUPPORT.md](SUPPORT.md) says where a bug report, a feature request or a question goes, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) applies in every project space.

## Licence

Apache License 2.0, in [LICENSE](LICENSE), with the attribution in [NOTICE](NOTICE).
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists third-party components; there are none yet.
