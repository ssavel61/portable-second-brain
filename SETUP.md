# Setup

This connects one existing project to a private folder of shared rules. It is for one person using local Markdown files with Codex, Claude Code or both. The folder roles also work without either tool.

Setup is manual. A file manager and a plain-text editor are enough. You need no symlink, administrator rights or installer. Install and sign in to your AI tool separately, using its official instructions.

These instructions have not been validated by an independent new user.

## Quickstart: one existing project

Terms such as entrypoint and source map are defined in the [glossary](docs/GLOSSARY.md). This page uses plain words where it can.

### 1. Back up what you will change

In your project, copy these files somewhere outside the project if they exist: `AGENTS.md`, `CLAUDE.md` and `README.md`. Note the project's actual root folder, and its Git branch and status if it uses Git. Do not run setup while a production job is active in the project.

Look only at this project and its instruction files. Do not scan unrelated folders or collect sensitive content.

### 2. Create your private shared rules folder

Pick a stable private folder outside this repository. This is your private brain. Copy these into it, keeping the two folders side by side so the links between them still work:

- `brain/RULES.md`
- `brain/METHODS.md`
- the whole `templates/` folder (six files)

Then, inside your private folder, copy `templates/PROFILE.md` to `PROFILE.md` and `templates/PROJECT_INDEX.md` to `PROJECT_INDEX.md` at the top level.

```text
your-private-brain/
  brain/
    RULES.md                ready to use as is; review it
    METHODS.md              ready to use as is
  templates/                six blank templates; leave them blank
  PROFILE.md                you fill this in
  PROJECT_INDEX.md          you fill this in
```

You now have ten files. Eight need no edits today:

- The two files in `brain/` work as they are. Read `RULES.md` once. The rules are starter defaults for you to review.
- The six files in `templates/` stay blank on purpose. You copy one when you need it: a handoff, a lesson, a file move.

Fill in the other two now:

- `PROJECT_INDEX.md`: replace the placeholder row with one row for your project. Give its purpose, its actual root folder and the file that holds its current task.
- `PROFILE.md`: write only preferences you have confirmed. Leave the rest blank. An empty field is correct when you do not know yet.

[examples/filled-templates](examples/README.md) has a fictional filled-in copy of each one.

Do not copy fictional project facts into your profile. Do not put personal values back into this repository. Leave employer-confidential names, paths and facts in their approved environment. This folder is now your private working copy. When this repository changes later, review and merge the changes. Do not overwrite your edited rules.

### 3. Add the pointer to your project

The pointer is a short block of text in the project's `AGENTS.md`. It tells the tool to read your shared rules and then the project's own files. Keep the project where it is.

**If the project has no `AGENTS.md`:** create a plain-text file named `AGENTS.md` in the project root with this content.

```text
# Project instructions

Read REPLACE_WITH_PRIVATE_BRAIN_PATH/brain/RULES.md.
Read this project's README and its named current-state source.
Before drafting, updating state, writing a handoff, or learning work, read
REPLACE_WITH_PRIVATE_BRAIN_PATH/brain/METHODS.md and apply the relevant method.
Read REPLACE_WITH_PRIVATE_BRAIN_PATH/PROFILE.md only when relevant preferences
can change the task; use PROJECT_INDEX.md there for cross-project navigation.
Use the closest project instructions and current verified sources.
For a missing source, report the gap; do not invent its contents.
```

**If the project already has an `AGENTS.md`:** read its existing rules first and keep them. Add the eight lines above, without the heading. The top of the file is a simple place for them. Do not overwrite what is there.

In both cases, replace every `REPLACE_WITH_PRIVATE_BRAIN_PATH` with the full path of the folder from step 2. The first line then looks like one of these:

```text
macOS: Read /Users/example-user/Second Brain/brain/RULES.md.
Windows: Read C:\Users\example-user\Second Brain\brain\RULES.md.
WSL: Read /home/example-user/second-brain/brain/RULES.md.
```

These are sentences for the assistant, not shell commands. Use only the `Read ...` sentence, without the platform label. Use full paths. `$HOME`, `%USERPROFILE%` and `~` are not guaranteed to expand in Markdown.

Confirm that you can open the named files from the project. If access is restricted, resolve that access request. Do not copy private content into a public repository to get around it.

### 4. Create `CLAUDE.md` if you use Claude Code

Codex finds `AGENTS.md` in the project by itself. Claude Code reads `CLAUDE.md`, so it needs one line that imports the same file.

**If the project has no `CLAUDE.md`:** create a plain-text file named `CLAUDE.md` in the project root with this single line.

```text
@AGENTS.md
```

**If the project already has a `CLAUDE.md`:** keep everything in it and add that line at the top.

An import that points outside the working folder can prompt for approval. Respect that choice. Check how your installed tool behaves. If you use only Codex, skip this step.

### 5. Say where the project's current state lives

The pointer in step 3 says "this project's README and its named current-state source". The README must name that source. If the project has no `README.md`, create one in the project root.

**If the project already has a tracker:** keep it. Add one line to the README that names it as the place for current tasks.

**If it has none:** add this section to the README and fill it in.

```text
Purpose: [the actual project outcome]
Domain: [personal, career, or approved employer/client]
Current task: [one bounded task]
Status and evidence: [what currently exists]
Next action and authority: [what can happen next]
Output destination: [within the owning project or its declared source]
```

Use information you have verified. Write "unknown" where you do not know. You do not need a separate `STATE.md`, a decisions folder or a skill to begin. The [project template](templates/PROJECT.md) lists more fields you can merge in later. The [example project README](examples/pocket-garden/README.md) shows them filled in.

### 6. Check that it works

