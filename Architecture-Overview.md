# Architecture Overview

This page summarizes the target architecture in `docs/architecture.md`. It describes the design. It
does not describe released or installed behavior. Where the preview source already implements part
of the design, the page says so and names the file.

## Purpose

GT-KB supplies current knowledge and a shared work process to agent contexts that do not last. An
assigned context receives the instructions, terminology, requirements, dependencies, test
instructions and work state it needs to produce a usable artifact or an observable action.
Continuity lives in canonical records and in the work product, not in any one session's memory.

The useful result is work that another context can understand, implement and independently verify
against the current specifications. The owner (the person directing the work) supplies requirements,
clarifies intent, chooses material tradeoffs and orders the work.

Software development is the primary use case, not the limit. The same records describe actions and
non-code artifacts.

## Components

```mermaid
flowchart LR
    owner([Owner])
    subgraph clients [Clients]
        cli[gt command line]
        homeui[Home browser interface]
    end
    subgraph authority [Authority service]
        api[Typed HTTP API]
        domain[Domain rules]
        kernel[PostgreSQL kernel]
    end
    db[(Membase on PostgreSQL)]
    subgraph coordination [Coordination, design]
        bridge[Bridge: messages, claims, publication]
        dispatcher[Dispatcher: selection and custody]
    end
    subgraph agents [Agent contexts]
        pb[Prime Builder context]
        lo[Loyal Opposition context]
    end
    composer[Context composer and projector]
    adapters[Execution adapters]
    git[(Registered Git repository)]

    owner --> cli
    owner --> homeui
    cli --> api
    homeui --> api
    api --> domain --> kernel --> db
    bridge --> api
    dispatcher --> api
    dispatcher --> adapters --> pb
    adapters --> lo
    composer --> api
    composer --> pb
    composer --> lo
    pb --> bridge
    lo --> bridge
    bridge --> git
```

