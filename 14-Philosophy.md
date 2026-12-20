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

It also means a customer's own customizations stay unmanaged in production, so DEV can branch from it and keep editing them. See [§4](#4-unmanaged-is-a-legitimate-professional-choice).

## 3. Version at export time, not at pack time

A solution's version is metadata *inside* the snapshot, exported from the environment alongside the forms and views. That leaves two moments you could assign it: at export, in the environment, the way the platform does it, or at pack time, stamped into build output on a CI runner. Flowline versions at export. `pull` bumps the version in DEV before pulling the snapshot down, so the committed `Solution.xml` *is* the shipped version. Both come from one snapshot, so the repo can't lie about what shipped.

Export-time is what the platform itself does. The maker portal pre-increments the version on every export. Power Platform Pipelines mints a new version at deploy, which is itself an export step. Both set the number in the environment, at the moment the artifact is produced. Flowline's `pull` sits squarely in that camp.

Pack-time versioning is the one that fights the grain. The version lives in several files at once (`Solution.xml`, the assembly, control manifests, the `.dll.data.xml` sidecars), so stamping it late means rewriting all of them in CI, usually by regex against a build counter. Microsoft's own reference sample does exactly this across five file kinds and still gets it wrong in three: the NuGet version pinned at `1.0.0.0`, `IntroducedVersion` drifting, an identity bump orphaning plugin steps. An entire custom MSBuild SDK exists only because passing the version at compile time doesn't natively work. Flowline avoids all of that by never assigning the version late.

## 4. Unmanaged is a legitimate professional choice

This is the most opinionated stance in the tool, and it is held deliberately. The Dataverse community has long treated unmanaged-in-production as amateurism. Flowline exists partly to disagree, loudly. The problem was never the package type. It was the tooling: without proper Git tracking, orphan cleanup, DTAP gates and deployment discipline, unmanaged solutions drift and become unmanageable. With those things, they don't.

