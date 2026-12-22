## Dependency policy

Before adding a third-party package, check the standard library, framework and installed dependencies. Add a package only for an unmet requirement with tests that demonstrate the behavior.

When a change removes the last use of a direct dependency, check runtime, build, test, configuration and platform-specific uses. If none remain, remove its manifest entry and refresh applicable lockfiles in the same change.

A manifest declares dependencies. A lockfile records the resolved graph. A registry distributes packages. Hot paths include security, authentication, cryptography, IO and request handling.

Run `dependency-audit` for direct dependency changes, graph audits, releases with hot-path package changes and plausible signs of a vulnerability or exploitation. Record evidence and assessment in the issue or dependency record. For full audits or requests to upgrade, remove, replace or absorb packages, follow the skill for dispositions, records and hardening.

On resolved lockfile graph or runtime-pin upgrades (automated or human), map upstream changelog or release notes to this tree's usage, then gather before/after resource samples for install or graph storage, resident memory, CPU or a stated proxy, and shipped bundle or image size when the product ships bytes. Use isolated checkouts and the same consumer-owned measure commands on both revisions. Report the comparison; write to a change request only when authorized. Cheaper or smaller without comparable samples is inference. Absolute ship-path ceilings stay in `delivery-budgets`. When measured load shows a dependency no longer meets named requirements, reassess replace, remove, or narrow first-party work through dependency-audit before custom code.

Related: `dependency-issues` records upstream defects found during real work; `minimal-implementation` covers YAGNI before adding deps and before custom replacement; `engineering-audit` covers code and pipeline review; `delivery-budgets` owns continuous size and build-timing gates; `pressure-benchmarking` owns load ladders and ceiling ratchet episodes, not one-change upgrade deltas.
