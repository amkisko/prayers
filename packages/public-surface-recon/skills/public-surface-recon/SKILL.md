---
name: public-surface-recon
description: >-
  Investigate an authorized live site's public assets, origins, archives,
  hostnames, source repositories, agent discovery, operators, or local
  replication feasibility through public HTTP, DNS, TLS, and remote indexes.
  Use when asked which authorized hostnames belong in an inventory, what a
  public site exposes, whether it can be mirrored, or who built it. Do
  not use local filesystem evidence, private access, credential attacks, or
  block bypass. Do not use for source review of a local repository.
---

# Public surface reconnaissance

## Blackbox only

External blackbox testing. Use only public sources listed in `public-surface-recon.md`. Read its Authorized use and Scope sections before running any prayer, including a standalone prayer.

## Use when

Asked whether an authorized live site can be mirrored or run locally, what public assets exist, who built it, or how to report findings from HTTP, archives, and public repositories only - blackbox only. Stop if the user has no authorization for the named target. See `public-surface-recon.md` Authorized use.

Start here by question:

- Mirror or run locally? -> `local-replication-feasibility` (after inventory)
- What public assets exist? -> `public-asset-inventory`, `build-artifact-review`
- Which hostnames belong in the authorized inventory? -> `hostname-surface-expansion`
- What agent discovery does it publish? -> `agent-discovery-surface` (after inventory)
- Who built it / who operates it? -> `entity-correlation` (entities from facts, not assumptions)
- Is source code public? -> `archive-and-source-search`
- Does a name, email, or codename appear? -> `identity-trace-search`
- Full report -> run pipeline -> `investigation-report` (markdown + HTML)

External blackbox only. Auth and assets may use different origins than the entry URL. Do not use local workspace or disk paths as evidence.

Read `public-surface-recon.md` for origin registry, follow-up queue, and prayer index.

## Prayer index

- `prayers/service-identification.md` - what the target is; seed origins and entities
- `prayers/hostname-surface-expansion.md` - scope-bound hostname leads and DNS configuration notes
- `prayers/public-asset-inventory.md` - per-origin headers, pages, assets, auth
- `prayers/agent-discovery-surface.md` - robots, Link headers, well-known agent/API/MCP discovery
- `prayers/entity-correlation.md` - follow entities across all known origins
- `prayers/archive-and-source-search.md` - archives, public repos, package registries
- `prayers/identity-trace-search.md` - emails, names, codenames on origins
- `prayers/build-artifact-review.md` - artifacts on assets origins
- `prayers/local-replication-feasibility.md` - mirror/run across split origins
- `prayers/investigation-report.md` - final report: prose markdown + HTML

Carry origin registry and open checks between prayers.

## Quick guardrails

- Authorized use: operator, written permission, or named bounty / disclosure scope. Stop and ask if unclear. User "widen scope" does not add login, credential attacks, brute force, block bypass, private-profile scrape, or secret-body quotes. This package is reconnaissance, not an autonomous pentest runner.
- Blackbox: no facts from local files, folders, drives, or workspace - public fetch and remote OSINT only.
- Redact emails, names, handles, and EXIF author or location by default.
- If a live secrets-shaped file answers: record pattern and status, do not quote values, stop sibling-path guessing for secrets.
- Sequential fetches; stop on 429, block, or automated-access refusal; do not spoof User-Agent or rotate identity to continue.
- Entry URL != auth host != assets host until checks close.
- Inventory and searches extend only to authorized origins. A registry entry is not permission to query, fetch, or follow a redirect.
- Queue unresolved in-scope inventory checks. Report out-of-scope references as unchecked.
- Small traces in images and binaries (metadata, strings, watermarks) -> entity-correlation or archive check.
- Source map paths and commit hashes -> archive-and-source-search; personal names in paths -> identity-trace-search.
