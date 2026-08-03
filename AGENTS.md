# AGENTS.md

A guide for AI coding agents (and humans) working in this repository. It
describes the project, its layout, the core abstractions, how to build and
run it, and the conventions to follow when adding an endpoint or a provider.

## What this is

`streetworks` is an open Python SDK (Python ≥ 3.10) for street works and
roadworks data. It wraps the UK's statutory registers (Street Manager,
SRWR, DataVIA, D-TRO, …), Europe's national roadworks feeds (DATEX II
adapters, Autobahn, WZDx), international gazetteer/address/street registers,
and a few context providers — behind one consistent, typed, well-tested
client surface. The runtime dependency surface is deliberately tiny:
`httpx` + `pydantic` (standard library otherwise; no GDAL/geopandas).

Key facts:

- **Build backend:** `hatchling` (see `pyproject.toml`). The importable
  package lives in `src/streetworks` (`packages = ["src/streetworks"]`).
- **Version:** the version is duplicated in two places that must stay in
  sync — `pyproject.toml` (`[project] version`) and
  `src/streetworks/__init__.py` (`__version__`).
- **License:** MIT.

## Repository layout

```
src/streetworks/        The package — organised by technology, not territory.
  _transport.py         Shared HTTP transport: SyncTransport / AsyncTransport
                        with retries, backoff, Retry-After handling, and
                        error mapping. Every client is built on this.
  _oauth.py, _dt.py     OAuth helpers; date parsing helpers.
  exceptions.py         The shared StreetworksError hierarchy + status→class map.
  registry.py           Provider discovery: providers() / get_provider() and
                        the single source-of-truth _REGISTRY of providers.
  __init__.py           Public re-exports (exceptions, registry, __version__).

  streetmanager/        DfT Street Manager (the canonical, richest client).
                        Multi-group client (work/reporting/lookup/…), auth,
                        environments, generated Pydantic models, utils/.
  datex2/               DATEX II: shared parser + one client module per
                        national feed (dgt, ndw, bisonfute, irca, …).
  arcgis/               Shared ArcGIS REST Feature/Map Service client +
                        tigerweb / jersey consumers.
  ogc/                  OGC API Features / WFS client (germany, mallorca).
  autobahn/, ban/, bag/, bdtopo/, kartverket/, nvdb/, nwb/,
  srwr/, openusrn/, datavia/, dtro/, police/, nzta/, nycdot/,
  sct/, vialietuva/, trafficwales/, trafficwatchni/, linz/,
  gnaf/, socrata/, maproad/, opendata/   One module (often one client +
                        optional models/parser) per provider.
  au/                   Australia sub-package (nsw, qld, tas, vic, wa, …).
  common/               Provider-agnostic models (Works, WorksSite, Street,
                        Address, …) and the from_<provider> converters that
                        turn a provider's native records into them.

tests/                  Unit tests — fully mocked with `respx`, no credentials.
  integration/          Live, skip-guarded tests (marker `integration`).
specs/                  Source schemas for code generation (D-TRO JSON schemas,
                        swagger specs fed to the model generator).
scripts/                generate_models.py (Street Manager swagger→Pydantic),
                        generate_dtro_models.py, smoke_test.py (live reads).
examples/               Runnable demos; quickstart.py tours every provider.
docs/                   Investigation notes + INTEGRATION.md / RELEASING.md.
```

## Core abstractions

### 1. The HTTP transport (`_transport.py`)

