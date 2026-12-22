<!-- pray:0 ignore-comments -->

# Agent context

Do not edit managed blocks in `AGENTS.md` or provisioned files under `.agents/`.
To change shared guidance, update `Prayfile` and run `pray install`.

<!-- pray:ae5d334a -->
## Shared instructions

- package sources here are shared prayers (`exports/`, skills, prompts, `prayers/`): follow `writing-prose` and `docs-conventions`; prayer text is not exempt;
- plain prose without a rendered preview: headings, lists, backticks, YAML frontmatter, code fences when needed; no tables or styling; labeled bullets over tables for multi-field rows;
- normal keyboard characters; ASCII for structure (`->`, `-`, `...`, `!=`, straight quotes); pipelines as lists or ASCII-only `text` fences;
- investigation and skill deliverable templates must teach the same plain-prose shape; no emphasis, table scaffolding, or inaccessible glyphs for `docs/` consumers;
<!-- pray:ae5d334a -->

<!-- pray:9068e4a2 -->
- Trace the affected path through callers, implementation, tests and contract documentation before changing code.
- Identify the cause before proposing a fix. Preserve the failing scenario. Do not weaken tests, fixtures or coverage requirements to hide a failure.
- Before a fix or refactor, prove the failure or current contract with a test. Prefer extending a representative test when coverage is missing. Add a new case if needed. Rerun the same test after the change, then run focused and broader checks. Require before-and-after evidence for behavior changes.
- Test executable logic and user-visible behavior. Tests should contribute to coverage. Avoid duplicate tests and implementation details. Check file or page content and ordering only when the output itself is the contract.
- Keep implementation details out of UI text. Use clear, positive names and only common abbreviations.
- Prefer files of about 150 lines or fewer when cohesive. Split only to clarify responsibilities or simplify reading and review.
- Use comments for non-obvious intent, constraints, invariants, concurrency or external contracts.
- In pull requests, explain the problem, impact, approach, context, test coverage and checks. For non-trivial changes, include reproduction steps or a changelog entry with intent.
- Follow `docs-conventions` for timestamped records. Report completed actions only from observed evidence. List exact validation commands and results.
- Ignore style differences unless they affect correctness, operation, maintenance or auditability under realistic load.
- Prefer sibling files and executable checks over shared defaults. Preserve mixed conventions until a path boundary explains them.
- Fix the cause of a race. A retry can conceal it. Do not change production design solely for test access.
- If process state and local caches are cleared, name what to rebuild and from which durable source.
- Run side effects from a cursor over committed state, outside the write. Compute at write time when a read cannot paginate.
- On a storage or network hot path, name the expensive operation and compare costs against the budget before and after.
- When a published number, identifier or contract field changes, update dependents or mark them stale. For identifier shape changes, check path helpers that take a string ID as well as a record.
<!-- pray:9068e4a2 -->

<!-- pray:b0255184 -->
## Efficiency priorities

Preserve correctness and security. Pass required tests. Then apply this order.

1. Measure hot-path performance against named budgets and meet them.
2. Minimize measured resource use within requirements.
3. Reduce code while meeting those budgets and using no more resources.

`correctness->security->performance->low code` is optional shorthand for this order.

Unmeasured faster, cheaper, or smaller claims stay inference.
<!-- pray:b0255184 -->

<!-- pray:781b7711 -->
## Credentials and Secrets

- Prefer a secret store or OS credential helper over embedding live secrets in config files, scripts, or documentation. Named managers (for example 1Password, Bitwarden, KeePassXC) are fine; the requirement is isolation, not a specific vendor.
- Config and project files may hold references (vault paths, item ids, redacted fingerprints). They must not hold live tokens, API keys, passwords, or client secrets. The same prohibition applies to skill files, prompt templates, and MCP environment settings.
- Do not pass secrets on command lines or in other process-visible arguments. Prefer secret-store lookup, short-lived credentials, or stdin/file descriptors that do not persist in shell history.
- Do not commit secrets, paste them into issues or pull requests, or write them to logs. Rotate anything that may have been exposed.
- if a live secret, credential, or confidential trace appears in this session, treat it as a security event: tell the person, do not quote the value, and do not send it to another third party; the inference provider already saw what reached this session

## Tracking and identification

- A redacted fingerprint above is a hash of a secret for config references. A device fingerprint is fields that combine to identify a person or device across sessions or observers.
- Identifiers, IP addresses, device marks, and combined attributes are personal data. They can unmask a person, a location, or a session secret. Emit them only when the feature they asked for this session needs them and they were shown that this product would.
- Silent analytics ids, leftover marks after logout, and canvas or hardware probes are security events. They can locate a person, stitch sessions, or leak a credential-shaped token.

