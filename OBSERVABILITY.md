# Observability

Status: specified in M0, implemented in M4 for the local-first MVP
(ISS-M4-004). Signals are written to local artifacts, never sent to a vendor.
The CLI and MCP wiring is opt-in through environment variables: with none set
nothing is written and nothing is sent over the network.

## 1. Five verbs

| Verb | Question | Signal |
| --- | --- | --- |
| Monitor | Is it alive and healthy? | Health summary, exit codes, error counters |
| Measure | How much, how fast, how often? | Counters, histograms, gauges |
| Trace | Where did the time go? | Spans with parent/child relationships |
| Observe | What actually happened in this run? | Structured logs and run artifacts |
| Test | Does the telemetry itself work? | Schema, redaction and determinism tests |

## 2. Local-first model

- `@nuxt-skills/core` (`packages/core/src/observability.ts`) writes only to
  the sinks the caller passes: memory, a JSON Lines callback, or a file sink
  under an artifact directory.
- The CLI and MCP server opt in through the environment; the MVP adds no
  telemetry flags to the CLI grammar:
  - `NUXT_SKILLS_LOG_FORMAT=json` writes JSON Lines logs to stderr;
  - `NUXT_SKILLS_OBSERVABILITY_DIR=<dir>` writes the log, metric and trace
    artifacts under that directory (section 9).
- With neither variable set there is no telemetry at all: nothing is written
  and nothing is sent.
- There is no exporter, no remote endpoint and no network code in the module.
  An OTLP exporter is a future opt-in integration and requires a new ADR.
- Invalid telemetry values disable telemetry instead of changing the command
  outcome: a broken sink or clock never fails the operation being observed.
- The CLI reports one `cli.command` span and one metric pair per dispatched
  command; the `mcp` command hands off and its telemetry is the MCP server's
  own request, tool and shutdown signals.

## 3. What is never collected

- Document text, query text, prompts or model output.
- File contents or full paths outside the project root.
- User names, hostnames, IP addresses or environment dumps.
- Tokens, keys, cookies or authorization headers.
- A stable device or user identifier.

Query text is not logged by default. A future `--log-query` mode would
record a salted hash or an explicitly acknowledged plaintext, never both; it
does not exist in this release line. The M4 wiring records no query text at
all.

## 4. Log schema

One JSON object per line, with this exact field order:

```json
{"ts":"2026-12-18T12:00:00.000Z","level":"info","event":"cli.command.completed","component":"cli.main","traceId":"0f1e2d3c4b5a69788796a5b4c3d2e1f0","spanId":"0123456789abcdef","parentSpanId":null,"attributes":{"command":"search","exitCode":0}}
```

Rules:

- `ts` is a UTC ISO-8601 timestamp with milliseconds; `level` is `debug`,
  `info`, `warn` or `error`; `component` names the emitting module.
- `event` is a dotted identifier that must belong to the frozen event
  catalog. The catalog owns the level, the component and the exact attribute
  names of each event.
- `traceId` is 32 lowercase hex, `spanId` and `parentSpanId` are 16 lowercase
  hex. A record emitted inside a span carries its context; outside a span the
  three identifiers are `null`. `parentSpanId` requires a `spanId`.
- `attributes` is a bounded record of typed values (string, finite number,
  boolean, null, arrays and plain objects up to the limits of section 8). Keys
  are sorted by UTF-16 code unit and restricted to `[A-Za-z][A-Za-z0-9_.-]*`.
- Attribute values pass the redaction layer (section 7) before the record is
  built. `validateLogRecord` rejects a record that still contains a
  secret-shaped value, an unknown event, an extra or missing field, or an
  attribute outside the event catalog.

Event catalog:

| Event | Level | Component | Attributes |
| --- | --- | --- | --- |
| `cli.command.started` | debug | `cli.main` | `command` |
| `cli.command.completed` | info | `cli.main` | `command`, `exitCode` |
| `cli.command.failed` | error | `cli.main` | `command`, `exitCode`, `errorCode` |
| `mcp.request.started` | debug | `mcp.server` | `method`, `tool` |
| `mcp.request.completed` | info | `mcp.server` | `method`, `tool` |
| `mcp.request.failed` | error | `mcp.server` | `method`, `errorCode` |
| `mcp.tool.completed` | info | `mcp.server` | `tool` |
| `mcp.tool.failed` | error | `mcp.server` | `tool`, `errorCode` |
| `mcp.server.shutdown` | info | `mcp.server` | `reason`, `exitCode` |

