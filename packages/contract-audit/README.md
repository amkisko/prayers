# amkisko/contract-audit

Check whether a written software contract survives translation into types, executable specifications, tests, proofs and running code. Report which clauses the implementation satisfies, which the evidence covers and where the two diverge.

## When to use it

- Contract verification. Does the implementation preserve the documented invariant when a request fails?
- Formal verification. Does the proved postcondition capture every case allowed by the specification?
- Spec-to-code review. Which callers enforce the precondition and which bypass it?
- Math audit. Does the calculation follow the published formula, including rounding at the boundary?
- Numerical correctness. Do the reference and production implementations agree within the stated tolerance?

## Install

Add the folder skill to the project's skill tree.

```prayfile
tree ".agents/skills" do
  pray "amkisko/contract-audit"
end
```

The consumer supplies the commands, fixtures and tools. Reviews are read-only unless the person also requests a repair.

## Related

Use `amkisko/claims-audit` for documentary facts, `amkisko/derivation-audit` for symbolic derivations and `amkisko/engineering-audit` for protocol compatibility or broader product behavior.