## Ownership and destinations

- Lookups go through an ownership set; request parameters pick which row; fail closed when access cannot be proven.
- Treat user-supplied URLs as untrusted; rate-limit authentication and abuse-prone endpoints.
- An invalid or expired credential gets a protocol-level failure status. A hop's own credential is never the caller's. Modes that relax access controls must remain disabled when their configuration is missing or invalid.
- Crawl preferences in `robots.txt` and Content-Signal style directives declare intent to cooperative clients. They are not authentication, ownership proof, or a technical block. They do not replace rate limits or fail-closed access checks.

Related: `engineering-audit` security mode asks whether a parameter establishes access and whether a worker skipped policy.
<!-- pray:781b7711 -->







<!-- pray:bfe6ff38 -->
- `docs/` holds maintained explanations and working records; use stable descriptive filenames for guides; placement does not imply polish or currency;
- keep inference input (AGENTS.md, `.agents/`) separate from `docs/`; conventions that matter fail a command;
- `usr/` is the workshop for working tools and operational material;
- `usr/scripts/` holds maintainer scripts invoked from a checkout, Makefile, CI, or a runner on a named path; not paste-into-live-console support or migrate work;
- `usr/reports/` holds read-only analysis and investigation console scripts; no mutations;
- `usr/support/` holds product and customer support console scripts that mutate or write; a person pastes or runs them after review; programmable agents do not run them against a live process;
- `usr/migrate/` holds schema and data migration scripts for manual running before new code is on the process; later schema migrate is schema-only and idempotent;
- six `docs/` timestamp trees, no README index, filename `YYYYMMDDHHMMSS_<kebab-case-title>.md`: `plans` (uncertain future: design-only notes before work is committed), `issues` (certain current: live work in play; contract, findings, open next; the open queue stays here), `reviews` (one review episode: session or CI scope, coverage, recommendations, outcome), `changelogs` (factual past: what shipped), `meetings` (one sitting: who was there and what they agreed), `dependencies` (upstream defects from real work; not proactive graph audits);
- plans, issues, reviews, changelogs, and meetings make five things findable with `##` headings or equivalent: Participants (humans), Decisions (what was agreed), Effects (done, failed, recovered, rolled back), Next (todo, planned, open questions), Source (links upstream and downstream); plans stay design-only until an issue opens;
- always name the current human operator under Participants; that person is present for every note; solo sessions still get one Participants line; do not omit Participants;
- take the operator name from the session display name or that person's confirmation; do not invent a name from git configuration, commit history, filesystem paths, OS accounts, or login names;
- list other humans who decided or reported in that episode when known; do not list agents, tools, binaries, or every person who touched related code;
- omit other empty sections (not Participants); git history is the edit log; add an explicit note only when a later pass changes meaning (scope cut, rollback, decision reversed);
- Problem / Fix and similar ticket outlines do not replace the five headings; map that content into Decisions and Effects; keep Participants, Next, and Source as their own headings;
- mention software, tools, agents, or binaries in a note only when that detail is needed for execution or later analysis; put it under Decisions, Effects, or Source, not under Participants;
- never put local absolute paths or private material in `docs/` or under `usr/`: no home-directory or machine-specific filesystem paths, secrets, credentials, tokens, API keys, or personal private data; prefer repository-relative paths;
- one home per fact; link, do not duplicate; goal and acceptance live apart from operating rules; when a decision changes shape, supersede it in place; name what the product does not do next to what it does;
<!-- pray:bfe6ff38 -->


<!-- pray:3ac5d6ce -->
## Dependency policy

Before adding a third-party package, check the standard library, framework and installed dependencies. Add a package only for an unmet requirement with tests that demonstrate the behavior.

When a change removes the last use of a direct dependency, check runtime, build, test, configuration and platform-specific uses. If none remain, remove its manifest entry and refresh applicable lockfiles in the same change.

A manifest declares dependencies. A lockfile records the resolved graph. A registry distributes packages. Hot paths include security, authentication, cryptography, IO and request handling.

Run `dependency-audit` for direct dependency changes, graph audits, releases with hot-path package changes and plausible signs of a vulnerability or exploitation. Record evidence and assessment in the issue or dependency record. For full audits or requests to upgrade, remove, replace or absorb packages, follow the skill for dispositions, records and hardening.

