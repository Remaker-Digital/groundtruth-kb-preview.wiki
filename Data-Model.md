# Data Model

This page describes the PostgreSQL schema in
`modules/gtkb-authority/src/gtkb_authority/postgresql_v1.sql`. The schema has 27 tables: 20 current
record tables, one history table and six coordination tables. It is declarative: tables, checks,
deferrable foreign keys and indexes, with no functions, triggers or views. Business rules that need
more than a check constraint live in `domain.py`.

`{schema}` in the file is a placeholder. The kernel fills it with the quoted name of the current schema
when it initializes the database.

## Conventions

**Every current table** (the 20 listed in `CURRENT_TABLES` in `kernel.py`) has:

- `id TEXT PRIMARY KEY` (three link tables use a composite key instead);
- `version INTEGER NOT NULL CHECK (version >= 1)`;
- `changed_by`, `changed_at`, `change_reason`, all `NOT NULL` (the three link tables record `added_at`
  and `added_by` or only a version);
- `application_scope` with the same check on every table:

```sql
application_scope TEXT CHECK (application_scope ~ '^(gtkb_platform|application:[A-Za-z][A-Za-z0-9_-]*)$')
```

The column is nullable in storage so that historical rows can be imported unchanged. Current writers
in `domain.py` require an explicit value.

**Foreign keys** between record tables are `DEFERRABLE INITIALLY DEFERRED`, so one transaction can
create records that refer to each other in any order. They are checked at commit.

**Timestamps and dates.** Where a fact can be known to the instant or only to the day, the table has
both a `TIMESTAMPTZ` column and a `DATE` column with a check that at most one is set:

```sql
CHECK (last_executed_at IS NULL OR last_executed_on IS NULL)
```

**JSONB** holds lists and structured values (tags, assertions, dependency lists, evidence). Checks
constrain the JSON type where it matters, for example `jsonb_typeof(execution_evidence) = 'object'`.

## Entity relationships

```mermaid
erDiagram
    specifications ||--o{ specifications : "parent"
    specifications ||--o{ tests : "spec_id"
    test_plans ||--o{ test_plan_phases : "plan_id"
    test_plan_phases }o--o{ tests : "test_ids (JSONB)"
    specifications ||--o{ work_items : "source_spec_id"
    tests ||--o{ work_items : "source_test_id"
    projects ||--o{ projects : "parent_project_id"
    projects ||--o{ project_work_item_memberships : "project_id"
    work_items ||--o{ project_work_item_memberships : "work_item_id"
    projects ||--o{ project_dependencies : "dependent / prerequisite"
    projects ||--o{ project_artifact_links : "project_id"
    specifications ||--o{ deliberations : "spec_id"
    work_items ||--o{ deliberations : "work_item_id"
    deliberations ||--o{ deliberation_specs : "deliberation_id"
    deliberations ||--o{ deliberation_work_items : "deliberation_id"
    work_items ||--o{ bridge_attempts : "work_item_id"
    projects ||--o{ bridge_attempts : "project_id"
    bridge_attempts ||--o{ bridge_items : "attempt_id"
    bridge_attempts ||--o| work_intent_claims : "attempt_id"
    bridge_attempts ||--o{ bridge_outbox : "attempt_id"
    bridge_attempts ||--o{ dispatcher_meter : "attempt_id"
    session_init_bindings ||--o{ dispatcher_meter : "execution_native_context_id"
```

## Formal knowledge

| Table | Purpose | Notable columns and constraints |
| --- | --- | --- |
| `specifications` | Requirements and decisions | `title`, `description`, `status`, `type`, `priority`, `assertions` (JSONB), `constraints`, `testability`, `source_paths`, `implementation_verified_at`, `retired_at`, `parent` and `provisional_until` (self references) |
| `specification_deliberation_sources` | Which deliberations a specification came from | Key `(spec_id, deliberation_id)`, `source_role` |
| `canonical_terms` | Controlled vocabulary | `canonical_term`, `definition`, `authority_level` in (`platform_core`, `adopter_extension`, `project_local`), `lifecycle_status` in (`candidate`, `active`, `deprecated`, `retired`), synonyms and forbidden uses as JSONB, `source_authority` |
| `documents` | Registered documents | `category`, `content`, `status`, `source_path` |
| `testable_elements` | Elements of a product surface to test | `subsystem`, `page_or_module`, `element_type`, `expected_behavior`, `applicable_dimensions`, optional `spec_id` |
| `deliberations` | Historical reasoning (read-only through the service) | `source_type`, `summary`, `content`, `content_hash`, `participants`, `outcome`, `sensitivity`, `redaction_state` |
| `deliberation_specs`, `deliberation_work_items` | Links from deliberations | Composite keys, `role` |

