# Membase Records and History

Membase is GT-KB's canonical knowledge and work store. In gtkb-authority it is a PostgreSQL schema
with one table per record domain and one shared history table. This page explains how a record, its
versions and its history relate, and how a change is applied.

Source: `modules/gtkb-authority/src/gtkb_authority/kernel.py`,
`modules/gtkb-authority/src/gtkb_authority/domain.py` and
`modules/gtkb-authority/src/gtkb_authority/postgresql_v1.sql`.

## Current rows

Each domain table holds exactly one current row per record. The record tables share these columns
(the three link tables, such as `specification_deliberation_sources`, have a composite key, a
`version` and `application_scope`, but not all of the change columns):

| Column | Meaning |
| --- | --- |
| `id` | The record identifier (text primary key) |
| `version` | Integer, at least 1, incremented by exactly one on every change |
| `changed_by` | The actor who made the current version |
| `changed_at` | When the current version was written |
| `change_reason` | Why it was written |
| `application_scope` | `gtkb_platform` or `application:<name>` (checked by a regular expression in the schema) |

The kernel lists twenty current tables in `CURRENT_TABLES`, from `specifications` to `harnesses`.
See [Data Model](Data-Model) for each one.

## The history table

```sql
CREATE TABLE {schema}.record_history (
    history_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    record_type TEXT NOT NULL,
    record_id JSONB NOT NULL,
    prior_version INTEGER CHECK (prior_version IS NULL OR prior_version >= 1),
    new_version INTEGER NOT NULL CHECK (new_version >= 1),
    prior_state JSONB,
    new_state JSONB NOT NULL,
    actor TEXT NOT NULL,
    changed_at TIMESTAMPTZ NOT NULL DEFAULT transaction_timestamp(),
    reason TEXT NOT NULL
);
```

- `record_type` is the table name and `record_id` is the identity as JSON, so one table serves every
  domain.
- `prior_state` and `new_state` are complete row snapshots, not diffs. Reading one entry is enough to
  know exactly what the record looked like before and after.
- The first version has `prior_version` and `prior_state` null.
- `history_id` is an identity column, so entries are read back in commit order.

The current row and the latest history entry always describe the same state, because they are written
in the same transaction and the write is read back before commit.

```mermaid
flowchart LR
    subgraph current [specifications]
        row["SPEC-X<br/>version 3<br/>title, description, ..."]
    end
    subgraph history [record_history]
        h1["new 1, prior null<br/>prior_state null"]
        h2["prior 1 to new 2<br/>prior_state v1, new_state v2"]
        h3["prior 2 to new 3<br/>prior_state v2, new_state v3"]
    end
    h1 --> h2 --> h3
    h3 -. "new_state equals" .-> row
```

## Compare-and-set

Every mutation names the version it expects. This is optimistic concurrency: readers take no locks,
and a writer proves it saw the current state.

| `expected_version` | Current state | Result |
| --- | --- | --- |
| 0 | No row | Create at version 1 |
| 0 | Row exists | `cas_conflict` |
| n | Row at version n | Update to version n + 1 |
| n | Row at another version, or no row | `cas_conflict` |

A `cas_conflict` returns HTTP 409 with the expected and actual versions in `details`. The caller reads
the current record, reconsiders the change against it, and tries again with the new version. This is
how a stale proposal is refused instead of overwriting newer work.

## The write path

A domain operation such as `AuthorityService.amend_specification` runs in one serializable
transaction:

```mermaid
sequenceDiagram
    participant S as domain._write
    participant K as kernel._mutate_with_cursor
    participant P as PostgreSQL
    S->>P: SELECT current row FOR UPDATE
    S->>S: compare version with expected_version (cas_conflict)
    S->>S: merge supplied fields into full state, apply defaults on create
    S->>P: validate application scope and relationships
    S->>S: stamp changed_by, changed_at, change_reason
    S->>K: mutate(table, identity, expected_version, new_state, actor, reason)
    K->>K: validate identity, complete column set, normalize row
    K->>P: SELECT ... FOR UPDATE, compare version again
    K->>P: INSERT record_history (prior_state, new_state)
    K->>P: INSERT or UPDATE the current row
    K->>P: SELECT the row back
    K->>K: compare canonical bytes of readback and candidate
    K-->>S: {"record": ..., "status": "created" | "updated"}
```

