# gtkb-protocol: technical design and implementation

gtkb-protocol 0.1.1 is the storage-free wire library that every GT-KB component uses to talk to the
Authority service. This page explains how it works. The module README
(`modules/gtkb-protocol/README.md`) has the public surface and usage examples.

Source candidate under independent review. Not released.

## Scope

The package is eight small Python files (seven modules and `__init__.py`) plus a public-contract test.

```mermaid
flowchart LR
    init["__init__.py<br/>exports"]
    codec["codec.py<br/>canonical JSON"]
    errors["errors.py"]
    endpoint["endpoint.py<br/>loopback rule"]
    policy["policy.py<br/>RequestPolicy"]
    types["types.py<br/>wire models"]
    transport["transport.py<br/>AuthorityClient"]
    records["records.py<br/>RecordsClient"]
    codec --> errors
    endpoint --> errors
    policy --> errors
    types --> codec
    transport --> codec
    transport --> endpoint
    transport --> policy
    transport --> types
    records --> transport
    records --> types
```

It imports only the standard library and Pydantic. It never touches a file, the environment, a
database or a sibling module.

## Canonical JSON (`codec.py`)

### Writing

`canonical_json_bytes(value)` validates the whole value graph first, then renders it:

```python
def canonical_json_bytes(value: object) -> bytes:
    """Return compact, key-sorted RFC 8259 JSON followed by exactly one LF."""
    try:
        _validate_json_value(value)
        rendered = _render_canonical_json(value)
    except (RecursionError, TypeError, ValueError) as exc:
        raise ProtocolError("invalid_json", "Value cannot be represented as canonical JSON") from exc
    return (rendered + "\n").encode("utf-8")
```

**Validation is iterative.** `_validate_json_value` walks the graph with an explicit stack of
`(item, depth)` pairs instead of recursion. It accepts `None`, `bool`, `int`, finite `float` and
`Decimal`, `str`, `list` and `dict` with string keys. It refuses NUL characters, unpaired surrogates,
non-finite numbers, unsupported types and nesting deeper than 512 levels.

**Rendering rules:**

| Value | Rendering |
| --- | --- |
| `None`, `True`, `False` | `null`, `true`, `false` |
| `str` | `json.dumps(value, ensure_ascii=False)`: UTF-8 text, with JSON escapes only where required |
| `list` | `[` items joined by `,` `]` |
| `dict` | `{` `"key":value` pairs in `sorted()` key order, joined by `,` `}` |
| `int` | Decimal digits from `_integer_text` |
| `float` | Converted through `Decimal(repr(value))`, then rendered like a `Decimal` |
| `Decimal` | Plain notation with the exact scale (no exponent) |

**Numbers keep their scale.** `_canonical_number_text` splits a `Decimal` into sign, digits and
exponent and writes plain notation. `Decimal("1.50")` becomes `1.50`, `Decimal("1E+3")` becomes
`1000`, and `Decimal("0.000")` becomes `0.000`. A float passes through `repr` first, so `0.1` renders
as `0.1`, not as its binary expansion.

**Range follows PostgreSQL.** The writer refuses more than 131072 integer digits or more than 16383
fractional digits. Those are the limits of PostgreSQL's `numeric` type, which is where these values
end up.

**Integers avoid Python's digit limit.** Python refuses to convert integers longer than a
process-configurable number of digits to strings. `_integer_text` converts in base 10^9 chunks with
`divmod`, so the result does not depend on that setting:

```python
def _integer_text(value: int) -> str:
    """Render an integer without Python's process-configurable digit limit."""
    if value == 0:
        return "0"
    negative = value < 0
    remaining = -value if negative else value
    chunks: list[int] = []
    while remaining:
        remaining, chunk = divmod(remaining, 1_000_000_000)
        chunks.append(chunk)
    rendered = str(chunks.pop())
    rendered += "".join(f"{chunk:09d}" for chunk in reversed(chunks))
    return "-" + rendered if negative else rendered
```

`canonical_sha256(value)` is the SHA-256 hex digest of exactly these bytes.

### Reading

`parse_json_bytes(raw)` is strict in the same places:

1. A UTF-8 byte order mark is refused.
2. The bytes must decode as UTF-8.
3. `json.loads` runs with four hooks:
   - `object_pairs_hook=_unique_object` refuses duplicate keys (`duplicate_json_key`);
   - `parse_constant=_reject_constant` refuses `NaN`, `Infinity` and `-Infinity`;
   - `parse_float=_parse_decimal_token` returns `Decimal`, so fractions are exact;
   - `parse_int=_parse_integer_token` builds integers in 9-digit chunks with the same length bound.
