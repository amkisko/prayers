## Library framework

Shared spine for working on and publishing a public library. Prefer temporary provisioning through a pray environment (`group :library`). Keep the package longer only when the tree follows this spine day to day.

Stop until each gate holds before deliver:

- ship only the declared public surface; keep examples, maintainer scripts, coverage, and local caches out of the artifact;
- prepare changelog and version first; refuse deliver while `## Unreleased` still has bullets;
- release from a clean tree after lint autocorrect;
- keep confidential, private, and classified material out of public paths, issues, logs, examples, and model prompts;
- use Makefile (or equivalent script entry) for lint, test, and release;
- keep continuous quality assurance on named entrypoints; route load ladders and ceiling ratchet work to `pressure-benchmarking`.

The `library-framework` skill owns layout, quality assurance, compatibility matrix, examples, release, security and privacy, maintainer tooling, Prayfile stage wiring, and prepare-release note skeletons.

Related: `planned-release` owns milestone collection when used; `changelog-update` owns release-note voice; `publish-checks` owns review hygiene; `security` owns secret and tracking rules; `dependency-policy` owns add and audit gates; `delivery-budgets` owns ship-path size and timing; `pressure-benchmarking` owns load ladders and ceiling ratchet episodes; `engineering-audit` owns utilization candidates before a hardening episode; `minimal-implementation` owns whether to publish at all; language convention packs own unpublished path packages and host APIs.
