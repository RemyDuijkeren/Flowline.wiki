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
synced to DEV yet (exit code 15 — run `flowline sync` first, or pass `--force` to skip the check).

## Managed vs unmanaged

By default, `deploy` imports the **unmanaged** solution. Pass `--managed` to deploy the managed
package instead:

```bash
flowline deploy prod --managed
```

Once `--managed` is saved to `.flowline` via `flowline sync --managed`, `deploy` picks it up
automatically — no flag needed on subsequent runs. To revert, pass `--managed false`.

> **Managed** deployment prevents customizers in the target environment from making unsupported
> changes directly. Use it for UAT and production environments where you want strict control.
> **Unmanaged** gives full flexibility — appropriate when the target environment is also used for
> development, or when you prefer a single-environment setup.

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

After packing, `deploy` runs `pac solution check` against the packed solution and blocks the deploy if any **Critical**-severity finding is reported — before any orphan-cleanup deletion or the import itself. High/Medium/Low/Informational findings are reported but non-blocking.

```bash
flowline deploy prod --skip-solution-check   # bypass the solution checker gate
```

## Pre-deploy backup

After the solution checker gate passes, `deploy` takes a manual, on-demand backup of the target environment via `pac admin backup` before any pre-import Dataverse mutation. A backup failure aborts the deploy — there's no destructive step without a fresh backup behind it. This runs for every deploy target, not just Prod.

```bash
flowline deploy prod --no-backup   # bypass the pre-deploy backup
```

## Orphan cleanup

Unmanaged imports are additive — Dataverse never removes deleted components on import. `deploy`
handles this automatically:

**Before import**, Flowline diffs the target environment against the local `Solution.xml` and
removes components that no longer belong:

- **AUTO components** (plugin assemblies, steps, web resources, custom APIs, workflows) — deleted if solo, or removed from the solution if shared.
- **MANUAL components** (tables, columns, forms, views, roles, connection references, bots) — listed in the report but never touched. Remove them via the Maker Portal.

Every orphan is also classified into one of three risk tiers; the AUTO-component report groups its
entries under these headers (MANUAL components are listed flat, without a tier header, but still carry
the same classification):

- **Prio1 — blocks deployment**: only plugin assemblies/types/steps/step images while `--no-delete` is active.
- **Prio2 — still running deleted logic**: an activated workflow, an enabled plugin step (or a plugin type with one), a custom API (still callable until deleted), a connection reference (still usable by anything holding its name), or a published bot.
- **Prio3 — safe to clean up**: everything else — deactivated workflows, disabled steps, web resources, roles, entities/attributes, and unpublished bots.

**After import**, any components blocked by dependencies during pre-import are retried. Post-import
failures are non-blocking — they appear as warnings.

```bash
flowline deploy test --no-delete   # print the orphan report without deleting anything
```

## Artifacts

Packed solution zips are written to `solutions/ContosoSales/artifacts/` before import. These are
deployment-ready packages you can archive, inspect, or import manually if needed.

## Options

| Option | Description |
|---|---|
| `<target>` | `prod`, `uat`, `test`, `dev`, or a direct environment URL |
| `--solution <name>` | Solution to deploy (optional when only one is configured) |
| `--managed` | Deploy the managed package instead of unmanaged |
| `--no-delete` | Print the orphan report without executing deletions |
| `--skip-dtap-check` | Skip existence and version promotion checks |
| `--skip-solution-check` | Skip the solution checker gate |
| `--no-backup` | Skip the pre-deploy environment backup |

See [[03-Command-Reference#deploy]] for the full option reference.
