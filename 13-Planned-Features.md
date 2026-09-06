# Planned Features

Features not yet implemented, ordered by target release.

---

## `flowline configure`: inline single-value edits

`configure` reconciles an environment from a settings file today — see [[04-Command-Reference#configure]].
Changing one value still means editing the file and re-running it. A form that sets a single value or
toggles one component from the command line is planned:

```bash
flowline configure prod flow "Approval Flow" --on
```

Secret indirection — keeping a value out of the committed file and resolving it at apply time — is being
planned separately.

---

## `--restore-state`: restore workflow activation after deploy

After `flowline deploy`, workflows (classic processes and Power Automate cloud flows) in the target
environment may be deactivated. Flowline does not restore their activation state post-import.

`--restore-state` will re-activate workflows that were active before the import.

**Workaround until then:** re-activate manually via the maker portal or Dataverse API after deploying.

