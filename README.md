# amkisko shared prayers

Central distribution point for reusable agent guidance across amkisko gems and libraries.

Packages here are generic guidance only: no project URLs, credentials, client names, deployment commands, or repository-specific paths. Project-specific context stays in the repository itself (`docs/` for documentation and working records, `usr/` for the workshop: working tools and operational material), not in shared prayers.

## Install pray

The reference CLI lives in [kiskolabs/pray](https://github.com/kiskolabs/pray).

```sh
cargo install --git https://github.com/kiskolabs/pray --locked pray
```

Repository maintenance commands require Ruby 3.4.0 or newer and Pray 1.31.0 or newer. The Makefile checks both before running. When more than one installation is on `PATH`, pass explicit paths with `RUBY=/path/to/ruby` and `PRAY=/path/to/pray`.

## Use shared prayers in a project

From your project root:

```sh
pray init
```

Point `Prayfile` at package paths while developing locally (sibling checkout under `amkisko/`):

```prayfile
compose "AGENTS.md" do
  pray "amkisko/working-rules", path: "../prayers/packages/working-rules"
end
```

After pushing this repository, consumers can switch to a git source:

```prayfile
source "amkisko", git: "https://github.com/amkisko/prayers.git"
compose "AGENTS.md" do
  pray "amkisko/working-rules", "~> 2.0"
end
```

## Small consumer example

Use a local project file for repository-specific context. The following example installs shared engineering, security, dependency and prose rules. It also installs the audit skills those rules reference.

```prayfile
prayfile "1"

source "amkisko", git: "https://github.com/amkisko/prayers.git"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "amkisko/working-rules", "~> 2.9"
  pray "amkisko/efficiency-priorities", "~> 1.1"
  pray "amkisko/security", "~> 1.5"
  pray "amkisko/dependency-policy", "~> 4.5"
  pray "amkisko/writing-prose", "~> 3.9"
end

tree ".agents/skills" do
  pray "amkisko/dependency-policy", "~> 4.5"
  pray "amkisko/claims-audit", "~> 1.1"
  pray "amkisko/engineering-audit", "~> 2.23"
end
```

## Optional packages

Select packages from the catalog below. Add fragments to `compose`, skills and templates to `tree`, and whole files with `file:`. Omit `export:` or `exports:` when only one compatible export exists.

- For a language-specific project, compose one of `ruby-conventions`, `rust-conventions`, `elixir-conventions`, `kotlin-conventions` or `swift-conventions`.
- For shared project records, compose `docs-conventions` and install its templates under `usr/templates`. Add `collaboration-workflow` for coordination.
- For implementation guidance, compose `minimal-implementation`. For external devices or services, add `io-simulation` and `finite-state-machines` as needed.
- For user interfaces, pair `preferred-stack` with `keep-the-work`. Add `background-jobs` for workers and `delivery-budgets` for shipped artifacts.
- When composing `dependency-policy`, `durable-cache` or `rfc-process`, also install the corresponding skill. For temporary library work, see the [library framework example](packages/library-framework/README.md).
- Install skill-only packages under `.agents/skills`. For transfers between local working copies, include `worktree-handoff`. For full security audits, install `security-audit` alongside `engineering-audit`.

For example, add these entries to the relevant blocks of the small example when sharing records and transferring work. Keep the existing entries in each block.

```prayfile
compose "AGENTS.md" do
  pray "amkisko/docs-conventions", "~> 3.9"
  pray "amkisko/collaboration-workflow", "~> 2.6"
end

tree "usr/templates" do
  pray "amkisko/docs-conventions", "~> 3.9"
end

tree ".agents/skills" do
  pray "amkisko/worktree-handoff", "~> 1.1"
end
```

To install community files, set the project contacts and name each destination.

```prayfile
pray do
  support_email "contact@rails.fi"
  security_email "security@rails.fi"
end

pray "amkisko/community-security", "~> 1.2", file: "SECURITY.md"
pray "amkisko/community-code-of-conduct", "~> 1.2", file: "CODE_OF_CONDUCT.md"
pray "amkisko/community-governance", "~> 1.1", file: "GOVERNANCE.md"
pray "amkisko/community-contributing", "~> 1.1", file: "CONTRIBUTING.md"
```

## Compose budget

Always-on `AGENTS.md` fragments share a 32 KiB Codex cap with project overlay. Keep the composed file under 16 KiB.

- Prefer fragments under 1 KB. Over 2 KB belongs in a skill, with a short when-pointer in the fragment.
- Do not compose `getting-started`; it is README material.
- Compose one language pack.

Resolve and render:

```sh
pray install
pray plan
pray apply
pray verify
```

## Publish or update a package

Prayfile names the catalog dest with `publish "prayers", path: "prayers"`. `make publish` uses that remote.

```sh
make publish
git add prayers/v1/artifacts
make check-artifacts
```

`make publish` then rewrites catalog `derived_metadata.topics` from package summaries (`make catalog-topics`). Artifact hash, tree hash, and signature stay. `make validate-skills` checks package `SKILL.md` frontmatter with the Ruby standard library YAML parser. `make check-artifacts` checks catalog `.praypkg` paths with the same Ruby runtime. `make test` runs those checkers' specs, the topic rewriter specs, and the security-audit run-contract specs.

`make release` runs validate-skills, publish (including catalog-topics), plan, apply, verify, then check-artifacts. If check-artifacts reports untracked files, add those paths and rerun `make check-artifacts` only. Catalog `published_at` is an integer unix time. Do not rerun `make publish` after a successful catalog write: it can rebuild a same-version artifact when package source drifted.

## Package catalog

Search by package name with `pray search contract --root prayers`. To search the package guides by topic, use `grep -i 'formal verification' packages/*/README.md`.

For contract reviews, replace `amkisko/contract-correspondence` with [`amkisko/contract-audit`](packages/contract-audit/README.md) in the skill tree. Update any local package path and run `pray install`. Use `$contract-audit` for direct requests.

| Package | Type | Summary |
|---------|------|---------|
| `amkisko/working-rules` | fragment | Language-neutral engineering working rules |
| `amkisko/efficiency-priorities` | fragment | Authoring order: performance, resources, then less code |
| `amkisko/security` | fragment | Credential, secret, tracking, and ownership hygiene for agents |
| `amkisko/docs-conventions` | fragment + note folder | docs timestamp trees, usr scripts reports support migrate, purpose, heading templates, and `usr/templates/note/` templates |
| `amkisko/dependency-issues` | fragment | Dependency bug evidence and fix suggestions |
| `amkisko/dependency-policy` | fragment + skill | Stop-before-add gate, disposition sweep, upgrade impact, fitness reassessment, vulnerability assessment, and lag metrics |
| `amkisko/ruby-conventions` | fragment | Ruby and Rails stack conventions |
| `amkisko/rust-conventions` | fragment | Rust stack conventions |
| `amkisko/elixir-conventions` | fragment | Elixir and OTP stack conventions |
| `amkisko/kotlin-conventions` | fragment | Kotlin stack conventions |
| `amkisko/swift-conventions` | fragment | Swift conventions for apps, libraries, CLIs, servers, and scripts |
| `amkisko/durable-cache` | fragment + skill | Cache and rebuildable derived state versus durable truth |
| `amkisko/minimal-implementation` | fragment | Smallest correct change under efficiency priorities |
| `amkisko/finite-state-machines` | fragment | Explicit lifecycle modeling, including digital and physical state |
| `amkisko/branch-naming` | fragment | Branch prefix conventions |
| `amkisko/preferred-stack` | fragment + skill | Language by proximity, UX, and visual-assessment communication |
| `amkisko/planned-release` | fragment + skill | Release commitment, collection period, and process signals |
| `amkisko/keep-the-work` | fragment | Stay on the failed place and keep answers after a refusal |
| `amkisko/background-jobs` | fragment | Shallow jobs, enqueue context, retries, destination failure |
| `amkisko/delivery-budgets` | fragment | CI size and build-timing budgets for shipped artifacts |
| `amkisko/io-simulation` | fragment | Device and service simulation with adjustable inputs and fault injection |
| `amkisko/writing-prose` | fragment | Plain technical writing checks |
| `amkisko/claims-audit` | fragment + skill | Claim hygiene and factual verification |
| `amkisko/rfc-process` | fragment + skill | RFC numbering, template, types, and statuses |
| `amkisko/rejected-changes` | fragment | Changes likely rejected in review |
| `amkisko/publish-checks` | fragment | Pre-publish engineering checklist |
| `amkisko/library-framework` | fragment + skill | Optional workflow for developing, testing and publishing public libraries |
| `amkisko/collaboration-workflow` | fragment | Durable context, discovered improvements, and agent traces |
| `amkisko/getting-started` | fragment | How to install pray and wire a consumer |
| `amkisko/engineering-audit` | skill | Pipeline and product audit with application reliability checks for reconnect and resume |
| `amkisko/api-contract-migration` | skill | Evidence-led API contract migration with separated measurement planes |
| `amkisko/operational-signal-intake` | skill | Provider-neutral intake for live service, reliability, security, and user-impact evidence |
| `amkisko/changelog-update` | skill | Changelog layering and house style |
| `amkisko/public-surface-recon` | skill | Blackbox public web recon: HTTP, archives, public repos only |
| `amkisko/infer-conventions` | skill | Identify repository conventions and enforce them with executable checks |
| `amkisko/session-review` | skill | Review agent sessions for repeated work, corrections, and reusable patterns |
| `amkisko/ci-review` | skill | Retrospective over CI runs with ranked fix proposals |
| `amkisko/change-review` | skill | Review a git diff with coverage and falsify-before-report |
| `amkisko/worktree-handoff` | skill | Transfer scoped changes between local working copies and verify the result |
| `amkisko/agent-artifact` | skill | Review skill files, prompt templates, MCP configs, and tool schemas |
| `amkisko/agent-discovery` | skill | When and what to publish for agent HTTP discovery on a product site |
| `amkisko/derivation-audit` | skill | Audit formal claims, registered checks, and symbolic derivation scope |
| `amkisko/contract-audit` | skill | Contract verification and spec-to-code review, including formal verification, invariants, math audit and numerical correctness |
| `amkisko/agent-run-supervision` | skill | Supervise a live tool-calling run with ceilings and barriers |
| `amkisko/security-audit` | skill | Full repository security audit with coverage ledger and independent validation |
| `amkisko/pressure-benchmarking` | skill | Measure load, calibrate budgets and verify optimizations |
| `amkisko/community-security` | file | Shared SECURITY.md |
| `amkisko/community-code-of-conduct` | file | Shared CODE_OF_CONDUCT.md |
| `amkisko/community-governance` | file | Shared GOVERNANCE.md |
| `amkisko/community-contributing` | file | Shared CONTRIBUTING.md |

## Layout

```text
prayers/                  # distribution root (index, metadata, artifacts)
packages/                 # package sources (.prayspec + content)
Prayfile                  # publisher manifest for this repo
Makefile                  # install, publish, release, serve, clean
```

## Links

- [GitHub](https://github.com/amkisko/prayers)
- [GitLab](https://gitlab.com/amkisko/prayers)
- [SonarCloud](https://sonarcloud.io/project/overview?id=amkisko_prayers)
- [Snyk](https://snyk.io/test/github/amkisko/prayers)
- [Codecov](https://app.codecov.io/github/amkisko/prayers)
- [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/amkisko/prayers)