On resolved lockfile graph or runtime-pin upgrades (automated or human), map upstream changelog or release notes to this tree's usage, then gather before/after resource samples for install or graph storage, resident memory, CPU or a stated proxy, and shipped bundle or image size when the product ships bytes. Use isolated checkouts and the same consumer-owned measure commands on both revisions. Report the comparison; write to a change request only when authorized. Cheaper or smaller without comparable samples is inference. Absolute ship-path ceilings stay in `delivery-budgets`. When measured load shows a dependency no longer meets named requirements, reassess replace, remove, or narrow first-party work through dependency-audit before custom code.

Related: `dependency-issues` records upstream defects found during real work; `minimal-implementation` covers YAGNI before adding deps and before custom replacement; `engineering-audit` covers code and pipeline review; `delivery-budgets` owns continuous size and build-timing gates; `pressure-benchmarking` owns load ladders and ceiling ratchet episodes, not one-change upgrade deltas.
<!-- pray:3ac5d6ce -->

<!-- pray:ca94e22d -->
## Writing and changelog prose checks

- Use plain prose in docs timestamp trees, prayer sources, and deliverable templates: headings, lists, backticks, YAML frontmatter, and code fences. Use ASCII structure and diagrams. Omit tables and styling.
- Write checkable instructions: name actor, action, target, and applicable conditions, limits, failure behavior, and completion evidence.
- Use must for requirements, must not for prohibitions, may for permissions. Name exceptions; keep recommendations distinct.
- Name the blocked operation, failed outcome, missing prerequisite, resource cost, or required interaction. Attribute reports of people's experience.
- Use computing or system-domain terms and preserve identifiers. Define terms needed to execute or check instructions. Omit unrelated definitions and analogies.
- Delete filler, marketing claims, invented objections, empty contrasts, and repetition. Retain action, scope, conditions, limits, rationale, and evidence.
- Do not invent thresholds, mechanisms, or results. Name missing decisions or evidence; preserve necessary negation and uncertainty.
- Audit prose in passes: run format checks, inspect meaning in context, then verify authorized edits against sources and nearby instructions. Stop when no material issue remains or record what blocks review. Treat scores and automated matches as review cues.
- Attribute decisions and experiences to people. Describe computers, software and simulations by inputs, operations, outputs and observable states. Do not assign them anatomy, biological functions, feelings or intent.
- Apply this check to prose, UI text, code, APIs, CLI verbs and RFC titles. Use protocol terms such as check-in, last-seen, probe, monitor and expected tick. Preserve exact identifiers. HTTP `/health` remains the process probe until a later RFC.
- Keep paragraph flow, give each sentence one point, and remove repeated claims.
- Use `claims-audit` for material external claims, quotations, dates, or research summaries.
- Write signed tracker comments as the account holder addressing the named person. Keep chat in chat. Use a greeting, short body, close, and tracker identity name; first person for their work.
- Cite only publicly checkable sources. Keep confidential traces, unique working locators, and unverifiable session evidence in chat. Do not post source material without the person's consent.
- Use one primary commit, pull request, or release link. Comment only when asked; do not close, assign, or reopen unless asked.

Related: `security` owns secrets in issues and session notices for confidential material.
<!-- pray:ca94e22d -->

<!-- pray:08c294fb -->
## Likely rejected changes

- features whose complexity outweighs user value
- giant refactors
- non-trivial changes without tests
- style-only rewrites without behavior change
- AI-generated-looking code the author does not understand
- compatibility aliases, shims, and legacy input shapes that remain accepted even though the change should remove them
<!-- pray:08c294fb -->


<!-- pray:2543c1cc -->
## Checks before publish (engineering)

- verify the change is wanted; discuss first for unconfirmed larger features
- describe what problem is solved and why it matters
- include tests
- add screenshots or screen recordings for UI changes
- keep one pull request to one concern
- understand any AI-assisted code you submit
- review generated changes before requesting revisions; write review replies from the author's own understanding
<!-- pray:2543c1cc -->

<!-- pray:48e8a6b3 -->
## Collaboration workflow

- Record decisions and open work, including guidance improvements, in `docs/issues`. Omit chat transcripts and routine updates. Keep design exploration in `docs/plans` until an issue opens. No branch is needed for exploration.
- Follow `docs-conventions`. Keep temporary coordination in the task thread or an ignored local note. Use `worktree-handoff` when transferring work between checkouts and `infer-conventions` when encoding repository conventions.
<!-- pray:48e8a6b3 -->
