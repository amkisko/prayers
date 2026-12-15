# Recognize the priority shorthand in benchmarking

## Participants

@amkisko

## Decisions

Use the full `efficiency-priorities` order when interpreting the four-step shorthand and when choosing and accepting optimizations under load. A measured gain in the primary series cannot compensate for a failed correctness, security, or other required check.

## Effects

- Updated the `efficiency-priorities` fragment to explain the shorthand and prepared version 1.1.0.
- Added the decision order to the `pressure-benchmarking` procedure and related package metadata for version 1.3.0. Clarified how the existing sample and cycle minimums apply.
- `make test validate-skills` passed with 73 test runs, no failures or errors, and 22 valid skills. `git diff --check` passed.
- In a temporary checkout copy, `pray verify` initially reported a stale lock after `pray install --offline --locked`. `pray update` resolved the new local versions. A second `pray install --offline --locked` and `pray verify` passed. `make check-agent-context` measured 16,337 of 16,384 bytes. The rendered fragment and installed pressure procedure matched the sources.
- `pray package packages/efficiency-priorities` and `pray package packages/pressure-benchmarking` completed successfully in the temporary copy.

## Source

- [Session review](../reviews/20261214144240_priority-stack-session-review.md)
- [Efficiency priorities fragment](../../packages/efficiency-priorities/exports/efficiency-priorities.md)
- [Pressure loop](../../packages/pressure-benchmarking/skills/pressure-benchmarking/references/pressure-loop.md)
