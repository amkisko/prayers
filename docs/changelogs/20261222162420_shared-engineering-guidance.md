# Engineering rules, simulation terminology and local working copies

## Participants

- Andrei Makarov

## Decisions

Keep the failure, ownership and test rules in the existing fragments. Install the transfer procedure under `.agents/skills` so its steps apply only during a handoff.

## Effects

- `working-rules` 2.9.0 and `minimal-implementation` 1.8.0 cover tracing, regression evidence, invariant ownership, parsed values and public contracts. The one-line test exemption and fixed variation count were removed.
- `dependency-policy` 4.5.0 requires checking runtime, build, test, configuration and platform uses before removing a direct dependency. The maintenance classification changed from `healthy` to `expected`. The watch and concern categories remain.
- `writing-prose` 3.9.0 and `io-simulation` 1.2.0 distinguish operator actions, simulated state, transmitted values and observations. Reviewed package prose, skill instructions and summaries for biological metaphors and attribution of intentions. Retained the existing HTTP path `/health`. Historical releases remain unchanged.
- `collaboration-workflow` 2.6.0 points to `worktree-handoff`. The initial 1.0.0 procedure covered Git. In two temporary linked worktrees, a local transfer preserved the source index and unrelated destination file. It included a commit, staged and unstaged edits and a required untracked file. Unrelated and ignored files stayed in the source.
- `worktree-handoff` 1.1.0 uses the project's version control tools. Git and Mercurial commands are optional examples. Tests in separate local clones of each system transferred a recorded change, pending edits and a selected untracked file. An unrelated source file stayed out of the transfer and an unrelated destination file remained intact. The Mercurial check confirmed that `hg pull` imported history before `hg update` changed the working copy. These checks cover transfers within each system.
- `pray verify` reported the old lock and installed files after the source edits. `pray install --offline` refreshed both after write access to the managed skill directory was available. `make publish` wrote 17 versions to the local catalog and left 30 unchanged. `git add -- prayers/v1/artifacts` staged the 17 new archives for the tracking check.
- In temporary checkouts using a local Git source and a one-line project file, `pray install` and `pray verify` passed for both README examples. The small example produced 10,642 bytes. Adding the records, handoff and community examples produced 14,552 bytes.
- `make test validate-skills check-artifacts verify drift check-agent-context check-prayer-prose` passed with 73 tests, 212 assertions, no failures, errors or skips, 23 valid skills and 16,105 of 16,384 bytes in the publisher's `AGENTS.md`.

## Source

- [Decisions and scope](../issues/20261222162420_shared-engineering-guidance.md)
- [Distribution release 1.47.0](20261222164033_prayers-1-47-0.md)
