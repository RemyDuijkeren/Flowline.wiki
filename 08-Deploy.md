# Deploy

`flowline deploy` packs the solution from the repo and imports it into a target environment.
It is the promotion step — moving a tested solution from DEV through test, UAT, and into production.

```bash
flowline deploy test
flowline deploy uat
flowline deploy prod
flowline deploy https://contoso-staging.crm4.dynamics.com   # or a direct URL
```

## The ALM loop

```
flowline push       # push code to DEV
flowline sync       # pull Maker Portal changes back to source
git commit
flowline deploy test
flowline deploy prod
```

`deploy` always operates from source control — it packs from the repo, not from DEV. Flowline
blocks if there are uncommitted local changes (exit code 12), or if local changes have not been
synced to DEV yet (exit code 15 — run `flowline sync` first, or pass `--force drift` to skip the check).

## What deploy does

Each step below has its own section further down, with the flag that skips it:

1. **Validate target** — confirms the environment exists and its managed/unmanaged type matches what you're deploying.
2. **DTAP gate** — the solution must already exist in the nearest predecessor environment, at an equal or higher version. *(`--skip-dtap-check`)*
3. **Pack** the solution from `Package/src`.
4. **Solution checker gate** — blocks on any Critical finding. *(`--skip-solution-check`)*
5. **Pre-deploy backup** of the target environment. *(`--no-backup`)*
6. **Orphan cleanup (pre-import)** — reports, and for unmanaged solutions also deletes, components no longer in source. *(`--no-delete`)*
7. **Import** — as a Dataverse Upgrade if the managed solution already exists in the target, otherwise a plain import. Plugin steps and workflows are always activated on import; unmanaged imports also publish all customization changes (see [Managed vs unmanaged](#managed-vs-unmanaged)).
8. **Orphan cleanup (post-import)** — retries anything deferred by a dependency in step 6.

## Managed vs unmanaged

By default, `deploy` imports the **unmanaged** solution. Managed/unmanaged mode is configured
exclusively via `clone --managed`/`sync --managed`, saved to `.flowline` — `deploy` only ever reads
it, never sets it:

```bash
flowline sync --managed   # opt into managed for this solution; sync --managed false reverts
flowline deploy prod      # uses whatever .flowline currently has configured
```

For managed deploys, `deploy` checks whether the solution already exists in the target and imports
it as a Dataverse **Upgrade** when it does, so obsolete components get removed automatically. A
first-time install stays a plain import instead — there's no prior version to upgrade from. See
[Further reading](#further-reading) for why this matters and [Orphan cleanup](#orphan-cleanup) for
what happens on unmanaged targets, where Upgrade doesn't apply.

Unmanaged imports also publish all customizations in the target environment (`pac`'s
`--publish-changes`), so UI-affecting changes like forms, views, and web resources take effect
immediately. Managed deploys skip this — managed customizations always import already published.

## First-import confirmation

The first time a solution is imported to a target environment that doesn't have it yet, `deploy`
asks for confirmation before proceeding — worded for the mode it's about to import:

- **Managed**: this target's mode can't be converted back to unmanaged later without an uninstall.
- **Unmanaged**: switching this target to managed later needs the solution removed manually first.

This is separate from the managed/unmanaged **mismatch** guard above (which blocks a target that
already has the *other* mode installed, and is never bypassable) — the first-import confirmation
only fires when the target has no prior copy of the solution at all, and can be skipped
non-interactively:

```bash
flowline deploy prod --force first-import
```

It never fires for `dev` — `flowline deploy dev` is already rejected by the DTAP gate below.

## DTAP gate

When `.flowline` defines multiple environment URLs, `deploy` enforces promotion order:

- **Dev is blocked.** Use `flowline push` and `flowline sync` for the DEV environment.
- **Existence check.** The solution must already exist in the nearest predecessor (e.g. Test before UAT, UAT before Prod). If it doesn't, deploy blocks.
- **Version check.** The predecessor's installed version must be ≥ the local version. If it isn't, deploy blocks and shows both version numbers.

```bash
flowline deploy prod --skip-dtap-check   # bypass existence and version checks
```

A notice prints when the gate is skipped, identifying which predecessor was bypassed.

## Solution checker gate

After packing, `deploy` runs `pac solution check` against the packed solution and blocks the deploy if any **Critical**-severity finding is reported. High/Medium/Low/Informational findings are reported but non-blocking.

The full report is written to `solutions/<SolutionName>/artifacts/solution-check/` — check there if you want details beyond the terminal summary.

```bash
flowline deploy prod --skip-solution-check   # bypass the solution checker gate
```

## Pre-deploy backup

After the solution checker gate passes, `deploy` takes a manual, on-demand backup of the target environment via `pac admin backup` before any pre-import Dataverse mutation. A backup failure aborts the deploy. This runs for every deploy target, not just Prod.

```bash
flowline deploy prod --no-backup   # bypass the pre-deploy backup
```

## Orphan cleanup

Plain solution imports are additive — components removed from the local solution since the last
deploy don't get removed by the import itself. For **unmanaged** deploys, Flowline diffs the target
against local `Solution.xml` before import and closes that gap directly:

- **AUTO components** (plugin assemblies, steps, web resources, custom APIs, workflows) — deleted if solo, or removed from the solution if shared with other solutions.
- **MANUAL components** (tables, columns, forms, views, roles, connection references, bots) — listed in the report but never touched. Remove them via the Maker Portal.

Every orphan is classified into a risk tier, shown in the report:

| Tier | Meaning |
|---|---|
| **Prio1** | Blocks deployment — orphaned plugin assembly/type/step/step image |
| **Prio2** | Still running deleted logic — active workflow, enabled plugin step, callable custom API, in-use connection reference, published bot |
| **Prio3** | No functional impact if left — everything else. Just clutter: leaving them means a less clean environment, not a running problem. |

```bash
flowline deploy test --no-delete   # print the orphan report without deleting anything
```

**Managed** deploys always print this report but never delete anything through it — components
already installed as part of a managed solution reject ad-hoc delete calls; only Dataverse's own
Upgrade/uninstall path can remove them. When the target already has the solution, that Upgrade runs
as part of the import (see [Managed vs unmanaged](#managed-vs-unmanaged)) and the report is a preview
of what it's about to remove. On a first-time managed install, there's no Upgrade yet, so flagged
components wait for a later redeploy to actually clear.

Components blocked by a dependency during pre-import cleanup are retried after the import completes; failures there are non-blocking and appear as warnings.

## Artifacts

Packed solution zips are written to `solutions/ContosoSales/artifacts/` before import. These are
deployment-ready packages you can archive, inspect, or import manually if needed.

**Build once, promote many.** When you deploy without `--path`, and the solution's committed source
hasn't changed since the last time it was packed, `deploy` reuses that same zip instead of packing
again — so promoting through test → uat → prod builds the artifact once and imports the identical
bytes at every tier, as long as each promotion runs from the same machine/checkout in sequence. The
reuse check is keyed on the git commit that last touched the solution folder, so any new commit (or
`--no-cache`) forces a fresh pack.

**Every deploy reports the cache outcome.** A line prints on every non-`--path` deploy, whether the
artifact was reused or freshly packed — a miss is never silent. On a miss, the line names the reason:
no cached build yet, the source commit changed since the cached build, the current commit couldn't be
resolved, `--no-cache` was passed, the cached build's managed flag doesn't match this deploy, or the
cached manifest exists but the artifact file itself is gone. When the project has Test and/or UAT
configured, the line also gets the fuller "build once, reused across every promotion stage" framing —
projects with only Dev and Prod configured get the terse outcome line only, since they get no benefit
from the cache.

On CI (detected the same way as elsewhere in Flowline), the line still reports the real outcome — a
self-hosted or persisted-workspace runner can genuinely hit the cache, so it never claims a fresh pack
when one didn't happen — with a note appended pointing at `--path` as the right way to reuse one build
across DTAP stages that each run on a separate, ephemeral job/runner.

For CI pipelines that run each DTAP tier as a separate job on its own runner, pass the artifact
explicitly instead:

```bash
flowline deploy test
flowline deploy uat --path solutions/ContosoSales/artifacts/ContosoSales_unmanaged.zip
flowline deploy prod --path solutions/ContosoSales/artifacts/ContosoSales_unmanaged.zip
```

`--path` skips packing entirely and imports the given zip directly — its embedded managed/unmanaged
flag must match the solution's configured mode, and (since it isn't necessarily derived from your
current checkout) it also skips the git-clean and drift checks that assume it is.

**CI artifact publishing.** Once the zip that's actually being imported is resolved — freshly packed,
reused from cache, or supplied via `--path` — `deploy` surfaces it to two CI platforms automatically,
no flag required:

- **Azure Pipelines** — the zip is attached as a native build artifact, named
  `<SolutionName>-<Version>` so the version is visible at a glance in the pipeline run's Artifacts
  tab — the underlying zip's filename on disk stays unversioned, since that's what the artifact-reuse
  cache and `--path` key on. Nothing to configure.
- **GitHub Actions** — the resolved path is written to the step output
  `artifact-path-<SolutionName>` (qualified by solution name so a workflow looping `deploy` over
  several sibling solutions in one step gets one output per solution, instead of each write silently
  overwriting the last). Reference it from your own upload step:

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

Both mechanisms are best-effort — a failure to emit either one is logged as a warning, never a
deploy-blocking error, and neither depends on whether the subsequent import succeeds. Other CI
platforms (or local runs) see no change — wire your own upload against the deterministic
`solutions/<Name>/artifacts/` path.

## Options

| Option | Description |
|---|---|
| `<target>` | `prod`, `uat`, `test`, `dev`, or a direct environment URL |
| `--solution <name>` | Solution to deploy (optional when only one is configured) |
| `--path <zip>` | Import this pre-built solution zip instead of packing from source |
| `--no-delete` | Print the orphan report without executing deletions |
| `--skip-dtap-check` | Skip existence and version promotion checks |
| `--skip-solution-check` | Skip the solution checker gate |
| `--no-backup` | Skip the pre-deploy environment backup |

See [[03-Command-Reference#deploy]] for the full option reference.

## Further reading

- [Upgrade or update a solution](https://learn.microsoft.com/power-apps/maker/data-platform/update-solutions) — Microsoft's own explanation of Update vs. Upgrade, and why only Upgrade removes components.
- [Solution upgrade vs. solution import in Azure DevOps](https://rnwood.co.uk/posts/azdo-dataverse-solution-deployment-solution-upgrade-vs-solution-import/) — Rob Wood on the same plain-import-defaults-to-Update gotcha in hand-rolled pipelines, and the conditional `--stage-and-upgrade` pattern `deploy` applies automatically.
