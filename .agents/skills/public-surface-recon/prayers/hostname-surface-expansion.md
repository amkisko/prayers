## Language

- Write in English unless the user specifies otherwise.
- Blackbox only: cite public indexes and public DNS or TLS evidence, never local or private files.

## Use when

The user asks to inventory hostnames within an authorized domain or organization scope, or public DNS or TLS evidence names another hostname already covered by the authorization.

## Purpose

Separate hostname leads from verified origins. Flag stale DNS references for the operator without trying to acquire a resource.

## Inputs

- Authorized hostnames or domain scope, checked against `public-surface-recon.md`.
- Origin registry and open checks from `service-identification`.

## Procedure

1. For a single-site scope, use observed links, DNS answers, and TLS certificates from checks already authorized for that site. For domain or organization scope, use published service links and public Certificate Transparency records for the authorized domains. Record the source and observation time. Keep historical certificates and wildcard names as references until evidence identifies a current service.
2. Record authorized names as inventory leads. Keep other names as unchecked references. Add an origin when evidence identifies the scheme, host, and port. Record its authorization before inventory.
3. If existing evidence suggests an alias is stale, record the alias and supporting observation as a DNS configuration candidate. Distinguish an authoritative name error (`NXDOMAIN`), absence of the requested record type (`NODATA`), and a temporary lookup failure. Ask the operator to compare the record with their service inventory and update it if stale.

## Output

- Scope: tier and authorized domains or hosts.
- Origin registry update: new origins with role, authorization, and source.
- Hostname observation: hostname, source, observation time, authorization, and whether an origin is known.
- DNS configuration candidate: observation, uncertainty, and operator follow-up.
- Open checks: remaining in-scope inventory questions. Keep uncertain DNS results as observations until the operator can verify the configuration.

## Guardrails

- Do not guess hostnames, scan addresses or ports, or expand beyond the named authorization.
- Do not try to claim, register, or otherwise test takeover of a provider resource.
- Do not use the local filesystem or private service configuration as evidence.
