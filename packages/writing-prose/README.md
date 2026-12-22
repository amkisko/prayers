# amkisko/writing-prose

Plain technical writing checks for docs timestamp-tree records, shared prayer sources, changelogs, and signed comments on a public tracker. Require checkable instructions, explicit obligations, and named technical conditions. Remove filler and unrelated definitions while retaining uncertainty and naming missing evidence. Use ASCII for structure. Assess ease of reading, lexical diversity, coherence, mechanics, and claim integrity independently. `amkisko/claims-audit` covers claim verification. `amkisko/security` covers secret handling in issues and confidential material in sessions.

## Iterative prose audit

1. Name the text under review, its audience, and the sources that establish its facts and obligations. Run applicable formatting checks and record failures.
2. Read the text in context. Record each material issue with its location, its consequence for the reader, and the smallest correction. Check whether surrounding text already resolves it. Route material external claims to `claims-audit`.
3. Check descriptions of computers and simulations separately. Identify the operator, the operation, the measured value and the reported state where relevant. Describe a missed check-in by its expected time and the last received timestamp. A missing report alone cannot establish that the device stopped. Distinguish a modeled state from the simulator operation that produces it. Preserve required protocol names and quoted identifiers.
4. When edits are requested, revise the supported findings. Compare the revised text with the original and its sources for changes in meaning, scope, obligations, exceptions, and uncertainty. Check related copies such as summaries, procedures, and examples when they express the same rule.
5. Rerun affected checks. Repeat the review where an edit changes meaning or exposes a further issue. Finish when the scoped text has no material findings left to address, or report each remaining issue and what blocks it.

Use `engineering-audit` for executable behavior described by the text. A prose finding can show that a procedure gives inconsistent instructions. A claim about what the underlying system actually does needs engineering evidence.
