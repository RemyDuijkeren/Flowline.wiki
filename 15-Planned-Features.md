# Planned Features

Features not yet implemented, ordered by target release.

---

## `flowline push ----pluginFile Plugins.nupkg` — push NuGet packages

Now we can only push plugin DLLs and web resources. We want to support pushing NuGet packages that contain one or more plugins.

---

## `--restore-state` — restore workflow activation after deploy

After `flowline deploy`, workflows (classic processes and Power Automate cloud flows) in the target
environment may be deactivated. Flowline does not currently restore their activation state post-import.

`--restore-state` will re-activate workflows that were active before the import.

**Workaround until then:** re-activate manually via the maker portal or Dataverse API after deploying.

---

## `flowline init` — create publisher and solution from the CLI

Greenfield setup currently requires visiting the maker portal to create a publisher and solution before `flowline clone` can run. `flowline init` will do both from the CLI:

```bash
flowline init ContosoSales --prod https://contoso.crm4.dynamics.com --publisher-prefix cs
```

**Until then:** follow the [Greenfield workflow](01-Getting-Started#greenfield-workflow) in Getting Started — two manual maker portal steps, then `flowline clone`.
