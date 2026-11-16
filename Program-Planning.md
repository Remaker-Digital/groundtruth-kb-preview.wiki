# Program Planning

Programs in GT-KB predict and sequence an outcome. This page explains how gtkb-authority stores a
program plan, validates estimates, computes forecasts and compares revisions.

Source: `modules/gtkb-authority/src/gtkb_authority/planning.py` (pure functions) and the planning
operations of `AuthorityService` in `domain.py`. The planning module writes nothing. It builds fields
for the normal project writer and produces read-only reports, so planning uses the same compare-and-set,
scope and history rules as every other record.

## Principles from the design

- A program predicts and sequences an outcome. A project groups interdependent work that completes
  together.
- The plan is revised when observations change its assumptions, not appended to. Completed activity
  belongs in evidence and history.
- Every number says where it came from. Predicted and actual outcomes are compared to improve the
  method.
- Missing evidence stays unknown. A report never fills a gap with an invented value.

## Where the plan lives

A program is a `projects` row with `kind = 'program'`. Its execution projects are child rows with
`parent_project_id` set to the program. The plan itself is a JSON section inside the program's `notes`
column, between two markers:

```text
<!-- GTKB_PROGRAM_PLAN_V0 -->
{"change_days":{...},"done_tests":{...},"forecast_snapshot":{...},"program_version":7,"schema":"gtkb.program-plan.v0",...}
<!-- /GTKB_PROGRAM_PLAN_V0 -->
```

`read_plan` refuses a section that appears more than once, is out of order, has duplicate keys or
non-finite numbers, or does not validate. `replace_plan` rewrites only the section and leaves the rest
of the notes unchanged. `<` is escaped inside the JSON so the content can never close the marker.

Because the plan is part of the program row, every revision is a new program version with a full
history entry. Comparing two plans is comparing two versions of one record.

## The plan section

| Key | Contents |
| --- | --- |
| `schema` | `gtkb.program-plan.v0` |
| `program_version` | The program version this plan was written as |
| `done_tests` | For each child project, 1 to 100 test references (`id` and `version`) that define "done" |
| `scope_events` | Declared scope changes: `cause`, `direction` (`added`, `removed`, `revised`) and an effort range |
| `change_days` | Declared causes of forecast movement in days: `scope`, `discovered_necessity`, `estimation_error`, `waiting`, `rework` |
| `forecast_snapshot` | The forecast computed at revision time |
| `source_versions` | The exact versions of every project, test, specification, dependency, formal link and commit link the plan used |
| `goal_records` | Optional references to records that state the goal |

**Done tests must trace to the project's formal sources.** `_done_tests` follows each test's
specification up the `parent` chain until it reaches a specification linked to the project (an active
`project_artifact_links` row with `artifact_type = 'spec'`). The test, every specification on the path,
and the project must share one application scope, and the versions must match. A test that does not
reach a linked specification is refused (`done_test_not_linked_to_unit_formals`), and a cycle in the
chain is refused (`formal_ancestry_cycle`).

## Estimates

Each execution project can carry one `planning_estimate` (JSONB). `validate_estimate` accepts two
schema versions:

| Version | Duration key | Meaning |
| --- | --- | --- |
| 1 | `effort_hours` | Productive effort |
| 2 | `elapsed_hours` | Elapsed time under a stated operating pattern (may be null when unobserved) |

```json
{
  "schema_version": 2,
  "elapsed_hours": {"p50": 6, "p90": 14, "basis": {
      "kind": "reference_class",
      "reason": "Three comparable completed projects",
      "evidence_refs": [{"domain": "projects", "id": "PROJECT-EXAMPLE-A", "version": 9}]}},
  "waiting": [{"cause": "review", "p50_hours": 2, "p90_hours": 8, "basis": {
      "kind": "measured", "reason": "Observed review latency", "evidence_refs": []}}],
  "success_probability": {"value": 0.8, "basis": {
      "kind": "judgment", "reason": "Interface is settled", "evidence_refs": []}}
}
```

Rules:

- Every range has `p50` no greater than `p90` (`estimate_range_reversed`).
- Every number has a **basis**: a `kind` (`judgment`, `reference_class`, `measured`, `derived`, `rule`,
  `prior` or `assumption`), a `reason`, and evidence references. A `reference_class` basis must cite
  at least one record.
- Evidence references name records by domain (`projects`, `work-items`, `bridge-attempts`), ID and
  version. When the writer validates an estimate, it reads the referenced records and refuses the
  estimate if any has changed since it was cited (`estimate_evidence_changed`).
- Unknown waiting is written as a pair of nulls, not as zero.
- Numbers must be finite. Booleans and numeric strings are refused.

## Forecast

`forecast` computes a dependency-bounded date range for the program.

