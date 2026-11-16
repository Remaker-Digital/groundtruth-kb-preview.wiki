# gtkb-authority: technical design and implementation

gtkb-authority 0.1.0 is the Membase authority: the PostgreSQL schema, the kernel that owns
connections and transactions, the domain service that enforces GT-KB's record rules, and the HTTP
application that exposes it. This page explains how each layer works. The module README
(`modules/gtkb-authority/README.md`) has the public surface, usage and the route list.

Source candidate under independent review. Not released.

## Layers

```mermaid
flowchart TB
    subgraph http [api.py]
        app["create_authority_app<br/>boundary middleware, canonical JSON routes"]
    end
    subgraph service [domain.py]
        svc["AuthorityService<br/>request models, domain rules, _write"]
        plan["planning.py<br/>pure plan builders"]
        term["terminology.py"]
        cat["catalog.py<br/>application catalog, repositories"]
        harn["_harness_lifecycle.py<br/>_harness_surfaces.py"]
    end
    subgraph kernel [kernel.py and _lifetime.py]
        k["PostgresKernel<br/>schema identity, transactions, CAS with history"]
        own["OperationOwner<br/>admission, policy snapshot, connection ownership"]
    end
    sql[("postgresql_v1.sql")]
    ctl["controls.py<br/>operational-controls catalog"]
    app --> svc
    svc --> plan
    svc --> term
    svc --> cat
    svc --> harn
    svc --> k
    k --> own
    k --> sql
    ctl -. "operator resolves policy" .-> own
```

## Construction and configuration

Construction does no I/O. `PostgresKernel.__init__` stores four explicit inputs and validates their
shape:

| Input | Rule |
| --- | --- |
| `PostgresSettings(service=...)` | An opaque label matching `[A-Za-z0-9_.-]+`. It is passed to the parameters provider and never to libpq. |
| `project_root` | A `Path` that must be absolute. It is never inferred from the working directory. |
| `parameters_provider(label)` | Returns the connection parameters for that protected binding. |
| `operation_provider()` | Returns an `AuthorityOperation` policy. |

`AuthorityService(kernel)` then claims the kernel as its single lifetime owner. A second claim is
refused with `authority_owner_conflict`.

## Operation admission (`_lifetime.py`)

Every public operation runs inside `operation_scope()`, applied by the `@operation_method` decorator.
On entry to an outer operation:

1. Admission is checked: the owner must be `open`.
2. The active operation count is incremented.
3. The environment is checked by name only. If any variable name starts with `PG`, the operation is
   refused, so an ambient libpq setting can never redirect it.
4. The operation provider is called once, and the policy is validated:
   - `snapshot_id` must be `sha256:` followed by 64 hex digits;
   - lock and statement timeouts are integers from 0 to 2147483647, and a zero (which PostgreSQL treats
     as "no limit") requires a nonblank `disabled_reason`;
   - polling interval and repository probe bound are finite and positive;
   - `read_page_size` is from 1 to 1000;
   - `deadline` is `None` or a finite monotonic time;
   - `checkpoint` is callable.
5. The checkpoint runs, and an already expired deadline is refused.
6. The parameters provider is called once, and the parameters are validated (see below).
7. The policy and parameters are stored in a thread-local frame for the duration of the operation.

Nested operations on the same thread reuse the frame. A different thread is refused with
`postgres_connection_scope_changed`. The next outer operation reads both providers again, which is how
a changed control takes effect at the next operation.

### Parameter validation

`_parameters` accepts exactly `host`, `hostaddr`, `port`, `dbname`, `user`, `password` and `sslmode`,
plus `sslrootcert` and `sslcrl` for TLS:

- `host` and `hostaddr` must be `127.0.0.1`;
- `port` is an integer from 1 to 65535;
- `dbname` and `user` contain no control characters, and `dbname` cannot be a connection string or URI;
- `password` is a nonempty string without NUL;
- `sslmode` is `disable` or `verify-full`. With `verify-full`, the certificate and CRL paths must be
  absolute, inside the project root, and free of links or reparse points, and the TLS-related
  environment variable names (`OPENSSL_CONF`, `SSL_CERT_FILE` and similar) must be absent;
