# Engineering Practices

This page describes how GT-KB code is written and reviewed, with examples from the preview source.
The practices come from the target architecture (`docs/architecture.md`, sections 1.3, 4.1 and 4.2) and
from the way the two module candidates are built.

## 1. Canon reference comments in source

Each new or changed behavior, contract or invariant carries a short pointer to the canonical record
that governs it. The design calls this canon provenance: the governing record ID, the applicable clause
and version, and a brief obligation or rationale. Comments are pointers, never authority. A reviewer
treats each one as a claim that may be wrong and checks it against the current record and the actual
behavior.

In gtkb-protocol 0.1.1 these pointers are structured `# gtkb-canon:` comments with a JSON payload:

```python
# gtkb-canon: {"component":"py:_capture_policy","source":"specification","id":"DCL-CENTRAL-DYNAMIC-OPERATIONAL-CONTROLS-001","version":1,"pointer":"/description","quote":"4. A missing key, invalid value, unit mismatch, invariant violation, unreadable artifact, or unsupported schema version fails visibly.","basis":"This before-IO gate refuses unavailable or malformed supplied policy visibly. The supplier owns the actual governing values."}
```

| Field | Meaning |
| --- | --- |
| `component` | The code element the comment covers, for example `py:_capture_policy` or a module-level declaration |
| `source` | `specification` for a Membase record, or `sad` for a section of the System Architecture Document |
| `id` | The record ID (for example `DCL-...` or `SPEC-...`), or the SAD section number |
| `version` | The record version, or the SAD section's content hash |
| `pointer` | A JSON pointer to the field quoted (`/description`, `/content`) |
| `quote` | A verbatim excerpt of that record field |
| `basis` | Why this code satisfies the quoted obligation, in the author's words |

One such quote, in gtkb-protocol's `__init__.py`, says the 0.1.0 candidate "retains its separately
accepted identity". "Accepted" there refers to an internal review milestone of the 0.1.0 candidate, not
to a release.

Because the `quote` is verbatim, it keeps the wording of the record, including the internal code names
that Membase records use for modules. Those codes map to the module names as follows:

| Code in quoted records | Module |
| --- | --- |
| WIRE | gtkb-protocol |
| AUTH | gtkb-authority |
| EXEC | gtkb-execution |
| CONTEXT | gtkb-context |
| HOST | gtkb-home |
| PRODUCT | groundtruth-kb (the product package) |

The records themselves are not part of the preview. Identifiers such as `SPEC-...`, `DCL-...`,
`GOV-...`, `ADR-...` and `REQ-...` name them so that a reviewer with access to Membase can check the
claim.

gtkb-authority 0.1.0 predates the structured form. Its docstrings cite governing records in prose, for
example `retire_work_item` cites `GOV-WORK-ITEM-TERMINAL-STATE-001` and `GOV-STANDING-BACKLOG-001`, and
`_harness_lifecycle.py` cites `REQ-HARNESS-REGISTRY-001`.

## 2. Independent review before integration tests

No session context reviews its own work. A different session context reviews the code before
integration testing begins. In the design's terms, Loyal Opposition reviews what Prime Builder
authored, and verifies work it did not author.

The review order in the design is complexity first, then correctness:

- Should each added branch, state location, cache, table, hook or record exist? Is there a simpler
  design that meets the same goal?
- When a change works around a failing check, is the check itself too rigid?
- Does the work meet current requirements and exact artifacts? The work bears the burden of proof.
  Agreement, confidence and the absence of an obvious defect do not establish verification.

The reviewer also chooses the tests. The author's test list is a starting point, not a ceiling, and
behavioral requirements get checks through the observable interface. The gtkb-protocol public-contract
test is an example: it imports only the public package and observes every request through an injected
opener.

Each module has an independent peer test harness. Those harnesses are kept outside the preview while
their review runs. The preview includes the gtkb-protocol public-contract test. gtkb-authority tests
are not included yet.

The source candidates in this preview are in that review. That is why every page calls them
candidates.

## 3. Exact pinned dependencies

Every dependency, including the build backend, is pinned to one exact version:

```toml
[build-system]
requires = ["hatchling==1.29.0"]

[project]
dependencies = ["gtkb-protocol==0.1.0", "pydantic==2.13.3", "psycopg[binary]==3.3.4", "fastapi==0.139.0", "uvicorn==0.46.0", "tomlkit==0.13.3"]
```

The version is read from one place (`__version__` in the package), and the build uses only the
declared, pinned build backend. Where the code relies on a specific library detail, the
README says so. For example, gtkb-authority depends on Psycopg 3.3.4's
`Connection(pgconn, row_factory=...)` constructor to wrap a connection it opened itself, and that
boundary is to be reviewed whenever the driver changes.

## 4. Refusals over silent fallbacks

When an input is missing, stale, ambiguous or invalid, the code refuses with a stable code. It does not
substitute a default, a cache or a second store. Examples:

