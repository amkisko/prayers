# Client query cache in a migration

Compare cache and interface behavior for the old and new client paths when either path reuses query results or entities. Attribute differences to the client integration or cache layer that produced them.

1. Freeze the required behavior for identity and access scope, cold and warm reads, stale content, refresh, writes and rollback, session clearing, persistence, and capacity. Record intentional differences per surface.
2. Exercise both paths using the same fixtures, principal, and cache boundary. Verify the same visible post-write details, lists, and counts, including what happens when the write succeeds and the refresh fails. When a warm comparison depends on persistence, verify that the retained copy served the read.
3. Record request count, bytes, source work, visible transitions, stale duration, and invalidation lag in the relevant measurement planes. Keep client query reuse and HTTP response reuse attributable to their respective layers.

Use `durable-cache` for the general cache contract. Read its `references/client-query-cache.md` if installed. If it is unavailable, compare the affected behavior with the steps here and report any cache lifecycle checks that remain open.
