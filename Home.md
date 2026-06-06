**Flowline** is a Dataverse ALM CLI — structured workflow, Git-tracked solutions,
and a fast push to DEV without the enterprise overhead.

Flowline is the opinionated successor to [spkl](https://github.com/scottdurow/SparkleXrm/wiki/spkl):
attribute-driven plugin registration that now supports Custom APIs, web resource push without `spkl.json`,
a full Git-based ALM workflow, and modern PAC auth.

## Why Flowline exists

The Dataverse tooling landscape has always been fragmented. [Daxif](https://github.com/delegateas/Daxif)
got the philosophy right — push makes Dataverse match source, no orphans, generated C# types — but it
is written in F#. That made community contributions nearly impossible; all maintenance had to go through
the Delegate A/S team, which slowed down over time. Missing features (plugins and workflows in one
assembly, NuGet packages) stayed missing.

[spkl](https://github.com/scottdurow/SparkleXrm/wiki/spkl) was the C# alternative most teams reached
for, but it requires a `spkl.json` file that duplicates information already in the project, and it has
not been meaningfully maintained since 2021.

[PAC CLI](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction) arrived and
filled the auth and solution import gap, but none of the push tools integrated with it cleanly.
[PACX](https://github.com/neronotte/Greg.Xrm.Command) does, but its focus is scripting and broad
component management — not the tight push inner loop of daily plugin and web resource development.

There is also a persistent false assumption in the community: that working with unmanaged solutions
means no source control. It does not. You can track unmanaged solutions in Git, run a proper ALM
pipeline, and still choose unmanaged in production. Flowline makes that workflow first-class — and
supports managed deployment too when you need it.

Flowline takes what worked in each tool — Daxif's sync philosophy, spkl's attribute-driven plugin
registration, PAC CLI's auth model — combines them in C# so anyone can contribute, and adds the
pieces that were always missing: a coherent Git-based workflow from dev to prod in one tool.

### Why the name

In industry, a *pipeline* is rigid infrastructure: fixed diameter, fixed route, fixed rules. Microsoft's
[Dataverse Pipelines](https://learn.microsoft.com/en-us/power-platform/alm/pipelines) follow the same
pattern — structured, opinionated, and built around managed solutions. That rigidity is useful when you
need it, but it excludes teams that work differently.

A *flowline* is what engineers reach for when a pipeline doesn't fit. In oil and gas, flowlines are the
flexible, small-bore connections used at the wellhead or at the end of a pipeline — where the terrain
is uneven, the setup is temporary, or the fixed route simply isn't there yet. They carry the same thing
as a pipeline, just on your terms.

Flowline CLI works the same way. Managed or unmanaged, strict ALM or fast inner loop, greenfield project
or existing legacy repo — it adapts to how you work, not the other way around.

## What sets Flowline apart

- **Scaffolded WebResources project.** `clone` creates a web resources project with Rollup + TypeScript already set up — `dist/` is automatically wired to `push`. Swap in any bundler you prefer.
- **Fast push for code assets.** `push` syncs plugin assemblies and web resources directly to DEV without a full solution import. Use from a Flowline project, or point at a standalone plugin file and web resource folder.
- **Keeps Dataverse in sync with source.** Plugin steps, images, and web resources missing from source are deleted on push — no manual cleanup. Use `--no-delete` to skip.
- **Dry-run everything.** `--dry-run` previews every change before it touches Dataverse.
- **Human-readable sync summary.** After `sync`, Flowline translates the git diff into a developer-friendly summary — entities and components added, changed, or removed.
- **Attribute-driven plugin registration.** Decorate `IPlugin` classes with `[Step]`, `[Filter]`, `[PreImage]`, `[PostImage]`, and `[CustomApi]`; Flowline reads the compiled assembly and handles Dataverse registrations.
- **Plugins, workflow activities, and Custom APIs in one assembly.** Flowline reads all supported types from a single assembly in one pass.
- **One-command environment provisioning.** `provision` copies PROD to a fresh DEV or TEST environment — no manual admin center clicks.
- **Progressive adoption.** `push` and `generate` work standalone — no `.flowline` config required. Start with `flowline push` on an existing project; adopt the full workflow when ready.
- **Modern auth.** Flowline reuses the PAC CLI token cache. No passwords, no client secrets in scripts, no Windows Credential Manager.

## Pages

- [[Getting-Started]] — install, auth, project workflow, structure
- [[Command-Reference]] — all commands and flags
- [[Plugin-Registration]] — `[Step]`, `[Filter]`, `[CustomApi]` attribute reference
- [[WebResources-Project]] — TypeScript setup, Rollup build pipeline, deploying to Dataverse
- [[Migration-from-spkl]] — move an existing spkl project to Flowline
- [[Migration-from-Daxif]] — move an existing Daxif project to Flowline
- [[Migration-from-PACX]] — use Flowline alongside PACX (Greg.Xrm.Command)
- [[Planned-Features]] — what's coming next
