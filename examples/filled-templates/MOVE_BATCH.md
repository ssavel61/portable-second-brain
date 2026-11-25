# Exact file move batch: fictional filled-in example

A filled-in copy of [templates/MOVE_BATCH.md](../../templates/MOVE_BATCH.md). **Not approved. Not executed.** It plans the routing case in section 3 of the [Pocket Garden walkthrough](../pocket-garden/WALKTHROUGH.md): a resume does not belong in a personal project. The file `resume-draft.md` is invented for this example and is not in the example project. The paths use the fictional `example-user` account.

- Goal, owner, date, and approved scope: move one resume draft out of the Pocket Garden project into the career workspace. Owner: the fictional project owner. Planned 2030-04-12. Approved scope: none yet.
- Source provider and actual sync/sharing state: local folder. Sync and sharing state unknown; check before approval.
- Exclusions, active tasks, and app-managed paths: every other file in the project. PG-01 is active, so STATE.md, DECISIONS.md and HANDOFF.md are not touched. No app-managed paths known.

| Exact source | Exact destination | Classification and reason | Collision/dependency check | Recovery location and verification |
| --- | --- | --- | --- | --- |
| `/Users/example-user/dev/pocket-garden/resume-draft.md` | `/Users/example-user/Work-and-Career/Career/resume-draft.md` | Career. Resume material belongs in the career workspace, not in a personal project | To do: confirm no project file links to it and no file of that name exists at the destination | To do: copy to `/Users/example-user/Recovery/2030-04-12/resume-draft.md`, open the copy and compare its hash with the source |

Before moving: not done. Permissions, dependencies and the recovery copy have not been checked.

Approval: none recorded. Advice about a destination does not authorize a file move.

Rollback: move the file back to the exact source path above. No pointer repairs are expected, to be confirmed by the dependency check. Keep the recovery copy until the owner accepts the result. Outcome: nothing has been moved.