4. The result passes `_validate_json_value`.

Because fractions come back as `Decimal`, a value read with `parse_json_bytes` and written again with
`canonical_json_bytes` produces the same bytes.

### Relation to RFC 8785

The format is not RFC 8785 (JSON Canonicalization Scheme), and the source makes no claim that it is.
The main differences are deliberate: numbers keep their decimal scale and are never reformatted as
JavaScript doubles, and keys are sorted by Python string order.

## Endpoint rule (`endpoint.py`)

`validate_authority_url` parses the URL with `urlsplit` and accepts it only when all of these hold:
scheme `http`, host `127.0.0.1`, an explicit port from 1 to 65535, no username or password, a path of
`""` or `/`, and no query or fragment. It returns the normalized base `http://127.0.0.1:<port>`. On
failure it raises `invalid_endpoint` with a fixed message that does not echo the rejected URL, since
the URL could contain a credential.

## Request policy (`policy.py`)

```python
@dataclass(frozen=True, kw_only=True)
class RequestPolicy:
    source_id: str
    snapshot_id: str
    timeout_seconds: int | float | None
    page_size: int | None
    unbounded_reason: str | None
```

A consumer passes a `RequestPolicyProvider`, a no-argument callable. `_capture_policy` calls it and
validates the result before any I/O:

