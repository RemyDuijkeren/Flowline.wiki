# Deploy

`flowline deploy` packs the solution from the repo and imports it into a target environment.

```bash
flowline deploy test
flowline deploy uat
flowline deploy prod
flowline deploy https://contoso-staging.crm4.dynamics.com   # or a direct URL
```

To build the zip without importing it, for a CI artifact or a hand-off to a customer, use
`flowline pack`, then import that same file later with `deploy --path`. See [Artifacts](#artifacts).

## The ALM loop

```
flowline push       # push code to DEV
flowline pull       # pull Maker Portal changes back to source
git commit
flowline deploy test
flowline deploy prod
```

`deploy` always operates from source control. It packs from the repo, not from DEV. Flowline
blocks if there are uncommitted changes under the package folder (`Solution/`), any plugin project the
solution file references, or the WebResources project file (exit code 12), or if local changes have not been
synced to DEV yet (exit code 15; run `flowline pull` first, or pass `--force drift` to skip the check).

## What deploy does

Each step below has its own section further down, with the flag that skips it:

1. **Pack** the solution from the repo, with the same checks `pack` runs: a clean tree, the drift check (or the build, with `--binaries-from-build`), then the zip in `artifacts/`. This happens before any environment is contacted. With `--path`, deploy uses the zip you give it instead. Either way, deploy then prints one line naming the zip it imports. On Azure Pipelines and GitHub Actions the zip is handed to the pipeline before the import; see [Artifacts](#artifacts).
2. **Validate target.** Confirms the environment exists and its managed/unmanaged type matches what you're deploying. A role target must also point at the right kind of environment: `prod` at a Production environment, `test` and `uat` at a sandbox. Otherwise deploy stops with exit code 15. A URL target isn't type-checked.
3. **DTAP gate.** The solution must already exist in the nearest predecessor environment, at the version in the zip. *(`--skip-dtap-check`)*
4. **Pending upgrade check.** On a managed upgrade, stops with exit code 15 if the target still holds a staged upgrade from an earlier deploy. See [Pending upgrade](#pending-upgrade).
5. **Missing-component gate.** Asks the target which components the packed solution needs and it doesn't have, and stops before anything is written. *(`--skip-component-check`)*
6. **Solution checker gate.** Blocks on any Critical finding. *(`--skip-solution-check`)*
7. **Pre-deploy backup** of the target environment. *(`--no-backup`)*
8. **Orphan cleanup (pre-import).** Reports, and for unmanaged solutions also deletes, components no longer in source. *(`--no-delete`)*
9. **Import.** Runs as a Dataverse Upgrade if the managed solution already exists in the target, otherwise a plain import. Plugin steps and workflows are always activated on import; unmanaged imports also publish all customization changes (see [Managed vs unmanaged](#managed-vs-unmanaged)).
10. **Orphan cleanup (post-import).** Retries anything deferred by a dependency in step 8.
11. **Settings (post-import).** With `--settings-file`, pac sets variable values and connection references during the import, then `settings apply` assigns the owner and turns components on or off. Without it, deploy prints the `settings apply` command when the project has a file for the role. See [Applying settings after a deploy](#applying-settings-after-a-deploy).
12. **Package assembly check (post-import).** Verifies every plugin-bearing assembly in each imported plug-in package actually got registered in the target, and reports what didn't. *(no skip flag)*
13. **Tag commands.** After an import to `test`, `uat` or `prod`, prints the git commands that tag the deployed commit `deployed/<role>`. Flowline doesn't run them. See [Recording what's deployed](#recording-whats-deployed).

## Managed vs unmanaged

By default, `deploy` imports the **unmanaged** solution. Managed mode is set with `clone --managed`
or `pull --managed`, and saved to `.flowline`:

```bash
flowline pull --managed   # opt into managed for this solution; pull --managed false reverts
flowline deploy prod      # uses whatever .flowline currently has configured
```

For managed deploys, `deploy` checks whether the solution already exists in the target and imports
it as a Dataverse **Upgrade** when it does, so obsolete components get removed. A first install is a
plain import. For unmanaged targets, see [Orphan cleanup](#orphan-cleanup).

Unmanaged imports also publish all customizations in the target environment (`pac`'s
`--publish-changes`), so forms, views, and web resources take effect immediately.

## Pending upgrade

A managed upgrade that doesn't finish, because it timed out or failed, leaves a holding solution
named `<Solution>_Upgrade` in the target. Dataverse blocks every later upgrade until it's gone, so
`deploy` checks for it before the backup and the solution checker, and stops with exit code 15. The message names the staged
version and both fixes, with your solution and environment filled in. Check **Solution history** in
the target first: the reason the earlier run stopped decides which fix applies.

- **It timed out:** the staged content is fine. Finish the upgrade:

  ```bash
  pac solution upgrade --solution-name ContosoSales --environment https://contoso-test.crm4.dynamics.com
  ```

- **It failed:** delete the holding solution, fix the cause in source, and deploy again. Data in
  anything the staged version added is lost.

  ```bash
  pac solution delete --solution-name ContosoSales_Upgrade --environment https://contoso-test.crm4.dynamics.com
  ```

There's no flag to skip this check.

## Retry and recovery

An unmanaged solution has no rollback. When a deploy goes wrong, fix forward: correct it in DEV,
`pull`, and deploy again. The pre-deploy backup is for when data is damaged.

> [!WARNING]
> Deploying an older commit isn't a rollback. The import only adds and updates, so what the newer
> version added stays, while orphan cleanup removes its plugins and custom APIs. Fix forward instead.

| Exit code | What happened | Go to |
|---|---|---|
| 13, with "Import of … failed" | `pac` reported the import as not completed; its error is printed above | [Retry a deploy that stopped](#retry-a-deploy-that-stopped) |
| 15, naming a staged upgrade | A managed upgrade didn't finish | [Pending upgrade](#pending-upgrade) |
| 16 | A Dataverse request got no answer | [Retry a deploy that stopped](#retry-a-deploy-that-stopped) |
| 18 | The import landed, but orphan cleanup couldn't remove everything, or the `--settings-file` apply couldn't write some components | Fix what the report names, then run the same deploy again |
| 19 | The import landed, but a check couldn't finish, or every component in the settings file's state sections was missing from the target | Read the printed reason. For the settings file it usually means the wrong file or the wrong environment |

### Retry a deploy that stopped

A timeout or a cancelled CI job can stop `deploy` while Dataverse is still importing. Before you run it
again, open **Solution history** in the target. Dataverse runs one solution operation at a time, so a
second import fails while the first one is still running.

- **The import finished:** run the same deploy again. It imports the same version, runs orphan cleanup
  and the post-import checks again, and takes a new backup.
- **The import failed:** Solution history shows why. Fix the cause in DEV, `pull`, and deploy again.
- **A managed upgrade stopped half way:** see [Pending upgrade](#pending-upgrade).

### Restore the pre-deploy backup

Every deploy backs up the target first and prints the backup's label:

```
✓ Environment backed up (flowline-deploy-ContosoSales-20261212T054318Z).
```

The label is the solution name and the time of the deploy, in UTC. A restore overwrites the whole
environment, so every record written after the backup is lost, not only the solution change.

> In the [Power Platform admin center](https://admin.powerplatform.microsoft.com/), open
> **Manage** > **Environments**, select the environment, then **Backup & Restore** > **Restore or manage**.
> On the **Manual** tab, select the backup with that label, select **Restore**, pick the environment to
> overwrite, and confirm. `pac admin restore` does the same from the command line.

Before you start, from Microsoft's [Back up and restore environments](https://learn.microsoft.com/power-platform/admin/backup-restore-environments):

- You can't restore onto a Production environment directly. Switch it to Sandbox, restore, and switch
  it back as soon as possible.
- A backup can be restored about 10 minutes after it was taken. It's kept 7 days, or up to 28 for a
  production managed environment.
- Source and target must be in the same region, a managed environment restores only onto another
  managed environment, and the restore needs 1 GB of free capacity.
- Afterwards the environment is in administration mode, solution flows are turned off, and connection
  references need new connections.

## First-import confirmation

The first time a solution is imported to a target that doesn't have it yet, `deploy` asks for
confirmation, since Dataverse won't let you switch that target's managed/unmanaged mode later
without an uninstall. Skip it non-interactively with `--force first-import`; it never fires once the solution already exists there.

## DTAP gate

When `.flowline` defines multiple environment URLs, `deploy` enforces promotion order:

- **Dev is blocked.** Use `push` and `pull` for DEV.
- **Existence check.** The solution must already exist in the nearest predecessor (e.g. Test before UAT, UAT before Prod). If it doesn't, deploy blocks.
- **Version check.** The predecessor must have exactly the version you're deploying. A newer version there blocks too, so redeploying an older version needs `--skip-dtap-check`. If the versions differ, deploy blocks and shows both version numbers.

```bash
flowline deploy prod --skip-dtap-check   # bypass existence and version checks
```

A notice prints when the gate is skipped, identifying which predecessor was bypassed.

The check reads the predecessor, so a CI job that deploys to prod also needs a PAC auth profile for
that predecessor, and `-a` to let Flowline switch between the two profiles:

```bash
flowline deploy prod -a
```

## Missing-component gate

Before importing, `deploy` asks the target which components the solution needs but doesn't have there
yet: a table, a field, a form, a first-party app.

If anything is missing, deploy stops and names the first five components, each with the solution that
owns it, plus the path to the full report next to the packed artifact.

The owner tells you which fix applies: a component from one of your own solutions usually means
removing the dependency in DEV and running `pull`; one owned by a first-party Dynamics 365 app
usually means installing that app in the target.

A check that can't run, for lack of privileges or a connection, gets its own exit code.

```bash
flowline deploy prod --skip-component-check   # bypass the missing-component gate
```

## Solution checker gate

After packing, `deploy` runs `pac solution check` against the packed solution and blocks the deploy if any **Critical**-severity finding is reported. High/Medium/Low/Informational findings are reported but non-blocking.

The full report is written to `artifacts/solution-check/`.

```bash
flowline deploy prod --skip-solution-check   # bypass the solution checker gate
```

## Pre-deploy backup

Before changing anything, `deploy` takes an on-demand backup of the target, on every target. A failed backup stops the deploy. To use it, see [Restore the pre-deploy backup](#restore-the-pre-deploy-backup).

```bash
flowline deploy prod --no-backup   # bypass the pre-deploy backup
```

## Orphan cleanup

Plain solution imports are additive, so components removed from the local solution since the last
deploy don't get removed by the import itself. For **unmanaged** deploys, Flowline diffs the target
against local `Solution.xml` before import and closes that gap directly, the cleanup you'd otherwise only get from a managed upgrade:

- **Code components** (plugin assemblies, steps, step images, custom APIs) are deleted if solo, or removed from the solution if shared with other solutions.
- **Web resources** are cleaned up the same way, but only when you pass `--force delete-orphans`. Without it they're listed in the report.
- **Everything else** (tables, columns, forms, views, workflows, roles, connection references, bots) is listed in the report but never touched. Remove them via the Maker Portal.

Every orphan is classified into a risk tier, shown in the report:

| Tier | Meaning |
|---|---|
| **Prio1** | Blocks deployment: orphaned plugin assembly/type/step/step image |
| **Prio2** | Still running deleted logic: active workflow, enabled plugin step, callable custom API, in-use connection reference, published bot |
| **Prio3** | No functional impact if left: everything else |

```bash
flowline deploy test --no-delete               # print the orphan report without deleting anything
flowline deploy test --force delete-orphans    # also delete orphaned web resources
```

**Managed** deploys print this report but delete nothing through it: it previews what the Upgrade
removes (see [Managed vs unmanaged](#managed-vs-unmanaged)).

### Where each orphan came from

Every orphan carries a verdict from your Git history:

| Verdict | Reads as | Means |
|---|---|---|
| Removed | `Removed by <author> on <date> — "<commit subject>"` | Someone took it out of source, and that commit says why |
| Never in source | `Never in source — this repo never declared it.` | No commit here ever declared it. Made in the Maker Portal, or it predates your clone |
| Unresolved | `Couldn't check history for this component.` | The lookup couldn't answer, so read it as unknown rather than as "never in source" |

## Package assembly check

Add a plugin project to a `.nupkg` package that already exists in the target, and Dataverse puts the
new assembly's content in the package without registering it, so it never runs.

`deploy` registers any assembly the target is missing before the import. There's nothing to pass. See also bug https://remyduijkeren.com/writing/plug-in-package-ignores-new-assemblies/

On a managed target `deploy` names the assembly instead and exits `AssemblyNotRegistered` (`21`), since
the record has to be created there by hand:

> Create the `pluginassembly` record under that package in the target, with `isolationmode` sandbox
> and the assembly's own version, culture and public key token, then deploy again.

Use the Plugin Registration Tool, the maker portal, or a Web API call, once per target.

## Artifacts

`deploy` packs the solution fresh on every run and writes the zip to `artifacts/` as
`<Solution>_<version>_managed.zip` (or `_unmanaged.zip`), with the version from `Solution.xml`. It packs
what's committed in `Solution/src`, not every file on disk, so an ignored or stray file never ends up in
the zip, and the same commit packs the same files and contents on your machine and on CI.

To build the zip once and import that same file into every environment, use `flowline pack` and
`deploy --path`.

On Azure Pipelines and GitHub Actions, the packed zip is surfaced automatically.
Azure Pipelines attaches it as a build artifact (named with the solution's version); GitHub Actions
exposes its path as step output `artifact-path-<SolutionName>` for your own upload step:

```yaml
- name: Deploy
  id: deploy
  run: flowline deploy prod

- name: Upload packed solution
  uses: actions/upload-artifact@v4
  with:
    name: ContosoSales
    path: ${{ steps.deploy.outputs.artifact-path-ContosoSales }}
```

If each DTAP stage runs on its own CI job, pack once with `flowline pack` and hand that same zip to
every stage's `deploy --path`. `pack` needs no target environment, runs the solution checker, and
surfaces the zip to the pipeline the same way `deploy` does:

```bash
flowline pack
flowline deploy uat --path artifacts/ContosoSales_1_2_0_0_unmanaged.zip
```

That job still needs the repository checked out, because `uat` is a role keyword `deploy` resolves
through `.flowline`. A job that only downloaded the artifact has neither, and can name the
environment directly instead:

```bash
flowline deploy https://contoso-uat.crm4.dynamics.com --path ContosoSales_1_2_0_0_unmanaged.zip
```

With a full URL and no project, `deploy` runs standalone. See
[[04-Command-Reference#standalone-deploy-and-drift]].

## Applying settings after a deploy

An imported flow is owned by whoever ran the import, and a new flow stays off until its connection
references have connections. Pass the settings file to deploy, and it imports with it and applies it in
the same run:

```bash
flowline deploy prod --settings-file Solution/deploymentSettings.prod.json
```

The file is checked before anything is packed. An empty `Value` stops with exit 11. A `${NAME}` whose
environment variable isn't set stops with exit 15. So does a variable or connection reference the
package doesn't contain. pac then sets the values and connection ids during the import, and
`settings apply` runs over the same file straight after: owner, and which components are on or off. A
write that fails after the import exits 18. With `--dry-run`, deploy previews the apply against the
environment as it is now. See [[09-Settings]] for the file.

Without `--settings-file`, deploy leaves the file alone. When the project has one for the target role,
it prints the next command to run:

```bash
flowline settings apply prod
```

## Recording what's deployed

After an import to `test`, `uat` or `prod`, deploy prints the git commands that move a
`deployed/<role>` tag to the commit it deployed. Flowline doesn't run them. You do, so the tag is
written with your own git rights:

```bash
git tag -f -a deployed/prod -m "ContosoSales 1.2.4.0" <commit> && git push -f origin refs/tags/deployed/prod
```

With the tag pushed, anyone with a clone can see what changed since that deploy, without
connecting to Dataverse:

```bash
git fetch --force origin 'refs/tags/deployed/*:refs/tags/deployed/*'
flowline diff deployed/prod
```

> [!WARNING]
> A plain `git fetch` doesn't update a tag that moved. Fetch with the refspec above, or
> `flowline diff deployed/prod` compares against an old deploy.

A `--path` deploy and a URL target print no commands, because deploy doesn't know the commit or the
role. In CI, add the step yourself, using the commit the job checked out:

```yaml
- name: Record deploy
  run: |
    git config user.name "github-actions[bot]"
    git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
    git tag -f -a deployed/prod -m "ContosoSales" "$GITHUB_SHA"
    git push -f origin refs/tags/deployed/prod
```

An annotated tag needs a git identity, which a fresh CI runner doesn't have, hence the two
`git config` lines. On Azure Pipelines use `$(Build.SourceVersion)` for the commit. The job needs rights to force-push
tags: `contents: write` on GitHub Actions, or **Create tag** and **Force push** for the build
identity on Azure Repos. A tag ruleset that blocks updates also blocks this step.

## Validate against a copy of prod

To prove a release upgrades cleanly before it reaches production, reset TEST to a fresh copy of
prod and deploy into it:

```bash
flowline provision test --force overwrite
flowline deploy test
flowline deploy prod
```

`deploy test` then runs against real production state: same version, same data, same
customizations. With no UAT in `.flowline`, TEST is prod's predecessor, so `deploy prod` then
passes the [DTAP gate](#dtap-gate) without `--skip-dtap-check`.

A full copy commonly takes tens of minutes and uses storage capacity, so do this per release, not on
every commit. `--copy minimal` is faster but leaves out data, so data-dependent failures won't show.

## Deploy several solutions in order

With several solutions in one repo, each in its own folder with its own `.flowline`, run `deploy`
from each folder, base solution first:

```bash
set -e
for sln in Core Sales Service; do
  (cd "solutions/$sln" && flowline deploy test)
done
```

`set -e` stops at the first non-zero exit code, so a failed base solution never gets its dependents
deployed on top. Each folder uses the environments in its own `.flowline`.

## Options

| Option | Description |
|---|---|
| `<target>` | `prod`, `uat`, `test`, or a direct environment URL |
| `--path <zip>` | Import this pre-built solution zip instead of packing from source. Outside a Flowline project this also selects standalone mode, see above |
| `--no-delete` | Print the orphan report without executing deletions |
| `--skip-dtap-check` | Skip existence and version promotion checks |
| `--skip-component-check` | Skip the missing-component gate |
| `--skip-solution-check` | Skip the solution checker gate |
| `--no-backup` | Skip the pre-deploy environment backup |
| `--settings-file <path>` | Import with this settings file, then apply it. See [Applying settings after a deploy](#applying-settings-after-a-deploy) |

See [[04-Command-Reference#deploy]] for the full option reference.

## Why no solution mapping

Flowline doesn't use `pac solution pack`'s mapping file. By default `deploy` and `pack` pack the
committed `Solution/src`, which is what `pull` captured from DEV. See
[[14-Philosophy#1-code-flows-up-customization-flows-down-dev-is-the-verification-gate]] for why. If you
want the binaries built from source instead, which is what a mapping file is for, use
`--binaries-from-build`, below.

### Keeping binaries out of git

Gitignore the binaries, then pack them from the build with `--binaries-from-build`.

**1. `.gitignore`:**

```gitignore
# Plugin assembly (classic)
Solution/src/PluginAssemblies/**/*.dll

# Plugin package (NuGet)
Solution/src/pluginpackages/**/*.nupkg

# Web resource content — keep the .data.xml manifests
Solution/src/WebResources/**
!Solution/src/WebResources/**/
!Solution/src/WebResources/**/*.data.xml
```

**2. Pack or deploy with `--binaries-from-build`:**

```bash
flowline pack --binaries-from-build
flowline deploy test --binaries-from-build
```

It builds the plugin and WebResources projects the way `push` does, and puts each build output into
the zip in place of the committed copy. The rest of the solution stays as committed, and your working
tree isn't touched. The whole repository must be committed, since the build reads more than the
solution folder. Pass `--no-build` as well when your pipeline already built and tested.

Every pack and deploy needs the flag once the binaries are gitignored: without it, a component whose
binary isn't committed fails the run. The flag ships what the build produced, not what ran in DEV, so
it prints a warning saying so. It only covers *changing existing* components: a build output with no
matching component in the solution fails with a hint to `push` + `pull` first, and so does a
component in the solution with no build output.
