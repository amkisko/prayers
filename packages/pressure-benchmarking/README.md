# amkisko/pressure-benchmarking

Skill for iterative pressure benchmarking: calibrate the meter, raise load, lower resource ceilings, then run at least ten optimize/prove cycles until the product stays under the new ceilings. Also owns the hardening episode sequence after dependency dispositions (engineering-audit candidates, cooker fixes, record routing).

Tree this skill under `.agents/skills`. Do not compose it into `AGENTS.md`.

Measurement commands, ceiling files, and harness parsers stay in the consumer repository. This package owns the procedure and report contract.

## Related

- `amkisko/efficiency-priorities` defines the order for choosing and accepting optimizations.
- `amkisko/delivery-budgets` owns continuous size and timing gates for shipped artifacts.
- `amkisko/dependency-policy` covers before-and-after measurements for dependency changes and reassessment when measurements show a dependency fails to meet requirements.
- `amkisko/engineering-audit` provides resource and budget review and ranked candidates for the loop.
