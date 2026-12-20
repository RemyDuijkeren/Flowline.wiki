# Migration from spkl

<!-- Paired with plugin/skills/flowline-migration/SKILL.md's "From spkl" section. An edit to either side should prompt a check of the other. -->

This guide moves an existing [spkl](https://github.com/scottdurow/SparkleXrm/wiki/spkl) project to Flowline. Flowline covers
the same attribute-driven plugin registration and web resource push, plus solution export, deploy and
per-environment settings.

---

## What maps to what

| spkl | Flowline |
|---|---|
| `[CrmPluginRegistration(...)]` | `[Step]`, `[Filter]`, `[PreImage]`, `[PostImage]` |
| `[CrmPluginRegistration("dev1_MyApi")]` on a Custom API | `[CustomApi]` |
| `spkl plugins` | `flowline push plugins` |
| `spkl webresources` | `flowline push webresources` |
| `spkl plugins` + `spkl webresources` | `flowline push` |
| `spkl earlybound` | `flowline generate` |
| `spkl unpack` | `flowline clone` (first time) / `flowline pull` |
| `spkl pack` | `flowline pack` |
| `spkl import` | `flowline deploy` |
| `spkl whoami` | `flowline status` |
| `spkl instrument` | No equivalent |
| `spkl.json` | `.flowline` (environment URLs and generate options) |
| Windows Credential Manager / connection strings | `pac auth create` |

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
standalone mode, from your existing folders. spkl's `unpack` and `import` keep running.

**Phase 2: project.** Run `flowline clone` to adopt the Flowline project, then `pull` and `deploy`
replace the rest of spkl.

Convert the attributes before the first `push plugins`. Push syncs the assembly's steps to its
source: a class without `[Step]` has its steps deleted, including the ones spkl registered. A class
you convert keeps its steps. Flowline matches them on message, table, stage and mode, and updates
them in place.

---

## Phase 1, step 1: replace plugin registration attributes

Flowline splits the single `[CrmPluginRegistration]` attribute into focused attributes, and reads
stage and message from the class name.

### Install Flowline.Attributes

```bash
dotnet remove package spkl
dotnet add package Flowline.Attributes
```

Remove `CrmPluginConfigurationAttribute.cs` if spkl added it to your project.

### Class naming

| Stage | Class name pattern |
|---|---|
| PreValidation | `{Name}Validation{Message}[Plugin]` |
| PreOperation | `{Name}Pre{Message}[Plugin]` |
| PostOperation sync | `{Name}Post{Message}[Plugin]` |
| PostOperation async | `{Name}Post{Message}Async[Plugin]` |

| spkl attribute args | Flowline class name |
|---|---|
| `"Update", PreOperation, Synchronous` | `AccountPreUpdatePlugin` |
| `"Create", PostOperation, Synchronous` | `AccountPostCreatePlugin` |
| `"Delete", PreValidation, Synchronous` | `ContactValidationDeletePlugin` |
| `"Update", PostOperation, Asynchronous` | `InvoicePostUpdateAsyncPlugin` |

Renaming a class gives Dataverse a new plugin type, so its steps are deleted and created again on the
next push. To keep the class name, and the steps, declare message and stage with `[Handles]`:

```csharp
// spkl: any class name, stage in attribute
[CrmPluginRegistration("Update", "account", StageEnum.PreOperation, ExecutionModeEnum.Synchronous, ...)]
public class AccountPlugin : IPlugin { ... }

// Flowline: class name stays, [Handles] declares stage and message
[Step("account")]
[Handles(Message.Update, Stage.PreOperation)]
public class AccountPlugin : IPlugin { ... }
```

### Attribute mapping

#### Basic step

```csharp
// spkl
[CrmPluginRegistration("Update", "account", StageEnum.PreOperation, ExecutionModeEnum.Synchronous,
    "name,creditlimit", "Account Pre Update", 1, IsolationModeEnum.Sandbox)]
public class AccountPlugin : IPlugin { ... }

// Flowline
[Step("account", Order = 1)]
[Filter("name", "creditlimit")]
public class AccountPreUpdatePlugin : IPlugin { ... }
```

#### With images

```csharp
// spkl
[CrmPluginRegistration("Update", "account", StageEnum.PostOperation, ExecutionModeEnum.Synchronous,
    "name", "Account Post Update", 1, IsolationModeEnum.Sandbox,
    Image1Name = "preimage", Image1Type = ImageTypeEnum.PreImage, Image1Attributes = "name,creditlimit",
    Image2Name = "postimage", Image2Type = ImageTypeEnum.PostImage, Image2Attributes = "name,creditlimit")]
public class AccountPlugin : IPlugin { ... }

// Flowline
[Step("account")]
[Filter("name")]
[PreImage("name", "creditlimit")]
[PostImage("name", "creditlimit")]
public class AccountPostUpdatePlugin : IPlugin { ... }
```

#### Async step

```csharp
// spkl
[CrmPluginRegistration("Update", "cr07982_invoice", StageEnum.PostOperation, ExecutionModeEnum.Asynchronous,
    "cr07982_status", "Invoice Post Update Async", 1, IsolationModeEnum.Sandbox,
    DeleteAsyncOperation = true)]
public class InvoicePlugin : IPlugin { ... }

// Flowline: DeleteJobOnSuccess defaults to true
[Step("cr07982_invoice")]
[Filter("cr07982_status")]
public class InvoicePostUpdateAsyncPlugin : IPlugin { ... }
```

### Full attribute mapping reference

| `[CrmPluginRegistration]` property | Flowline equivalent |
|---|---|
| `Message` (1st arg) | Class name (`Pre`, `Post`, `Validation` + message keyword) |
| `EntityLogicalName` (2nd arg) | `[Step("account")]` |
| `Stage` (3rd arg) | Class name keyword |
| `ExecutionMode` (4th arg) | `Async` suffix in class name |
| `FilteringAttributes` (5th arg) | `[Filter("col1", "col2")]` |
| `stepName` (6th arg) | Not needed. Flowline generates step names |
| `ExecutionOrder` (7th arg) | `[Step(..., Order = 1)]` |
| `IsolationMode` (8th arg) | Sandbox only |
| `UnSecureConfiguration` | `[Step(..., Config = "...")]` |
| `SecureConfiguration` | No equivalent. A step with a secure configuration is never deleted by push |
| `Image1Name/Type/Attributes` | `[PreImage("col1", "col2")]` |
| `Image2Name/Type/Attributes` | `[PostImage("col1", "col2")]` |
| `DeleteAsyncOperation` | `[Step(..., DeleteJobOnSuccess = true)]` (default: true) |
| `Description` | Not mapped. Flowline stamps `[flowline]` in the description of steps it creates |
| `Id` (step GUID) | Not needed. Flowline matches a step on message, table, stage and mode |

### One class, several steps

spkl lets you stack `[CrmPluginRegistration]` on one class:

```csharp
// spkl: one class, two step registrations
[CrmPluginRegistration("Create", "account", StageEnum.PostOperation, ExecutionModeEnum.Synchronous,
    null, "Account Post Create", 1, IsolationModeEnum.Sandbox)]
[CrmPluginRegistration("Update", "account", StageEnum.PostOperation, ExecutionModeEnum.Synchronous,
    "name,creditlimit", "Account Post Update", 1, IsolationModeEnum.Sandbox)]
public class AccountPlugin : IPlugin { ... }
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
it for a quiet moment. See [[05-Push-Plugins-and-Custom-APIs#stacking-handles-a-last-resort-for-brownfield-migration]].

### Push

```bash
flowline push plugins --path ./bin/Release/MyPlugins.dll --solution-name MySolution --env https://your-dev.crm4.dynamics.com --dry-run
```

Check the plan, then run it again without `--dry-run`. See [[04-Command-Reference#standalone-push]].

---

## Phase 1, step 2: replace web resource configuration

spkl maps each file to a name in `spkl.json`:

```json
{
  "webresources": [{
    "root": "",
    "solution": "MySolution",
    "files": [
      { "uniquename": "new_/js/utils.js", "file": "js\\utils.js" },
      { "uniquename": "new_mysolution/js/form.js",  "file": "js\\form.js" }
    ]
  }]
}
```

Flowline derives the name from the path, with no mapping file:

```
// a top folder that starts with a publisher prefix is used as-is
new_/js/utils.js              →  new_/js/utils.js
new_mysolution/js/form.js     →  new_mysolution/js/form.js

// anything else gets {prefix}_{SolutionName}/ in front
js/form.js                    →  new_MySolution/js/form.js
```

To keep the names spkl gave your web resources, lay the files out as their unique names, and push
that folder:

```bash
flowline push webresources --path ./webresources --solution-name MySolution --env https://your-dev.crm4.dynamics.com --dry-run
```

Push deletes web resources in the solution that aren't in the folder, so read the plan before you run
it for real.

---

## Phase 1, step 3: replace early-bound type generation

spkl's `earlyboundtypes` section in `spkl.json`:

```json
{
  "earlyboundtypes": [{
    "entities": "account,contact,quote",
    "actions": "dev1_simpleaction",
    "generateOptionsetEnums": true,
    "filename": "EarlyBoundTypes.cs",
    "classNamespace": "TestPlugin"
  }]
}
```

Flowline:

```bash
flowline generate --solution-name MySolution --namespace TestPlugin --extra-tables account,contact,quote --output ./Models --env https://your-dev.crm4.dynamics.com
```

In a Flowline project, the namespace and extra tables are saved to `.flowline`, so later runs are a
plain `flowline generate`, and types land in `Plugins/Models/`. See [[11-Generate-Early-Bound-Types]].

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
and `WebResources` projects. Move your plugin code into `Plugins/` and your web resources into
`WebResources/dist/`, keeping the prefixed folders. From then on:

| Task | Command |
|---|---|
| Push plugins and web resources to DEV | `flowline push` |
| Export DEV into source control | `flowline pull` |
| Build a versioned zip for CI | `flowline pack` |
| Import into an environment | `flowline deploy test` |
| Set connection references, environment variables and flow state | A settings file, applied by `deploy --settings-file` or `settings apply`. See [[09-Settings]] |

Delete `spkl.json` once `flowline push` and `flowline deploy` work.
