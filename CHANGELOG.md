# CHANGELOG

## Unreleased

## 1.49.0 (2026-12-23)

- Use `contract-audit` 1.0.0 to check whether a formal specification captures a written requirement, whether the code satisfies it and what the tests or proofs establish. Check for omitted cases and unintended restrictions alongside mathematical and numerical errors.
- Replace `amkisko/contract-correspondence` with `amkisko/contract-audit` in the `.agents/skills` tree of your `Prayfile`. Update any local package path to point to `packages/contract-audit`, then run `pray install`. Use `$contract-audit` for direct requests. The previous archive remains in the catalog.
- Route written contract reviews to `contract-audit` from `claims-audit` 1.2.4, `derivation-audit` 1.1.3, `engineering-audit` 2.23.3 and `change-review` 1.1.3.

## 1.48.0 (2026-12-23)

- Use `contract-correspondence` 1.0.0 to trace a mathematical, numeric or formal contract to the code that computes the published result. See what the registered checks establish and which cases remain unverified.
- Route implementation checks to `contract-correspondence` from `claims-audit` 1.2.3, `derivation-audit` 1.1.2, `engineering-audit` 2.23.2 and `change-review` 1.1.2.
- Require Pray 1.31.0 or newer for repository maintenance. Refresh `Prayfile.lock` for verification and compose `AGENTS.md` in `Prayfile` order.

## 1.47.0 (2026-12-22)

- Trace failures to their cause and preserve the original scenario in `working-rules` 2.9.0. Apply the same test requirements to changes of any size in `minimal-implementation` 1.8.0.
- Check runtime, build, test and configuration uses before removing a direct dependency in `dependency-policy` 4.5.0. Update maintenance reports to use `expected` in place of `healthy`.
- Describe computers and simulations through operations and observations in `writing-prose` 3.9.0. Distinguish simulated, transmitted and displayed values in `io-simulation` 1.2.0.
- Transfer work between local working copies with the project's version control tools. Use `collaboration-workflow` 2.6.0 with the optional `worktree-handoff` 1.1.0 skill for Git, Mercurial and other systems.
- Distinguish missing telemetry from evidence of normal operation in `operational-signal-intake` 1.0.4. Check controller conflicts in `engineering-audit` 2.23.1 and protocol support in `durable-cache` 2.1.1.
- Clarify accessible controls and recovery after a failed action in `preferred-stack` 1.7.2 and `keep-the-work` 1.4.1. Use observable operations in RFC names with `rfc-process` 1.2.2.
- Clarify how to check existing project conventions in `infer-conventions` 1.0.2 and when to enable the library workflow in `library-framework` 1.0.1. Distinguish completed run reviews in `ci-review` 1.1.2 from continuous checks in `delivery-budgets` 1.0.3.
- Start with a smaller consumer configuration in the README and add optional packages for the tasks each project needs.

## 1.46.0 (2026-12-15)

- Teach `amkisko/efficiency-priorities` 1.1.0 to read the four-step shorthand with resource use ahead of code reduction.
- Give `amkisko/pressure-benchmarking` 1.3.0 the same order for choosing and accepting optimizations. Preserve correctness, security, and required tests before considering benchmark gains.
- Publish `amkisko/docs-conventions` 3.9.1: drop design-only framing from plan note skeletons and `Intent:` from changelog skeletons; keep optional `Scope:` and `Date:` near the title.
- Add application reliability mode to `amkisko/engineering-audit` 2.23.0. Check whether an open screen updates, retains work, and continues receiving changes after a connection returns. Use the same procedure for other interruptions within the requested flow.
- Give `amkisko/durable-cache` 2.1.0 the general client query cache checks. Use `amkisko/api-contract-migration` 1.1.0 to compare cache behavior across the old and new API paths.
- Route reports of stale or stalled flows after reconnect, resume, or restart from `amkisko/operational-signal-intake` 1.0.3 to application reliability mode.

## 1.45.0 (2026-12-11)

- Give `amkisko/writing-prose` 3.8.1 a repeatable review procedure for checking meaning, obligations, and uncertainty after edits.
- In `amkisko/engineering-audit` 2.22.2, track coverage through successive audit passes and rerun the reproducing check and affected paths after each authorized fix.
- Add `amkisko/library-framework` 1.0.0: stageable spine for public library layout, quality assurance, compatibility matrix, release prepare and deliver, open-source security and privacy, and maintainer tooling; routes load ladders and ceiling ratchet work to `pressure-benchmarking`.

## 1.44.0 (2026-12-10)

- Expand `amkisko/engineering-audit` 2.22.1 with checks for account recovery, identity protocols, business operations, GraphQL, cloud workloads, release controls, browser extensions, and learned systems.
- Document which controls to review at each stage of an attacker path in `amkisko/engineering-audit` 2.22.1 and how to record coverage in `amkisko/security-audit` 0.1.6.
- Add scope tiers and hostname observations to `amkisko/public-surface-recon` 1.5.0. Keep unchecked references visible in reports and redact credential-shaped values before recording or reporting observations.

