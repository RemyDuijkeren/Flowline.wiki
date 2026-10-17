# Planned Features

Features not yet implemented, ordered by target release.

---

## Secret indirection in settings files

A settings file holds values literally, so a connection id or a variable value is as sensitive as the
environment it came from — see [[04-Command-Reference#settings]]. Keeping a value out of the committed file
and resolving it when the file is applied is planned, along with setting a plugin step's secure
configuration the same way.

Until that lands, reading a Secret-type environment variable with `flowline settings envvar` prints whatever
the value row holds. Don't run it against a production variable in a pipeline that captures output.

---

## `--restore-state`: restore workflow activation after deploy

After `flowline deploy`, workflows (classic processes and Power Automate cloud flows) in the target
environment may be deactivated. Flowline does not restore their activation state post-import.

`--restore-state` will re-activate workflows that were active before the import.

**Workaround until then:** re-activate manually via the maker portal or Dataverse API after deploying.

