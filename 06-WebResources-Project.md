# WebResources Project

`flowline clone` and `flowline init` scaffold a `WebResources/` project alongside your `Plugins/`
project. It contains the JavaScript or TypeScript source, a [Rollup](https://rollupjs.org/) build pipeline, and the `dist/`
folder that `flowline push` deploys to Dataverse.

---

## Project structure

```
WebResources/
├── 📂 src/
│   ├── 📂 modules/           ← shared code, imported by entry points
│   │   └── 📜 common.ts
│   ├── 📜 account.ts         ← entry point (one per form/ribbon)
│   └── 📜 contact.ts
├── 📂 public/                ← static files copied to dist/ unchanged
│   ├── 📂 images/            
│   └── 📜 *.html
├── 📂 dist/                  ← build output (gitignored) — synced by flowline push
├── 📜 eslint.config.mjs      ← ESLint config
├── 📜 package.json           ← npm config, packages, run scripts
├── 📜 rollup.config.mjs      ← Rollup config
├── 📜 tsconfig.json          ← TypeScript config
└── 📜 WebResources.csproj    ← .NET project file
```

This structure is just an easy starting point but it is up to you to modify it. Flowline only looks in the `dist/` folder to [push the web resources](#deploying). You can change anything about the structure or build process, see [Using a different build tool](#using-a-different-build-tool).

---

## Setup

Node.js must be installed. Restore packages once after cloning:

```bash
npm install
```

To update packages to their latest versions:

```bash
npm update
```

---

## Building

```bash
npm run build
```

Or via .NET — the `WebResources.csproj` wires Rollup into MSBuild, so `dotnet build` triggers
`npm run build` automatically. Rollup decides what to rebuild:

```bash
dotnet build
```

`npm run build` does two things in sequence:

1. **`build:static`** — copies `public/` to `dist/` unchanged (images, HTML)
2. **`build:js`** — runs Rollup, compiles every `.ts`/`.js` in `src/` to an IIFE in `dist/`

`flowline push --scope webresources` builds the project, then syncs `dist/` to Dataverse.

If you already built and tested, `flowline push --scope webresources --no-build` skips the build and
pushes the existing `dist/`. Either way, push refuses to run when `dist/` is missing or empty — an empty folder
 would delete every web resource in the solution.

---

## Writing scripts

You can write scripts in **TypeScript** or plain **JavaScript** — whichever you prefer. The scaffold
uses TypeScript by default, but Rollup handles `.js` files identically. Mix and match freely.

### ES modules

Write each script as an [ES module](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules).
ES modules are the modern JavaScript way to split code across files: you `export` what should be
accessible from outside, and `import` what you need from other files. Functions without `export` are
private to that file.

For Dataverse, any function you want to register as an event handler (like `onLoad`, `onSave`,
`onChange`) must be exported:

```typescript
// src/account.ts
import { hide } from './modules/common'

export function onLoad(executionContext: Xrm.Events.EventContext): void {
    const formContext = executionContext.getFormContext();
    hide('fax', formContext);
}

// not exported — only used internally
function formatName(name: string): string {
    return name.trim();
}
```

The same in plain JavaScript:

```javascript
// src/account.js
import { hide } from './modules/common.js'

export function onLoad(executionContext) {
    const formContext = executionContext.getFormContext();
    hide('fax', formContext);
}
```

Register `Account.onLoad` as the event handler in the Dataverse form editor.

### Entry points

Every `.ts` or `.js` file directly in `src/` is treated as an entry point — Rollup compiles it to
a separate `.js` file in `dist/`:

```
src/account.ts          →  dist/account.js
src/account-ribbon.ts   →  dist/account-ribbon.js
src/contact.ts          →  dist/contact.js
```

Files in `src/modules/` are shared code — they are imported by entry points but not compiled as 
standalone bundles.

### Shared code

Put utilities in `src/modules/`. They are plain ES modules — import and export normally:

```typescript
// src/modules/common.ts
export function hide(field: string, formContext: Xrm.FormContext): void {
    formContext.getControl(field)?.setVisible(false);
}
```

### IIFE output and Dataverse event handlers

Dataverse web resources run in the browser as plain `<script>` tags — they do not support ES modules
natively. Rollup solves this by bundling your ES module source into an
[IIFE](https://developer.mozilla.org/en-US/docs/Glossary/IIFE) (Immediately Invoked Function
Expression): a self-contained bundle that exposes your exported functions as a global variable,
without polluting the rest of the page. If you want to understand IIFEs more deeply, [this article
by Chandra Gundamaraju](https://medium.com/@vvkchandra/essential-javascript-mastering-immediately-invoked-function-expressions-67791338ddc6) is a good starting point.

Rollup derives the global variable name from the filename, converted to PascalCase:

| File | Global name | Dataverse event handler |
|---|---|---|
| `account.ts` | `Account` | `Account.onLoad` |
| `account-ribbon.ts` | `AccountRibbon` | `AccountRibbon.onSave` |
| `contact.ts` | `Contact` | `Contact.onLoad` |

To add a namespace prefix (`MyCompany.Account.onLoad`), set `namespacePrefix` in `rollup.config.mjs`:

```js
const namespacePrefix = 'MyCompany.'; // don't forget the trailing dot
```

---

## Dependency annotations

When a script depends on another web resource — for example, a shared utility, a library from
another solution, or an entry point that loads after a dependency — declare it anywhere in the file:

```javascript
// flowline:depends av_ext/shared-library.js

export function onLoad(executionContext) { ... }
```

`flowline push` reads these annotations and registers the dependency in Dataverse so the platform
loads resources in the correct order. During `flowline deploy`, any resource listed in a
`// flowline:depends` annotation is protected from orphan cleanup — it will not be deleted even if
it is absent from your local solution.

### Syntax

- One logical name per line: `// flowline:depends <webresource-logical-name>`.
- The logical name includes path separators: `av_ext/lib.js`, `av_ext/strings.1033.resx`.
- Multiple annotations per file are allowed, anywhere in the file; duplicates across files are deduplicated automatically.
- Also recognized: `//! flowline:depends <name>` and `/*! flowline:depends <name> */` to help with survival during minification. The last form is the best to survive minification where a plain `//` comment would be stripped.

### RESX localization files

RESX files in your project that share a base name with a script are automatically registered as
dependencies of that script — no annotation required:

| Local file | Auto-matched to |
|---|---|
| `dist/av/AccountForm.1033.resx` | `dist/av/AccountForm.js` |
| `dist/av/AccountForm.1041.resx` | `dist/av/AccountForm.js` |

This covers the common pattern where a form script uses localized strings — Dataverse must load
the RESX before the script runs. Auto-detection works on exact base-name matches regardless of
folder depth:

- **One match found** — RESX registered as a dependency automatically.
- **No match** — Flowline warns and skips. Use an explicit `// flowline:depends` annotation instead.
- **Multiple matches** — Flowline warns and skips. Use an explicit annotation to name the target.

If you reference a bare RESX name without an LCID suffix (e.g., `// flowline:depends av_ext/strings.resx`),
Flowline expands it to all matching `*.1033.resx`, `*.1041.resx`, etc. variants present in the
combined local and Dataverse resource set.

---

## Static files

Place images, HTML, and other static assets in `public/`. They are copied to `dist/` unchanged on
every build, preserving the folder structure:

```
public/images/logo.png  →  dist/images/logo.png
public/help.html        →  dist/help.html
```

**No bundler? No problem.** If you prefer plain JavaScript the old-fashioned way — no modules, no
build step — just put your `.js` files in `public/` and ignore `src/` entirely. They are copied
to `dist/` as-is and deployed by `flowline push`. No Rollup, no TypeScript, no `npm run build:js`
involved.

---

## TypeScript and linting

The template ships with strict TypeScript (`strict: true`, target ES2022) and
`@microsoft/eslint-plugin-power-apps` — a Microsoft ESLint plugin that catches deprecated and
unsupported Dataverse API usage at build time. Errors block the build; warnings surface in the
output but do not block.

Key rules enforced:

| Rule | Level | What it catches |
|---|---|---|
| `avoid-2011-api` | error | Deprecated 2011-era APIs |
| `use-async` | error | Synchronous XHR calls |
| `use-global-context` | error | `Xrm.Page` instead of `executionContext` |
| `use-org-setting` | error | Hard-coded org-specific values |
| `avoid-browser-specific-api` | error | Chrome/Edge-only APIs |
| `avoid-modals` | warn | Deprecated `alert`/`confirm` dialogs |

If you write plain JavaScript and don't want TypeScript, remove `@rollup/plugin-typescript` and
`tsconfig.json` and update `rollup.config.mjs` to drop the TypeScript plugin.

---

## Deploying

Once built, `flowline push` syncs `dist/` to Dataverse:

```bash
npm run build
flowline push --scope webresources
```

Or push everything (plugins + web resources) in one step:

```bash
dotnet build
flowline push
```

See [[03-Command-Reference#push]] for all push options including `--dry-run` and `--no-delete`.

---

## Using a different build tool

### Why the scaffold uses Rollup

Rollup is a good fit for Dataverse web resources for a few specific reasons:

- **Named IIFE output.** Rollup can bundle ES module source into an IIFE with a named global
  (`Account`, `AccountRibbon`) derived from the filename. That is exactly what Dataverse expects —
  a global variable with exported functions as properties. Most other bundlers target either
  ES modules (not supported in Dataverse `<script>` tags) or anonymous bundles.
- **Auto-discovers entry points.** `rollup.config.mjs` scans `src/` with `fs.readdirSync` — adding
  a new `contact.ts` file is automatically picked up without touching config.
- **TypeScript and ESLint at build time.** `@rollup/plugin-typescript` and `@rollup/plugin-eslint`
  run the Power Apps lint rules as part of the bundle step, so violations surface during `dotnet build`.
- **Minimal config.** For straightforward bundling with no dev server or HMR needed, Rollup stays
  out of the way. Vite builds on Rollup but adds complexity (dev server, module graph) that serves
  no purpose for Dataverse web resources.

### Swapping the build tool

You can replace Rollup with any tool — Vite, esbuild, Webpack, or plain `tsc`. The only contract
is that `npm run build` populates `dist/` with the files to deploy. `WebResources.csproj` calls
`npm run build`; it does not care what runs inside it.

To switch:

1. Replace `rollup.config.mjs` and update `devDependencies` in `package.json` with your preferred tool.
2. Update the `build:js` script in `package.json` to call your tool instead of `rollup --config`.
3. Ensure your tool outputs IIFE bundles to `dist/` with PascalCase global names, or adjust your
   Dataverse event handler registrations to match whatever output format you choose.

The `build:static` script (copies `public/` to `dist/`) is independent and can stay as-is or be
folded into your build tool's config.
