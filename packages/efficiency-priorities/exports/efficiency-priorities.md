## Efficiency priorities

Preserve correctness and security. Pass required tests. Then apply this order.

1. Measure hot-path performance against named budgets and meet them.
2. Minimize measured resource use within requirements.
3. Reduce code while meeting those budgets and using no more resources.

`correctness->security->performance->low code` is optional shorthand for this order.

Unmeasured faster, cheaper, or smaller claims stay inference.
