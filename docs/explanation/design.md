# What foliot is designed to do

This page answers what the finished `foliot` is meant to be, for a reader deciding whether the design fits their work; none of it is built yet except where it says so.

`foliot` is a planned orchestrator for coding agents.
It is meant to take a software task from a person, ask up front what the request leaves open, hand the work to an existing coding agent running headless in its own git worktree, and decide "done" only from evidence the agent did not produce itself.
The code built so far lives in `cmd/foliot/`; [`AGENTS.md`](../../AGENTS.md) holds the full design.

- **One log as the source of truth.** Every event is appended to one log, and the current state is computed from that log alone.
- **Headless workers.** Each task attempt runs one coding agent in its own worktree with its own `HOME`, and `foliot` reads the agent's structured event stream instead of its screen.
- **Verdicts from recorded evidence.** A task passes on a check that was captured with a count of what it examined, never on an agent's own claim, and a check that examined nothing is not a pass.
- **No model in the loop.** The only model call is at intake, where it drafts the questions a request leaves open before anything is dispatched.
- **Quiet by default.** It speaks up for an irreversible action awaiting approval, a blocker, or a milestone that needs a decision; everything else is a one-line status on demand.

[`AGENTS.md`](../../AGENTS.md) is the operating manual written for that design.

## Known limits

There is no usable binary and no release yet.
`go build ./cmd/foliot` today produces a program that prints its version, runs `foliot replay --verify` over an existing log, certifies the benchmark corpus with `foliot bench corpus verify`, and runs the bare benchmark arms with `foliot bench run`, `estimate`, `report` and `probe`.
Everything else on this page describes the design, not working software.
Every `foliot` command [`AGENTS.md`](../../AGENTS.md) names is planned and does not exist yet, except `foliot replay --verify` and the `foliot bench` commands.
