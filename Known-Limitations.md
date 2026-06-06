# Known Limitations

## Workflow activation state not restored after deploy

After `flowline deploy`, workflows (classic processes and Power Automate cloud flows) in the target environment
may be deactivated. Flowline does not currently restore their activation state post-import.

**Workaround:** Re-activate workflows manually via the maker portal or via the Dataverse API after deploying.

`--restore-state` is planned for a post-v1 release.

---

## Managed solution support is minimal

Flowline is designed for the unmanaged solution workflow. You can deploy managed packages with `--managed`,
but Flowline does not manage the full managed-solution lifecycle (layering, upgrade vs. update, hold).

For ISV-style managed pipelines targeting AppSource, use ALM Accelerator or Power Platform Build Tools.

---

## Component deletion on deploy not yet supported (`--prune`)

Flowline does not yet delete Dataverse components (tables, columns, forms, etc.) that were removed from the
solution source. Components removed from source control are simply not included in the import — they stay
in the target environment.

`--prune` (auto-delete removed components on deploy) is planned for v1.
