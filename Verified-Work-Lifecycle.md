# Verified Work Lifecycle

GT-KB moves work through four stages: specify, plan and execute, verify with evidence, and review by a
context that did not author the work. This page follows one unit of work through those stages and
marks which checks the preview source already enforces and which are the design.

| Marker | Meaning |
| --- | --- |
| **Enforced in the preview** | Implemented in `modules/gtkb-authority` (source candidate under review) |
| **Design** | Described in `docs/architecture.md`; the implementing services are not in the preview |

## Overview

```mermaid
flowchart LR
    A["Specify<br/>specification, test,<br/>test plan phase"] --> B["Plan<br/>program, execution project,<br/>work item"]
    B --> C["Authorize<br/>owner sets the project<br/>to authorized"]
    C --> D["Propose and review<br/>NEW or REVISED, then GO"]
    D --> E["Implement and report<br/>READY"]
    E --> F["Verify<br/>VERIFIED by a different context"]
    F --> G["Finalize<br/>one project commit"]
    G --> H["Verified<br/>project and work items"]
```

## 1. Specify

A **specification** states what must be true. It has a title, description, optional assertions and
constraints, a `testability` value (`automatable`, `observable`, `structural` or `untestable`), a
lifecycle `status` (`active`, `superseded` or `retired`), an optional parent, and an explicit
`application_scope`.

A **test** names the specification it checks (`spec_id`), its type, its expected outcome, and, if it is
executable, a `test_file` with an optional class and function.

A **test plan** groups tests into ordered **phases**. Each phase has `gate_criteria` and a list of
`test_ids`.

Enforced in the preview:

- A test's last result and execution evidence are cleared when its definition changes (file, class,
  function, type, expected outcome, specification or scope). A result belongs to the definition that
  produced it. (`AuthorityService.amend_test`)
- `implementation_verified_at` on a specification can only be asserted, never supplied as a time.
  The service accepts the assertion only if the specification has an executable test listed in a
  phase of an active test plan, and then stamps its own clock. Otherwise it refuses with
  `verification_evidence_required`. (`AuthorityService.amend_specification`, `_verification_evidence`)
- Canonical terms used in the specifications resolve by ID, name or accepted synonym, and an active
  term must cite an active specification as its source. (`terminology.py`)

## 2. Plan

A **program** sequences outcomes. An **execution project** groups interdependent work that completes
together and names the Git repository it changes (`repository_ref`). A **work item** is one testable
contribution and belongs to exactly one execution project through a **membership**.

```mermaid
flowchart TD
    P["Program<br/>kind = program<br/>no authorization"] --> E1["Execution project A<br/>authorization = authorized"]
    P --> E2["Execution project B<br/>authorization = not authorized"]
    E1 -- "readiness gate" --> E2
    E1 --> W1[Work item 1]
    E1 --> W2[Work item 2]
    E2 --> W3[Work item 3]
    W1 -. "source_spec_id" .-> S[Specification]
    W1 -. "source_test_id" .-> T["Test<br/>in an active test plan phase"]
```

Enforced in the preview:

- **New work must cite current evidence.** Creating a work item requires `source_spec_id` (an active
  specification), `source_test_id` (a test with a `test_file`), that the test names the same
  specification, and that the test sits in a phase of an active test plan. All must share the work
  item's application scope. (`_work_evidence`)
- **Programs cannot contain work.** Work belongs to an active execution project
  (`program_cannot_contain_work`, `project_closed`).
- **New work starts open.** An ordinary write cannot create work as `verified` or `retired`, and
  cannot author completion evidence (`work_item_frozen`, `invalid_completion_evidence`).
- **Dependencies stay acyclic.** Work-item predecessors (`depends_on_work_items`) and project
  dependencies are checked for cycles whenever they change.
- **Project dependencies have a gate.** A dependency says which state the prerequisite must reach
  (`active`, `verified`, `retired` or `cancelled`) and whether it gates the dependent's `readiness`
  (before work) or `closure` (before finish). `GET /v1/projects/{id}/readiness` reports each
  dependency's status.

## 3. Authorize

An execution project's `authorization` field is the only execution authorization. Its values are
`authorized` and `not authorized`.

Enforced in the preview:

- Changing it is an **owner operation**. A request that carries the native context ID of an
  initialized Prime Builder or Loyal Opposition session is refused with `owner_operation_required`.
  The docstring is explicit that this is process guidance at a domain boundary, not caller
  authentication.
- **Scope changes withdraw authorization.** Creating a work item in a project, or moving a work item
  between projects, sets every affected project to `not authorized` in the same transaction. The owner
  then reauthorizes deliberately. (`amend_work_item`, `move_work_item`)
- The standing intake project, `PROJECT-GTKB-NEW-WORK-INTAKE`, is always `not authorized` and cannot
  be retired. Work recorded there waits until it is moved to an authorized execution project.
- Agents can create planning children of a program with `creation_authorization="not authorized"`, so
  planning never authorizes itself.

Design: the bridge admits a new proposal (NEW) only when its parent project is currently authorized.
A later change in authorization does not cancel a chain already started.

