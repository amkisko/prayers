# Security skill coverage

## Participants

- Andrei Makarov (@amkisko)

## Decisions

Close gaps in defensive control assessment for source audits and in authorized public inventory steps. Keep control assessment in `engineering-audit`, coverage and evidence accounting in `security-audit`, and public inventory in `public-surface-recon`. Keep exploitation procedures and active intrusion testing out of these workflows.

When a repository-wide source review names an attacker-path stage, map the applicable stages into the security-audit coverage ledger. Assess controls from source, policy, and existing tests.

Separate hostname references from authorized origins. A certificate or DNS observation does not establish an active service or permission to investigate it. Refer stale DNS and credential-shaped observations to the operator without checking claimability or using credentials.

## Effects

- Expanded the three skills and preserved the security audit run schema. The episode changelog lists the package versions and coverage.
- Added attacker-path stage coverage for infiltration, persistence and lateral movement, exfiltration, and cover-up in `security-audit` 0.1.6 and `engineering-audit` 2.22.1.
- After the attacker-path mapping, `pray install --offline && pray plan && pray verify` exited 0. `make validate-skills test check-prayer-prose` exited 0 (73 tests, 210 assertions).
- `pray install --offline && pray plan && pray verify` exited 0. The installed skill trees and `Prayfile.lock` now use the three new versions; the plan and verification reported no pending changes.
- `make validate-skills test` initially stopped when the sandbox denied `git init` for temporary test repositories. With temporary Git writes permitted, the same command exited 0: 21 valid skill descriptions, 73 tests, 210 assertions, no failures or errors.
- `make check-artifacts && git diff --check` exited 0. The public catalog was not changed. The automated checks cover structure, provisioning, and the existing run validator; they do not measure skill selection or behavior in a live audit.

## Diff review

- Coverage: 24 package files, 21 installed copies, three project records, and the lockfile. Reviewed the package sources and used recursive diffs for generated copies. The scope was the working-tree diff and the instructions it calls.
- Scope and authority (medium, observed, high confidence). The procedure could queue role, asset, or redirect checks for references outside the named authorization. The revised queue takes only authorized checks and keeps other references visible in both report formats.
- Data handling (medium, observed, high confidence). Credential-shaped bundle findings had a redaction rule, but the queue and reports could still carry exact URLs and response values. Redaction now precedes notes, queue entries, and report links. The HTML instructions also require escaped evidence text and sanitized link destinations.
- Control contracts (medium, observed, high confidence). The OAuth text conflated mandatory PKCE for public authorization-code clients with the recommended challenge method. The revised instructions distinguish those requirements and make JWT profile and WebAuthn credential checks explicit. The security-audit ledger refers to the engineering-audit stage map and records missing required references as blocked coverage.
- Report consistency (low, observed, high confidence). Four HTML tables remained after the origin map moved to a list. The HTML template now uses lists for all of those rows and carries the same scope and hostname fields as the Markdown template.
- Walked the instructions for a linked CDN outside scope, a hostname with no known origin, a credential-shaped value in a public bundle, and an unavailable audit companion. These were document walkthroughs. There is no agent execution harness in this diff for measuring selection, tool calls, or completed audits.
- No service or background process is changed in this diff. The trace review covered report and queue fields rather than runtime emissions. The static HTML and the local validator were the surfaces available for presentation and resource checks.

## Review verification

- `pray install --offline` initially exited 1 because the sandbox protected `.agents/skills`. The same command with write permission exited 0. `pray plan && pray verify` exited 0 and showed no pending changes. Recursive `diff -qr` between each package's skill directory and its installed counterpart exited 0 for all three.
- `/usr/bin/time -p make validate-skills check-prayer-prose check-agent-context check-artifacts test` exited 0. A single arm64 macOS run validated 21 skills and ran 73 tests with 210 assertions and zero failures or errors. Wall time was 2.28 seconds. User and system CPU time were 0.97 and 0.69 seconds. The context file was 16,358 bytes against the 16,384-byte limit.
- `tidy -errors -quiet packages/public-surface-recon/skills/public-surface-recon/templates/investigation-report.html` exited 0. Local Chrome with `--headless --dump-dom` and a temporary profile parsed the template after the sandbox prevented browser startup. The DOM serialization differed only in wrapper whitespace. This check did not measure print layout. The template measured 7,811 uncompressed bytes, down from 8,658 bytes at `HEAD`.
- `git diff --check` exited 0.

## Next

- Deliver prayers 1.44.0: merge `trunk/1.44.0` to `main`, tag `v1.44.0`, and create the GitHub release. Consumers bump `engineering-audit` to `~> 2.22` and `public-surface-recon` to `~> 1.5` when ready.

## Source

- Identity control references: [OAuth security best current practice](https://www.rfc-editor.org/rfc/rfc9700), [JWT best current practices](https://www.rfc-editor.org/rfc/rfc8725), and [Web Authentication](https://www.w3.org/TR/webauthn-3/).
- Review references: [Native OAuth loopback redirects](https://www.rfc-editor.org/rfc/rfc8252#section-7.3), [OpenID Connect claim stability](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability), [DNS negative answers](https://www.rfc-editor.org/rfc/rfc2308), and [GitHub Actions secure use](https://docs.github.com/en/actions/reference/security/secure-use).
- Episode changelog: `docs/changelogs/20261210075214_security-skill-coverage.md`.
- Release candidate: `docs/changelogs/20261210095046_prayers-1-44-0.md`.