## 1.43.0 (2026-12-01)

- Add an optional issue investigation template in `docs-conventions` 3.9.0 to trace symptoms, evidence, and causes through to a verifiable fix plan.

## 1.42.0 (2026-12-01)

- Name repository-wide penetration, infiltration, and exfiltration test requests in the `amkisko/security-audit` 0.1.4 description. Require the run owner to review findings that still need validation and mark the run incomplete when the independent checker cannot finish.
- Add `amkisko/efficiency-priorities` 1.0.0: always-on authoring order after correctness and security is hot-path performance budgets, then lowest resource use that meets the requirement, then less code; unmeasured faster, cheaper, or smaller claims stay inference.
- Publish `amkisko/engineering-audit` 2.20.0: same efficiency order for review ranking after danger and certainty; wire performance and resource modes to the fragment.
- Publish `amkisko/minimal-implementation` 1.7.0: smallest correct change stays under that order; measured budgets beat code size.
- Publish `amkisko/collaboration-workflow` 2.5.1: shorten the always-on fragment for the pre-inference byte budget.
- Publish `amkisko/dependency-policy` 4.4.0: disposition sweep (keep, upgrade, remove, replace, absorb, fitness-reassess) with record contract and hardening-episode handoff on full audits and upgrade/remove/replace/absorb requests.
- Publish `amkisko/pressure-benchmarking` 1.2.0: own the hardening episode sequence after dependency dispositions (engineering-audit read-only, cooker from candidates, record routing).
- Publish `amkisko/engineering-audit` 2.21.0: trigger after dependency dispositions for ranked candidates before pressure-benchmarking; keep audit read-only in a hardening episode.
- Publish `amkisko/docs-conventions` 3.8.0: note that `docs/dependencies/` is for upstream defects, not proactive graph audits (routing detail stays in dependency-audit and pressure-benchmarking skills).

## 1.41.0 (2026-11-19)

- Require a failing executable check before fixing an audit finding after a separate fix request; keep audits report-only and iterative; lead with replicated findings while still listing high-potential theories as needing validation (`amkisko/working-rules` 2.8.0, `amkisko/engineering-audit` 2.19.0, `amkisko/security-audit` 0.1.3).

## 1.40.0 (2026-11-16)

- Require checkable prayer instructions, explicit obligations, and named technical conditions in `amkisko/writing-prose` 3.8.0; remove filler and unrelated definitions while preserving uncertainty.
- Replace unspecified destructive-action safeguards with confirmation or undo checks in `amkisko/engineering-audit` 2.18.0; name observed recovery outcomes in `amkisko/operational-signal-intake` 1.0.2.

## 1.39.0 (2026-11-12)

- Add `amkisko/swift-conventions` 1.0.0: host-independent Swift conventions for apps, libraries, command-line tools, servers, and scripts, with conditional UI, permission, and input rules.
- Publish `amkisko/ruby-conventions` 1.5.0, `amkisko/rust-conventions` 1.2.0, `amkisko/elixir-conventions` 1.1.0, and `amkisko/kotlin-conventions` 1.1.0: require a named unmet requirement before adding execution layers; preserve each tree's declared runtime.
- Publish `amkisko/preferred-stack` 1.7.1: cross-reference the Swift language pack.
- README consumer example names `swift-conventions` beside the other language packs.

## 1.38.0 (2026-11-11)

- Publish `amkisko/docs-conventions` 3.6.0: ship blank note skeletons under `templates/note/` and provision them to consumers via a `note` folder export at `usr/templates/note/`; include `plans` in the five-heading template; document optional `Scope:`, `Intent:`, and `Date:` lines near the title; align dependency skeletons with Participants.
- Publish `amkisko/docs-conventions` 3.7.0: always name the current human operator under Participants; do not omit that section; take the name from the session display name or confirmation, not from git or OS identity marks.
- Publish `amkisko/dependency-issues` 3.1.0: list Participants on dependency notes and point at `usr/templates/note/dependency.md` when provisioned.
- Publish `amkisko/dependency-issues` 3.2.0: require Participants with the current human operator on dependency notes (no omit-when-unknown).
- README consumer example: `docs-conventions ~> 3.7`, `dependency-issues ~> 3.2`, and tree `usr/templates` for note skeletons.

## 1.37.0 (2026-11-11)

- Publish `amkisko/engineering-audit` 2.17.0: name entitlement-surface over-delivery and capability disclosure; require exact-asset views so layouts and assets omit capabilities the principal cannot use; prove with two-principal asset and bootstrap diffs; wire client, HTTP cache, contract, and product-surface companions.

## 1.36.0 (2026-11-09)

