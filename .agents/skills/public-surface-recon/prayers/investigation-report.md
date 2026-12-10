## Language

- Write the full report in English unless the user specifies otherwise.
- Blackbox only: every fact must cite public HTTP, archive, or remote OSINT - never local files, folders, drives, or workspace.
- Answer user questions in the executive summary first.
- Include unresolved in-scope checks and show unchecked references in the origin map.

## Voice and prose

Plain technical writing. Evidence first. No filler. Follow writing-prose: readable without a rendered preview; no markdown tables, bold, italic, or other styling.

- lead with what was found, then what it means; one scene per paragraph;
- short sentences; concrete outcomes; name the origin host when citing a fact;
- no sales language, trend packaging, or methodology pitches;
- no negation-first hooks; state the fact directly;
- do not repeat the same claim in positive and negative form in adjacent lines;
- prefer commas, colons, and full stops over em dashes;
- use `##` headings and bullet lists when they carry distinct facts; prefer continuous prose when a list would only restate sentences;
- for multi-field rows (origins, entities, open checks, URL groups), use one bullet per row with labeled fields in the sentence, not a markdown table;
- links and inline code for URLs, paths, and headers are fine;
- conclusions: short imperative lines where a list helps; otherwise tight prose.

Confidence belongs in the sentence: "high", "medium", or "low", with one reason.

## Use when

The user needs how to report findings as a structured deliverable, or wants a single document covering assets, attribution, mirror feasibility, and open checks. Compile after other prayers or from supplied notes.

Deliver two artifacts when the investigation is complete:

1. Markdown report - prose-first, filename `investigation-report.md`
2. HTML report - same content, formatted for reading and print; filename `investigation-report.html`

Use the HTML scaffold at `templates/investigation-report.html`. Replace placeholders; remove unused sections and example rows.

## Purpose

Compile results for the user-given target, with an origin map showing split auth and assets hosts. The reader should understand answers without reading prior prayer outputs.

## Inputs

- User URL and questions
- All prior outputs including origin registry
- Final open checks queue

## Procedure

1. Executive summary - one short paragraph per user question; confidence in the sentence.
2. Service identification - prose: what the target is, operator, homonym risks closed or open.
3. Methodology - state blackbox mode in the first sentence; name the scope tier and authorized targets; list origins fetched and sources used.
4. Origin map - describe how hosts relate, whether they were authorized, and what was checked. Follow with hostname observations when available. Give their sources and observation times, and include operator follow-up for DNS configuration candidates.
5. Observed surface - prose per origin when hosts differ; bullets for notable paths and headers.
6. Agent discovery surface - omit when not run; otherwise site type, robots preferences, well-known hits with maturity labels.
7. Entities - prose on who operates, integrates, or hosts; one bullet per entity with relationship, tier, and evidence origin.
8. Authentication - prose then bullets: UI host, credential host, third parties.
9. Assets and traces - prose on CDN split; one bullet per assets origin; bullets for image/binary traces.
10. Public source - prose on whether runnable source exists; one bullet per repo candidate with relation label.
11. Identity traces - prose; omit section if no identifiers searched.
12. Artifacts and disclosure - report maps, exposed paths, and impact supported by evidence. For credential-shaped observations, use the redacted fields from `build-artifact-review` and include the operator follow-up.
13. Local replication - prose verdict: mirror scope, clone feasibility, blockers named by origin.
14. Open checks - one sentence on what remains unknown; one bullet per queue row.
15. Conclusions - tight summary; bullets for actionable outcomes.
16. Appendix - URLs grouped by origin; list links, no prose needed.

### HTML generation

1. Copy structure from `templates/investigation-report.html`.
2. Fill the title and header fields, including the entry URL, date, authorized targets, and scope tier.
3. Map each markdown section to the matching `<section id="...">`.
4. Use `<p>` for prose and `<ul>` for multi-field rows. Insert observed text as escaped text. Use only sanitized, absolute HTTP(S) URLs in links and escape the attribute values. Show other references as plain text.
5. Use `class="mono"` on hostnames; `tier-1` / `tier-2` / `tier-3` when summarizing tier; confidence classes when summarizing.
6. Remove placeholder rows, empty sections, and HTML comments before delivery.
7. Validate: standalone file, no external CSS/JS, readable when opened in a browser and when printed.

## Output

### Markdown (`investigation-report.md`)

````markdown
# Investigation Report: <entry host>

Date: <iso>
Scope: <authorized targets>
Scope tier: <small, medium, or large>
Mode: blackbox

## Executive summary

<One paragraph per user question. Confidence in the sentence.>

## What this service is

<Prose. Operator, product, homonyms.>

## Methodology

Blackbox recon only. No local files, folders, drives, or workspace were used as evidence.

<Prose on what was fetched and searched.>

Origins fetched
- <origin> (<role>)

## Origin map

<Prose on relationships.>

- <origin> - role <role>; relationship to entry: <...>; authorization and check status: <...>

Cross-origin flow
```text
entry -> ...
```

## Hostname observations

<Omit when hostname expansion did not run. Distinguish references from verified origins.>

- <hostname> - source: <...>; observed at: <...>; authorization and check status: <...>; operator follow-up for DNS configuration candidates: <...>

## Observed surface

### <origin> (<role>)

<Prose. Bullets for paths, headers, auth surface.>

## Agent discovery surface

<Omit when `agent-discovery-surface` was not run.>

<Prose: site type, robots preferences versus enforcement, well-known hits with maturity labels. Missing MCP on a content site is not a defect.>

## Entities and attribution

<Prose.>

- <entity> - relationship <...>; tier <...>; evidence origin <...>

## Authentication

<Prose.>

- UI host: ...
- Credential host: ...
- Third parties: ...

## Asset delivery and traces

<Prose.>

- <assets origin> - types served <...>; operator entity <...>

Image and binary traces
- <url>: <trace> -> <led to>

## Public source availability

<Prose verdict on clone vs none.>

- <candidate> - relation <...>; evidence <...>

## Identity and codename traces

<Prose. Omit if not run.>

## Build artifacts and disclosure

<Prose. Severity in sentence.>

## Local replication

<Prose. Mirror vs runnable clone. Blockers by origin.>

## Open checks

<One sentence on remaining unknowns.>

- <detection> on <origin> - next fact: <...>; suggested check: <...>

## Conclusions

<Short prose.>

- <imperative outcome>
- <imperative outcome>

## Appendix: URLs by origin

### <origin>
- <url>
````

### HTML (`investigation-report.html`)

Use `templates/investigation-report.html` with the same sections and facts as the Markdown report.

## Guardrails

- Do not include facts sourced from local filesystem, workspace, or disk git repos. If such material exists but was not used, do not mention it.
- Do not describe auth as "on the target" when only the entry page links elsewhere; use origin map.
- Include referenced CDN origins in the origin map. Keep any lookup or fetch within authorized scope.
- Put unresolved role checks for authorized origins in Open checks. Show out-of-scope origins as unchecked in the origin map.
- Markdown and HTML must carry the same facts; HTML is not a shortened summary.
- Do not decorate prose with bold or italic; inline code for paths and URLs is fine.
- Redact emails, names, handles, and EXIF author or location unless the user asked for literals.
- Apply the credential handling rule in `public-surface-recon.md` before generating either format, including link targets and the URL appendix.
- State that the investigation ran under authorized blackbox scope.
