# Contract audit and routing

## Participants

- Andrei Makarov

## Decisions

Use `contract-audit` to compare written requirements with their formalization, implementation and checks. A review can stop at the model when only the translation from prose is in scope. Mathematical and numerical checks apply when the contract specifies a calculation. Keep the procedure in one folder export. Consumers supply the commands and fixtures.

This supersedes the narrower `contract-correspondence` scope in 1.48.0. Preserve the published archive. Switch the active source package, installer and routing together so that the publisher offers only one skill for this task.

Keep documentary verification in `claims-audit` and symbolic arguments in `derivation-audit`. Keep protocol contracts and number lineage in `engineering-audit`. A diff review still covers the full change.

## Effects

The [initial implementation checks](../changelogs/20261223143938_contract-correspondence.md) cover installation and a rounding example. The [contract audit review](../reviews/20261223150624_contract-audit.md) records the rename, selection cases and an executable contract that omits an ordering guarantee.

## Next

Measure implicit skill loading with repeated requests before claiming an improvement over 1.48.0. Keep the model, tools and requests fixed. Check API schema reviews separately when the initial skill list omits descriptions.

## Source

- [Skill](../../packages/contract-audit/skills/contract-audit/SKILL.md)
- [Review procedure](../../packages/contract-audit/skills/contract-audit/contract-audit.md)
- [Catalog](../../README.md#package-catalog)