- Publish `amkisko/dependency-policy` 4.3.0: on upgrades, map changelog or release notes to this tree's usage; classify patch-safe, adapt-needed, or blocked; split must-adapt, may-adopt, and do-not-adopt work; when measured load shows a dependency no longer meets named requirements, reassess replace, remove, or narrow first-party work before custom code.
- Publish `amkisko/pressure-benchmarking` 1.1.0: when the pressure cooker stalls inside a third-party package with no high-confidence first-party candidate, record dependency fitness failure and route to dependency-audit upgrade impact.
- Publish `amkisko/minimal-implementation` 1.6.0: reassess an existing dependency through dependency-audit before writing custom replacement code.

## 1.35.0 (2026-11-06)

- Add `amkisko/pressure-benchmarking` 1.0.0: calibrate meters before baseline, raise load, ratchet ceilings with named propose-basis per series, require samples-per-load >= 3 for gate/propose/write, run at least ten optimize/prove pressure-cooker cycles on a named primary series, and stop when gate, audit candidates, and noise floor allow. Tree the skill under `.agents/skills`.
- Publish `amkisko/delivery-budgets` 1.0.2, `amkisko/dependency-policy` 4.2.1, and `amkisko/engineering-audit` 2.16.1: point Related at `pressure-benchmarking` for load ladders and ceiling ratchet episodes.

## 1.34.0 (2026-11-03)

- Publish `amkisko/ruby-conventions` 1.4.1: ban `example.com` / `.org` / `.net` in fixtures, docs hosts, and fake email; local app hosts use `*.rails.fi`; fictional remotes and non-local fake mail use `<title>.<hash>` (for example `demo.7c3e9a1b`).
- Publish `amkisko/public-surface-recon` 1.4.1: replace illustration hosts with `*.demo.7c3e9a1b` (`<title>.<hash>`), not `example.com`.
- README consumer example emails use `@rails.fi`; ruby-conventions constraint `~> 1.4`.

## 1.33.0 (2026-11-02)

- Add `amkisko/api-contract-migration` 1.0.0: preserve per-surface observable behavior while changing a published API contract; separate contract, serving, request, and interface evidence; qualify HTTP cache, caller-selected query, client-cache, security, and benchmark claims; retire old paths after named consumers and rollback windows close.
- Publish `amkisko/engineering-audit` 2.16.0: separate pre-inference selection from loaded instructions; connect resource comparisons to their owning packages; route published API replacements to `api-contract-migration`; keep migration performance claims in separate comparable planes.
- Publish `amkisko/dependency-policy` 4.2.0: require comparable before-and-after resource samples when a dependency change alters a resolved graph or runtime pin; preserve the active worktree in isolated checkouts and require authorization before repository or forge writes.
- Publish `amkisko/delivery-budgets` 1.0.1: connect continuous ship-path budgets to dependency upgrade comparisons, engineering audit, CI review, and publish checks.
- Publish `amkisko/agent-artifact` 1.3.0: audit pre-inference selection separately from loaded instructions; trace authorization, bounded action, failure, completion, and evidence; benchmark routing separately from execution; keep review-only requests read-only.
- Publish `amkisko/public-surface-recon` 1.4.0: put use cases and exclusions in the frontmatter selector so routing does not depend on an unloaded skill body.
- Validate skill names against packaged directory names and required local read references against safe existing paths. Check package metadata with the prayer prose gate. Require Ruby 3.4.0 and Pray 1.26.0 before maintenance commands run.
- Keep this repository's generated `AGENTS.md` within its 16 KiB pre-inference budget: retain repository-wide working, security, documentation, dependency, prose, review, publish, and collaboration rules; leave task-specific state-machine, branch, release, stack-selection, minimal-implementation, and claim procedures to on-demand skills. Add a failing size gate to tests and release checks.

## 1.32.0 (2026-10-29)

- Publish `amkisko/preferred-stack` 1.7.0: define native-first as nearest semantic authority plus execution proximity; keep house language shortcuts; add a skill with proximity bands for greenfield and polyglot selection; tree the skill beside the compose fragment.
- Publish `amkisko/minimal-implementation` 1.5.2: point Related at `preferred-stack` for language choice when no tree owns the path yet.
- Add `amkisko/planned-release` 1.2.0: shrink the compose fragment to commitment, collection period, `YYYYwNN` period label, and prepare/deliver calendar events; move defaults, vocabulary, invariants, binding, and lifecycle into the skill.
- Add `amkisko/planned-release` 1.1.0: keep cadence, vocabulary, and invariants in the compose fragment; move binding checklist, lifecycle procedure, and process-signal measurement into a skill with `references/process-signals.md`. Trees without milestone collection are out of scope.
- Add `amkisko/planned-release` 1.0.0: compose fragment for two-week sprint cadence, ISO week release ids (`YYYYwNN`), release collection into a milestone, optional candidate, cut versus publish, project bindings, and forge-queryable process signals with sample identity, audit disposition, and project baseline ceilings. Trees without milestone collection are out of scope.
- Publish `amkisko/branch-naming` 1.0.2: point Related at `planned-release` (fragment plus skill) and separate candidate `trunk/<title>` from the stable-line role.

