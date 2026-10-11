# Command Reference

Run commands from any directory inside your project; Flowline walks up to find `.flowline` (see [[02-Project-Configuration]]). Cancel anytime with **Ctrl+C** (graceful) or **Ctrl+Break** (immediate, Windows). If cancelled mid-run, re-running is safe.

A command still running after two seconds shows progress in the terminal tab and names itself in the tab title, then marks the title with the result — success, failure, or cancelled — when it stops. There is nothing to pass; quick commands, piped output, and CI runs leave the tab alone. A prompt theme that sets the tab title itself, such as oh-my-posh or starship, overwrites the result at the next prompt.

---

## Global flags

Available on every command:

| Flag | Description |
|---|---|
| `-h`, `--help` | Show help for the command. Works on every subcommand: `flowline push --help`, `flowline deploy --help`, etc. |
| `-v`, `--verbose` | Show detailed command output |
| `-f`, `--force <specifier>` | Approve a specific hazard by name; repeatable (`--force x --force y`). `all` approves every hazard a command gates. `config` approves a `.flowline` config overwrite. Each command's section lists the hazards it gates. |

Two more flags appear only on commands that talk to Dataverse (`clone`, `init`, `push`, `pull`, `deploy`, `provision`, `generate`, `drift`, `settings`):

| Flag | Description |
|---|---|
| `--no-cache` | Re-run all pre-flight checks instead of using cached results. Use it when the cache is stale, after creating a solution or switching PAC auth profiles. |
| `-a`, `--auto-select-auth-profile` | Automatically switch PAC CLI's active auth profile to match the one Flowline resolved, without asking. The switch is not restored afterward. See [[03-Authentication#keeping-pac-clis-active-profile-in-sync]]. |

Telemetry has no flag of its own. It's controlled per user and per machine, not per run: see
[[18-Telemetry]].

`-e`, `--env <role\|url>` appears on six commands: `clone`, `init`, `push`, `pull`, `generate`, and `provision`, each documented in its own section below. On `provision` it names the Production environment to copy from, defaulting to `prod`. `deploy`, `drift`, and every `settings` operation take the target as a positional argument instead.

---

## clone

Bootstraps an existing Dataverse solution into a new Git repo. Creates `.flowline`, unpacks the solution XML into `Solution/src/`, scaffolds the `Plugins` and `WebResources` projects, creates the solution file (`*.slnx`) and wires them up, writes `AGENTS.md` and `CLAUDE.md`, and generates the initial `DATAVERSE_CONTEXT.md`.

```bash
flowline clone ContosoSales --env https://contoso.crm4.dynamics.com
```

**Interactive mode:** run `clone` with no `[solution]` and no environment configured, and it prompts: first a tenant-wide environment picker, then that environment's **unmanaged** solutions. Picking one confirms the `.flowline` role to save it under, defaulting to DEV. Pass a solution name and `--env` and clone runs without prompting.

With several environments already configured and no `--env`, clone asks which one to clone from interactively, or fails non-interactively naming `--env`.

