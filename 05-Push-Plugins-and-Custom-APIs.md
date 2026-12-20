# Push Plugins and Custom APIs

Flowline uses source-only NuGet package `Flowline.Attributes` to register Dataverse plugin steps and Custom APIs.
`clone` and `init` add it to the Plugins project they create. To add it to another project:

```bash
dotnet add package Flowline.Attributes
```

The attributes compile into your assembly, so no extra DLL ships.

`flowline push` reads your compiled assembly and creates or updates the registrations in Dataverse.

---

## Plugin steps

Flowline registers **[exactly one](#why-one-class-per-step)** plugin step per `IPlugin` class.

The _message, stage, and processing mode_ come from the **class name**; the _table and options_ come from **attributes**.

Any class that implements `IPlugin`, directly or through your own base class, is eligible.

### Class naming convention

```
{DescriptiveName}{Stage keyword}{Message}[Async][Plugin]
```

| Class name                         | Message | Stage         | Mode         |
|------------------------------------|---------|---------------|--------------|
| `SetNamePostCreatePlugin`          | Create  | PostOperation | Synchronous  |
| `RecalculateTotalsPreUpdatePlugin` | Update  | PreOperation  | Synchronous  |
| `OwnershipValidationDeletePlugin`  | Delete  | PreValidation | Synchronous  |
| `NotifyPostUpdateAsyncPlugin`      | Update  | PostOperation | Asynchronous |

The `{DescriptiveName}` describes what the plugin does, it can have the table name but it doesn't need to. The table is declared on `[Step]`.

`{Stage keyword}` is **Pre**, **Post** or **Validation** (PreOperation, PostOperation, PreValidation). Add `Async` for an asynchronous step.

`{Message}` is the Dataverse message name, case-sensitive and exact. See [Available events](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/event-framework#available-events).

Classes without `[Step]` are skipped for step registration. Classes with `[Step]` must follow the naming convention. Flowline fails fast when it cannot parse the stage and message, or when invalid combinations are used.

**Brownfield class names.** If you can't rename an existing class, use `[Handles]`. See [below](#handles-the-brownfield-escape-hatch).

---

### `[Step]`, required

Specifies the table logical name. Without it, Flowline ignores the class.

```csharp
[Step("account")]
public class SetNamePostCreatePlugin : IPlugin { ... }
```

**Use the early-bound constant instead of a string literal** when the table has a generated type. `flowline generate` emits `EntityLogicalName` as a `const string`, so it is legal in an attribute. Typos become compile errors, and Find All References tells you which plugins touch a table:

```csharp
[Step(SalesOrderDetail.EntityLogicalName)]
public class OrderLineDeleteGuardPreDeletePlugin : IPlugin { ... }
```

See [Generate Early-Bound Types](11-Generate-Early-Bound-Types).

**Registering on all tables:** pass `"none"` explicitly:

```csharp
[Step("none")]
public class GlobalPreCreatePlugin : IPlugin { ... }
```

Optional named properties:

| Property             | Type      | Default | Description                                                                                     |
|----------------------|-----------|---------|-------------------------------------------------------------------------------------------------|
| `Order`              | `int`     | `1`     | Execution order when multiple steps fire on the same event. Lower runs first.                   |
| `RunAs`              | `string?` | `null`  | GUID of the `systemuser` to impersonate. `null` runs as the calling user.                       |
| `Config`             | `string?` | `null`  | Passed to the plugin constructor as `unsecureConfig`.                                           |
| `Description`        | `string?` | `null`  | Description shown in the Plugin Registration Tool.                                              |
| `DeleteJobOnSuccess` | `bool`    | `true`  | Delete the `AsyncOperation` job record on success. Async steps only.                            |
| `SecondaryTable`     | `string?` | `null`  | Secondary table for Associate / Disassociate steps. Pass `"none"` to match any secondary table. |

---

### `[Filter]`, optional but strongly recommended on Update steps

Limits the step to fire only when at least one of the listed columns is included in the operation. Without `[Filter]`, an Update step fires on **every** update to the table. Flowline warns if you omit it on an Update step.

```csharp
[Step("account")]
[Filter("name", "creditlimit")]
public class RecalculateTotalsPreUpdatePlugin : IPlugin { ... }
```

Use `nameof` with early-bound classes for compile-time safety:

```csharp
[Filter(nameof(Account.name), nameof(Account.creditlimit))]
```

> `[Filter]` only applies to Update steps. Using it on any other message is an error.

---

### `[PreImage]` and `[PostImage]`, optional

Register snapshots of the record before and after the operation.

**Availability by message and stage:**

|                  | PreImage      | PostImage          |
|------------------|---------------|--------------------|
| `Create`         | Not available | PostOperation only |
| `CreateMultiple` | Not available | PostOperation only |
| `Update`         | Any stage     | PostOperation only |
| `UpdateMultiple` | Any stage     | PostOperation only |
| `Delete`         | Any stage     | Not available      |

`Assign`, `DeliverIncoming`, `DeliverPromote`, `Merge`, `Route`, `Send`, and `SetState` also support
images. Any other message is an error.

Violations are errors, and Flowline throws during `flowline push`.

List only the columns your plugin needs. Omitting them fetches all columns.

```csharp
[Step("account")]
[Filter("name", "creditlimit")]
[PreImage("name", "creditlimit")]
[PostImage("name", "creditlimit")]
public class RecalculateTotalsPostUpdatePlugin : IPlugin
{
    public void Execute(IServiceProvider sp)
    {
        var ctx       = (IPluginExecutionContext)sp.GetService(typeof(IPluginExecutionContext));
        var preImage  = ctx.PreEntityImages["preimage"];
        var postImage = ctx.PostEntityImages["postimage"];
    }
}
```

Default aliases are `"preimage"` and `"postimage"`. Override `Alias` when migrating from a step with a different alias:

```csharp
[PreImage(Alias = "legacy_pre")]  // retrieve with: ctx.PreEntityImages["legacy_pre"]
```

**One image per type.** A class takes at most one `[PreImage]` and one `[PostImage]`, so declare all
the columns you need on that single image. Renaming `Alias` or changing the column list updates the
same image in place.

---

### `[Handles]`, the brownfield escape hatch

When a class name doesn't follow the naming convention, use `[Handles]` to declare message and stage explicitly:

```csharp
[Step("account")]
[Handles(Message.Update, Stage.PreOperation)]
public class AccountPlugin : IPlugin { ... }

// Async
[Step("account")]
[Handles(Message.Create, Stage.PostOperationAsync)]
public class AccountPlugin : IPlugin { ... }

// Custom API message
[Step("account")]
[Handles("mynamespace_MyAction", Stage.PostOperation)]
public class AccountPlugin : IPlugin { ... }
```

`[Handles]` requires `[Step]` to be present.

#### Stacking `[Handles]`, a last resort for brownfield migration

Stack `[Handles]` when you're migrating from a tool where one class handled several steps and
splitting it right now isn't feasible. Each `[Handles]` produces one step, and `push` warns about the
multi-step pattern. Split into named subclasses as soon as the migration window allows.

> [!CAUTION]
> All stacked handles share the same `[Step]`, which sets the primary table. Steps firing on
> **different primary tables** need separate classes.

```csharp
// Valid — both steps fire on the same table ("account")
[Step("account")]
[Handles(Message.Create, Stage.PostOperation)]
[Handles(Message.Update, Stage.PostOperation)]
public class AccountPlugin : IPlugin { ... }
```

`[Filter]`, `[PreImage]`, and `[PostImage]` are applied per-step based on message compatibility.

**Splitting changes step names.** The next push deletes the old steps and creates new ones, so plan for a maintenance window.

---

### Associate / Disassociate

Use `SecondaryTable` on `[Step]` to scope the step to a specific secondary table:

```csharp
// Fires when a contact is associated with any record type
[Step("contact", SecondaryTable = "none")]
public class ContactPreAssociatePlugin : IPlugin { ... }

// Fires only when a contact is associated with an account
[Step("contact", SecondaryTable = "account")]
public class ContactAccountPreAssociatePlugin : IPlugin { ... }
```

On Associate/Disassociate steps, pass `"none"` to match any secondary table.

---

### Plugin Lifecycle

On every `flowline push`:

- **Plugin types** are created for every public `IPlugin` or `CodeActivity` class, and deleted when the class is removed.
- **Steps** are created or updated for every class with `[Step]`, and deleted when `[Step]` is removed or the class is deleted.

Steps created by Flowline are stamped with `[flowline]` in their description, visible in Plugin Registration Tool.

**Step identity.** Renaming a class or its namespace registers a new plugin type, so the next push
deletes the old steps and creates new ones. Keep the name and declare message and stage with
[`[Handles]`](#handles-the-brownfield-escape-hatch) to avoid that. Changing the message, table, stage,
or mode is a different registration too, so the step is deleted and recreated.

Use `--no-delete` to suppress all deletions for a run. Use `--dry-run` to preview changes without applying them.

---

## Custom APIs

Add `[CustomApi]` to an `IPlugin` class to register it as a Custom API.

### Class naming

Flowline strips the `Api`, `CustomApi`, or `Plugin` suffix and prefixes the result with the solution's publisher prefix:

| Class name                  | Unique name           |
|-----------------------------|-----------------------|
| `GetAccountRiskApi`         | `av_GetAccountRisk`   |
| `SendNotificationCustomApi` | `av_SendNotification` |
| `ApproveOrderPlugin`        | `av_ApproveOrder`     |

### `[CustomApi]`, required

Without arguments, registers a **global API** that isn't tied to any table:

```csharp
[CustomApi]
public class SendNotificationApi : IPlugin { ... }
```

Pass a table logical name for **entity binding**:

```csharp
[CustomApi("salesorder")]
public class ApproveOrderApi : IPlugin
{
    public void Execute(IServiceProvider sp)
    {
        var ctx     = (IPluginExecutionContext)sp.GetService(typeof(IPluginExecutionContext));
        var orderId = ((EntityReference)ctx.InputParameters["Target"]).Id;
    }
}
```

Pass `TableCollection` for **entity collection binding**, where the API operates on a set of records rather than one:

```csharp
[CustomApi(TableCollection = "invoice")]
public class BulkApproveApi : IPlugin { ... }
```

`Table` and `TableCollection` are mutually exclusive: an API binds to a single record or to a collection, never both. Setting both fails the push.

Both take any `const string`, so the early-bound constant works here as well:

```csharp
[CustomApi(SalesOrder.EntityLogicalName)]
public class ApproveOrderApi : IPlugin { ... }

[CustomApi(TableCollection = Invoice.EntityLogicalName)]
public class BulkApproveApi : IPlugin { ... }
```

Optional named properties:

| Property           | Type              | Default            | Description                                                                                                                             |
|--------------------|-------------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| `IsFunction`       | `bool`            | `false`            | `true` = Function (HTTP GET). `false` = Action (HTTP POST).                                                                             |
| `IsPrivate`        | `bool`            | `false`            | Hides the API from the OData catalog.                                                                                                   |
| `AllowedStepType`  | `AllowedStepType` | `None`             | Whether third parties can register plugin steps on this API.                                                                            |
| `DisplayName`      | `string?`         | class name split   | Shown in solution explorer.                                                                                                             |
| `Description`      | `string?`         | `null`             | Shown in solution explorer.                                                                                                             |
| `ExecutePrivilege` | `string?`         | `null`             | Privilege required to call this API.                                                                                                    |
| `UniqueName`       | `string?`         | class name derived | Overrides the unique name. **Complete** name, publisher prefix included (e.g. `"dev1_MyCustomApi"`). See [Class naming](#class-naming). |

### `[Input]` and `[Output]`

Declare Custom API parameters on the class:

```csharp
[CustomApi]
[Input("accountId",      FieldType.EntityReference, Table = "account")]
[Input("includeHistory", FieldType.Boolean, IsOptional = true)]
[Output("riskScore",     FieldType.Integer)]
[Output("riskLabel",     FieldType.String)]
public class GetAccountRiskApi : IPlugin
{
    public void Execute(IServiceProvider sp)
    {
        var ctx = (IPluginExecutionContext)sp.GetService(typeof(IPluginExecutionContext));

        var accountId   = (EntityReference)ctx.InputParameters["accountId"];
        var withHistory = ctx.InputParameters.Contains("includeHistory")
                          && (bool)ctx.InputParameters["includeHistory"];

        ctx.OutputParameters["riskScore"] = ComputeScore(accountId, withHistory);
        ctx.OutputParameters["riskLabel"] = "High";
    }
}
```

`[Input]` properties:

| Property      | Type        | Default    | Notes                                                    |
|---------------|-------------|------------|----------------------------------------------------------|
| `Name`        | `string`    | none       | Key in `context.InputParameters`. Convention: camelCase. |
| `Type`        | `FieldType` | none       | See type table below.                                    |
| `IsOptional`  | `bool`      | `false`    | Check `Contains("name")` before reading when `true`.     |
| `Table`       | `string?`   | `null`     | Required when type is `EntityReference` or `Entity`.     |
| `DisplayName` | `string?`   | name split | Shown in solution explorer.                              |
| `Description` | `string?`   | `null`     |                                                          |

`[Output]` has the same properties except `IsOptional`.

### Supported field types

| C# type in `Execute` | `FieldType`        |
|----------------------|--------------------|
| `bool`               | `Boolean`          |
| `DateTime`           | `DateTime`         |
| `decimal`            | `Decimal`          |
| `Entity`             | `Entity`           |
| `EntityCollection`   | `EntityCollection` |
| `EntityReference`    | `EntityReference`  |
| `float` / `double`   | `Float`            |
| `int`                | `Integer`          |
| `Money`              | `Money`            |
| `OptionSetValue`     | `Picklist`         |
| `string`             | `String`           |
| `string[]`           | `StringArray`      |
| `Guid`               | `Guid`             |

### Custom API Lifecycle

- **Created** when a class with `[CustomApi]` has no matching unique name in Dataverse.
- **Updated** when mutable fields change (`DisplayName`, `Description`, `IsPrivate`, `ExecutePrivilege`).
- **Deleted and recreated** when an immutable field changes (binding type, `IsFunction`, `AllowedStepType`, or a parameter's type or optionality). Flowline warns before doing this.
- **Deleted** when the class or `[CustomApi]` is removed, provided the live record's implementation is a plugin type this push owns. A Custom API that points at a plugin type from another project, or at nothing at all, is left alone. See [What push deletes, with several projects](#what-push-deletes-with-several-projects).

The `--no-delete` flag suppresses deletions the same way it does for steps.

---

## Why one class per step

It keeps `[Filter]` and images unambiguous, and error logs name the exact plugin that threw. Put shared logic in a base class and declare one leaf class per step:

```csharp
public abstract class AccountSavePlugin : IPlugin
{
    public void Execute(IServiceProvider sp) { /* shared logic */ }
}

[Step("account")]
public class AccountPreCreatePlugin : AccountSavePlugin { }

[Step("account")]
public class AccountPreUpdatePlugin : AccountSavePlugin { }

// Same pattern for multiple entities:
[Step("contact")]
public class ContactPreCreatePlugin : AccountSavePlugin { }
```

---

## One assembly for everything

Flowline supports `IPlugin` classes, `CodeActivity` workflow activities, and `[CustomApi]` classes all in the same assembly. One `Plugins` project, one build output (a classic `.dll` or a NuGet `.nupkg` package, see [`PluginPackageMode`](04-Command-Reference#push)), one `flowline push`. You can split it; see [More than one plugin project](#more-than-one-plugin-project).

> `CodeActivity` classes need the classic `.dll` path. If a `.nupkg` build contains one, `push` rejects it and names the type; move workflow activities to a separate project built as a `.dll` (or force `PluginPackageMode: Dll` for that project).

This also means:
- No separate early-bound types project. Generated classes live directly in `Plugins/`.
- No ILMerge. External references are resolved normally by the build.

---

## More than one plugin project

A solution can hold several plugin projects, and one `flowline push` registers all of them. Each gets its own assembly, plugin types, steps, and Custom APIs under the same Dataverse solution.

There's nothing to configure. Every project in the solution file whose build output has `IPlugin` or `CodeActivity` types is a plugin project; the rest are skipped. `--verbose` shows what was skipped and why.

Folder, project and assembly names are yours, as long as the solution file references the project.

**Renaming an existing project** changes the assembly's identity as far as Dataverse is concerned. It registers as a new assembly, and the old one and its steps stay behind as orphans. `push` reports them; `--force delete-orphans` clears them. Steps and Custom APIs re-derive from your source attributes, so nothing is lost.

**When to split:** business areas that change on different cadences, or workflow activities that need the `.dll` path while the rest uses `.nupkg`.

### What push deletes, with several projects

`push` removes registrations that no longer have source behind them. Custom APIs follow different rules from assemblies and steps.

**Assemblies and steps.** Anything in the solution that no discovered project produces is an orphan. It's reported on every push, and deleted only with `--force delete-orphans`.

**Adding or removing a plugin project in a `.nupkg` package.** Both work. `push` handles the registration either way, names the assembly it acted on, and `--dry-run` previews it first.

> **Adding a project to an existing package needs the same fix in every environment.** Solution import doesn't register the added assembly either, so it doesn't travel with the next `deploy`. `push` warns when it fires, and `deploy` reports the missing registration in any target it finds one in (exit `21`, see [[08-Deploy#package-assembly-check]]).

**Orphans left behind by a `.nupkg` project.** An assembly belonging to a plugin package can't be deleted on its own. When every assembly a package owns is an orphan, `--force delete-orphans` deletes the package and the assemblies go with it. When the package still owns something live, `push` leaves it alone and names it. Remove that package yourself once you're sure.

**Custom APIs** are deleted only when `push` owns their plugin type:

| The API's implementation | What push does |
|---|---|
| A plugin type this push owns, and source no longer declares the API | Deleted |
| A plugin type this push doesn't own | Never deleted, with or without `--force`. `--verbose` says why it was left |
| Nothing, no plugin type set | Left alone; deleted only with `--force delete-orphans` |

**Push the whole solution, not a subset.** All projects in the solution are pushed together.

**One failure stops the run.** If a project fails, the error names it and lists which assemblies already landed. Fix it and push again.