| Rule | Refusal |
| --- | --- |
| Provider is missing, raises, or returns `None` | `policy_unavailable` (the provider's exception type is kept in `details.cause`) |
| Result is not a `RequestPolicy` | `invalid_request_policy` |
| `source_id` or `snapshot_id` is blank | `invalid_request_policy` |
| `timeout_seconds` is not a finite positive number (booleans excluded) | `invalid_request_policy` |
| `timeout_seconds` is `None` without a nonblank `unbounded_reason` | `invalid_request_policy` |
| A finite timeout also carries an `unbounded_reason` | `invalid_request_policy` |
| `page_size` is not an integer from 1 to 1000, or is missing for a list operation | `invalid_request_policy` |

The source identity fields exist so that a result can always say which policy produced it. The library
has no default for any field.

## The client (`transport.py`)

### Construction

```python
class AuthorityClient:
    def __init__(self, url: str, *, policy_provider: RequestPolicyProvider,
                 opener: RequestOpener | None = None) -> None:
        self.url = validate_authority_url(url)
        self._policy_provider = policy_provider
        self._opener = opener if opener is not None else build_opener(ProxyHandler({}), _NoRedirect())
```

`ProxyHandler({})` gives an empty proxy map, so an ambient `HTTP_PROXY` setting cannot route loopback
traffic elsewhere. `_NoRedirect.redirect_request` returns `None`, so a redirect becomes an HTTP error
instead of a second request.

### One request

```mermaid
sequenceDiagram
    participant U as Caller
    participant C as AuthorityClient
    participant P as Policy provider
    participant O as Opener
    U->>C: request("PUT", "/v1/specifications/SPEC-X", body=...)
    C->>P: provider()
    P-->>C: RequestPolicy (validated before I/O)
    C->>C: require a /v1/ path with no query or fragment
    C->>C: canonical_json_bytes(body)
    C->>O: open(Request, timeout=policy.timeout_seconds)
    alt 2xx
        O-->>C: body bytes
        C->>C: parse_json_bytes (invalid_response on failure)
        C-->>U: WireJSON
    else HTTP error
        O-->>C: HTTPError
        C->>C: parse error body, close it
        C-->>U: AuthorityClientError(code, message, details)
    else connection failure or timeout
        O-->>C: URLError / OSError / TimeoutError
        C-->>U: AuthorityClientError("authority_unavailable", details)
    end
```

Query values that are `None` are dropped before encoding. A body of `None` means no body, while
`null` values inside a body are preserved.

### Error translation

On an HTTP error, `_request` parses the response body with the strict reader. It accepts either the
wrapped form `{"error": {"code", "message", "details"}}` that gtkb-authority returns for domain
refusals, or a flat form. gtkb-authority uses the flat form for three responses: 403 and 415 from its
boundary middleware, and the 422 `invalid_request` validation refusal, whose body adds a `fields` list.
The client keeps `code`, `message` and `details` only, so that `fields` list is not carried into
`AuthorityClientError`.
If the body is not a usable error object, the client raises `authority_error` with the HTTP status in
the message. The original `HTTPError` is kept as the cause, and a failure to close the error response
is attached as an exception note rather than replacing the primary error.

On a connection failure, `authority_unavailable` carries diagnostic details: the cause type, the first
200 characters of the cause message, elapsed seconds, the timeout applied, the method and the path.
The message tells the caller to restore the service and read current state before retrying, because a
write may or may not have reached the database.

### Pagination

```python
def _pages(client, path, *, query, policy):
    after = None
    while True:
        result = client._request("GET", path, query={**(query or {}), "limit": policy.page_size, "after": after}, policy=policy)
        ...
        if next_after is not None and (not isinstance(next_after, str) or not next_after or
                                       (after is not None and next_after <= after)):
            raise AuthorityClientError("invalid_response", f"{path} pagination did not advance")
        yield result
        if next_after is None:
            return
        after = next_after
```

The policy is captured once, before the first page, and reused for every page, so one listing uses one
page size and one timeout. The client sets `limit` and `after` itself and overrides any supplied
values. Each page must contain a `records` list of objects with nonempty string IDs, and the cursor
must strictly increase. These checks turn a server defect into a refusal rather than a loop.

## Typed records (`records.py`)

`RecordsClient` covers six row-shaped domains: `terms`, `specifications`, `tests`, `test-plans`,
`test-phases` and `harnesses`. Identifiers are validated against `Identifier` and URL-encoded as one
path segment (`quote(value, safe="")`), so `SPEC:wire-fixture` becomes `SPEC%3Awire-fixture`.
Filters must be a string-keyed map and may not contain `limit` or `after`.

`list_page` checks that a returned cursor advances past the supplied one. `list_all` captures one
policy and validates every page as a `RecordPage`.

## Wire models (`types.py`)

Requests are strict: `Request` sets `extra="forbid"` and `strict=True`, so unknown fields and type
coercion are refused.

```python
class Mutation(Request):
    expected_version: Version
    actor: Text
    reason: Text
    native_context_id: Text | None = None


class RecordMutation(Mutation):
    fields: dict[str, Any]

    @model_validator(mode="after")
    def _wire_fields(self):
        canonical_json_bytes(self.fields)
        return self
```

Responses are strict about the fields they declare and keep the rest (`extra="allow"`), so a `Record`
carries a record's full domain shape. A model validator runs the whole response graph through the
canonical codec. `hide_input_in_errors=True` keeps response data out of validation messages.

`_WireModel.model_dump` overrides Pydantic's Python-mode dump. The override walks declared fields and
extras directly, so Pydantic's generic serializer never narrows a `Decimal` or a very large integer
before the canonical codec sees it. With `exclude_unset=True` it leaves out fields that were never
set, which is how "omitted" and "explicit null" stay different on the wire.

The session-bound carriers (`SessionRequest`, `ClaimRequest`, `FenceRequest`) only carry values. The
authority revalidates session binding, claims and fences.

## The public-contract test

`tests/test_wire_public_contract.py` is new in 0.1.1. It imports the package as
`import gtkb_protocol as wire` and uses only public names. A scripted opener records each request and
returns fixed response bytes (abridged):

```python
class _ScriptedResponses:
    def __init__(self, *payloads: bytes) -> None:
        self._payloads = iter(payloads)
        self.requests = []

    @contextmanager
    def open(self, request, *, timeout):
        self.requests.append((request.get_method(), request.full_url, request.data, timeout))
        payload = next(self._payloads, None)
        if payload is None:
            raise AssertionError(...)  # the client opened an extra request
        with BytesIO(payload) as response:
            yield response
```

The test reads one specification's current record and history and asserts that:

- `wire.__version__` is `"0.1.1"`;
- constructing the client calls no policy provider;
- each call captures the policy exactly once;
- the client sends exactly two `GET` requests, to the URL-encoded record path and its `/history`,
  with no body and the policy's timeout;
- the results are a `Record` and a `RecordHistory`;
- an explicit `null` field survives as `None`;
- the history chain keeps each version, prior version and state, and its last state equals the
  current record.

## What the library does not do

- It does not authenticate or authorize anything. The authority owns identity, scope and effect rights.
- It does not choose timeouts or page sizes.
- It does not retry, follow redirects, use a proxy or cache responses.
- It does not claim RFC 8785 conformance or an exact maximum nesting depth beyond its own bound.
