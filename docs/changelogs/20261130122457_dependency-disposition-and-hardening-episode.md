# Dependency disposition sweep and hardening episode

Intent: Encode recurring dependency-audit dispositions and the follow-on
hardening episode without a new package.

## Participants

- Andrei Makarov (@amkisko)

## Decisions

Ship skill and fragment updates under Unreleased until the next distribution
cut: dependency-policy 4.4.0, pressure-benchmarking 1.2.0, engineering-audit
2.21.0, docs-conventions 3.8.0.

## Effects

- Pass 4 disposition sweep and record contract in dependency-audit
- Hardening episode sequence in pressure-benchmarking
- Engineering-audit and docs-conventions triggers/routing aligned
- Local path provision applied; AGENTS.md under 16 KiB (16358/16384)

## Next

- Collected into distribution release 1.42.0 on `trunk/1.42.0`. Merge, tag, and GitHub release remain.

## Source

- `docs/issues/20261130122457_dependency-disposition-and-hardening-episode.md`
