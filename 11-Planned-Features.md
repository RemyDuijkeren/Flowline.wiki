# Planned Features

Features not yet implemented, ordered by target release.

---

## `--prune` — delete removed components on deploy (v1)

When a table, column, form, or other component is removed from source control, `flowline deploy`
currently leaves it in the target environment — Dataverse import is additive by default.

`--prune` will auto-delete components that are present in the target but absent from the solution
source, bringing the target fully in sync with the repo.

---

## `--restore-state` — restore workflow activation after deploy (post-v1)

After `flowline deploy`, workflows (classic processes and Power Automate cloud flows) in the target
environment may be deactivated. Flowline does not currently restore their activation state post-import.

`--restore-state` will re-activate workflows that were active before the import.

**Workaround until then:** re-activate manually via the maker portal or Dataverse API after deploying.

---

## Out of scope

**Full managed-solution lifecycle** (layering, upgrade vs. update, hold) is not planned. Flowline
supports deploying managed packages via `--managed` but does not manage ISV-style managed pipelines.
For AppSource targets, use ALM Accelerator or Power Platform Build Tools.
