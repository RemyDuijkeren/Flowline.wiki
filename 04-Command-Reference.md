# Command Reference

Run commands from any directory inside your project; Flowline walks up to find `.flowline` (see [[02-Project-Configuration]]).

---

## Global flags

Available on every command:

| Flag | Description |
|---|---|
| `-h`, `--help` | Show help for the command |
| `-v`, `--verbose` | Show detailed command output |

Three more flags appear only on commands that talk to Dataverse (`clone`, `init`, `push`, `pull`, `deploy`, `provision`, `generate`, `drift`, `settings`):

| Flag | Description |
|---|---|
| `--no-cache` | Re-run all pre-flight checks instead of using cached results. Use it when the cache is stale, after creating a solution or switching PAC auth profiles. |
| `-f`, `--force <specifier>` | Approve a specific hazard by name; repeatable (`--force x --force y`). `config` approves a `.flowline` config overwrite. Each command's section lists the hazards it gates. |
| `-a`, `--auto-select-auth-profile` | Automatically switch PAC CLI's active auth profile to match the one Flowline resolved, without asking. The switch is not restored afterward. See [[03-Authentication#keeping-pac-clis-active-profile-in-sync]]. |

Telemetry is controlled per machine, not per run: see [[13-Telemetry]].

`-e`, `--env <role\|url>` appears on `clone`, `init`, `push`, `pull`, `generate`, and `provision`. On `provision` it names the Production environment to copy from, defaulting to `prod`. `deploy`, `drift`, and every `settings` operation take the target as a positional argument instead.

---

## clone

Bootstraps an existing Dataverse solution into a new Git repo. Creates `.flowline`, unpacks the solution XML into `Solution/src/`, scaffolds the `Plugins` and `WebResources` projects, creates the solution file (`*.slnx`) and wires them up, writes `AGENTS.md` and `CLAUDE.md`, and generates the initial `DATAVERSE_CONTEXT.md`.

```bash
flowline clone ContosoSales --env https://contoso.crm4.dynamics.com
```

**Interactive mode:** run `clone` with no `[solution-name]` and no environment configured, and it prompts: first a tenant-wide environment picker, then that environment's **unmanaged** solutions. Picking one confirms the `.flowline` role to save it under, defaulting to DEV. Pass a solution name and `--env` and clone runs without prompting.

With several environments already configured and no `--env`, clone asks which one to clone from interactively, or fails non-interactively naming `--env`.

