# Philosophy

Flowline is opinionated. Many of its choices go against habits from general software development, like "never commit binaries" or "source is the truth". Those habits are right where they came from, but Dataverse works differently, so each one is checked against how Dataverse actually behaves before Flowline follows it. This page lists the convictions that came out of that.

## 1. Code flows up, customization flows down: DEV is the verification gate

"Source is the truth" works for code, not for Dataverse customization. Tables, forms, views, relationships and workflows are made in an environment and then exported to source control. The repo records what an environment held at a point in time; it isn't where you author them. That stays true when an AI agent builds your tables from a terminal: the agent changes the environment, and you still snapshot it. Where source can hold the intent, as with plugin and form event registration, Flowline keeps it there ([§5](#5-registration-lives-next-to-the-code)). Maybe the data model is the one that switches sides soon 😉.

So Flowline runs two flows:

- **Code** (plugins, web resources) flows **up**. `push` deploys your local build to DEV and deletes steps and web resources that are no longer in source. Source drives Dataverse here.
- **Customization** (tables, forms, views, workflows, relationships) flows **down**. `pull` snapshots DEV into source control. The environment drives source here.

DEV is where both meet and get tested together. `deploy` packs `Solution/src/`, including the plugin and web resource binaries `pull` captured from DEV, not your latest local build. It ships what was tested, and git keeps the record of each tested state.

