# Module Map

GT-KB is divided into six modules. Each is a separate Python package and a separate repository.
Repositories are code and delivery boundaries, not a service mesh: at run time one Authority service
runs against one PostgreSQL database, and the other modules reach it through its typed API.

The initial platform target is Windows 10 and 11, local first.

## The six modules

| Module | Responsibility | Preview status |
| --- | --- | --- |
| **gtkb-protocol** | Storage-free wire types, canonical JSON, structured errors and a typed HTTP client. | Source candidate 0.1.1 in `modules/gtkb-protocol` |
| **gtkb-authority** | PostgreSQL kernel, current and history records, domain validation, work, review and claims, planning, operational controls. | Source candidate 0.1.0 in `modules/gtkb-authority` |
| **gtkb-execution** | Running and observing agent and tool processes, recording and recovery. Writes durable facts only through the authority's typed operations. | A first candidate is in progress |
| **gtkb-context** | Authored architecture text, skills and context composition for agents, projections per agent harness, historical retrieval. | Design stage |
| **gtkb-home** | Local setup, configuration, service lifecycle, the Home browser interface and diagnostics. | Design stage |
| **groundtruth-kb** | The product package: the `gt` command line, composition and release. | Not in the preview; license inventory under way |

## Dependency direction

Arrows point from a module to a module it uses.

```mermaid
flowchart BT
    protocol["gtkb-protocol<br/>(leaf)"]
    authority[gtkb-authority]
    execution[gtkb-execution]
    context[gtkb-context]
    home[gtkb-home]
    product["groundtruth-kb<br/>(product)"]
    authority --> protocol
    execution --> authority
    execution --> protocol
    context --> authority
    context --> protocol
    home --> execution
    home --> context
    home --> authority
    product --> home
    product --> execution
    product --> context
    product --> authority
    product --> protocol
```

- **gtkb-protocol is the leaf.** It depends on no other GT-KB module and on no database, configuration
  or service code. Its only runtime dependency is Pydantic.
- **gtkb-authority uses gtkb-protocol** through public imports: `ProtocolError`, the canonical codec,
  and the shared field types and request bases (`Identifier`, `Text`, `Scope`, `Request`, `Mutation`).
- **gtkb-execution and gtkb-context consume the public interfaces** of gtkb-authority and
  gtkb-protocol. They do not import the authority's internals or open the database.
- **gtkb-home consumes their public controls**, for example the operational-controls preview, diff and
  set functions in `gtkb_authority.controls`, which are written to serve a configuration page.
- **The product package composes all of them** into the `gt` command line and the release.

## Boundaries

### What crosses the authority boundary

| Crosses | Never crosses |
| --- | --- |
| Typed domain operations as canonical JSON over loopback HTTP | SQL or storage paths |
| Structured refusals with stable codes | Database credentials or connection parameters |
| Record versions, history entries and readiness reports | Driver error text or stack traces (an incident ID is returned instead) |

Table names are not a secret: the [Data Model](Data-Model) page publishes them, and a `not_found`
refusal in this candidate names the storage table in its `details`. The next gtkb-authority candidate
is to stop exposing it there.

### Who owns which values

| Value | Owner | How it reaches the code |
| --- | --- | --- |
| Request timeout and page size for a client call | The consumer (gtkb-home and the product in the design) | A `RequestPolicy` from the consumer's provider, captured once per operation |
| SQL lock and statement timeouts, polling interval, repository probe bound, page size | The selected root's operational-controls catalog | An `AuthorityOperation` from the operator's provider, captured once per operation |
| PostgreSQL host, port, database, user and password | The operator's protected binding | A parameters provider keyed by an opaque label |
| Application names and slots | The selected root's `applications/registry.toml` | Read by `gtkb_authority.catalog` when a write needs it |
| Execution authorization of a project | The owner | `PUT /v1/projects/{id}/authorization` |

Neither package reads an environment variable, a libpq service file or a package default to fill in
any of these.

## Why separate packages

The design treats components as peer deliverables with their own development and test programs. A
narrow, explicit interface lets one component be reviewed, built and accepted without loading the
internals of the others. Integration is a dedicated workstream that consumes substantially complete
components. More packages do not by themselves create independence; loose coupling through the
public interface does.

## Release units in this preview

| Package | Version | Pins |
| --- | --- | --- |
| gtkb-protocol | 0.1.1 | `pydantic==2.13.3`; build `hatchling==1.29.0` |
| gtkb-authority | 0.1.0 | `gtkb-protocol==0.1.0`, `pydantic==2.13.3`, `psycopg[binary]==3.3.4`, `fastapi==0.139.0`, `uvicorn==0.46.0`, `tomlkit==0.13.3`; build `hatchling==1.29.0` |

gtkb-authority 0.1.0 pins the first protocol candidate, 0.1.0, which this preview does not include.
Installing it next to gtkb-protocol 0.1.1 requires overriding that pin. gtkb-protocol 0.1.1 keeps the
same public wire surface, and the next gtkb-authority candidate pins 0.1.1.
