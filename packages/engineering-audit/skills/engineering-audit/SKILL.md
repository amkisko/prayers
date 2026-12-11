---
name: engineering-audit
description: >-
  Audit code with an evidence-first, pipeline-aware review format. Use for
  engineering audits, systems reviews, hot-path and Big-O analysis, pipeline
  inspection, resource and budget, trace and identification, product-surface,
  privacy, performance, observability, security, contract, learned-systems,
  and lineage reviews. Also use after dependency dispositions when a hardening
  episode needs ranked candidates before pressure-benchmarking, or when asked
  to audit then fix iteratively. Audit passes stay read-only. Start
  remediation when the person explicitly requests fixes. Skip modes when
  they do not apply. Language- and framework-agnostic.
  When the system has external services, devices, operators, or physical
  actuators, also run boundary and control mode. For every executable tree,
  also run resource and budget mode and trace and identification mode.
  Skip those two when the tree never becomes executed bytes.
---

# Engineering audit

Use when asked for an engineering audit, systems review, hot-path analysis, Big-O review, pipeline-style inspection, resource and budget review, trace and identification review, a product-health pass, or ranked candidates after dependency dispositions in a hardening episode (before pressure-benchmarking).

Read `engineering-audit.md` in this skill directory for dimensions, indicators, stage checks, boundary and control mode, optional product modes, finding format, and ranking. Read `resource-and-budget.md` and `trace-and-identification.md` for every tree that can execute. Skip those two files only when the tree never becomes executed bytes, and state that reason.

Read the matching optional file when the product has that surface: `product-surface.md`, `privacy.md`, `performance.md`, `observability.md`, `security.md`, `contracts.md`, `learned-systems.md`, `lineage.md`. When security mode runs, also read every applicable companion named in `security.md`. Skip each file whose surface is absent and state the reason. Stay on concepts. Do not require a named framework or vendor tool.

When the system has a cache or rebuildable derived state, use `durable-cache` when that skill is available. This skill owns cross-stage evidence, findings, and ranking; `durable-cache` owns the cache contract and lifecycle. Continue with the cache stage checks here when `durable-cache` is unavailable.

## Quick reference

Pipeline:

```text
ingress -> app logic -> cache -> database -> queue -> worker -> external API -> egress
```

Rank findings by danger, certainty, impact, then fix cost. Record supported findings as each pass closes and continue until the scoped stages and modes are accounted for. Lead with replicated findings and report high-impact hypotheses as inference or `needs_validation`.

When fixes are requested, follow the remediation loop in `engineering-audit.md`: fail the executable check, fix, rerun it, then check affected paths and update the findings. In a hardening episode, write ranked candidates to the live-work note for `pressure-benchmarking`. Use `writing-prose` for prose findings and keep evidence of executable behavior in this audit.

When the system has external services, devices, operators, or physical actuators, also run boundary and control mode: who commands whom, interface deviations, and whether intended, commanded, reported, inferred, and physical state can diverge without an alarm.

When the product has a place the person can return to, also ask whether unknown identifiers, auth returns, forbidden, error-body status, timeouts, rate limits, 5xx survival of answers, write conflicts, system-initiated recreation, file controls, and deep links, live refresh, or reconnect that replace in-progress work stay honest for the person and for status-based counters.

For every tree that can execute, also run resource and budget mode: measure memory, CPU, storage, network, and energy against a named ceiling; label cheaper, smaller, or greener as inference until benched. Also run trace and identification mode: which emissions identify a person or device, which observers see them, and whether they appear in what this product showed the person for this run. Skip those two modes only when the tree never becomes executed bytes.
