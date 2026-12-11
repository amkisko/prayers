## Writing and changelog prose checks

- Use plain prose in docs timestamp trees, prayer sources, and deliverable templates: headings, lists, backticks, YAML frontmatter, and code fences. Use ASCII structure and diagrams. Omit tables and styling.
- Write checkable instructions: name actor, action, target, and applicable conditions, limits, failure behavior, and completion evidence.
- Use must for requirements, must not for prohibitions, may for permissions. Name exceptions; keep recommendations distinct.
- Name the blocked operation, failed outcome, missing prerequisite, resource cost, or required interaction. Attribute reports of people's experience.
- Use computing or system-domain terms and preserve identifiers. Define terms needed to execute or check instructions. Omit unrelated definitions and analogies.
- Delete filler, marketing claims, invented objections, empty contrasts, and repetition. Retain action, scope, conditions, limits, rationale, and evidence.
- Do not invent thresholds, mechanisms, or results. Name missing decisions or evidence; preserve necessary negation and uncertainty.
- Audit prose in passes: run format checks, inspect meaning in context, then verify authorized edits against sources and nearby instructions. Stop when no material issue remains or record what blocks review. Treat scores and automated matches as review cues.
- Keep agency on the person who acts. Tools and processes do mechanical work.
- Technical names, APIs, CLI verbs, RFC titles, identifiers, and UI copy use instrument and protocol terms: check-in, last-seen, probe, monitor, expected tick. Keep body and organism metaphors out of contracts and code. HTTP `/health` stays the liveness probe until a later RFC.
- Keep paragraph flow, give each sentence one point, and remove repeated claims.
- Use `claims-audit` for material external claims, quotations, dates, or research summaries.
- Signed tracker comments speak as the account holder to the named person. Keep chat in chat. Use a greeting, short body, close, and tracker identity name; first person for their work.
- Cite only publicly checkable sources. Keep confidential traces, unique working locators, and unverifiable session evidence in chat. Do not post source material without the person's consent.
- Use one primary commit, pull request, or release link. Comment only when asked; do not close, assign, or reopen unless asked.

Related: `security` owns secrets in issues and session notices for confidential material.
