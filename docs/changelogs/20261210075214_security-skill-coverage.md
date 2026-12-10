# Security skill coverage

## Participants

- Andrei Makarov (@amkisko)

## Decisions

Expand defensive control assessment and authorized public inventory in the existing skills.

## Effects

- `amkisko/engineering-audit` 2.22.1 adds control checks for account lifecycle, identity protocols, business operations, GraphQL, hosted workloads, releases, extensions, and learned systems. It also maps infiltration, persistence and lateral movement, exfiltration, and cover-up into source-review stages.
- `amkisko/security-audit` 0.1.6 routes source reviews to those controls and records stage coverage in the existing ledger schema.
- `amkisko/public-surface-recon` 1.5.0 adds scope tiers and hostname inventory. Both report formats distinguish authorized checks, unchecked references, and operator follow-up. Credential-shaped observations carry a redacted locator and evidence classification.

## Source

- Scope and verification: `docs/issues/20261210075214_security-skill-coverage.md`.