| Component | Responsibility in the design | In the preview |
| --- | --- | --- |
| Domain authority | Typed operations for specifications, projects, work items, tests, relationships and current history. Membase is its store. | `gtkb-authority`: kernel, schema, domain rules and HTTP API |
| Wire library | The shared encoding, types and client every component uses to reach the authority. | `gtkb-protocol` |
| CLI and Home | The human interfaces. Both use the same supported operations. Home is the standard human interface and includes an integrated agent harness (Home's agent harness). | Not yet |
| Bridge | Binds a receiving context to its identity and role, carries authored messages, reserves exact next artifacts with claims, and publishes and finalizes reviewed work. | Schema tables only (`bridge_attempts`, `bridge_items`, `work_intent_claims`) |
| Dispatcher | Selects eligible actions and registered harness and model routes under current configuration. Agents author proposals, reports and verdicts. | Schema table `dispatcher_meter` and typed contracts in `record_types.py` |
| Context composer | Joins current work, parent, formal, test and prerequisite facts with the architecture sections selected for the receiving role and activity. | Not yet (gtkb-context) |
| Projector | Generates instructions and skills that each agent harness can discover, from one authored Markdown source. | Not yet (gtkb-context) |
| Execution adapters | Start and observe agent processes and collect execution observations through each harness's supported interfaces. | Not yet (gtkb-execution) |

## Architectural invariants

These are the rules the rest of the design depends on.

- **One authored source for prose.** Agent instructions are written once, in the System Architecture
  Document. Agent files and harness pointers are generated views of it. Testable requirements and
  architecture decisions are separate Membase records that the document cites by ID.
- **Distinct sources of truth.** Membase records state intent and planning facts. Git states
  repository content, commit identity and ancestry. Generated files, caches, notes and old messages
  cannot override or complete an authoritative source.
- **Current over remembered.** Recall and earlier conclusions are hypotheses. Each material claim is
  tested against the current canonical source and the actual work product.
- **Simplicity is a review criterion.** When two designs meet the same requirement, the design prefers
  fewer artifacts, state locations and steps. Correct but needless complexity is a review finding.
- **Claims are narrow.** A claim reserves one exact next artifact for a fixed time with a fence. It
  does not give continuing ownership of a work item or a chain of work.
- **Authorization is a project field.** An execution project's `authorization` field, with the value
  `authorized` or `not authorized`, is the only execution authorization. Programs sequence projects and
  carry none.

The preview implements the last two in its schema and domain rules (see
[gtkb-authority](gtkb-authority)).

## The authority boundary

All durable facts pass through the authority's typed operations. Clients never receive SQL, storage
paths or database credentials.

```mermaid
sequenceDiagram
    participant C as Client (gtkb-protocol)
    participant A as Authority API
    participant S as AuthorityService
    participant K as PostgresKernel
    participant P as PostgreSQL
    C->>A: PUT /v1/specifications/SPEC-X (canonical JSON, expected_version)
    A->>S: amend_specification(SpecMutation)
    S->>K: transaction(SERIALIZABLE)
    K->>P: verify schema identity
    S->>P: SELECT ... FOR UPDATE, compare version
    S->>P: validate scope and relationships
    K->>P: INSERT record_history, UPDATE current row
    K->>P: read back and compare canonical bytes
    K->>P: COMMIT
    A-->>C: 200 current record, or a structured refusal
```

## Sessions, roles and activity

In the design, a context becomes a GT-KB agent only when it receives an exact marker of the form
`::init <application-ID> <pb|lo>`. The marker creates one immutable binding between that native
context and its subject and role:

- **Prime Builder** studies the assignment, writes the proposal, implements it after it is accepted,
  and reports the actual result.
- **Loyal Opposition** reviews the proposal and verifies work it did not author. It looks at
  complexity first, then correctness, and searches for disconfirming evidence.

A harness, a model, a registration or a launch argument cannot supply the role. A separate `::open`
marker selects a transient activity (build, test, spec, deliberation, project or ops) without
changing the binding.

The preview's schema stores bindings in `session_init_bindings`, and the domain service reads them to
refuse owner operations from agent sessions (`_assert_owner_operation` in `domain.py`) and to check
that an agent writes only in its own application scope. Harness registrations are refused if they
name a role (`_harness_surfaces.py`).

## Review and finalization

The bridge carries work through twelve canonical statuses. Prime Builder proposes (NEW or REVISED)
and reports (READY). Loyal Opposition reviews the proposal (GO or NO-GO) and the result (VERIFIED or
NOT-READY). The [Verified Work Lifecycle](Verified-Work-Lifecycle) page walks through the full flow.

In the design, formal review is performed by a distinct session context that did not author the
work. The architecture document also describes how a context's model identity is established from
observed execution rather than from a requested setting or an authored header. Every member of a project must be
independently verified in its final form before the verifying Loyal Opposition context creates one
project commit. A work item becomes verified when that commit is confirmed.

## Publication scope

An accepted proposal names the source paths and test targets it will deliver. The agent edits its own
private checkout. Publication copies only the accepted paths, rechecks the current claim and
preimages, scans the captured bytes for credentials, applies the change and reads it back. Private
edits outside the accepted set are reported to the reviewer by file name, without being copied.

## Evidence levels

The design keeps different kinds of evidence separate:

- source qualification;
- installed-package qualification;
- a native agent session;
- an independent agent workflow;
- a fresh-install release check.

Passing one does not stand in for another. A requirement record or a discovered test supplies no
executed result. Reports keep the observed scope, exact inputs, environment, result and limitations,
and a missing observation leaves the dependent result unassessed.

## Measured resource behavior

Costs, latency, context size and efficacy are reported only to the extent actual observations
establish them, with their scope, source, time and unknowns. A configured budget and the original
deadline bound work. A timeout alone does not identify its cause or justify a larger allowance.

## Further reading

- `docs/architecture.md` for the full text, especially sections 1, 4, 5 and 7.
- [Module Map](Module-Map) for how the design is divided into packages.
- [Membase Records and History](Membase-Records-and-History) for the storage model.