## 1.31.0 (2026-10-23)

- Publish `amkisko/delivery-budgets` 1.0.0: compose fragment for named artifact size budgets, sibling build-timing reports, and required when/where sample identity on every sample; skip only when the tree never becomes shipped bytes.

## 1.30.0 (2026-10-22)

- Publish `amkisko/durable-cache` 2.0.0: cover soft and persistent caches, materialized and reconciled state, content-addressed computation caches, and shared HTTP response caches; define truth, reusable identity, consistency, rebuild, invalidation, deletion, concurrency, isolation, and resource budgets; compose and tree the package together.
- Publish `amkisko/engineering-audit` 2.14.3: align cache and derived-state checks with the `durable-cache` contract, route detailed lifecycle review to that skill when available, and inspect cache invalidation, rebuild, and source-load signals.

## 1.29.0 (2026-10-21)

- Publish `amkisko/docs-conventions` 3.5.0: add `docs/plans` for uncertain future design notes; mark `docs/issues` as certain current live work and `docs/changelogs` as factual past; six timestamp trees.
- Publish `amkisko/collaboration-workflow` 2.5.0: put design-only exploration under `docs/plans`.
- Include `docs/plans` in the plain-prose check for timestamp-tree notes.

## 1.28.0 (2026-10-21)

- Publish `amkisko/docs-conventions` 3.4.1: name a confirmed current operator under Participants and keep solo sessions explicit.
- Prevent participant misattribution: do not infer identity from repository or machine metadata.
- Retain the five-heading structure when adapting ticket outlines.
- Check timestamp-tree notes and catalog JSON for plain-prose formatting; normalize generated catalog summary separators to ASCII.

## 1.27.0 (2026-10-20)

- Publish `amkisko/docs-conventions` 3.3.0: name `usr/scripts` for maintainer scripts invoked from a checkout, Makefile, CI, or a runner on a named path; keep `usr/reports`, `usr/support`, and `usr/migrate` as before.
- Publish `amkisko/ruby-conventions` 1.3.2: point Related at `usr/scripts` plus the console workshop trees.

## 1.26.0 (2026-10-20)

- Publish `amkisko/docs-conventions` 3.2.0: name `usr/reports` for read-only analysis and investigation console scripts (no mutations); name `usr/support` for product and customer support console scripts that mutate or write (person runs after review; agents do not run against a live process); keep `usr/migrate` for schema and data migration scripts for manual running; do not invent `usr/console`.
- Publish `amkisko/ruby-conventions` 1.3.1: point Related at `usr/reports`, `usr/support`, and `usr/migrate`.

## 1.25.0 (2026-10-08)

- Add `amkisko/security-audit` 0.1.2: full repository security audit with reconnaissance, explicit coverage ledger, bounded agent budget, independent validation, checked source and evidence references, truthful complete or incomplete run status, reject unknown JSON fields in run documents, and cached source line counts in the path verifier; tree beside `engineering-audit`; do not compose it into AGENTS.md.
- Add `amkisko/agent-discovery` 1.0.2: maturity ladder for product sites that publish agent HTTP discovery; site-type gating; RFCs before drafts; no vendor readiness score chase; tree under `.agents/skills`; do not compose into AGENTS.md.
- Publish `amkisko/writing-prose` 3.7.0: prefer keyboard-accessible ASCII for structure; forbid Unicode arrows, em dashes, ellipsis characters, and similar glyphs in docs, prayers, and deliverable templates; pipelines use lists or ASCII-only text.
- Publish `amkisko/public-surface-recon` 1.3.2: add `agent-discovery-surface` prayer for robots, Link headers, markdown negotiation, and bounded well-known probes; site-type gating; plain-prose investigation templates with labeled bullets; numbered typical pipeline; ASCII punctuation; do not invoke MCP tools or call third-party scanners by default.
- Publish `amkisko/engineering-audit` 2.14.2: separate coverage state from finding verdict; security finding contract and safe validation rules; learned-systems treats public agent discovery documents as a trust boundary; companions for supply chain and release, cloud deployment, protocols and messaging, availability abuse, data isolation, and local application.
- Publish `amkisko/agent-artifact` 1.2.2: separate local skill trees from HTTP-published discovery; public skill markdown and discovery JSON stay untrusted and secret-free.
- Publish `amkisko/agent-run-supervision` 1.2.1: cap total agent invocations, reserve validator capacity, allow one bounded malformed-result retry, and record incomplete terminal runs.
- Publish `amkisko/security` 1.5.0: robots.txt and Content-Signal style preferences are not authentication or a technical block.
- Publish `amkisko/claims-audit` 1.2.2: add `references/external-skill-intake.md` for external skill research intake.
- Align prayer and skill prose with writing-prose: strip non-mandatory bold and markdown tables; replace inaccessible Unicode punctuation with ASCII stand-ins across `docs-conventions` 3.1.1, `dependency-issues` 3.0.1, `dependency-policy` 4.1.2, `changelog-update` 3.0.2, and related package patch bumps.
- Add `usr/scripts/check_prayer_prose.rb` and wire it into `make test`, `make check-prayer-prose`, and `make release`; reject package markdown tables, bold emphasis, and non-ASCII punctuation (README.md skipped); failure line numbers match the original file after YAML frontmatter and code fences.
- Add GitHub Actions `Test` workflow (`.github/workflows/test.yml`) running `make validate-skills` and `make test` on pull requests and pushes to `main`.
- Add `docs/release-runbook.md` and `docs/ci.md` (GitHub Actions is the in-repo CI host).

