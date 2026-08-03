**Flowline** is a Dataverse ALM CLI — a professional Git-based workflow for plugin developers and solution architects, without the overhead of Power Platform Pipelines or managed solutions.

PAC CLI gives you the primitives. Flowline gives you the workflow: `clone → push → sync → deploy`, from the inner dev loop to production, in one tool.

Starting from nothing? `flowline init` creates the publisher and an empty unmanaged solution in a DEV environment, then scaffolds the repo around it — no maker portal visit. Already have a solution in Dataverse? `flowline clone` adopts it. Either way you land in the same `push → sync → deploy` loop.

Where PAC CLI already handles it, Flowline wraps — it doesn't re-implement. Where PAC has no answer, Flowline fills the gap.

> Pipelines are buried steel — permits, compressors, years to commission. A flowline goes where the pipeline can't.

Familiar with [spkl](https://github.com/scottdurow/SparkleXrm/wiki/spkl)? Flowline is an actively maintained successor inspired by spkl, whose last meaningful updates date back to 2021.

## What sets Flowline apart

- **Attribute-driven plugin registration** Decorate your `IPlugin` classes with `[Step]`, `[Filter]`, `[PreImage]`, `[PostImage]`, and `[CustomApi]`; Flowline reads the compiled assembly and handles every Dataverse registration automatically. No Plugin Registration Tool needed. Works with a classic `.dll` or a NuGet `.nupkg` package (Dependent Assemblies).
- **Form events and web resource dependencies auto-wired from source.**  
  `// flowline:onload` or `// flowline:onsave` binds a function straight to a form's event and registers the Form Event Handler and Form Library — closing the last manual step in the JS dev loop. `push` also links RESX files to their parent JS by base-name and wires JS-to-JS dependencies from `// flowline:depends` annotations. Both are kept in sync automatically on every push. No Maker Portal visits, no manual Configure Event dialogs or dependency trees to maintain.
- **Orphan cleanup built in.** `push` deletes plugin steps, step images, and web resources that no longer exist in source — DEV stays in sync with your code automatically. `deploy` cleans up solution components removed since the last import, and reports manual components you need to handle yourself. No stale registrations, no ghost records. Use `--no-delete` to opt out.
- **Dry-run before you touch anything.** Every destructive operation supports `--dry-run` — see exactly what Flowline would register, update, or delete before a single Dataverse record is touched. Run it in CI as a safety gate, or any time you want confidence before committing. No other Dataverse ALM tool offers this.
- **AI-native by design** `sync` writes `DATAVERSE_CONTEXT.md` with your full schema (entities, attributes, option sets, forms, views, plugin steps); Copilot and Codex load it automatically via `AGENTS.md`; Claude Code via the `CLAUDE.md` file Flowline also scaffolds (a one-line `@AGENTS.md` import). Install Flowline as a [Claude Code / Codex plugin](https://github.com/RemyDuijkeren/Flowline/wiki/10-AI-Agents) (`/plugin marketplace add RemyDuijkeren/Flowline`) and an agent knows the full `clone → push → sync → deploy` loop — and how to migrate off other tools, like spkl — before you've even cloned a project.

## Pages

- [[01-Getting-Started]] — install, auth, project workflow, structure
- [[02-Authentication]] — PAC auth, multi-environment setup, CI/CD service principal auth
- [[03-Command-Reference]] — all commands and flags
- [[04-Push-Plugins-and-Custom-APIs]] — `[Step]`, `[Filter]`, `[CustomApi]` attribute reference and how push registers them
- [[05-Push-WebResources]] — form event auto-wiring, web resource dependencies, and how push syncs `dist/` to Dataverse
- [[06-Sync]] — pull Dataverse changes back to source control after Maker Portal edits
- [[07-Deploy]] — pack and promote solutions through test, UAT, and production
- [[08-WebResources-Project]] — TypeScript setup, Rollup build pipeline, folder structure
- [[09-Generate-Early-Bound-Types]] — generate early-bound C# types from your solution's entities and Custom APIs
- [[10-AI-Agents]] — exit codes, error messages, command selection guide, and daily dev loop for agents
- [[11-Philosophy]] — core values and design convictions behind every Flowline decision
- [[12-Planned-Features]] — what's coming next
- [[13-Migration-from-spkl]] — move an existing spkl project to Flowline
- [[14-Migration-from-Daxif]] — move an existing Daxif project to Flowline
- [[15-Migration-from-ALM-Accelerator]] — migrate from the deprecated ALM Accelerator for Power Platform
- [[16-Migration-from-PACX]] — use Flowline alongside PACX (Greg.Xrm.Command)

## Design

PAC CLI is Microsoft's official Power Platform CLI — the authoritative tool for auth, solution
import/export, environment management, and component operations. Flowline treats it as a first-class
dependency and uses it wherever it already does the job.

**Where PAC CLI overlaps, Flowline wraps — it does not re-implement.** The goal is a better
developer experience on top of PAC, not a parallel implementation that diverges from the Microsoft
toolchain. When PAC CLI improves, Flowline benefits automatically.

Where PAC CLI has no answer — attribute-driven plugin registration, Git-based push loop, sync
summaries, WebResources scaffolding — Flowline fills the gap with its own implementation.

> PAC CLI gives you the primitives. Flowline gives you the workflow.

A few convictions that shape every design decision:

- **Code flows up, configuration flows down — DEV is the verification gate.** Code assets are source-driven: `push` deploys them to DEV, orphans deleted. Dataverse configuration is environment-driven: `sync` snapshots DEV into source control. `deploy` promotes the verified DEV state — what was tested — not current local source. Git is the audit trail of verified states, not the authoring surface for Dataverse configuration.
- **Convention over configuration.** Plugin steps inferred from class names. Dependencies inferred from base-name and in-source annotations. No config files duplicating what the code already says.
- **Safety before action, confidence before commitment.** Every destructive operation has `--dry-run` option. Every guard has an explicit escape hatch. Every unrevertable action is blocked and needs `--force` flag to override. Protect by default, trust explicitly.
- **Unmanaged is a legitimate professional choice.** Orphan cleanup, Git-tracked solutions, and DTAP gates close the gaps that made managed solutions look necessary. The package type was never the problem — the tooling was.
- **AI-native, not AI-bolted-on.** Structured exit codes, verbatim corrective actions, always-current `DATAVERSE_CONTEXT.md`, self-healing `AGENTS.md` — one coherent system, not a collection of AI features.

Full reasoning and evidence: [[11-Philosophy]]

## Why Flowline exists

Flowline started from a practical problem: Daxif handled the dev loop, NUKE Build handled the build for
and deploy pipeline for me — but both were aging and getting less maintained.

When PAC CLI appeared as Microsoft's official Power Platform CLI, the smart move was obvious: lean into it. Auth, solution import/export, and environment management were now owned by an official Microsoft tool — delegate that, don't re-implement it. Build only what PAC couldn't: the tight developer workflow from inner dev loop to production.

[Daxif](https://github.com/delegateas/Daxif) introduced a sync philosophy that works well for me: push makes Dataverse match source, no orphans, liked the generated C# types. The team at [Delegate A/S](https://github.com/delegateas) deserves real credit, love their tools. But it is written in F#, which made it difficult to use and made community contributions nearly impossible; all maintenance had to go through the Delegate A/S team, which slowed down over time.

[spkl](https://github.com/scottdurow/SparkleXrm/wiki/spkl) is a solid C# alternative that many
teams reach for, but didn't fit my flow. It requires a `spkl.json` file that duplicates information already in the
project and didn't cleanup orphans by default. The biggest problem is that it has not been meaningfully maintained since 2021.

[PAC CLI](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction) filled the
auth and solution import gap, but the focus is on admin, organized around categories first (`plugin`,
`solution`, `auth`). Flowline's verbs are actions first (`clone`, `push`, `sync`, `deploy`), different angle.

[PACX](https://github.com/neronotte/Greg.Xrm.Command) also tries to fill the missing gaps of PAC, and it's a great
tool — broad component coverage, and it works well for scripting. The difference with Flowline is approach:
PACX has you specify each step — register this step, push that web resource — while Flowline owns all the
steps for a context (an assembly, a folder).

Flowline takes what worked in each tool — Daxif's sync philosophy, spkl's attribute-driven plugin
registration, PAC CLI's auth model — combines them in C# so anyone can contribute, and adds the
pieces that were missing for this specific workflow: a coherent Git-based push loop from dev to
prod in one tool, managed or unmanaged.

The Dataverse community will tell you unmanaged in production is amateurism. Flowline exists partly
to disagree — loudly. The problem was never the package type; it was the tooling that made a
professional workflow feel impossible without going managed. Git-tracked solutions, proper ALM,
clean diffs, removing orphans, full auditability — all unmanaged, nothing to apologize for. (Managed deployment is supported too, if you want to go to the dark side. 😈)

## Why the name

> Pipelines are buried steel — permits, compressors, years to commission. A flowline goes where the pipeline can't.

In industry, a *pipeline* is rigid infrastructure: fixed diameter, fixed route, fixed rules. Microsoft's
[Dataverse Pipelines](https://learn.microsoft.com/en-us/power-platform/alm/pipelines) follow the same
pattern — structured, opinionated, and built around managed solutions and managed environments.
That rigidity is useful when you need it, but it excludes teams that work differently.

A *flowline* is what engineers reach for when a pipeline doesn't fit. In oil and gas, flowlines are the
flexible, small-bore connections used at the wellhead or at the end of a pipeline — where the terrain
is uneven, the setup is temporary, or the fixed route simply isn't there yet. They carry the same thing
as a pipeline, just on your terms.

Flowline CLI works the same way. Managed or unmanaged, strict ALM or fast inner loop, greenfield project
or existing legacy repo — it adapts to how you work, not the other way around.
