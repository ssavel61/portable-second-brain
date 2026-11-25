# Glossary

Plain meanings for the terms these files use.

| Term | Meaning |
| --- | --- |
| Brain, private brain | Your private folder of shared rules, methods, profile and project index. The README calls it the shared rules folder. |
| Entrypoint | The file a tool reads first when it starts in a project. Here that is the project's `AGENTS.md`, which Codex reads directly and Claude Code reads through `CLAUDE.md`. |
| Pointer | A line in a file that tells the tool to read another file, such as the shared rules. |
| Adapter | A short file that exists only to point a tool at the real instructions. `CLAUDE.md` containing `@AGENTS.md` is an adapter. Durable rules do not go in it. |
| Router | An optional short pointer in a tool's user-level instructions that sends every session to your shared rules. |
| Source map | The list in a project's README that says which file owns what: current tasks, decisions, handoffs and outputs. |
| Current state | The project record that holds the current task, its status and the next action. It can be an existing tracker or a small `STATE.md`. |
| Tracker | Whatever the project already uses to record tasks and status. |
| Handoff | A short note written at the end of a session for the next one. It summarizes and points to current state. It does not replace it. |
| Pickup | Starting a new session and finding where the work stands from the saved files. |
| Authority | What currently permits or decides something: the user's current request and the project's current records. |
| Bounded task, bounded trial | One small piece of work or one test with a stated limit and a result you can observe. |
| Candidate lesson | A proposed improvement to how you work. It stays a candidate until the owner confirms it and a trial supports it. |
| Fixture | The fictional example project used for the walkthrough and the platform check. |
| Owner | The person accountable for a project or for the shared rules. |
| Domain | Which part of life the material belongs to: personal, career, or employer and client. |
| Recovery copy | A saved copy of a file or folder, kept so the original can be restored. |
| Starter | This repository: the blank, reusable version of the files. |
