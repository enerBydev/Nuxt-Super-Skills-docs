# API

Status: **planned**. This document is the M0 contract proposal for the CLI
and MCP surfaces. It is not implemented yet. When M2 and M3 land, this file
is updated with verified behavior and the status line changes.

## 1. Conventions

- Binary: `nuxt-skills`.
- MCP server name: `nuxt-skills`.
- Output is UTF-8. Human output goes to stdout; diagnostics and logs go to
  stderr.
- `--json` emits one JSON document with a stable schema and no timestamps,
  absolute paths or host-specific values.
- Global options: `--home <dir>`, `--config <path>`, `--snapshot <id>`,
  `--json`, `--quiet`, `--no-color`, `--help`, `--version`.
- Configuration precedence: command line, environment
  (`NUXT_SKILLS_HOME`, `NUXT_SKILLS_SNAPSHOT`), project
  `nuxt-skills.toml`, user config, defaults.
- No command in this document needs the network in the offline profile.

## 2. Exit codes

| Code | Name | Meaning |
| --- | --- | --- |
| 0 | `OK` | Success |
| 1 | `INTERNAL` | Unexpected internal error; no partial write |
| 2 | `USAGE` | Invalid arguments, query too long, invalid config |
| 3 | `NOT_FOUND` | Unknown document, chunk, source or snapshot |
| 4 | `INTEGRITY` | Hash mismatch, unresolved provenance, tampered snapshot |
| 5 | `UNAVAILABLE` | Snapshot or content not installed; offline resource missing |
| 6 | `PROTOCOL` | Invalid MCP/JSON-RPC request or unsupported protocol version |

Exit code 1 never hides a known class: errors are mapped to the most specific
code. Messages are actionable and never print a stack trace unless
`NUXT_SKILLS_DEBUG=1`.

## 3. JSON envelope

Success:

```json
{
  "schemaVersion": "1",
  "command": "search",
  "ok": true,
  "snapshotId": "sha256:<64 hex>",
  "data": {}
}
```

Error:

```json
{
  "schemaVersion": "1",
  "command": "search",
  "ok": false,
  "error": {
    "code": "SNAPSHOT_NOT_FOUND",
    "message": "No snapshot is installed. Run: nuxt-skills update --bundle <path>",
    "exitCode": 5
  }
}
```

`data` and `error` are mutually exclusive. `schemaVersion` changes only on a
breaking shape change. Field order is fixed by the serializer and covered by
contract tests.

## 4. CLI commands

### 4.1 `init`

```text
nuxt-skills init [--snapshot <id>] [--force] [--json]
```

Writes `nuxt-skills.toml` and a session pin in the project. Refuses to
overwrite an existing config without `--force`. Prints the resolved paths.

### 4.2 `list`

```text
nuxt-skills list [--kind skill|source|snapshot] [--json]
```

Lists installed skills, sources or snapshots from the pinned snapshot. Sorted
lexicographically by ID.

### 4.3 `search`

```text
nuxt-skills search <query> [--limit <n>] [--max-tokens <n>]
                          [--skill <name>] [--source <id>] [--json]
```

Returns ranked chunks with score (six decimals), document ID, chunk ID,
source IDs and a snippet. `--max-tokens` additionally packs the result.
Limits: query 512 code points, `--limit` 1–50 (default 10),
`--max-tokens` 64–32000.

### 4.4 `get`

```text
nuxt-skills get <document-or-chunk-id> [--max-tokens <n>] [--json]
```

Returns a full document or a chunk. IDs are those returned by `search` and
`list`. Never returns content from a snapshot other than the session's pin.

### 4.5 `source`

```text
nuxt-skills source <source-id> [--json]
```

Returns the provenance record: title, URL, version, commit, licence,
retrieval date and content hash, plus the units derived from it.

### 4.6 `snapshot`

```text
nuxt-skills snapshot list [--json]
nuxt-skills snapshot show <id> [--json]
nuxt-skills snapshot verify <id> [--json]
nuxt-skills snapshot activate <id> [--json]
```

`verify` recomputes hashes and exits 4 on mismatch. `activate` writes a new
session pin atomically and never edits an existing snapshot.

### 4.7 `update`

```text
nuxt-skills update [--bundle <path>] [--activate] [--json]
```

Installs a verified snapshot from a local bundle or the installed package.
Without `--activate`, the current session keeps its pin. With `--activate`, a
new session file is written after verification. Rollback is
`snapshot activate <previous-id>`.

### 4.8 `verify`

