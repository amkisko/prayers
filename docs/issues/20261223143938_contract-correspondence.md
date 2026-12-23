# Contract correspondence and audit routing

## Participants

- Andrei Makarov

## Decisions

Use the optional `contract-correspondence` skill to check whether the computation reached through a public entry point implements a stated mathematical, numeric or formal contract. Keep the procedure in one folder export. Consumers supply the commands and fixtures.

Keep documentary verification in `claims-audit` and symbolic arguments in `derivation-audit`. Keep protocol contracts and number lineage in `engineering-audit`. A diff review still covers the full change.

## Effects

The publisher installs the skill without composing the procedure into `AGENTS.md`. The [implementation checks](../changelogs/20261223143938_contract-correspondence.md) cover the standalone skill, the four routing updates and a rounding example.

## Next

Selection accuracy remains unmeasured. To evaluate it, compare the same requests, model and tools before and after the change. Include an implementation question, a quotation check, a paper proposition, a protocol migration and a diff that changes a rounding rule. Record selection separately from task results.

## Source

- [Skill](../../packages/contract-correspondence/skills/contract-correspondence/SKILL.md)
- [Review procedure](../../packages/contract-correspondence/skills/contract-correspondence/contract-correspondence.md)
- [Catalog](../../README.md#package-catalog)
