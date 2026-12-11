## Use when

Preparing a version cut, running the release script, or auditing whether a library may deliver to a language package registry.

## Purpose

Separate prepare from deliver. Enforce changelog and cleanliness gates before push.

## Prepare

Start preparation when the person asks for a version cut. Record the intended version before editing.

1. Gather user-visible outcomes. Prefer `docs/changelogs/` engineering notes and the git history since the last tag. Follow `changelog-update` for voice.
2. If the tree keeps `## Unreleased`, move its bullets under a new `## X.Y.Z (YYYY-MM-DD)` heading (or the house heading form). Leave Unreleased empty or remove it until the next cycle.
3. If the tree uses version-only headings without Unreleased, add the new version section at the top and ensure notes are complete.
4. Bump the version constant to match the changelog heading.
5. Record a prepare note under `docs/changelogs/` when the cut needs validation commands, artifact hashes, or decision context. Copy from `templates/prepare-release.md` in this skill when useful.
6. Commit prepare on a clean branch. Do not push to the registry yet.

## Deliver

Start delivery when the person authorizes publishing the prepared version to the targets named in the consumer binding.

1. Run the documented quality path (`make test` or the release script's embedded gates), including compatibility matrix installs when required.
2. Refuse deliver when the working tree is dirty. Autocorrect may rewrite files; commit or revert before continuing.
3. Refuse deliver when `## Unreleased` still has notes (for trees that use Unreleased).
4. Require a changelog heading and non-empty notes for the version being delivered.
5. Warn when a git tag or registry version already exists; require interactive confirmation before continuing.
6. Build the artifact locally. Confirm digests when the script prints them.
7. Push to the language package registry with the authenticated publisher identity. Prefer MFA or short-lived tokens. Do not embed credentials in the script.
8. Create the version tag and push it. Open a forge release whose body is the changelog section for that version.
9. For multi-surface products, sync versions across manifests first, then publish each surface in the binding's order. Prefer dry-run gates in CI; keep credentialed publish manual unless the binding says otherwise.
10. After deliver, start the next cycle with an empty Unreleased section when the tree uses that form.

## Output

- Changelog version heading aligned with the version constant and tag
- Registry artifact, git tag, and forge release for the same version
- Prepare evidence under `docs/changelogs/` when needed

## Related

`planned-release` owns milestone collection when used. `publish-checks` owns review hygiene. `changelog-update` owns note layers. `quality-assurance.md` owns continuous quality entrypoints before deliver. `maintainer-tooling.md` owns the release script location. `pressure-benchmarking` owns load and ceiling episodes outside the ordinary release path.
