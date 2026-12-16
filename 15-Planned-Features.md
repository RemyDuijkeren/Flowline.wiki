# Planned Features

Features not yet implemented, ordered by target release.

---

## Secret indirection in settings files

A settings file holds values literally, so a connection id or a variable value is as sensitive as the
environment it came from — see [[09-Settings#the-settings-file]]. Keeping a value out of the committed file
and resolving it when the file is applied is planned, along with setting a plugin step's secure
configuration the same way.

Until that lands, reading a Secret-type environment variable with `flowline settings set` and no `--value` prints whatever
the value row holds. Don't run it against a production variable in a pipeline that captures output.

---

## Settings file on deploy, and clearing a value

`flowline deploy <env> --settings-file <path>` will hand the settings file to the import and apply the
rest of it straight after, in the same run.

Two things in the file are Flowline's, not pac's, and deploy replaces them before pac sees the file:

| In the file | pac on its own | Flowline |
|---|---|---|
| `${NAME}` in a `Value` or `ConnectionId` | Stores the text `${NAME}`, or fails on a connection id | Replaced with the environment variable `NAME` |
| `"Value": null` | Rejects the whole file | Left out of pac's copy; the variable's current value is removed, so its default applies |

`"Value": null` works with `flowline settings apply` too. A file with either one is for Flowline; don't
pass it to `pac solution import` yourself.

---

## `--restore-state`: restore workflow activation after deploy

After `flowline deploy`, workflows (classic processes and Power Automate cloud flows) in the target
environment may be deactivated. Flowline does not restore their activation state post-import.

`--restore-state` will re-activate workflows that were active before the import.

**Workaround until then:** turn them back on with `flowline settings toggle` after deploying. See
[[09-Settings#changing-one-component]].

