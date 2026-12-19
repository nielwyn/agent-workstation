# Go defaults

Readable version of `agent/stacks/go.md`. The agent loads it automatically when a project has a `go.mod` file.

| Topic | Default |
|---|---|
| HTTP routing | Standard `net/http` with the Go 1.22+ route patterns, not chi or gin, unless the project already uses one |
| Database migrations | `pressly/goose`, not golang-migrate, unless the project already uses it |
| Errors | Always wrapped with context (`%w`), never ignored, checked with `errors.Is`/`errors.As` |
| Context | Passed as the first argument, never stored in a struct |
| Goroutines | Each one needs a way to stop. Tests run with `-race` when concurrency changes |
| Types | No `any` or `interface{}` to dodge typing. Small interfaces, defined where they're used |
| Tests | Table-driven, standard `testing` package, `httptest` for handlers |

**Checks the agent runs before calling something done:** `gofmt`, `go vet`, `golangci-lint`, `go test` and `go build`, whichever the project has set up.

To add another stack (Rust, Node and so on), ask an agent to *"add a stack file for X to the workstation"*. It will create `agent/stacks/x.md` and `human/x.md`.