Clone adopts a solution that already exists in Dataverse. To create one, use [`init`](#init).

| Argument / Option | Description |
|---|---|
| `[solution-name]` | Solution to clone. Omit to pick one interactively |
| `-e`, `--env <role\|url>` | Environment to clone from: `dev`, `test`, `uat`, `prod`, or a URL, usually PROD, the default source of truth. Omit to use an already-configured environment. A URL not yet in `.flowline` is saved under the role Flowline infers from it (or the role you pick, interactively) |
| `--managed [true\|false]` | Also clone the managed solution. `--managed` alone means true; `--managed false` turns it off. Omit it to keep the saved value; a new solution starts at false. Saved to `.flowline` |

Every `--env` URL you pass is saved to `.flowline` under its role, regardless of which environment the solution actually gets cloned from. So you can use `clone` to register any environment, not just the source. Re-run it later with just `--env <url>` for a new one (e.g. `flowline clone ContosoSales --env https://contoso-uat.crm4.dynamics.com`) to add it without repeating the rest of the setup.

**Clone source:** the environment named by `--env`, or the only configured one when `--env` is omitted. The solution there must be **unmanaged**; clone fails naming the environment when it holds only a managed copy.

**What it scaffolds:** `Solution/ContosoSales.cdsproj` plus `Solution/src/`, `Plugins/ContosoSales.Plugins.csproj`, and `WebResources/ContosoSales.WebResources.csproj`. Folders are the same in every Flowline repo; the project files are named after your solution, so the built assembly is `ContosoSales.Plugins.dll`.

**Safe to re-run:** anything already present (solution file, `Plugins`/`WebResources` projects, `AGENTS.md`, `CLAUDE.md`) is left alone. Remove the part you want to recreate and re-run clone. `.flowline` is re-saved with any new URLs merged in, and `DATAVERSE_CONTEXT.md` is regenerated from the current solution state.

> [!WARNING]
> Switching an already-cloned project to `--managed` re-syncs `Solution/src/` from Dataverse, overwriting it. Commit local edits there first.

---

## init

Creates a new publisher (or reuses an existing one) and an empty **unmanaged** solution in a DEV environment, then runs the same scaffold `clone` does: `.flowline`, `Solution/<name>.cdsproj` + `Solution/src/`, `Plugins`/`WebResources` projects, `AGENTS.md`/`CLAUDE.md`, and the initial `DATAVERSE_CONTEXT.md`. Use it for a greenfield solution; use [`clone`](#clone) for one that already exists.

```bash
flowline init ContosoSales --env https://contoso-dev.crm4.dynamics.com --publisher-prefix cs
```

| Argument / Option | Description |
|---|---|
| `[solution-name]` | Solution **unique name**. `[A-Za-z0-9_]` only, starts with a letter or underscore, at most 65 characters, and not a C# keyword (it becomes the plugin namespace). |
| `-e`, `--env <role\|url>` | Target DEV environment: `dev` (default), the saved DEV URL, or a DEV environment URL. Omit for a tenant-wide picker listing the Sandbox and Developer environments in your tenant. |
| `--display-name <text>` | Solution friendly name, at most 256 characters. Defaults to a humanized form of `<solution-name>` (`DWE_Base` → `DWE Base`). |
| `--publisher-prefix <prefix>` | Reuses the existing publisher whose customization prefix matches, or creates one. 2 to 8 alphanumeric characters, starts with a letter, and must not start with `mscrm` (reserved by Dataverse). |
| `--publisher-name <text>` | Friendly name for a **newly created** publisher. Defaults to the prefix. Ignored when the prefix matches an existing publisher. |

Omit `[solution-name]`, `--env`, or `--publisher-prefix` in an interactive session and Flowline prompts for each in turn; with no TTY it fails naming the missing one.

**DEV-only.** `init` runs against **Sandbox and Developer environments only**. Need one first? Run `flowline provision dev --env <prod-url>`, or create one in the Power Platform admin center, then re-run `init`.

---

## push

Builds the solution and syncs plugin assemblies and web resources to DEV. Files under `WebResources/dist/` are synced.

```bash
flowline push                  # every target the project has
flowline push plugins          # plugin assemblies, steps and Custom APIs only
flowline push webresources     # web resources and Form Event Handlers only (alias: wr)
```

Bare `push` pushes every target the project has and skips one the project doesn't have. A named target the project doesn't have is an error.

Every form of `push` takes these options, before or after the target name:

| Option | Description |
|---|---|
| `-n`, `--solution-name <name>` | Solution to push. Required outside a Flowline project; optional in project mode, where a passed value is validated against the configured solution (error on mismatch) |
| `-e`, `--env <role\|url>` | Target DEV environment: `dev` (default), the saved DEV URL, or a DEV environment URL. Only needed to override, or in standalone mode. |
| `--no-delete` | Push without deleting Dataverse assets missing from source |
| `--no-build` | Skip `dotnet build` and push the existing **Release** artifacts. Every plugin project needs Release output, and a plugin **package** must have been repacked, not only recompiled. No effect in standalone mode. |
| `--dry-run` | Preview changes without touching Dataverse |
| `-f`, `--force <specifier>` | Approves `delete-orphans` (delete an orphaned assembly/step, or the plugin package that owns it when the package owns nothing else; see [What push deletes](05-Push-Plugins-and-Custom-APIs#what-push-deletes-with-several-projects)), `recreate-assembly` (delete-and-recreate an assembly whose identity changed), `delete-form-handlers` (remove an unrecognized [Form Event Handler](06-Push-WebResources#form-event-registration)), or `config`. `push plugins` takes only the plugin values and `push webresources` only `delete-form-handlers`; bare `push` takes them all. See [Global flags](#global-flags) |

`push plugins` adds:

| Option | Description |
|---|---|
| `-p`, `--path <path>` | Prebuilt plugin assembly (`.dll`) or plugin package (`.nupkg`), for standalone use |
| `--assembly-only` | Updates only the assembly bytes, skipping step/Custom API registration. Useful for fast iteration when registrations haven't changed. |

`push webresources` adds:

| Option | Description |
|---|---|
| `-p`, `--path <path>` | Web resource folder, for standalone use |
| `--no-publish` | Skip publishing web resources and Form Event Handlers after the push. Useful when pushing several solutions and publishing once at the end. The last push without the flag, or a `pac solution publish`, publishes them. |

**Plugin packaging:** push supports both the classic `.dll` and NuGet plugin packages (`.nupkg`), auto-detected from the build output. Override via `.flowline`'s `PluginPackageMode` key (`Auto`/`Nupkg`/`Dll`).

Full guide: [[05-Push-Plugins-and-Custom-APIs]] · [[06-Push-WebResources]]

### Standalone push

`push plugins` and `push webresources` work outside a Flowline project, with no `.flowline`, Git repo, or project structure. See
[[02-Project-Configuration#project-mode-and-standalone-mode]] for how the two modes compare.

```bash
flowline push plugins --path ./bin/Release/MyPlugins.dll --solution-name ContosoSales --env https://contoso-dev.crm4.dynamics.com
flowline push webresources --path ./dist --solution-name ContosoSales --env https://contoso-dev.crm4.dynamics.com
```

Standalone rules:
- One target per call: push plugins and web resources with two commands.
- `--env` is optional: without it, the target is the environment of your currently active resource-specific PAC auth profile. A universal profile carries no environment URL, so pass `--env` when one is active.
- `push plugins --path` must point to an already-built assembly (`.dll`) or plugin package (`.nupkg`).
- `push webresources --path` points at the folder whose files should be synced.
- Anywhere under a `.flowline` is project mode, so `--path` can't be used there.
- The target solution must be unmanaged.

---

## pull

Pulls the current solution state from DEV and unpacks it into the repo. Run this after making changes in the maker portal to capture them in source control.

Full guide: [[07-Pull]]

```bash
flowline pull
```

| Argument / Option | Description |
|---|---|
| `-e`, `--env <role\|url>` | Target DEV environment: `dev` (default), the saved DEV URL, or a DEV environment URL. Only needed to override. |
| `--managed [true\|false]` | Export and unpack the managed solution in addition to unmanaged. `--managed` alone means true; `--managed false` turns it off. Omit it to keep the saved value; a new solution starts at false. Saved to `.flowline` |
| `--bump <component>` | Version component to increment: `patch`, `minor`, `major`, or `none` to skip bumping (default: `patch`) |
| `--no-build` | Skip the `dotnet build` validation step after pulling |
| `--tidy-connrefs` | Merge duplicate connection references, remove unused ones and rename default names in DEV before the export. At a terminal it asks first; unattended it only merges and removes what's safe. |
| `-f`, `--force <specifier>` | Approves `dirty` (overwrite uncommitted local `Solution/src/` changes) or `config`. See [Global flags](#global-flags) |

By default, Flowline pulls only the **unmanaged** solution.
Pass `--managed` once to also export the managed package; the flag is saved to `.flowline` so all
subsequent pulls include it automatically. Pass `--managed false` to revert.

> [!WARNING]
> You need `--managed` if you intend to deploy to other environments (test, UAT, prod) as a managed solution.

Every pull warns when the solution's connection references in DEV have duplicates, unused references
or default names. `--tidy-connrefs` cleans them up; see [[07-Pull#connection-references]].

---

## pack

Packs the committed solution into a versioned zip without connecting to a target environment. Use it in
CI to build the artifact once, attach it to a release or hand it to a customer, and import that same
file later with `deploy --path`.

```bash
flowline pack
flowline pack --output ./drop
flowline pack --binaries-from-build --no-build
```

| Option | Description |
|---|---|
| `-o`, `--output <dir>` | Folder to write the zip to. Default: `artifacts/` next to the solution |
| `--skip-solution-check` | Skip the solution checker gate |
| `--binaries-from-build` | Pack plugin and web resource binaries from a fresh build instead of the committed copies. See [[08-Deploy#keeping-binaries-out-of-git]] |
| `--no-build` | With `--binaries-from-build`: use the existing Release output instead of building |
| `--unmanaged` | This run only: pack the unmanaged zip from a managed project, for example for a partner's DEV. Not saved to `.flowline`. Inside this project, `deploy --path` refuses that zip, since the project imports managed |
| `-f`, `--force <specifier>` | Approves `drift` (pack even though local build output differs from the committed binaries), `dirty` (pack uncommitted changes, to check that work packs before you commit it) |

What pack does:

1. **Refuses uncommitted changes** in `Solution/` and the plugin and web resource projects, so every
   zip matches a commit. With `--binaries-from-build` the whole repository has to be clean. *(`--force
   dirty` packs what `git add -A` would commit instead, and warns that the zip matches no commit)*
2. **Checks the committed plugin and web resource binaries** against your local build output, so the
   zip doesn't ship an older build than the one you tested. *(`--force drift`)* With
   `--binaries-from-build` it builds instead and packs that output. *(`--no-build` uses the existing
   Release output)*
3. **Packs what's committed**, not every file on disk, into `<Solution>_<version>_managed.zip` (or
   `_unmanaged.zip`), managed or unmanaged as `.flowline` sets, with the version from `Solution.xml`.
4. **Runs the solution checker** and fails on Critical findings. It needs a PAC login but no target
   environment. *(`--skip-solution-check`)*
5. **Hands the zip to the pipeline** on Azure Pipelines and GitHub Actions, the same way `deploy` does;
   see [[08-Deploy#artifacts]].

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
| `<target>` | Target environment: `prod`, `uat`, `test`, or a URL |
| `--path <zip>` | Import this pre-built solution zip instead of packing from source. Outside a Flowline project this also selects [standalone mode](#standalone-deploy-and-drift) |
| `--skip-dtap-check` | Skip DTAP promotion checks (existence and version) |
| `--skip-component-check` | Skip the missing-component gate that checks the target before importing |
| `--skip-solution-check` | Skip the solution checker gate |
| `--no-backup` | Skip the pre-deploy environment backup |
| `--no-delete` | Report orphan components without deleting them |
| `--settings-file <path>` | Import with this settings file, then apply it. See [[08-Deploy#applying-settings-after-a-deploy]] |
| `--binaries-from-build` | Pack plugin and web resource binaries from a fresh build instead of the committed copies. See [[08-Deploy#keeping-binaries-out-of-git]] |
| `--no-build` | With `--binaries-from-build`: use the existing Release output instead of building |
| `-f`, `--force <specifier>` | Approves `drift` (skip drift validation for local-only or plugin-size-mismatch changes), `first-import` (skip the first-import confirmation) or `delete-orphans` (delete orphaned components that `deploy` otherwise only reports). `config` is not one of `deploy`'s values; see [Global flags](#global-flags) |

`deploy` has no `dev` target. Use `push` for DEV.

A role target must point at the right kind of environment: `prod` at a Production environment, `test`
and `uat` at a sandbox. Otherwise `deploy` exits `15` before importing. Pass the URL instead to
deploy to an environment that's typed otherwise on purpose.

By default, `deploy` imports the **unmanaged** solution. Managed/unmanaged mode is configured via
`clone --managed`/`pull --managed`, not a `deploy` flag. `deploy` enforces promotion order (DTAP
gate), confirms before a solution's first import to a target, stops a managed upgrade while the target
still holds a staged one, checks the target for components the
solution needs and it lacks, runs the solution checker, takes a pre-deploy backup, and cleans up
orphaned components. See [[08-Deploy]].

Without `--path`, `deploy` packs the committed solution fresh on every run, with the same checks as
[`pack`](#pack) and before it contacts the target. To build once and promote
the same zip through test, uat and prod, run [`pack`](#pack) and pass its zip to `deploy --path`. See
[[08-Deploy#artifacts]].

`deploy` registers any plugin assembly from an imported plugin package that's missing in the target. See
[[08-Deploy#package-assembly-check]]. It exits `21` if one is still unregistered after the import, and
`19` if a package couldn't be inspected.

### Standalone deploy and drift

`deploy` and `drift` also run outside a Flowline project, against a solution zip packed elsewhere:

```bash
flowline deploy https://contoso-uat.crm4.dynamics.com --path ./ContosoSales_1_0_0_0.zip
flowline drift  https://contoso-uat.crm4.dynamics.com --path ./ContosoSales_1_0_0_0.zip
```

Use it in a CI job that has only the build artifact: no `.flowline`, no Git repo, no checkout.

Standalone rules:
- It applies when `--path` is set **and** you're not under a `.flowline`.
- The solution unique name and managed flag come from `solution.xml` inside the zip, never from
  config.
- There's no DTAP gate, since there's no config to order the environments by.
- Give the target as a full URL. A role keyword like `prod` has no config to resolve it against and
  is rejected.
- Every other flag works as in project mode. Orphans show as unresolved, since there's no Git history
  to check them against.
- `deploy` says it's running standalone in the line that names the zip.

---

## provision

Provisions a DEV, TEST, or UAT environment by copying an entire Dataverse environment from production. This is a full environment copy, not a solution clone. If the target doesn't exist yet, provision creates it first, then copies prod into it.

A copy commonly takes tens of minutes, with a 60-minute limit. Use it to set up a new environment, or to reset an existing one to a clean copy of prod.

```bash
flowline provision dev --env https://contoso.crm4.dynamics.com
flowline provision test --env https://contoso.crm4.dynamics.com
flowline provision uat --env https://contoso.crm4.dynamics.com
```

| Argument / Option | Description |
|---|---|
| `[role]` | Target role: `dev`, `test`, or `uat` (default: `dev`) |
| `-e`, `--env <role\|url>` | Production environment to copy from: `prod` (default, read from `.flowline`) or a URL. Only needed to override. A new URL is saved to `.flowline` as the Production environment once confirmed Production; a non-Production URL or a `dev`/`test`/`uat` keyword is refused. |
| `--copy <type>` | Copy type: `minimal` (no data) or `full` (with data). Default: `minimal` for `dev`, `full` for `test` and `uat`. |
| `--suffix <text>` | Target URL/display-name suffix (default: role name, e.g. `Dev`/`Test`/`UAT`) |
| `-f`, `--force <specifier>` | Approves `overwrite` (overwrite an existing target environment) or `config`. See [Global flags](#global-flags) |

An existing target environment is left untouched by default: interactively, provision asks to confirm the overwrite; non-interactively it fails (exit `17`) naming `--force overwrite`.

The resulting environment URL is saved to `.flowline`, same as `--env` on `clone`.

---

## generate

Generates early-bound C# entity types via `pac modelbuilder build` with opinionated defaults. Output lands in `Plugins/Models/`, with no separate assembly and no ILMerge. Running `generate` again fully replaces the folder.

Full guide: [[11-Generate-Early-Bound-Types]]

```bash
flowline generate
flowline generate --namespace Contoso.Plugins.Models --extra-tables account,contact
```

| Argument / Option | Description |
|---|---|
| `-n`, `--solution-name <name>` | Solution to generate types for. Required outside a Flowline project; optional in project mode, where a passed value is validated against the configured solution (error on mismatch) |
| `--namespace <ns>` | Model namespace, saved to `.flowline` for future runs |
| `--extra-tables <tables>` | Comma-separated extra tables to include that are not in the solution |
| `-e`, `--env <role\|url>` | Target environment: `dev` (default), `test`, `uat`, `prod`, or a URL. Only needed to override, or in standalone mode to target an environment other than your active PAC auth profile's. |
| `-o`, `--output <path>` | Output folder (required outside a Flowline project) |
| `--generator {pac\|xrmcontext3\|xrmcontext\|ebg}` | Generator to use. `pac` (default) uses `pac modelbuilder build`; `xrmcontext3` uses [Delegate.XrmContext](https://github.com/delegateas/XrmContext) v3 F# exe (Windows only, bridge); `xrmcontext` uses [XrmContext](https://www.nuget.org/packages/XrmContext) v4 dotnet tool (cross-platform, preview: not released yet); `ebg` runs [Early Bound Generator V2](https://github.com/daryllabar/DLaB.Xrm.XrmToolBoxTools) in-process, with no PAC CLI call and no second sign-in. Saved to `.flowline`. |

### Standalone generate

Use outside a Flowline project by supplying `-o` and the solution name:

```bash
flowline generate --solution-name ContosoSales --namespace Contoso.Plugins.Models -o ./src/Models
flowline generate --solution-name ContosoSales --env https://contoso.crm4.dynamics.com --namespace Contoso.Plugins.Models -o ./src/Models
```

Without `--env`, the target is the environment of your currently active resource-specific PAC auth profile. A universal profile carries no environment URL, so pass `--env` when one is active. An explicit `--env` always wins.

---

## drift

Shows what a `deploy` to the target would delete as orphans: components present in the environment but not in your committed source. Read-only.

```bash
flowline drift prod
flowline drift dev
flowline drift test
flowline drift https://contoso-test.crm4.dynamics.com/
```

| Argument / Option | Description |
|---|---|
| `<target>` | Environment to compare against: `prod`, `uat`, `test`, `dev`, or a URL |
| `--path <zip>` | Compare this pre-built solution zip against the target instead of your checkout. Outside a Flowline project this also selects [standalone mode](#standalone-deploy-and-drift) |
| `--exit-code` | Exit `22` when orphans were found, `0` when there were none, like `git diff --exit-code`. Failures keep their own code |

Run it against `prod` or `test` as a drift check, or against `dev` before `pull` or `deploy`.

Each orphan shows where it came from: removed from source (with the commit), never in source, or unresolved. See [[08-Deploy#where-each-orphan-came-from]].

Comparing two points in git history instead of an environment is [`diff`](#diff), which needs no connection.

Exit codes: `0` after a completed comparison, whether or not orphans were found; pass `--exit-code` to get `22` when orphans were found instead. `19` when the comparison couldn't run; read the printed reason. Connection and config failures use the same codes as `deploy`.

`drift` only finds components in the target that aren't in source. It doesn't find components in source that were deleted in the target.

---

## diff

Reports which solution components changed between two points in git history, using the same change tree `pull` prints. Reads git alone, so it works offline and needs no environment or sign-in.

```bash
flowline diff
flowline diff v1.2.0
flowline diff v1.2.0 v1.3.0
flowline diff v1.2.0...v1.3.0
flowline diff --write
flowline diff --exit-code
```

| Argument / Option | Description |
|---|---|
| `[from]` | Git ref to compare from: a commit, tag, or branch (default: `HEAD`). `A..B` is shorthand for `A B`; `A...B` compares the merge base of `A` and `B` against `B` |
| `[to]` | Git ref to compare to (default: the working tree, so uncommitted and untracked files count) |
| `--write [FILE]` | Write the report to a file. Bare `--write` targets `CHANGES.md` at the project root. Pass a path to write somewhere else. A path inside `Solution/src/` is refused |
| `--exit-code` | Exit `22` when changes were found, `0` when there were none, like `git diff --exit-code`. Failures keep their own code |

With no arguments it compares `HEAD` against the working tree, which answers "what did this DEV session actually change" before you commit. `diff A` moves the left side and still compares to the working tree; `diff A B` compares two committed points and ignores the working tree entirely, which is how you read what a release contains between two tags. When the solution version differs between the two sides, the report names the transition.

`--write` is opt-in. A file you name is rewritten every run, including a run that found nothing, so it always describes the comparison you just made. Bare `--write` is the one exception: `CHANGES.md` is also what `pull` writes, so a run that found nothing leaves it as `pull` left it. Run it inside a git repository, with the unpacked solution XML already in `Solution/src/`. Run `flowline pull` first if the source has never been unpacked.

> [!TIP]
> `diff` and [`drift`](#drift) are the two comparison axes. `diff` compares two points in git history and never leaves your machine. `drift` compares committed source against a live environment and needs a connection.

---

## settings

Sets what a solution import doesn't carry: environment variable values, connection reference bindings,
and whether flows, workflows, business rules, business process flows, actions, plugin steps, main forms
and public views are on or off. Run it after a `deploy` to finish the job.

```bash
flowline settings apply test            # apply the settings file
flowline settings capture test          # write the settings file from an environment
flowline settings toggle prod "Nightly reconciliation" --off
flowline settings set test cr123_ApiUrl --value https://api.contoso.com
```

| Operation | What it does |
|---|---|
| `apply <target>` | Apply the settings file to an environment |
| `capture [target]` | Write the settings file from an environment. Omit the target to pick from the configured ones |
| `toggle <target> [name]` | Turn one component on or off, or read its state. Omit the name to pick from a list; a script that turns one on or off must name it |
| `set <target> [name]` | Set one environment variable or bind one connection reference, or read it. `--value null` clears a variable's value so its default applies. Omit the name to pick from a list; a script that sets one must name it |

The target is `prod`, `uat`, `test`, `dev`, or a URL.

| Option | On | Description |
|---|---|---|
| `-n`, `--solution-name <name>` | all | Solution unique name. Required outside a Flowline project. Inside one, leave it out or pass the project's own; a different name is an error |
| `--dry-run` | all | Report what would change and write nothing |
| `--settings-file <path>` | `apply`, `capture` | Use this file instead of the role-named one |
| `--from <zip-or-folder>` | `capture` | Read the solution's components from this zip or unpacked folder |
| `--type <type>` | `toggle`, `set` | Narrow to one kind. `toggle`: `flow`, `workflow`, `rule`, `bpf`, `action`, `plugin`, `form`, `view`. `set`: `envvar`, `connref` |
| `--on` / `--off` | `toggle` | Give one. Omit both to read the state |
| `--value <value>` | `set` | The value, or the connection id to bind. Omit it to read the current value |

Full guide: [[09-Settings]]

| Exit code | Meaning |
|---|---|
| `0` | Applied, or already correct |
| `3` | No settings file, or a name matches nothing |
| `15` | Invalid input (including a target that isn't a role or URL, or a scripted write with no name), or a write Dataverse refused |
| `18` | Some components or environments failed |
| `130` | Cancelled with Esc |

---

## scaffold

Writes a project template into a folder. Aliased `new`.

```bash
flowline scaffold webresources
flowline scaffold plugins
flowline new webresources
flowline scaffold webresources --output ./ContosoSales --name Scripts
```

| Argument | Description |
|---|---|
| `<part>` | What to scaffold: `webresources` or `plugins`. |

| Option | Description |
|---|---|
| `-o, --output <PATH>` | Scaffold into this folder instead of the current one. Created when missing. |
| `--name <NAME>` | Name the project folder and its `.csproj`. Default: `WebResources` or `Plugins`. |

It only writes local files; no connection needed.

### What it does

The command looks for a solution file (`.sln` or `.slnx`), and that one fact decides the rest.

**Found:** the project is named after it and added to it, the same result `clone` and `init` produce. `Contoso.slnx` gives you `WebResources/Contoso.WebResources.csproj` or `Plugins/Contoso.Plugins.csproj`.

**Not found:** it writes `WebResources/WebResources.csproj` or `Plugins/Plugins.csproj`, and warns that it isn't in any solution file. From there:

```bash
cd WebResources && npm install && npm run build
pac auth create --environment <url>          # if you haven't
flowline push webresources --path ./WebResources/dist --solution-name <solution> --env <url>
```

`scaffold plugins` skips when a plugin project is already there. A solution can hold several plugin projects, so a solution file that already records one doesn't refuse a second; it asks for `--name` to say which one this is.

### Where things land

**The project is written in the current folder**, or in `--output`.

**The solution file is searched for upward**, stopping at the project root: the nearest folder holding a `.flowline` or a `.git`. Nothing above that is touched. Same rule as [`sln add`](#sln-add).

The two are independent, so `cd Plugins && flowline scaffold webresources` writes `Plugins/WebResources/` and adds `Plugins/WebResources/Contoso.WebResources.csproj` to the repo root's solution file.

### `--output` and `--name`

`--output` replaces the current folder: the project is written there, and the solution-file search starts there:

```bash
flowline scaffold webresources --output ../ContosoSales
```

`--name` names the folder and the project file together, for a repo that wants something other than `WebResources/` or `Plugins/`:

```bash
flowline scaffold webresources --name Scripts     # Scripts/Scripts.csproj
flowline scaffold plugins --name Plugins2         # Plugins2/Plugins2.csproj, a second plugin project
```

For `webresources`, three names are refused: one ending in `Test` or `Tests` (Flowline reads that as a test project and would skip its web resources on every push), a path rather than a plain name (that's what `--output` is for), and a second WebResources project in a solution file that already records one (Flowline allows exactly one per project).

Use `--name` in a repo that already has a solution file, so the project is recorded there and found again later.

Re-running is safe: an existing project for the part you asked for is reported and skipped, at exit 0. If template-named files are sitting there without a project claiming them, the run stops and names them rather than overwriting.

---

## status

Shows DTAP status, environment info, Flowline version, .NET SDK, PAC CLI, and Git versions, plus authentication status.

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
    ✗ Not authenticated
  UAT: Not configured
  Prod: https://contoso.crm4.dynamics.com/
    ✓ remy@contoso.com

─────────────────────────────────────────────────────────────────────
  Solution        Dev          Repo             Test         Prod
─────────────────────────────────────────────────────────────────────
  ContosoSales    1.0.36  ──▶  1.0.37 ⚠ ●  ┈┈▶  ✗ auth  ┈┈▶  1.0.36 ↑
─────────────────────────────────────────────────────────────────────
— not deployed   ✗ auth failed   ↑ behind   ⚠ ahead   ● uncommitted

! an environment is ahead of an earlier stage — check the grid above.
```

The grid shows the project's solution, always exactly one row, with its version across your pipeline, left to right in promotion order (Dev → Repo → Test → UAT → Prod). The arrows show how each stage compares to the one before it: green means caught up, cyan `↑` means behind (normal, just not promoted yet), yellow `⚠` means ahead (unexpected, usually something deployed out of band). A `—` means not deployed there yet, red `✗` means the environment is configured but not authenticated, and `●` flags uncommitted changes in the repo folder. Environments without a configured URL are skipped entirely.

The line below the grid sums it up: a warning if something's out of order, a nudge to promote if environments are just behind, or `All environments in sync.` when everything matches.

---

## sln add

Adds a `.cdsproj` to the project's solution file, which `dotnet sln add` refuses to do.

```bash
flowline sln add Solution/ContosoSales.cdsproj
```

| Argument | Description |
|---|---|
| `<path>` | Path to the `.cdsproj` to add. A `.csproj` is refused; use `dotnet sln add` for those. |

`clone` already wires up the `.cdsproj` it creates, so you only need this for a project that didn't come from `clone`: a repo migrating off spkl, Daxif, or PACX, or one assembled by hand.

**Runs standalone.** No `.flowline`, Git repo, or PAC login needed.

It finds the solution file by walking up from the current folder. The search stops at the project root, the nearest folder holding a `.flowline` or a `.git`. Same rule as [`scaffold`](#scaffold).

Re-running is safe: a project already in the solution file is reported and skipped, not duplicated.