- libpq must be version 17 or later.

The kernel then adds `connect_timeout=0`, `options=''`, `gssencmode=disable`, `sslcertmode=disable` and
`require_auth=scram-sha-256`. Every refusal is `invalid_postgresql_config` with a stage, a reason and
at most a field name. A provider failure becomes `postgres_unavailable`, with only the exception type
logged under an incident ID.

## Connections (`kernel.py`)

`connect_postgresql` opens each connection with libpq's nonblocking `PGconn.connect_start` and polls it
with `select`. The loop:

- runs the cooperative checkpoint before and after each blocking step;
- waits at most the configured polling interval, or the remaining deadline if that is shorter;
- watches the socket for exceptional readiness as well as read and write readiness, which is how
  Windows reports a refused connection;
- reacquires the socket on every iteration, because libpq may change it.

Once polling reports OK, the kernel wraps the raw connection with Psycopg 3.3.4's
`Connection(pgconn, row_factory=dict_row)` constructor. Because the kernel opened the connection
itself, it also owns its ending:

- A connection is ended only when `finish()` returns normally and the status is BAD.
- If setup fails and the ending cannot be confirmed, the original connection is retained in an
  unresolved set, and the setup error is raised with a note.
- After a successful commit, an unconfirmed ending raises `authority_ending_unresolved` with
  `transaction_outcome=committed` and `recovery=read_current_and_history_before_retrying`.

`lifecycle_state()` reports `state`, `active_operations` and `unresolved_connections`. `close()` moves
the owner to `closing`, refuses while operations are active, makes one ending attempt per retained
connection, and moves to `closed` only when nothing is unresolved. A second `close()` after success is
a no-op. There is no force-clear.

## Deadlines inside a transaction

`_DeadlineCursor` wraps the database cursor for domain statements. Before each `execute`, it sets the
transaction-local `statement_timeout` and `lock_timeout` to the smaller of the configured value and the
whole milliseconds left before the original deadline:

```python
milliseconds = 2147483647 if left >= 2147483.647 else int(left * 1000)
if milliseconds < 1:
    raise PostgresKernelError('postgres_connection_deadline_expired',
                              'The original PostgreSQL operation has no whole millisecond remaining')
```

Refusing a sub-millisecond remainder matters: setting a timeout of 0 would disable it. The cursor
exposes only `execute`, `fetchone`, `fetchall` and `rowcount`, so no other query method can bypass the
refresh. The source states the limit of this mechanism: server timeouts and checkpoints do not
guarantee interruption of blocked network I/O inside the driver.

## Schema identity

`postgresql_v1.sql` is a template. Every table name is written as `{schema}.name` and filled in with a
quoted identifier for the current schema. The file is declarative: tables, checks, deferrable foreign
keys and indexes, with no functions, triggers or views.

`initialize()`:

1. Opens a transaction and reads the current schema's tables and comment.
2. If the schema already has kernel tables or metadata, it requires an exact match and returns
   `already_current`.
3. If the schema holds any other relations, it refuses with `schema_not_empty`. A `public` schema whose
   only content is PostgreSQL's stock comment counts as empty.
4. Otherwise it runs the template, computes a SHA-256 over a catalog snapshot of the created tables and
   columns, and writes metadata into the schema comment:

```json
{"catalog_sha256": "...", "format": "gtkb.postgresql.schema.v1", "schema_sha256": "...", "schema_version": 1}
```

Every transaction calls `_require_exact_schema` before it yields, so a drifted database is refused
before any read or write. `status()` reports the same comparison without refusing: reachability,
readiness, PostgreSQL major version, missing, unexpected and forbidden tables and columns, both hashes,
and the timeout posture.

