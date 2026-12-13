# foliot

A planned coding-agent orchestrator: each task runs headless in its own worktree, judged only on independent evidence.

For someone who hands software tasks to an existing coding agent and wants "done" decided by a check the agent did not produce, not by the agent's own claim.
`foliot` is meant to ask up front what a request leaves open, run the agent headless in its own git worktree, and record every step in one log.

> [!NOTE]
> Pre-release: there is no release yet; a source build can replay and verify its event log (`foliot replay --verify`) and benchmark coding agents (`foliot bench`), and every other command is planned.

## Requirements

Go 1.27; `foliot` has no dependencies outside the standard library.

## Install

```sh
git clone https://github.com/Abhijeet34/foliot.git
cd foliot
go build -trimpath ./cmd/foliot
```

## Usage

`foliot replay --verify` reads the event log under `$FOLIOT_HOME`, folds it into the current state twice, and prints the state when both folds are byte-identical.
The repository ships a sample log to try it on:

```sh
FOLIOT_HOME="$PWD/cmd/foliot/testdata/home" ./foliot replay --verify
```

It prints the folded state as JSON, then ends with:

```text
replay --verify: events=12 folds=2 identical=true state_sha256=8dcbb01e543309b3df1a0b9ab8da29ffe41e68b170b823948c4a9458e880d6b1
```

`./foliot --help` lists every command that is built.

## Documentation

- [What foliot is designed to do](docs/explanation/design.md): the five design rules, one log, headless workers, verdicts from evidence, no model in the loop, quiet by default.
- [Verify the corpus and run the benchmark](docs/how-to/run-the-benchmark.md): what `foliot bench corpus verify`, `estimate`, `run`, `probe` and `report` check and refuse.
- [Develop foliot](docs/how-to/develop.md): the checks to run before a pull request, including the Linux lane CI depends on.

## Contributing, security and support

[`CONTRIBUTING.md`](CONTRIBUTING.md) says how to propose a change and what every pull request needs, and [`AGENTS.md`](AGENTS.md) holds this project's own rules.
Report a vulnerability privately, never in an issue: [`SECURITY.md`](SECURITY.md) gives the route and the response times.
[`SUPPORT.md`](SUPPORT.md) says where a bug report, a feature request or a question goes.
Everyone taking part is held to the [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## Licence

Apache License 2.0, in [`LICENSE`](LICENSE), with the attribution in [`NOTICE`](NOTICE).
Third-party components are listed in [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md); there are none yet.
