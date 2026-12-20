# Pull

`flowline pull` exports the current solution state from DEV and unpacks it into the repo. Run it
after changing DEV in the Maker Portal or any other tool, to capture those changes in source control.

▶ [See it in action](https://www.youtube.com/watch?v=V-Ww40GMTaE&list=PLZ2rdF_tUsmjxfMInd1qVWrBjngeitQFv)

## What pull does

Each step runs on its own. A flag skips or changes one where noted:

1. **Checks `Solution/src/`** for uncommitted changes and stops, so pull never overwrites work you
   haven't committed. *(`--force dirty`)*
2. **Checks the connection references** in DEV and warns about duplicates, unused ones and default
   names. *(`--tidy-connrefs` cleans them up; see [Connection references](#connection-references))*
3. **Bumps the solution version** in DEV, so the export carries the new version.
   *(`--bump`; see [Version bumping](#version-bumping))*
4. **Exports and unpacks** the solution into `Solution/src/`, the managed one too with `--managed`.
5. **Packs the source again and builds it**, to prove what you're about to commit still packs.
   *(`--no-build` skips the build)*
6. **Compares plugins and web resources** in DEV with your local projects, and warns about each one
   that differs.
7. **Summarises the changes** in the terminal and in `CHANGES.md`.
8. **Regenerates `docs/DATAVERSE_CONTEXT.md`**, the schema file AI agents read.
9. **Refreshes the shared `Solution/deploymentSettings.json`**: variables and connection references
   that joined the solution are added with empty values, ones that left are dropped. Role files are
   not touched.

Pull never commits. It ends by printing the version to commit and tag.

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

By default, Flowline pulls only the **unmanaged** solution. To deploy managed, pass `--managed` once which will pull unmanaged and managed solutions on every subsequent pull:

```bash
flowline pull --managed
```

The flag is saved to `.flowline`. To revert, pass `--managed false` which will pull only the unmanaged solution on subsequent pulls.

## Connection references

Every pull checks the solution's connection references in DEV before it exports. When it finds
duplicates, unused references or default names, it warns with the counts, for example
`Connection references in DEV: 1 duplicate group on one connection, 2 unused.`, and points you at
`--tidy-connrefs`. Without the flag nothing changes in DEV and the exit code stays the same.

Pass `--tidy-connrefs` to clean them up. The cleanup runs in DEV before the export, so the result
lands in the same pull:

```bash
flowline pull --tidy-connrefs
```

| Finding | What it means | Cleanup |
|---|---|---|
| Duplicates on one connection | References of one connector, bound to the same connection in DEV and in every role settings file you have | Merged: their flows move to the one that stays, the rest are removed |
| Duplicates on different accounts | Same connector, but bound to different connections somewhere | Merge or keep separate; you choose |
| Unused | Nothing in the solution uses it | Removed |
| Default name | The display name the platform generated, ending in `<solution>-<5 hex>` | Renamed to a name you pick or type |

At a terminal, Flowline asks before each kind of change. Unattended, it only merges duplicates on
one connection and removes unused references, and reports the rest for you to handle at a terminal.

"Same connection" is checked against your role settings files (`Solution/deploymentSettings.<role>.json`,
see [[09-Settings]]). Unattended, a group isn't merged when a role has no settings file, because
there's no way to compare the bindings there. A group used by a suspended flow, or by more than one
canvas app or agent, is never merged.

A removed reference is deleted from DEV. When something outside the solution still uses it, or
another solution contains it, it's only removed from this solution. Its entries in the settings files
go too.

> [!WARNING]
> The cleanup only changes DEV. Copies of removed references stay in TEST, UAT and PROD until
> `deploy` reports them as orphans. See [[08-Deploy]].

If a step fails, the cleanup stops, nothing is exported, and pull exits with code `18`. The output
lists what was done and what wasn't. Fix what it names, then run `flowline pull --tidy-connrefs`
again.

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
| `--tidy-connrefs` | Merge duplicate connection references, remove unused ones and rename default names in DEV before the export. See [Connection references](#connection-references) |

## Daily dev loop

```
flowline push      # push code changes to DEV
# ... make changes in Maker Portal ...
flowline pull       # pull Dataverse changes back to source
git commit -m "feat: add validation"
flowline deploy test
```

See [[04-Command-Reference#pull]] for the full option reference.