## Verification

| Table | Purpose | Notable columns and constraints |
| --- | --- | --- |
| `tests` | A check of one specification | `spec_id` (required), `test_type`, `test_file`, `test_class`, `test_function`, `expected_outcome`, `last_result`, `execution_evidence` (JSON object) |
| `test_plans` | Groups of phases | `status` |
| `test_plan_phases` | Ordered gates | `plan_id`, `phase_order`, `gate_criteria` (required), `test_ids` (JSONB list) |
| `test_procedures` | Manual or scripted procedures | `content`, `assertion_count`, last execution |
| `operational_procedures` | Runbooks | `variables`, `steps`, `known_failure_modes`, last verified and last corrected |

`domain._test_phases` finds a test's phases with the JSONB containment operator:
`phase.test_ids @> jsonb_build_array(test_id)`, joined to plans with `status = 'active'`.

## Work

| Table | Purpose | Notable columns and constraints |
| --- | --- | --- |
| `projects` | Programs and execution projects | `kind` in (`program`, `project`), `status`, `"authorization"`, `repository_ref`, `rank`, `parent_project_id`, `purpose`, `target_outcome`, dates, `notes` (holds the program plan section), `planning_estimate` (JSONB) |
| `project_work_item_memberships` | Which project a work item belongs to | `UNIQUE (project_id, work_item_id)`, `status`, `membership_order`, `source` |
| `project_dependencies` | Project ordering | `dependent_project_id`, `prerequisite_project_id`, `dependency_kind`, `required_prerequisite_state`, `affected_gate` (never `authorization`), `provenance`, `rationale` |
| `project_artifact_links` | Links from a project to formal records, threads and commits | `artifact_type`, `artifact_ref`, `relationship`, `status` |
| `work_items` | Units of work | `origin`, `component`, `source_spec_id`, `source_test_id`, `resolution_status`, `priority`, `stage`, `depends_on_work_items` (JSONB), `acceptance_summary`, `completion_evidence` |

The `projects` table carries the authorization model as check constraints:

```sql
CHECK ((kind = 'program' AND "authorization" IS NULL AND parent_project_id IS NULL AND repository_ref IS NULL) OR
       (kind = 'project' AND "authorization" IS NOT NULL AND "authorization" IN ('authorized', 'not authorized'))),
CHECK (id <> 'PROJECT-GTKB-NEW-WORK-INTAKE' OR (kind = 'project' AND "authorization" = 'not authorized'))
```

and `repository_ref` must be `platform` or `application:<name>`.

**One current parent per open work item.** Storage does not enforce a unique active membership per
work item, because closed work keeps its recorded membership history exactly, including unusual
historical shapes. The rule "exactly one active execution project per open work item" is enforced by
the domain service (creation writes one membership; a move retires the current row and activates the
destination in one serializable transaction) and by the migration validator. A partial index supports
the lookup:

```sql
CREATE INDEX project_memberships_active_idx ON {schema}.project_work_item_memberships(work_item_id)
    WHERE status = 'active';
```

**A project commit** is recorded as a `project_artifact_links` row with `artifact_type = 'git_commit'`,
`relationship = 'activation'` and the commit's object ID in `artifact_ref`.

## Configuration and registry

| Table | Purpose | Notable columns and constraints |
| --- | --- | --- |
| `environment_config` | Environment settings | `UNIQUE (environment, category, key)`, `value`, `sensitive` flag |
| `harnesses` | Agent harness registrations | `harness_name`, `harness_type`, `status` (default `registered`), `invocation_surfaces` (JSONB), `capabilities_ref` |

## History

