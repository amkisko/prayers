## Use when

Adding demos, integration flows, browser or system suites, or deciding whether an example belongs in the shipped artifact.

## Purpose

Keep examples and end-to-end proof outside the shipped artifact unless the product explicitly ships them. Make failure artifacts easy to collect.

## Procedure

1. Prefer `examples/` for runnable demos and config skeletons. Exclude them from the package manifest file list by default.
2. Keep unit fixtures under the test tree. Do not confuse fixtures with publishable examples.
3. For host-framework integration, use a dedicated dummy or harness app under the test tree when that is the house pattern.
4. Gate expensive integration suites behind an environment flag so default `make test` stays fast.
5. Add browser or system suites only when the library owns person-facing UI or must prove browser behavior.
6. Keep end-to-end scripts that orchestrate multi-party flows under `examples/` or `usr/scripts/`, with logs under `tmp/`.
7. Upload failure artifacts from CI when an integration or system job fails.
8. Document how to run examples in the README without embedding secrets or private hostnames.

## Output

- Examples runnable from a checkout
- Clear exclusion from the shipped artifact
- Integration and system paths documented and gated

## Related

`layout.md` owns ship versus repo-only split. `quality-assurance.md` owns CI job shape.
