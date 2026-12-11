# Service-Center-Orch
Application requirements, Pega Blueprint review revisions and sprint work for the Service Center applications.

Blueprints are reviewed and imported with the PegaAIDev Claude Code skills `pega-blueprint-review` and `pega-blueprint-import`. Each review runs on its own branch (`blueprint-review/<BlueprintID>-Revision<N>-...`) and is merged by PR; imports are merged from `chore/<BlueprintID>-Revision<N>-import<N>` branches.

## Folder structure

```
Service-Center-Orch/
├── README.md
├── .gitattributes
├── .gitignore
└── <BlueprintID>/                         # one folder per Pega Blueprint, e.g. BPJP-181091 (Car Service Center Management)
    ├── Req-Docs/                          # business requirement documents (input to the review)
    ├── Revisions/                         # one folder per Blueprint review run
    │   └── Revision<N>/
    │       ├── summary.md                 # status: Not approved / Approved / Imported
    │       ├── analysis.md                # findings against requirements and Pega best practice
    │       ├── traceability.md            # requirement → Blueprint mapping
    │       ├── change-log.md              # changes made in the Blueprint during the review
    │       ├── review-status.json         # machine-readable status, reviewer, files, imports
    │       ├── <BlueprintID>-Revision<N>.blueprint   # saved on approval (opaque binary)
    │       ├── <BlueprintID>-Revision<N>.pdf         # saved on approval
    │       └── import-result<N>.md        # one per import run
    └── Sprints/
        ├── Pre-Sprint/
        │   ├── User Stories.md            # stories for open review findings (written by pega-blueprint-review)
        │   └── TestCases/                 # test cases for the pre-sprint stories
        └── Sprint<N>/                     # every sprint folder has this structure
            ├── TestCases/                 # test cases for the sprint's stories
            └── UIFrames/                  # UI frames / wireframes for the sprint
```

## Current content
| Blueprint | Application | Latest revision | Sprints |
|---|---|---|---|
| BPJP-181091 | Car Service Center Management | Revision1 | Pre-Sprint, Sprint1 |

## Conventions
- Never commit directly to `main`; every change goes through a PR.
- Revision folders are written by the skills in a locked format; do not edit them by hand.
- New sprint folders are created as `Sprint<N>/` with empty `TestCases/` and `UIFrames/` (each holds a `.gitkeep` until real files are added).
- Temporary files (`.playwright-tmp/`, `.work/`) are git-ignored and never committed.