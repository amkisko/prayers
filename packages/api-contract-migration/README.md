# amkisko/api-contract-migration

Skill for migrating a published API surface from one request and response contract to another without confusing contract equivalence, serving work, network behavior, and user-interface behavior.

The skill is protocol-neutral. Conditional references cover client query caches and caller-selected query documents. A REST-to-GraphQL migration is one applicable case, not the default architecture.

Use `amkisko/durable-cache` for general client query and HTTP response cache contracts.

Related: `amkisko/engineering-audit` for broader review and finding priority, `amkisko/claims-audit` for external claims, and `amkisko/dependency-policy` for added runtime and generation dependencies.
