# pulumi-noderings

Pulumi provider for NodeRings, bridged from the NodeRings Terraform provider, plus its generated SDKs.

## Commands

- `make check`: full gate for the provider code (lint, `go mod tidy -diff`, unit tests). Run before finishing.
- `make lint`: golangci-lint v2.16.0 on `provider/` with the root `.golangci.yml`, then `go vet`
  on `provider/` and `examples/`. Format problems are lint findings.
- `make fmt`: fix formatting (gofmt, gci import order) in `provider/`.
- One package: `cd provider && golangci-lint run --config ../.golangci.yml ./pkg/version`
- `make test_provider`: unit tests, no account needed.
- `make hooks`: enable the pre-push lint hook (once per clone).

`make test` runs the examples against the live API and can order billed resources. Do not run it unless asked.

## Generated files

Never edit by hand: `sdk/` (all four languages), `provider/cmd/pulumi-resource-noderings/schema.json`
and `bridge-metadata.json`. Hand-written code is `provider/resources.go`, `provider/cmd/*/main.go`
and `provider/pkg/version`. After changing the mapping or bumping the Terraform provider, run
`make tfgen` and `make generate_sdks` (needs the Pulumi CLI version in `.pulumi-version`) and commit
the result. CI fails when the committed schema or SDKs are stale.

## Rules

- Never silence a check (nolint, eslint-disable, noqa, type: ignore, `as any`, rubocop:disable) to get
  green. Fix the cause. A suppression needs the specific rule name and a reason.
- Resource tokens (`noderings:index/...`) and SDK package names are public API: do not rename them.
- Imports are grouped: standard library, third party, `github.com/pulumi/`, then this module.