| Situation | Behavior | Where |
| --- | --- | --- |
| No request policy | `policy_unavailable` before any I/O | `gtkb_protocol/policy.py` |
| A redirect from the server | Not followed | `gtkb_protocol/transport.py` |
| A pagination cursor that does not advance | `invalid_response`, not a loop | `gtkb_protocol/transport.py` |
| An ambient `PG*` environment variable | `invalid_postgresql_config` | `gtkb_authority/_lifetime.py` |
| A sub-millisecond deadline remainder | Refused, because a timeout of zero would mean no limit | `gtkb_authority/kernel.py` |
| A malformed application catalog | An error, never an empty catalog | `gtkb_authority/catalog.py` |
| An ambiguous term | `ambiguous` with candidates, never a pick | `gtkb_authority/terminology.py` |
| A missing capacity measurement | `unknown_capacity`, never an assumed value | `gtkb_authority/controls.py` |
| A forecast input with no estimate | `p50` and `p90` null with a finding | `gtkb_authority/planning.py` |
| A native route with no native capability | Typed 503 `capability_unavailable` | `gtkb_authority/api.py` |

Ordinary reads and writes never fall back to SQLite or to cached data. The client never retries a
request on its own, because a retry after an uncertain write can repeat an effect.

## 5. Every limit needs a stated basis

A timeout, retry count, threshold or capacity decides what the system does. The rule is that every
limit, timeout and threshold needs a stated basis and an owner. Arbitrary values are not acceptable.
The rule shows in the source in these ways:

- **No defaults in libraries.** `RequestPolicy` (gtkb-protocol) and `AuthorityOperation` (gtkb-authority)
  have no default values. The consumer supplies each one, together with the identity of the policy
  snapshot it came from.
- **One catalog for live values.** Operational values live in the selected root's
  `operational-controls.toml`. Each control declares a `rationale`, a `tolerance_rationale`,
  `evidence_refs`, bounds, units, consumers and how it is observed. Invariants keep related values
  consistent.
- **Capacities are measured.** A capacity control's effective value is capped by an actual capacity
  observation, and a missing observation is refused.
- **Estimates carry a basis.** A planning estimate states whether each number is `measured`, `derived`,
  `reference_class`, `judgment`, `rule`, `prior` or an `assumption`, and cites records.
- **Format bounds are named as format bounds.** Some limits define what input the parser accepts rather
  than how the system behaves at run time, for example the catalog's maximum size or the JSON nesting
  bound. The source labels them that way: "Schema limits bound parsing; they are format limits, not
  runtime tuning values."
- **Test failures need a reason.** In the design, before a test failure is attributed to the product,
  the reviewer judges the test's technical or usability purpose, its values and its oracle. A timer or
  count with no basis does not decide an outcome.

The candidates also contain fixed values that are visible in the source. They are current values,
reviewed against the same rule, not exceptions to it:

| Value | Where | Stated basis today |
| --- | --- | --- |
| Claim expiry of 600 seconds | `work_intent_claims.expires_at` in `postgresql_v1.sql` | Fixed by the claim lifecycle record `DCL-BRIDGE-CLAIM-LIFECYCLE-001`, cited in architecture section 7.3 |
| List page size from 1 to 1000 | `api.py`, `PostgresTransaction.list`, `RequestPolicy` | A format bound on one request |
| Planning horizon of 3660 days and 500 units | `planning.py` | Format bounds on a forecast |
| JSON nesting of 512 levels, numeric digit limits | `codec.py` | Format bounds; the digit limits follow PostgreSQL's `numeric` range |
| Catalog size and count limits | `controls.py` | Format bounds, labeled as such in the source |

## 6. The service stamps observations

A time at which something happened is an observation, so the service records it rather than trusting a
client. `changed_at`, `retired_at` and `implementation_verified_at` are written by gtkb-authority. A
test's last result is cleared when the test's definition changes, because the result belonged to the
earlier definition.

## 7. Credentials stay out of code, logs and wires

- Database passwords reach the kernel only through a protected parameters provider and stay in memory.
- The loopback URL rule refuses embedded credentials and does not echo a rejected URL.
- Driver failures are logged as an exception type and an incident ID only.
- In the design, agent contexts never read credential files, environment listings or secret-named
  variables, because anything an agent reads reaches its model provider.

The design is explicit about what attribution does not provide: it identifies the context responsible
for a governed act, and it does not establish hostile multi-tenant isolation or cryptographic identity
assurance. In the same spirit, the owner-operation check in the authority is process guidance at a
domain boundary, and the source says it is not caller authentication.

## 8. Honest scope of claims

The design separates evidence levels: source qualification, installed-package qualification, a native
session, an independent workflow, and a fresh-install release check. Passing one does not stand in for
another.

The source applies the same discipline to itself. Docstrings and READMEs state what a mechanism does
not guarantee, for example that server timeouts and checkpoints do not guarantee interruption of
blocked network I/O, that a forecast does not model parallel capacity, and that a failed COMMIT
acknowledgment leaves an uncertain outcome that needs a readback.

## 9. Simplicity as a requirement

The design prefers deletion and fewer mechanisms. Visible results in the preview:

- one history table for every record type, with full row snapshots;
- a declarative schema with no functions, triggers or views;
- authorization as one field on the project row, replacing separate approval and permission records
  (the kernel now treats those old tables and columns as forbidden);
- planning as pure functions that build fields for the existing writer, with no separate store.

## 10. Exact edits

In the design, an edit preserves unrelated bytes, formatting, encoding and line endings. The reviewed
identity of a change is each path's Git mode and object ID, not a description of the edit or a count
of tests.