Clone adopts a solution that already exists in Dataverse. To create one, use [`init`](#init).

| Argument / Option | Description |
|---|---|
| `[solution]` | Solution to clone. Omit to pick one interactively |
| `-e`, `--env <role\|url>` | Environment to clone from: `dev`, `test`, `uat`, `prod`, or a URL, usually PROD, the default source of truth. Omit to use an already-configured environment. A URL not yet in `.flowline` is saved under the role Flowline infers from it (or the role you pick, interactively) |
| `--managed [true\|false]` | Also clone the managed solution. `--managed` alone means true; `--managed false` means false. Saved to `.flowline` (unmanaged only by default) |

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
| `[name]` | Solution **unique name**. `[A-Za-z0-9_]` only, starts with a letter or underscore, at most 65 characters, and not a C# keyword (it becomes the plugin namespace). |
| `-e`, `--env <role\|url>` | Target DEV environment: `dev` (default), the saved DEV URL, or a DEV environment URL. Omit for a tenant-wide picker listing the Sandbox and Developer environments in your tenant. |
| `--display-name <text>` | Solution friendly name, at most 256 characters. Defaults to a humanized form of `<name>` (`DWE_Base` → `DWE Base`). |
| `--publisher-prefix <prefix>` | Reuses the existing publisher whose customization prefix matches, or creates one. 2 to 8 alphanumeric characters, starts with a letter, and must not start with `mscrm` (reserved by Dataverse). |
| `--publisher-name <text>` | Friendly name for a **newly created** publisher. Defaults to the prefix. Ignored when the prefix matches an existing publisher. |

Omit `[name]`, `--env`, or `--publisher-prefix` in an interactive session and Flowline prompts for each in turn; with no TTY it fails naming the missing one.

**DEV-only.** `init` runs against **Sandbox and Developer environments only**:

```
'Contoso Prod' (Production) isn't a Sandbox or Developer environment — create only runs against DEV-type environments.
```

Need a DEV environment first? Run `flowline provision dev --env <prod-url>`, or create one in the Power Platform admin center, then re-run `init`.

---

## push

Builds the solution and syncs plugin assemblies and web resources to DEV. Files under `WebResources/dist/` are synced.

```bash
flowline push
```

| Argument / Option | Description |
|---|---|
| `[solution]` | Solution to push. Required outside a Flowline project; optional in project mode, where a passed value is validated against the configured solution (error on mismatch) |
| `-s`, `--scope <scope>` | Limit scope: `all`, `webresources`, `plugins`, or `assemblyonly`. Can be specified multiple times. `webresources` covers Form Event Handler registration too. |
| `-p`, `--plugin-file <path>` | Prebuilt plugin assembly (`.dll`) or plugin package (`.nupkg`), for standalone use |
| `-w`, `--webresources <path>` | Web resource folder, for standalone use |
| `-e`, `--env <role\|url>` | Target DEV environment: `dev` (default), the saved DEV URL, or a DEV environment URL. Only needed to override, or in standalone mode. |
| `--no-delete` | Push without deleting Dataverse assets missing from source |
| `--no-build` | Skip `dotnet build` and push the existing **Release** artifacts. Every plugin project must already have output in its `bin/Release`, and a plugin **package** must have been repacked rather than only recompiled, so push stops rather than deploy a stale `.nupkg`. Build first, or drop `--no-build`. No effect in standalone mode (`--plugin-file`/`--webresources`). |
| `--no-publish` | Skip publishing web resources and Form Event Handlers after the push. Useful when pushing several solutions and publishing once at the end. The last push without the flag, or a `pac solution publish`, publishes them. |
| `--dry-run` | Preview changes without touching Dataverse |
| `-f`, `--force <specifier>` | Approves `delete-orphans` (delete an orphaned assembly/step, or the plugin package that owns it when the package owns nothing else; see [What push deletes](05-Push-Plugins-and-Custom-APIs#what-push-deletes-with-several-projects)), `recreate-assembly` (delete-and-recreate an assembly whose identity changed), `delete-form-handlers` (remove an unrecognized [Form Event Handler](06-Push-WebResources#form-event-registration)), `config`, or `all`. See [Global flags](#global-flags) |

**Plugin packaging:** push supports both the classic `.dll` and NuGet plugin packages (`.nupkg`), auto-detected from the build output. Override via `.flowline`'s `PluginPackageMode` key (`Auto`/`Nupkg`/`Dll`).

**`--scope assemblyonly`:** Updates only the assembly bytes, skipping step/Custom API registration. Useful for fast iteration when registrations haven't changed.

Full guide: [[05-Push-Plugins-and-Custom-APIs]] · [[06-Push-WebResources]]

### Standalone push

`push` works outside a Flowline project, with no `.flowline`, Git repo, or project structure required:

See [[02-Project-Configuration#project-mode-and-standalone-mode]] for how the two modes compare.

```bash
flowline push ContosoSales --plugin-file ./bin/Release/MyPlugins.dll --env https://contoso-dev.crm4.dynamics.com
flowline push ContosoSales --webresources ./dist --env https://contoso-dev.crm4.dynamics.com
flowline push ContosoSales --plugin-file ./bin/Release/MyPlugins.dll --webresources ./dist --env https://contoso-dev.crm4.dynamics.com
```

Standalone rules:
- `--env` is optional: without it, the target is the environment of your currently active resource-specific PAC auth profile. A universal profile carries no environment URL, so pass `--env` when one is active.
- `--plugin-file` must point to an already-built assembly (`.dll`) or plugin package (`.nupkg`).
- `--webresources` points at the folder whose files should be synced.
- Standalone mode stops anywhere inside a Flowline project, not only at its root: a `.flowline` governs every folder beneath it, so running from a subfolder is still project mode. Project mode and standalone mode cannot be mixed. Another folder in the same repository, outside any project, is fine.
- The target solution must be unmanaged.
- `--force` is validated here exactly as in project mode: an unrecognised specifier stops the run and lists the valid ones.

---

## pull

Pulls the current solution state from DEV and unpacks it into the repo. Run this after making changes in the maker portal to capture them in source control.

Alias: `flowline sync`

Full guide: [[07-Pull]]

```bash
flowline pull
```

| Argument / Option | Description |
|---|---|
| `-e`, `--env <role\|url>` | Target DEV environment: `dev` (default), the saved DEV URL, or a DEV environment URL. Only needed to override. |
| `--managed [true\|false]` | Export and unpack the managed solution in addition to unmanaged. `--managed false` resets to default. Saved to `.flowline` |
| `--bump <component>` | Version component to increment: `patch`, `minor`, `major`, or `none` to skip bumping (default: `patch`) |
| `--no-build` | Skip the `dotnet build` validation step after pulling |
| `-f`, `--force <specifier>` | Approves `dirty` (overwrite uncommitted local `Solution/src/` changes), `config`, or `all`. See [Global flags](#global-flags) |

By default, Flowline pulls only the **unmanaged** solution.
Pass `--managed` once to also export the managed package; the flag is saved to `.flowline` so all
subsequent pulls include it automatically. Pass `--managed false` to revert.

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
| `<target>` | Target environment: `prod`, `uat`, `test`, or a URL |
| `--path <zip>` | Import this pre-built solution zip instead of packing from source. Outside a Flowline project this also selects [standalone mode](#standalone-deploy-and-drift) |
| `--skip-dtap-check` | Skip DTAP promotion checks (existence and version) |
| `--skip-component-check` | Skip the missing-component gate that checks the target before importing |
| `--skip-solution-check` | Skip the solution checker gate |
| `--no-backup` | Skip the pre-deploy environment backup |
| `--no-delete` | Report orphan components without deleting them |
| `-f`, `--force <specifier>` | Approves `drift` (skip drift validation for local-only or plugin-size-mismatch changes), `first-import` (skip the first-import confirmation), or `all`. `config` is not one of `deploy`'s values; see [Global flags](#global-flags) |

`deploy` has no `dev` target. DEV is where you `push` and `pull`, not deploy to. Passing `dev` fails with a message pointing you at `push`.

By default, `deploy` imports the **unmanaged** solution. Managed/unmanaged mode is configured via
`clone --managed`/`pull --managed`, not a `deploy` flag. `deploy` enforces promotion order (DTAP
gate), confirms before a solution's first import to a target, checks the target for components the
solution needs and it lacks, runs the solution checker, takes a pre-deploy backup, and cleans up
orphaned components. See [[08-Deploy]] for details on all of that.

When `--path` is omitted, repeated deploys of unchanged source reuse the last packed artifact instead
of repacking (build once, promote through test/uat/prod); pass `--path` explicitly for CI pipelines
that promote across separate jobs/runners. See [[08-Deploy#artifacts]] for details. Pass `--no-cache`
to bust this reuse cache and force a fresh pack even when the source commit hasn't changed.

`deploy` makes sure every plugin-bearing assembly in each imported plug-in package is registered in the
target, registering any that's missing before the import and verifying the result after it. See
[[08-Deploy#package-assembly-check]]. Anything still unregistered afterwards exits `21`
(AssemblyNotRegistered), separate from orphan cleanup's `18` (PartialSuccess); a package that couldn't
be inspected exits `19` (Inconclusive) rather than reporting a clean pass. No flag skips this.

### Standalone deploy and drift

`deploy` and `drift` also run outside a Flowline project, against a solution zip packed elsewhere:

```bash
flowline deploy https://contoso-uat.crm4.dynamics.com --path ./ContosoSales_1_0_0_0.zip
flowline drift  https://contoso-uat.crm4.dynamics.com --path ./ContosoSales_1_0_0_0.zip
```

This is for the CI job that downloaded a build artifact and nothing else: it needs no `.flowline`, no
Git repo and no checkout.

Standalone rules:
- It activates when `--path` is set **and** no Flowline project is found. Inside a project, `--path`
  behaves exactly as it always has, and the same subtree rule as `push` applies: a `.flowline`
  governs every folder beneath it.
- The solution unique name and managed flag come from `solution.xml` inside the zip, never from
  config. A zip whose manifest has no unique name is rejected before any Dataverse call.
- Setup checks `pac` only. The Git, Git repo and .NET checks do not run, and neither does the DTAP
  gate, since there is no config to order the environments by.
- Give the target as a full URL. A role keyword like `prod` has no config to resolve it against and
  is rejected.
- Everything else behaves as in project mode: `--no-delete`, `--dry-run`, `--force` and the skip
  flags keep their meaning, and orphan cleanup deletes and reports exactly what it otherwise would.
  Orphan verdicts read as unresolved, since a downloaded artifact carries no history to resolve
  them against.

---

## provision

Provisions a DEV, TEST, or UAT environment by copying an entire Dataverse environment from production via the Power Platform admin API (`pac admin create` + `pac admin copy`). This is a real environment copy, not just a solution clone. If the target doesn't exist yet, provision creates it first, then copies prod into it.

This is a long-running operation. Full Dataverse environment copies commonly take tens of minutes, and the underlying `pac` CLI enforces a 60-minute limit on the operation. Use it once when setting up a new environment, or again later to refresh an existing one back to a clean copy of prod.

**Why it exists:** Flowline treats PROD as the canonical baseline and Git as the delivery source. Dev, test, and UAT are meant to be short-lived workspaces provisioned from PROD, not permanent environments maintained by hand. `provision` is what makes that practical: one command instead of manually creating and refreshing environments in the admin center.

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
| `-f`, `--force <specifier>` | Approves `overwrite` (overwrite an existing target environment), `config`, or `all`. See [Global flags](#global-flags) |

An existing target environment is left untouched by default: interactively, provision asks to confirm the overwrite; non-interactively it fails (exit `17`) naming `--force overwrite`. `--force all` also covers it.

The resulting environment URL is saved to `.flowline`, same as `--env` on `clone`.

---

## generate

Generates early-bound C# entity types via `pac modelbuilder build` with opinionated defaults. Output lands in `Plugins/Models/`, with no separate assembly and no ILMerge. Running `generate` again fully replaces the folder.

Full guide: [[10-Generate-Early-Bound-Types]]

```bash
flowline generate
flowline generate --namespace Contoso.Plugins.Models --extra-tables account,contact
```

| Argument / Option | Description |
|---|---|
| `[solution]` | Solution to generate types for. Required outside a Flowline project; optional in project mode, where a passed value is validated against the configured solution (error on mismatch) |
| `--namespace <ns>` | Model namespace, saved to `.flowline` for future runs |
| `--extra-tables <tables>` | Comma-separated extra tables to include that are not in the solution |
| `-e`, `--env <role\|url>` | Target environment: `dev` (default), `test`, `uat`, `prod`, or a URL. Only needed to override, or in standalone mode to target an environment other than your active PAC auth profile's. |
| `-o`, `--output <path>` | Output folder (required outside a Flowline project) |
| `--generator {pac\|xrmcontext3\|xrmcontext\|ebg}` | Generator to use. `pac` (default) uses `pac modelbuilder build`; `xrmcontext3` uses [Delegate.XrmContext](https://github.com/delegateas/XrmContext) v3 F# exe (Windows only, bridge); `xrmcontext` uses [XrmContext](https://www.nuget.org/packages/XrmContext) v4 dotnet tool (cross-platform); `ebg` runs [Early Bound Generator V2](https://github.com/daryllabar/DLaB.Xrm.XrmToolBoxTools) in-process, with no PAC CLI call and no second sign-in. Saved to `.flowline`. |

### Standalone generate

Use outside a Flowline project by supplying `-o` and the solution name:

```bash
flowline generate ContosoSales --namespace Contoso.Plugins.Models -o ./src/Models
flowline generate ContosoSales --env https://contoso.crm4.dynamics.com --namespace Contoso.Plugins.Models -o ./src/Models
```

Without `--env`, the target is the environment of your currently active resource-specific PAC auth profile. A universal profile carries no environment URL, so pass `--env` when one is active. An explicit `--env` always wins.

---

## drift

A preview command: it shows what a `deploy` to the target would delete as orphans, without actually deploying. Compares committed source against a live environment and reports components that are present there but not declared in source, which is exactly what `deploy`'s orphan cleanup would remove if you deployed now. Read-only, so it never deletes or modifies anything itself.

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

Run it against `prod`/`test` as a standalone drift check, or against `dev` before `pull`/`deploy` as a preview of what the next run would flag. It reuses the same comparison `deploy`'s orphan cleanup runs internally, just pointed at whichever environment you name and always in report-only mode.

Every reported orphan carries a verdict read from your repository's history: removed from source (naming the commit, its author, and its subject), never in source, or unresolved when the lookup couldn't answer. See [Where each orphan came from](https://github.com/RemyDuijkeren/Flowline/wiki/08-Deploy#where-each-orphan-came-from) for which component types can answer today and where the verdict misleads.

Comparing two points in git history instead of an environment is [`diff`](#diff), which needs no connection.

Exit codes: `0` after a completed comparison, whether or not orphans were found; pass `--exit-code` to get `22` when orphans were found instead. `19` (Inconclusive) when the comparison couldn't run at all (e.g. the solution has no components locally or in the target; investigate the printed reason before trusting the result), or the same connection/config codes `deploy` uses.

**Current scope:** this is the first, narrower half of drift detection. It only detects components present in the target but not declared in your committed source (created directly there, or added since your last `pull`), which is the orphan-deletion direction. It does not yet detect the opposite case, something your source declares that was deleted directly in the target. Extending `drift` to cover that direction too is a planned future improvement.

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
| `--write [FILE]` | Write the report to a file. Bare `--write` targets `CHANGES.md` at the project root — the folder holding your solution. Pass a path to write somewhere else: a relative one resolves from the folder you're in, and the parent folder is created when missing. A path inside `Solution/src/` is refused, since the next run would report the report itself as a change |
| `--exit-code` | Exit `22` when changes were found, `0` when there were none, like `git diff --exit-code`. Failures keep their own code |

With no arguments it compares `HEAD` against the working tree, which answers "what did this DEV session actually change" before you commit. `diff A` moves the left side and still compares to the working tree; `diff A B` compares two committed points and ignores the working tree entirely, which is how you read what a release contains between two tags. `diff A..B` is shorthand for `diff A B`, and `diff A...B` compares the merge base of `A` and `B` against `B`. When the solution version differs between the two sides, the report names the transition.

`--write` is opt-in. A file you name is rewritten every run, including a run that found nothing, so it always describes the comparison you just made. Bare `--write` is the one exception: `CHANGES.md` is also what `pull` writes, so a run that found nothing leaves it as `pull` left it. Either way the path is printed when the file is written.

Run it inside a git repository, with the unpacked solution XML already in `Solution/src/`. Run `flowline pull` first if the source has never been unpacked.

> [!TIP]
> `diff` and [`drift`](#drift) are the two comparison axes. `diff` compares two points in git history and never leaves your machine. `drift` compares committed source against a live environment and needs a connection.

---

## settings

Reads and changes what a solution import can't carry: environment variable values, connection reference
bindings, and the on/off state of cloud flows, classic workflows, business rules, business process flows,
actions, plugin steps, main forms and public views. These either differ per environment or get reset by an
import, so they are what's left to fix after a `deploy`.

```bash
flowline settings                       # list the operations
flowline settings push test             # apply the settings file
flowline settings pull test             # write the settings file
flowline settings toggle prod "Nightly reconciliation" --off
flowline settings set test cr123_ApiUrl
```

Two operations work on the whole file, and two change one component without touching it:

| Operation | What it does |
|---|---|
| `push <target>` | Apply a settings file to an environment |
| `pull [target]` | Write a settings file from an environment. Omit the target to pick from the configured ones |
| `toggle <target> [name]` | Turn a component on or off, or read its state |
| `set <target> [name]` | Set an environment variable's value or bind a connection reference, or read either |

The component operations are named for what they do rather than for what they address, and `--type`
narrows them. That is what keeps the command list still: Dataverse adds process categories over time, and
a new one becomes another `--type` value rather than another command.

| `--type` on `toggle` | What it addresses |
|---|---|
| `flow` | Power Automate cloud flows |
| `workflow` | Classic Dataverse workflows |
| `rule` | Business rules, addressed as `table.rule name` |
| `bpf` | Business process flows, addressed and declared by display name |
| `action` | Custom process actions |
| `plugin` | Plugin steps |
| `form` | Main forms, addressed as `table.form name` |
| `view` | Public views, addressed as `table.view name` |

`set` takes `--type envvar` or `--type connref`. Omit `--type` on either command and it addresses
everything that command covers.

### Forms and views

Forms and views exist here for one job: releasing a change that is already deployed. Import the new form
and view with everything else, leave them inactive, and switch them on when the release goes live,
switching the old ones off in the same run.

They are addressed by table and name together, because a bare form name addresses nothing: every table
has an Information form.

```
flowline settings toggle prod "account.Account v2" --on
flowline settings toggle prod "account.Account" --off
```

Four things behave differently here than for the other classes:

- **Main forms only.** Quick create forms refuse to be deactivated; quick view and card forms accept the
  change and ignore it. Admitting them would let a file declare something that silently never happens.
- **A form change needs a publish, and Flowline runs it.** The write lands, but an app keeps showing the
  old state until the table is published, so the run publishes the tables it changed forms on and says
  which. Be aware of the scope: publishing a table republishes *every* pending customization on it, not
  only your form, because the publish request has no node for a single form. A view change is live
  immediately and provokes no publish. A refused publish is reported but does not fail the run: the state
  change stands and re-publishing is safe.
- **A table must keep one active main form.** Dataverse refuses the write that would leave it with none,
  which is why `push` runs every activation before any deactivation: a swap declared in one file raises
  the new form before lowering the old.
- **A default view cannot be deactivated at all.** Make another view the default first.

A `pull` never writes these two sections, and `push` never reports a form or view as undeclared. A
solution holds dozens of each and nearly all of them are in the state they should be in, so capturing
them would bury the entries a file is actually for. They reach the file one at a time: switch one, and an
interactive run offers to record it. Entries already there are preserved by every later `pull`.

Every operation takes the environment first: `prod`, `uat`, `test`, `dev`, or a URL. `--solution-name` and
`--dry-run` work on all of them. Running `flowline settings` with no operation prints the branch's help, the same as `flowline sln`.

### push

```bash
flowline settings push test
flowline settings push prod --dry-run
flowline settings push test --settings-file deploymentSettings.test.json
```

| Option | Description |
|---|---|
| `--settings-file <path>` | Apply this file instead of the one beside your `.cdsproj` |
| `--solution-name <name>` | Solution unique name. Required outside a Flowline project, rejected inside one |
| `--dry-run` | Report what would change and write nothing |

Only the components the file names are touched. Anything the file leaves out keeps whatever state it has, so
you declare the handful of things that matter and ignore the rest — the run tells you how many components it
left alone. Applying the same file twice changes nothing the second time, which is what makes it safe to run
on every pipeline run.

### The settings file

Flowline reads `Solution/deploymentSettings.<env>.json` next to your `.cdsproj`, named for the target's role,
and falls back to `Solution/deploymentSettings.json` when there is no role-specific file. Commit it.

`pull` never takes that fallback: given a role it writes the role-named file, so the values it captures from
one environment can't land in the file every environment reads.

It is the file `pac solution create-settings` produces, plus three sections Flowline adds. PAC's own
sections are arrays of objects; Flowline's are plain name-to-`true`/`false` maps, because a solution runs to
dozens of flows and this is the half of the file you edit by hand:

```json
{
  "EnvironmentVariables": [
    { "SchemaName": "cr123_ApiUrl", "Value": "https://api.contoso.com" }
  ],
  "ConnectionReferences": [
    { "LogicalName": "cr123_dataverse", "ConnectionId": "shared-commondataser-863397d0" }
  ],
  "CloudFlows": {
    "Nightly reconciliation": false
  },
  "Workflows": {
    "Escalate case": false
  },
  "PluginSteps": {
    "Contoso.Plugins.OnCreate: Create of account": false
  }
}
```

An empty `Value` or `ConnectionId` means "not set here" and is left alone, which is what `create-settings` writes for an entry nobody has filled in yet.

`CloudFlows` holds Power Automate flows and `Workflows` holds classic Dataverse workflows. Dataverse stores
both in one table, but they are separate things to set, so they get separate sections. Business process
flows, business rules, dialogs and desktop flows live in that same table and Flowline leaves all of them
alone — it never reads them, never writes them, and a capture never puts them in the file.

`clone` and `pull` keep the shared `deploymentSettings.json` listing the environment variables and connection
references your solution declares, regenerated from the unpacked source with empty values. Values you have
filled in survive, a key that appeared is added, and a key whose component left the solution is reported
rather than deleted. Component state is never written there.

> [!WARNING]
> The shared `deploymentSettings.json` is safe for `CloudFlows`, `Workflows` and `PluginSteps` only. A connection id belongs to one environment and most variable values differ per environment, so a shared file declaring them pushes one environment's values into another.

### pull

Writes the file from the environment rather than applying it, which is how you get the first one and how you
pick up components added since.

```bash
flowline settings pull test
flowline settings pull
flowline settings pull https://contoso-test.crm4.dynamics.com/ --from ContosoCustomizations.zip
```

| Option | Description |
|---|---|
| `--from <zip-or-folder>` | Read the solution's component list from this zip or unpacked folder instead of the project |
| `--settings-file <path>` | Write this file instead of the role-named one |
| `--solution-name <name>` | Solution unique name. Required outside a Flowline project, rejected inside one |
| `--dry-run` | Report what would be written and write nothing |

It merges rather than overwrites. Values already in the file are kept, components that have appeared are added, and an entry whose component is no longer in the solution is reported and kept rather than deleted. For flows, workflows and plugin steps it writes only the ones currently off, since a `deploy` activates the rest anyway.

Pulling the same environment twice produces an identical file, so a pull that changed nothing leaves nothing to commit.

Omit the environment and it asks which ones to capture, listing every role your `.flowline` configures
with the URL each resolves to. All of them start selected, so pressing Enter captures the lot; space
toggles one off, and picking none captures nothing and exits `0`. It writes one role-named file per
environment and reports each on its own line. One environment it can't reach doesn't lose the others: it
names that one and exits `18`.

Once the file is written, a pull offers to fill in what it could not: an environment variable with no
value anywhere, and a connection reference with nothing bound. It asks once per file before starting, so
you can decline, and it asks nothing at all when there is nothing missing. A connection reference gets the
same picker `settings connref` uses, listing the environment's connections for that connector. A blank
answer skips that entry.

A variable holding the `<set-this-secret>` placeholder is never asked for. Typing a secret at a prompt
would put it in a file the team commits, so those keep the warning the capture prints and stay for you to
handle another way.

The file is saved before any of this, so abandoning the questions costs the answers you had not typed and
never the capture. In a non-interactive run nothing is asked; the run reports how many entries still need
a value and exits `0`, because a file with blanks is inert rather than wrong.

In a non-interactive run, omitting the environment fails with exit `15` and tells you to name one, the
same as `push`. Capturing every configured environment means an auth flow and a connection per role, so a
script that meant one environment finds out immediately instead of waiting for four.

Against a URL there's no role to name the file after, so it works one out from the environment's name. It
says which role it picked. When it can't tell, it stops and asks for `--settings-file` rather than writing
the shared file.

> [!NOTE]
> A flow Dataverse has **suspended** counts as off, so a capture writes it as `false`. Applying that
> file back moves the flow to Draft, which is a real change the first time, and the run says the flow had been
> suspended before it ran. After that the file and the environment agree. Declare the flow `true` instead if
> you want `push` to start it again.

> [!WARNING]
> Secrets are never read on capture. A Secret-type environment variable backed by Azure Key Vault stores a reference, not the secret, so that is captured as-is. Every other secret store gets `<set-this-secret>` written in its place and a warning naming the variable — fill it in yourself, and don't commit it.

### Changing one component

Turning a flow on at go-live, or off during an incident, doesn't need the file at all:

```bash
flowline settings toggle prod "Nightly reconciliation" --off
flowline settings set prod cr123_ApiUrl --value https://api.contoso.com
flowline settings set test cr123_dataverse --value shared-commondataser-863397d0
```

After a change, an interactive run offers to bring the settings file into line with it, so the change
sticks past the next `push`. Where the file already says something different you get three answers:
declare the new state, stop declaring the component at all, or leave the file alone. Declaring and not
declaring are different things — an entry saying `true` makes every push assert it, which is what you
want when an import keeps turning a flow off, while removing the entry hands the component back to the
environment. Where the file is silent you are offered the entry. A dry run and a non-interactive run
never write the file; the latter keeps the warning it always printed.

The operation comes before the environment, the same way `deploy <target>` and `drift <target>` read. If
you type it the other way round, the error says so and prints the line to run.

| Option | Description |
|---|---|
| `--type <type>` | Narrow to one class. On `toggle`: `flow`, `workflow`, `rule`, `bpf`, `action`, `plugin`, `form`, `view`. On `set`: `envvar`, `connref` |
| `--on` / `--off` | On `toggle`. Give one, not both |
| `--value <value>` | On `set`. The value to set, or the connection id to bind |
| `--dry-run` | Report what would change and write nothing |

Leave the flag off and it reads instead:

```bash
flowline settings toggle test "Nightly reconciliation"
```

**Esc** backs out of any list and stops the run with exit `130`, so Ctrl+C is no longer the only way out.
The prompts you type into rather than pick from have no Esc, because Spectre does not offer one there; a
blank answer is the way out of those, and `n` out of a yes/no.

A name is matched across every class the command covers, so you rarely need `--type` to address one. When
a name matches in two classes, the run stops and names both with their types rather than guessing, and
`--type` is how you say which you meant.

At a terminal that read is the first half of a change — it prints what's there, then asks what it should
be, with the opposite of the current state offered first. Pick `leave it as it is` to stop after the read.
In a non-interactive run it prints what's there and stops, so a script can read a state without being
asked anything.

Leave the name off too and it lists what's there. At a terminal you pick one — type any part of the name
to filter — and are then asked for the new state or value, the same as if you had named it. In a
non-interactive run the list *is* the answer: the names go to stdout and the run exits `0`.

On `connref`, the prompt for the new value is itself a picker: it lists the environment's connections for
that reference's connector, so you pick a connection by its name instead of typing an id. Two further
choices are always on the menu. **Enter a connection id by hand** covers the case the list cannot: a
connection belongs to whoever made it, so one your colleague owns will not appear in yours. **Create a new
connection in the maker portal** opens that environment's new-connection page in your browser and offers to
list again once you are done. If `pac` can't reach the environment, the list comes back empty and you are
asked for the id instead; the run does not fail.

On `toggle` the state comes first, as a shape and a word, then the type, then the name. The list is ordered
suspended, then off, then on, so the ones worth acting on are at the top whatever kind of thing they are:

```text
◐ suspended  workflow  Order - set full date
○ off        flow      [SalesOrderDetail] OnCreate | Create WorkOrder
○ off        rule      show/hide contactpersoon rit bedrijven
● on         bpf       Rijopdracht intake
● on         plugin    Contoso.Plugins.CalculateTax.PostCreate: Create of invoicedetail
```

Because the picker's search matches the whole line, the type is also a filter: type `rule` to see only
business rules, or `off` to see only what is off.

Under `--type`, the type column disappears: it would say the same word on every row.

Without `--type`, `toggle` leaves forms and views out of the list, because they are switched at a release
rather than day to day. A line says how many it left out. Pass `--type form` or
`--type view` to list them, or name one in full: a name always resolves, listed or not.

In the picker, components whose names start with the same text are gathered under a heading, so the part
every sibling repeats is written once and the rows below carry only what differs:

```text
  ○ off  [SalesOrderDetail] OnCreate | Create WorkOrder
  ● on   [Account] OnCreate | Create Contact and set Primary Contact
  DWE_Base.Plugins.SyncOrderLines.
     ● on   OrderLineDeleteGuardPreDeletePlugin: Delete of salesorderdetail
     ● on   OrderLineFromWorkOrderProductPostCreatePlugin: Create of msdyn_workorderproduct
```

A heading is not a component and cannot be picked; only the rows under it can be turned on or off.

Nothing is configured. The shared text is found by cutting names at `.`, `]`, `|` and `:`, so a heading is
never half a word, and a group only forms when it saves more characters than the line its heading costs.
Nine plugin steps sharing a namespace are worth a heading; two flows sharing `[SalesOrderDetail]` are not,
and stay in the list. A solution whose names share nothing gets no headings at all.

Ordering still puts what needs attention first, with a group ranked by the most interesting thing inside
it, since a group is one block and cannot be split across the list. A suspended or off component on its
own sorts above a group that merely contains one.

The state leads because a plugin step is named for its class and message and runs past a hundred
characters, so a state at the end wrapped onto a line of its own. In the picker the shape is coloured too,
green, yellow and red, and because the word is part of the label you can type `off` to filter the list to
the ones that are.

On `set` the
list is names only — a value is printed only when you ask for one by name, so listing a solution never
prints every variable's value at once.

A change made this way writes the environment and not the file, so the next `settings push` puts it back.
When that would happen, the run says so and names the file. Change the file too to make it stick.

### Naming components

Environment variables are addressed by schema name and connection references by logical name. Cloud flows,
classic workflows and plugin steps are addressed by the name a `pull` writes, which is what you should copy
into the file. Display names are never addressable.

Classic workflow names are not guaranteed unique. When a name matches more than one component, the run reports both and changes nothing rather than guessing — rename one of them in the maker portal.

### Standalone

Outside a Flowline project, name the solution:

```bash
flowline settings push https://contoso-test.crm4.dynamics.com/ --solution-name ContosoCustomizations
flowline settings pull https://contoso-test.crm4.dynamics.com/ --from ContosoCustomizations.zip
```

A `--from` that names a zip or unpacked folder takes the solution name from it, and writes the settings file beside it. Role keywords need a project to resolve from, so pass the URL.

Exit codes: `0` when everything applied or was already correct, `18` (Partial Success) when some components failed — the printed counts say how many — `19` (Inconclusive) when none of the declared components exist in the target, which usually means the wrong file or the wrong environment, `15` (Validation Failed) for a refused write, contradictory flags, or a missing *required* argument — omitting the optional component name is not one, it lists instead, and `3` (Not Found) when there is no settings file to apply, or a name matches nothing.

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

No Dataverse call, no authentication, no network. It only writes local files.

### What it does

The command looks for a solution file (`.sln` or `.slnx`), and that one fact decides the rest.

**Found:** the project is named after it and added to it, the same result `clone` and `init` produce. `Contoso.slnx` gives you `WebResources/Contoso.WebResources.csproj` or `Plugins/Contoso.Plugins.csproj`.

**Not found:** it writes `WebResources/WebResources.csproj` or `Plugins/Plugins.csproj`, and warns that it isn't in any solution file. From there:

```bash
cd WebResources && npm install && npm run build
pac auth create --environment <url>          # if you haven't
flowline push <solution> --webresources ./WebResources/dist --env <url>
```

Either way the run says which it was, so you know whether you got a project `push` can find or a folder it cannot.

`scaffold plugins` skips when a plugin project is already there. A solution can hold several plugin projects, so a solution file that already records one doesn't refuse a second; it asks for `--name` to say which one this is.

### Where things land

**The project is written where you are standing.** `scaffold` never moves files somewhere you didn't point it.

**The solution file is searched for upward**, stopping at the project root: the nearest folder holding a `.flowline` or a `.git`. Nothing above that is touched. Same rule as [`sln add`](#sln-add).

The two are independent, so `cd Plugins && flowline scaffold webresources` writes `Plugins/WebResources/` and adds `Plugins/WebResources/Contoso.WebResources.csproj` to the repo root's solution file.

### `--output` and `--name`

`--output` is simply "the folder I'm standing in": the project is written there, and the solution-file search starts there:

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

Adds a `.cdsproj` to the project's solution file. `dotnet sln add` refuses a `.cdsproj`, and exits 0 while doing it, so a script can't even tell it failed ([dotnet/sdk#47638](https://github.com/dotnet/sdk/issues/47638)). Flowline writes the entry itself instead.

```bash
flowline sln add Solution/ContosoSales.cdsproj
```

| Argument | Description |
|---|---|
| `<path>` | Path to the `.cdsproj` to add. A `.csproj` is refused; use `dotnet sln add` for those, which handles them fine. |

`clone` already wires up the `.cdsproj` it creates, so you only need this for a project that didn't come from `clone`: a repo migrating off spkl, Daxif, or PACX, or one assembled by hand.

**Runs standalone.** No `.flowline`, no git repo, no PAC login needed, since it only edits a local file. That's deliberate: the repos that need it are usually the ones not yet set up for Flowline.

It finds the solution file by walking up from where you're standing, so running it from inside `Solution/` works fine. The search stops at the project root, the nearest folder holding a `.flowline` or a `.git`. Same rule as [`scaffold`](#scaffold).

Re-running is safe: a project already in the solution file is reported and skipped, not duplicated.
