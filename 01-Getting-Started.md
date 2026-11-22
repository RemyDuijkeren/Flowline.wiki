# Getting Started

Flowline runs on Windows, Mac, and Linux. Mac isn't officially tested yet.

## Prerequisites

- [.NET SDK](https://dot.net) 10 or later
- [Git](https://git-scm.com)
- [PAC CLI](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction): `dotnet tool install --global Microsoft.PowerApps.CLI.Tool`

> [!WARNING]
> Don't install PAC CLI using winget on Windows, that will install an old version.

## Install Flowline

```bash
dotnet tool install --global Flowline
```

## Update Flowline

```bash
dotnet tool update --global Flowline
```

At a terminal, Flowline tells you when a newer release is out, at most once a day.

## Authenticate

Authenticate PAC CLI against your Dataverse environment before using Flowline:

```bash
pac auth create --environment https://your-org.crm4.dynamics.com
```

Flowline reuses the PAC CLI token cache, so you don't authenticate twice. See [[03-Authentication]] for multi-environment setup and CI/CD service principal auth.

---

## Existing solution workflow

Use this when a solution already exists in Dataverse and you want to bring it under source control.

```bash
# Create a Git repo
mkdir contoso-flowline
cd contoso-flowline
git init

# One-time: bootstrap the solution into the repo
flowline clone ContosoSales --env https://contoso.crm4.dynamics.com

# Create dev environment by copying from prod environment (skip if you already have one — pass its
# URL to clone or push via --env instead)
flowline provision dev # create https://contoso-dev.crm4.dynamics.com

# Daily dev loop
flowline push          # push code assets to DEV
flowline pull          # pull Dataverse changes back to source
git commit -m "feat: add validation"

# Promote
flowline diff v1.2.0   # what changed since the last release
flowline deploy test
flowline deploy prod
```

`clone` creates the full project structure, unpacks the solution XML per component, scaffolds the `Plugins` and `WebResources` projects, writes `AGENTS.md` and `CLAUDE.md`, and generates the initial `DATAVERSE_CONTEXT.md`.

`provision` copies prod into a new sandbox and saves its URL to `.flowline`. See [[04-Command-Reference#provision]] for the `--copy` and `--suffix` options.

## Greenfield workflow

For a new solution, use `init` instead of `clone`. It creates the publisher (or reuses the one with that
prefix) and an empty unmanaged solution in DEV, then scaffolds the repo the same way `clone` does.

```bash
# Create a publisher (or reuse one) + empty unmanaged solution in DEV, then scaffold the repo
flowline init ContosoSales --env https://contoso-dev.crm4.dynamics.com --publisher-prefix cs
```

Interactive mode is available for `init` and `clone`. Omit the solution name or the environment URL and Flowline prompts for it.

---

## Project structure

```text
.flowline                                 # environment URLs and solution config
ContosoSales.slnx                         # an existing .sln is kept and used as-is
docs/
└── DATAVERSE_CONTEXT.md                  # schema snapshot for AI agents (auto-generated)
Solution/                                 # PAC-managed — do not edit manually
├── ContosoSales.cdsproj
└── src/                                  # unpacked solution XML
Plugins/                                  # plugin assembly project
├── ContosoSales.Plugins.csproj
└── Models/                               # early-bound C# types (flowline generate)
WebResources/                             # web resource files
├── ContosoSales.WebResources.csproj
└── dist/                                 # synced to Dataverse by push
artifacts/                                # solution zips (written by pack and deploy)
```

**This tree is what `clone` writes, not what Flowline requires.** Every command after `clone` finds
these three projects by reading the Solution file `ContosoSales.slnx`. Move a project somewhere else
(like `src/`), update the solution file in your IDE, and everything keeps working. The Solution file
is the config for project locations.

`.flowline` holds your environment URLs and solution settings. See [[02-Project-Configuration]] for what's in it and how to change it.

---

## Provisioning a DEV or TEST environment

`provision` creates a sandbox by copying Production, and saves its URL to `.flowline`:

```bash
flowline provision dev --env https://contoso.crm4.dynamics.com
flowline provision test --env https://contoso.crm4.dynamics.com

# reset DEV to a fresh copy of prod (overwrites it; --force skips the confirmation)
flowline provision dev --force overwrite
```
