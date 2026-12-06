# Pull

`flowline pull` exports the current solution state from DEV and unpacks it into the repo. Run it
after changing DEV in the Maker Portal or any other tool, to capture those changes in source control.

▶ [See it in action](https://www.youtube.com/watch?v=V-Ww40GMTaE&list=PLZ2rdF_tUsmjxfMInd1qVWrBjngeitQFv)

## When to run

- After modifying entities, forms, views, or business rules in the Maker Portal
- Before committing, so source control reflects what's actually in Dataverse

> Plugins and web resources flow from code into DEV with `push`. Everything else flows from DEV
> back into source with `pull`.

`pull` also snapshots the pushed plugin assembly and web resources into `Solution/src`, so those
binaries land in git alongside the metadata. To keep them out instead, which is the usual reason
teams reach for `pac solution pack --map`, see
[Why no solution mapping](08-Deploy#why-no-solution-mapping).

## Usage

```bash
flowline pull                  # pull the solution configured in .flowline
```

After pull completes, Flowline prints a readable summary of what changed: entities and components
added, modified, or removed, with attribute-level detail for entities, column changes in views, and
option changes in option sets. Review that before committing.

![Pull summary output](images/sync-summary.png)

A full `CHANGES.md` is also written to the project root on every successful
pull. It has the full detail, and works as a PR description.

**CI tip:** `CHANGES.md` stays untouched when there are no changes. You can use it as a filter for a deploy trigger, so no-op deploys can be skipped.

To read that summary again later, or to compare two other points such as a pair of release tags, run `flowline diff` (see [[04-Command-Reference#diff]]).

`docs/DATAVERSE_CONTEXT.md` is also regenerated on every successful pull. See
[[12-AI-Agents#dataverse-schema-context]] for what it contains and how AI agents consume it.

Then commit the result:

```bash
git commit -m "pull: add account validation form"
```

## Dry run

`pull` has no `--dry-run` flag. To preview, pull, read the summary, then discard the unpacked source:

```bash
flowline pull --bump none      # don't bump the version for a look-only run
# review the printed summary and CHANGES.md
git checkout -- Solution/src   # discard the unpacked source
```

## Managed solutions

By default, Flowline pulls only the **unmanaged** solution. To deploy managed, pass `--managed` once which will pull unamanged and managed solutions on every subsequent pull:

```bash
flowline pull --managed
```

The flag is saved to `.flowline`. To revert, pass `--managed false` which will pull only the unmanaged solution on subsequent pulls.

## Version bumping

Increment the solution version as part of pull with `--bump`:

```bash
flowline pull --bump patch     # 1.0.0 → 1.0.1 (default)
flowline pull --bump minor     # 1.0.0 → 1.1.0
flowline pull --bump major     # 1.0.0 → 2.0.0
flowline pull --bump none      # 1.0.0 → 1.0.0 (no change)
```

## Options

| Option | Description |
|---|---|
| `-e`, `--env <role\|url>` | Target DEV environment: `dev` keyword, the saved DEV URL, or a DEV environment URL. Only needed on first run; saved to `.flowline` automatically |
| `--managed [true\|false]` | Export and unpack the managed solution in addition to unmanaged. Only needed on first run; saved to `.flowline` automatically. Pass `--managed false` to revert. |
| `--bump <component>` | Version component to increment: `patch`, `minor`, `major`, or `none` to skip bumping |
| `--no-build` | Skip the `dotnet build` validation step |

## Daily dev loop

```
flowline push      # push code changes to DEV
# ... make changes in Maker Portal ...
flowline pull       # pull Dataverse changes back to source
git commit -m "feat: add validation"
flowline deploy test
```

See [[04-Command-Reference#pull]] for the full option reference.