## 4. Propose, review and implement

Design. Work moves through bridge messages. Each message has one of twelve canonical statuses, and the
next status must be a legal successor of the current one. The table below is `TRANSITIONS` from
`modules/gtkb-authority/src/gtkb_authority/_role_vocabulary.py`:

```mermaid
stateDiagram-v2
    [*] --> NEW
    [*] --> BLOCKED
    [*] --> ADVISORY
    BLOCKED --> NEW
    NEW --> GO
    NEW --> NO_GO
    REVISED --> GO
    REVISED --> NO_GO
    NO_GO --> REVISED
    NO_GO --> VERDICT_REJECTED
    GO --> READY
    GO --> VERDICT_REJECTED
    READY --> VERIFIED
    READY --> NOT_READY
    NOT_READY --> READY
    NOT_READY --> VERDICT_REJECTED
    VERDICT_REJECTED --> GO
    VERDICT_REJECTED --> NO_GO
    VERDICT_REJECTED --> NOT_READY
    VERIFIED --> VERIFIED
    ADVISORY --> ADVISORY
    VERIFIED --> [*]
```

Not drawn for readability: NEW, REVISED, NO-GO, BLOCKED may move to WITHDRAWN, and every non-terminal
status except BLOCKED and ADVISORY may move to SUPERSEDED. WITHDRAWN and SUPERSEDED are terminal.
(Mermaid state names cannot contain hyphens, so `NO_GO` stands for NO-GO and so on.)

| Authored by | Statuses |
| --- | --- |
| Prime Builder | NEW, REVISED, READY, VERDICT-REJECTED, WITHDRAWN, BLOCKED, ADVISORY |
| Loyal Opposition | GO, NO-GO, NOT-READY, VERIFIED, SUPERSEDED, ADVISORY |
| Dispatcher | none |

The Dispatcher selects and delivers work. It never authors a proposal, verdict or lifecycle item.

**Claims.** Before writing the next message, a context takes a claim on the exact next slot: the
attempt, the next version, the intended status and a hash of the predecessor. The schema
(`work_intent_claims`) gives each claim a monotonic `fence` and an expiry 600 seconds after it was
acquired. Delivery rechecks the predecessor, fence, author and intended status, publishes the authored
bytes and deletes the claim in the same step. There is no renewal. An expired claim needs a new claim,
and fences never reset.

**One active attempt per work item.** The schema enforces this with a unique partial index on
`bridge_attempts(work_item_id) WHERE disposition = 'active'`.

**Reviewed work is frozen.** Enforced in the preview: while a work item's active attempt is at
VERIFIED, ordinary amendments and membership moves are refused (`work_item_frozen`), and retirement is
refused while any attempt is active (`attempt_active`).

## 5. Verify and finalize

Design:

- Loyal Opposition selects the checks from the current proposal intent, the applicable requirements
  and the concrete risks. The author's test list is a starting point, not a ceiling.
- VERIFIED records independent review of exact work. The reviewed identity of each path is its Git
  mode and object ID, with explicit absence for a deletion.
- When every member of a project is verified in its final form, the verifying Loyal Opposition context
  creates one project commit through the normal hooks. The service compares it with the current
  reviews before integrating that same commit.
- A failed commit keeps its typed cause and the reviewed state. Changed bytes send only the affected
  members back for fresh verification.

Enforced in the preview, from the record side:

- A project counts as committed only if its `status` is `verified`, it has `completed_at`, and it has
  exactly one active `project_artifact_links` row with `artifact_type = 'git_commit'`,
  `relationship = 'activation'` and a 40 or 64 hex character object ID. Both dependency readiness
  (`_project_commit`) and planning (`planning._committed`) use this rule.
- A dependency that requires a `verified` prerequisite is not satisfied without that commit link
  (`prerequisite_commit_missing`).
- An ordinary amendment cannot set a work item to `verified` (`work_item_frozen`). In the design, the
  confirmed project commit is what moves its members to `verified`.

## 6. Retire

A project or work item leaves active use by a status-only change with history:

- A project with open members, an active attempt, or active dependants that need it to reach another
  state is refused (`members_open`, `attempt_active`, `dependants_open`).
- A work item with an active attempt or open dependants is refused.
- Retirement is not verification. It never closes siblings or members collectively, and it never
  erases a parent membership.

## Where the stages live in code

| Stage | Preview source |
| --- | --- |
| Specify | `domain.py`: `amend_specification`, `amend_test`, `amend_test_plan`, `amend_test_phase`, `amend_term` |
| Plan | `domain.py`: `amend_project`, `amend_dependency`, `amend_work_item`, `project_readiness`; `planning.py` |
| Authorize | `domain.py`: `set_project_authorization`, `_assert_owner_operation` |
| Propose and review | `_role_vocabulary.py`; schema tables `bridge_attempts`, `bridge_items`, `work_intent_claims` |
| Verify and finalize | `domain.py`: `_project_commit`, `_project_dependency_readiness`; `planning.py`: `_committed` |
| Retire | `domain.py`: `retire_project`, `retire_work_item` |
