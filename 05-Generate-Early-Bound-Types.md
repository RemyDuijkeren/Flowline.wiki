# Generate

`flowline generate` produces early-bound C# types for your solution's entities, option sets, and
Custom APIs — and puts them in `Plugins/Models/` ready to use in your plugin code.

Under the hood it calls `pac modelbuilder build`, but with automatic entity and Custom API
discovery so you don't have to maintain a manual filter list.

## When to run

- After `clone`, to get types before writing any plugin code
- When entities or Custom APIs change in Dataverse and you want updated classes
- On a new dev machine after cloning the repo — `Plugins/Models/` is not committed to source control

## Usage

```bash
flowline generate                 # single-solution project — reads solution from .flowline
flowline generate ContosoSales    # multi-solution project — specify which solution
```

## What gets generated

Output lands in `solutions/ContosoSales/Plugins/Models/`:

```text
Models/
├── Entities/          # one .cs file per entity (account.cs, contact.cs, …)
├── Messages/          # one .cs file per Custom API
├── OptionSets/        # option set enumerations
└── DataContext.cs     # OrganizationServiceContext for LINQ queries
```

Flowline queries Dataverse to discover which entities and Custom APIs belong to your solution,
then passes that list to `pac modelbuilder build` as the entity and message filter. Only what
your solution contains is generated — no noise from unrelated tables.

> **Note:** `Models/` is overwritten on each run. If you have uncommitted changes there, Flowline
> warns before proceeding. Commit or discard them first.

## Namespace

On the first run, Flowline derives the namespace from your `.csproj` assembly name and saves it
to `.flowline`. Subsequent runs reuse the saved value — no flag needed.

To override:

```bash
flowline generate --namespace Contoso.Plugins.Models
```

The new namespace is saved to `.flowline` and used for all future runs.

## Including extra tables

Your plugins often reference standard tables (`account`, `contact`) that are not part of your
solution. Add them with `--extra-tables`:

```bash
flowline generate --extra-tables account,contact,systemuser
```

The list is saved to `.flowline` and merged with your solution's own entities on every run.
Passing `--extra-tables` again replaces the saved list.

## Standalone (outside a Flowline project)

`generate` works without a `.flowline` project file. All inputs must be provided explicitly:

```bash
flowline generate ContosoSales --dev https://contoso.crm4.dynamics.com -o ./Models
```

The namespace defaults to `ContosoSales.Models`. Use `--namespace` to override.
Settings are not saved in standalone mode.

## Generators

Flowline supports multiple generators via `--generator`. The value is saved to `.flowline`.

| Flag | Backing tool | Output style | Platform |
|---|---|---|---|
| `pac` _(default)_ | `pac modelbuilder build` | Microsoft-style (lowercase filenames, `OptionSetValue`) | Cross-platform |
| `xrmcontext` | [XrmContext v4](https://www.nuget.org/packages/XrmContext) dotnet tool | Modern C# — typed enums, `ServiceContext`, PascalCase | Cross-platform |
| `xrmcontext3` | Delegate.XrmContext v3 F# exe | Same quality as `xrmcontext` but Windows-only | Windows only |

```bash
flowline generate --generator xrmcontext
```

**`xrmcontext` auth**: uses `DefaultAzureCredential`. Service principal PAC profiles work automatically — Flowline injects the credentials as environment variables. Personal account PAC profiles fall through to Azure CLI or interactive browser; run `az login` if the tool cannot authenticate.

> **Install `xrmcontext` before first use:**
> ```bash
> dotnet tool install -g XrmContext
> ```

**`xrmcontext3` auth**: uses the same username/client-id auth as before (see `--xrm-client-id`, `--username`, `--password`). Windows only. No new investment — use `xrmcontext` for new projects.

## Further reading

- [pac modelbuilder reference](https://learn.microsoft.com/power-platform/developer/cli/reference/modelbuilder) — full parameter list
- [Generate early-bound classes](https://learn.microsoft.com/power-apps/developer/data-platform/org-service/generate-early-bound-classes) — Microsoft tutorial
- [Early-bound programming](https://learn.microsoft.com/power-apps/developer/data-platform/org-service/early-bound-programming) — using generated types in plugin code
