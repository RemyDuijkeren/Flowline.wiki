# Push WebResources

`flowline push` syncs `dist/` to Dataverse. It also reads `// flowline:...` comments in your built
files to register Form Event Handlers, Form Library entries, and web resource dependencies.

See [[10-WebResources-Project]] for how to scaffold the project and write the scripts themselves, or
[[05-Push-Plugins-and-Custom-APIs]] for the plugin-side equivalent of this page.

---

## Form event registration

Declare a form event handler with a one-line comment above the handler or at the top of the file:

```javascript
// flowline:onload account "Account Main"
// flowline:onsave account "Account Main"
// flowline:onload account "Account Main" onLoadAccount
// flowline:onload account "Account Main" onLoadAccount(param1,param2)

export function onLoad(executionContext) { ... }
export function onSave(executionContext) { ... }
export function onLoadAccount(executionContext) { ... }
```

Every push adds, updates, or removes the matching Form Event Handler and Form Library entries.

### Syntax

```javascript
// flowline:onload <entity> <form> [order:N][bulkEdit] [Function[(params)]]
// flowline:onsave <entity> <form> [order:N] [Function[(params)]]
// flowline:onchange <entity> <form> <attribute> [order:N] [Function[(params)]]
// flowline:tabstatechange <entity> <form> <tabname> [order:N] [Function[(params)]]
// flowline:onreadystatecomplete <entity> <form> <controlname> [order:N] [Function[(params)]]
```

`onchange`, `tabstatechange`, and `onreadystatecomplete` each wire up one extra thing (a field, a
tab, or an IFRAME control) and take one extra token identifying it:

```javascript
// flowline:onchange account "Account Main" creditlimit
export function onChangeCreditlimit(executionContext) { ... }

// flowline:tabstatechange account "Account Main" Summary
export function tabStateChangeSummary(executionContext) { ... }

// flowline:onreadystatecomplete account "Account Main" myFrame
export function onReadyStateCompleteMyFrame(executionContext) { ... }
```

- `<entity>`: the table's logical name (e.g. `account`).
- `<form>`: the form's display name, exactly as it appears in the form editor. Quote it if it
  contains spaces: `"Account Main"`.
- `<attribute>`: `onchange` only. The field's logical name (e.g. `creditlimit`).
- `<tabname>`: `tabstatechange` only. The tab's control's Name as it appears in the form editor's control properties.
- `<controlname>`: `onreadystatecomplete` only. The IFRAME control's Name as shown in the form
  editor's control properties. The form editor always renders `IFRAME_` as a fixed prefix there, so
  you can write just the suffix (`myFrame`) or the full id (`IFRAME_myFrame`), and both resolve to the
  same control.
- `Function`: optional. The default is one rule for every directive: **camelCase the directive
  token, then append the PascalCased scope token**, giving `onChange<Attribute>`,
  `tabStateChange<TabName>`, `onReadyStateComplete<ControlName>`, and `onLoad`/`onSave` with nothing
  appended. For `onchange` only, the attribute's publisher prefix is stripped first, so
  `new_credit_limit` gives `onChangeCreditLimit`. Name the function explicitly to use a different
  exported one.
- `(param1,param2)`: optional comma-separated parameter list passed to the handler, same as the
  Dataverse form editor's own "Comma separated list of parameters" field.
- Only **Main** and **Quick Create** forms are supported.
- Multiple annotations per file are allowed, anywhere in the file.
- Also recognized: `//! flowline:onload ...` and `/*! flowline:onload ... */` (same for the other
  directives). The `!` forms survive minification, same as `flowline:depends`.

> Modifiers go between the scope token and the function name: `[bulkEdit]` (`onload` only, also runs the handler during bulk edit form) or `[order:N]`
> (forces run order when multiple handlers share an event, lower `N` first).

### If a form gets renamed

Renaming a form in the maker portal doesn't touch your annotation, so the next push fails with
`form '<form>' not found for entity '<entity>'`. Update the annotation to the new form name and push again.

---

## Web resource dependencies

Declare a [web resource dependency](https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/web-resource-dependencies)
anywhere in the file, preferably at the top:

```javascript
// flowline:depends av_ext/shared-library.js

export function onLoad(executionContext) { ... }
```

`flowline push` reads these annotations and registers the dependency in Dataverse. During
`flowline deploy`, any resource listed in a `// flowline:depends` annotation is protected from
orphan cleanup, even if it's absent from your local solution.

### Referencing a resource another solution owns

Flowline will not push a web resource that a different solution already owns. If a local file's
logical name matches a resource owned elsewhere, the push fails before anything is written:

```
✗ 'lib/validation.js': 'dh_/lib/validation.js' is already owned by 'ContosoCore' —
  cross-solution co-management isn't supported. Reference it with // flowline:depends instead.
```

To depend on a shared resource without owning it, declare it and keep the file out of your web
resource folder:

```javascript
// flowline:depends dh_/lib/validation.js

export function onLoad(executionContext) { ... }
```

If the file is still in your folder, it's skipped with a warning:

```
! 'dh_/lib/validation.js' is owned by 'ContosoCore' — not pushed.
  The dependency's declared, so the file isn't needed in WebResources/dist/. Remove it.
```

Use a **fully qualified** name when the target lives in another solution. A bare filename only works
when it resolves to exactly one resource Flowline can see.

### Syntax

- One logical name per line: `// flowline:depends <webresource-logical-name>`.
- The logical name can include path separators: `av_ext/lib.js`, `av_ext/strings.1033.resx`.
- Multiple annotations per file are allowed, anywhere in the file.
- Also recognized: `//! flowline:depends <name>` and `/*! flowline:depends <name> */`. Use the `/*! */` form if your minifier strips comments.

### RESX localization files

RESX files in your project that share a base name with a script are automatically registered as
dependencies of that script, with no annotation required:

| Local file                      | Auto-matched to          |
|---------------------------------|--------------------------|
| `dist/av/AccountForm.1033.resx` | `dist/av/AccountForm.js` |
| `dist/av/AccountForm.1041.resx` | `dist/av/AccountForm.js` |

Matching is on the exact base name, regardless of folder depth:

- **One match found**: RESX registered as a dependency automatically.
- **No match**: Flowline warns and skips. Use an explicit `// flowline:depends` annotation instead.
- **Multiple matches**: Flowline warns and skips. Use an explicit annotation to name the target.

If you reference a bare RESX name without an LCID suffix (e.g., `// flowline:depends av_ext/strings.resx`),
Flowline expands it to all matching `*.1033.resx`, `*.1041.resx`, etc. variants present in the
combined local and Dataverse resource set.

---

## File type detection

The web resource type comes from the file extension. For a file with no extension, or one Dataverse
doesn't recognize, Flowline guesses the type and warns you to rename it. If it can't, the push fails.

---

## Push

`flowline push` builds the project, then makes Dataverse match `dist/` exactly.

```bash
flowline push --scope webresources
```

Or push everything (plugins + web resources) in one step:

```bash
flowline push
```

The build runs `npm run build` through `dotnet build`. `--no-build` pushes the existing `dist/` instead.

See [[04-Command-Reference#push]] for all push options including `--dry-run` and `--no-delete`.
