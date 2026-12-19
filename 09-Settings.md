# Settings

`flowline settings` sets what a solution import doesn't carry: environment variable values, connection
reference bindings, and whether flows, workflows, business rules, business process flows, actions,
plugin steps, main forms and public views are on or off. Run it after a `deploy` to finish the job, or
pass the file to `deploy --settings-file` to do both in one run.

```bash
flowline settings capture test          # write the settings file from an environment
flowline settings apply test            # apply it
```

The target is `prod`, `uat`, `test`, `dev`, or a full URL, and it comes first. Every operation takes `-n|--solution-name` and
`--dry-run`. Exit codes are in [[04-Command-Reference#settings]].

## The settings file

Flowline uses `Solution/deploymentSettings.<role>.json` next to your `.cdsproj`, and falls back to
`Solution/deploymentSettings.json` when there's no file for that role. Commit it.

It's the file `pac solution create-settings` produces, plus sections for component state. Those are
plain name-to-`true`/`false` maps:

```json
{
  "EnvironmentVariables": [
    { "SchemaName": "cr123_ApiUrl", "Value": "https://api.contoso.com" }
  ],
  "ConnectionReferences": [
    { "LogicalName": "cr123_dataverse", "ConnectionId": "shared-commondataser-863397d0" }
  ],
  "CloudFlows": {
    "Nightly reconciliation": false
  },
  "PluginSteps": {
    "Contoso.Plugins.OnCreate: Create of account": false
  }
}
```

The state sections are `CloudFlows`, `Workflows`, `BusinessRules`, `BusinessProcessFlows`, `Actions`,
`PluginSteps`, `Forms` and `Views`. Only what the file names is touched; everything else keeps its
current state.

Environment variables and connection references follow pac's rules:

| In the file | `settings apply` |
|---|---|
| A variable with a value, `" "` included | Written |
| A variable with `"Value": ""` or no `Value` | Stops with exit 11 before connecting, naming the file and every entry |
| A variable with `"Value": null` | Its value is removed, so the default applies |
| A connection reference with a `ConnectionId` | Bound |
| A connection reference with `"ConnectionId": ""` | Left as it is, with a warning |
| A variable or connection reference that isn't in the solution | Stops with exit 15 before anything is written |
| A variable or connection reference not in the file | Left as it is |

To keep a variable's current value, delete its entry. `DefaultValue` in the file is ignored; change a
default in the solution. Comments (`//` and `/* */`) are allowed, but `capture`, `set`, `pull` and
`toggle` rewrite the file without them.

> [!WARNING]
> Keep connection ids and environment-specific values out of the shared `deploymentSettings.json`.
> Every environment reads it, so one environment's values end up in another.

## Applying the file

```bash
flowline settings apply test
flowline settings apply prod --dry-run
```

`--settings-file <path>` applies another file instead of the role-named one.

Running it twice changes nothing the second time, so it's safe in every pipeline run.

### Values from environment variables

Write `${NAME}` in a `Value` or `ConnectionId` to take it from the environment variable `NAME` when the
file is applied. Use it for API keys in text variables, connection ids, and anything else you don't want
committed. A variable of type Secret is still skipped; set it in the maker portal.

```json
{
  "EnvironmentVariables": [
    { "SchemaName": "cr123_ApiKey", "Value": "${CRM_API_KEY}" },
    { "SchemaName": "cr123_ApiUrl", "Value": "https://${API_HOST}/v2" }
  ],
  "ConnectionReferences": [
    { "LogicalName": "cr123_dataverse", "ConnectionId": "${CONN_DATAVERSE}" }
  ]
}
```

```bash
CRM_API_KEY=... API_HOST=api.contoso.com CONN_DATAVERSE=... flowline settings apply prod
```

In CI, map your pipeline secrets to those variables. At a terminal, an unset variable is asked for, with
the input hidden. In a non-interactive run, an unset or empty variable stops the run with exit 15 before
anything is applied, `--dry-run` included, and the message names every missing variable. Names use letters,
digits and underscores. Any other `${...}` stops the run with exit 11.

The file keeps the reference: `capture` leaves it as written, and `set` on that component never rewrites it.

> [!WARNING]
> `${NAME}` and `"Value": null` are Flowline's, not pac's. `pac solution import --settings-file` stores
> `${NAME}` in a `Value` as text, fails on it in a `ConnectionId`, and rejects a file with a `null` value.
> Apply a file that uses either through `flowline settings apply` or `flowline deploy --settings-file`, not
> through pac.

`deploy --settings-file` replaces both before pac sees the file:

| In the file | pac on its own | `deploy --settings-file` |
|---|---|---|
| `${NAME}` in a `Value` or `ConnectionId` | Stores the text `${NAME}`, or fails on a connection id | Replaced with the environment variable `NAME` |
| `"Value": null` | Rejects the whole file | Left out of pac's copy; the apply after the import removes the variable's value, so its default applies |

## Process owner

A cloud flow or classic workflow runs as its owner. When that person leaves and their account is disabled, it
stops. Set `ProcessOwner` to give every cloud flow and classic workflow in the solution one owner per
environment:

```json
{
  "ProcessOwner": "svc-flows@contoso.com",
  "CloudFlows": {
    "Nightly reconciliation": false
  }
}
```

The value is a user's UPN, or an application user's application ID (a GUID). `settings apply` reassigns
whatever has another owner; a cloud flow keeps its state, and a classic workflow that is on is turned off,
reassigned and turned back on. Business rules, business process flows and actions are left alone.

- Flowline's identity needs the Change Owner privilege on processes, and Act on Behalf of Another User to turn
  a reassigned classic workflow back on. System Administrator has both.
- If the owner isn't in the environment or is disabled, nothing is reassigned and the run exits 18.
- The owner needs a security role in the environment. A user who owns cloud flows with premium connectors,
  Dataverse included, also needs a Power Automate Premium license; without it Power Automate refuses the
  reassignment. Each refused flow keeps its old owner and the run exits 18.
- An application user that owns flows with premium connectors needs a Process license, a flow group, or a
  licensed co-owner set as the flow's licensee.
- A user account shared as a service account is multiplexing when many people's work runs through it. License
  each of those users, or give the flows a Process license. Microsoft recommends an application user instead.
- A scheduled or automated flow can take up to seven days to run under the new owner's license. Edit and save
  the flow to make it immediate.

`capture` never writes `ProcessOwner`; add it by hand. When flows in an environment have more than one owner
or a disabled one, `capture` and `apply` name them.

## Writing the file

`settings capture` writes the file from an environment. Use it to create the first file and to pick up new
components.

```bash
flowline settings capture test
flowline settings capture
```

| Option | Description |
|---|---|
| `--from <zip-or-folder>` | Read the solution's components from this zip or unpacked folder |
| `--settings-file <path>` | Write this file instead of the role-named one |

It merges into the existing file: your values stay and new components are added. A variable or
connection reference that left the solution is removed from the file and named in the output; a removed
flow or other component in a state section is reported but kept. A variable with no value in the
environment is written as `"Value": null` when it has a default, so the file applies as captured; without a
default it is written as `""`, which `apply` stops on until you fill it in. Only components that are currently off are written, since a `deploy` turns the rest
on anyway. Forms and views are never captured; add them with `toggle`.

Omit the target to capture several environments at once, one file each. At a terminal it then offers to
fill in missing variable values and connection bindings.

> [!WARNING]
> Secrets stored in Dataverse are never read. Their entry gets an empty `Value`, as `pac solution
> create-settings` writes it, so `settings apply` stops on it. Delete the entry and set the value in the
> maker portal; Flowline never writes one. The next `capture` adds the entry back. Key Vault references are
> captured as-is.

## Changing one component

Turn a flow on at go-live or off during an incident without editing the file:

```bash
flowline settings toggle prod "Nightly reconciliation" --off
flowline settings toggle test "Nightly reconciliation"        # read the state
flowline settings set test cr123_dataverse --value shared-commondataser-863397d0
flowline settings set test cr123_ApiUrl --value null                         # back to the default
```

| Option | Description |
|---|---|
| `--type <type>` | Narrow to one kind. `toggle`: `flow`, `workflow`, `rule`, `bpf`, `action`, `plugin`, `form`, `view`. `set`: `envvar`, `connref` |
| `--on` / `--off` | On `toggle`. Give one |
| `--value <value>` | On `set`. The value, `null` to clear a variable's value so its default applies, or the connection id to bind |

Leave out `--on`/`--off` or `--value` and it shows the current state, then asks what it should be. Leave
out the name too and you pick from a list; type `off`, `rule` or part of a name to filter it. On a
connection reference you pick from the environment's connections. In a non-interactive run a read
only prints, and a write without a name stops with exit 15 and prints your command with `<name>` to
fill in.

The list leaves out forms and views unless you pass `--type form` or `--type view`.

This changes the environment, not the file, so the next `settings apply` would undo it. At a terminal the
run offers to update the file to match. A value the file takes from `${NAME}` is the exception: the run warns, and you update the variable.

## Forms and views

Use these to switch a release on: deploy the new form or view inactive, then turn it on and the old one
off when you go live. Address them as `table.name`:

```bash
flowline settings toggle prod "account.Account v2" --on
flowline settings toggle prod "account.Account" --off
```

- Main forms only.
- A table needs at least one active main form, so turn the new one on before the old one off.
- A default view can't be turned off. Make another view the default first.
- After a form change Flowline publishes the table, which also publishes any other pending changes on it.

## Naming components

| Component | Name to use |
|---|---|
| Environment variable | Schema name |
| Connection reference | Logical name |
| Business process flow | Display name |
| Business rule, form, view | `table.name` |
| Everything else | The name `settings capture` writes |

When a name matches more than one component, the run stops and lists them. Pass `--type`, or rename one.

## Standalone

Outside a Flowline project, use a URL and pass `--solution-name`. With `--from`, the solution name comes
from the zip or folder.

```bash
flowline settings apply https://contoso-test.crm4.dynamics.com/ --solution-name ContosoCustomizations
flowline settings capture https://contoso-test.crm4.dynamics.com/ --from ContosoCustomizations.zip
```
