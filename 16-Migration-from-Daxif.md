# Migration from Daxif

<!-- Paired with plugin/skills/flowline-migration/SKILL.md's "From Daxif" section. An edit to either side should prompt a check of the other. -->

This guide moves a [Daxif](https://github.com/delegateas/Daxif) project to Flowline. Flowline covers the same
core operations (plugin registration, web resource sync, solution export, pack and import, early-bound
types) as a CLI, with no F# scripts.

---

## What maps to what

| Daxif | Flowline |
|---|---|
| `Plugin.Sync(env, dll, "", solution)` | `flowline push plugins` |
| `WebResource.Sync(env, folder, solution)` | `flowline push webresources` |
| Plugin + web resource sync | `flowline push` |
| `Solution.Export` + `Solution.Extract` | `flowline pull` |
| `Solution.UpdateVersionNumber(...)` | Built into `flowline pull` (`--bump`) |
| `Solution.Pack(...)` | `flowline pack` |
| `Solution.Import(env, zipPath)` | `flowline deploy test` / `flowline deploy prod` |
| `Solution.GenerateCSharpContext(...)` | `flowline generate --generator xrmcontext3` |
| `Plugin.EnableSolutionPluginSteps(...)` | `flowline settings toggle`, or a settings file |
| `Info.RetrieveVersion(env)` | `flowline status` |
| `_Config.fsx` environment definitions | `.flowline` |
| Windows Credential Manager / OAuth config | `pac auth create` |
| Extended Solution (pre/post import) | Built into `flowline deploy`, plus a settings file. See [Extended Solution](#extended-solution) |

---

## Before you start

- [ ] Install PAC CLI: `dotnet tool install --global Microsoft.PowerApps.CLI.Tool`
- [ ] Install Flowline: `dotnet tool install --global Flowline`
- [ ] Authenticate to DEV: `pac auth create --environment https://your-dev.crm4.dynamics.com`
- [ ] Verify: `flowline status`

For CI, use a service principal. See [[03-Authentication#cicd-with-a-service-principal]].

---

## Two phases

**Phase 1: registration.** Convert your plugin classes to Flowline attributes and push to DEV in
standalone mode, from your existing folders. Your export and import scripts keep running.

**Phase 2: project.** Run `flowline clone` to adopt the Flowline project, then `pull`, `pack` and
`deploy` replace the remaining scripts.

Convert the registrations before the first `push plugins`. Push syncs the assembly's steps to its
source: a class without `[Step]` has its steps deleted, including the ones Daxif registered. A class
you convert keeps its steps. Flowline matches them on message, table, stage and mode, and updates
them in place.

---

## Phase 1, step 1: replace plugin registration

Daxif declares steps in the constructor of its `Plugin` base class. Flowline reads attributes on any
class that implements `IPlugin`, directly or through your own base class.

### Install Flowline.Attributes

```bash
dotnet add package Flowline.Attributes
```

Remove the Daxif package once every registration is converted.

### From fluent registration to attributes

```csharp
// Daxif: Plugin base class + fluent API in constructor
public class MyAccountPlugin : Plugin
{
    public MyAccountPlugin()
    {
        RegisterPluginStep<Account>(EventOperation.Update, ExecutionStage.PostOperation, Execute)
            .SetExecutionMode(ExecutionMode.Asynchronous)
            .AddFilteredAttributes(x => x.Address1_City, x => x.Address1_Country)
            .AddImage(ImageType.PreImage, x => x.Address1_Country);
    }

    private void Execute(LocalPluginContext ctx) { ... }
}

// Flowline: attributes on any class that implements IPlugin (directly or via a base class)
[Step("account")]
[Filter("address1_city", "address1_country")]
[PreImage("address1_country")]
public class AccountPostUpdateAsyncPlugin : IPlugin
{
    public void Execute(IServiceProvider sp) { ... }
}
```

### Fluent API to attribute mapping

| Daxif fluent API | Flowline equivalent |
|---|---|
| `RegisterPluginStep<Account>(...)` | `[Step("account")]` |
| `EventOperation.Update` | Class name: `...Update...` |
| `ExecutionStage.PreValidation` | Class name: `...Validation...` |
| `ExecutionStage.PreOperation` | Class name: `...Pre...` |
| `ExecutionStage.PostOperation` | Class name: `...Post...` |
| `SetExecutionMode(Asynchronous)` | Class name: `...Async` suffix |
| `AddFilteredAttributes(x => x.Field)` | `[Filter("field")]` |
| `AddImage(ImageType.PreImage, x => x.Field)` | `[PreImage("field")]` |
| `AddImage(ImageType.PostImage, x => x.Field)` | `[PostImage("field")]` |
| `SetExecutionOrder(1)` | `[Step(..., Order = 1)]` |
| `SetImpersonatingUser(guid)` | `[Step(..., RunAs = "guid")]` |
| `SetDeployment(ServerOnly)` | Not needed. Flowline targets online only |
| `SetDescription(...)` | Not mapped |

### Class naming

Stage and message come from the class name. See [[05-Push-Plugins-and-Custom-APIs]] for the full naming reference.

| Daxif stage + message | Flowline class name |
|---|---|
| `PostOperation` + `Update` + async | `AccountPostUpdateAsyncPlugin` |
| `PreOperation` + `Update` | `AccountPreUpdatePlugin` |
| `PostOperation` + `Create` | `AccountPostCreatePlugin` |
| `PreValidation` + `Delete` | `ContactValidationDeletePlugin` |

Renaming a class gives Dataverse a new plugin type, so its steps are deleted and created again on the
next push. To keep the class name, and the steps, declare stage and message with `[Handles]`:

```csharp
[Step("account")]
[Handles(Message.Update, Stage.PreOperation)]
public class AccountPlugin : IPlugin { ... }
```

### One class, several steps

Daxif's fluent API lets one constructor register several steps:

```csharp
// Daxif: two registrations from one class
public class AccountPlugin : Plugin
{
    public AccountPlugin()
    {
        RegisterPluginStep<Account>(EventOperation.Create, ExecutionStage.Post, Execute);
        RegisterPluginStep<Account>(EventOperation.Update, ExecutionStage.Post, Execute)
            .AddFilteredAttributes(x => x.Name, x => x.CreditLimit);
    }

    private void Execute(LocalPluginContext ctx) { ... }
}
```

Flowline's convention is one class per step. While you migrate, stack `[Handles]` on the same table:

```csharp
// Flowline: temporary multi-step form using stacked [Handles]
[Step("account")]
[Filter("name", "creditlimit")]
[Handles(Message.Create, Stage.PostOperation)]
[Handles(Message.Update, Stage.PostOperation)]
public class AccountPlugin : IPlugin { ... }
```

Every push warns about it until you split the class:

```csharp
[Step("account")]
public class AccountPostCreatePlugin : IPlugin { ... }

[Step("account")]
[Filter("name", "creditlimit")]
public class AccountPostUpdatePlugin : IPlugin { ... }
```

Splitting creates new plugin types, so the next push deletes the old steps and creates new ones. Plan
it for a quiet moment.

### Custom APIs

Daxif uses a `CustomAPI` base class. Flowline uses attributes:

```csharp
// Daxif
public class GetAccountRiskApi : CustomAPI
{
    public GetAccountRiskApi()
        : base(typeof(GetAccountRiskApi))
    {
        RegisterCustomAPI("GetAccountRiskApi", CalculateRisk)
            .EnableCustomization()
            .AddRequestParameter(new CustomAPIConfig.CustomAPIRequestParameter(
                "accountId", RequestParameterType.EntityReference, "account"))
            .AddResponseProperty(new CustomAPIConfig.CustomAPIResponseProperty(
                "riskScore", RequestParameterType.Integer));
    }

    protected void CalculateRisk(LocalPluginContext localContext) { ... }
}

// Flowline
[CustomApi]
[Input("accountId", FieldType.EntityReference, Table = "account")]
[Output("riskScore", FieldType.Integer)]
public class GetAccountRiskApi : IPlugin
{
    public void Execute(IServiceProvider sp) { ... }
}
```

If the live Custom API's name doesn't match what Flowline derives from the class name, pin it with
`UniqueName`, and the existing record is updated in place:

```csharp
// Live Custom API is "dev1_ApproveOrder", but the class doesn't derive to that name
[CustomApi(UniqueName = "dev1_ApproveOrder")]
public class LegacyOrderApprovalPlugin : IPlugin { ... }
```

See [[05-Push-Plugins-and-Custom-APIs#custom-apis]] for the full attribute reference.

### Classes Daxif skipped

Daxif ignores `IPlugin` classes that don't inherit from its `Plugin` base class. Flowline picks them up,
so check the dry run for registrations you didn't expect.

### Push

```bash
flowline push plugins --path ./bin/Release/MyPlugins.dll --solution-name MySolution --env https://your-dev.crm4.dynamics.com --dry-run
```

Check the plan, then run it again without `--dry-run`. See [[04-Command-Reference#standalone-push]].

---

## Phase 1, step 2: push web resources

Daxif and Flowline name web resources the same way, `{prefix}_{SolutionName}/{path}`. A top folder
that starts with a publisher prefix is used as-is, so Daxif's folder keeps its names:

```
webResources/dg_MySolution/js/utils.js  →  dg_MySolution/js/utils.js
```

Push that folder:

```bash
flowline push webresources --path ./webResources --solution-name MySolution --env https://your-dev.crm4.dynamics.com --dry-run
```

Push deletes web resources in the solution that aren't in the folder, so read the plan before you run
it for real.

---

## Phase 1, step 3: replace early-bound type generation

```fsharp
// Daxif: F# script
Solution.GenerateCSharpContext(Env.dev, pathToXrmContext, outputDir,
    solutions = ["MySolution"],
    entities = ["account"; "contact"])
```

```bash
# Flowline
flowline generate --solution-name MySolution --namespace MySolution.Models --extra-tables account,contact --output ./Models --env https://your-dev.crm4.dynamics.com
```

To keep XrmContext's output style, add `--generator xrmcontext3`. In a Flowline project, these options
are saved to `.flowline` and types land in `Plugins/Models/`. See [[11-Generate-Early-Bound-Types]].

---

## Phase 2: adopt the project

Your solution already exists in Dataverse, so use `clone`, not `init`. Clone from each environment
that holds the solution unmanaged, usually PROD and DEV:

```bash
flowline clone MySolution --env https://your-prod.crm4.dynamics.com
flowline clone MySolution --env https://your-dev.crm4.dynamics.com
```

`clone` can't read an environment that holds the solution managed. If you deploy managed, clone DEV
with `--managed`, and add the other URLs to `.flowline` by hand. See
[[02-Project-Configuration#environment-urls]].

`clone` creates `.flowline`, unpacks the solution into `Solution/src/`, and scaffolds the `Plugins`
and `WebResources` projects. Move your plugin code into `Plugins/` and the contents of `webResources/`
into `WebResources/dist/`, keeping the prefixed folders.

Then replace the scripts:

| Daxif script | Flowline command |
|---|---|
| `PluginSyncDev.fsx` | `flowline push plugins` |
| `WorkflowSyncDev.fsx` | `flowline push plugins` (workflow activities in the same assembly) |
| `WebResourceSyncDev.fsx` | `flowline push webresources` |
| `SolutionExportDev.fsx` | `flowline pull` |
| `SolutionExtract.fsx` | `flowline clone` (first time) / `flowline pull` |
| `SolutionPack.fsx` | `flowline pack` |
| `SolutionImportArg.fsx` | `flowline deploy <target>` |
| `GenerateCSharpContext.fsx` | `flowline generate` |
| `SolutionCreateDev.fsx` | `flowline init` |

```fsharp
// Daxif: export, bump, unpack
Solution.UpdateVersionNumber(Env.dev, solution, VersionIncrement.Revision)
Solution.Export(Env.dev, solution, outputDir, managed = false)
Solution.Extract(Path.Daxif.unmanagedSolution, customizationsFolder, xmlMappingFile, projFile)

// Daxif: pack, import
Solution.Pack(outputPath, customizationsFolder, xmlMappingFile, managed = false)
Solution.Import(Env.test, pathToSolutionZip, activatePluginSteps = true, publishAfterImport = true)
```

```bash
# Flowline
flowline pull
flowline deploy test
```

`pull` bumps the patch version by default. `deploy` packs from the committed `Solution/src/`,
activates plugin steps and workflows on import, and publishes an unmanaged import. To build one zip
in CI and import it into several environments, run `flowline pack` and pass the zip to
`deploy --path`. See [[08-Deploy#artifacts]].

---

## Extended Solution

Daxif's Extended Solution wraps the import in pre-import orphan cleanup and post-import state
restoration.

| Extended Solution phase | Flowline equivalent |
|---|---|
| **PreImport**, deleting plugin steps, assemblies and web resources removed from source | Built into `flowline deploy`. Web resources need `--force delete-orphans`, and `--no-delete` only reports. See [[08-Deploy#orphan-cleanup]] |
| **PostImport**, restoring workflow `statecode`/`statuscode` | The state sections of a settings file. See [[09-Settings]] |
| **PostImport**, reassigning workflow owners | `ProcessOwner` in a settings file. See [[09-Settings#process-owner]] |

Apply the settings file in the same run with `flowline deploy test --settings-file <path>`, or after
the deploy with `flowline settings apply test`.

---

## Known gaps

### Data export and import

Daxif has a data migration module (`Data.Export`, `Data.Import`) with GUID remapping, owner
reassignment, delta export and N:N association import. Flowline has no equivalent. Use the
[Configuration Migration Tool](https://learn.microsoft.com/en-us/power-platform/admin/manage-configuration-data)
or [dataverse-utils](https://github.com/delegateas/dataverse-utils).

### TypeScript type generation

`flowline generate` produces C# only. Keep using XrmDefinitelyTyped for TypeScript.
