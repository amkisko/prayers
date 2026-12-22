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
