# Build and check foliot before a pull request

This guide answers what to run before opening a pull request against `foliot`; [`AGENTS.md`](../../AGENTS.md) section 6 holds the rules behind it.

## Before you start

`foliot` is written in Go 1.27 with no dependencies outside the standard library.
The Linux lane needs a container runtime.

## Steps

1. Vet, test and build the tree:

   ```sh
   go vet ./...
   go test ./...
   go build -trimpath ./cmd/foliot
   ```

1. CI runs the suite on `ubuntu-24.04`, so on a macOS workstation run the Linux lane before opening a pull request; it needs a container runtime and takes a few minutes.

   ```sh
   sh scripts/linux-lane.sh
   ```

## Check it worked

All three commands in step 1 exit 0, and `sh scripts/linux-lane.sh` exits 0; it exits 2 when it has no container runtime to read Linux with, which is not a pass.
