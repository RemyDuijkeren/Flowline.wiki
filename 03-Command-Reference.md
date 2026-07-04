# Command Reference

Run commands from any directory inside your project — Flowline walks up to find `.flowline`. Cancel anytime with **Ctrl+C** (graceful) or **Ctrl+Break** (immediate, Windows). If cancelled mid-run, re-running is safe.

**Contents**

- [Global flags](#global-flags)
- [clone](#clone)
- [push](#push)
- [sync](#sync)
- [deploy](#deploy)
- [provision](#provision)
- [generate](#generate)
- [status](#status)

---

## Global flags

Available on every command:

| Flag | Description |
|---|---|
| `-h`, `--help` | Show help for the command. Works on every subcommand: `flowline push --help`, `flowline deploy --help`, etc. |
| `-v`, `--verbose` | Show detailed command output |
| `-f`, `--force` | Allow operations that are blocked by default because they risk unrecoverable data loss: skips the drift check on `deploy`, the dirty-source check on `sync`, and allows plugin assembly version downgrades. The blocks exist to protect you — only use `--force` when you know what you're losing. |
| `--no-cache` | Re-run all pre-flight checks instead of using cached results. Flowline caches tool version probes, environment info, and solution metadata (TTLs: 7 days / 12 hours / 4 hours) so commands start instantly. Use this when the cache is stale but the TTL hasn't expired yet — e.g. you just created a new solution or switched PAC auth profiles. |

---

## clone

Bootstraps an existing Dataverse solution into a new Git repo. Creates `.flowline`, unpacks the solution XML into `src/`, scaffolds the `Plugins` and `WebResources` projects, writes `AGENTS.md`, and generates the initial `DATAVERSE_CONTEXT.md`.

```bash
flowline clone ContosoSales --prod https://contoso.crm4.dynamics.com
```

| Argument / Option | Description |
|---|---|
| `<solution>` | Solution to clone |
| `--prod <url>` | Production environment URL — saved to `.flowline`. Required on first run; omit once set. |
| `--uat <url>` | UAT environment URL — saved to `.flowline` when provided. Typically set via `flowline provision uat` instead. |
| `--test <url>` | Test environment URL — saved to `.flowline` when provided. Typically set via `flowline provision test` instead. |
| `--dev <url>` | Development environment URL — saved to `.flowline` when provided. Typically set via `flowline provision dev` instead. |
| `--managed` | Also clone the managed solution (saved to `.flowline`) |

---

## push

Builds the solution and syncs plugin assemblies and web resources to DEV. Files under `WebResources/dist/` are synced.

```bash
flowline push
```

| Argument / Option | Description |
|---|---|
| `[solution]` | Solution to push (optional in project mode) |
| `-s`, `--scope <scope>` | Limit scope: `all`, `webresources`, `plugins`, or `assemblyonly`. Can be specified multiple times. |
| `-p`, `--pluginFile <path>` | Prebuilt plugin assembly (`.dll`) — for standalone use |
| `-w`, `--webresources <path>` | Web resource folder — for standalone use |
| `--dev <url>` | Dev environment URL — read from `.flowline`. Only needed to override or in standalone mode. |
| `--no-delete` | Push without deleting Dataverse assets missing from source |
| `--no-build` | Skip `dotnet build` and push the existing **Release** artifacts |
| `--no-publish` | Skip publishing web resources after sync |
| `--dry-run` | Preview changes without touching Dataverse |

**`--no-build`:** Skips the build step and pushes the artifacts already on disk — handy when you just built and tested the projects. It is strict and **Release-only**: it reads the same Release output a normal push produces (`Plugins/bin/Release/.../Plugins.dll`, `WebResources/dist/`). If those artifacts are missing, push fails with a clear message instead of pushing stale or partial output — build Release first, or drop `--no-build`. Honors `--scope`, so `--scope plugins --no-build` skips only the plugins build. In standalone mode (`--pluginFile`/`--webresources`) it has no effect, since those already skip the build.

**`--no-publish`:** Skips the `PublishXml` step that normally runs after web resources are synced. Useful in CI pipelines that push multiple solutions before publishing once at the end, or that hand publish to another tool. Applies to web resources only — plugin push has no publish step. Default behavior (publish after sync) is unchanged when the flag is omitted.

> Push refuses to run when `WebResources/dist/` is missing or empty — with or without `--no-build` — because an empty folder would delete every web resource in the solution.

Use `--scope assemblyonly` to update only the assembly bytes without touching step or Custom API registrations — useful in hot iteration loops when registrations haven't changed:

```bash
flowline push --scope assemblyonly
```

### Standalone push

`push` works outside a Flowline project — no `.flowline`, Git repo, or project structure required:

```bash
flowline push ContosoSales --pluginFile ./bin/Release/MyPlugins.dll --dev https://contoso-dev.crm4.dynamics.com
flowline push ContosoSales --webresources ./dist --dev https://contoso-dev.crm4.dynamics.com
flowline push ContosoSales --pluginFile ./bin/Release/MyPlugins.dll --webresources ./dist --dev https://contoso-dev.crm4.dynamics.com
```

Standalone rules:
- `--pluginFile` must point to an already-built assembly.
- `--webresources` points at the folder whose files should be synced.
- If `.flowline` exists in the current folder, standalone mode stops — project mode and standalone mode cannot be mixed.
- The target solution must be unmanaged.

---

## sync

Pulls the current solution state from DEV and unpacks it into the repo. Run this after making changes in the maker portal to capture them in source control.

Full guide: [[07-Sync]]

```bash
flowline sync
```

| Argument / Option | Description |
|---|---|
| `[solution]` | Solution to sync (optional in project mode) |
| `--dev <url>` | Dev environment URL — read from `.flowline`. Only needed to override. |
| `--managed` | Export and unpack the managed solution in addition to unmanaged |
| `--bump <component>` | Version component to increment: `patch`, `minor`, `major`, or `none` to skip bumping (default: `patch`) |
| `--no-build` | Skip the `dotnet build` validation step |

**`--no-build`:** Skips the post-sync build that validates the synced source compiles cleanly. Useful when iterating quickly and you know the build is clean, or when running sync in a CI step that handles build separately.

By default, Flowline syncs only the **unmanaged** solution.
Pass `--managed` once to also export the managed package; the flag is saved to `.flowline` so all
subsequent syncs include it automatically. Pass `--managed false` to revert.

> [!WARNING]
> You need `--managed` if you intend to deploy to other environments (test, UAT, prod) as a managed solution.

---

## deploy

Packs the solution from the repo and imports it into the target environment.

Full guide: [[08-Deploy]]

```bash
flowline deploy test
flowline deploy prod
flowline deploy https://contoso-uat.crm4.dynamics.com
```

| Argument / Option | Description |
|---|---|
| `<target>` | Target environment: `prod`, `uat`, `test`, `dev`, or a URL |
| `--solution <name>` | Solution to deploy |
| `--managed` | Deploy the managed package instead of unmanaged |
| `--skip-dtap-check` | Skip DTAP promotion checks (existence and version) |
| `--skip-solution-check` | Skip the solution checker gate |
| `--no-backup` | Skip the pre-deploy environment backup |
| `--no-delete` | Report orphan components without deleting them |

By default, `deploy` imports the **unmanaged** solution. Pass `--managed` to deploy the managed
package — required when the target environment should not allow direct customization. Once set in
`.flowline` via `flowline sync --managed`, `deploy` picks it up automatically. Pass `--managed false` to revert.

Flowline blocks if there are local uncommitted changes (exits `12`). If local changes haven't been synced to DEV, deploy exits `15` — run `sync` first or pass `--force` to skip the check.

### DTAP gate

When your `.flowline` config defines multiple environment URLs, `deploy` enforces promotion order before packing:

- **Dev is blocked entirely.** Use `sync` to push changes to a development environment.
- **Existence check.** The solution must already exist in the nearest configured predecessor (UAT before Prod, Test before UAT, Dev before Test). If it doesn't, deploy blocks.
- **Version check.** The predecessor's installed version must be ≥ the local version. If it isn't, deploy blocks with both version numbers shown.

Use `--skip-dtap-check` to bypass the existence and version checks (not the Dev block). A dim notice prints when the gate is skipped, identifying which predecessor was bypassed.

### Solution checker gate

After packing, `deploy` runs `pac solution check` against the packed solution and blocks the deploy if any **Critical**-severity finding is reported — before any orphan-cleanup deletion or the import itself. High/Medium/Low/Informational findings are reported but non-blocking.

Use `--skip-solution-check` to bypass the gate entirely.

### Pre-deploy backup

After the solution checker gate passes, `deploy` takes a manual, on-demand backup of the target environment via `pac admin backup` before any pre-import Dataverse mutation. A backup failure aborts the deploy — there's no destructive step without a fresh backup behind it. This runs for every deploy target (test/uat/prod/URL), not just Prod.

Use `--no-backup` to bypass the backup entirely — useful for environments that are too slow, unnecessary, or about to be reset anyway.

### Orphan cleanup

Unmanaged solution imports are additive — Dataverse never removes deleted components. `deploy` automatically cleans up orphans before and after each import.

**Pre-import:** After packing, the solution checker gate, and the pre-deploy backup, Flowline queries `solutioncomponent` on the target, diffs against the local `Solution.xml` `<RootComponents>`, and removes anything that no longer belongs:

- **AUTO components** (plugin assemblies, types, steps, step images, custom APIs, web resources, workflows) are either deleted (if solo) or removed from the solution (if shared with another solution).
- **MANUAL components** (tables, columns, forms, views, roles, etc.) are listed in the report but never touched — remove them via the maker portal.

Deletion order: step images → steps → types → assemblies → custom APIs → web resources → workflows (deactivated first).

**Post-import:** Components blocked by dependencies during pre-import are retried after the import completes. Post-import failures are non-blocking — they appear as warnings and do not affect the deploy result.

**`--no-delete`:** Prints the orphan report without executing any deletions or removes. The summary line reads *"N would be deleted, N would be removed from solution, N manual. (--no-delete active)"*.

---

## provision

Provisions a DEV or TEST environment by copying from production. Use once when setting up a new environment or refreshing an existing one.

```bash
flowline provision dev --prod https://contoso.crm4.dynamics.com
flowline provision test --prod https://contoso.crm4.dynamics.com
```

| Argument / Option | Description |
|---|---|
| `[role]` | Target role: `dev`, `test`, or `uat` (default: `dev`) |
| `--prod <url>` | Production environment URL to copy from — read from `.flowline`. Only needed to override. |
| `--copy <type>` | Copy type: `minimal` (no data) or `full` (with data) |
| `--suffix <text>` | Target URL suffix (default: role name) |
| `--allow-overwrite` | Overwrite an existing target environment |

---

## generate

Generates early-bound C# entity types via `pac modelbuilder build` with opinionated defaults. Output lands in `Plugins/Models/` — no separate assembly, no ILMerge. Running `generate` again fully replaces the folder.

Full guide: [[05-Generate-Early-Bound-Types]]

```bash
# First run — namespace derived from Plugins.csproj, saved to .flowline
flowline generate

# Subsequent runs pick up namespace and extra tables from .flowline
flowline generate

# Override namespace
flowline generate --namespace Contoso.Plugins.Models

# Include extra tables not in the solution
flowline generate --extra-tables account,contact
```

| Argument / Option | Description |
|---|---|
| `[solution]` | Solution to generate types for (optional in project mode) |
| `--namespace <ns>` | Model namespace — saved to `.flowline` for future runs |
| `--extra-tables <tables>` | Comma-separated extra tables to include |
| `--dev <url>` | Dev environment URL — read from `.flowline`. Only needed to override or in standalone mode. |
| `-o`, `--output <path>` | Output folder (required outside a Flowline project) |
| `--generator {pac\|xrmcontext3\|xrmcontext}` | Generator to use — `pac` (default) uses `pac modelbuilder build`; `xrmcontext3` uses [Delegate.XrmContext](https://github.com/delegateas/XrmContext) v3 F# exe (Windows only, bridge); `xrmcontext` uses [XrmContext](https://www.nuget.org/packages/XrmContext) v4 dotnet tool (cross-platform). Saved to `.flowline`. |

### Standalone generate

Use outside a Flowline project by supplying `-o`, `--dev`, and the solution name:

```bash
flowline generate ContosoSales --dev https://contoso.crm4.dynamics.com --namespace Contoso.Plugins.Models -o ./src/Models
```

---

## status

Shows environment info, Flowline version, .NET SDK, PAC CLI, and Git versions, plus authentication status.

```bash
flowline status
```

The output looks like this:
```
╭─╴╷  ╭─╮╷ ╷╷  ╷╭╮╷╭─╴
├╴ │  │ ││╷││  ││╰┤├╴
╵  ╰─╴╰─╯╰┴╯╰─╴╵╵ ╵╰─╴
Flowline CLI v0.7.1.0 (NT 10.0.26200.0, CLR:10.0.9, 64-bit)
.NET SDK version: 10.0.301
Power Platform CLI version: 2.8.1+ga4eb71c (.NET 10.0.9)
Git version: 2.54.0.windows.1

Configuration
  Dev: https://contoso-dev.crm4.dynamics.com/
    ✓ remy@contoso.com
  Test: https://contoso-test.crm4.dynamics.com/
    ✓ remy@contoso.com
  UAT: Not configured
  Prod: https://contoso.crm4.dynamics.com/
    ✓ remy@contoso.com

┌────────┬──────────┬─────────┬────────┬─────┬─────────┐
│ Local  │ Solution │ Dev     │ Test   │ UAT │ Prod    │
├────────┼──────────┼─────────┼────────┼─────┼─────────┤
│ 1.2.12 │ Cr07982  │ 1.2.12  │ 1.1.03 │ —   │ 1.0.0.0 │
└────────┴──────────┴─────────┴────────┴─────┴─────────┘
```

The environment/solution matrix renders as a grid: one row per solution, columns ordered Local (the version on disk), Solution name, then the configured environments left to right in DTAP promotion order (Dev, Test, UAT, Prod). A cell shows a dash (`—`) when the solution isn't deployed there yet or hasn't been cloned locally, and a `✗` when an environment is configured but authentication to it failed. Environments with no URL configured (like UAT above) don't get a column at all. When no solutions are configured, the grid is replaced with a `No solutions configured.` note.