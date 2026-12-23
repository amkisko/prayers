# Contract correspondence installation and checks

## Participants

- Andrei Makarov

## Decisions

Install the optional skill in the publisher. Keep the small consumer example unchanged. The [1.48.0 entries](../../CHANGELOG.md#1480-2026-12-23) list the new package and the four routing versions.

## Effects

- Before packaging, `ruby usr/scripts/validate_skill.rb packages/contract-correspondence/skills/contract-correspondence` failed with `SKILL.md not found`. An isolated consumer using a local package source could plan an install of `derivation-audit`, but `pray install --offline` exited 3 for the missing skill. After packaging, validation passed. The same install wrote both skill files and no `AGENTS.md`. `pray verify --strict` and the recursive comparison against source passed.
- With Pray 1.32.0, `pray install --offline` updated the lock and seven managed files after the sandbox allowed writes. `make publish` wrote five versions to the local catalog and left 43 unchanged. `make check-artifacts` initially reported five untracked archives. Adding those archives to the index cleared the failure.
- In an isolated consumer using packages unpacked from the five new archives, `pray install --offline`, `pray verify --strict` and `pray drift --semantic` passed. The five installed skill folders matched the archived sources. The composed claims fragment contained the routing sentence.
- In a temporary rounding example, `ruby check.rb` passed five direct integer calls. The CLI converted the input to floating point before calling the same function. The review found that `ruby allocation.rb 18014398509481986` printed `9007199254740992` instead of `9007199254740993`. This was a single execution check with the skill selected explicitly.

## Source

- [Decisions and scope](../issues/20261223143938_contract-correspondence.md)
- [Publisher manifest](../../Prayfile)
- [Release checks](20261223144856_prayers-1-48-0.md)
