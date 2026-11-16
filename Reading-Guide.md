# Reading Guide

This page suggests where to start, depending on how much time you have. File paths are relative to
the root of the [preview repository](https://github.com/Remaker-Digital/groundtruth-kb-preview).

## What you are looking at

The repository holds three kinds of material:

1. **Design documents.** `docs/architecture.md` is the target architecture (sections 1 to 11 of GT-KB's
   System Architecture Document). `docs/reader-path.md` walks through one planned handoff.
2. **Source candidates.** `modules/gtkb-protocol` (0.1.1) and `modules/gtkb-authority` (0.1.0) are Python
   packages under independent review. They are not released.
3. **This wiki.** It explains how the design and the source fit together, with references to the
   files.

The architecture document is written as instructions for agents working inside GT-KB, so it is
dense. The wiki is the easier entry point. Identifiers such as `ADR-...`, `GOV-...`, `SPEC-...` and
`REQ-...` in the documents and source name canonical Membase records that are not part of the preview.

## 15 minutes

For an interviewer or a reviewer who wants the shape of the work.

| Minutes | Read | What to notice |
| --- | --- | --- |
| 3 | [Home](Home) and `README.md` | The problem (lost context) and the approach (current records with history). |
| 4 | [Architecture Overview](Architecture-Overview) | The components, the authority boundary and the separation of authoring from review. |
| 3 | [Module Map](Module-Map) | Six modules, one dependency direction, one database. |
| 5 | `modules/gtkb-authority/src/gtkb_authority/postgresql_v1.sql`, first 200 lines | Record tables carry `version`, `changed_by`, `changed_at`, `change_reason` and `application_scope` (link tables such as `specification_deliberation_sources` carry fewer). Then find `record_history`. |

If you have two more minutes, open `modules/gtkb-authority/src/gtkb_authority/domain.py` and search
for `def _write`. That function is the compare-and-set step that every domain mutation passes
through.

## 1 hour

For an engineer who wants to judge the code.

### Part 1: the wire contract (15 minutes)

1. Read [gtkb-protocol](gtkb-protocol).
2. Read `modules/gtkb-protocol/src/gtkb_protocol/codec.py`. Notice how numbers are rendered
   (`_canonical_number_text`) and why integers are converted in chunks (`_integer_text`).
3. Read `modules/gtkb-protocol/src/gtkb_protocol/transport.py`. Notice the no-redirect opener, the
   empty proxy map, the single policy capture per operation, and the error translation in `_request`.
4. Read `modules/gtkb-protocol/tests/test_wire_public_contract.py`. It shows how the client is driven
   with a scripted opener and which request details are asserted.

### Part 2: records, history and the kernel (20 minutes)

1. Read [Membase Records and History](Membase-Records-and-History) and [Data Model](Data-Model).
2. In `modules/gtkb-authority/src/gtkb_authority/kernel.py`, read:
   - `PostgresKernel.transaction` for isolation levels and error mapping;
   - `PostgresKernel._mutate_with_cursor` for the history row, the update and the readback comparison;
   - `PostgresTransaction.history` for how a version chain is read;
   - `PostgresKernel.initialize` and `status` for schema identity.
3. In `modules/gtkb-authority/src/gtkb_authority/_lifetime.py`, read `_parameters` and
   `OperationOwner.close` to see how configuration is validated and how connection endings are owned.

### Part 3: domain rules (15 minutes)

1. Read [gtkb-authority](gtkb-authority) and [Verified Work Lifecycle](Verified-Work-Lifecycle).
2. In `modules/gtkb-authority/src/gtkb_authority/domain.py`, read:
   - `_work_evidence` (what new work must cite);
   - `AuthorityService.amend_specification` (service-stamped verification time);
   - `AuthorityService.amend_work_item` and `move_work_item` (membership and deauthorization);
   - `AuthorityService.retire_project` (status-only retirement and its refusals).
3. In `modules/gtkb-authority/src/gtkb_authority/api.py`, read `create_authority_app` for the HTTP
   boundary rules.

### Part 4: practice and status (10 minutes)

1. Read [Engineering Practices](Engineering-Practices).
2. Read [Status and Roadmap](Status-and-Roadmap) for what is and is not established.
3. Skim `docs/architecture.md` sections 4.1 to 4.3 for the review and verification design.

## Questions worth asking while reading

- Where does a stale write get refused, and what does the caller see?
- Which values does the code refuse to default, and who supplies them instead?
- Which facts does the service stamp itself instead of trusting the client?
- What does the code say it does not guarantee? (Search for "does not" and "not guarantee" in the
  module READMEs and docstrings.)
