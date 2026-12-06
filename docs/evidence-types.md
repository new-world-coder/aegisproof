# Evidence Type Registry (v0 draft)

| Type | Meaning | Example Artefact |
| --- | --- | --- |
| `unit_test` | Automated unit/integration test run output | `go test ./...` JUnit/stdout log |
| `lint` | Static analysis or linter report | `golangci-lint` JSON report |
| `build` | Reproducible build or binary checksum | `sha256sum` manifest |
| `sbom` | Software Bill of Materials | CycloneDX / SPDX JSON |
| `attestation` | Signed provenance or SLSA attestation | `in-toto` `.intoto.jsonl` |

## Future Extensions (`x-*`)

Custom or experimental evidence types should use the `x-` prefix (for example `x-benchmark` or `x-fuzz-corpus`) so core validators can safely ignore or pass through unknown vendor-specific artefacts.