`SyncTransport` / `AsyncTransport` are thin wrappers over `httpx.Client` /
`httpx.AsyncClient`. They add: retry with exponential backoff + jitter on
429/502/503/504 (honouring `Retry-After`), and error mapping via
`error_for_status()`. **All clients build on this** — never call `httpx`
directly inside a provider. A `header_provider` callable (sync or async)
lets each client inject auth headers lazily per request (e.g. Street
Manager's token manager).

### 2. Errors (`exceptions.py`)

`StreetworksError` is the base. HTTP failures map to specific subclasses
(`AuthenticationError`, `ForbiddenError`, `NotFoundError`,
`RateLimitError`, `ServerError`, …) via `_STATUS_MAP`. `TransportError` is
for network-level failures after retries are exhausted (distinct from
`APIError`, which always implies a response was received).

### 3. The four client "shapes"

Providers fall into a few shapes — pick the matching pattern when adding one:

- **Resource-group client** (`streetmanager/`): one client object exposing
  several API services as attributes (`client.work`, `client.reporting`, …),
  each a `_SyncGroup`/`_AsyncGroup` subclass. Typed convenience methods on
  each group; anything unwrapped is reachable via generic
  `get/post/put/delete`. Sync and async variants are written in parallel.
- **Thin provider client** (most providers, e.g. `autobahn/`, `nzta/`): a
  single `XxxClient` class built directly on `SyncTransport`, yielding
  dicts or lightweight dataclasses / parsed records.
- **Shared-protocol client** (`arcgis/`, `ogc/`, `datex2/parser.py`): one
  generic client/parser for the protocol, plus one thin wrapper per
  provider that points it at a specific URL and knows that feed's CRS/
  field quirks.
- **Receive-only entry point** (`opendata/`): not an instantiable client —
  a `handle()`/`parse_message()` surface for AWS SNS push messages.

### 4. The common model (`common/`)

`Works` / `WorksSite` / `WorksPlanning` (works strand) and
`Street` / `Segment` / `Address` (gazetteer strand) are the canonical,
provider-agnostic types. Each provider has a `common/from_<provider>.py`
converter that turns its native records into these — converters sit
*alongside* the native client and never replace it. The native client's
return type is **always raw decoded JSON (`dict`)**; the common models and
the generated Pydantic models are opt-in validation layers the caller
applies, not the client's return type.

### 5. Provider discovery (`registry.py`)

`providers()` (browse/filter) and `get_provider(key)` (fetch one client
class) answer "what covers X?" without needing to know which technology a
territory publishes over. The single `_REGISTRY` list is the source of
truth for territory/credentials/licence/network-scope facts. Capabilities
are **derived by inspecting the client class**, not declared, so they
can't drift from reality. `tests/test_registry.py` keeps the registry and
the README's provider table in sync (every registry module is mentioned in
the table and vice-versa).

## How to build and run

```bash
# 1. Install in editable mode with dev tooling (pytest, respx, ruff, mypy,
#    datamodel-code-generator, shapely, cryptography).
pip install -e ".[dev]"

# 2. Lint (run before opening a PR).
ruff check .

# 3. Run the unit tests (fully mocked — no network, no credentials).
pytest            # or: pytest -q
```

Notes:

- The default `pytest` run **excludes** integration tests via
  `addopts = "-m 'not integration'"` in `pyproject.toml`. They make real
  calls to live systems and need credentials.
- Optional extras: `.[gen]` (model generation via
  `datamodel-code-generator`), `.[sns]` (`cryptography` for signature
  verification in `opendata`), `.[dev]` (pulls all of the above + test
  tooling).
- `mypy` is configured but **not** part of CI; it's available as an extra
  type-check when wanted (`python -m mypy src`).

### Live verification (optional, needs credentials)

```bash
# Tour one minimal read per provider you have credentials for, read-only.
python examples/quickstart.py        # reads .env via a tiny stdlib loader

# A more thorough connectivity check, one service at a time, with banners.
python scripts/smoke_test.py
python scripts/smoke_test.py --help  # lists every env var it reads

# The same checks as skip-guarded integration tests:
pytest -m integration -v             # skips services without credentials set
```

Both the smoke test and integration suite target **non-production**
environments by default and **refuse production unless explicitly opted in**
(`--allow-production` / `STREETWORKS_ALLOW_PRODUCTION=1`). Copy
`.env.example` to `.env` (gitignored) and fill in what you have; see
`docs/INTEGRATION.md` for the full story.

### Regenerating models

The Pydantic models under `streetmanager/models/` and `dtro/models/` are
**generated and committed** so users get them from PyPI without running
the generators. Regenerate only when upstream specs change:

```bash
python scripts/generate_models.py --version v6 --from-dir specs/streetmanager/v6
python scripts/generate_dtro_models.py        # see docs/DTRO_SCHEMAS.md
```

Generated files are excluded from `ruff` (see `pyproject.toml`) — don't
hand-edit them; edit the generator or the source spec instead.