## 1.24.0 (2026-10-07)

- Publish `amkisko/docs-conventions` 3.1.0: add `docs/reviews` for one review episode; five timestamp trees.
- Publish `amkisko/session-review` 1.2.0: durable review notes use `docs/reviews`.
- Add `amkisko/ci-review` 1.1.0: retrospective over CI runs; group failures by root cause; separate wall-clock and queue times; review re-runs, cache usage, and required check lanes; rank at most five fixes; durable notes under `docs/reviews`; tree under `.agents/skills`; do not compose it into AGENTS.md.
- Publish `amkisko/keep-the-work` 1.4.0: alternate-id GET redirects show; mutations stay; redisplay typed values the widget rewrote; confirm that cannot run is not consent; failed catalog picker keeps the typed query.
- Publish `amkisko/preferred-stack` 1.6.0: product locale for person-facing dates; combobox with paged live list for growing association catalogs; empty assignment default; write commands look like commands.
- Publish `amkisko/ruby-conventions` 1.3.0: path generate and lookup order; no global find; path(record) versus string id; date text when product locale differs; TimeZoneConverter prepend; association pickers reuse paged list API.
- Publish `amkisko/working-rules` 2.7.0: after an identifier shape change, search path helpers that pass a string id.
- Publish `amkisko/engineering-audit` 2.12.0: product-surface asks locale dates, paged pickers, empty assignment, and confirm; contracts treat uuid primary key as the only id field.

## 1.23.0 (2026-09-22)

- Rewrite catalog `derived_metadata.topics` from each package summary after `make publish`. Drop function words that pray 1.20.0 still ranks as topics.
- Add `make catalog-topics`. Include it in `make publish` and `make test`. Keep existing package versions and artifact hashes.

## 1.22.0 (2026-09-22)

- Publish `amkisko/docs-conventions` 3.0.0: working records live under `docs/` timestamp trees; `docs/` also holds maintained guides; placement does not imply polish or currency; `usr/` is the workshop for working tools and operational material.
- Publish `amkisko/dependency-issues` 3.0.0: store upstream defect evidence under `docs/dependencies/`.
- Publish `amkisko/changelog-update` 3.0.0: engineering drafts live under `docs/changelogs/`.
- Publish `amkisko/writing-prose` 3.6.0: plain-prose checks apply to `docs/` timestamp trees.
- Publish `amkisko/working-rules` 2.6.0: follow docs-conventions for `docs/` timestamp-tree filenames.
- Publish `amkisko/collaboration-workflow` 2.4.0: follow docs-conventions for `docs/`.
- Publish `amkisko/claims-audit` 1.2.0: working notes and evidence bundles use `docs/` timestamp trees.
- Publish `amkisko/engineering-audit` 2.11.0: issue findings use `docs/issues/`.
- Publish `amkisko/dependency-policy` 4.1.0: unresolved signals stay in `docs/issues/`; evidenced defects in `docs/dependencies/`.
- Publish `amkisko/session-review` 1.1.0: durable review notes use `docs/issues` and `docs/dependencies`.
- Publish `amkisko/change-review` 1.1.0: durable findings use `docs/issues`.
- Publish `amkisko/agent-artifact` 1.1.0: durable findings use `docs/issues`.
- Publish `amkisko/derivation-audit` 1.1.0: durable findings use `docs/issues`.
- Publish `amkisko/agent-run-supervision` 1.1.0: durable findings use `docs/issues`.

## 1.21.0 (2026-09-21)

