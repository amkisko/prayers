## Minimal implementation

Confirm the need and check existing code, standard libraries, frameworks and installed dependencies first. Choose the smallest readable change that meets correctness, security and measured resource and performance requirements. Follow `efficiency-priorities`.

- Match the directory's language and structure. Avoid parallel patterns and unrequested layers.
- Give each invariant one authoritative implementation with the code that controls the underlying data and decisions.
- If callers need extra flags, fabricated values or bypasses, check which distinction the domain model omits.
- After validation, use parsed domain values for decisions. Retain the raw representation where its exact form is part of the contract.
- Introduce an abstraction for a concrete variation among current uses or to isolate a changing external contract. Name what varies.
- Require a current use and a defined contract for public additions. Remove unused methods, adapters and forwarding layers once supported callers and rollback requirements permit.
- For an unproven approach, run a small feasibility check before implementation. Record the measurement or failure. Document deliberate limits and the conditions for revisiting them.
- Preserve requested behavior, input validation, error handling against data loss, accessibility and calibration against hardware and production drift where needed.
- Follow the project's test requirements and `working-rules` regardless of line count. Reuse coverage that proves the contract. Add missing cases before implementation.
- Follow `dependency-policy` for external packages. When a dependency misses a requirement, use `dependency-audit` to assess replacement, removal or a narrower use before custom code.

## First-party packages

- Keep code in the sole product that uses it.
- For a second caller in the repository or code without a product runtime, use an unpublished path dependency with its own manifest, tests and 0.x version. Block registry publication.
- For a second repository or registry consumer, extract and publish the package and follow `dependency-policy`.