[Prod-as-master (§2)](#2-drift-is-structural-not-a-discipline-failure) is itself an argument for unmanaged. Branching from production means copying a live environment into a fresh dev environment and continuing to work there, and that only works if the components stay editable. Unmanaged components do. Managed components are locked in the target environment: copy a managed production into a new dev environment and you cannot freely edit what you find, because the authoring source lives elsewhere. Choosing managed for a customer solution forfeits the branch-from-prod workflow the whole model is built on.

Flowline's orphan cleanup, Git-tracked solutions, clean diffs and promotion gates answer every legitimate argument for mandatory managed solutions. Managed deployment is fully supported, but it is never the default posture, and it is never presented as the "serious" option for the customer's own customizations.

## 5. Registration lives next to the code

Which message a plugin runs on, and which form event a script handles, is written in the code itself: `[Step]`, `[Filter]`, `[PreImage]` and `[PostImage]` on the plugin class, and `flowline:onload`, `flowline:onsave` and the other annotations beside the handler. Dataverse holds a copy that `push` keeps in line. Nothing about registration lives only in the org.

You see what runs and when it fires in one place, without the Plug-in Registration Tool or a separate `spkl.json`. That's [Locality of Behaviour](https://htmx.org/essays/locality-of-behaviour/), and Flowline applies it wherever the platform allows.

Because the code is the record, the org can always be rebuilt from it. Delete the assembly, push again, and every step and image comes back.

It matters more with AI in the loop. An agent that registers steps by running commands leaves the org right and the reason nowhere, and running it again may give a different result. An agent that writes an attribute leaves a declaration you can review, diff and push again with the same result.

## 6. Convention over configuration

Never stated as a slogan, but present in every feature. Plugin step behaviour is derived from class names: `AccountPostCreatePlugin` maps to PostOperation, Create, account, sync without any config. Web resource dependencies are inferred from base-name matching and in-source `// flowline:depends` annotations. No `spkl.json`. No dependency config file. The folder structure is prescribed and discoverable by convention.

The solution file (`.sln`/`.slnx`) is the folder config. Flowline discovers all three projects, solution package, plugins and web resources, by reading the solution file, so there's no `Paths` block in `.flowline`. No second place to state what the solution file already states, and no drift risk between the two.

The constraint that keeps this honest: convention must still be obvious to the developer. Convention without discoverability is just magic. Flowline makes its conventions visible through naming, folder structure, attribute documentation, and verbose output that shows exactly what was inferred.

## 7. Delegate to the platform, build only the gap

When PAC CLI appeared as Microsoft's official Power Platform CLI, the decision was clear: delegate auth, solution import/export and environment management rather than own them.

Flowline is a workflow layer, not a platform. It does not re-implement what PAC CLI already does well, and when PAC CLI improves, Flowline benefits automatically. This is a deliberate bet on staying thin and composable rather than comprehensive and self-contained, which is the right trade-off for a community tool built on top of an actively developed official CLI.

Where PAC has no answer, like attribute-driven plugin registration, a Git-based push loop, pull summaries, WebResources scaffolding and AI-native schema context, Flowline fills the gap with its own implementation.

## 8. Safety before action, confidence before commitment

Every destructive operation supports `--dry-run`. DTAP promotion gates enforce environment order and block deploys that would skip steps. Error messages include the corrective command verbatim, so you get not just what went wrong but exactly what to run next. Structured exit codes follow de facto CLI conventions (curl, git) so agents and scripts can act on them without parsing text.

The consistent goal: the developer knows exactly what will happen before it happens.

But the tool never paralyzes. Every guard has an explicit escape hatch: `--force`, `--no-delete`, `--skip-dtap-check`. The posture is protect by default, trust explicitly. A developer who knows what they are doing can always override. A developer who doesn't is protected from unintended consequences.

## 9. Respect the developer's intelligence

The tone-of-voice guide is a philosophy document disguised as a style guide: talk like a smart colleague who knows their stuff and doesn't waste your time. No preamble, no hedging, no "attempting to." Verbose mode shows exact commands to copy-paste, not summaries of what happened.

This extends to the attribute documentation. `[Step]` explains *why* each pipeline stage exists: *Validation* runs before the transaction opens, *Pre* is inside the transaction, *Post* is after the save but inside the same transaction, and *PostAsync* is after the committed transaction. The tool treats developers as capable of understanding the Dataverse execution model if it's explained well once, then gets out of the way.

Flowline doesn't hide complexity. It explains it once, then keeps it off the daily path.

## 10. AI-native, not AI-bolted-on

An AI agent is a first-class user of Flowline, not a bolt-on. The design question was never "can we add AI features?" but "can an agent drive this tool as confidently as a human, without extra prompting or guessing?" An agent that can't tell what happened can't be trusted to act on it, so the answer had to land in the command surface rather than beside it.

Everything else follows from that. The tool speaks in structured exit codes an agent can branch on instead of parsing prose. Errors carry the exact command to run next. The repo stays honest about its own state, regenerating `DATAVERSE_CONTEXT.md` and `AGENTS.md` on every pull rather than leaving a stale opt-in. Flowline even ships as an [installable agent plugin](https://github.com/RemyDuijkeren/Flowline/wiki/12-AI-Agents) for Claude Code and Codex, so the agent knows how to drive it before you've cloned anything.

## 11. Idempotency as a constraint, not an afterthought

Clone is explicitly safe to re-run on an existing project. `AGENTS.md` and `CLAUDE.md` writes both check before writing, so existing content is never overwritten. `AGENTS.md` mutation (schema context section) is append-only. Push converges Dataverse to source state on every run. `DATAVERSE_CONTEXT.md` self-heals on every pull.

Idempotency is chosen repeatedly as a design constraint across unrelated features. The belief behind it: the tool should be safe to run at any time, in any order, without requiring the developer to track what has already been done. If a command is safe to run twice, you can run it without thinking about it.
