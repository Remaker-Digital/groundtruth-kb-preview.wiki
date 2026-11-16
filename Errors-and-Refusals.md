# Errors and Refusals

GT-KB prefers a structured refusal to a silent fallback. Every refusal has a stable `code`, a
human-readable `message` and, where useful, `details`. Messages and details never contain credentials,
SQL, connection parameters or driver error text.

This page lists the main refusal codes in the preview source by area. It is not exhaustive: the
migration and planning lists in particular are examples. Codes are snake_case strings, and a client
should branch on the code, not on the message.

## Wire format

gtkb-authority returns domain refusals as gtkb-protocol `ProtocolError` values:

```json
{"error": {"code": "cas_conflict", "message": "Read the current record before applying this change",
           "details": {"expected": 3, "actual": 4, "id": "SPEC-EXAMPLE-001"}}}
```

Three responses in `api.py` use a flat form instead:

| HTTP | Body |
| --- | --- |
| 403 `browser_origin_refused` | `{"code", "message"}` |
| 415 `json_required` | `{"code", "message"}` |
| 422 `invalid_request` (request validation) | `{"code", "message", "fields"}`, where `fields` lists each failing location and error type |

gtkb-protocol's client accepts both forms and raises `AuthorityClientError` with the same code, message
and `details`. It does not carry other fields, so the `fields` list of a 422 validation refusal does
not reach the client's exception.

A `not_found` refusal in this candidate names the storage table in its `details`. The next
gtkb-authority candidate is to stop exposing it.

## HTTP status mapping

From the exception handler and middleware in `modules/gtkb-authority/src/gtkb_authority/api.py`:

| HTTP | When |
| --- | --- |
| 403 | `browser_origin_refused`: the request has an `Origin` header |
| 404 | `not_found` |
| 409 | `cas_conflict`, `retryable_conflict` |
| 415 | `json_required`: a `POST`, `PUT` or `PATCH` without `application/json` |
| 422 | `invalid_request` (request model validation, with field locations only) and every other domain refusal |
| 503 | `postgres_unavailable`, `postgres_operation_failed`, `operational_policy_unavailable`, `capability_unavailable`, `authority_closing`, `authority_closed`, `authority_ending_unresolved` |

The general rule for a client: on 409, read current state and decide again; on 503, restore the
service, then read current state before retrying any write; on 422, correct the request or the records
it depends on.

## Client side (gtkb-protocol)

| Code | Meaning |
| --- | --- |
| `invalid_json`, `invalid_text`, `duplicate_json_key` | The codec refused a value or input bytes |
| `invalid_endpoint` | The authority URL is not an HTTP loopback URL with an explicit port |
| `policy_unavailable`, `invalid_request_policy` | No usable `RequestPolicy`; refused before I/O |
| `invalid_path`, `invalid_request` | The client call itself is malformed |
| `authority_unavailable` | The connection failed or timed out; details carry bounded diagnostics |
| `authority_error` | The authority refused without a structured error body |
| `invalid_response` | Malformed success body, envelope, or a pagination cursor that did not advance |

## Configuration and lifecycle (gtkb-authority kernel)

| Code | Meaning |
| --- | --- |
| `invalid_postgresql_config` | A connection parameter, the binding label, the transport, or an ambient `PG*` variable name was refused. Details give a stage, a reason and at most a field name. |
| `postgres_unavailable` | The binding provider failed or the database could not be reached. Details carry an incident ID. |
| `operational_policy_unavailable`, `invalid_operational_policy` | No valid `AuthorityOperation` for this operation |
| `postgres_connection_deadline_expired` | The original deadline passed, or less than one whole millisecond remains |
| `postgres_connection_scope_changed` | An operation or connection scope was used from another thread or after it ended |
| `authority_owner_conflict` | A second service tried to own the same kernel |
| `authority_closing`, `authority_closed` | Admission is no longer open |
| `authority_ending_unresolved` | An operation or connection ending is unresolved. After a commit, details say `transaction_outcome: committed`. |
| `capability_unavailable` | A native, context or historical-commit capability was not supplied |

## Schema and storage

| Code | Meaning |
| --- | --- |
| `schema_not_empty` | Initialization target holds unrelated relations |
| `schema_metadata_drift`, `schema_unavailable`, `schema_resource_invalid` | The live schema does not match the packaged schema, or the packaged schema cannot be read |
| `unsupported_schema_upgrade` | The named predecessor has no supported transition; details list the supported hashes |
| `retryable_conflict` | Serialization failure, deadlock, lock timeout or unique violation |
| `invalid_state` | A check, foreign key, not-null or data constraint refused the state |
| `cas_conflict` | The expected version does not match |
| `mutation_readback_mismatch` | The stored row differs from the intended row; nothing is committed |
| `postgres_operation_failed` | An unclassified failure; details carry only an incident ID |
| `invalid_identity`, `unknown_record_type`, `invalid_expected_version` | A kernel mutation was malformed |

Migration tooling adds codes such as `manifest_not_canonical`, `transform_plan_not_canonical`,
`snapshot_changed`, `target_coordination_not_empty` and `output_exists`.

## Domain rules (gtkb-authority service)

### Scope and identity

| Code | Meaning |
| --- | --- |
| `invalid_application_scope` | The scope is missing, malformed, or names an application not in the catalog |
| `application_scope_mismatch` | A relationship crosses scopes, or the bound session's subject differs from the record's scope |
| `application_binding_unscoped` | A historical generic binding cannot identify one application |
| `no_session_binding`, `session_not_initialized`, `invalid_context_id` | The supplied native context has no usable initialized binding |
| `owner_operation_required` | An initialized agent session attempted an owner operation |
| `invalid_query` | Unknown domain, unsupported filter, or unknown or repeated query fields |

