# Telemetry

Flowline reports crashes and basic usage to its author so failures get fixed without anyone filing
an issue. It's on by default, and the first run that sends says so on stderr. It says so again after
every update, so a new version never quietly widens what it collects.

```bash
pac telemetry disable          # turns it off for Flowline too, and it sticks
```

## What gets sent

Every run sends the command name, its exit code and how long it took, a timing for each phase it
goes through, your operating system, the Flowline, .NET, PAC CLI and Git versions in play, and
whether you're on a CI agent. A run that fails also sends the exception, including its message and
stack trace and any inner exceptions.

It sends the run's log lines too — the same ones your local log file holds, at the same level of
detail.

Before any of that leaves your machine, these are replaced by a salted hash:

- Environment and other URLs, and Dataverse hostnames written without a scheme
- Email addresses
- The parts of a filesystem path that name you or a client
- Solution names
- Git branch names

Your machine is identified by a value derived from a random salt generated on first use. It isn't
derived from your machine name, your user name, or anything else you'd recognise.

Nothing about what a command *did* to an environment is sent: no component names, no records, no
solution contents.

## Read what was sent

Your log file is the payload. The same hashing runs on it, and the same lines are sent, so open the
log the CLI links to on failure and you're reading what Azure received.

```bash
flowline deploy prod           # on failure, prints: Log: /path/to/the/log
```

That's the answer to "what does this tool send about us?" — show someone the file.

## Turn it off

`pac telemetry disable` is the one to reach for. Flowline reads PAC CLI's setting, so disabling
telemetry there disables it here too, per user, permanently.

The reverse doesn't hold: leaving telemetry **enabled** in PAC CLI says nothing about Flowline, and
Flowline's own default still applies.

For CI images and shells, set either variable to `1`, `true` or `yes`:

| Variable | Whose it is |
|---|---|
| `FLOWLINE_TELEMETRY_OPTOUT` | Flowline's |
| `PP_TOOLS_TELEMETRY_OPTOUT` | PAC CLI's, honoured here too |

```bash
export FLOWLINE_TELEMETRY_OPTOUT=1
```

Turning telemetry off changes nothing locally: your log file still carries its trace ID, still
records the same timings, and is still hashed the same way.

> [!TIP]
> There's no per-command flag. To cover a whole team, set one of the variables in your CI image and
> have developers run `pac telemetry disable`.

## Through a firewall

Allow the **`AzureMonitor` service tag** if your firewall supports service tags. It keeps working
when Microsoft moves the resource.

Otherwise allow this host on 443:

```
westeurope-5.in.applicationinsights.azure.com
```

> [!WARNING]
> Microsoft publishes the pattern as `{region}.in.applicationinsights.azure.com`, with no `-5`. A
> rule matching only the published form won't match the host Flowline uses. Match the
> `.in.applicationinsights.azure.com` suffix if your firewall allows a wildcard.

Blocking it is fine. A blocked or proxied endpoint doesn't change a command's exit code or its
output. Flowline follows the standard `HTTPS_PROXY` and `HTTP_PROXY` variables if you use a proxy.
