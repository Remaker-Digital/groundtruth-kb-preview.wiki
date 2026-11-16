# Glossary

Terms used in the GT-KB documents, source and this wiki. Where a term names a field, table or function,
it is shown in code format.

| Term | Meaning |
| --- | --- |
| **Activity** | The transient kind of work a context is doing (build, test, spec, deliberation, project or ops), selected by an `::open` marker. Separate from the context's role. |
| **Application** | A product developed with GT-KB, registered in `applications/registry.toml` under the selected root, with its own Git repository in `applications/<name>`. |
| **`application_scope`** | The column that classifies every record as `gtkb_platform` or `application:<name>`. |
| **Attempt** | A `bridge_attempts` row: one effort to carry a work item through proposal, review, implementation and verification. At most one is active per work item. |
| **Authority** | The Authority service, implemented by gtkb-authority. It owns Membase writes and exposes typed operations. |
| **Authorization** | The `authorization` field of an execution project: `authorized` or `not authorized`. The only execution authorization in GT-KB. |
| **Basis** | The stated origin of a planning number: `judgment`, `reference_class`, `measured`, `derived`, `rule`, `prior` or `assumption`, with a reason and evidence references. |
| **Bridge** | The design's coordination service for authored messages, claims, publication and project finalization between agent contexts. |
| **Bridge status** | One of twelve canonical statuses: NEW, REVISED, READY, VERDICT-REJECTED, BLOCKED, GO, NO-GO, NOT-READY, SUPERSEDED, VERIFIED, WITHDRAWN, ADVISORY. |
| **Canon** | The current canonical records and authored architecture that govern work. |
| **Canon reference comment** | A `# gtkb-canon:` comment in source that points a code element at the record that governs it, with a verbatim quote. See [Engineering Practices](Engineering-Practices). |
| **Canonical JSON** | gtkb-protocol's single byte encoding: compact, key-sorted UTF-8 with exact decimal numbers and one final LF. |
| **CAS (compare-and-set)** | A write that succeeds only if the record's current version equals the `expected_version` the writer names. |
| **Checkpoint (operation)** | A caller-supplied callable that the kernel runs between blocking driver calls, so an operation can be stopped cooperatively. |
| **Checkpoint (program)** | A planning report that compares progress with the last plan revision. |
| **Claim** | A reservation of one exact next bridge artifact (attempt, version, intended status), with a monotonic fence and a 600-second expiry. It is not ownership of the work item. |
| **Closure gate** | A project dependency that must be satisfied before the dependent project can finish. |
| **Context** | One agent session in an agent harness. It does not last; continuity lives in records. |
| **Deliberation** | A record of historical reasoning. Read-only through the service. |
| **Dispatcher** | The design's service that selects eligible actions and harness routes. It authors no proposal or verdict. |
| **Done test** | A test version that a program plan names as defining "done" for one execution project. |
| **Execution project** | A `projects` row with `kind = 'project'`. It names a repository, carries authorization and contains work items. |
| **Fence** | A monotonically increasing number assigned to each claim. It never resets, so a stale holder can be detected. |
| **Format bound** | A limit that defines what input a parser accepts (for example a maximum file size), as opposed to a run-time tuning value. |
| **gtkb_platform** | The application scope of GT-KB's own records. The subject name `gtkb` is reserved for it. |
| **Harness** | An agent runtime that GT-KB can launch and observe. Registered in the `harnesses` table, never with a role. |
| **History** | The `record_history` table: one row per change of any record, with complete prior and new states. |
| **Home** | The design's browser interface for setup, configuration and management, provided by gtkb-home. It includes an integrated agent harness, Home's agent harness. |
| **Incident ID** | A random identifier logged with an exception type and returned to the caller in place of driver error text. |
| **Intake project** | `PROJECT-GTKB-NEW-WORK-INTAKE`, the standing execution project that is always `not authorized`. |
| **Loyal Opposition** | The review role. It reviews proposals (GO, NO-GO) and verifies results (VERIFIED, NOT-READY) for work it did not author, and creates the project commit in the design. |
| **Membase** | GT-KB's canonical knowledge and work store. In GT-KB it is implemented on PostgreSQL by gtkb-authority. |
| **Membership** | A `project_work_item_memberships` row linking a work item to its execution project. |
| **Native context ID** | The identifier of an actual agent session, used to look up its immutable binding. |
| **Operational control** | A numeric operating value (timeout, retry schedule, threshold, capacity) defined in the operational-controls catalog with bounds, rationale and evidence. |
| **Owner** | The person who directs the work: requirements, tradeoffs and project ordering. |
| **Owner operation** | An operation the owner performs outside an agent session, such as changing a project's authorization. |
| **p50, p90** | Median and 90th-percentile values of an estimate or forecast. |
| **Prime Builder** | The authoring role. It writes proposals (NEW, REVISED), implements accepted work and reports results (READY). |
| **Program** | A `projects` row with `kind = 'program'`. It sequences execution projects and carries a plan. It has no authorization or repository. |
| **Projection** | A generated, harness-specific view of the authored architecture text (agent instruction files, skills, pointers). |
| **Readback** | Reading a written value back and comparing it with what was intended before treating the write as done. |
| **Readiness gate** | A project dependency that must be satisfied before the dependent project's work starts. |
| **Record** | A current row in a Membase domain table, with `id`, `version`, and change attribution. |
| **Refusal** | A structured error with a stable code, returned instead of a fallback. |
| **Retirement** | A status-only change that removes a record from active use, with history. Nothing is deleted. |
| **SAD** | System Architecture Document. `docs/architecture.md` contains sections 1 to 11. |
| **Selected root** | The explicit, absolute directory of a GT-KB installation, passed as `project_root`. Never inferred. |
| **Session binding** | A `session_init_bindings` row created by an `::init <application-ID> <pb\|lo>` marker. It fixes a context's subject and role and cannot change. |
| **Snapshot ID** | The identity of a policy snapshot, such as the catalog's `sha256:` digest, carried with every operation. |
| **Specification** | A requirement or decision record with version and lifecycle. |
| **Test plan, phase** | An ordered group of gates. A phase lists the tests that satisfy it. |
| **Verified** | For a work item or project: independently reviewed and confirmed by a project commit. For a specification: `implementation_verified_at` stamped after the evidence rule passes. |
| **Version** | An integer on every record, starting at 1 and increasing by one per change. |
| **Work item** | One testable contribution. It belongs to one execution project and cites a specification and an executable test. |

## Module code names

Canonical Membase records, and therefore the verbatim quotes in canon reference comments, use short
code names for the modules:

| Code | Module |
| --- | --- |
| WIRE | gtkb-protocol |
| AUTH | gtkb-authority |
| EXEC | gtkb-execution |
| CONTEXT | gtkb-context |
| HOST | gtkb-home |
| PRODUCT | groundtruth-kb (the product package) |

## Record identifiers

Identifiers such as `ADR-...`, `DCL-...`, `GOV-...`, `REQ-...`, `SPEC-...` and `DELIB-...` in the
documents and source name canonical Membase records, such as specifications, architecture decisions and
deliberations. Those records are not part of the preview. `PROJECT-...` identifiers name project records.