### Specifications, tests and terms

| Code | Meaning |
| --- | --- |
| `verification_evidence_required` | `implementation_verified_at: true` without an executable test in an active plan phase |
| `invalid_terminology`, `invalid_term_source` | Term names are malformed, or an active term's source specification is not active |
| `read_only_domain` | A write to deliberations |

### Projects, programs and dependencies

| Code | Meaning |
| --- | --- |
| `project_repository_required`, `invalid_repository_ref`, `repository_host_required` | The execution project's repository is missing or cannot be resolved to its own Git checkout |
| `program_has_no_repository`, `program_not_authorizable`, `program_cannot_contain_work`, `program_has_no_readiness` | A program was used like an execution project |
| `project_structure_frozen`, `project_repository_frozen`, `project_closed` | The change would alter kind, a closed project, or the repository of active or committed work |
| `invalid_program_parent`, `invalid_planning_creation` | A project parent or planning-child creation is invalid |
| `intake_not_authorizable` | The standing intake project cannot be authorized |
| `members_open`, `attempt_active`, `dependants_open` | Retirement would strand open members, an active attempt or dependants |
| `invalid_dependency_endpoint`, `dependency_endpoint_required`, `invalid_dependency_gate`, `invalid_dependency_transition`, `closed_dependent_project`, `unreachable_dependency` | A dependency is malformed or cannot be satisfied |
| `dependency_cycle`, `duplicate_dependency`, `invalid_dependency_contract` | The active dependency graph would be invalid |
| `project_dependencies_unsatisfied` | Required predecessor results are not available |
| `invalid_formal_link`, `duplicate_formal_link`, `formal_link_identity_frozen`, `formal_link_endpoint_required`, `invalid_formal_link_transition`, `inactive_formal_source` | A project formal link is malformed or points at an inactive source |

### Work items and memberships

| Code | Meaning |
| --- | --- |
| `project_required` | New work needs an execution project |
| `work_evidence_required`, `inactive_evidence`, `executable_test_required`, `work_evidence_mismatch`, `test_phase_required` | New work does not cite current, executable, planned evidence |
| `work_item_frozen` | The work is reviewed or closed, or the requested resolution is not lawful |
| `invalid_completion_evidence` | Ordinary work tried to author completion evidence |
| `membership_move_required` | Changing a parent requires the atomic move operation |
| `invalid_membership` | A move between the same project, or another malformed membership change |

### Harness registry

| Code | Meaning |
| --- | --- |
| `harness_fields_required` | A new harness needs `harness_name` and `harness_type` |
| `invalid_harness_transition` | The lifecycle transition is not allowed |
| `harness_surface_names_role` | An invocation surface names a role, a role key, an init marker or a skill selector |
| `unknown_invocation_placeholder` | A template uses a placeholder outside the contract |

### Planning

`PlanningError` codes from `planning.py` are returned unchanged with a common message. Examples:
`invalid_planning_shape`, `invalid_estimate_basis`, `estimate_range_reversed`,
`estimate_evidence_changed`, `unit_dependency_cycle`, `done_test_not_linked_to_unit_formals`,
`formal_ancestry_cycle`, `scope_event_required`, `program_plan_required`, `planning_time_requires_utc`
and `forecast_horizon_exceeded`. See [Program Planning](Program-Planning).

## Operational controls

`gtkb_authority.controls` raises `OperationalControlConfigError` with a `code` and `detail`. It is a
library interface, not an HTTP route.

| Code | Meaning |
| --- | --- |
| `unsafe_path`, `unavailable_catalog`, `malformed_catalog`, `resource_bound` | The catalog file is redirected, missing, unreadable, not TOML, or too large |
| `invalid_catalog_shape`, `unknown_schema`, `invalid_control_shape`, `duplicate_control` | The catalog structure is wrong |
| `out_of_bounds`, `invalid_zero_semantics`, `invalid_cap_contract` | A control's value or contract is invalid |
| `invalid_invariant`, `contradictory_invariant`, `invariant_violation` | An invariant is malformed or fails |
| `consumer_contract` | A configured consumer's required keys, units or relations are missing |
| `unknown_control`, `unit_mismatch`, `split_invariant_request`, `unknown_capacity` | A resolution request cannot be answered without guessing |
| `generation_conflict`, `readback_conflict` | The file changed underneath the writer, or differs after writing |
| `operation_value_scope_required` | An ordinary update tried to change more than existing values |
| `operation_compensated`, `operation_rollback_failed` | A post-write check failed, and the preimage was restored, or the restore failed |
| `writer_busy`, `writer_unavailable`, `replace_failed` | The cooperative writer lock or the file replacement failed |

## Diagnostics without secrets

When a failure has no narrower code, the kernel logs one line with the exception type and a random
incident ID, and returns only that ID (docstring omitted):

```python
def _unclassified_failure(message: str, cause: BaseException) -> PostgresKernelError:
    incident = uuid.uuid4().hex
    _LOG.error("postgres_operation_failed incident %s type=%s", incident, type(cause).__name__)
    return PostgresKernelError("postgres_operation_failed", message, details={"incident": incident})
```

An operator can find the incident in the service log. No exception text, SQL or parameter reaches the
caller or the log line.
