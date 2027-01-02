# Trace Query Syntax

[![CI](https://github.com/qualithm/trace-query-syntax/actions/workflows/ci.yaml/badge.svg)](https://github.com/qualithm/trace-query-syntax/actions/workflows/ci.yaml)
[![codecov](https://codecov.io/gh/qualithm/trace-query-syntax/graph/badge.svg)](https://codecov.io/gh/qualithm/trace-query-syntax)
[![Go Reference](https://pkg.go.dev/badge/github.com/qualithm/trace-query-syntax.svg)](https://pkg.go.dev/github.com/qualithm/trace-query-syntax)

Standalone Go parser and AST for [Grafana Tempo](https://github.com/grafana/tempo)'s TraceQL. Lifts
the upstream `traceql` package (and the `tempopb` message types it needs) out of `grafana/tempo`
with the server-side runtime dependencies (the gRPC service stubs, `dskit`, jaeger, prometheus
metrics) stripped away.

## Installation

```bash
go get github.com/qualithm/trace-query-syntax
```

## Usage

```go
import "github.com/qualithm/trace-query-syntax/traceql"

root, err := traceql.Parse(`{ span.http.status_code >= 500 } | count() > 1`)
if err != nil {
    return err
}
// inspect the parsed AST
```

## Upstream relationship

The `traceql/`, `tempopb/`, and `internal/` directories are copied near-verbatim from
`grafana/tempo`, with import paths rewritten to this module. See [NOTICE](NOTICE) for the exact
packages vendored and the modifications applied (gRPC stubs removed, dskit and prometheus
dependencies trimmed).

Only first-party code (the trimmed shims and this module's own files) is edited directly; the
vendored directories are refreshed via the sync workflow.

## Upstream sync

```bash
./scripts/sync-upstream.sh [TEMPO_VERSION]
```

This re-copies the vendored packages from the module cache and rewrites imports. The gRPC-stub
excision in `tempopb/tempo.pb.go` and the `tempopb/pool.go` metric trim are hand reconciliations, so
the script holds both files aside and restores them afterwards rather than regenerating them;
`internal/util/log/log.go` is a first-party shim the sync never touches. Everything else under
`traceql/`, `tempopb/`, and `internal/` is byte-for-byte upstream — the daily audit re-runs this
script and fails on any diff, so never let a formatter rewrite those files.

## Development

### Prerequisites

- [Go](https://go.dev/dl/) 1.26+

### Setup

```bash
make hooks           # point core.hooksPath at .githooks (run once per clone)
make install-tools   # golangci-lint, goimports, govulncheck, gosec
```

The tools install into `$GOPATH/bin` (`~/go/bin` by default). Put that directory on your `PATH`:

```bash
echo 'export PATH="$HOME/go/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Building & Testing

```bash
make build
make test
make test-race
make lint
```

### Security Tooling

```bash
make audit   # govulncheck
make gosec   # standalone gosec scan
```

`.github/workflows/audit.yaml` runs `govulncheck` and `gosec` daily.

The pre-commit hook formats only first-party files and refuses staged changes to the vendored tree.

## Minimum Supported Go Version

Go 1.26+.

## License

AGPL-3.0-only, as Tempo's parser is. See [LICENSE](LICENSE), and [NOTICE](NOTICE) for what came from
where. Software that imports this module and is passed on, or served over a network, has to meet the
AGPL's terms too.