The final comparison is the readback guard from `_mutate_with_cursor`:

```python
normalized_readback = _normalize_pg_row(dict(readback), spec)
if canonical_json_bytes(normalized_readback) != canonical_json_bytes(candidate):
    raise PostgresKernelError(
        "mutation_readback_mismatch",
        "PostgreSQL current-row readback differs from requested state",
    )
```

If PostgreSQL stored anything other than what was intended (a type coercion, a truncated value, a
changed default), the transaction fails instead of committing a surprise.

### Partial updates and explicit nulls

A request carries only the fields it changes. `_write` merges them into the full current state, and
the kernel always writes the complete row. On the wire, an omitted field means "no change" and an
explicit JSON `null` means "clear this field". gtkb-protocol preserves that difference by dumping
request models with `exclude_unset=True`.

### Facts the service stamps

Some fields are observations, so the service writes them itself and refuses client values:

- `changed_at` on every current row.
- `retired_at` when a specification moves to `retired`.
- `implementation_verified_at`, when the client asserts `true` and the evidence rule passes (see
  [Verified Work Lifecycle](Verified-Work-Lifecycle)).

## Reading history

`GET /v1/{domain}/{id}/history` returns the current record and the full chain:

```json
{
  "current": {"id": "SPEC-EXAMPLE-001", "version": 2, "description": null},
  "history": [
    {"version": 1, "prior_version": null, "actor": "author", "changed_at": "...",
     "reason": "create", "state": {"id": "SPEC-EXAMPLE-001", "version": 1, "description": "previous"}},
    {"version": 2, "prior_version": 1, "actor": "author", "changed_at": "...",
     "reason": "amend", "state": {"id": "SPEC-EXAMPLE-001", "version": 2, "description": null}}
  ]
}
```

A record that does not exist returns `not_found`. It never returns an empty history. The response
shape matches gtkb-protocol's `RecordHistory` and `HistoryEntry` models, and the protocol's
public-contract test checks exactly this kind of exchange.

## Consistent reads

- Single-record and list reads run in a `REPEATABLE READ READ ONLY` transaction, so a response
  describes one snapshot.
- `GET /v1/specifications/snapshot` returns every active specification from one read transaction and
  labels the result `"consistency": "single_read_transaction"`.
- Lists are ordered by `id COLLATE "C"` (byte order) and paged with an `after` cursor. A page has at
  most `limit` rows, from 1 to 1000. `next_after` is the last ID when the page is full, otherwise null.

## Retirement, not deletion

The authority has no delete operation. A record leaves active use by a status change that is itself a
new version with history:

- `POST /v1/projects/{id}/retire` changes only `status` to `retired`.
- `POST /v1/work-items/{id}/retire` changes only `resolution_status` to `retired`.
- A specification is retired by setting `status` to `retired`; the service stamps `retired_at`.

Deliberations, which record historical reasoning, are read-only through the service.

## Concurrency outcomes

| Situation | Code | HTTP |
| --- | --- | --- |
| Version mismatch | `cas_conflict` | 409 |
| Serialization failure, deadlock, lock timeout or unique violation | `retryable_conflict` | 409 |
| Check, foreign key, not-null or data error | `invalid_state` | 422 |
| Commit succeeded but the connection ending is unconfirmed | `authority_ending_unresolved` with `transaction_outcome=committed` | 503 |

In every case the instruction is the same: read current state and history before retrying. The
authority never replays an effect on the caller's behalf.

## Migration boundary

`PostgresKernel` also has explicit migration tooling: `export_current` reads a SQLite snapshot through
a transform plan into a canonical manifest, `import_current` loads a canonical manifest into an empty
target with an actor and reason, and `readback_current` writes the live state back out as a manifest
for comparison. These are operator tools. Ordinary reads and writes never fall back to SQLite or to
cached data.
