## Use when

The library must prove behavior across host framework versions, language runtimes, or alternate engines.

## Purpose

Keep a named compatibility matrix with committed lockfiles so CI and release exercise the same graphs developers can install locally.

## Procedure

1. Declare named bundles for each supported cell (host framework version, language runtime, or engine).
2. Generate per-bundle lockfiles from those declarations and commit the lockfiles.
3. Point CI at one lockfile path per matrix cell through the install environment the toolchain expects.
4. Keep the root lockfile for the default developer path; do not silently diverge matrix lockfiles.
5. Run release quality gates on the widest agreed cell, or on every cell when the binding requires it.
6. Document which cells are supported and which are experimental. Drop cells that no longer have consumers.
7. When a matrix cell depends on unmaintained upstreams, record the exception and skip or quarantine that cell in audit jobs.

## Output

- Named bundle declarations
- Committed per-bundle lockfiles
- CI matrix that installs each cell explicitly

## Related

Language convention packs own host API habits inside each cell. `dependency-policy` owns upgrades that change the graph.