Start a fresh session in the project root. Do not continue an old conversation. Ask this first:

> Read this project's instructions and the sources they name. Report the root and Git state if present, shared rules source, current task, authoritative evidence, mismatches, permitted next action, and proposed output destination. Cite the files you actually opened. Make no changes.

**Done looks like this.** The answer:

- names your shared `RULES.md` by its real path and shows it was opened
- states the current task and next action exactly as your README or tracker has them
- says where output would go
- lists the files it opened, and you can find each of those facts in those files yourself
- makes no changes

If the answer misses the shared rules, check the path in step 3 and the filename in step 4. If it states a task that is not in your files, that answer did not come from your files. Ask it to cite the file.

A model saying it read a rule is not enough. Next, give it one small real task. Inspect whether it uses current state, stays inside the task, files the result in the right place and leaves an accurate note of what is next.

A passed check does not prove every future session. Repeat it for each tool and each different root folder you use. The [platform check](docs/PLATFORM_CHECK.md) is the fuller version of this test, run on the fictional example. A Mac pass does not establish Windows behavior. A WSL pass does not establish native Windows behavior.

## Paths on macOS, Windows and WSL

The files and their roles are the same on each system. Only the actual paths and the tool environment change.

These are fictional examples, not required locations. Replace `example-user` and confirm the real folder in your file manager before you add a pointer.

| Environment running the agent | Example private brain home | Example existing project |
| --- | --- | --- |
| macOS | `/Users/example-user/Second Brain` | `/Users/example-user/dev/pocket-garden` |
| Native Windows | `C:\Users\example-user\Second Brain` | `C:\Users\example-user\dev\pocket-garden` |
| WSL2, if already used | `/home/example-user/second-brain` | `/home/example-user/dev/pocket-garden` |

WSL is a Linux environment on Windows. It is not required. A native Windows path and a WSL path are not interchangeable. If you use a Windows drive from WSL, verify its mounted path, for example `/mnt/c/Users/example-user/Second Brain`. Do not move an existing project to match this table. Check the agent's environment as well as the terminal's, because they can differ. See [official Windows guidance](https://learn.chatgpt.com/docs/windows/windows-app).

In shell commands, quote paths that contain spaces, using that shell's syntax. Keep the relative Markdown links in these files as written, with `/` separators and matching filename case. When you add a Markdown link to a path that contains spaces, wrap the destination in angle brackets, for example `[rules](</Users/example-user/Second Brain/brain/RULES.md>)`. When you add an outside path to a project README or state file, keep the project's own links pointing inside the project.

On Windows, show filename extensions in File Explorer and confirm that `AGENTS.md` and `CLAUDE.md` are not saved as `.md.txt`. Use a plain-text editor and UTF-8.

On either system, check whether the chosen location syncs to a cloud account and whether its files are available locally before an offline session. Local files do not make a cloud AI tool work offline.

If you use more than one computer, keep the shared methods the same but set the project and brain paths separately on each device. Review how private files travel and how conflicts are resolved before you sync. Never put filled-in profiles, private indexes or machine-specific paths into this repository. Employer-controlled material stays in its approved environment.

## When something is unclear, check the files first

Look at the existing instruction files, current-state files, relevant handoffs and Git before asking yourself or the assistant anything. Reuse answers those files already support. Then settle one open question at a time. Record assumptions as assumptions, not as preferences.

| What you find | Ask only if still unresolved | What the answer decides |
| --- | --- | --- |
| Several trackers that disagree | Which record is authoritative for this project? | The README's list of sources, and which records to reconcile |
| Career files inside personal projects | Is this personal creation, career development, or employer/client work? | Confidentiality and where it is filed |
| Rules in several copies | Which version owns the rule, and what actually differs? | The one home for the rule, and which files only point to it |
| A handoff that misses the next action | What observable result should the next session produce? | The current-state record |
| The same avoidable correction, repeated | Show one concrete before/after example; does it generalize? | A candidate lesson and a trial |
| A path that looks like cloud storage | What is synced, available offline, shared, and independently backed up? | Source and recovery choices |
| A tool that did not find the instructions | Which tool and actual starting folder failed? | A targeted check of the pointer file |

The first pilot is accepted when a new session can find current truth, take one authorized step, store the output in the right domain and explain what remains. Do not hold useful work back until you have inventoried everything.

At review, ask what failed in that task. Change the smallest responsible layer: project facts, the list of sources, a shared preference, a method or a tool's pointer file. Add folders and skills only for needs you have seen.

## Add a second project

Do this only after the first project has produced one useful task.

Repeat steps 3 to 6 in the next project, using the same private brain path. Add a row to `PROJECT_INDEX.md`. Folders that sit side by side do not inherit one another's rules, so each project needs its own pointer.

For broad discovery, you can add a short pointer to your private rules in the tool's user-level instructions. Inspect and back up those global instructions first. This repository does not install or change them.

## Undo

Restore the project's original `AGENTS.md`, `CLAUDE.md` and `README.md` from the backup in step 1. Delete any of those files that you created during setup and that did not exist before. Remove any pointer you added to user-level instructions. Then check that the project behaves as it did before. No file moves are needed for this pilot.

## Keep a first-use record

Keep a short private note: setup date, tool and version, the private brain and project roots you chose, files copied or merged, links you checked, the first useful task and its result, the fresh-session result, and any friction left. Have someone unfamiliar with the setup follow these instructions before you claim anyone can use it. An installation dry run can catch broken paths. It does not replace that person's experience.

Product references, checked while writing these instructions: [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [Claude Code memory and imports](https://code.claude.com/docs/en/memory). Consult current documentation when installed behavior differs.