Every catalog attribute is present when the event is emitted; a value may be
`null`. The `method` attribute is a known MCP method or `unknown`; the `tool`
attribute is a registered tool name, `unknown` or `null` outside `tools/call`.

## 5. Metric catalog

Names are stable; values and thresholds are established by the M4 baseline.
Each record is one observation (`{name, type, unit, labels, value}`) and the
consumer aggregates counters and histograms.

| Metric | Type | Unit | Labels | Meaning |
| --- | --- | --- | --- | --- |
| `nss_query_total` | counter | requests | `command`, `status` | Queries served |
| `nss_query_duration_ms` | histogram | ms | `command` | Retrieval latency |
| `nss_index_build_duration_ms` | histogram | ms | `snapshot` | Index build time |
| `nss_snapshot_count` | gauge | snapshots | `state` | Installed snapshots |
| `nss_snapshot_bytes` | gauge | bytes | none | Snapshot store size |
| `nss_mcp_request_total` | counter | requests | `tool`, `status` | MCP requests |
| `nss_mcp_request_duration_ms` | histogram | ms | `tool` | MCP latency |
| `nss_error_total` | counter | errors | `code` | Errors by class |
| `nss_pack_truncated_total` | counter | results | none | Results cut by budget |

Label rules:

- The label set of a metric is exact: a missing or extra label is rejected.
- Values are at most 64 characters and follow a closed shape: `command`
  `^[a-z][a-z0-9-]{0,31}$`, `status` `ok` or `error`, `code`
  `^[A-Z][A-Z0-9_]{0,63}$`, `snapshot` 1–12 lowercase hex, `state` `verified`
  or `broken`, `tool` `^[a-z][a-z0-9_-]{0,63}$`.
- A label value redacted by section 7 is the literal `[REDACTED]`.
- Counter values are positive safe integers, histogram values are finite and
  non-negative, gauge values are finite.
- Cardinality: the module enforces name, shape and length; the CLI maps every
  command to its closed name (or `none`/`unknown`) and the MCP server maps
  every tool to a registered name (or `unknown`), so no user token can reach a
  label. No query text, file path, snapshot ID or user value is ever a label;
  the `snapshot` label is the short ID prefix (12 hex) at most.
- The MCP request metrics are recorded per `tools/call` request, the only
  requests that carry a tool; other requests are traced and logged. A failed
  request records `nss_error_total` with the stable code of its error data,
  or `MCP_ERROR` when the response carries none.

## 6. Span catalog

| Span | Parent | Attributes |
| --- | --- | --- |
| `cli.command` | none | `command`, `exitCode` |
| `core.session.load` | `cli.command` | `snapshotId` |
| `core.index.load` | `core.session.load` | `terms`, `postings` |
| `core.query` | `cli.command` | `queryLength`, `hitCount` |
| `core.rank` | `core.query` | `candidateCount`, `rankingVersion` |
| `core.pack` | `core.query` | `budget`, `selected` |
| `mcp.request` | none | `method`, `tool` |
| `mcp.tool` | `mcp.request` | `tool`, `status` |
| `snapshot.verify` | `cli.command` | `units`, `result` |

Rules:

- Attribute names are exact per span; an unknown attribute is rejected and
  every catalog attribute must be present when the span finishes (a value may
  be `null`).
- A root span (`cli.command`, `mcp.request`) starts only with no parent. A
  child starts only under an open span of its catalog parent. Concurrent MCP
  requests are separate roots, and a tool span names its request explicitly
  instead of relying on a stack.
- Identifiers: the trace ID is 32 lowercase hex and random per recorder (run);
  each span ID is 16 lowercase hex and unique within the trace.
- A span finishes once, after all of its children. Finishing it twice,
  finishing it with an open child, or setting attributes after it finished is
  an error.
- The span record is
  `{traceId, spanId, parentSpanId, name, startTime, endTime, durationMs, attributes}`
  with UTC ISO timestamps and `durationMs` rounded to three decimals and
  clamped at zero. Span attributes follow the same privacy rules as metrics.
  Trace IDs are random per run; they are not part of retrieval output.

## 7. Redaction

One layer is applied to log attributes, metric labels and span attributes,
recursively through nested values:

1. Key-based: a key whose name matches `SECRET_KEY_PATTERN` (a `token`,
   `secret`, `password`, `passwd`, API/access/private/session key,
   `credential(s)`, `cookie`, `authorization` or `auth` suffix) replaces its
   whole value with `[REDACTED]`.
