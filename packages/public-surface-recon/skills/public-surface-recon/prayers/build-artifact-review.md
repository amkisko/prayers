## Language

- Write analysis in English unless the user specifies otherwise.
- Blackbox only: facts from public HTTP, archives, and remote OSINT - never from local files, folders, drives, or workspace.
- Rate severity from evidence.
- Report pattern presence, not secret values.
- Tag each artifact with assets origin host.

## Use when

Extending what public assets exist with build or debug artifacts (maps, manifests, exposed paths) and traces in images and binaries (metadata, strings, watermarks), often on assets origins separate from the entry URL.

## Purpose

Review public build or debug artifacts from authorized assets and application origins in the registry.

## Inputs

- Entry URL (required)
- Origin registry with `assets` (and `app` if bundles served there) rows
- Resource URLs from inventory, grouped by origin
- Open checks queue (merge)

## Procedure

1. For each authorized `assets` or `app` origin, list candidate artifacts from inventory: client bundles, linked maps and manifests, and documented build artifacts.
2. Fetch the inventoried URL from its authorized origin.
3. Record status and size per URL.
4. For readable artifacts, record paths and attribution strings after redaction. If you see a credential-shaped value, apply the credential handling rule in `public-surface-recon.md` before recording or queuing anything from that artifact.
5. For images (favicon, og:image, UI raster, svg): read metadata and visible branding; record author, software, copyright, embedded text, odd hostnames, emails.
6. For binaries (fonts, wasm, pdf, media): extract readable strings; note URLs, emails, copyright lines, personal names, error-reporting or analytics host patterns.
7. Compare artifact paths to public URLs on the same origin.
8. Describe the observed artifact and its implications. Queue allowed attribution or source checks only for observations cleared for reuse.

## Client bundles

Review only public bundles already in the authorized inventory. Record documented API destinations and distinguish paths in the bundle from routes observed in service responses. Do not call an API merely because the bundle names it.

For values that resemble a private key, provider credential, or access token, record only the artifact's redacted locator, response status, pattern class, and whether the context marks it as public client configuration. A field named `token` or `apiKey` is not proof of a secret or of its permissions. Do not log, quote, export, use, or verify a credential value. The operator owns classification and response through their security channel.

## Output

```markdown
## Build artifact review

Entry URL: <url>

### By assets origin

#### <origin>
Artifacts: URL, status, size, type guess (one bullet each).

Path exposure (sample)
- <path>

Credential-shaped observations: pattern class, redacted artifact locator, response status, public configuration context if known, and operator follow-up (one bullet each).

Strings for entity correlation: string, context, source (map / image / font / wasm / other) (one bullet each).

Image and binary traces: URL, trace type, value, notes (one bullet each).

### Risk (per origin or combined)
Severity: low | medium | high
Why: <prose>

### Next checks
For each check: detection, origin, next fact to verify, suggested check, status.
```

## Guardrails

- Do not use local filesystem, workspace search, or disk git repos as evidence. Artifacts must be fetched from public URLs on target origins.
- Probing `entry/app.js.map` when bundle is on `cdn.host` misses the artifact; use inventory URL.
- Preserve the origin for each observation. Classify credential-shaped strings by evidence and leave credential verification to the operator.
- Queue an archive check for missing metadata only when the origin and action are authorized.
