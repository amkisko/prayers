## Use when

Adding or reviewing Makefile targets, the release script, or Prayfile community wiring for a public library.

## Purpose

Keep maintainer entry scripting-first. Humans and CI share the same named targets. Release logic lives in a checkout script, not only in forge clickpaths.

## Procedure

1. Provide a root `Makefile` with at least `lint`, `test`, `release`, and `clean`. Add `audit` when lockfile advisory checks are standard for the tree.
2. Implement `release` by calling a script under `usr/bin/` (language of the tree). Keep shared changelog and registry helpers under `usr/lib/` when reused.
3. Encode prepare and deliver gates in that script: changelog version, Unreleased rejection, clean git, interactive confirm, build, push, tag, forge release notes.
4. Prefer shell or scripting for CI helpers that create databases, sync packaging, or collect artifacts. Keep them idempotent and env-driven.
5. Do not make ad-hoc task runners the only release path. Rake or language tasks may exist for host apps; maintainer release stays on `make release`.
6. Wire a `Prayfile` that composes `AGENTS.md`, trees skills the library needs, and provisions community files with `file:`.
7. Commit `Prayfile.lock`. Ignore `.pray` cache.
8. Document Makefile targets in README or AGENTS project overlay so agents and humans share the entrypoints.
9. Keep packaging sidecars (OS packages, formula bumps) as optional Makefile targets after language-registry deliver when the product ships binaries.

## Output

- Stable Makefile entrypoints
- Release script with encoded gates
- Prayfile managing agent and community surfaces

## Related

`release.md` owns prepare and deliver steps. `prayfile-stage.md` owns temporary versus lasting provision of this package. `docs-conventions` owns `usr/` role names.
