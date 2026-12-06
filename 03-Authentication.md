# Authentication

Flowline signs in through your PAC CLI auth profiles. Set one up once and Flowline picks it up.

Flowline follows PAC CLI for one more setting: `pac telemetry disable` turns Flowline's telemetry
off too. See [[13-Telemetry]].

---

## Developer setup in one command

```bash
pac auth create --environment https://yourorg-dev.crm4.dynamics.com
```

Sign in once in the browser, and Flowline can connect to that environment from then on.

---

## Multiple environments

One profile per environment, one name each:

```bash
pac auth create --environment https://yourorg-dev.crm4.dynamics.com --name "Dev"
pac auth create --environment https://yourorg-test.crm4.dynamics.com --name "Test"
pac auth create --environment https://yourorg.crm4.dynamics.com --name "Prod"
```

See all profiles and switch the active one:

```bash
pac auth list
pac auth select --index 2
```

Flowline always shows which profile it resolved before connecting:

```
Resolved PAC auth profile 'Dev' (UNIVERSAL) — AutomateValue Dev (https://automatevalue-dev.crm4.dynamics.com/)
```

For the full PAC auth reference → [pac auth commands](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/auth)

---

## CI/CD with a service principal

Add PAC CLI to your pipeline image, then authenticate with a service principal before running
any Flowline command:

```bash
pac auth create \
  --applicationId $CLIENT_ID \
  --clientSecret $CLIENT_SECRET \
  --tenant $TENANT_ID \
  --environment $ENV_URL
```

After that, any Flowline command works without extra config.

```yaml
# GitHub Actions
- name: Authenticate
  run: |
    pac auth create \
      --applicationId 00000000-0000-0000-0000-000000000000 \
      --clientSecret "$PAC_CLIENT_SECRET" \
      --tenant 00000000-0000-0000-0000-000000000000 \
      --environment https://yourorg.crm4.dynamics.com
  env:
    PAC_CLIENT_SECRET: ${{ secrets.PAC_CLIENT_SECRET }}

- name: Run Flowline
  run: flowline pull   # or push, deploy, generate — any command
```

```yaml
# Azure Pipelines
- task: Bash@3
  displayName: Authenticate
  inputs:
    script: |
      pac auth create \
        --applicationId 00000000-0000-0000-0000-000000000000 \
        --clientSecret $(PacClientSecret) \
        --tenant 00000000-0000-0000-0000-000000000000 \
        --environment https://yourorg.crm4.dynamics.com

- task: Bash@3
  displayName: Run Flowline
  inputs:
    script: flowline pull   # or push, deploy, generate — any command
```

