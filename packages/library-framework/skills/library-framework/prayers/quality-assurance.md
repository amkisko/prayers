## Use when

Setting or reviewing lint, test, coverage, supply-chain, or CI gates for a public library.

## Purpose

Make quality assurance entrypoints stable for humans and CI: lint, types, tests, coverage, supply-chain checks, and CI gates. Prefer Makefile targets over ad-hoc one-off commands. Continuous quality control stays on these entrypoints; load ladders and ceiling ratchet episodes belong to `pressure-benchmarking`.

## Procedure

1. Expose `make lint` (or equivalent) that runs the formatter or style checker and any type validation the tree ships.
2. Expose `make test` that depends on lint when that is the house habit, then runs the unit and integration suite.
3. Use a parallel test runner when the suite is large enough to benefit; keep failure merge and shard behavior documented.
4. Collect coverage when CI or release requires it; merge worker output before reporting.
5. Run dependency advisory checks across every committed lockfile the tree maintains.
6. Include secret scanning and workflow lint in the local or CI lint bundle when the tree uses a multi-linter runner.
7. Keep CI on a matrix of supported runtimes and host stacks. Pin action revisions. Prefer read-only contents permissions by default.
8. Optionally publish coverage and test result artifacts to the house reporting services; mark non-blocking scanners as continue-on-error only when the binding says so.
9. Prefer a registry publish dry-run in CI that validates package metadata without credentials.
10. Optionally run a supply-chain scorecard-class workflow on the default branch for public signal.

## Output

- Named lint and test entrypoints
- CI jobs for quality, matrix test, and optional coverage
- Advisory and secret checks wired or explicitly deferred in the binding

## Related

`delivery-budgets` owns continuous size and build-timing ceilings. `pressure-benchmarking` owns calibrate, load-ladder, ceiling-ratchet, and pressure-cooker optimize/prove episodes. `dependency-policy` owns when to run a full dependency audit. `ci-review` owns retrospective CI health review. `engineering-audit` owns resource and budget review when utilization claims need ranked candidates.
