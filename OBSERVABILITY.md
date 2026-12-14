# Observability

Status: specified in M0, implemented in M4. The MVP is local-first: signals
are written to local artifacts, not sent to a vendor.

## 1. Five verbs

| Verb | Question | Signal |
| --- | --- | --- |
| Monitor | Is it alive and healthy? | Health summary, exit codes, error counters |
| Measure | How much, how fast, how often? | Counters, histograms, gauges |
| Trace | Where did the time go? | Spans with parent/child relationships |
| Observe | What actually happened in this run? | Structured logs and run artifacts |
| Test | Does the telemetry itself work? | Schema, redaction and determinism tests |

## 2. Local-first model

- CLI and MCP write logs to stderr as JSON Lines when `--log-format json` is
  set, and to a rotating file under `$NUXT_SKILLS_HOME/logs/` when enabled.
- Metrics and traces are written as JSON artifacts per run under
  `reports/` (ignored by git) when `--metrics-file` or `--trace-file` is set.
- No exporter, no remote endpoint, no telemetry by default.
- An OTLP exporter is a future opt-in integration and requires a new ADR.

## 3. What is never collected

- Document text, query text, prompts or model output.
- File contents or full paths outside the project root.
- User names, hostnames, IP addresses or environment dumps.
- Tokens, keys, cookies or authorization headers.
- A stable device or user identifier.

Query text is not logged by default. When debugging demands it,
`--log-query` records a salted hash or an explicitly acknowledged plaintext,
never both.

## 4. Log schema

```json
{
  "ts": "2026-01-01T00:00:00.000Z",
  "level": "info",
  "event": "query.completed",
  "component": "core.query",
  "snapshotId": "sha256:<64 hex>",
  "durationMs": 12,
  "hitCount": 5,
  "errorCode": null
}
```

Rules: fixed field names, `event` is a dotted identifier, `errorCode` only on
failures, no free-form message for machine-parsed fields. Logs may carry a
timestamp; retrieval output may not.

## 5. Metric catalog

Names are stable; values and thresholds are established by the M4 baseline.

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

Cardinality rules: no query text, file path, snapshot ID or user value in a
label. `snapshot` label is the short ID prefix (12 hex) at most.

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

Span attributes follow the same privacy rules as metrics. Trace IDs are
random per run; they are not part of retrieval output.

## 7. Artifacts

```text
reports/
├── logs/<run-id>.jsonl
├── metrics/<run-id>.json
├── traces/<run-id>.json
├── benchmarks/<date>-<commit>.json
└── coverage/
```

`run-id` is a timestamp plus process ID only in the artifact filename;
artifact *content* excludes them so two runs can be compared after removing
the filename.

## 8. Health and doctor

`nuxt-skills doctor` reports:

- Node version and platform;
- home, config and snapshot paths;
- pinned snapshot and whether it verifies;
- index presence and schema;
- submodule presence: public, internal (informational only);
- writable paths;
- counts: skills, references, sources.

It reports; it does not repair. Each unhealthy line includes the exact fix
command.

## 9. SLO method (no invented numbers)

1. Measure the M4 baseline on three clean runs.
2. Derive p50/p95 for query latency and index build.
3. Set the first objective conservatively above p95.
4. Track error rate by class; integrity errors are always zero-tolerance.
5. Review after each minor release.

Until the baseline exists, this document states the method, not a target.

## 10. Testing observability

- Log lines validate against the log schema.
- Metric names and label sets match the catalog; no forbidden label appears.
- Trace parent/child relationships match the span catalog.
- Redaction tests inject fake secrets and assert absence in logs, metrics and
  traces.
- Determinism: retrieval output contains no trace ID, timestamp or metric.
- Failure paths emit exactly one error event with the mapped exit code.

## 11. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [TESTING.md](TESTING.md)
- [REQUIREMENTS.md](REQUIREMENTS.md) (`REQ-NF-010`, `REQ-NF-015`)