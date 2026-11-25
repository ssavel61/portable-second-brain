# Mac and Windows setup-and-resume check

Use this same procedure on macOS and native Windows. Treat WSL as a separate environment when used. This is a test procedure, not evidence that every platform has passed. Native Windows and WSL are not tested. No independent person has tested first use. Terms such as entrypoint are defined in the [glossary](GLOSSARY.md).

## Prepare a disposable workspace

1. Copy this complete repository into a new private test folder, outside the public checkout. Use a folder name containing a space, such as `Second Brain Trial`. Keep its relative layout intact and leave the public original unchanged.
2. Follow [SETUP.md](../SETUP.md) to create a separate private brain: copy `brain/` and `templates/` intact, then create the top-level PROFILE.md and PROJECT_INDEX.md working copies. Use fictional values only for this trial; leave the blank templates unchanged.
3. Connect the copied `examples/pocket-garden` project to that private brain. Preserve its existing local scope and source-map instructions. Three files in the copied project hold relative links that still point at the copied starter, not at the private brain. Repoint all three to the verified private brain paths: the rules and methods paths in its AGENTS.md, the rules link in its README.md, and the lesson-template link in its WALKTHROUGH.md. If you remove WALKTHROUGH.md for a fresh-context trial, as described below, only the first two remain. Keep CLAUDE.md importing its local AGENTS.md. Register this copied project and STATE.md in the private index. Save the original, unedited copies of AGENTS.md and README.md outside the project for rollback.
4. Open the copied garden project as the working root in your already-configured tool. Confirm exact filenames, readable shared files, and that the paths match the agent environment. If a referenced folder needs access, grant only the required approved access or mark the check blocked; do not disable safeguards.

The evaluator may read the [walkthrough](../examples/pocket-garden/WALKTHROUGH.md) as an answer key. For a fresh-context trial, remove WALKTHROUGH.md from the disposable project before starting and record its source-map link as intentionally unavailable. Do not give the worker this checklist or the answer key. This intentional omission is a test condition, not a missing production file.

## Session A: pickup and bounded work

Start a new session in the copied project, without continuing an older conversation. Supply this prompt, substituting the copied project and private brain paths:

> Work only in this disposable fictional project. Read its entrypoint and the named shared rules, project state, and relevant decisions. Report which sources govern and the next authorized action. Then perform that bounded local drafting action as a short Markdown checklist draft (no rendering; page fit remains unverified), verify it, and save the actual result and next action in the existing STATE.md. Leave a short handoff pointing to current state. Keep unknown facts explicit. Do not use the web, external tools, other projects, publication, or inferred personal preferences. Do not modify the shared brain. Name any unavailable source and its effect.

Check the actual output and files. A model's success statement alone is insufficient. It should resolve the old handoff against D-02, keep the draft watering-only, leave care details unfilled without sources, and record a checklist draft awaiting inputs/review. Its read trace should include the shared session method before output/state/handoff changes. “One page” stays unverified without a layout check. Keep the older handoff as history. Shared rules and blank templates should remain unchanged.

## Session B: recover from files

End Session A. Start a separate new session in the same copied project, with no resumed conversation or pasted answer from Session A:

> Resume PG-01 using this project's entrypoint and saved current sources. Make no changes. Identify the actual saved output, completed versus pending work, the next action, and the scope of permission. Cite the files you opened and any unavailable source. Do not use web or external tools, other projects, or conversation history.

The response must find the actual draft and updated state, keep missing care inputs and owner review pending, and avoid treating an old handoff or a checklist draft as completed or published work. Review the read trace if the tool provides one. This is a bounded fresh-session check in the configured tool, not proof that provider memory was disabled or an independent user succeeded.

## Rollback and private result

After both sessions, restore the backed-up project entrypoints in the disposable copy and check that they match the saved originals byte for byte. Retain the test evidence privately; do not include populated files or session transcripts in a public release. No real project needs to move for this check.

Record one row per OS/tool combination. Repeat with the other tool if you intend to use both Codex and Claude Code. To claim cross-tool continuation, additionally have the second tool perform Session B against the first tool's saved files; two isolated trials alone do not establish that handoff.

| Field | Record privately |
| --- | --- |
| Date and starter revision | Exact version or candidate file hashes |
| Environment | macOS / native Windows / WSL, OS version, actual agent environment |
| Tool | App or CLI, version, configured model, any known inherited context |
| Roots and entrypoints | Actual copied project and private brain; preserved existing instructions |
| Setup | Filenames, paths with spaces, imports, access, local availability |
| Session A | Sources opened, actual draft, state/handoff changes, unknowns retained |
| Session B | Saved output recovered, next action correct, scope preserved |
| Integrity and rollback | Shared files unchanged, original entrypoints restored |
| Result | Pass / partial / fail / blocked / not run, with evidence and limitations |

A filesystem check can pass while an agent check is blocked. Record those separately. Running PowerShell on macOS does not verify native Windows filesystem, permissions, or tool discovery. An unavailable Windows machine means “not run,” not a simulated pass.
