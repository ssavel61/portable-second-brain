# Suggested folder map

These are logical roles and illustrative paths. Keep established repositories and app-managed folders in place; map them into the index instead of relocating them to match a diagram.

```text
chosen-private-root/
  Personal/
    Brain/                  shared rules, profile, reusable methods, project index
    Projects/               non-code personal projects, created as needed
    Reference/              durable personal reference, created as needed
  Work-and-Career/
    Career/                 resumes, applications, career evidence
chosen-code-root/           existing code repositories; paths stay stable
chosen-recovery-root/       dated recovery copies and move manifests
employer-approved-root/    job/client information under their controls
```

Something you build for yourself is personal. Resume and career development material belongs in Work-and-Career. Current employer/client confidential work stays in the employer/client-approved environment, even when the method used is portable.

The roles above are the same on Mac and Windows. Map them to the verified paths for each device using [the setup examples](SETUP.md). A Windows `C:\...` path, a Mac `/Users/...` path, and a WSL `/home/...` path name different filesystem locations; the shared architecture does not translate or synchronize them automatically.

## File routing

| Item | Destination |
| --- | --- |
| Personal project code | Existing repository; register its path privately |
| Personal project source documents | That project's declared source, local or cloud |
| Resume or job application | Work-and-Career/Career |
| Employer planning document | Approved employer workspace |
| Shared working principle | Private Brain, stripped of domain-confidential facts |
| Generated export | Project exports, marked derived with source/version |
| Unknown download | Leave in place until classified; do not bulk move |
| Recovery copy | Dated recovery location with restore information |

An export is not the canonical source just because it is newer. A cloud shortcut or pointer is not a backup of its target. A local path may be synced; check the actual sync configuration and availability before labeling it local-only. Sync is not an independent backup and deletions can propagate.

Record each real project's source location, purpose, owner, sync status, and confidentiality in a private index. Do not add private links to this template repository. Use [the move plan](templates/MOVE_BATCH.md) for an exact approved batch, including original paths, verified recovery, collisions, and rollback.
