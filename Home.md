# GT-KB preview wiki

> **Pre-release preview.** GT-KB has no release, no published package and no supported install. The
> source in the [preview repository](https://github.com/Remaker-Digital/groundtruth-kb-preview) is a
> set of candidates under independent review. Where a page describes intent from the target
> architecture, it says "the design".

GT-KB is a verified-work system for planning, executing, and verifying actions, non-code artifacts,
and code. AI-assisted software development is a primary use case.

GT-KB's canonical knowledge and work store is **Membase**. In GT-KB, Membase is implemented on
PostgreSQL by the gtkb-authority module.

## The problem

Agents and people lose context across long work. A session ends, a plan changes, a reviewer joins
late, and the reasons for earlier decisions are no longer next to the work that depends on them. The
next contributor reconstructs the assignment from memory or old messages, and verified work stops
being continuable.

## The approach

GT-KB keeps the parts of verified work as current records with full history:

| Part | Records | What the design requires |
| --- | --- | --- |
| Specification | specifications, canonical terms | What must be true, with version and lifecycle |
| Plan and work | programs, execution projects, memberships, dependencies, work items | What is planned, its order, and whether it may be started |
| Verification | tests, test plans and phases, commit facts | Evidence tied to the exact versions it covers |
| Review | bridge attempts and statuses (design) | Review by a different session context than the author |

Every change names the version it expects and records who made it and why. A successor reads the
current state, sees how it changed, and continues.

## Where to start

- [Reading Guide](Reading-Guide): 15-minute and 1-hour paths through the repository.
- [Architecture Overview](Architecture-Overview): the design in one page.
- [Module Map](Module-Map): six modules, their boundaries and dependency direction.

## Technical design

- [Membase Records and History](Membase-Records-and-History): current rows, history rows, versions
  and compare-and-set.
- [Verified Work Lifecycle](Verified-Work-Lifecycle): specify, plan and execute, verify with evidence,
  independent review.
- [Data Model](Data-Model): the PostgreSQL schema table by table.
- [gtkb-protocol](gtkb-protocol): canonical JSON, wire types and the HTTP client.
- [gtkb-authority](gtkb-authority): kernel, schema identity, domain validation, controls, planning and
  the harness registry.
- [Program Planning](Program-Planning): versioned plans, estimates, forecasts and checkpoints.
- [Errors and Refusals](Errors-and-Refusals): the main refusal codes by area.

## Practice and status

- [Engineering Practices](Engineering-Practices): canon references in source, independent review,
  pinned dependencies, refusals over fallbacks, no unmeasured limits.
- [Status and Roadmap](Status-and-Roadmap): what is in the preview and what comes next.
- [Glossary](Glossary): terms used across the documents and source.

## About

GT-KB is developed by Remaker Digital, a DBA of VanDusen & Palmeter, LLC. To ask about GT-KB or
commercial use, email mike@remakerdigital.com.
