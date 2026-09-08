# Deploy

`flowline deploy` packs the solution from the repo and imports it into a target environment.
It is the promotion step: moving a tested solution from DEV through test, UAT, and into production.

```bash
flowline deploy test
flowline deploy uat
flowline deploy prod
flowline deploy https://contoso-staging.crm4.dynamics.com   # or a direct URL
```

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

1. **Validate target.** Confirms the environment exists and its managed/unmanaged type matches what you're deploying.
2. **DTAP gate.** The solution must already exist in the nearest predecessor environment, at an equal or higher version. *(`--skip-dtap-check`)*
3. **Pack** the solution from `Solution/src`.
4. **Missing-component gate.** Asks the target which components the packed solution needs and it doesn't have, and stops before anything is written. *(`--skip-component-check`)*
5. **Solution checker gate.** Blocks on any Critical finding. *(`--skip-solution-check`)*
6. **Pre-deploy backup** of the target environment. *(`--no-backup`)*
7. **Orphan cleanup (pre-import).** Reports, and for unmanaged solutions also deletes, components no longer in source. *(`--no-delete`)*
8. **Import.** Runs as a Dataverse Upgrade if the managed solution already exists in the target, otherwise a plain import. Plugin steps and workflows are always activated on import; unmanaged imports also publish all customization changes (see [Managed vs unmanaged](#managed-vs-unmanaged)).
9. **Orphan cleanup (post-import).** Retries anything deferred by a dependency in step 7.
10. **Package assembly check (post-import).** Verifies every plugin-bearing assembly in each imported plug-in package actually got registered in the target, and reports what didn't. *(no skip flag)*

## Managed vs unmanaged

By default, `deploy` imports the **unmanaged** solution. Managed/unmanaged mode is configured
exclusively via `clone --managed`/`pull --managed`, saved to `.flowline`. `deploy` only ever reads
it, never sets it:

```bash
flowline pull --managed   # opt into managed for this solution; pull --managed false reverts
flowline deploy prod      # uses whatever .flowline currently has configured
```

For managed deploys, `deploy` checks whether the solution already exists in the target and imports
it as a Dataverse **Upgrade** when it does, so obsolete components get removed automatically. A
first-time install stays a plain import instead, since there's no prior version to upgrade from. See
[Further reading](#further-reading) for why this matters and [Orphan cleanup](#orphan-cleanup) for
what happens on unmanaged targets, where Upgrade doesn't apply.

Unmanaged imports also publish all customizations in the target environment (`pac`'s
`--publish-changes`), so UI-affecting changes like forms, views, and web resources take effect
immediately. Managed deploys skip this, because managed customizations always import already published.

## First-import confirmation

The first time a solution is imported to a target that doesn't have it yet, `deploy` asks for
confirmation, since Dataverse won't let you switch that target's managed/unmanaged mode later
without an uninstall. Skip it non-interactively with `--force first-import`; it never fires once the solution already exists there.

## DTAP gate

When `.flowline` defines multiple environment URLs, `deploy` enforces promotion order:

- **Dev is blocked.** `deploy` refuses a `dev` target, telling you to use `push` for DEV instead. Use `flowline push` and `flowline pull` for the DEV environment.
- **Existence check.** The solution must already exist in the nearest predecessor (e.g. Test before UAT, UAT before Prod). If it doesn't, deploy blocks.
- **Version check.** The predecessor's installed version must be ≥ the local version. If it isn't, deploy blocks and shows both version numbers.

```bash
flowline deploy prod --skip-dtap-check   # bypass existence and version checks
```

A notice prints when the gate is skipped, identifying which predecessor was bypassed.

## Missing-component gate

Before importing, `deploy` asks the target which components the solution needs but doesn't have there
yet: a table, a field, a form, a first-party app. You get the complete list up front, instead of
one dependency per failed import.

If anything is missing, deploy stops and names the first five components, each with the solution that
owns it, plus the path to the full report next to the packed artifact.

The owner tells you which fix applies: a component from one of your own solutions usually means
removing the dependency in DEV and running `pull`; one owned by a first-party Dynamics 365 app
usually means installing that app in the target.

A check that can't run at all, for want of privileges or a connection, gets its own exit code, so a
permissions problem never reads as a broken solution.

```bash
flowline deploy prod --skip-component-check   # bypass the missing-component gate
```

## Solution checker gate

After packing, `deploy` runs `pac solution check` against the packed solution and blocks the deploy if any **Critical**-severity finding is reported. High/Medium/Low/Informational findings are reported but non-blocking.

The full report is written to `artifacts/solution-check/`. Check there if you want details beyond the terminal summary.

```bash
flowline deploy prod --skip-solution-check   # bypass the solution checker gate
```

## Pre-deploy backup

After the solution checker gate passes, `deploy` takes a manual, on-demand backup of the target environment via `pac admin backup` before any pre-import Dataverse mutation. A backup failure aborts the deploy. This runs for every deploy target, not just Prod.

```bash
flowline deploy prod --no-backup   # bypass the pre-deploy backup
```

## Orphan cleanup

Plain solution imports are additive, so components removed from the local solution since the last
deploy don't get removed by the import itself. For **unmanaged** deploys, Flowline diffs the target
against local `Solution.xml` before import and closes that gap directly:

- **AUTO components** (plugin assemblies, steps, web resources, custom APIs, workflows) are deleted if solo, or removed from the solution if shared with other solutions.
- **MANUAL components** (tables, columns, forms, views, roles, connection references, bots) are listed in the report but never touched. Remove them via the Maker Portal.

Every orphan is classified into a risk tier, shown in the report:

| Tier | Meaning |
|---|---|
| **Prio1** | Blocks deployment: orphaned plugin assembly/type/step/step image |
| **Prio2** | Still running deleted logic: active workflow, enabled plugin step, callable custom API, in-use connection reference, published bot |
| **Prio3** | No functional impact if left: everything else. Just clutter, so leaving them means a less clean environment rather than a running problem. |

```bash
flowline deploy test --no-delete   # print the orphan report without deleting anything
```

**Managed** deploys print this report but delete nothing through it. Dataverse removes managed
components on its own Upgrade path, which runs as part of the import when the target already has the
solution (see [Managed vs unmanaged](#managed-vs-unmanaged)), so the report is a preview of what the
Upgrade is about to remove.

### Where each orphan came from

Every orphan in the report carries a verdict read from your repository's history, saying whether it
was deliberately removed from source or was never there:

| Verdict | Reads as | Means |
|---|---|---|
| Removed | `Removed by <author> on <date> — "<commit subject>"` | Someone took it out of source, and that commit says why |
| Never in source | `Never in source — this repo never declared it.` | No commit here ever declared it. Made in the Maker Portal, or it predates your clone |
| Unresolved | `Couldn't check history for this component.` | The lookup couldn't answer, so read it as unknown rather than as "never in source" |

The commit subject is the point: removing a workflow is reversible from source, removing a column
destroys the data in it.

## Package assembly check

Add a plugin project to a `.nupkg` package that already exists in the target, and Dataverse puts the
new assembly's content in the package without registering it — so it never runs.

`deploy` takes care of this. Before importing, it registers any assembly the target is missing, and the
import then wires up its plugin types. Nothing to do, no flag to pass.

On a managed target `deploy` names the assembly instead and exits `AssemblyNotRegistered` (`21`), since
the record has to be created there by hand:

> Create the `pluginassembly` record under that package in the target, with `isolationmode` sandbox
> and the assembly's own version, culture and public key token, then deploy again.

Use the Plugin Registration Tool, the maker portal, or a Web API call, once per target.

## Artifacts

Packed solution zips are written to `artifacts/`. `deploy` reuses the last packed zip when nothing's
changed since in the package folder, the plugin projects, or the WebResources project file, so
promoting through test → uat → prod builds it once. Every run prints whether it reused or repacked,
and why.

On Azure Pipelines and GitHub Actions, the packed zip is surfaced automatically, no setup required:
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

If each DTAP stage runs on its own CI job, pass the artifact explicitly instead of relying on reuse.
Build it once with `pac solution pack`, then hand that same zip to every stage's `deploy --path`:

```bash
pac solution pack --zipfile artifacts/ContosoSales_unmanaged.zip --folder Solution/src --packagetype Unmanaged
flowline deploy uat --path artifacts/ContosoSales_unmanaged.zip
```

That job still needs the repository checked out, because `uat` is a role keyword `deploy` resolves
through `.flowline`. A job that only downloaded the artifact has neither, and can name the
environment directly instead:

```bash
flowline deploy https://contoso-uat.crm4.dynamics.com --path ContosoSales_unmanaged.zip
```

Given a full URL and no project to find, `deploy` runs standalone: it reads the solution's identity
from the zip and skips the Git and DTAP checks that only mean something in a checkout. Orphan cleanup
still runs exactly as it does in project mode. See
[[04-Command-Reference#standalone-deploy-and-drift]] for the full rules.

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

See [[04-Command-Reference#deploy]] for the full option reference.

## Why no solution mapping

`pac solution pack`'s mapping file swaps in local build output at pack time instead of packing what
`pull` captured from DEV. Flowline doesn't wire it up: `Solution/src` is what was pushed to DEV and
exercised there, so `deploy` promotes what was tested, not what was built last. The full case is in
[[12-Philosophy#1-code-flows-up-configuration-flows-down-dev-is-the-verification-gate]].

### Keeping binaries out of git

If your goal is just to keep binaries out of git, which is the usual reason teams reach for `--map`,
you don't need mapping to get it.

Two steps: gitignore the build artifacts, then copy them into `Solution/src` after building. The
packed zip then carries your locally built output, with no binaries in git.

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

**2. Copy build output into `Solution/src` after building, before `flowline deploy`:**

```
<plugin assembly .dll>   →  Solution/src/PluginAssemblies/<Assembly>/
<plugin package .nupkg>  →  Solution/src/pluginpackages/<Package>/package/
WebResources/dist/**     →  Solution/src/WebResources/<prefix>_<Solution>/
```

`deploy` packs what you copied in. Note this ships what pack time built, not what ran in DEV, the same
trade `--map` makes, and it only covers *changing existing* components; a brand-new step or web
resource still needs `push` + `pull` to create its manifest.

## Further reading

- [Upgrade or update a solution](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions), Microsoft's own explanation of Update vs. Upgrade, and why only Upgrade removes components.
- [Solution upgrade vs. solution import in Azure DevOps](https://rnwood.co.uk/posts/azdo-dataverse-solution-deployment-solution-upgrade-vs-solution-import/), Rob Wood on the same plain-import-defaults-to-Update gotcha in hand-rolled pipelines, and the conditional `--stage-and-upgrade` pattern `deploy` applies automatically.
