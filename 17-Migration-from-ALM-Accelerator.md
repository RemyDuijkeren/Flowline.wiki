# Migration from ALM Accelerator for Power Platform

<!-- Paired with plugin/skills/flowline-migration/SKILL.md's "From ALM Accelerator" section. An edit to either side should prompt a check of the other. -->

The [ALM Accelerator for Power Platform](https://learn.microsoft.com/en-us/power-platform/guidance/alm-accelerator/overview)
was deprecated in 2025. Flowline replaces its export, build and deploy pipelines with a handful of
commands. They run the same in GitHub Actions, in Azure Pipelines, and on your own machine.

---

## What stays the same

Your way of working can stay as it is. Makers build in DEV, a change goes through a pull request if
you want review, and a pipeline promotes it through Test, UAT and Prod behind your approvals.
Flowline doesn't replace your CI system. It's what the pipeline steps call.

What changes is that every step is also a command you can run yourself. `flowline pull` exports DEV
into your branch, `flowline deploy test` imports into Test, from a pipeline or from your terminal.
So you can try a deploy locally before you wire it into a pipeline, or skip the pipeline for a quick
fix.

---

## What maps to what

The ALM Accelerator terms, from its [pipelines](https://learn.microsoft.com/power-platform/guidance/alm-accelerator/kit-contents#azure-pipelines)
and [settings](https://learn.microsoft.com/power-platform/guidance/alm-accelerator/configure-azuredevops-pipelines):

| ALM Accelerator | Flowline |
|---|---|
| Personal development environment per maker | `flowline provision dev`: a fresh DEV sandbox copied from Prod |
| Export pipeline: create a branch, export the unmanaged solution, unpack, commit | `flowline pull` exports and unpacks; the branch and commit are yours |
| Pull request description | `CHANGES.md`, written by every `pull` |
| `UseSolutionVersionFromDataverse` | Always on: `pull` bumps the version in DEV, and every environment gets that version |
| Pull request build validation with the solution checker | `flowline pack` in the pull request build |
| `DisableSolutionChecker` | `--skip-solution-check` |
| Build pipeline: build the managed solution | `flowline pack` |
| Deploy pipeline: upgrade or update the solution | `flowline deploy <role>` |
| Validation environment | `flowline provision test --force overwrite` resets Test to a copy of Prod. See [[08-Deploy#validate-against-a-copy-of-prod]] |
| Deployment settings: connection references and environment variable values | A settings file, applied by `deploy --settings-file`. See [[09-Settings]] |
| Activate flows | The settings file's state sections |
| Update solution component ownership | `ProcessOwner` in the settings file, for flows and classic workflows |
| Pipeline hooks | Your own pipeline steps before or after a command |
| Service connections and `alm-accelerator-variable-group` | PAC auth profiles. See [[03-Authentication]] |
| Maker and administration apps | Not needed: every action is a command |

No equivalent for configuration data, sharing apps and custom connectors with Entra groups, Dataverse
teams for Entra groups, webhooks, Power Pages site settings, or the delete-solution pipeline. Keep
those as steps of your own.

---

## What pull, pack and deploy do for you

Each of these runs on its own, with nothing to configure. A flag skips one when you need to.

`flowline pull`:

- bumps the solution version in DEV, then exports and unpacks it
- writes `CHANGES.md`, a readable summary of what changed
- removes variables and connection references that left the solution from your settings files
- warns about duplicate or unused connection references, and plugins or web resources that differ
  from what you pushed

`flowline pack`:

- refuses uncommitted changes, so every zip matches a commit
- checks the committed plugin and web resource binaries against your build
- runs the solution checker and stops on Critical findings
- writes `<Solution>_<version>_managed.zip` and hands it to the pipeline: a build artifact on Azure
  Pipelines, the step output `artifact-path-<Solution>` on GitHub Actions

`flowline deploy`:

- checks the target's environment type against its role, `prod` at a Production environment
- checks promotion order: the environment before it already holds this version
- checks that the target has every component the solution depends on
- stops when an earlier managed upgrade is still staged
- backs up the target
- reports what left source; an unmanaged deploy deletes the plugins, steps and Custom APIs among it, and a managed upgrade removes it
- imports as an upgrade when the solution is already there, and activates plugin steps and
  workflows
- with `--settings-file`, sets connection references and environment variables, turns flows on or
  off, and assigns their owner
- checks that every plugin package assembly got registered
- prints the git commands that tag the deployed commit as `deployed/<role>`, for you to run

Each failure has its own exit code, and its message names the fix. See [[12-AI-Agents#exit-codes]]
and [[08-Deploy#what-deploy-does]].

---

## Before you start

- [ ] Install PAC CLI: `dotnet tool install --global Microsoft.PowerApps.CLI.Tool`
- [ ] Install Flowline: `dotnet tool install --global Flowline`
- [ ] Authenticate to DEV: `pac auth create --environment https://your-dev.crm4.dynamics.com`
- [ ] Verify: `flowline status`

---

## Two phases

**Phase 1: code components.** If you have plugins or web resources, move their registration to
Flowline and push to DEV in standalone mode. `push` only touches plugins and web resources, so your
ALM Accelerator pipelines keep running. If your plugins use spkl or Daxif attributes, follow
[[15-Migration-from-spkl]] or [[16-Migration-from-Daxif]] for this phase. Without registration
attributes, convert each class to `[Step]` first: push deletes the steps of a class without one. See
[[05-Push-Plugins-and-Custom-APIs]].

**Phase 2: pipelines.** Adopt the Flowline project, then replace the export, build and release
pipelines. Skip straight here if you have no code components.

---

## Phase 2, step 1: adopt the project

Your solution already exists, so use `clone`, not `init`. ALM Accelerator installs managed solutions
in Test, UAT and Prod, and `clone` needs the unmanaged one, so clone from DEV with `--managed`:

```bash
flowline clone MySolution --env https://your-dev.crm4.dynamics.com --managed
```

`clone` creates `.flowline`, unpacks the solution into `Solution/src/`, and scaffolds the `Plugins`
and `WebResources` projects. `--managed` is saved, so `pack` and `deploy` build the managed solution.
Add the Test, UAT and Prod URLs to `.flowline` by hand (`TestUrl`, `UatUrl`, `ProdUrl`). See
[[02-Project-Configuration#environment-urls]].

Move your deployment settings into `Solution/deploymentSettings.<role>.json`, or write them from an
environment with `flowline settings capture <role>`. Commit it all.

---

## Phase 2, step 2: replace the export pipeline

```bash
flowline pull
git switch -c invoice-approval
git add Solution
git commit -m "MySolution: invoice approval flow"
git push -u origin invoice-approval
```

`pull` exports from DEV, bumps the patch version and unpacks into `Solution/src/`. Open a pull
request from the branch if you review changes, or commit straight to `main` if you don't. Run it from
your terminal, or put the same commands in a pipeline that runs on demand.

---

## Phase 2, step 3: replace the build and release pipelines

Build the zip once, then import it into each environment. On GitHub Actions:

```yaml
name: Release
on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      zip: ${{ steps.pack.outputs.artifact-path-MySolution }}
    steps:
      - uses: actions/checkout@v4
      - name: Install tools
        run: |
          dotnet tool install --global Microsoft.PowerApps.CLI.Tool
          dotnet tool install --global Flowline
      - name: Authenticate
        run: |
          pac auth create --applicationId ${{ vars.CLIENT_ID }} --clientSecret "${{ secrets.CLIENT_SECRET }}" \
            --tenant ${{ vars.TENANT_ID }} --environment ${{ vars.DEV_ENV_URL }}
      - name: Pack
        id: pack
        run: flowline pack
      - uses: actions/upload-artifact@v4
        with:
          name: solution
          path: ${{ steps.pack.outputs.artifact-path-MySolution }}

  test:
    needs: build
    runs-on: ubuntu-latest
    environment: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with:
          name: solution
          path: artifacts
      - name: Install tools
        run: |
          dotnet tool install --global Microsoft.PowerApps.CLI.Tool
          dotnet tool install --global Flowline
      - name: Authenticate
        run: |
          for url in ${{ vars.DEV_ENV_URL }} ${{ vars.TEST_ENV_URL }}; do
            pac auth create --applicationId ${{ vars.CLIENT_ID }} --clientSecret "${{ secrets.CLIENT_SECRET }}" \
              --tenant ${{ vars.TENANT_ID }} --environment "$url"
          done
      - name: Deploy
        run: |
          flowline deploy test -a \
            --path "artifacts/$(basename '${{ needs.build.outputs.zip }}')" \
            --settings-file Solution/deploymentSettings.test.json
```

Add a `uat` and a `prod` job the same way, each behind its environment's approval rules:

- **Sign in to the target and its predecessor.** The DTAP gate reads the environment before it (DEV
  for Test, Test for UAT, UAT for Prod), and `-a` lets Flowline switch between the two profiles.
- **Pass `--force first-import` for the first deploy** to an environment that doesn't have the
  solution yet. A pipeline can't answer the confirmation prompt.
- **`pack` signs in too.** The solution checker uses the active PAC profile.

Azure Pipelines works the same way: `pack` attaches the zip to the run as a build artifact, and each
stage downloads it and runs `flowline deploy <role> --path <zip>`. See [[08-Deploy#artifacts]].