> **Note for Managed Identity / GitHub and Azure DevOps Federation**: PAC CLI also supports
> `--managedIdentity`, `--githubFederated` and `--azureDevOpsFederated` for keyless auth.
> See [pac auth create](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/auth#pac-auth-create).

### Run via dnx (no install step)

Both PAC CLI and Flowline are .NET tools, so on a runner with .NET 10 already present, [`dnx`](https://learn.microsoft.com/en-us/power-platform/developer/howto/dnx-cli) can run either one on demand, with no `dotnet tool install` step.

```bash
dnx microsoft.powerapps.cli.tool --yes auth create \
  --applicationId $CLIENT_ID \
  --clientSecret $CLIENT_SECRET \
  --tenant $TENANT_ID \
  --environment $ENV_URL

dnx flowline --yes pull   # or push, deploy, generate — any command
```

The profile created this way is picked up by later commands, through `dnx` or an installed tool.

---

## How Flowline selects a profile

When you run a Flowline command, it finds the right PAC auth profile automatically:

1. Match profiles whose environment URL matches the target.
2. One match → that's the profile. More than one → prefer whichever PAC already has active; with
   none of them active, **interactive**: a picker lists candidates; **CI**: error with a candidate
   list and `pac auth select` instructions.
3. No URL match → fall back to the active UNIVERSAL profile, if one exists.
4. No match at all → error with a `pac auth create` hint.

If the profile PAC already has active can reach the target, Flowline uses it without switching.
Otherwise PAC's active profile has to switch to the one Flowline resolved. See
[Keeping PAC CLI's active profile in sync](#keeping-pac-clis-active-profile-in-sync).

---

## Keeping PAC CLI's active profile in sync

PAC CLI has one active profile at a time. When Flowline resolves a different one, PAC has to switch.

- **Interactive**: Flowline shows the current vs. target profile and asks to confirm the switch.
  A bare Enter declines, which aborts the command.
- **CI (non-interactive)**: the command stops with an error telling you which `pac auth select`
  command to run.

Pass `-a`/`--auto-select-auth-profile` to skip the prompt and switch automatically:

```bash
flowline push -a
```

The switch isn't undone afterward. PAC CLI stays on the profile Flowline switched to for any
later `pac`/`flowline` commands you run by hand.

---

## XrmContext generators need one extra step

The default `--generator pac` needs nothing beyond the PAC auth profile above. The `xrmcontext` and
`xrmcontext3` generators are separate external tools that authenticate independently, so they can't
read from PAC's token cache.

### Local dev (personal account)

XrmContext opens its own browser sign-in the first time. Nothing to configure.

### Local dev (service principal)

Flowline takes the environment URL and client ID from your PAC auth profile, but XrmContext needs the
secret separately. Pass it with `--client-secret`:

```bash
flowline generate --generator xrmcontext --client-secret <your-secret>
```

No `--client-secret`? Flowline will prompt you interactively instead.

### CI/CD (service principal)

Pass the secret with `--client-secret` on the generate step:

```yaml
# GitHub Actions
- name: Generate types
  run: flowline generate --generator xrmcontext --client-secret "$PAC_CLIENT_SECRET"
  env:
    PAC_CLIENT_SECRET: ${{ secrets.PAC_CLIENT_SECRET }}
```

```yaml
# Azure Pipelines
- task: Bash@3
  displayName: Generate types
  inputs:
    script: flowline generate --generator xrmcontext --client-secret $(PacClientSecret)
```

> Flowline also reads the secret from the `AZURE_CLIENT_SECRET` environment variable.

### Override credentials on the fly

Use `--client-id` and `--client-secret` to pass credentials directly, bypassing whatever is in the
PAC auth profile:

```bash
flowline generate --generator xrmcontext --client-id <app-id> --client-secret <secret>
```

→ [Generator comparison and XrmContext setup](11-Generate-Early-Bound-Types)

---

## Troubleshooting

### `No PAC auth profile found for <url>`

No PAC auth profile matches the target environment. Create one:

```bash
pac auth create --environment https://yourorg-dev.crm4.dynamics.com --name "Dev"
```

### `Session expired for '<user>'`

Your PAC token has expired. Re-authenticate:

```bash
pac auth create --environment https://yourorg-dev.crm4.dynamics.com
```

### `Multiple PAC auth profiles match <url>` (non-interactive)

Multiple profiles are registered for that URL and none is active. Set one as active:

```bash
pac auth list
pac auth select --index <n>
```

### `PAC auth profile '...' isn't the active PAC CLI profile`

PAC CLI's active profile isn't the one Flowline resolved for this environment. Switch to it:

```bash
pac auth select --name 'Dev'
```

Or re-run the command with `-a`/`--auto-select-auth-profile` to switch automatically. See
[Keeping PAC CLI's active profile in sync](#keeping-pac-clis-active-profile-in-sync).

### `Client secret required for '...'`

You're using an XrmContext generator with a service principal profile and no secret.
Pass it with `--client-secret`:

```bash
flowline generate --generator xrmcontext --client-secret <your-secret>
```

### PAC CLI version error (profile file missing or corrupt)

Flowline shows the PAC CLI version and asks you to update:

```bash
dotnet tool update --global Microsoft.PowerApps.CLI.Tool
```

---

## See also

- [[01-Getting-Started]] for install and first run
- [[04-Command-Reference]] for all `generate` flags
- [[11-Generate-Early-Bound-Types]] for the generator comparison and XrmContext setup
- [Power Platform CLI auth reference](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/auth)
