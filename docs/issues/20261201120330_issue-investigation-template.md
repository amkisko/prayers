# Issue investigation template

## Participants

- Andrei Makarov

## Decisions

Add an optional `issue-investigation.md` to the `docs-conventions` note export for active work where event order, competing explanations, or the risk of a fix affects the next decision. Keep the shared heading order. Record symptoms, evidence, and cause analysis under Effects. Record the proposed or agreed fix and risks under Decisions. Use Next for the immediate check or decision.

Use the ordinary issue template for short work. Keep review findings in the review record and link to the live-work issue when implementation starts.

## Effects

- With 3.8.0, `pray plan && pray install && pray apply && pray verify && test -f usr/templates/note/issue-investigation.md` in an isolated consumer exited 1 at the file check. Pray verified the original six templates.
- With 3.9.0, the same command exited 0 in the isolated consumer. `cmp` matched all seven provisioned templates to their sources.
- `make install && make plan && make apply && make verify` exited 0 in this repository. `pray publish --root` with an isolated catalog produced a 3.9.0 archive. `tar -xOf` and `cmp` confirmed the archived investigation template matched the provisioned copy.
- Drafted three example notes. The ordinary issue fit the short template. The open investigation named competing causes and a check that would distinguish them. The confirmed case tied the cause to a comparison and gave a verifiable fix plan.
- `make check-prayer-prose check-agent-context` and `make validate-skills test check-artifacts` passed. The test suites ran 73 tests with 210 assertions. `git diff --check` passed.

## Next

None. Shipped in prayers 1.43.0 (`v1.43.0`).

## Source

- [Earlier note template decision](20261111181328_docs-note-templates.md)
- [Investigation template](../../packages/docs-conventions/templates/note/issue-investigation.md)
- [Template selection and consumer update](../../packages/docs-conventions/README.md#template-issue-investigations)
- [prayers 1.43.0 cut notes](../changelogs/20261201120605_prayers-1-43-0.md)
- [CHANGELOG 1.43.0](../../CHANGELOG.md#1430-2026-12-01)
- Tag `v1.43.0`; GitHub release https://github.com/amkisko/prayers/releases/tag/v1.43.0

