## Use when

Reviewing a public library for leak risk, preparing a first publish, or responding to secret-shaped material in a session or tree.

## Purpose

Open-source trees are public. Confidential, private, and classified material must not land in the repository, shipped artifact, CI logs, issues, examples, or model prompts. Detect defects and leaks early.

## Procedure

1. Apply `security` rules for credentials, tracking identifiers, and ownership. Config may hold vault references and redacted fingerprints, never live tokens.
2. Never send project secrets or private customer context to public models. Contributors remain authors of every line they submit.
3. Keep the shipped file list explicit. Exclude env overlays, keys, private URLs, local credentials, coverage, and `tmp/`.
4. Run secret scanning in local or CI lint. Treat findings as release blockers until cleared or false-positive documented.
5. Scan for accidental local artifacts before deliver: `*.local`, env files, key material, private hostnames, customer dumps, classified labels.
6. Prefer MFA or hardware-backed auth for registry publish. Store tokens in a secret store or OS helper, not in the tree.
7. Redact credential-shaped values in issues, pull requests, and CI logs. If a live secret appears in a session, treat it as a security event: tell the person, do not quote the value, do not forward it, and rotate.
8. Provision and follow `SECURITY.md` disclosure paths. Do not invent private disclosure channels in shared prayers.
9. Review examples and fixtures for production-shaped data. Prefer synthetic hosts and labels that do not resolve to real customer systems.
10. After a suspected leak, inventory where the value could have propagated (git history, CI artifacts, registry package, forge attachments) and follow the disclosure path.

## Output

- Public tree free of confidential and private material
- Secret scanning wired or explicitly deferred with owner and review date
- Clear response when a leak is found

## Related

`security` owns always-on agent rules. Community security and contributing files own disclosure and automation authorship text. `engineering-audit` and `security-audit` own deep repository reviews.
