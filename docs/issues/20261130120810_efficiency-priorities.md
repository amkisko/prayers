# Efficiency priorities fragment and audit wiring

## Participants

Andrei Makarov (@amkisko)

## Decisions

Encode authoring efficiency order as always-on compose fragment `amkisko/efficiency-priorities`: after correctness, security, and required tests, prefer hot-path performance budgets, then lowest resource use that still meets the requirement, then less code. Unmeasured faster, cheaper, or smaller claims stay inference.

Wire the same order into `engineering-audit` ranking and into performance and resource modes. Align `minimal-implementation` so measured budgets beat code size. Compose the fragment in this repository's `AGENTS.md`. Shrink `.agents/project.md` and `collaboration-workflow` so the 16 KiB pre-inference ceiling still holds.

## Effects

- Added `packages/efficiency-priorities/` 1.0.0.
- Bumped `engineering-audit` to 2.20.0, `minimal-implementation` to 1.7.0, `collaboration-workflow` to 2.5.1.
- Updated this tree's `Prayfile` compose and README consumer example plus catalog row.
- `make install plan apply verify`: exit 0; `AGENTS.md` includes Efficiency priorities; skills provisioned.
- `make check-agent-context`: ok (16207/16384 bytes).
- `make check-prayer-prose validate-skills test`: exit 0; prose ok; 21 skills valid; 73 runs, 0 failures.

## Next

- Collected into distribution release 1.42.0 on `trunk/1.42.0` (catalog published). Merge, tag `v1.42.0`, and GitHub release remain.

## Source

- `packages/efficiency-priorities/`
- `packages/engineering-audit/`
- `packages/minimal-implementation/`
- `packages/collaboration-workflow/`
- `.agents/project.md`
- `Prayfile`
