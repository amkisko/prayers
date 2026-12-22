---
name: library-framework
description: >-
  Provision and follow a shared workflow for public libraries: layout, quality
  assurance, compatibility matrix, examples, release prepare and deliver,
  open-source security and privacy, maintainer Makefile and release script, and
  Prayfile stage wiring. Route load ladders and ceiling ratchet episodes to
  pressure-benchmarking. Use when scaffolding or auditing a publishable library,
  cutting a library release, or staging library conventions under a pray
  environment. Do not use for unpublished in-repo path packages alone or for
  application products that never publish a language package.
---

# Library framework

Use when working on or publishing a public library, or when staging this workflow under a pray environment for temporary provisioning.

Read `library-framework.md` in this skill directory for vocabulary, routing, and stage intent.

For an audit request, inspect the scoped surfaces and report findings. Run preparation or delivery commands only when the person authorizes that phase.

## Prayer index

- `prayers/layout.md` - tree shape, manifests, what ships versus stays repo-only
- `prayers/quality-assurance.md` - quality assurance and continuous quality control: lint, types, tests, coverage, supply-chain, CI
- `prayers/compatibility-matrix.md` - named host-stack bundles and committed matrix lockfiles
- `prayers/examples-and-e2e.md` - examples outside the artifact; integration and system flows
- `prayers/release.md` - prepare versus deliver; Unreleased; version; release script; tag; notes
- `prayers/security-and-privacy.md` - public-path hygiene, leak detection, publish auth, AI hygiene
- `prayers/maintainer-tooling.md` - Makefile, `usr/bin` release, scripting-first, Prayfile community files
- `prayers/prayfile-stage.md` - `group :library`, compose and tree dual declare, when to keep

Related skills (not nested here): `pressure-benchmarking` for load ladders and ceiling ratchet; `engineering-audit` for utilization candidates; `delivery-budgets` for ship-path size and timing gates.

## Templates

- `templates/prepare-release.md` - engineering note template for a version cut
- `templates/library-binding.md` - project map for surfaces, prepare, deliver, owners, and quality entrypoints

## Quick reference

```text
stage or keep -> layout -> quality assurance + matrix -> examples as needed
authorized release -> prepare changelog -> deliver via release script when authorized -> verify public surface
pressure or load claims -> pressure-benchmarking (after engineering-audit candidates when hardening)
```