`upgrade_schema(expected_schema_sha256=...)` applies a supported transition. `SCHEMA_TRANSITIONS` maps
each exact predecessor hash to an ordered list of named steps. The operator names the predecessor
explicitly. All checks of all steps run before any DDL, in one transaction, and no existing row is
given a scope or a new status by the structural change.

The kernel also lists retired table names and forbidden columns (for example `approval_state`).
`status()` reports any that appear, and readiness requires that none do.

## Transactions

```python
with self.kernel.transaction() as tx:              # SERIALIZABLE by default
with self.kernel.transaction(read_only=True) as tx:  # REPEATABLE READ READ ONLY
```

| Mode | Isolation | Used for |
| --- | --- | --- |
| `read_only=True` | `REPEATABLE READ READ ONLY` | Every read: one consistent snapshot |
| default | `SERIALIZABLE` | Domain operations that touch several records |
| `serializable=False` | `READ COMMITTED` | `mutate_current`, a single-row compare-and-set |

Exceptions are mapped once, at the transaction boundary:

| Driver exception | Code |
| --- | --- |
| `SerializationFailure`, `DeadlockDetected`, `LockNotAvailable`, `UniqueViolation` | `retryable_conflict` |
| `CheckViolation`, `ForeignKeyViolation`, `NotNullViolation`, `DataError` | `invalid_state` |
| anything else | `postgres_operation_failed` with an incident ID |

