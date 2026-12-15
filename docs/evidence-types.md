# Evidence Type Registry (v0 draft)

The v0.1 set is closed. Names and failure rules are normative in [SPEC.md §5](../SPEC.md).

| Type | Meaning | Example artefact |
| --- | --- | --- |
| `evaluation` | Recorded evaluation or benchmark results for one system revision | [`examples/minimal/evidence/eval.json`](../examples/minimal/evidence/eval.json) |
| `policy` | A policy or procedure included for reviewers | [`examples/minimal/evidence/human-oversight.md`](../examples/minimal/evidence/human-oversight.md) |
| `test-result` | Output from an automated test run | [`examples/minimal/evidence/tests.json`](../examples/minimal/evidence/tests.json) |
| `sbom` | Software bill of materials, referenced rather than redefined | CycloneDX or SPDX JSON |
| `sarif` | Static-analysis or security-tool findings | A SARIF JSON report |
| `model-card` | Description of a model the system uses | [`examples/rag-claims/evidence/model-card.md`](../examples/rag-claims/evidence/model-card.md) |
| `runtime-receipt` | Facts from a run, such as tools invoked or a human gate | [`examples/agent/evidence/runtime-receipt.json`](../examples/agent/evidence/runtime-receipt.json) |
| `other` | An artefact that does not fit a named type above | Any other file the producer still wants digested |

## Future extensions (`x-*`)

Unknown types **fail** schema validation in v0.1. A future minor may allow experimental types with an `x-` prefix (for example `x-benchmark`). Until that version exists, do not use an `x-*` type in a v0.1 package.
