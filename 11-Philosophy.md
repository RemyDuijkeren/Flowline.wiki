# Philosophy

Flowline is opinionated. Every design decision traces back to a small set of convictions about what good Dataverse developer tooling looks like. This page makes those convictions explicit.

## 1. Code flows up, configuration flows down — DEV is the verification gate

The source-centric mantra — "source is always the truth, pack from local source and import" — is a story that breaks down in Dataverse. Entities, forms, views, relationships, and workflows cannot be authored from source files. They are created in the environment and snapshotted into source control. Pretending otherwise is the inconsistency.

Flowline embraces a dual-flow model instead:

- **Code assets** (plugins, web resources) flow **up**: `push` deploys the locally built DLL and web resources to DEV. Source drives Dataverse for these. Plugin steps, step images, and web resources missing from source are deleted on push — the code side is genuinely source-driven.
- **Dataverse configuration** (entities, forms, views, workflows, relationships) flows **down**: `sync` snapshots the DEV environment state and commits it to source control. The environment is the truth here. You cannot write entity definitions from files into Dataverse — you capture what the environment already knows.

The critical insight is what happens at deploy time. `deploy` packs from `Package/src/` — which contains the DLL captured during the last `sync`, not the current local build. That DLL was pushed to DEV, verified there, and snapshotted back. **Deploy promotes what was tested, not what was built last.** If you changed code after the last push but before deploy, the tested artifact is what ships.

The source-centric counterargument is reproducible builds: given source, reconstruct the artifact. Valid in general software engineering — but in Dataverse you are already environment-dependent for configuration. Flowline's model is internally consistent: everything flows through DEV. Git sits in the middle as the audit trail of verified states, not the authoring surface for Dataverse configuration.

This is why `deploy` has no equivalent of `pac solution pack`'s `--map` option — see [[07-Deploy#why-no-solution-mapping-map]] for the concrete mechanics of why substituting local build output at pack time undoes the guarantee this section describes.

**DEV is the verification gate. Git is the record.**

## 2. Convention over configuration

Never stated as a slogan, but present in every feature.

Plugin step behaviour is derived from class names — `AccountPostCreatePlugin` maps to PostOperation, Create, account, sync without any config. Web resource dependencies are inferred from base-name matching and in-source `// flowline:depends` annotations. No `spkl.json`. No dependency config file. The folder structure is prescribed and discoverable by convention.

The constraint that keeps this honest: **convention must still be obvious to the developer.** Convention without discoverability is just magic. Flowline makes its conventions visible through naming, folder structure, attribute documentation, and verbose output that shows exactly what was inferred.

## 3. Delegate to the platform — build only the gap

When PAC CLI appeared as Microsoft's official Power Platform CLI, the decision was clear: delegate auth, solution import/export, and environment management rather than own them.

Flowline is a workflow layer, not a platform. It does not re-implement what PAC CLI already does well. When PAC CLI improves, Flowline benefits automatically. This is a deliberate bet on staying thin and composable rather than comprehensive and self-contained — the right trade-off for a community tool built on top of an actively developed official CLI.

Where PAC has no answer — attribute-driven plugin registration, Git-based push loop, sync summaries, WebResources scaffolding, AI-native schema context — Flowline fills the gap with its own implementation.

## 4. Safety before action — confidence before commitment

Every destructive operation supports `--dry-run`. DTAP promotion gates enforce environment order and block deploys that would skip steps. Error messages include the corrective command verbatim — not just what went wrong, but exactly what to run next. Structured exit codes follow de facto CLI conventions (curl, git) so agents and scripts can act on them without parsing text.

The consistent goal: the developer knows exactly what will happen before it happens.

But the tool never paralyzes. Every guard has an explicit escape hatch — `--force`, `--no-delete`, `--skip-dtap-check`. The posture is **protect by default, trust explicitly**. A developer who knows what they are doing can always override; a developer who doesn't is protected from unintended consequences.

## 5. Respect the developer's intelligence

The tone-of-voice guide is a philosophy document disguised as a style guide: talk like a smart colleague who knows their stuff and doesn't waste your time. No preamble, no hedging, no "attempting to." Verbose mode shows exact commands to copy-paste, not summaries of what happened.

This extends to the attribute documentation: `[Step]` explains *why* each pipeline stage exists — Validation runs before the transaction opens, Pre is inside the transaction, Post is after the save but inside the same transaction. The tool treats developers as capable of understanding the Dataverse execution model if it's explained well once, then gets out of the way.

Complexity is never hidden. It is explained clearly, then removed from the daily path.

## 6. Unmanaged is a legitimate professional choice

This is the most opinionated stance in the tool, and it is held deliberately.

The Dataverse community has long treated unmanaged-in-production as amateurism. Flowline exists partly to disagree — loudly. The problem was never the package type. It was the tooling: without proper Git tracking, orphan cleanup, DTAP gates, and deployment discipline, unmanaged solutions drift and become unmanageable. With those things, they don't.

Flowline's orphan cleanup, Git-tracked solutions, clean diffs, and promotion gates are a direct answer to every legitimate argument for mandatory managed solutions. Managed deployment is fully supported — but it is never the default posture, and it is never presented as the "serious" option.

## 7. AI-native — not AI-bolted-on

The AI integrations in Flowline are not cosmetic additions. They are designed as a coherent system.

Structured exit codes aligned with curl and git conventions let agents interpret outcomes without parsing text. Error messages include verbatim corrective commands for the four most actionable codes — agents can extract and run them. The `AGENTS.md` scaffold follows the "what + when + what-changes-after" pattern across every command description, optimised for agent decision-making. `DATAVERSE_CONTEXT.md` is always regenerated on sync — no opt-in, always current.

The key design decision: one `AGENTS.md` file covers the full agent surface. Codex and GitHub Copilot read it directly; Claude Code only auto-loads `CLAUDE.md`, so clone also scaffolds a one-line `CLAUDE.md` (`@AGENTS.md`) that imports the same content. A single source of truth for every AI assistant working in the repo, no duplicated instructions to keep in sync. This is systems thinking, not feature thinking.

## 8. Idempotency as a constraint, not an afterthought

Clone is explicitly safe to re-run on an existing project. `AGENTS.md` and `CLAUDE.md` writes both check before writing — existing content is never overwritten. `AGENTS.md` mutation (schema context section) is append-only. Push converges Dataverse to source state on every run. `DATAVERSE_CONTEXT.md` self-heals on every sync.

Idempotency is chosen repeatedly as a design constraint across unrelated features. The belief behind it: the tool should be safe to run at any time, in any order, without requiring the developer to track what has already been done. A command that is safe to run twice is a command you can run with confidence.

---

## Distilled

Flowline believes the Dataverse developer deserves tooling that respects their intelligence, protects their work, stays out of their way, and gives them full confidence before anything touches a live environment. Source control is the centre of gravity, not the Maker Portal. Unmanaged can be professional if the tooling is right. And it is building deliberately for a world where AI agents are first-class participants in the development loop.