```mermaid
flowchart LR
    A[Children and dependencies] --> B["Topological order<br/>(cycle refused)"]
    B --> C{"Every unfinished unit<br/>has a usable estimate?"}
    C -- no --> D["p50 and p90 null<br/>findings list each gap"]
    C -- yes --> E["Per unit: start after readiness<br/>prerequisites, add duration and waiting,<br/>finish after closure prerequisites"]
    E --> F["Latest finish plus terminal buffer<br/>= program date and critical path"]
```

How it works:

1. Children are visited in rank order and sorted topologically over their dependencies. A cycle is
   refused (`unit_dependency_cycle`).
2. A committed child (see below) counts as finished at the forecast time.
3. Each dependency affects one gate. A **readiness** prerequisite delays the start of the dependent
   unit. A **closure** prerequisite delays only its finish.
4. A dependency on a project outside the program, or on a state that cannot be forecast, becomes a
   finding instead of a guess.
5. A missing estimate, a duration in the wrong unit for the chosen pace, or unknown waiting makes the
   forecast unknown: `p50` and `p90` are null and the `findings` list says why.
6. Otherwise, each unit's finish is its start plus its duration on the calendar plus its waiting
   hours. The program finish is the latest unit finish plus one terminal buffer. The chain of units
   that produced it is the critical path.

**Pace and calendar.** Duration is spread over calendar days by a pace: either
`elapsed_hours_per_day` (more than 0, at most 24) with a cited basis, or the legacy convention of 8
productive hours per day. Days are `every_day` or `weekdays`. Waiting is in wall-clock hours. All times
are UTC, and a time without a UTC offset is refused.

**What the model does not do.** The result says it plainly: parallel capacity is not modeled, so the
forecast is a bound from dependencies, not a schedule. The `model` text in every forecast states this,
and dependency bounds are described as not being statistical calibration.

**Committed.** A child counts as done only if its status is `verified`, it has `completed_at`, and it
has exactly one active `git_commit` activation link with a 40 or 64 hex character object ID.

## Revising a plan

`POST /v1/projects/{id}/planning/revise` takes a `ProgramRevision`: the expected program version,
target outcome, done tests, scope events, change days, `as_of` time, pace, buffer, and optional goal
records. The service:

1. Reads the program, its children, dependencies, links, tests and specifications in one serializable
   transaction, checking that a calling agent's bound scope matches the program.
2. Refuses a stale version (`cas_conflict`).
3. Requires a scope event if the target outcome changed (`scope_event_required`).
4. Validates every pace and estimate basis against the current referenced records.
5. Computes the forecast and builds the new plan section with `program_version` set to the next
   version and `source_versions` listing every input version.
6. Writes `target_outcome`, the updated `notes` and `target_date` (the p50 date, or null if unknown)
   through the normal project writer.

## Reading a plan

| Route | Function | Result |
| --- | --- | --- |
| `GET .../planning/forecast?as_of=...` | `forecast_report` | A fresh forecast under the last plan's pace and buffer, the remaining graph, source freshness, and `"statistical_calibration": "not_established"` |
| `GET .../planning/checkpoint?as_of=...` | `checkpoint` | Progress against the last revision |
| `GET .../planning/change?from_version=...&to_version=...` | `forecast_change` | Explained movement between two revisions |

**Checkpoint.** For each planned unit, the checkpoint reports whether it was due under the last
revision, whether it is done by a native commit, its p50 slip in days, and whether it passed its p90
date. It lists units whose version changed since the plan (stale), commits completed since the
previous snapshot, and observed work in progress from active bridge attempts. Test execution is
reported as unobserved, because a project commit report does not observe test runs. Unknown values
stay `null`.

**Forecast change.** `forecast_change` compares two plan revisions of the same program. It reports the
movement of the p50 date in days, the declared causes from `change_days`, and any unexplained remainder
as a finding. The `checklist` field labels the report type: `B` for a checkpoint and `C` for a forecast
change. For example:

```json
{
  "checklist": "C",
  "from_program_version": 6,
  "to_program_version": 7,
  "target_changed": false,
  "p50_date_change_days": 3.0,
  "declared_change_days": {"scope": 1.0, "discovered_necessity": 0.0, "estimation_error": 2.0,
                           "waiting": 0.0, "rework": 0.0},
  "unexplained_days": 0.0,
  "findings": [],
  "classification_origin": "Declared causes in the versioned program-plan section; no automatic causal attribution.",
  "canonical_writes": 0
}
```

The causes are declared by the planner, not inferred. If either revision's forecast was unknown, the
result is `"status": "unknown"` with a reason. Every report states `canonical_writes: 0`.

## Bounds

The planning module has a few fixed format bounds: at most 500 units in a forecast, at most 100 done
tests per unit, scope events and evidence references, and a forecast horizon of 3660 days. A forecast
that would pass the horizon is refused (`forecast_horizon_exceeded`) rather than truncated.
