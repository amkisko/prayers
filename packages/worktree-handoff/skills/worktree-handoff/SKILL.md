---
name: worktree-handoff
description: >-
  Inspect, prepare or integrate a task across local working copies, worktrees
  or clones. Include recorded revisions, pending edits and required new files.
  Use for handoffs and local replay across workspaces. Skip ordinary edits
  and reviews confined to one working copy.
---

# Local worktree handoff

For inspection requests, report the transfer plan and stop before changing either working copy.

## Establish scope

- Identify the source, destination, agreed starting state and intended changes from the request or handoff note. Branch and directory names alone cannot establish task ownership.
- Before concurrent work, record task assignments, shared locks, competing builds and the sources of generated files in the task thread or a local note outside version control. Isolate outputs or serialize conflicting writes.
- Identify the version control system and workflow in each working copy. Use its native tools to record the current revisions, pending changes, conflicts and individual untracked files. Inspect staging separately where supported.
- Compare recorded changes since the agreed starting state with what the destination already contains. A revision comparison can omit pending edits and new files. Review each candidate for task scope and private data. Exclude credentials, ignored local state, caches and build outputs. Regenerate required outputs from identified inputs.

## Transfer and verify

- Preserve unrelated work and any staging in both working copies. Resolve ambiguous ownership, overlapping edits and path collisions before transferring the affected changes. Never discard local edits to make a transfer succeed.
- Use a local transfer method supported by both sides. Check which revisions and dependencies it includes. If the tools cannot exchange history, use a reviewed patch or selected files only when the task permits a content-only transfer. Report any history or metadata that would be lost. Publish only on explicit request.
- Account separately for pending edits and required untracked files. Check patch applicability before applying. Copy only reviewed files missing from the transfer.
- Compare the resulting changes with the agreed scope. Check contents, deletions, renames, file modes and required new files. Confirm unrelated work is unchanged and run the relevant checks in the destination.
- Report transferred and omitted changes, unresolved conflicts and observed check results. Record only durable decisions and remaining work in the project's maintained records.

## Tool examples

Use the matching example in both working copies or the equivalent checks for the project's tool.

- Git. Inspect `git rev-parse HEAD`, `git status --short --untracked-files=all`, `git diff --cached` and `git diff`. Linked worktrees share commit IDs. For separate clones, fetch from the local source path or transfer selected commits with `git format-patch` and `git am`.
- Mercurial. Inspect `hg parents`, `hg status --copies` and `hg diff`. During a merge, compare against both parents. Check incoming revisions with `hg incoming` using the local source path. A plain `hg pull` imports history. Verify the destination working revision separately after integration.