That's also why Flowline doesn't use the mapping file of `pac solution pack --map`: it swaps the tested binary for a fresh build that never ran in DEV. If you'd rather build binaries from source and keep them out of git, pass `--binaries-from-build` to `pack` and `deploy`, Flowline's equivalent of `--map`. See [[08-Deploy#keeping-binaries-out-of-git]].

## 2. Drift is structural, not a discipline failure

The usual advice is that drift is preventable: keep source control as the origin, forbid manual edits in environments, work professionally. But makers edit in the portal, admins hotfix production, flows get turned off and connection references rebind. When drift happens anyway, the framework has no answer except to blame insufficient rigour.

That strictness comes from treating DEV, or its snapshot in source control, as the golden source of truth: the `main` branch in git. Every change made anywhere else is then a deviation from master, and discipline is the only defence.

Flowline reverses that thinking: production is the master. `provision` copies production into dev, test or uat and refuses to overwrite a Production environment, so DEV is a branch of production you refresh whenever you need to. A change in production is a change on master, picked up by the next `provision`, and `push`, `pull` and `deploy` bring your work back like merging a branch.

So Flowline treats drift as a given, not as something to scold. `drift` compares any environment with source, and `deploy` stops when your build differs from what was tested in DEV.

It also means a customer's own customizations stay unmanaged in production, so DEV can branch from it and keep editing them. See [§3](#3-unmanaged-is-a-legitimate-professional-choice).

## 3. Unmanaged is a legitimate professional choice

This is the most opinionated stance in the tool, and it is held deliberately. The Dataverse community has long treated unmanaged-in-production as amateurism. The problem was never the package type. It was the tooling: without proper Git tracking, orphan cleanup, DTAP gates and deployment discipline, unmanaged solutions drift and become unmanageable. With those things, they don't.

[Prod-as-master (§2)](#2-drift-is-structural-not-a-discipline-failure) is itself an argument for unmanaged. Branching from production means copying a live environment into a fresh dev environment and continuing to work there, and that only works if the components stay editable. Unmanaged components do. Managed components are locked in the target environment: copy a managed production into a new dev environment and you cannot freely edit what you find, because the authoring source lives elsewhere. Choosing managed for a customer solution forfeits the branch-from-prod workflow the whole model is built on.

Managed deployment is fully supported. It is never the default, and never presented as the "serious" option for the customer's own customizations.

## 4. Version at export time, not at pack time

A solution's version is metadata *inside* the snapshot, exported from the environment alongside the forms and views. Flowline assigns it there: `pull` bumps the version in DEV before pulling the snapshot down, so the committed `Solution.xml` *is* the shipped version. Both come from one snapshot, so the repo can't lie about what shipped. The platform works the same way: the maker portal increments the version on export, and Power Platform Pipelines sets it at deploy, both in the environment.

The alternative is stamping the version at pack time on a CI runner. The version lives in several files at once (`Solution.xml`, the assembly, control manifests, the `.dll.data.xml` sidecars), so stamping it late means rewriting all of them in CI, usually by regex against a build counter. Every file it misses is a version that disagrees with the rest. Flowline avoids that by never assigning the version late.

## 5. Registration lives next to the code

Which message a plugin runs on, and which form event a script handles, is written in the code itself: `[Step]`, `[Filter]`, `[PreImage]` and `[PostImage]` on the plugin class, and `flowline:onload`, `flowline:onsave` and the other annotations beside the handler. Dataverse holds a copy that `push` keeps in line. Nothing about registration lives only in the org.

You see what runs and when it fires in one place, without the Plug-in Registration Tool or a separate `spkl.json`. That's [Locality of Behaviour](https://htmx.org/essays/locality-of-behaviour/), and Flowline applies it wherever the platform allows.

Because the code is the record, the org can always be rebuilt from it. Delete the assembly, push again, and every step and image comes back.

It matters more with AI in the loop. An agent that registers steps by running commands leaves the org right and the reason nowhere, and running it again may give a different result. An agent that writes an attribute leaves a declaration you can review, diff and push again with the same result.

## 6. Convention over configuration

Plugin step behaviour is derived from class names: `SetNamePostCreatePlugin` registers on Create, PostOperation, synchronous, without any config; attributes add the table and options. Web resource dependencies are inferred from base-name matching and in-source `// flowline:depends` annotations. No `spkl.json`. No dependency config file. The folder structure is prescribed and discoverable by convention.

The solution file (`.sln`/`.slnx`) is the folder config. Flowline discovers all three projects, solution package, plugins and web resources, by reading the solution file, so there's no `Paths` block in `.flowline`. No second place to state what the solution file already states, and no drift risk between the two.

The constraint that keeps this honest: convention must still be obvious to the developer. Convention without discoverability is just magic. Flowline makes its conventions visible through naming, folder structure, attribute documentation, and verbose output that shows exactly what was inferred.

## 7. Delegate to the platform, build only the gap

Flowline is a workflow layer, not a platform. Auth, solution import and export, and environment management belong to PAC CLI, Microsoft's official tool, and Flowline calls it rather than re-implementing it. When PAC CLI improves, Flowline benefits.

Where PAC has no answer, like attribute-driven plugin registration, a Git-based push loop, pull summaries and WebResources scaffolding, Flowline fills the gap with its own implementation.

## 8. Safety before action, confidence before commitment

`push`, `deploy` and `settings apply` support `--dry-run`, so you see what will change before it changes. DTAP promotion gates enforce environment order and block deploys that would skip steps. Error messages include the corrective command verbatim, and structured exit codes follow de facto CLI conventions (curl, git), so scripts and agents can act on them without parsing text.

But the tool never paralyzes. Every guard has an explicit escape hatch: `--force`, `--no-delete`, `--skip-dtap-check`. Protect by default, trust explicitly.

## 9. Idempotency as a constraint, not an afterthought

The tool should be safe to run at any time, in any order, without you tracking what has already been done. If a command is safe to run twice, you can run it without thinking about it.

`push` converges Dataverse to the source on every run. `clone` is safe to re-run on an existing project: it recreates what is missing and leaves what exists.

## 10. Respect the developer's intelligence

Flowline doesn't hide complexity. It explains it once, then keeps it off the daily path.

Output talks like a smart colleague who knows their stuff and doesn't waste your time: no preamble, no hedging, no "attempting to." Verbose mode shows the exact commands to copy and paste, not summaries of what happened. The attribute documentation explains the Dataverse execution model, such as which pipeline stages run inside the transaction, because a developer who understands it once makes better choices after.

## 11. AI-native, not AI-bolted-on

The design question was never "can we add AI features?" but "can an agent drive this tool as confidently as a human, without extra prompting or guessing?" An agent that can't tell what happened can't be trusted to act on it, so the answer had to land in the command surface rather than beside it.

The exit codes and corrective commands from [§8](#8-safety-before-action-confidence-before-commitment) are what an agent branches on. The repo stays honest about its own state: every pull regenerates `docs/DATAVERSE_CONTEXT.md` and makes sure `AGENTS.md` links to it. Flowline also ships as an installable agent plugin for Claude Code and Codex ([[12-AI-Agents]]), so the agent knows how to drive it before you've cloned anything.
