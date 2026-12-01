# Security audit routing and incomplete independent validation

## Participants

- Andrei Makarov (@amkisko)

## Decisions

Name repository-wide penetration tests (pentests), infiltration tests, and
exfiltration tests in the existing `amkisko/security-audit` description. Keep
the existing scope and exclusions.

When the reserved independent checker cannot complete the review, require the
run owner to check every finding that still needs validation and mark the run
`incomplete`. The procedure and recording requirements live in the package's
`references/validation-and-reporting.md`.

Record `amkisko/security-audit` 0.1.4 under Unreleased until the next
distribution release.

## Effects

- Added repository-wide test request wording to the skill description.
  First-message skill selection is unverified.
- Linked workflow step 6 to the procedure for incomplete independent validation.
- Set the local package version to 0.1.4 and recorded the changes in
  `CHANGELOG.md` under Unreleased.
- After the wording review, `pray install --offline` refreshed the provisioned
  skill and `Prayfile.lock` at 0.1.4. `pray plan` reported the lockfile and
  managed files unchanged after installation.
- `make test validate-skills verify` exited 0. The test suites ran 73 tests and
  210 assertions with zero failures, and the skill validator reported
  `security-audit` valid.

## Next

- `make package PACKAGE_DIR=packages/security-audit` and `make publish` when
  authorized
- Collect into a distribution release when ready
- After the catalog contains 0.1.4, run `pray update amkisko/security-audit` in
  consumer projects with a compatible constraint and an older locked version.

## Source

- Session review of a consumer audit that missed first-message routing and
  overstated a `needs_validation` entry-reachability claim after the reserved
  validator was canceled
- Prior live work: `docs/issues/20261008100600_security-audit-workflow.md`
- Package path: `packages/security-audit/`