## How to add an endpoint

Ground rules (see also `CONTRIBUTING.md`):

1. **All tests run without credentials.** Mock HTTP with `respx` — never
   hit the network from a unit test.
2. **New endpoint → a typed method** on the relevant API group (or thin
   client), with the documented path in the docstring, plus a mocked test.
3. **Return raw decoded JSON (`dict`)** from endpoint wrappers. The
   generated Pydantic models and the `common` models are opt-in layers
   callers apply, not the return type.

### Within a resource-group client (Street Manager pattern)

```python
# src/streetworks/streetmanager/client.py — add to the right _SyncGroup subclass
class ReportingAPI(_SyncGroup):
    api = Api.REPORTING

    def widgets(self, **params: Any) -> JSON:
        """``GET /widgets`` e.g. ``widgets(status="live")``."""
        return self.get("widgets", params=params)
```

- Mirror it in the matching `Async*API` class (the async client is a
  parallel structure).
- The generic `get/post/put/delete` on each group mean anything not yet
  wrapped is still callable without a code change.
- Paged endpoints: prefer exposing an `iter_<thing>(...)` that drives the
  server's offset/page cursor via the group's `_iter_rows` helper (see
  `ReportingAPI`) so callers never page by hand.

### Within a thin provider client

```python
class WidgetClient:
    def __init__(self, *, client: httpx.Client | None = None) -> None:
        self._transport = SyncTransport(client=client)   # reuse, don't bypass

    def widgets(self) -> Iterator[JSON]:
        """``GET /widgets`` — one JSON record per item."""
        resp = self._transport.request("GET", f"{BASE_URL}/widgets")
        yield from resp.json().get("items", [])
```

### Derived views (not 1:1 with an endpoint)

Methods that reduce a raw response client-side (e.g.
`reporting.active_section_58`) follow a convention so they're easy to tell
apart from raw wrappers:

- open the docstring with `Derived view:` and state it's computed
  client-side, not a 1:1 call;
- group them under a `# --- derived views` heading;
- return a plain `dict`, and validate rows against the relevant generated
  model **before** reducing so drifted/malformed data raises;
- keep the reduction logic in `utils/<thing>_utils.py`, not inline.

## How to add a provider

1. Create one module under `src/streetworks/` (or a sub-package like
   `au/`), built on `_transport`, raising `streetworks.exceptions` types.
   Pick the client shape that fits (see "Core abstractions"); prefer
   reusing a shared-protocol client (`arcgis`, `ogc`, `datex2/parser`) over
   a bespoke one when the protocol matches.
2. Document the **real, verified** behaviour in the module docstring — this
   project verifies against live data rather than trusting specs, and the
   docstrings are the record of what was confirmed (CRS, pagination quirks,
   field-null findings, licence). State `Credentials wanted`/`verified`
   status honestly.
3. Add a `common/from_<provider>.py` converter if it has a roadworks/
   street/address shape, and wire it into `common/__init__.py`.
4. **Register it** in `registry.py`'s `_REGISTRY` — set `kind`,
   `territories`, `network_scope` (required for `ROADWORKS`), credentials,
   licence, and an `import_line`. `tests/test_registry.py` will then
   enforce that the README provider table mentions it too.
5. Add `respx`-mocked unit tests in `tests/test_<provider>.py`.
6. Add a one-read demo block to `examples/quickstart.py`, and an optional
   smoke-test section in `scripts/smoke_test.py` if it needs credentials.

## Conventions to keep

- **`ruff check .` must pass** before a PR. Generated model dirs are
  excluded; everything else is linted (`E,F,I,UP,B`, line length 100).
- Keep each commit a working state (builds, tests green) where practical.
- Don't deduplicate records across providers — overlaps between two feeds
  are real republications, not duplicates to merge (see the README's
  standing note).
- Never assume a server's declared metadata (pagination support, CRS,
  `outSR`) matches reality — this project verifies live and falls back /
  raises (`TruncatedResultError`) rather than silently returning partial
  data. Match that standard in new code.
- `__version__` in `src/streetworks/__init__.py` must equal the version in
  `pyproject.toml` — update both together.
