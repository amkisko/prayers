## Use when

Scaffolding a new public library, auditing what belongs in the shipped artifact, or aligning a tree to the shared workflow.

## Purpose

Define a repeatable repository layout. Separate the shipped artifact from maintainer workshop, examples, docs, and generated noise.

## Procedure

1. Keep a package manifest at the root that names the package, version source, and explicit ship file list.
2. Commit the lockfile that CI and developers install. Treat lockfile drift as a reviewable change.
3. Place runtime code under the language-conventional source root. Use a single version constant and verify that the release script and changelog use its value.
4. Ship optional type surface files only when required by the target toolchain and they are listed in the manifest.
5. Keep tests next to or under a dedicated test tree with a helper entry and support fixtures.
6. Keep `examples/` and engineering `docs/` out of the shipped file list unless the product explicitly documents shipping them.
7. Keep maintainer tools under `usr/` (`bin` for release and checks, `lib` for shared release helpers, `scripts` for checkout or CI helpers, `reports` for read-only investigation). Never add `usr/` to the artifact.
8. Provision community files (`SECURITY.md`, conduct, governance, contributing) through pray `file:` exports when the tree uses shared community packages.
9. Ignore coverage output, `tmp/`, built package archives, local env overlays, and `.pray` cache in version control.
10. Prefer a composed `AGENTS.md` and `.agents/project.md` for agent context; do not hand-edit managed spans.

## Output

- Manifest ship list matches what consumers need and nothing more
- Clear split: runtime code versus tests versus examples versus `usr/` versus `docs/`
- Ignore rules cover generated and secret-shaped local files

## Related

`docs-conventions` names `docs/` timestamp trees and `usr/` roles. Language convention packs cover unpublished path packages that must not push.
