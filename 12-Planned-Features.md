# Planned Features

Features not yet implemented, ordered by target release.

---

## `flowline configure` — post-deploy state reconciliation

SecureConfig values, step/workflow enable-disable state, and environment variable/connection reference
values are either secrets that can't live in source or legitimately differ per environment. Flowline does
not currently apply any of this after `flowline deploy` — it's manual and undocumented today.

`flowline configure <env>` will reconcile per-environment component state from a configure file, plus an
ad-hoc inline toggle for one-off changes:

```bash
flowline configure prod
flowline configure prod flow "Approval Flow" --on
```

Secure config deploy-time injection and ordered flow activation are being evaluated separately and may
land later, if at all.

**Until then:** apply SecureConfig, activation state, and connection reference values manually via the
maker portal, or pass `pac solution create-settings`/`--settings-file` through at import time.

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

