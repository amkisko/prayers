# Library framework

## Purpose

Use this package for public library layout, quality checks, and releases.

## Vocabulary

- shipped artifact - the files consumers install from the language package registry
- package manifest - declares name, version, and which files belong in the artifact
- lockfile - pins the resolved graph for developers and CI
- language package registry - the index that hosts published versions for one language toolchain
- second runtime registry - an optional parallel install surface for another runtime of the same product
- compatibility matrix - named host-stack bundles with committed per-bundle lockfiles
- prepare - move Unreleased notes under a version heading and bump the version constant
- deliver - build, push to the registry, tag, and publish forge release notes
- forge - the shared hosting surface for issues, change requests, tags, and releases
- maintainer workshop - `usr/` scripts and tools that never ship in the artifact

## Stage intent

Prefer `group :library` so the package provisions only when `PRAY_ENV=library` or `--env library` is set. Resolution still locks the package. Without an environment, ungrouped packages render and grouped ones do not.

Keep the package ungrouped (always on) only when maintainers and agents use this workflow routinely. Drop it from application trees that never publish a language package.

Read `prayers/prayfile-stage.md` for the dual-declare pattern.

## Routing

- Tree shape and ship surface -> `prayers/layout.md`
- Quality assurance (lint, test, coverage, supply-chain, CI) -> `prayers/quality-assurance.md`
- Multi-runtime or host-stack cells -> `prayers/compatibility-matrix.md`
- Demos and end-to-end flows -> `prayers/examples-and-e2e.md`
- Cut and publish a version -> `prayers/release.md`
- Secrets, privacy, leak detection -> `prayers/security-and-privacy.md`
- Makefile and release script -> `prayers/maintainer-tooling.md`
- Temporary versus lasting provision -> `prayers/prayfile-stage.md`
- Load ladders, ceiling ratchet, pressure cooker -> related `pressure-benchmarking` (not restated here)

Related packages (do not restate their full procedures here):

- `changelog-update` - engineering notes versus product `CHANGELOG.md`
- `planned-release` - milestone collection when the project uses sprint trains
- `publish-checks` - review hygiene before deliver
- `security` - credentials, tracking, ownership
- `dependency-policy` - stop before add; graph audits
- `delivery-budgets` - ship-path size and timing gates
- `pressure-benchmarking` - calibrate, load-ladder, ceiling-ratchet, pressure-cooker episodes
- `engineering-audit` - resource and budget candidates before a hardening episode
- `minimal-implementation` - whether to extract or publish at all
- language convention packs - host APIs and unpublished path packages
- `docs-conventions` - `docs/` trees and `usr/` roles

## Invariants

- public tree holds no confidential, private, or classified material;
- shipped file list is explicit and narrow;
- prepare completes before deliver;
- deliver refuses a dirty tree and a non-empty Unreleased section when the tree uses Unreleased;
- Makefile (or named script entry) is the documented path for lint, test, and release;
- project emails, hosts, and exact push commands stay in the consumer binding, not in shared prayers.
