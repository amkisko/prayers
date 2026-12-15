# Priority stack session review

This review covers how people stated engineering priorities in IDE and CLI agent sessions from October 8 to December 14, 2026. It focuses on shared guidance for iterative audit and benchmarking.

## Participants

@amkisko

## Decisions

- People repeatedly used the shorthand `correctness->security->performance->low code` in CLI requests that combined engineering audits, fixes, and benchmarking. IDE keyword searches found few exact matches. The existing `efficiency-priorities` fragment puts required tests alongside correctness and security, and puts resource use between measured performance budgets and code reduction. Document that the shorthand refers to this full order.
- `engineering-audit` already uses that order when ranking findings. The pressure loop named correctness as a constraint but left security, required tests, and the ordering of performance, resource use, and code reduction implicit. Apply the same order when choosing and accepting optimizations under load.

The review used keyword searches over IDE transcripts and CLI messages. CLI session file pairs may contain duplicates. The review counted direct requests only. The results show recurrence within the searched material. Frequency across all sessions remains unknown.

## Effects

Updated the `efficiency-priorities` and `pressure-benchmarking` package sources. The implementation record links the edits and records verification.

## Next

After the updated packages are in use, check whether people still need to restate the priorities and whether benchmark records show the checks used to accept changes. Revisit the `engineering-audit` trigger if sessions still show recurring ambiguity about when to use the pressure loop.

## Source

- [Previous session review](20261008102520_session-review.md)
- [Original efficiency priorities decision](../issues/20261130120810_efficiency-priorities.md)
- [Implementation record](../issues/20261214165846_priority-stack-guidance.md)
