---
name: contract-correspondence
description: >-
  Check whether code implements a mathematical, numeric, or formal contract
  stated in prose, types, or documentation. Use for a law, invariant,
  recurrence, rounding rule, or uniqueness claim when the question concerns
  the implementation and its registered checks. Do not use for documentary
  fact checks, a symbolic derivation review requested by name, a whole-tree
  engineering audit, an API transport migration, or live service intake.
---

# Contract correspondence

Trace each stated contract to the authoritative computation and the published result. Stay read-only unless the person also asks for a repair. Use the consumer's tools, commands and fixtures.

Read `contract-correspondence.md` in this skill directory for the procedure, evidence required for each contract and report format.

## Quick reference

```text
inventory -> classify -> trace callers and code -> inspect and run checks -> seek counterexamples -> report scope and gaps
```

## Routing

- `claims-audit` for documentary facts and quantities in prose.
- `derivation-audit` for a requested review of a symbolic argument.
- `engineering-audit` for broader product and pipeline behavior.