- Declare the local catalog dest in Prayfile as `publish "prayers", path: "prayers"`.
- Publish `amkisko/claims-audit` 1.1.0: formal-claim scope, freeze from artifacts, isolated contrary pass.
- Publish `amkisko/engineering-audit` 2.10.0: agent-artifact inventory, evidence kinds and security dispositions, isolation and lifecycle, performance shapes, lineage, and skippable HTTP, client, and native companions.
- Publish `amkisko/security` 1.4.0: apply the no-live-secret rule to skill files, prompt templates, and MCP environment settings; return protocol-level failures for invalid credentials.
- Publish `amkisko/working-rules` 2.5.0: wipe test, side effects after commit, hot-path budget, stale dependents.
- Publish `amkisko/background-jobs` 1.1.0: no outbound call from the write path; bounded desired-state reconciliation.
- Publish `amkisko/keep-the-work` 1.3.0: restore in-progress answers after a process restart.
- Publish `amkisko/finite-state-machines` 1.3.0: later artifact is not an earlier gate; cache generation is not the durable commit.
- Publish `amkisko/docs-conventions` 2.5.0: one home per fact; supersede in place; name what the product does not do.
- Publish `amkisko/rejected-changes` 1.1.0: aliases and shims when the old shape should have been deleted.
- Publish `amkisko/publish-checks` 1.1.0: review generated changes before requesting revisions; review from the author's own understanding.
- Publish `amkisko/minimal-implementation` 1.5.0: small runnable check before the main path of an unproven method.
- Publish `amkisko/public-surface-recon` 1.1.0: reconnaissance, not an autonomous pentest runner.
- Publish `amkisko/rust-conventions` 1.1.0: do not block the async runtime; separate control-plane IO from large data transfers.
- Add `amkisko/change-review` 1.0.0: review a git diff with coverage and falsify-before-report; tree under `.agents/skills`; do not compose into AGENTS.md.
- Add `amkisko/agent-artifact` 1.0.0: review skill files, prompt templates, MCP configs, and tool schemas; tree under `.agents/skills`; do not compose into AGENTS.md.
- Add `amkisko/derivation-audit` 1.0.0: formal-claim and registered-check review; tree under `.agents/skills`; do not compose into AGENTS.md.
- Add `amkisko/agent-run-supervision` 1.0.0: live tool-call ceilings and human barriers; tree under `.agents/skills`; do not compose into AGENTS.md.
- Add `amkisko/durable-cache` 1.0.0: cache versus durable truth; compose only on multi-instance shared-store services.
- Add `amkisko/kotlin-conventions` 1.0.0: Kotlin stack conventions; compose one language pack.

## 1.20.0 (2026-09-18)

- Add `amkisko/session-review` 1.0.0: review agent sessions for repeated work, corrections, and reusable patterns; recommend the smallest script, tool, prayer package, convention, or no action; tree under `.agents/skills`; do not compose into AGENTS.md.
- Publish `amkisko/writing-prose` 3.5.0: signed comments on a public tracker speak as the account holder; cite only what a public reader can open and check; do not expose source material that is not already public; do not post source material without consent.
- Publish `amkisko/security` 1.3.0: when a live secret, credential, or confidential trace appears in the session, treat it as a security event, tell the person, do not quote the value, and do not send it to another third party or public surface.
- Publish `amkisko/writing-prose` 3.5.1: point signed-comment related text at the security session notice.

## 1.19.0 (2026-09-17)

- Publish `amkisko/preferred-stack` 1.5.0: when a change presents a person-facing surface, name it and record a visual assessment as a team signal; pictures and previews stay source locators.

## 1.18.0 (2026-09-14)

- Publish `amkisko/engineering-audit` 2.9.0: double-check untrusted input at a trusted layer and again at the write; inventory ingress and mutations of request state, memory, cache, and storage.

## 1.17.0 (2026-09-14)

- Add `amkisko/infer-conventions` 1.0.0: find how a tree actually writes; encode genuine forks as formatter, linter, architecture-test, or CI checks; tree under `.agents/skills`; do not compose into AGENTS.md.
- Publish `amkisko/working-rules` 2.4.0: sibling files and executable checks beat shared defaults; mixed styles stay a split until a path boundary explains both.
- Publish `amkisko/minimal-implementation` 1.4.0: match the tree's structural height; a consistent absence of a layer is a convention.
- Publish `amkisko/docs-conventions` 2.4.0: conventions that matter fail a command; they do not live in `usr/docs`.
- Publish `amkisko/collaboration-workflow` 2.3.0: when encoding how this tree writes, use infer-conventions.

## 1.16.1 (2026-09-14)

- Refresh catalog `published_at` to integer unix time across all published packages.

## 1.16.0 (2026-09-14)

- Publish `amkisko/engineering-audit` 2.8.0: name object-level authorization failures; use abstract syntax tree search to list candidate lookups; prove gaps with two-principal replay.

## 1.15.0 (2026-09-08)

- Add `amkisko/public-surface-recon` 1.0.0: blackbox public recon from HTTP, archives, and public repositories; tree under `.agents/skills`; do not compose into AGENTS.md.
- Require authorized targets for `amkisko/public-surface-recon`: operator, written permission, or named bounty or disclosure scope; redact personal data by default; do not spoof a User-Agent to bypass a block or quote live secret files.

