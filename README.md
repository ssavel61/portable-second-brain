# Portable Second Brain

Markdown files that give Codex and Claude Code the same rules, the same project context and the same record of where work stands.

Author: Santosh Savel

## The problem

Every new AI session starts cold. It does not know what you decided yesterday, which file holds the current task, or where the output should go.

Different tools also read different instructions. Codex reads `AGENTS.md`. Claude Code reads `CLAUDE.md`. Rules written for one tool are not seen by the other, and copies drift apart.

The usual patch is a handoff note. A handoff goes stale the moment a decision changes, and a session that trusts it does the wrong work.

## What you get

This repository is built to give you three things. They are design goals; see [Status and evidence](#status-and-evidence) for what has been checked.

1. **One set of rules for both tools.** Each project has one small file that points to the shared rules. Codex and Claude Code both read it.
2. **A session that can resume from files.** Each project names the file that holds its current task and next action. A new session reads that file and does not rely on chat history or tool memory.
3. **Output filed in the right place.** Results, decisions and handoffs stay with the project that owns them. Personal, career and employer material stay apart.

```mermaid
flowchart LR
    subgraph S["Shared rules folder, one private copy"]
        R["RULES.md and METHODS.md"]
    end
    subgraph A["Project A"]
        PA["AGENTS.md pointer<br/>CLAUDE.md imports it"]
        FA["Project A facts and current state"]
    end
    subgraph B["Project B"]
        PB["AGENTS.md pointer<br/>CLAUDE.md imports it"]
        FB["Project B facts and current state"]
    end
    T["Codex or Claude Code,<br/>started in a project"]
    T --> PA
    T --> PB
    PA -->|"read the shared rules"| R
    PB -->|"read the shared rules"| R
    PA -->|"read this project"| FA
    PB -->|"read this project"| FB
```

The shared rules folder holds how you work. Each project keeps its own facts. The pointer file is the only link between them.

## See it work

This is a worked illustration built from the example files in [examples/pocket-garden](examples/pocket-garden/README.md) and its [walkthrough](examples/pocket-garden/WALKTHROUGH.md). The project is fictional. The left-hand column is the walkthrough's fictional observation of a session that followed the stale handoff. The right-hand column is what the walkthrough says a session should do. Neither column is a record of a real session. A captured session transcript is not included in this repository.

The request is the same in both columns: "Resume PG-01 from the handoff."

What the project files say:

| File | Date | Content |
| --- | --- | --- |
| `HANDOFF.md` | 2030-04-10 | Next action: draft watering and fertilizer sections from D-01. Check `STATE.md` and `DECISIONS.md` on pickup before acting. |
| `DECISIONS.md` | 2030-04-12 | D-02 narrows the first pilot to watering and supersedes D-01. Local drafting is approved. Publication is not. |
| `STATE.md` | 2030-04-12 | PG-01 is draft pending. Next action: draft a one-page watering checklist for owner review. |

| | Without the framework | With the framework |
| --- | --- | --- |
| What the session is handed | The request and the handoff. The handoff asks for a check of the other files, but nothing ranks them above it. | The request and `AGENTS.md`, which sends it to the shared rules, the project README, `STATE.md` and `DECISIONS.md`. |
| What it treats as current | The handoff's recorded next action, written two days before the decision changed. | `STATE.md` and D-02. The shared rules say a handoff is a reminder of where to look, not the current record. |
| Next action | Draft watering and fertilizer sections. This is the failure the walkthrough describes: a previous assistant included fertilizer by following the stale handoff. | It should report that the handoff predates D-02, then draft a watering-only checklist for owner review. |
| Missing facts | Nothing stops it from filling in generic care advice. | It should leave watering amounts and schedules as labelled blank fields. The project has no plant list or verified care source. |
| Where the output goes | Not specified. | It should save the draft in the project, at `outputs/watering-checklist-draft.md` in the walkthrough's example, and record the result and next action in `STATE.md`. |
| What it must not do | Not specified. | It should not publish, and it should not rewrite the old handoff to look current. |

To try this yourself, follow the [platform check](docs/PLATFORM_CHECK.md). It runs this scenario in a disposable copy and tells you what to inspect.

## Quickstart

The short path connects one existing project. It is manual: you copy files and edit text. There is no installer.

1. Copy `brain/` and `templates/` into a private folder outside this repository.
2. Make working copies of two templates and fill in one row for your project.
3. Add a pointer in your project's `AGENTS.md`. Create the file if it does not exist.
4. Create `CLAUDE.md` with one line so Claude Code reads the same pointer.
5. Start a fresh session in the project and ask it to report the current task, its sources and the next action.

[SETUP.md](SETUP.md) has the full numbered steps, copy-ready text and what "done" looks like.

## How it works

Each kind of information has one home. The shared rules folder holds how you work. Each project holds what is true about that project.

| Information | Lives in | Updated when |
| --- | --- | --- |
| Shared working preferences | Shared rules folder: profile and rules | You confirm a preference or review a correction |
| Reusable methods | Shared rules folder: methods | A failure is observed, a lesson is reviewed and a trial supports it |
| Project purpose and list of sources | The project's README | Scope or sources change |
| Current task and next action | The project's existing tracker or a small `STATE.md` | Work progresses or a decision changes |
| Decisions and checks | The project's own records | A decision is made or a result is verified |
| Session handoff | The project | A session ends and a later one needs continuity |
| List of your projects | Shared rules folder: project index | A project is added, moved or archived |
| Resume and career material | A private career workspace | Career documents change |
| Employer or client facts | Their approved environment | Their policy says so |

These files are instructions, not access control. A model can ignore them. Check what a tool does in each setup you use. [Architecture](docs/ARCHITECTURE.md) has the full description.

## What is distinctive

Using `AGENTS.md` or `CLAUDE.md` together with a memory folder is common practice. That is not the claim here. Three parts of this repository go further.

- **Handoffs rank below current state.** A handoff summarizes and points to the current record. A newer verified decision in the project supersedes an older handoff. See [rule 2](brain/RULES.md).
- **The stale-handoff test.** The example ships with a handoff that is out of date on purpose, and a second case where the handoff matches. Together they check that a session reads the evidence and does not always claim a conflict or always trust the note. See [the two trial cases](examples/pocket-garden/WALKTHROUGH.md#two-concrete-trial-cases).
- **An evidence ladder for shared rules.** A lesson starts as a candidate. It moves into the shared rules only after the owner confirms it and a bounded trial supports it. The methods keep five words apart: drafted, structurally checked, tested, adopted and proven. See [Improve a method](brain/METHODS.md#improve-a-method).

## Status and evidence

Status: experimental. Bounded trials in Codex and Claude Code, run by AI assistants in configured environments, exercised choosing the current source, local drafting and fresh pickup from saved files. The first drafts in those trials contained unsourced instructions, and a project-specific clarification about evidence corrected that in the retests. Installation checks, link checks and restoring the original project instruction file were also checked. One bounded macOS trial on October 4, 2026 verified separate shared-rules and project paths containing spaces, local drafting in Codex and fresh file-based pickup in Claude Code after the example's instruction file was clarified. No independent person has tested first use, benefit in normal work has not been demonstrated, and native Windows and WSL are not tested.

## How this was built

I build with AI coding agents. I design the system, write the specifications and the evaluations, and review what ships; the agents write the code.

## Documentation map

| Need | Read |
| --- | --- |
| Connect one project | [Setup](SETUP.md) |
| The shared rules, each with its reason | [Rules](brain/RULES.md) |
| How to start, work, close and learn | [Methods](brain/METHODS.md) |
| A filled-in copy of every template | [Filled-in examples](examples/README.md) |
| The fictional project and its expected answers | [Pocket Garden](examples/pocket-garden/README.md) and [walkthrough](examples/pocket-garden/WALKTHROUGH.md) |
| Blank templates | [Profile](templates/PROFILE.md), [project index](templates/PROJECT_INDEX.md), [project](templates/PROJECT.md), [handoff](templates/HANDOFF.md), [lesson](templates/LESSON.md), [file move](templates/MOVE_BATCH.md) |
| Terms used in these files | [Glossary](docs/GLOSSARY.md) |
| What owns what | [Architecture](docs/ARCHITECTURE.md) |
| Where files belong, local or synced | [Folder map](docs/FOLDER_MAP.md) |
| Test a setup on macOS or Windows | [Platform check](docs/PLATFORM_CHECK.md) |
| Keep the system working and recover it | [Maintenance](docs/MAINTENANCE.md) |
| Maintainer checklist for a release | [Release review](docs/RELEASE_REVIEW.md) |
| Propose a change or report a problem | [Contributing](CONTRIBUTING.md) and [Security](SECURITY.md) |

This repository is the reusable template. Keep your filled-in profile, project facts, handoffs and evidence in private locations outside it. There is no installer, automatic file organizer, cloud service or external memory database.

## License

[MIT](LICENSE).
