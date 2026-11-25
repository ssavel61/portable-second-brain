# Architecture

The brain stores reusable ways of working. Each project owns its facts, source documents, decisions, current work, and results. A small private project index connects them; it does not copy all their context.

```mermaid
flowchart TD
    Request[Current request] --> Project[Project entrypoint]
    Rules[Shared rules and selected methods] --> Project
    Project --> Sources[Current project sources and state]
    Sources --> Task[Bounded task and verification]
    Task --> Record[Project result and handoff]
    Record --> Candidate[Candidate reusable lesson]
    Candidate --> Review[Human confirmation and relevant trial]
    Review --> Rules
```

## One owner for each kind of knowledge

| Information | Home | Update trigger |
| --- | --- | --- |
| Shared working preferences | Private brain profile and rules | Explicit confirmation or reviewed correction |
| Reusable methods | Private brain methods | Observed failure, reviewed lesson, relevant trial |
| Project purpose and source map | Project README or existing equivalent | Scope or source changes |
| Current task and next action | Existing project tracker or small STATE.md | Material progress or changed decision |
| Decisions and verification | Existing project records | Decision or meaningful result |
| Session handoff | Project handoff | Session boundary requiring continuity |
| Cross-project navigation | Private project index | Project added, moved, archived, or rerouted |
| Resume and career evidence | Private career workspace | Career change or document revision |
| Employer or client facts | Their approved environment | Their policy and project process |

A handoff summarizes and points to authority. A newer verified project decision supersedes an older handoff. If sources disagree materially and neither is authoritative, identify the conflict before the dependent action.

## Minimum useful implementation

Start with shared rules, one project entrypoint (the instruction file a tool reads first), and one current-state record. Other terms are in the [glossary](GLOSSARY.md). Reuse an existing tracker instead of creating another. Add a separate handoff only when continuity needs it; add a method only when a real workflow needs it. Skills are optional packaging for mature repeatable methods, not a requirement for every folder.

Instructions aid consistent behavior but do not enforce access controls or guarantee that a model will follow them. Verify source discovery and observable task behavior in each tool and context you actually use.