## 1.14.0 (2026-09-08)

- Add `amkisko/operational-signal-intake` 1.0.0: separate observed conditions, consequences, and hypotheses; correlate provider-neutral live evidence; route reliability, security, privacy, and user-impact work without treating a signal as proof.
- Publish `amkisko/engineering-audit` 2.7.2: route live evidence through operational signal intake before deeper observability review.
- Run `make check-artifacts` with the Ruby standard library.

## 1.13.0 (2026-09-07)

- Add `make validate-skills`: check package skill frontmatter with the Ruby standard library YAML parser.
- Publish `amkisko/writing-prose` 3.4.0: target invented objections and empty contrasts; preserve meaning, necessary negation, scope, and uncertainty when editing.
- Publish `amkisko/working-rules` 2.3.0: require observed evidence for reported completed actions and exact commands and results for validation.
- Publish `amkisko/engineering-audit` 2.7.1 and `amkisko/changelog-update` 2.1.1: preserve necessary negation in direct findings and prose reviews.

## 1.12.0 (2026-09-05)

- Publish `amkisko/dependency-policy` 4.0.0: invoke assessment when ordinary work exposes a plausible dependency vulnerability or exploitation signal; record target applicability, four assessment statuses, priority inputs, and disposition.
- Publish `amkisko/collaboration-workflow` 2.2.0: put concrete improvements to shared guidance or skills in the live-work queue.

## 1.11.0 (2026-09-01)

- Publish `amkisko/minimal-implementation` 1.3.0: first-party packaging stop-gate; unpublished in-repo package for a second in-repo caller or for code with no product runtime.
- Publish `amkisko/ruby-conventions` 1.2.0: unpublished in-repo gem layout; development and test Bundler group isolation.

## 1.10.0 (2026-08-30)

- Add `amkisko/background-jobs` 1.0.0: shallow, idempotent workers; capture request context at enqueue; record destination failure.
- Publish `amkisko/working-rules` 2.2.0: fix the cause of a race; prefer positive names; compute at write when a read cannot paginate.
- Publish `amkisko/security` 1.2.0: ownership-set lookups; fail closed; untrusted user-supplied URLs; rate-limit authentication.
- Publish `amkisko/minimal-implementation` 1.2.0: three real uses before an abstraction; drop unused public methods.
- Publish `amkisko/finite-state-machines` 1.2.0: when who and when matter, model the event as a record.
- Publish `amkisko/keep-the-work` 1.2.0: a live refresh or reconnect must not wipe work still on the place.
- Publish `amkisko/preferred-stack` 1.4.0: label icon-only controls; hide decorative duplicates from the accessibility tree.
- Publish `amkisko/engineering-audit` 2.7.0: ownership versus parameter access; worker request-local context; destination failure versus our code; refresh that wipes in-progress work.
- Publish `amkisko/docs-conventions` 2.3.0: `usr/migrate` holds live console-first scripts for a change that must run before new code is on the process.
- Publish `amkisko/ruby-conventions` 1.1.0: page data backfills and log progress; point pre-process fills at `usr/migrate`.

## 1.9.0 (2026-08-29)

- Publish `amkisko/community-code-of-conduct` 1.2.0: name the acts (admit uncertainty, own generated code, correct politely, report harassment).
- Publish `amkisko/community-security` 1.2.0: email security details privately; keep secrets and personal data out of public-model prompts.
- Publish `amkisko/keep-the-work` 1.1.1: show the error on the requested place.
- Publish `amkisko/minimal-implementation` 1.1.1: smallest correct change.
- Publish `amkisko/publish-checks` 1.0.1: split the publish beats into separate checks.
- Publish `amkisko/finite-state-machines` 1.1.1: tries and automata for searchable vocabularies.
- Publish `amkisko/working-rules` 2.1.1: readability, structure, and clarity are product qualities.

## 1.8.0 (2026-08-29)

- Publish `amkisko/engineering-audit` 2.6.0: optional product-surface, privacy, performance, observability, security, contract, and learned-systems modes; skip when they do not apply; stay on concepts, not named frameworks.
- Publish `amkisko/dependency-policy` 3.2.0: freshness pass records libyears or equivalent lag (total, average, major-version distance) with coverage and spike results.

## 1.7.0 (2026-08-29)

