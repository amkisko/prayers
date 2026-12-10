## Language

- Write analysis and conclusions in English unless the user specifies another language.
- Blackbox only: facts from public HTTP, archives, and remote OSINT - never from local files, folders, drives, or workspace.
- Quote product names, domain names, and UI strings in their original form.
- Label homonym risks as inference until operator docs or distinct domains confirm.

## Use when

Starting an investigation; the user gave a URL but purpose or operator is unclear. Feeds entity list and origin registry before asset or attribution work.

## Purpose

Establish what the user-given target is. Seed origin registry, entity list, and open checks. Do not assume app, auth, and assets share one host.

## Inputs

- Target URL or hostname (required) - becomes first `entry` origin
- Optional: user hypothesis
- Optional: existing origin registry and open checks (carry forward)

## Procedure

1. Fetch the authorized entry URL. Record status and redirect destinations. Follow a redirect only when its destination is within scope.
2. Extract named strings and all linked absolute URLs from the page (operator, product, legal, login links).
3. For each distinct origin, record scheme, host, port if non-default, and authorization. Use role `unknown` until evidence supports a more specific role. Record a hostname without a known scheme and port as a hostname lead.
4. Flag early splits:
   - a login link or form points to another origin: record its possible `auth` role.
   - a static resource points to another origin: record its possible `assets` role.
5. Search hostname plus product tokens on the public web. Note name collisions.
6. Classify service category from copy and links only.
7. List homonyms with discard reason or open check.
8. Build entity list with detection source per row.
9. Queue unresolved checks for authorized origins. Record other references as unchecked.
10. Pass the registry to `hostname-surface-expansion` for domain or organization scope, or when DNS or TLS names another hostname already covered by the authorization.

## Output

```markdown
## Service identification

Entry URL: <url>
Identified service: <name or unknown> - <purpose or unknown>
Operator: <org or unknown>
Category: <from evidence only>

### Evidence
- <fact> - <source>

### Origin registry
For each origin: origin, role, how detected, authorization, status.

### Linked domains (detail)
For each domain: domain, possible role, how detected, and check status.

### Entities for correlation
For each entity: entity, type, detected from, origin.

### Homonyms
For each token: token, conflicts with, disposition.

### Remaining ambiguity
- <inference> - check: <falsifiable statement>

### Next checks
For each check: detection, origin, next fact to verify, suggested check, status.
```

## Guardrails

- Confirm authorization before the first fetch; stop if missing. See `public-surface-recon.md` Authorized use.
- Do not use local filesystem, workspace search, or disk git repos as evidence.
- User gave one URL; auth and assets may still be elsewhere - do not collapse hosts.
- `www` vs `app` vs bare domain are separate origins until role checks close.
- Login chrome on entry host does not prove auth is processed on same host; read form action and redirects.