2. Environment values: values of environment variables whose name matches
   `SECRET_ENV_NAME_PATTERN` (`TOKEN`, `SECRET`, `PASSWORD`, `API_KEY`,
   `ACCESS_KEY`, `AUTH`, `COOKIE` and the other credential words as a `_`
   component) are replaced wherever they appear. Values shorter than 8
   characters are ignored so ordinary text is not corrupted.
3. Credential shapes: bearer and basic authorization credentials, `key=value`
   pairs under secret-shaped keys, credentials embedded in a URL, GitHub,
   npm, GitLab and Slack-style tokens, `sk-` API keys, AWS access key IDs,
   Google API keys, JWTs and PEM private key blocks.

The marker is exactly `[REDACTED]`; redaction is idempotent. Snapshot IDs
(`sha256:<64 hex>`) are not secret and are never redacted.

## 8. Limits

| Limit | Value |
| --- | --- |
| Attribute key | 64 characters |
| Attribute string | 512 characters |
| Attributes per signal | 16 |
| Nesting below the top level | 4 containers |
| Items in one attribute array | 32 |
| Keys of one nested attribute object | 32 |
| Metric label value | 64 characters |
| Artifact run identifier | 64 characters |

A value over a limit is rejected whole, never truncated.

## 9. Artifacts

```text
reports/
├── logs/<run-id>.jsonl
├── metrics/<run-id>.json
├── traces/<run-id>.json
├── benchmarks/<date>-<commit>.json
└── coverage/
```

- `run-id` is a UTC timestamp plus process ID and appears only in the
  artifact filename. Artifact content excludes it, so two runs can be
  compared after removing the filename.
- Log lines are appended as they arrive. Metric and trace documents are
  canonical JSON written by `flush()`:
  `{"schemaVersion":1,"records":[...]}`.
- The directory is created on demand. `logs/`, `metrics/` and `traces/` are
  created `0700`; every entry must be owned by the invoking user and
  inaccessible to group and others, and each artifact is opened with
  `O_NOFOLLOW` and re-checked through its descriptor. A symbolic link planted
  at a directory or at a file name is refused, never followed, so it cannot
  redirect a log, metric or trace write. The artifact root itself is
  resolved (a symlinked root is allowed) but must be owned by the invoking
  user and must not be writable by group or others; a shared
  `reports/` directory is fine, a world-writable one is refused. Node has no
  `openat`, so a parent directory swapped between the check and the open is
  outside the guarantee; the private modes are what rule it out in practice.

## 10. Health and doctor

`nuxt-skills doctor` reports, read-only:

- Node version, major, whether it is supported and the `>=22` requirement;
- resolved configuration paths and their origins, plus the store, session
  and snapshot paths;
- store, session and pinned-snapshot state (installed, verified, error code,
  offending unit path);
- the derived in-memory index state (`ready`, `invalid` or `unavailable`);
  nothing is persisted in this build;
- documentation submodule presence and readability for both submodules,
  reported as warnings: public is expected in the main repository, internal
  is informational only;
- permissions of the config, session, store and session directory;
- one entry per problem with severity, message, exact remediation command and
  a `remediationExecutable` marker.

It reports; it does not repair. The report contains no timestamp, hostname,
platform, user, PID or uptime; resolved paths and permission modes are its
host-dependent values by contract (API.md §4.9).

## 11. SLO method (no invented numbers)

The M4 benchmark baseline exists (`benchmark/baseline.json`, TESTING.md §3)
and measures the hot paths of the core plus one MCP round-trip. It is a
regression baseline, not an SLO: no latency or availability objective is
asserted yet. The method, when one is set, is:

1. Measure on three clean runs on the target environment.
2. Derive p50/p95 for query latency and index build.
3. Set the first objective conservatively above p95.
4. Track error rate by class; integrity errors are always zero-tolerance.
5. Review after each minor release.

Until that objective is recorded, this document states the method, not a
target.

## 12. Testing observability

`packages/core/test/observability.test.mjs` covers:

- Schema validation of the three signals, including rejection of extra,
  missing or mistyped fields.
- Catalog conformance: metric names, types, units and label sets; span names
  and parents; frozen event names.
- Span hierarchy: wrong parent, root inside another span, open child,
  double finish and explicit concurrent parents.
- Redaction: a fake secret absent from logs, metrics and traces, including
  nested attributes, label values, secret-shaped keys and environment values.
- No network by default: `fetch` and TCP connect are canaried while every
  signal is produced, and the built module imports no network facility.
- Bounded sizes, sink file artifacts, deterministic ordering and rejection of
  invalid input.

## 13. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [TESTING.md](TESTING.md)
- [REQUIREMENTS.md](REQUIREMENTS.md) (`REQ-NF-010`, `REQ-NF-015`)