- Add `amkisko/keep-the-work` 1.1.0: after a refusal, stay on the place they used and keep the work they already did.
- Publish `amkisko/preferred-stack` 1.3.0 and `amkisko/minimal-implementation` 1.1.0: point humane UX and refusal recovery at keep-the-work.
- Publish `amkisko/engineering-audit` 2.5.0: after a refusal, ask whether the person can still operate on the place they used; for every executable tree, measure memory, CPU, storage, network, and energy against a named ceiling, and ask which emissions identify a person or device.
- Publish `amkisko/security` 1.1.0: treat device fingerprints, tracking identifiers, and silent analytics marks as personal data.
- Publish `amkisko/docs-conventions` 2.2.0: keep agent traces in `usr/docs/issues`, `usr/docs/changelogs`, `usr/docs/meetings`, and `usr/docs/dependencies`. Pitch, plan, and the open queue stay in the live-work issue.
- Publish `amkisko/writing-prose` 3.3.0, `amkisko/dependency-issues` 2.1.0, and `amkisko/dependency-policy` 3.1.0: follow that layout.

## 1.6.0 (2026-08-18)

- Add `make check-artifacts`: every catalog `.praypkg` path must exist and be git-tracked.
- Publish `amkisko/engineering-audit` 2.1.0: when the system talks to external services, devices, operators, or actuators, also inspect who commands whom, interface faults, and digital versus physical state.
- Publish `amkisko/io-simulation` 1.1.0: the plant control UI covers injectable faults: unavailable, slow, valid but false, stale, protocol meaning change, partition, clock disagreement, reset, freeze, drift, duplicated command, command after timeout, reconnect replay, two authorities, and obsolete operator display.
- Publish `amkisko/finite-state-machines` 1.1.0: name both the digital machine and the physical machine when those states can split.

## 1.5.0 (2026-08-18)

- Add `amkisko/io-simulation` 1.0.0: ship a simulated plant and a control UI when the product depends on live IO from an external service.
- Publish `amkisko/writing-prose` 3.2.0: technical names use instrument and protocol words; body and organism metaphors stay out of contracts and code.
- Publish `amkisko/rfc-process` 1.2.0: RFC titles, registrar names, and identifiers follow that vocabulary.

## 1.4.0 (2026-08-18)

- Publish `amkisko/rfc-process` 1.1.0: product RFCs specify a design; version numbers belong in changelogs.

## 1.3.0 (2026-08-18)

- Add `amkisko/rfc-process` 1.0.0: RFC numbering, template, types, and statuses as a fragment plus skill.
- Publish `amkisko/writing-prose` 3.1.0: treat consecutive short sentences that only restated the same beat as a punchline stack.
- Publish `amkisko/community-contributing` 1.1.0 and `amkisko/community-governance` 1.1.0: keep the rules in plain language.

## 1.2.0 (2026-08-15)

- Remove `getting-started` and unused language packs from this repo always-on compose.
- Publish `amkisko/dependency-policy` 3.0.0: keep the stop-before-add gate in the fragment; move selection heuristics into the skill.
- Publish `amkisko/working-rules` 2.1.0 and `amkisko/collaboration-workflow` 2.1.0: point at `docs-conventions` instead of restating paths.
- Split `amkisko/changelog-update` 2.1.0: short skill pointer, procedure in `changelog-update.md`.
- Publish `amkisko/writing-prose` 3.0.0: treat ease, diversity, coherence, mechanics, and claims as separate constructs; keep agency on the person; point material claims at `claims-audit`.
- Add `amkisko/claims-audit` 1.0.0: claim hygiene fragment plus verification skill with an optional evidence bundle.
- Document compose, tree, and pray `file:` destinations in consumer examples.
- Publish `amkisko/getting-started` 1.1.0 with destination DSL guidance.

## 1.1.3 (2026-07-27)

- Bump `community-security` and `community-code-of-conduct` to 1.1.0: replace contact and security emails with `((pray:support_email))` and `((pray:security_email))` placeholders (requires pray CLI with symbol templating).

## 1.1.2 (2026-07-26)

- Add `amkisko/security` 1.0.0: Credentials and Secrets guidance for AGENTS.md (secret stores, reference-only config, no live credentials in argv, history, commits, issues, or logs).
- Publish `amkisko/working-rules` 2.0.2: move Credentials and Secrets out of working-rules into `amkisko/security` (2.0.1 briefly carried that section).

## 1.1.1 (2026-07-26)

- Publish `amkisko/docs-conventions` 2.1.1: ban local absolute paths and private material (secrets, credentials, tokens, API keys, personal private data) from `docs/` and `usr/docs/`; prefer repository-relative paths.
- Publish `amkisko/docs-conventions` 2.1.0: Participants list humans only; mention software only under Decisions, Effects, or Source when needed for execution or later analysis.

## 1.1.0 (2026-07-26)

- Add community file packages: `community-security`, `community-code-of-conduct`, `community-governance`, and `community-contributing` (exact-file exports for SECURITY.md, CODE_OF_CONDUCT.md, GOVERNANCE.md, and CONTRIBUTING.md).

## 1.0.0 (2026-07-05)

- Publish 17 shared agent guidance packages under the `amkisko` namespace.
- Add pray distribution metadata, publisher Makefile, and consumer getting-started docs.
- Normalize package naming to `amkisko/*` and remove local-machine defaults from rollout scripts.