`record_history` holds one row per change to any current table: the table name, the identity as JSON,
prior and new versions, prior and new complete states, actor, time and reason. See
[Membase Records and History](Membase-Records-and-History).

```sql
CREATE INDEX record_history_record_idx ON {schema}.record_history(record_type, new_version);
```

## Coordination

These tables hold coordination facts for the session, bridge and Dispatcher services in the design.
Those services are not part of the preview; the domain service reads `bridge_attempts` and
`session_init_bindings` to apply its own rules.

| Table | Purpose |
| --- | --- |
| `session_init_bindings` | One immutable row per native agent context: `subject`, `role` (`prime-builder` or `loyal-opposition`), `session_context_id`, an idempotency identity, and an optional execution observation |
| `bridge_attempts` | One attempt to carry a work item through review: `head_version`, `head_status`, `disposition`, accepted `proposal_paths` and `test_targets`, specification versions, the contexts that proposed, accepted and reported, verified artifacts, and the terminal commit |
| `bridge_items` | The authored messages of an attempt, keyed by `(attempt_id, version)`, with `status`, author context and delivery fence |
| `bridge_outbox` | Delivery hints by attempt and version, kept separate so a payload purge cannot erase an unconsumed hint |
| `work_intent_claims` | At most one claim per attempt on the exact next version |
| `dispatcher_meter` | Integer accounting of reserved, held and consumed amounts per dimension and window |

Key constraints:

```sql
-- session_init_bindings: either a full initialization or an execution-only enrollment
CONSTRAINT session_init_bindings_initialization_shape CHECK (
    (session_context_id IS NOT NULL AND subject IS NOT NULL AND role IS NOT NULL
        AND minimum_idempotency_identity IS NOT NULL)
    OR
    (session_context_id IS NULL AND subject IS NULL AND role IS NULL
        AND minimum_idempotency_identity IS NULL AND execution_observation IS NOT NULL)
)

-- bridge_attempts: every status column is limited to the twelve canonical statuses
head_status TEXT CHECK (head_status IN ('ADVISORY', 'BLOCKED', 'GO', 'NEW', 'NO-GO', 'NOT-READY', 'READY',
    'REVISED', 'SUPERSEDED', 'VERDICT-REJECTED', 'VERIFIED', 'WITHDRAWN'))

-- at most one active attempt per work item
CREATE UNIQUE INDEX bridge_one_active_attempt_idx ON {schema}.bridge_attempts(work_item_id)
    WHERE disposition = 'active';

-- work_intent_claims: a monotonic fence and a fixed expiry, no renewal
fence BIGINT GENERATED ALWAYS AS IDENTITY UNIQUE,
expires_at TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp() + interval '600 seconds'
```

The `dispatcher_meter` table keeps all amounts as integers no larger than 9007199254740991, the largest
integer that both PostgreSQL `BIGINT` and the Home interface's JSON numbers represent exactly (2 to the power 53, minus 1). Its units are
`workers`, `documents`, `requests`, `tokens` and `micro_usd`. `workers` and `documents` measure
concurrency (window `0` to `0`); the others are counted per time window. Each row belongs to exactly one
owner, an attempt or an execution context, and a settled row holds nothing.

## Indexes

| Index | Purpose |
| --- | --- |
| `specifications_status_idx` | Active-corpus reads |
| `tests_spec_id_idx` | Tests of a specification |
| `work_items_resolution_idx` | Open work |
| `projects_status_idx` | Projects by status and authorization |
| `project_memberships_work_item_idx`, `project_memberships_active_idx` | A work item's current parent |
| `project_dependencies_prerequisite_idx` | Dependants of a prerequisite |
| `record_history_record_idx` | History by record type and version |
| `bridge_one_active_attempt_idx` | One active attempt per work item |
| `bridge_claim_expiry_idx` | Expired claims |
| `dispatcher_meter_dimension_idx` | Meter windows by dimension |

## Retired and forbidden names

`kernel.py` lists table names that earlier GT-KB schemas used and this schema retires (for example
per-effect permission receipts and duplicated role records), and columns that must not exist (for
example `approval_state` and `membership_role`). `PostgresKernel.status()` reports any that appear,
and the database is not ready while they do. Removing them was part of simplifying the model: the
authorization field on a project replaced separate approval records.
