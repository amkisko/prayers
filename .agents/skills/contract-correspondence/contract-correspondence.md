# Review the implementation against the contract

## Identify each claim

Inventory each material contract in scope. Record its location, statement, domain and quantifiers. Preserve units, preconditions and exceptions. Split compound statements when they require different evidence.

Classify each claim as a theorem, model consequence, implementation contract, simulation estimate, empirical estimate, empirical unknown or documentary claim.

Distinguish an identity from equality of solution sets and one-way implication. For every rewritten condition, show both sides, the domain and which directions hold. Record the statement and hypotheses of each standard or theorem used as support. Check where those hypotheses hold.

## Trace the computation

Follow the callers from the published entry point to the computation and back to the returned or displayed result. Compare the code, types, contract documentation, tests and fixtures. Check conversions, defaults and rounding along the path.

Name one authoritative implementation per invariant and cite the evidence for that choice. If several paths compete or no implementation exists, report the gap. Track independent checks separately from duplicated production logic.

Record whether each step uses exact integers or rationals, decimals, floating point, saturating or wrapping integers, or an external library. Identify the library operation and its guarantees when relevant. For an exact claim computed in floating point, report the stated tolerance and where it applies. Flag a missing tolerance. Never invent one or present approximate agreement as proof of equality.

## Determine what the checks cover

Inspect which checks the repository registers, which actually run and what they assert. A Boolean table certifies only its registered rows. A numeric example cannot establish a quantified claim. Test or solver order cannot establish uniqueness.

For each layer the contract needs, record whether it exists and what it covers. Explain why any missing layer matters. Omit irrelevant layers.

- Written derivation with explicit hypotheses.
- Machine-checked proof or type-level invariant and its scope.
- Exhaustive finite enumeration with domain bounds and a frozen result.
- Independent second implementation that does not import the first.
- Comparison with a neighboring engine in the same tree. Identify any shared logic.
- Witness, counterexample or negative case.
- Existing property, fuzz or boundary test.
- Comparison with an external reference under a stated common contract.
- Surface check that the CLI, API or UI invokes the tested function.

## Reproduce and challenge the result

Run the repository's safe reproduction commands when available. Prefer its documented commands. Use an isolated copy or temporary output for checks that write files. If a check cannot run safely, record the reason and the evidence still needed. The review requires no new dependencies. Any proposal to add a property testing library falls under `dependency-policy`.

For a freeze, regenerate the result from its producer and compare it with the recorded artifact. Never hand-edit a freeze to obtain a match. For two implementations, run both on the same inputs under the same assumptions and compare outputs.

Seek contrary cases at domain edges, on invalid inputs and wherever the implementations disagree. Preserve a reproducing input and the expected and observed results.

Run the checker for any machine-checked proof. Record the exact statement proved, the trusted facts and how the proof relates to the executed code. A timeout, unevaluated expression or failed solver check stays unresolved until a counterexample or a closed proof settles the claim.

Agreement between implementations establishes agreement on the cases compared. Shared assumptions can still be wrong. Separate evidence about the model from empirical validation against observations.

## Report

Lead with blocking mismatches between the stated contract and the code. Give each contract a short list covering the following points.

- Location, kind, statement, domain and quantifiers.
- Authoritative implementation path, arithmetic and published surface.
- Required check layers, checks that ran, commands and results, including any freeze, proof or witness.
- Outcome, what the passing assertions certify and what remains outside their scope.

Use the `claims-audit` outcomes `supported`, `partially supported`, `unsupported`, `outdated`, `contested` or `unverifiable`. Use `unresolved` when a solver or missing runtime prevents a conclusion.

List contracts without implementations, implementations without stated contracts, duplicated invariants and freezes that cannot be reproduced.

Return findings in the requested channel. When authorized to record durable findings, use `docs/issues` per `docs-conventions`.
