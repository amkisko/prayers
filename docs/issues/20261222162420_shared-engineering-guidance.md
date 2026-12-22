# Shared engineering guidance and simulation terminology

## Participants

- Andrei Makarov

## Decisions

- Preserve the original failure until its cause is understood. Test the behavior regardless of the size of the change. Base abstraction and compatibility decisions on current uses, supported contracts and rollback requirements.
- Use the version control tools available in each working copy. Keep tool-specific commands as examples in the optional transfer skill. Require explicit scope for content-only transfers when history cannot be preserved. Keep temporary coordination local and retain decisions in project records. Approval profiles and shared build settings depend on the consumer.
- Describe operations and observable states in guidance about computers and simulations. Keep existing identifiers exact. Review terminology in context because a formatting check cannot determine who performed an action.

## Effects

The original consumer example selected 23 fragments with 38,181 source bytes before composition. The revised example separates shared defaults from optional features. The [engineering note](../changelogs/20261222162420_shared-engineering-guidance.md) records package, terminology and installation checks.

## Source

- [Consumer examples](../../README.md#small-consumer-example)
- [Prose review procedure](../../packages/writing-prose/README.md#iterative-prose-audit)
- [Worktree transfer procedure](../../packages/worktree-handoff/skills/worktree-handoff/SKILL.md)
