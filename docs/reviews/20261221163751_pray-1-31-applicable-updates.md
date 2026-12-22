# Pray 1.31 applicable updates and analysis

Scope: this repository at `55effa6` on 2026-12-21. The review asked which updates and analyses apply here according to the latest Pray CLI. Coverage: installed Pray versions, `Prayfile`, `Prayfile.lock`, rendered destinations, Pray 1.27.0 and 1.31.0 inspect commands, isolated-copy install, and `pray analyze`. Gaps: Pray 1.28.0 through 1.30.0 were not installed locally; their changelog items were read, not executed. Prayer skill audits were out of scope.

## Participants

@amkisko

## Decisions

- Latest published Pray is 1.31.0. Path packages in this checkout already match the versions declared in `Prayfile`. No package constraint bump is required.
- Pray 1.31.0 cannot operate on the current lock until that lock can be parsed. The missing empty `source` collection is recorded in `docs/dependencies/20261221163751_pray-1-31-lockfile-missing-source.md`.
- After a 1.31.0 lock rewrite, run maintenance commands with 1.31.0. Pray 1.27.0 `verify` and `drift` fail against the rewritten lock.
- Keep the Makefile Pray minimum at 1.26.0 until maintainers run the rewriting CLI.
- `pray analyze` applies to this tree after the lock can be read. `pray analyze --prayspec` already applies to package sources. Treat default duplicate counts as review cues: the applied tree includes Ruby scripts, JSON schemas, and the HTML investigation template.
- Typed prayspec inputs, `only:` / `except:` tree filters, `symbols policy: :strict`, catalog peer review, and git-cache migration do not require a Prayfile change in this checkout now. No package prayspec declares inputs. `prayers/v1/peers.json` is absent. `pray doctor` reported `project-git absent`.

## Effects

Pray 1.27.0 on `PATH` remains the Makefile default. Pray 1.31.0 is available as a separate install. Another local Pray reported 1.17.0.

On the current tree, Pray 1.27.0 `outdated`, `plan`, `verify`, `drift`, and `drift --semantic` exited 0. Pray 1.31.0 `verify` exited 2 with `missing field source`.

In an isolated copy, after the lock became readable, Pray 1.31.0 `install --offline` rewrote `Prayfile.lock` and `AGENTS.md`. Package versions stayed the same. Compose spans moved to `Prayfile` order: `efficiency-priorities` now follows `working-rules`. The rewritten `AGENTS.md` stayed 16337 bytes. The existing seven-blank-line gap moved from after the docs-conventions span to after the security span. Pray 1.31.0 `plan`, `verify`, `verify --strict`, `drift`, `drift --semantic`, `render --check`, `update --dry-run`, and `update --latest --dry-run` then exited 0. `update --latest --dry-run` reported that constraints already allow the latest versions.

Workspace `pray analyze --format counts` on that copy reported 116 documents, 63276 tokens, 7621 sentences, and 444581 bytes. `AGENTS.md` had 2316 tokens, no internal duplicate records, and 14 long sentences. Frequency export showed repeated prose sentences, including `Blackbox only: facts from public HTTP, archives, and remote OSINT - never from local files, folders, drives, or workspace.` across eight public-surface-recon prayer files and `When a named skill is unavailable, preserve the finding and name the deeper review.` across seven skills.

`pray analyze --prayspec` succeeded for all 48 package specs. The working-rules package reported 1 document, 375 tokens, 19 sentences, and 2504 bytes.

The analysis left `Prayfile.lock` and `AGENTS.md` unchanged.

## Next

- Decide whether to rewrite `Prayfile.lock` and `AGENTS.md` with Pray 1.31.0. If yes, inspect the compose-order and blank-line diff, then run `plan`, `verify`, `drift`, and `make check-agent-context` with the same CLI.
- Keep using Pray 1.27.0 until that rewrite lands. Pray 1.31.0 cannot read the current lock.
- After the rewrite, run `pray analyze` on the applied tree and review repeated skill sentences against the one-home-per-fact rule.
- Track the lock parse defect in the dependency note until Pray accepts or migrates a 1.27.0 lock that omitted `source`.

## Source

- User request: updates and analysis applicable here according to latest Pray; later request to record.
- `docs/dependencies/20261221163751_pray-1-31-lockfile-missing-source.md`
- `Prayfile`
- `Prayfile.lock`
- `AGENTS.md`
- `Makefile`
- `README.md`
- Pray changelog: https://github.com/kiskolabs/pray/blob/main/CHANGELOG.md
- crates.io `pray-cli` 1.31.0: https://crates.io/crates/pray-cli/1.31.0
