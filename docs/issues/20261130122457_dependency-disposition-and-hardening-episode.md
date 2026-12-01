# Dependency disposition sweep and hardening episode

## Participants

- Andrei Makarov (@amkisko)

## Decisions

Encode the recurring two-phase dependency hardening request as skill
procedure, not a new package.

Phase 1 lives in `amkisko/dependency-policy` 4.4.0: Pass 4 disposition sweep
(`keep`, `upgrade`, `remove`, `replace`, `absorb`, `fitness-reassess`) with a
record contract. Write open work under `docs/issues/` or a finished audit under
`docs/reviews/`. Do not store proactive graph audits under `docs/dependencies/`.
When follow-on work is wanted, Next names a hardening episode.

Phase 2 lives in `amkisko/pressure-benchmarking` 1.2.0
`references/hardening-episode.md`: resolve dispositions from the open note,
apply them, run engineering-audit read-only, run the pressure cooker from
ranked candidates, route records. The always-on collaboration-workflow
fragment stays unchanged so the 16 KiB compose budget holds; skill
descriptions select the hardening episode. `amkisko/engineering-audit`
2.21.0 and `amkisko/docs-conventions` 3.8.0 gain matching triggers and a
short dependencies-tree clarification.

Absorb maps "core" to stdlib, framework, installed transitive, or narrow
first-party; custom stays last under existing minimal-implementation gates.

## Effects

- Added `packages/dependency-policy/skills/dependency-audit/references/disposition-sweep.md`
- Wired Pass 4 and record/handoff into dependency-audit skill routing and
  `dependency-audit.md`
- Added `packages/pressure-benchmarking/skills/pressure-benchmarking/references/hardening-episode.md`
- Bumped package specs: dependency-policy 4.4.0, pressure-benchmarking 1.2.0,
  engineering-audit 2.21.0, docs-conventions 3.8.0
- CHANGELOG Unreleased lists the four publishes
- `make plan apply verify check-agent-context`: ok (16358/16384 bytes)
- `make validate-skills check-prayer-prose`: ok (skills valid; prose ok)

## Next

- Collected into distribution release 1.42.0 on `trunk/1.42.0` (catalog published). Merge, tag `v1.42.0`, and GitHub release remain.

## Source

- session analysis of recurring phrases: dependency audit dispositions plus
  record; then work dispositions with engineering-audit and pressure
  benchmarking iterative fixes and recorded defects
- `packages/dependency-policy/`
- `packages/pressure-benchmarking/`
- `packages/engineering-audit/`
- `packages/docs-conventions/`
- prior: `docs/issues/20261109125517_upgrade-impact-and-dependency-fitness.md`
