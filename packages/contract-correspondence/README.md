# amkisko/contract-correspondence

Check whether code implements a mathematical, numeric, or formal contract. Trace each statement to the computation, its callers, the registered checks and the result people receive. Report what the checks establish and where the evidence ends.

The package exports one folder skill and no fragment. Add it to the project's skill tree when this review is needed.

```prayfile
tree ".agents/skills" do
  pray "amkisko/contract-correspondence"
end
```

The consumer supplies the commands, fixtures and tools. Reviews are read-only unless the person also requests a repair.

Related skills include `amkisko/claims-audit` for documentary facts, `amkisko/derivation-audit` for symbolic derivations and `amkisko/engineering-audit` for product and pipeline behavior.
