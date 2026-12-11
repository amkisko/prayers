# Library framework prayer

## Participants

- amkisko prayers maintainers

## Decisions

- Publish a stageable prayer for the shared working and publishing spine used across amkisko public libraries, without naming individual libraries or language package marketplaces.
- Package id `amkisko/library-framework` 1.0.0 with fragment and skill (nested prayers plus note skeletons under skill `templates/`).
- Prefer temporary provisioning via `group :library` and `PRAY_ENV=library` / `--env library`. Longer retention only when the consumer tree follows the spine day to day.
- Concept vocabulary only in shared text. Project binding stays in the consumer repository.
- Continuous quality assurance and quality control stay in `prayers/quality-assurance.md`. Load ladders, ceiling ratchet, and pressure-cooker episodes route to `pressure-benchmarking`; utilization candidates route to `engineering-audit`.
- One folder export only (skill). Note skeletons ship inside the skill so compose and tree destinations do not fight over multiple folder exports.
- Install the skill under `.agents/skills` in this publisher repo without a group so maintainers can use it here. Do not compose the fragment into this repo's `AGENTS.md`.

## Effects

- New package sources under `packages/library-framework/`.
- Prayfile path declaration and skills tree entry.
- README catalog and stage usage note.
- CHANGELOG Unreleased bullet for 1.0.0.
- In an isolated consumer, `pray apply --env library` exited successfully without rendering the fragment or the skill. After correcting the example, `pray --env library apply` and `PRAY_ENV=library pray apply` both rendered both exports on Pray 1.27.0 and 1.27.1. Applying with the environment unset removed both exports.
- The release instructions distinguish audit, preparation, and delivery authority. The provisioning instructions keep credentials in a secret store or OS credential helper.
- `make test validate-skills check-artifacts verify drift` passed. The test suite reported 73 runs and 211 assertions without failures, errors, or skips.

## Next

- Shipped in prayers 1.45.0 prepare (`docs/changelogs/20261211094730_prayers-1-45-0.md`).

## Source

Plan: library-framework prayer from analysis of amkisko library trees and agentfile multi-surface release patterns.
