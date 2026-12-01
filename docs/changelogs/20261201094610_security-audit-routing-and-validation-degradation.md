# Security audit routing and incomplete independent validation

## Participants

- Andrei Makarov (@amkisko)

## Decisions

Keep repository-wide test requests within the existing source-audit scope.
Mark a run incomplete when the reserved independent review fails to complete,
even if the run owner can verify a finding.

## Effects

- The skill description names repository-wide penetration, infiltration, and
  exfiltration test requests.
- The validation guide specifies the checks, the evidence to use for claims
  about named entry points, and how to record unfinished validation.
- The local package is at 0.1.4. The linked issue records the verification
  commands and results.

## Next

- Collected into distribution release 1.42.0 on `trunk/1.42.0` (catalog at 0.1.4). Merge, tag, and GitHub release remain.

## Source

- `docs/issues/20261201094610_security-audit-routing-and-validation-degradation.md`
