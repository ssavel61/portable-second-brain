# Portable Second Brain

A file-based second brain for shared rules, project context, persistent memory, and continuous improvement across AI tools.

Repository name: `portable-second-brain`.

**Status: experimental starter.** Fictional examples only. Licensed under [MIT](LICENSE).

Bounded Codex and Claude trials exercised current-source selection, local drafting, and fresh pickup from saved files. The trials exposed unsourced instructions in initial drafts; a project-specific evidence clarification corrected that failure in the retests. Installation/link checks and entrypoint rollback were also checked. These were assistant-run checks in configured environments, not independent-user validation. Independent human first-use testing and demonstrated benefit in normal work remain open.

The file architecture is intended for macOS and Windows, with optional WSL use. [Setup](SETUP.md) includes platform-specific path examples; [the shared verification procedure](PLATFORM_CHECK.md) defines what to check on each environment. A bounded macOS trial on October 4, 2026 verified separate brain/project paths containing spaces, local drafting in Codex, and fresh file-based pickup in Claude Code after clarifying the example entrypoint. Native Windows and WSL validation remain pending. Do not treat platform-neutral files as proof of tool behavior on every OS.

The first useful outcome: resume one project in a new session, identify the authoritative next action, and file its output without mixing personal and career material.

## Start with one real project

1. Read [the architecture](ARCHITECTURE.md) and [shared rules](brain/RULES.md).
2. Follow [setup](SETUP.md) to choose private homes and connect one project. Preserve existing files and locations.
3. Use [onboarding](ONBOARDING.md) to resolve only the gaps your current documents do not answer.
4. Try [the fictional walkthrough](examples/pocket-garden/WALKTHROUGH.md), then a bounded task in your own project.
5. Record the result with [the session method](brain/METHODS.md). Improve a method only when evidence supports it.

## Find what you need

| Need | Read |
| --- | --- |
| Mac / Windows setup and fresh-session check | [Platform check](PLATFORM_CHECK.md) |
| Where files belong, local versus synced | [Folder map](FOLDER_MAP.md) |
| Shared judgment and authority | [Rules](brain/RULES.md) |
| Start, execute, close, and learn | [Methods](brain/METHODS.md) |
| Personalize without inventing preferences | [Profile template](templates/PROFILE.md) |
| Add a project without rebuilding its tracker | [Project template](templates/PROJECT.md) |
| Resume across tools or sessions | [Handoff template](templates/HANDOFF.md) |
| Improve a recurring workflow | [Lesson template](templates/LESSON.md) |
| Plan a backed-up file move | [Move template](templates/MOVE_BATCH.md) |
| Maintain or recover the system | [Maintenance](MAINTENANCE.md) |
| Prepare a separate public release | [Release review](RELEASE_REVIEW.md) |

This package is the reusable template. Keep your populated profile, project facts, handoffs, and evidence in private locations outside it. There is no installer, automatic file organizer, cloud service, or external memory database.
