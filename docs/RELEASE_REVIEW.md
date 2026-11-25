# Maintainer release checklist

Project: Portable Second Brain. Repository name: `portable-second-brain`. Use this checklist for each exact release candidate. Record real approvals and evidence privately; the checklist itself grants no permission to publish.

## Acceptance and evidence

- [ ] Confirm the audience, first-use outcome, scope, and examples with the owner.
- [ ] Review setup with a person unfamiliar with it: connect one disposable or backed-up project, complete a bounded task, and resume from saved context. Record the result and limitations privately.
- [ ] Run [the platform check](PLATFORM_CHECK.md) for each environment claimed as tested. Record macOS, native Windows, and WSL separately, including tool/version and fresh-session results. Leave unavailable environments pending; path review or emulation is not a native pass.
- [ ] Distinguish an independent human review from assistant-run fictional trials, structural checks, and installation dry runs. Do not claim a check passed without its evidence.

For an **experimental preview**, the owner may explicitly approve publication with independent-human validation still pending, provided README discloses that limitation. Record that acceptance before publishing. A general direction to prepare a package does not supply it. Complete independent-user review before claiming usability validation or readiness for broader adoption.

## Exact payload review

- [ ] Copy only PUBLIC_FILES.txt entries into a separate clean staging directory. Check the inventory for additions, missing files, symlinks, and hidden files.
- [ ] Read the candidate for private facts, identifiers, absolute personal paths, secrets, real project contents, metadata, and third-party rights. Supplement content review with scans; allow only explicitly approved public attribution.
- [ ] Verify links/imports and the relevant fictional scenarios. Keep test outputs, personalized files, and private receipts outside the release.
- [ ] Preserve the approved MIT LICENSE and notices; reconcile documentation and inventory after changes.
- [ ] Hash the exact candidate and verify an archive restores to the same files. Re-review after any change.

## Publication and live verification

- [ ] Obtain approval for the exact candidate, destination, visibility, commit attribution, publication action, and reporting configuration. Include any preview limitation being accepted.
- [ ] Initialize a separate repository only when authorized. Do not fork, clone, or change the visibility of a private operating-system repository. Inspect staged files and all candidate Git history before pushing.
- [ ] Use the approved public author identity; do not expose a private name or email through commit metadata.
- [ ] Publish the approved files, enable GitHub private vulnerability reporting, verify the reporting form and notification configuration, and read back the live repository and source files.
- [ ] Record live results and exceptions before calling release complete. Do not send an announcement, submit a test report, add collaborators, or enable other services without authorization for that action.

PUBLIC_FILES.txt is an inventory, not release approval. A .gitignore cannot erase previously published history. Keep real acceptance and account evidence outside this public package.
