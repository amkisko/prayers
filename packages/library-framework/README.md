# amkisko/library-framework

Compose fragment and skill for public libraries that share a development and release workflow.

- `library-framework` fragment - stage intent and stop-gates for ship surface, changelog prepare, clean tree, public-path hygiene, and Makefile entry
- `library-framework` skill - layout, quality assurance, compatibility matrix, examples, release, security and privacy, maintainer tooling, Prayfile stage wiring, and note templates under `templates/`

Prefer temporary provisioning through a pray environment (`group :library` plus `PRAY_ENV=library` or `--env library`). Keep the package ungrouped longer only when maintainers use this workflow routinely. Application products that do not publish a language package usually omit it.

Generic guidance only. No project URLs, credentials, client names, or repository-specific paths. Language package registry names, forge clickpaths, and exact release commands stay in the consumer binding. Continuous quality assurance stays in this workflow; pressure benchmarking episodes stay with `amkisko/pressure-benchmarking`.

Related: `amkisko/planned-release`, `amkisko/changelog-update`, `amkisko/publish-checks`, `amkisko/security`, `amkisko/dependency-policy`, `amkisko/delivery-budgets`, `amkisko/pressure-benchmarking`, `amkisko/engineering-audit`, `amkisko/minimal-implementation`, language convention packs, `amkisko/docs-conventions`.

## Consumer example (temporary stage)

Declare the package in compose and tree destinations, then mark it with `group :library` so it provisions only when the environment is selected:

```prayfile
compose "AGENTS.md" do
  pray "amkisko/library-framework", "~> 1.0"
end

tree ".agents/skills" do
  pray "amkisko/library-framework", "~> 1.0"
end

group :library do
  pray "amkisko/library-framework", "~> 1.0"
end
```

```sh
PRAY_ENV=library pray apply
```

Without an environment, ungrouped packages still render; grouped `library-framework` stays locked but not provisioned. Drop the `group` block to keep the package always on.

Prepare-release and library-binding templates land at `.agents/skills/library-framework/templates/`.
