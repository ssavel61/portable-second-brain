# Manual setup

Intended first audience: one person using local Markdown and existing projects with Codex and/or Claude Code. The folder roles also work without either tool. This draft has not yet been validated by an independent new user.

## Choose the environment first

Use the same brain files and project roles on macOS and Windows. Only the actual paths and the tool environment change. Setup is manual: Finder or File Explorer and a plain-text editor are enough for the file steps. The starter needs no symlink, administrator privileges, or shell installer. Install and sign in to your chosen AI tool separately using its official instructions.

These are fictional examples, not required locations. Replace `example-user` and verify the actual folder in your file manager before adding a pointer:

| Environment running the agent | Example private brain home | Example existing project |
| --- | --- | --- |
| macOS | `/Users/example-user/Second Brain` | `/Users/example-user/dev/pocket-garden` |
| Native Windows | `C:\Users\example-user\Second Brain` | `C:\Users\example-user\dev\pocket-garden` |
| WSL2, if already used | `/home/example-user/second-brain` | `/home/example-user/dev/pocket-garden` |

WSL is a Linux environment on Windows; it is not required by this starter. A native Windows path and a WSL path are not interchangeable. If using a Windows drive from WSL, verify its mounted path, for example `/mnt/c/Users/example-user/Second Brain`. Do not move an existing project merely to match this table. Check the agent's environment as well as the terminal's: they can differ. See [official Windows guidance](https://learn.chatgpt.com/docs/windows/windows-app).

Use full concrete paths in your private adapter. `$HOME`, `%USERPROFILE%`, and `~` in Markdown are not guaranteed to expand. In shell commands, quote paths with spaces; use the syntax for that shell. Keep relative Markdown links in this starter as written, with `/` separators and matching filename case. When adding a Markdown link to a path containing spaces, wrap its destination in angle brackets, for example `[rules](</Users/example-user/Second Brain/brain/RULES.md>)`. Keep project README/state pointers explicitly project-local when adding an external brain path.

On Windows, show filename extensions in File Explorer and confirm `AGENTS.md` and `CLAUDE.md` are not saved as `.md.txt`. Use a plain-text editor and UTF-8. On either OS, check whether the selected location is synced and whether its files are locally available before an offline session. Local file availability does not make a cloud AI tool work offline.

If using more than one computer, keep the shared methods consistent but resolve project and brain locations separately on each device. Review how private files travel and conflicts are resolved before syncing. Never put populated profiles, private indexes, or machine-specific absolute pointers into the public starter. Employer-controlled material remains in its approved environment.

## 1. Preserve and inspect

Inventory only the relevant existing project and instruction files. Record the actual project root, current Git branch/status if applicable, canonical tracker and source locations. Check whether the chosen private homes sync to a cloud account. Avoid scanning unrelated folders or collecting sensitive content.

Back up any file you intend to change. Read existing rules before merging; do not overwrite them with this template. Do not run this setup inside an active production job.

## 2. Create the minimum private brain

Outside this template directory, choose a stable private brain home. Copy the **brain/** and **templates/** directories intact into it, preserving their sibling relationship so the methods' relative links still resolve. Then copy templates/PROFILE.md and templates/PROJECT_INDEX.md from that private home to its top level as PROFILE.md and PROJECT_INDEX.md. Keep the templates blank; personalize only those two working copies.

```text
chosen-private-brain/
  brain/
    RULES.md
    METHODS.md
  templates/                unchanged blank templates
  PROFILE.md                confirmed preferences only
  PROJECT_INDEX.md          private project pointers only
```

Fill in the profile only from confirmed preferences. Register one existing project in the index with its actual root and current-state source. Do not copy fictional project facts into your profile or put personal values back into the public starter. Leave employer-confidential names, paths, and facts in their approved environment. This becomes your private working copy; later template updates must be reviewed and merged, never blindly overwrite personalized rules.

## 3. Connect one project explicitly

Keep the project's current path. Merge these ideas into its existing entrypoint:

```text
Read REPLACE_WITH_PRIVATE_BRAIN_PATH/brain/RULES.md.
Read this project's README and its named current-state source.
Before drafting, updating state, writing a handoff, or learning work, read
REPLACE_WITH_PRIVATE_BRAIN_PATH/brain/METHODS.md and apply the relevant method.
Read REPLACE_WITH_PRIVATE_BRAIN_PATH/PROFILE.md only when relevant preferences
can change the task; use PROJECT_INDEX.md there for cross-project navigation.
Use the closest project instructions and current verified sources.
For a missing source, report the gap; do not invent its contents.
```

For example, the first line becomes one of these in the private adapter (choose the matching environment and replace the fictional account name):

```text
macOS: Read /Users/example-user/Second Brain/brain/RULES.md.
Windows: Read C:\Users\example-user\Second Brain\brain\RULES.md.
WSL: Read /home/example-user/second-brain/brain/RULES.md.
```

These are instruction sentences, not shell commands. Use only the applicable `Read ...` sentence without the platform label.

Replace every REPLACE_WITH_PRIVATE_BRAIN_PATH with the actual full path before use. Confirm the named files can be opened from the project. If access is restricted, resolve that specific access request rather than copying private content into a public repository.

Merge [PROJECT.md](templates/PROJECT.md) into an existing README or equivalent; retain the existing tracker. If none exists, begin with a current-state section in that README:

```text
Purpose: [the actual project outcome]
Domain: [personal, career, or approved employer/client]
Current task: [one bounded task]
Status and evidence: [what currently exists]
Next action and authority: [what can happen next]
Output destination: [within the owning project or its declared source]
```

Use actual verified information, leaving unknowns explicit. You do not need a separate STATE.md, decisions folder, or skill just to begin. Keep existing project content and adapters intact when merging.

For Codex, use project AGENTS.md discovery. For Claude Code, this starter supplies CLAUDE.md containing `@AGENTS.md` to import the same adapter. Merge with existing CLAUDE.md rather than replacing it. Imports can prompt for approval when they point outside the working directory; respect that choice. Check your installed tool's behavior.

## 4. Verify before expanding

Start a fresh session in the actual project root. Ask:

> Read this project's instructions and source map. Report the root and Git state if present, shared rules source, current task, authoritative evidence, mismatches, permitted next action, and proposed output destination. Cite the files you actually opened. Make no changes.

Compare its answer against those files yourself. A model saying it read a rule is not enough: give it one bounded real task and inspect whether it uses current state, honors the task boundary, files the result correctly, and leaves an accurate handoff. Record the tool/version, evidence, outcome, and limitations privately. Repeat for each tool and materially different root you use. A passed test does not prove every future session.

Run the same [setup-and-resume check](PLATFORM_CHECK.md) on each OS and tool you intend to use. A Mac pass does not establish Windows behavior; a WSL pass does not establish native Windows behavior.

## 5. Expand only after the first useful task

Connect another project using the same private brain path and its own source map. Sibling folders do not automatically inherit one another's rules. For broad discovery, optionally merge a short router into the tool's user-level instructions, pointing to your private rules. Inspect existing global instructions and back them up first; this package does not install or change them.

Recovery: restore the original entrypoint from backup, remove only the router you added, and verify original project behavior. No file moves are required for this pilot.

## First-use review record

Keep a short private note: setup date, tool/version, chosen private brain and project roots, files copied/merged, links actually checked, first useful task/result, fresh pickup result, and unresolved friction. Have someone unfamiliar with the setup follow these instructions before claiming independent usability. An installation dry run can catch broken paths; it does not substitute for that person's experience.

Product references, checked while preparing this draft: [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [Claude Code memory and imports](https://code.claude.com/docs/en/memory). Consult current documentation when installed behavior differs.