`PostgresTransaction` gives the domain layer four primitives: `get` (optionally `FOR UPDATE`),
`list` (filters by exact column value with `IS NOT DISTINCT FROM`, a byte-ordered `after` cursor, a
case-insensitive substring `search` over title-like columns, and a 1 to 1000 limit), `mutate`, and
`history` (a record's version chain in commit order). All
SQL is composed with `psycopg.sql.Identifier` and placeholders, never string formatting of values.

The compare-and-set write with history and readback is described on
[Membase Records and History](Membase-Records-and-History).

## Domain service (`domain.py`)

### Request models

Each domain has a `...Fields` model (all optional) and a `...Mutation` model that adds the
`expected_version`, `actor`, `reason` and optional `native_context_id` from gtkb-protocol's `Mutation`.
Literal types encode the allowed values, for example:

```python
class WorkItemFields(Request):
    application_scope: Scope | None = None
    title: Text | None = None
    ...
    priority: Literal["P0", "P1", "P2", "P3"] | None = None
    depends_on_work_items: list[Identifier] | None = None
    resolution_status: Literal["open", "verified", "retired"] | None = None
```

Operations with a single purpose have their own model: `ProjectAuthorizationChange`,
`ProjectRetirement`, `WorkItemRetirement`, `MembershipMove` and `ProgramRevision`. Retirement models
carry nothing beyond the mutation header, so nothing else can change in the same request.

### Application scope

Every current record carries `application_scope`. `catalog.validate_application_scope` accepts
`gtkb_platform` or `application:<name>` only when `<name>` is an entry in
`<project root>/applications/registry.toml` and its slot `applications/<name>` is a real directory
(not redirected). A malformed catalog is an error, never an empty catalog.

`_validate_scope_relationships` then checks each edge of the record against the scope of the record
it points to. Most edges require the same scope. Governing edges, such as a specification's parent
specification, an execution project's parent program, or a `governed_by` formal link, may also point to
a `gtkb_platform` record.

When a request carries a `native_context_id`, `_bound_application_scope` reads the session binding
and requires that the record's scope equal the bound subject's scope. A binding made only for
execution enrollment (no subject or role) is refused with `session_not_initialized`.

### Project repositories

`catalog.resolve_project_repository` turns an execution project's `repository_ref` into a directory:

- `platform` is the project root itself;
- `application:<name>` must be a catalog entry with consistent `application.toml` and
  `.gtkb-app-isolation.json` markers, and its own `.git` directory.

It then runs `git --no-optional-locks rev-parse --show-toplevel --path-format=absolute --git-common-dir`
in that directory, with every `GIT_*` environment variable removed and a timeout no longer than the
policy's probe bound or the remaining deadline. The result must name exactly that directory as the
checkout root, and an application must have its own Git common directory. No absolute path is stored;
callers resolve again at the effect boundary.

### Rules by domain

| Domain | Rules |
| --- | --- |
| Specifications | Referenced parent, `provisional_until` and `affected_by` specifications must exist. `retired_at` and `implementation_verified_at` are service-stamped; verification requires an executable test in an active test plan phase. |
| Tests | Definition changes clear the last result and execution evidence. |
| Terms | New terms start as `candidate`. Names and synonyms must be nonempty strings. An active term needs an active source specification. |
| Harnesses | Lifecycle transitions are validated. Invocation surfaces may not name a role or an unknown placeholder. |
| Projects | Programs have no repository, parent or authorization. Execution projects need a resolvable repository. Kind changes and changes to closed projects are refused. Repository changes are refused with active attempts or committed work. |
| Authorization | Owner operation. Programs, closed projects and the intake project cannot be authorized. |
| Dependencies | Endpoints are execution projects. A closed prerequisite that can no longer reach the required state is refused. The active graph must be acyclic, with one dependency per pair and gate. |
| Work items | Creation needs an execution project and current evidence. New work is open. Resolution corrections are a separate, narrow path. Reviewed or closed work is frozen. |
| Memberships | Created by work-item creation. Moved only by the atomic move, which retires the old row and activates the destination. |
| Deliberations | Read-only. |

### Serialization of concurrent writers

`_arbitration.arbitrate(tx)` takes a transaction-level advisory lock with a fixed key pair. Harness
amendments and test amendments take it first, so writers that must not interleave serialize through
one lock rather than relying on retry. Work-item retirement locks the work item and then its project,
the same order the bridge design uses, so the two serialize instead of deadlocking.

## Terminology (`terminology.py`)

`resolve_term` normalizes whitespace and case and matches the query against each active term's ID,
canonical name and accepted synonyms. It returns one of three results:

- `resolved` with the record;
- `ambiguous` with every candidate's ID, name and scope, so the caller can choose a scope or an exact ID;
- `not_found` with up to five close matches from `difflib.get_close_matches`.

It never chooses among several matches. `compact_status` reports names that map to more than one active
term within a scope, and malformed entries, without letting one bad entry hide the others.

## Harness registry

A harness registration describes how an agent harness is invoked. It never assigns a role.

The lifecycle in `_harness_lifecycle.py`:

```mermaid
stateDiagram-v2
    [*] --> registered
    registered --> active
    active --> suspended
    suspended --> active
    suspended --> retired
    retired --> registered
```

There is no direct `active` to `retired` edge. A new registration starts `registered` and requires
`harness_name` and `harness_type`.

`invocation_surfaces` holds command-line templates. `_harness_surfaces.py` allows exactly seven
placeholders: `PROMPT`, `PROJECT_ROOT`, `INIT_LINE`, `DOCUMENT`, `VERSION`, `TASK_FILE` and `REPORT`.
`render` fills a template and refuses an unknown or unfilled placeholder. `surface_findings` lists
anything a registration must not carry: a role key, a role value, an init marker in the arguments, or
a skill selector. The domain service refuses a write with any finding before anything is written
(`harness_surface_names_role` or `unknown_invocation_placeholder`). A role reaches a context only
through the `::init` marker it receives.

## Operational controls (`controls.py`)

Numeric operational values (timeouts, retry schedules, thresholds, capacities) live in one TOML file
under the selected root, `config/governance/operational-controls.toml`, with `schema_version = 2`. There
are no environment, package-location or cached fallbacks.

Each control declares:

| Field | Purpose |
| --- | --- |
| `id`, `description` | Identity and meaning |
| `numeric_kind`, `unit` | `integer` or `decimal`; `seconds`, `milliseconds`, `count`, `ratio` or `percent` |
| `value`, `minimum`, `maximum` | The live value and its bounds |
| `category`, `scope` | For example `timeout` or `capacity`; `platform`, `per_operation` and others |
| `zero_semantics` | `disable`, `forbidden` or `literal` |
| `rationale`, `tolerance_rationale`, `evidence_refs` | Why this value, how much it may vary, and the evidence behind it |
| `migration_state` | `active`, `candidate`, `retired` or `superseded` |
| `consumers`, `observability` | Who reads it and how it is observed |
| `reload_behavior`, `failure_disposition` | Always `next_operation` and `refuse_new_operation` |
| `capacity_observation_key` | Required for capacity categories |

Invariants relate two active controls of the same kind and unit (`lt`, `lte`, `eq`, `gte`, `gt`, with a
margin), for example that an initial backoff is no greater than the maximum backoff.

The functions form a preview, compare and apply cycle:

```mermaid
sequenceDiagram
    participant H as Caller (for example a configuration page)
    participant C as controls.py
    participant F as Catalog file
    H->>C: load_operational_control_catalog(root)
    C->>F: read (no links or reparse points)
    C-->>H: catalog with catalog_sha256
    H->>C: propose_operational_control_value(root, id, value)
    C-->>H: complete proposed bytes, formatting preserved, validated
    H->>C: diff_operational_controls(root, proposed)
    C-->>H: per-control before and after
    H->>C: set_operational_controls(root, proposed, expected_sha256=...)
    C->>C: take writer lock, reread, compare hash (generation_conflict)
    C->>F: write temp file, fsync, recheck, os.replace
    C->>F: read back and compare
    C-->>H: changed, before and after hashes, reload_behavior=next_operation
```

If a supplied effect check or verification fails after the replacement, the function restores the
captured preimage (compensation) and reports `operation_compensated`, or `operation_rollback_failed`
if the restore itself was refused. An ordinary update may change only existing `value` items; every
other byte of the catalog must stay the same.

`resolve_operational_controls` returns the active values a consumer asked for. A capacity control's
effective value is the smaller of its configured value and a measured capacity observation, and a
missing measurement is refused (`unknown_capacity`) rather than assumed. Both endpoints of an
invariant must be resolved together, and the invariants are checked on the effective values.

The catalog file is not part of the preview.

## Planning

Program planning is a set of pure functions over canonical records. See
[Program Planning](Program-Planning).

## The HTTP application (`api.py`)

`create_authority_app` builds a FastAPI application with the interactive documentation pages disabled.

- `CanonicalRoute` replaces the request class so `request.json()` uses `parse_json_bytes`, and
  `CanonicalJSONResponse` renders with `canonical_json_bytes`. This avoids FastAPI's default float
  conversion of arbitrary-precision numbers.
- A middleware applies the boundary rules before routing, in this order: admission state, missing
  native capability, browser `Origin` refusal, and JSON content type. Routed responses then receive
  `Cache-Control: no-store`.
- Known gaps in this candidate, recorded for the next one: the four early refusals do not carry
  `Cache-Control: no-store`; only the two 503 refusals read the request body before answering, so the
  403 and 415 refusals can surface on Windows as a connection reset instead of the refusal; and because
  of the check order, a browser request to a native route receives 503 rather than 403.
- An exception handler maps domain codes to HTTP status (404, 409, 503 or 422).
- Validation errors list field locations and error types without echoing the submitted body. This
  422 response and the 403 and 415 refusals use a flat `{"code", "message", ...}` body rather than the
  wrapped `{"error": {...}}` form.
- The lifespan closes the service through the thread pool when the server shuts down, and closes a
  supplied native router's lifespan first.

## Typed contracts for later components

`record_types.py` and `_evidence.py` define Pydantic contracts that later components will use: the
actions a Dispatcher can select (`InitialAction`, `BridgeAction`, `VerifyAction`, `CommitAction`),
retry and launch identities, execution observations, a numeric meter, and qualification evidence for
test results. Their own docstring states that these types grant no claim, role, activation or launch.
The `dispatcher_meter` table enforces the meter's shape in the database: integer units, exact
ownership by either an attempt or an execution context, and settlement states `held`, `settled` and
`unknown`.
