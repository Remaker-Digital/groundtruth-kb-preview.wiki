# Status and Roadmap

GT-KB is pre-release. This page states what the preview contains, what it does not establish, and what
comes next. It makes no claim of acceptance, production use, performance or test results.

## What the preview contains

| Item | Version | State |
| --- | --- | --- |
| Target architecture (`docs/architecture.md`) | Sections 1 to 11 | Design intent |
| Reader walkthrough (`docs/reader-path.md`) | | Design illustration |
| gtkb-protocol | 0.1.1 | Source candidate under independent review |
| gtkb-authority | 0.1.0 | Source candidate under independent review |

gtkb-protocol 0.1.1 is the successor of the first candidate, 0.1.0. It keeps the same public wire
surface, adds canon reference comments in the source, and adds a public-contract test in `tests/`.

## What the preview does not establish

- **No release.** There is no published package and no supported install.
- **No acceptance.** A source file, a successful dependency installation or a built wheel does not
  establish acceptance. Each module's accepted scope and limitations will come from its independent
  review.
- **No integration result.** The two modules are designed to work together, but their combined
  behavior against a real PostgreSQL database is later integration work.
- **Tests are mostly outside the preview.** Each module has an independent peer test harness, kept
  outside the preview while its review runs. The preview includes the gtkb-protocol public-contract
  test. gtkb-authority tests are not included yet.
- **No production use.** Nothing here is offered for production use.

## Module status

| Module | Status |
| --- | --- |
| gtkb-protocol | Source candidate 0.1.1 in this preview |
| gtkb-authority | Source candidate 0.1.0 in this preview. A newer candidate is in progress and will be added in a later update. |
| gtkb-execution | A first candidate is in progress and will be added in a later update |
| gtkb-context | Design stage |
| gtkb-home | Design stage |
| groundtruth-kb (product package) | Not in the preview. Its license inventory is under way. |

## Known limits of the current candidates

From the module READMEs and source:

- gtkb-authority 0.1.0 pins `gtkb-protocol==0.1.0`, which this preview does not include. Installing it
  next to protocol 0.1.1 requires overriding that pin. The next gtkb-authority candidate pins 0.1.1.
  Protocol 0.1.1 has the same public wire surface as 0.1.0.
- The session, bridge, Dispatcher and project-commit services are not in gtkb-authority 0.1.0. Their
  routes return `capability_unavailable`, although the schema already holds their tables.
- A failed COMMIT acknowledgment is an uncertain outcome that requires a current and history readback
  before retry. A distinct structured unknown-commit outcome is not yet provided.
- Server timeouts and cooperative checkpoints do not guarantee interruption of blocked network I/O
  inside the database driver.
- The first database transport is IPv4 loopback with SCRAM authentication, optionally with verified
  TLS.
- Python metadata allows 3.11 or later. The first target is CPython 3.14 on Windows.

## Roadmap

The order below follows the design's approach: complete components first, then a dedicated
integration workstream, then installation and release. It has no dates.

1. **Complete the independent reviews** of the current candidates, and record each module's accepted
   scope and limitations.
2. **Add the newer gtkb-authority candidate and the first gtkb-execution candidate** to the preview.
3. **Design and build gtkb-context** (authored architecture text, skills, context composition,
   per-harness projection, historical retrieval) and **gtkb-home** (local setup, configuration,
   service lifecycle, the Home browser interface, diagnostics).
4. **Integrate** substantially complete components along a global happy path: from a specified change,
   through an authorized project and an independently verified result, to a project commit.
5. **Complete the product package**, the `gt` command line, and its license inventory.
6. **Release**: a public Windows 10 and 11 install and upgrade, verified from the exact released
   artifact through the normal package and installation path.

Later milestones named in the module documentation include full bridge lifecycle and repository
finalization, LAN use, and physical backup and recovery.

## How this preview is maintained

The preview is updated by hand at milestones. Its Git history starts fresh and is not the project's
development history. Source in the preview is copied from the candidates with small recorded comment
edits: internal tracker references and code names are removed, two license header lines are adjusted,
and em dashes in docstrings are replaced. Logic and runtime strings are unchanged.