```text
nuxt-skills verify [--all] [--json]
```

Verifies the pinned snapshot, or every installed snapshot with `--all`.
Exit 4 on the first integrity failure, with all failing paths listed.

### 4.9 `doctor`

```text
nuxt-skills doctor [--json]
```

Reports Node version, config paths, snapshot store, pinned snapshot,
submodule presence (public/private), index availability and writable paths.
It never repairs automatically; it prints the exact command to run.

### 4.10 `adapter`

```text
nuxt-skills adapter detect [--json]
nuxt-skills adapter plan <host> [--json]
nuxt-skills adapter install <host> [--dry-run] [--force] [--json]
nuxt-skills adapter uninstall <host> [--json]
```

Detects a host without writing, prints the planned paths and diffs, then
merges skills, instruction blocks and MCP configuration idempotently. An
unmanaged collision is refused unless `--force` is explicit. Uninstall
restores the recorded original content.

### 4.11 `mcp`

```text
nuxt-skills mcp [--read-only]
```

Starts the MCP server over stdio. `--read-only` is the only mode in the MVP
and is the default; the flag exists so future modes cannot silently change
behavior.

## 5. MCP server

### 5.1 Transport and lifecycle

- stdio, JSON-RPC 2.0, newline-delimited messages as required by MCP.
- `initialize` negotiates the protocol version and declares server info
  (`name: nuxt-skills`, version from the package).
- Capabilities: tools and resources. No prompts, no sampling, no elicitation,
  no logging capability beyond stderr.
- The server pins the session snapshot at startup. It never updates it while
  running.

### 5.2 Tools

| Tool | Input | Output | Read-only |
| --- | --- | --- | --- |
| `search_docs` | `query` (string, required), `limit` (1–50), `maxTokens` (64–32000), `skill`, `source` | Ranked hits with provenance | Yes |
| `get_doc` | `id` (string, required), `maxTokens` | Document or chunk text with provenance | Yes |
| `list_skills` | none | Skill names, descriptions and document IDs | Yes |
| `list_sources` | none | Source IDs, titles, versions and licences | Yes |
| `get_source` | `sourceId` (string, required) | Full provenance record and derived units | Yes |
| `snapshot_info` | none | Snapshot ID, schema version, source count, unit count | Yes |

All tools return a structured content block plus a text summary. Errors use
the MCP error shape with a stable `code` and never include a stack trace.

### 5.3 Resources

| URI | Content |
| --- | --- |
| `nuxt-skills://skills/{name}` | Skill document with frontmatter |
| `nuxt-skills://references/{path}` | Reference document |
| `nuxt-skills://sources/{id}` | Provenance record |
| `nuxt-skills://snapshots/{id}` | Snapshot manifest (read-only) |

Resource contents include MIME type, size and a provenance header. Paths are
validated against the snapshot manifest; traversal is rejected.

### 5.4 Limits

| Limit | Value | Error |
| --- | --- | --- |
| Query length | 512 code points | `QUERY_TOO_LONG` |
| Results per request | 50 | `LIMIT_EXCEEDED` |
| Resource bytes | 256 KiB | `RESOURCE_TOO_LARGE` |
| Request bytes | 1 MiB | `REQUEST_TOO_LARGE` |
| Concurrent requests | 4 | `BUSY` |
| Request timeout | 5 s | `TIMEOUT` |

Limits are constants in one module, tested, and may only change with a documented compatibility note.

## 6. Determinism of API output

- JSON fields in fixed order; no timestamps, hostnames, absolute paths or
  process IDs.
- Scores rounded to six decimals before sorting and serialization.
- Ordering: score descending, source priority descending, document ID
  ascending, chunk ordinal ascending.
- Snippets are computed from the snapshot text by fixed character windows,
  not by locale-aware word segmentation.
- `search` and `get` results include `snapshotId` and `rankingVersion`;
  identical inputs must produce identical output.

## 7. Versioning

- CLI output schema, MCP tool schemas and resource URIs follow SemVer.
- Adding an optional field is minor; removing or renaming is major with a
  migration note.
- Snapshot schema versions are independent from package versions and are
  recorded in every manifest.

## 8. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [REQUIREMENTS.md](REQUIREMENTS.md) (`REQ-F-003`, `REQ-F-004`, `REQ-F-011`, `REQ-F-013`, `REQ-F-017`)
- [TESTING.md](TESTING.md)
- [ADR-0002](adr/0002-shared-ts-core-for-cli-and-mcp.md), [ADR-0005](adr/0005-read-only-mcp-mvp.md)