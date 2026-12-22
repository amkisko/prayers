## Use when

Wiring `amkisko/library-framework` into a consumer Prayfile as a temporary stage or deciding whether to keep it always on.

## Purpose

Use a Pray environment to render the library framework for the duration of the work.

## Procedure

1. Declare the package inside the destinations that should receive it:
   - `compose "AGENTS.md"` for the fragment
   - `tree ".agents/skills"` for the skill (includes nested prayers and `templates/`)
2. Declare the same package again inside a top-level `group :library` block. Upsert merges the group onto the bound package.
3. Resolve and lock as usual (`pray install`). Lock entries exist whether or not the environment is selected.
4. Temporary stage: run apply with the environment selected.

```sh
PRAY_ENV=library pray apply
# or
pray --env library apply
```

5. To end the stage, run `pray apply` with `PRAY_ENV` unset and without the `--env` option. Verify that the framework fragment and skill are absent.
6. Longer retention: remove the `group :library` block so the package stays ungrouped and always renders. Do this only when maintainers use this workflow routinely.
7. Do not add this package to application products that never publish a language package.
8. Document public project contacts and hosts in `.agents/project.md`. Store release credentials in a secret store or OS credential helper.

## Consumer sketch

```prayfile
compose "AGENTS.md" do
  pray "amkisko/library-framework", "~> 1.0"
end

tree ".agents/skills" do
  pray "amkisko/library-framework", "~> 1.0"
end

group :library do
  pray "amkisko/library-framework", "~> 1.0"
end
```

## Output

- Locked package with optional environment-gated render
- Clear choice between temporary stage and lasting provision
- Note templates at `.agents/skills/library-framework/templates/`

## Related

Fragment stop-gates live in `exports/library-framework.md`. Getting-started covers general pray install flow.
