# API

Status: **mixed**. The `@nuxt-skills/core` content model (section 8), the
source registry and lockfile (section 9), the immutable snapshot store
(section 10), configuration and session pinning (section 11), the tokenizer
and inverted index (section 12), query parsing and BM25 ranking (section 13),
token-budget packing (section 14) and provenance resolution and citations
(section 15) are implemented and tested. The CLI global surface (argument
parsing, help, version, JSON envelope and exit codes, section 4.0) and its M2
commands (sections 4.1–4.9) and the `adapter` command (section 4.10) are
implemented and tested, as is the MCP server (sections 4.11 and 5). Every
command in section 4 is now implemented; the MCP tools and resources
(sections 5.2–5.3) are documented by the frozen contract of
`packages/mcp/contracts/v1/`. The local observability module (structured
logs, metrics, spans, redaction and local sinks) is implemented and
documented in [OBSERVABILITY.md](OBSERVABILITY.md); its exports are the
`observability` group of section 16.2.

## 1. Conventions

- Binary: `nuxt-skills`.
- MCP server name: `nuxt-skills`.
- Output is UTF-8. Human output goes to stdout; diagnostics and logs go to
  stderr.
- `--json` emits one JSON document with a stable schema and no timestamps,
  absolute paths or host-specific values. The documented exceptions report
  the resolved paths they read or wrote: `init` (§4.1), `adapter` (§4.10),
  `snapshot activate` (§4.6), `update --activate` (§4.7) and `doctor` (§4.9).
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

The provenance core resolves an unknown source ID to code 4 (`INTEGRITY`),
not 3 (`NOT_FOUND`): an answer that cannot be attributed is invalid. The
generic table keeps 3 for a plain lookup miss; the CLI `source` command's
final mapping is decided with the CLI (section 15.5).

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
contract tests: `packages/cli/contracts/v1/envelope.schema.json` is the
checked-in JSON Schema for the envelope and every command data shape, and
§7 documents how it changes.

## 4. CLI commands

### 4.0 CLI skeleton (M2-001, implemented)

`@nuxt-skills/cli` builds the `nuxt-skills` binary from
`packages/cli/src/main.ts`. M2-001 built the global surface:
`--help`, `--version`, argument validation, the JSON envelope and the exit
code mapping. M2-002 adds `init` (§4.1), M2-003 the snapshot read commands
`list`, `search` and `get` (§4.2–4.4), M2-004 `source` and `snapshot`
(§4.5–4.6), M2-005 `update` (§4.7) and M2-006 `verify` and `doctor`
(§4.8–4.9). M3-001 implements `mcp` (§4.11) and M3-007 implements `adapter`
(§4.10), so every command in this section is implemented.

The release artifact of the CLI is `@nuxt-skills/cli` (MIT, with
`publishConfig.access` set to `public`). Until `v0.1.0` is published it is
installed from tarballs built in the repository. It ships the compiled `dist/`
JavaScript and declarations (no source maps), `README.md`, `LICENSE` and
`package.json`. The `contracts/v1/` documents are
consumed by the test suite, not by the runtime, so they are not shipped.
The `nuxt-skills` bin is `./dist/main.js` with the `#!/usr/bin/env node`
shebang; the exports map declares `.` (types and import) and
`./package.json`; `engines.node` is `>=22`; and its runtime dependencies are
the matching workspace packages `@nuxt-skills/adapters`,
`@nuxt-skills/core` and `@nuxt-skills/mcp` (no external production
dependency). `packages/cli/test/packaging.test.mjs` enforces the tarball
contract and installs it into a temporary prefix.

Grammar:

- Long options only, one per token; a value is the next token
  (`--home <dir>`), never `--home=<dir>`.
- `--` ends option parsing; every later token is positional.
- A value-taking option (`--home`, `--config`, `--snapshot`) may appear once;
  repeats are `USAGE_DUPLICATE_OPTION`. Flags may repeat.
- Command-scoped options are declared by their command: `--force` for
  `init` and `adapter install`, `--all` for `snapshot` and `verify`,
  `--bundle`/`--activate` for `update`, `--read-only` for `mcp`,
  `--host`/`--dry-run` for `adapter`, `--kind` for `list`, and
  `--limit`/`--max-tokens`/`--skill`/`--source` for `search` (anywhere in
  the argument list); each is `USAGE_OPTION_NOT_ALLOWED` for any other
  command or with no command.
- A value may not start with `-` unless it is exactly `-`. There is no
  `--name=value` form and `--` cannot rescue an option value (`--home -- -x`
  is a missing value), so pass a path that does not start with a dash (for
  example `./-x`).
- Unknown options, missing values and empty values are usage errors; short
  options are not part of the grammar.
- An empty positional token never becomes the command name: `nuxt-skills ''`,
  `nuxt-skills -- ''` and `nuxt-skills '' --json` are
  `USAGE_COMMAND_REQUIRED` (exit 2), and their envelope names the command
  `nuxt-skills`.
- Bounds: at most 256 argv entries, 4096 UTF-16 code units per argument, 64
  positional arguments and 64 code units for the command name. Exceeding a
  bound is `USAGE_INPUT_TOO_LONG` (or `USAGE_COMMAND_TOO_LONG`) without
  echoing the value.
- Precedence: argument errors > `--help` > `--version` > command dispatch.
  `--help` wins over `--version`.

Rendering:

- `--help` and `--version` print human text to stdout and exit 0. With
  `--json` they print a success envelope (`command` is `help` or `version`)
  instead.
- Human errors go to stderr with the usage block; JSON errors go to stdout as
  one envelope and leave stderr empty. `--quiet` never suppresses an error,
  the usage block or an explicitly requested help/version; it does suppress
  the human success summary of a command. `--no-color` is accepted; no
  command emits ANSI color yet.
- `--json` is honored for an error even when it appears after the failing
  token, except when it was consumed as an option value or placed after `--`.
- A stdout/stderr write failure (closed pipe, full device) exits 1
  (`INTERNAL`) without a stack trace; with `NUXT_SKILLS_DEBUG=1` the error is
  written synchronously to stderr under a re-entrancy guard, so a broken
  stderr cannot loop and the debug detail is simply lost when stderr is
  unusable. `EPIPE` is not a signal-based exit and never uses a code outside
  section 2.

Envelope schema version 1 is defined in section 3 and frozen per command in
`packages/cli/contracts/v1/envelope.schema.json`. `data` and `error` are
mutually exclusive; success envelopes carry `data` (and an optional
`snapshotId` matching `sha256:<64 lowercase hex>`), error envelopes carry
`error.code`, `error.message` and `error.exitCode`. The CLI owns the
envelope schema, so it sanitizes and bounds `error.message` whatever its
origin: C0/C1 controls, bidi overrides and line separators become `?`, and
`error.message` is kept within `MAX_ERROR_MESSAGE_LENGTH` (512 UTF-16 code
units, exported by `@nuxt-skills/cli`): whatever does not fit is cut and
marked with a trailing `…`. A core error carrying a long snapshot path is
therefore truncated by the CLI, never forwarded unbounded; `error.code` is
preserved exactly. Field order is fixed:
`schemaVersion, command, ok, snapshotId?, data` and
`schemaVersion, command, ok, error{code, message, exitCode}`. The envelope
never contains a timestamp, an absolute path or a host value, except for the
resolved paths reported by contract: `init` (§4.1), `adapter` (§4.10),
`snapshot activate` (§4.6), `update --activate` (§4.7) and `doctor` (§4.9).
`command` is the routed command sanitized for terminal display (C0/C1 controls, line
separators and bidi overrides replaced by `?`, length bounded) or
`nuxt-skills` when none was reached; the human error line uses the same
sanitized token.

Exit mapping: `UsageError` → 2, `NotFoundError` → 3, `IntegrityError` → 4,
`UnavailableError` → 5, `ProtocolError` → 6, `InternalError` → 1 and any
unexpected thrown value → 1. Only codes declared in section 2 can be
returned. Classes 0–5 are emitted by the CLI today: 0 success, 2 usage
errors, 3 unknown IDs, 4 integrity failures and 5 missing resources. Code 6
is declared for MCP/JSON-RPC protocol errors, but the MCP server reports them
in-band as JSON-RPC error responses and the CLI exits 0 or 1 (§4.11); no CLI
command throws `ProtocolError`, so 6 is reserved and not currently emitted.
The total mapping is unit-tested, and the frozen contract suite executes
every reachable class and records 6 as unreachable with its reason.

Limitations: `--home`, `--config` and `--snapshot` are honored by every
command that resolves configuration or a snapshot (for `verify --all` the pin
is ignored); `--quiet` suppresses the human success summary, never an error
or an explicitly requested help/version; `--no-color` has no observable
effect beyond acceptance because no command emits color; there is no shell
completion and no interactive mode. npm links a workspace bin only when its target exists at
install time, so after a fresh `npm ci` the guaranteed invocation is
`node packages/cli/dist/main.js` (or
`npm exec -w @nuxt-skills/cli -- nuxt-skills`); the `.bin` link appears when
`dist/main.js` already existed during installation. The import-policy test is
lexical: it rejects external literal specifiers and any `import()`/`require()`
whose first argument is not a string literal, but it cannot evaluate a
specifier assembled before the call.

### 4.1 `init` (M2-002, implemented)

```text
nuxt-skills init [--snapshot <id>] [--bundle <path>] [--force] [--json]
```

Creates `nuxt-skills.toml` in the project root (or at `--config <path>`,
which must already exist) and activates `.nuxt-skills/session.json` pinned to
`--snapshot`, else the configured snapshot. When neither is set, it installs
the bundled content first: the verified snapshot shipped by the installed
`@nuxt-skills/content` package (a CLI dependency) or the directory named by
`--bundle`. `NUXT_SKILLS_CONTENT_DIR` overrides the bundled directory; an
empty value disables it. It never downloads: every bundle is local and
verified offline.

Selection and verification:

- Snapshot: `--snapshot` > `NUXT_SKILLS_SNAPSHOT` > project config > user
  config > the bundled content (or `--bundle`). With none available, exit 2
  (`USAGE_SNAPSHOT_REQUIRED`). A value that is not
  `sha256:<64 lowercase hex>` is exit 2 (`CONFIG_INVALID_VALUE`).
- An explicit `--bundle` is installed even when a pin exists; a verified
  bundle ID that disagrees with `--snapshot` or the configured pin is exit 2
  (`USAGE_SNAPSHOT_CONFLICT`) before anything is written. A bundle path that
  does not exist is exit 3 (`NOT_FOUND_BUNDLE`); a non-directory is exit 2
  (`USAGE_BUNDLE_INVALID`).
- The snapshot is fully verified (`verifySnapshot`, through
  `createSession`) before the first write. A missing store or snapshot is
  exit 5 (`SESSION_SNAPSHOT_UNAVAILABLE`); a corrupt snapshot is exit 4
  (`SESSION_SNAPSHOT_INVALID`). Neither the config nor the session is
  written in those cases.

Existing state and `--force`:

- An existing configuration file or session is exit 2
  (`USAGE_INIT_ALREADY_CONFIGURED`) without `--force`; both files keep
  their exact bytes and mtime.
- Managed content is exactly the `snapshot` assignment. On `--force` the
  first `snapshot` line is replaced in place by `snapshot = "<id>"` (same
  leading space, line terminator and trailing comment), additional
  `snapshot` lines are removed, and one canonical line is appended when
  none exists. Every other byte is preserved: comments, blank lines,
  unmanaged keys such as `store`, key order, a leading BOM and CRLF/CR line
  endings.
- The pre-merge document must already be valid in the core TOML subset. An
  unknown field, duplicate key or unsupported syntax is exit 2 and the file
  is left byte-identical: content is never destroyed to make the merge
  succeed. The merged document is re-validated before writing.
- The session is re-activated atomically unless the existing session already
  pins the same verified snapshot under the same `configHash`; then both
  files are left untouched. Re-running `init --force` with the same pin is
  therefore idempotent (byte-identical files), while a pin that differs or
  is corrupt is replaced by `activateSession`. The previous pin remains the
  rollback through `snapshot activate` (§4.6).
- If activation fails after the config was written, the config is restored
  to its previous bytes (or removed when it was created).

Output:

- Human summary on stdout (config path and action, session path and action,
  snapshot ID); `--quiet` suppresses it.
- `--json` emits one schema-version-1 success envelope: `command` is
  `init`, the envelope `snapshotId` is the pin, and `data` has exactly
  `configFile`, `sessionFile`, `home`, `snapshotStore`, `snapshotId`,
  `configAction` (`created` | `updated` | `unchanged`) and
  `sessionAction` (`created` | `replaced` | `unchanged`), in that
  order. Paths are absolute and POSIX-normalized.
- Exit codes: 0 success; 2 invalid arguments or configuration, existing state
  without `--force`, no snapshot, a conflicting pin or a non-directory
  `--bundle`; 3 a `--bundle` path that does not exist; 4 corrupt snapshot,
  bundle or session integrity failure; 5 snapshot or store not installed;
  1 unexpected write failure.

### 4.2 `list` (M2-003, implemented)

```text
nuxt-skills list [--kind skill|source|document|snapshot] [--json]
```

Lists what the session-pinned snapshot contains. It takes no positional
argument. `--kind` is command-scoped (only `list` accepts it), may appear
once and defaults to `skill`.

| `--kind` | Items, sorted by `id` in UTF-16 code-unit order |
| --- | --- |
| `skill` | Authored skill document: `{ id, name, role, sourceIds, licence }` |
| `source` | Pinned upstream source: `{ id, url, version, commit, licence, retrievedAt, contentSha256, units }` |
| `document` | Retrievable text unit: `{ id, kind, skill, sourceIds, licence }` |
| `snapshot` | Exactly the pinned snapshot: one `{ id, unitCount, sourceCount, byteCount }` |

- Document IDs are corpus-relative POSIX paths: `skills/<name>/SKILL.md`,
  `references/<domain>/<topic>.md` and `sources/content/<source>/...`. The
  snapshot's internal `content/` prefix is not shown.
- `--kind document` lists every text unit of the snapshot. Registry and
  lockfile units are plumbing, and binary units are not retrievable text:
  neither is listed as a document. `units` in a source item counts every
  locked unit of that source, binary files included.
- Only the pinned snapshot is read. A missing session or snapshot is exit 5
  and a corrupt session or snapshot is exit 4. `--snapshot <id>` must agree
  with the session pin (`SESSION_SNAPSHOT_MISMATCH`, exit 4): the command
  never switches to another snapshot.
- A symlinked entry under the pinned snapshot directory is refused as
  `SESSION_SYMLINK_NOT_ALLOWED` (exit 4) and the message names
  `.nuxt-skills/session.json`, not the store entry: the pin is what cannot be
  trusted (see §11.8).
- Human output is one line per item in the same order as the JSON array;
  `--json` emits one schema-version-1 success envelope with
  `command: "list"`, `snapshotId` and `data: { kind, items }`.
- Exit codes: 0 success; 2 unknown `--kind`, positional arguments or option
  errors; 4 corrupt session/snapshot or pin mismatch; 5 missing session or
  snapshot.

### 4.3 `search` (M2-003, implemented)

```text
nuxt-skills search <query...> [--limit <n>] [--max-tokens <n>]
                          [--skill <name>] [--source <id>] [--json]
```

Every positional token after `search` is joined with one space to form the
query, so quoting is optional. The query grammar is section 13.2: 512 code
points, `skill:`/`source:` filters, no phrases, negation or wildcards. At
least one positional is required (`USAGE_QUERY_REQUIRED`), but an empty or
whitespace-only query is valid and returns a deterministic empty list.

Options, all command-scoped and accepted at most once:

| Option | Range | Default | Meaning |
| --- | --- | --- | --- |
| `--limit <n>` | integer 1–50 | 10 | Maximum ranked hits |
| `--max-tokens <n>` | integer 64–32000 | none (no packing) | Pack the limited hits into this token budget |
| `--skill <name>` | 1–512 printable characters | none | Only documents owned by this skill |
| `--source <id>` | 1–512 printable characters | none | Only documents attributed to this source |

Filters are ANDed with each other and with the query's `skill:`/`source:`
filters. They are applied before scoring, ranking and `--limit`, so a filter
can only remove results and never reorders the survivors; collection
statistics always come from the complete index (section 13.6). A filter that
matches nothing returns an empty list, not an error.

The `source:` query filter and the `--source` flag have identical exact
semantics: a document matches only when it cites every required source, so a
multi-source document matches each of its sources and two different required
sources are an AND that usually matches nothing. Because the ranking layer
carries one source label per document, the CLI resolves the source dimension
itself (documents that do not cite every required source are excluded before
scoring and limiting, and the survivors are labelled for the core filter).
The displayed `source` is always the document's first sorted source ID.

The command builds the index from every pinned text document (one chunk per
document, ordinal 0, whole stored text, until the core exposes heading-aware
chunking), runs the core BM25 ranking (section 13) and, with `--max-tokens`,
the core packer (section 14) over the limited hits. Packing never truncates:
a document that does not fit is skipped and reported.

`--json` data is
`{ query, filters: { skill, source }, rankingVersion, totalHits, limit, hits, pack }`.
`totalHits` is the count after filters and before `--limit`; each hit is
`{ chunkId, documentId, ordinal, score, skill, source, sourcePriority, sourceIds, licence }`;
`pack` is `null` without `--max-tokens`, else the core pack result
(`packVersion, maxTokens, usedTokens, remainingTokens, totalHits, packedCount, reason, packed, skipped`)
where its `totalHits` is the number of limited hits offered to the packer.
Scores are the core's rounded numbers; the human output prints six decimals.
The human output is a header (`query`, `ranking ... total ... limit`), one
line per hit and, when packed, the pack summary plus the text of every packed
chunk.

Snippets are not implemented: the core exposes no snippet API, so a hit
carries IDs and provenance and `get <chunk-id>` returns the complete text.

Exit codes: 0 success (including empty results); 2 invalid query or option
(`USAGE_INVALID_LIMIT`, `USAGE_INVALID_MAX_TOKENS`, `USAGE_INVALID_FILTER`
and the query codes of section 13.3); 4 corrupt session/snapshot or pin
mismatch; 5 missing session or snapshot.

### 4.4 `get` (M2-003, implemented)

```text
nuxt-skills get <document-or-chunk-id> [--json]
```

Returns one document or chunk of the pinned snapshot.

ID grammar: `<document-id>` or `<document-id>#<ordinal>`.

- `<document-id>` is a corpus-relative POSIX path as emitted by
  `list --kind document`: 1–512 characters, ASCII segments
  `[A-Za-z0-9][A-Za-z0-9._-]*` (one leading dot allowed), no empty, `.` or
  `..` segment, no backslash, drive letter or control character.
- `<ordinal>` is canonical decimal (`0` or a non-zero digit followed by
  digits) and at most a safe integer. Until the core exposes heading-aware
  chunking every document has exactly one chunk, ordinal `0`.
- The whole ID is at most 529 characters. An empty document part, `#`,
  `#00`, `#1#2` and `#-1` are `USAGE_GET_ID_INVALID` (exit 2).
- The chunk ID appends `#0` to the document ID, so a document ID longer
  than 510 characters exceeds the core index chunk-ID limit (512) and
  `search` cannot index it; `get` still retrieves it by document ID.

Output:

- `--json` data:
  `{ id, documentId, chunkId, ordinal, kind, sourceIds, licence, citations, contentSha256, content }`.
  `id` echoes the validated argument, `chunkId` and `ordinal` are `null` for a
  document request, `citations` is the canonical section 15 citation of each
  source ID in source ID order, `contentSha256` is the manifest hash of the
  exact stored bytes and `content` is the complete stored UTF-8 text.
- Human output: the document ID (and chunk ID), kind, licence, one
  `citation:` line per source, the content hash, a `---` separator and the
  unmodified content.
- Exit codes: 0 success; 2 malformed ID or arguments; 3 unknown document or
  chunk (the message carries the offending ID, abbreviated with `…` when it
  is longer than 80 code points); 4 corrupt session/snapshot, pin mismatch,
  missing or blocked licence, or a provenance failure; 5 missing session or
  snapshot.
- Every echoed ID is sanitized and abbreviated (80 code points) before it
  reaches a message, and the envelope constructor independently bounds any
  message to 512 UTF-16 code units (section 4.0), so neither a long valid ID
  nor a long core-originated path can push the JSON envelope past its schema
  limit.
- `--max-tokens` is not accepted: `get` never truncates content. Use
  `search --max-tokens` for a budgeted context and then `get` the packed
  chunk IDs.

No returned unit may come from another snapshot: the session pin is resolved
and the snapshot is fully verified against it before any unit is read, and
every read rechecks the unit hash and size.

### 4.5 `source` (M2-004, implemented)

```text
nuxt-skills source <source-id> [--json]
```

Returns the canonical provenance record of one source and the units derived
from it in the session-pinned snapshot.

- `<source-id>` is a lowercase slug of at most 64 characters
  (`PROVENANCE_LIMITS.maxIdLength`); anything else is exit 2
  (`USAGE_SOURCE_ID_INVALID`).
- The record is resolved by `resolveSource` from the snapshot's own registry
  and its manifest source pins (section 15): `id`, `title`, `url`,
  `version`, `commit`, `licence`, `retrievedAt` and `contentSha256`.
- `units` lists every manifest unit whose `sourceIds` contains the source,
  sorted by snapshot path, with `path`, `kind`, `bytes`, `sha256` and
  `text`. It therefore includes authored skill/reference units that declare
  the source and binary units; `list --kind source` counts only upstream
  `source` units.
- An unknown but well-formed ID is exit 3 (`NOT_FOUND_SOURCE`) with the
  offending ID in the message. The core maps an unknown provenance source to
  exit 4; the CLI re-maps that single code to the API section 2 "unknown
  source" class. A declared source without a pin is exit 4.
- It requires a valid session pin (exit 5 without one) and a fully verified
  snapshot (exit 4 when corrupt). The envelope carries `snapshotId`.

JSON `data`:

```json
{
  "provenance": {
    "id": "nuxt-docs",
    "title": "Nuxt documentation",
    "url": "https://nuxt.com/docs",
    "version": "4.2.0",
    "commit": null,
    "licence": "CC-BY-4.0",
    "retrievedAt": "2026-12-01",
    "contentSha256": "<64 hex>"
  },
  "citation": "nuxt-skills-source-v1 | id=nuxt-docs | ...",
  "units": [
    { "path": "sources/content/nuxt-docs/docs/routing.md", "kind": "source", "bytes": 99, "sha256": "<64 hex>", "text": true }
  ]
}
```

Human output prints one labelled line per record field, the citation and one
line per unit; it never contains a host path.

### 4.6 `snapshot` (M2-004, implemented)

```text
nuxt-skills snapshot list [--json]
nuxt-skills snapshot show <id> [--json]
nuxt-skills snapshot verify [<id>|--all] [--json]
nuxt-skills snapshot activate <id> [--json]
```

- `list` reads the snapshot store and verifies every installed snapshot. It
  prints one entry per snapshot in snapshot-ID order with `status`
  `verified` or `broken` and the stable core `errorCode` when broken. A
  broken entry does not abort the list; an invalid store entry is exit 5. An
  empty store prints `no snapshots installed` and exits 0.
- `show <id>` reads the manifest and prints `sourceCount`, `unitCount` and
  `byteCount` (the sum of the manifest unit bytes). A well-formed but
  missing ID is exit 3; a manifest whose recomputed identity is not `<id>`,
  or that cannot be parsed, is exit 4; a malformed ID is exit 2.
- `verify` fully verifies the given snapshot, every installed snapshot with
  `--all`, or the session-pinned snapshot when neither is given. An altered
  snapshot is exit 4 with the offending unit path in a bounded message; with
  `--all` every snapshot is checked and the message reports each failure. A
  well-formed but missing explicit ID is exit 3; the pinned form without a
  session is exit 5; `--all` together with an ID is exit 2.
- `activate <id>` fully verifies the target and only then atomically replaces
  `.nuxt-skills/session.json` (exclusive temporary file, fsync, rename and
  directory fsync). A missing target is exit 5, an invalid one exit 4, and the
  previous session file is left byte-identical on every failure. It never
  writes to a snapshot and never rewrites `nuxt-skills.toml`: because
  `loadSession` refuses a config pin that disagrees with the session, a
  project config that pins another ID must be updated separately
  (`init --force`) after activation. A running process keeps the pin it
  already loaded. Activating the previous ID is the rollback. A global
  `--snapshot` override that disagrees with the ID to activate is exit 2
  (`USAGE_SNAPSHOT_CONFLICT`); an equal one is accepted.

`snapshot` envelopes use `command: "snapshot"`; `data.action` names the
subcommand. `show`, `verify` of one ID and `activate` also set the envelope
`snapshotId`; `list` and `verify --all` do not.

| `data.action` | `data` shape |
| --- | --- |
| `list` | `{ action, snapshots: [{ id, status, errorCode }] }` |
| `show` | `{ action, snapshot: { id, sourceCount, unitCount, byteCount } }` |
| `verify` | `{ action, verified, failed, snapshots: [{ id, ok, errorCode, unitPath }] }` |
| `activate` | `{ action, snapshotId, previousSnapshotId, sessionFile }` |

### 4.7 `update` (M2-005, implemented)

```text
nuxt-skills update [--bundle <path>] [--activate] [--json]
```

Installs one snapshot from a local bundle directory. Without `--bundle` it
installs the bundle shipped by the installed `@nuxt-skills/content` package
(or `NUXT_SKILLS_CONTENT_DIR` when set), so the command works offline from a
plain `npm install`; `USAGE_BUNDLE_REQUIRED` (exit 2) remains only when
neither is available. `--activate` pins the installed snapshot in the
project session; without it the current session keeps its pin.

Bundle format: a bundle is exactly one snapshot directory tree, the same
layout the store publishes:

```text
<bundle>/
├── manifest.json          canonical JSON; the snapshot identity
├── meta.json              optional canonical operational metadata
├── content/...            skill and reference units
└── sources/
    ├── registry.toml
    ├── registry.lock.json
    └── content/...        locked source units
```

The bundle is untrusted and is validated with the same rules as an installed
snapshot (§10): the manifest is strict, canonical and schema-checked and its
ID is recomputed; the tree must have exactly the listed entries (no extra or
missing file or directory, no empty directories); no entry below the bundle
root may be a symlink or a special file; every path is POSIX-relative and
confined (no traversal, absolute path, drive letter, backslash, NUL or control
character); the manifest is at most 8 MiB, each unit at most 16 MiB, with at
most 4096 units, 128 sources and 8208 walked entries; every unit's byte
length, SHA-256 and text flag are checked; the registry and lockfile are
parsed, the locked content and aggregate are verified, the manifest source
pins must equal the registry+lockfile projection and the `content/` corpus is
matched unit by unit. The bundle root itself is resolved like any root (a
symlinked root path is followed); nothing below it is. An optional
`meta.json` must be canonical JSON with exactly `schemaVersion: 1`,
a real UTC `createdAt` and `toolVersion` (string or null); it is preserved in
the installed snapshot.

Installation: the verified manifest is staged under `<store>/.staging` with
`stageSnapshot` (each unit is re-read from the bundle without following links
and re-hashed against the manifest), the staged tree is verified again and
`commitSnapshot` publishes it with an atomic rename. A valid snapshot that is
already installed is reused (`created: false`); an existing invalid directory
under the same ID is never overwritten (`SNAPSHOT_EXISTS_INVALID`, exit 4);
a failure removes the staging tree, so no partial snapshot is ever visible
under a final ID.

Activation: without `--activate` the session file is not touched, even on
success. With `--activate`, `activateSession` writes the new pin only after
verification and commit succeeded; it verifies the installed snapshot again
and replaces `.nuxt-skills/session.json` atomically (temporary file, fsync,
rename, directory fsync). The previous pin is reported and is the rollback
target: `nuxt-skills snapshot activate <previous-id>` (§4.6). Like
`snapshot activate`, `update --activate` does not rewrite
`nuxt-skills.toml`: a configuration pin that disagrees with the new session
makes later reads fail closed with `SESSION_SNAPSHOT_MISMATCH` (exit 4)
until it is updated (`init --force`) or overridden (`--snapshot`). A global
`--snapshot` that disagrees with the bundle ID is `USAGE_SNAPSHOT_CONFLICT`
(exit 2); an equal one is accepted. Neither form changes the configuration.

A running process keeps the snapshot it already loaded: `update` never edits
an installed snapshot and activation only replaces the session document, so
an in-flight CLI, MCP or library process keeps reading the old content while
a new process reads the new pin.

Output:

- Human summary on stdout: `installed <id> (created|already installed)` and
  either `session unchanged (pass --activate to pin it)` or `activated <id>`
  with the session path and the previous pin; `--quiet` suppresses it.
- `--json` emits one schema-version-1 success envelope: `command` is
  `update`, the envelope `snapshotId` is the installed ID and `data` is
  exactly `{ action: "update", snapshotId, created, activated,
  previousSnapshotId, sessionFile }`. `sessionFile` is the absolute
  POSIX-normalized session path and `previousSnapshotId` the replaced pin
  (both null without `--activate`; `previousSnapshotId` is also null when
  there was no previous pin).
- The output contains no timestamp, host name or bundle path: two runs in the
  same state are byte-identical.

Exit codes: 0 success; 2 invalid arguments (no `--bundle` and no bundled
content, a `--bundle` that is not a directory, a conflicting `--snapshot`,
positional arguments, misplaced command options); 3 the bundle path does not
exist (`NOT_FOUND_BUNDLE`); 4 the bundle is not a valid snapshot bundle (missing,
malformed, non-canonical or mismatched manifest, altered, missing, extra,
oversized, symlinked or special unit, invalid `meta.json`, unsafe path,
provenance mismatch) or the store holds an invalid snapshot under the same
ID; 5 the bundle, store or session resource is unavailable (for example an
unreadable bundle path or an invalid store); 1 an unexpected write failure.
A failed update leaves the previous session byte-identical. An activation
failure after a successful install keeps the snapshot installed (immutable
and harmless) and the session unchanged; the command can be repeated.

### 4.8 `verify` (M2-006, implemented)

```text
nuxt-skills verify [--all] [--json]
```

- Without `--all`, exactly the snapshot pinned by the project session is
  fully verified (identity, exact entry set, every unit hash and byte length,
  registry, lockfile and corpus provenance), sharing `openPinnedSnapshot`
  with the read commands. A missing session, store or snapshot is exit 5; a
  corrupt session or snapshot is exit 4; a global `--snapshot` that
  disagrees with the pin is refused with exit 4, never silently switched.
- `--all` verifies every installed snapshot in snapshot-ID order and does
  not read the session (a global `--snapshot` is ignored). An empty or
  absent store is exit 5 (`VERIFY_NO_SNAPSHOTS`); an unreadable or
  structurally invalid store is exit 5 (`SNAPSHOT_STORE_INVALID`) and a
  store entry that is a symlink or otherwise unsafe is exit 4. This differs
  from `snapshot verify --all` (§4.6), which reports an empty store as a
  successful no-op.
- An altered snapshot is exit 4 with a bounded aggregate message naming each
  failing snapshot, its stable core error code and the offending unit path.
  At most `MAX_VERIFY_FAILURES_REPORTED` (2) failures are listed in full and
  the rest are summarized as `+N more`; the envelope bound of §4.0 still
  applies.
- Exit 2 for positional arguments or a command-scoped option used with
  another command. The command is offline: it only reads local files.

Output: human mode prints one `<id>  OK` line per verified snapshot.
`--json` emits one success envelope with `command: "verify"` and
`data = { action: "verify", verified, failed: 0, snapshots: [{ id, ok, errorCode, unitPath }] }`;
the envelope `snapshotId` is present only when exactly one snapshot was
verified. A failure emits the error envelope instead (an error envelope has
no `data`), so the per-snapshot results travel in its bounded message.

### 4.9 `doctor` (M2-006, implemented)

```text
nuxt-skills doctor [--json]
```

Read-only diagnosis of the environment. It never writes, repairs or mutates
anything: every probe is a stat, access check or bounded read, and the tests
compare a full tree (paths, bytes, modes and nanosecond mtimes) before and
after. Each problem carries the exact remediation command, which is printed
and never executed.

`data` of the report:

| Field | Shape |
| --- | --- |
| `action` | `"doctor"` |
| `healthy` | No error-severity problem |
| `node` | `{ version, major, supported, required: ">=22" }` |
| `config` | `{ resolved, home, projectRoot, userConfigFile, projectConfigFile, configFile, sessionFile, snapshotStore, configuredSnapshot, origins, errorCode }` |
| `store` | `{ path, exists, readable, valid, snapshotCount, errorCode }` |
| `session` | `{ path, exists, valid, snapshotId, errorCode }`; `snapshotId` is read best-effort even from an invalid document |
| `snapshot` | `{ pinned, source: "session"\|"config"\|"none", installed, verified, errorCode, unitPath }` |
| `index` | `{ persisted: false, available, state: "ready"\|"invalid"\|"unavailable", reason }`; this build derives the index in memory and persists nothing |
| `docs` | `[{ name: "public"\|"internal", path, state: "present"\|"absent"\|"invalid"\|"not-applicable" }]`; `not-applicable` outside the product checkout |
| `paths` | `[{ role: "config"\|"session"\|"store"\|"sessionDirectory", path, kind, mode, readable, writable, executable }]` in that order |
| `problems` | `[{ id, severity: "error"\|"warning", message, remediation, remediationExecutable }]` in fixed probe order; `remediationExecutable` is false only when the command needs a path doctor cannot know or is an action, not a command |

Exit codes: 0 healthy (warnings allowed); 4 integrity inconsistency (stale
config/session pin, corrupt session, altered snapshot, unsafe store entry
such as a symlink); 5 missing or unusable environment (no configuration pin,
missing session, missing store or snapshot, unreadable or structurally
invalid store, unreadable config/session/store/session directory, unsupported
Node). When both classes occur, 4 wins over 5.
Unlike every other command, `doctor` exits 4 or 5 while still emitting a
success envelope (`ok: true`): the report is the product and the exit code
carries the diagnosis. `--quiet` suppresses the human report only.

Determinism: fixed field and probe order; no timestamp, hostname, platform,
user, PID or uptime. The resolved absolute paths and permission modes are
part of the report by contract (as with `init --json`), so they are its only
host-dependent values; two runs in the same environment are byte-identical.

The docs submodule check is scoped to the product checkout: it runs only when
the project root's `package.json` names `nuxt-super-skills` and its
`.gitmodules` declares `docs/public` or `docs/internal`. In any other project
(an end user's application) both entries have state `not-applicable` and no
`DOCS_*` problem is reported; the rest of the report is unchanged.

Remediation is chosen so the printed command heals the reported state.
Commands that resolve the project are prefixed with `cd <project> &&` so
they are exact from any working directory:

- `nuxt-skills init --force --snapshot <id>` rewrites the configuration pin
  and the session. `--force` is required whenever a session document may
  exist (a bare `init --snapshot` is refused with
  `USAGE_INIT_ALREADY_CONFIGURED`) and is a no-op when nothing exists. A
  bare `snapshot activate` is used only when no configuration pin exists;
  otherwise it would leave the configuration on a broken ID and the next run
  would fail with a stale-pin mismatch.
- `rm <link> && cd <project> && nuxt-skills init --force --snapshot <id>` for a symlinked
  session file or directory. A symlink is classified by `lstat` before
  readability, so a dangling link is `SESSION_SYMLINK` (exit 4, the same
  code `verify` returns) and never `SESSION_UNREADABLE`/`SESSION_MISSING`.
- `mv <config> <config>.invalid && cd <project> && nuxt-skills init --force
  --snapshot <id>` for an unparseable or non-regular configuration, which
  `init` cannot resolve in place.
- `nuxt-skills update --bundle <dir>` (followed by the pin step when a pin
  exists) for a missing or invalid store or snapshot with no verified
  alternative. No bundle path is knowable, so the command keeps
  `<bundle-directory>` and is marked `remediationExecutable: false`.
- `chmod ... <path>`, `git submodule update --init docs/<name>` and
  `rm -rf <snapshot-dir> && nuxt-skills update --bundle <dir>` for the
  remaining cases.

When a verified snapshot is installed, its ID is printed instead of
`<snapshot-id>`: the session pin first, then the configuration pin, then
store order. `NODE_UNSUPPORTED` is an action rather than a command and is
also marked `remediationExecutable: false`. Every problem ID is enumerated by
`DOCTOR_PROBLEM_IDS` and covered by a table-driven test that constructs the
environment and executes the remediation unless it is marked non-executable.

### 4.10 `adapter` (M3-007, implemented)

```text
nuxt-skills adapter detect [--host <name>] [--json]
nuxt-skills adapter plan <host> [--skills-source <dir>] [--json]
nuxt-skills adapter install <host> [--dry-run] [--force] [--skills-source <dir>] [--json]
nuxt-skills adapter uninstall <host> [--json]
```

`<host>` is one of `opencode`, `claude-code`, `codex` or `gemini-cli`.
`--host <name>` may replace the positional host (for `detect` it filters the
report); giving both with different values is exit 2. The command is offline
and only touches the host's user-level configuration and the adapter state
below the Nuxt Skills home (`<home>/adapters/<host>/`).

- `detect` inspects the host paths with `lstat` and bounded reads and writes
  nothing. Per host it reports whether the host is present, whether
  `nuxt-skills` content is already installed, the evidenced capability level
  (from `HOST_VERIFICATION`: L2 for Claude Code after the real host handshake,
  L0/L1 elsewhere) and every inspected path with its kind. `installed` is
  true only for managed content: one instruction block whose marker is well
  formed, whose body hash matches the marker and whose host is this host, or
  the exact declared MCP entry. A skills directory (empty or not), a
  lookalike marker or a same-named foreign MCP server never counts.
- `plan` prints the install plan: every path (instruction file, MCP config,
  skill files when a skill source is provided, manifest and backups), the
  action per path, before/after SHA-256 and an exact unified diff. It writes
  nothing.
- `install` performs that plan: the instruction block is merged between
  versioned markers, the MCP entry is merged into the host document
  (JSON/JSONC or TOML) and skill directories are copied from
  `--skills-source <dir>` or, without the flag, from the product's canonical
  pack when it is available (the repository `skills/` tree in a checkout,
  else the `@nuxt-skills/content` snapshot). The canonical mapping installs
  the router (`skills/SKILL.md`) as `nuxt-super-skills/SKILL.md` and each
  domain directory under its own name. The surface is reported as `skipped`
  only when no source is given and no canonical pack exists; an empty source
  is also skipped, never `installed` with zero files. The managed block names
  the installed skills (router first) and asks for the router only when the
  router is installed; with the surface skipped or unsupported it says that
  no skills were installed. It is
  idempotent
  (a second install changes no byte), atomic (temporary file, fsync, rename)
  and reversible (original bytes are backed up under
  `<home>/adapters/<host>/files/<sha256>.orig`). Manifest paths are stored
  as absolute POSIX paths; a manifest written on Windows with drive-letter or
  UNC paths is accepted and normalized when read. An unmanaged collision is
  refused with exit 2 unless `--force`; `--force` replaces only the
  conflicting managed entry. When a file drifted since the last install,
  `--force` also refreshes its recorded original to the current bytes (with
  a new backup), so a later uninstall restores the user's content instead of
  the stale pre-install one.
  `--dry-run` writes nothing and returns the install data with
  `action: "install"`, `dryRun: true`, `installed: false` and
  `alreadyInstalled` equal to `upToDate` (it is the install plan, not the
  `plan` subcommand's envelope). A failed write rolls back every file
  written by that run.
- `uninstall` restores the backed-up bytes exactly (content and mode) and
  removes the manifest, backups and directories the install created (when
  empty). If an installed file changed since install, it refuses with exit 4;
  there is no `--force` on uninstall. After a forced install over drifted
  content, uninstall restores the refreshed backup: the bytes that existed
  just before the forced install, user edits included.

Every subcommand emits the same data object with fixed field order:
`action`, `host`, `operation`, `dryRun`, `force`, `stateDirectory`,
`requiresForce`, `blocked`, `upToDate`, `skills`, `files`, `collisions`,
`hosts`, `installed`, `alreadyInstalled`, `uninstalled`. Fields that do not
apply are `null` or empty arrays. `files[]` entries are
`{path, role, action, beforeSha256, afterSha256, diff, note}`.

Exit codes: 2 for invalid arguments, an unknown host and an unmanaged
collision; 3 when `uninstall` finds no manifest; 4 for install or uninstall
drift, and for a symlinked, special, oversized, non-UTF-8 or tampered
host/state file; 1 for a write or rollback failure. 5 and 6 are not
reachable.

Host configuration environment (read exactly like the host reads it;
empty values count as unset):

| Host | Variable | Effect and precedence |
| --- | --- | --- |
| Claude Code | `CLAUDE_CONFIG_DIR` | Replaces `~/.claude` for instructions, skills and settings, and moves `~/.claude.json` with it |
| Codex CLI | `CODEX_HOME` | Root of the Codex state (`config.toml`, `AGENTS.md`, `skills/`) |
| Gemini CLI | `GEMINI_CLI_HOME` | Replaces the home directory; `.gemini` is appended; wins over `GEMINI_CONFIG_DIR` |
| Gemini CLI | `GEMINI_CONFIG_DIR` | Names the Gemini configuration directory directly (older releases) |
| OpenCode | `OPENCODE_CONFIG_DIR` | Relocates the global config directory (`AGENTS.md`, `skills/`, `opencode.json`) |
| OpenCode | `OPENCODE_CONFIG` | Names the MCP configuration document loaded after the global config |

Values are literal: a leading `~` is not expanded (Claude Code does not expand
it either) and a non-absolute value is reported as a `host-environment`
collision that blocks install, instead of silently writing the default. A
variable superseded by a higher-precedence one is reported, not an error. The
selected roots are the anchors of every write, so an override outside the home
is still confined and symlink-checked.

Limits and format rules:

- Only user-level configuration is managed; project instruction files are
  never touched.
- Skills surfaces: OpenCode `<config>/skills`, Claude Code
  `<config>/skills`, Codex CLI `$CODEX_HOME/skills` (`openai/codex`
  `docs/skills.md`) and Gemini CLI `$GEMINI_CLI_HOME/.gemini/skills`
  (`gemini-cli` `docs/cli/skills.md`; the `~/.agents/skills` alias takes
  precedence within the tier).
- No host has been driven through an end-to-end agent turn, so L3 is never
  claimed. Claude Code is L2 after loading the installed MCP entry and
  completing initialize + tools/list; the other three adapters are L1
  (HARNESSES.md).
- Codex TOML: only the exact `[mcp_servers.nuxt-skills]` header is managed.
  Any other spelling or structure that declares the same path is refused
  even with `--force`, because rewriting it could not be done safely:
  quoted segments (basic-string escapes such as `\u002D` are decoded, so an
  escaped spelling is attributed to the real path), extra spaces, a trailing
  comment on the header, dotted keys, inline tables, child tables and arrays
  of tables. Multi-line values (arrays, inline tables and `"""`/`'''`
  strings) are tracked as values, never mistaken for headers or keys, and a
  value still open at the end of the document is refused: merging into it
  would make the appended table part of the value. The merged TOML is
  scanned again and refused if it would declare a path twice. Repeated
  array-of-tables elements (`[[profiles.work]]`) are scoped: the same key in
  two elements is not a duplicate, while a table redefined inside one element
  or a table declared after an array of the same name is still refused.
- OpenCode V2: the managed entry is `mcp.servers.nuxt-skills` with
  `type: "local"` and a `command` array. V2 has no `enabled` field (a server
  connects unless `disabled` is `true`), and the host's own output omits the
  flag for an enabled server, so the managed entry omits it too. A legacy
  pre-V2 entry under `mcp.nuxt-skills` is a non-forceable collision. OpenCode
  loads `opencode.json` and `opencode.jsonc` together: an entry already managed
  in the other document is never duplicated, and a different entry there is a
  non-forceable collision.
- JSON/JSONC (and TOML): comments, trailing commas and a leading UTF-8 BOM
  are preserved. Inserted lines follow the document's dominant line
  terminator (a CRLF document never gains a lone LF), and a one-segment key
  path is merged like any other. The MCP entry is inserted textually, so an
  entry replaced by `--force` loses the comments inside that entry.
- The plan diff is a valid unified diff with one hunk per file (common prefix
  and suffix trimmed, three context lines) and the standard
  `\ No newline at end of file` marker; it is exact but not a minimal edit
  script.
- File modes: a replaced file keeps its recorded mode exactly (independent of
  the process umask); a new file follows the umask. Uninstall restores both
  content and mode.
- Durability: a directory fsync failure is an error (exit 1), not silently
  ignored; only the Windows errors that mean "directory fsync unsupported"
  are tolerated.
- An empty skills source installs nothing and is reported as skipped, never
  as installed with zero files.

### 4.11 `mcp` (M3-001, implemented)

```text
nuxt-skills mcp [--read-only]
```

Starts the MCP server over stdio (§5). `--read-only` is the only mode in the
MVP and is the default; the flag exists so future modes cannot silently
change behavior. While the server runs, stdout carries only JSON-RPC
messages: `--json` is rejected with exit 2 (`USAGE_OPTION_NOT_ALLOWED`) and
every CLI diagnostic goes to stderr. Positional arguments are rejected with
exit 2 (`USAGE_UNEXPECTED_ARGUMENT`). A clean session exits 0; a transport
failure exits 1. Arguments are validated before the first protocol byte is
read. The other global options are parsed for consistency but do not affect
the server. The server pins the session snapshot once at startup (M3-002);
`--snapshot` is an override that must agree with the session pin, and
`loadSession` refuses a mismatch (`SESSION_SNAPSHOT_MISMATCH`) instead of
silently switching.

## 5. MCP server

### 5.1 Transport, framing and lifecycle (M3-001, implemented)

- stdio, JSON-RPC 2.0, newline-delimited messages as required by MCP:
  exactly one UTF-8 JSON message per line terminated by LF. A CR immediately
  before the LF is tolerated and stripped, a final line at EOF may omit the
  LF, and empty or whitespace-only lines are ignored. JSON-RPC batches (a
  top-level array) are not part of MCP and are rejected with one `-32600`
  response. The byte bound is checked before the depth bound, and the depth
  bound is scanned on the raw line before JSON parsing, so an over-deep line
  is rejected before anything is allocated and a line that is both over-deep
  and malformed is `REQUEST_TOO_DEEP`, never a crash.
- Supported protocol revisions: `2025-06-18` and `2025-11-25`.
  `initialize` echoes the requested revision when it is supported. For any
  other well-formed revision it returns a normal result whose
  `protocolVersion` is `2025-11-25`, the latest revision the server
  supports, as the MCP lifecycle requires ("If the server does not support
  the requested version it MUST respond with another version it supports").
  Only a malformed `protocolVersion` is an error: a value that is not a
  string, is empty, is longer than 32 characters, or contains control or
  non-ASCII characters returns JSON-RPC error `-32001`
  (`data.code` `PROTOCOL_VERSION_INVALID`, with `field`,
  `detail` and `supported`). `protocolVersion` is the only required
  `initialize` param (a missing one is `-32602`); `capabilities` and
  `clientInfo` are validated as objects when present and otherwise ignored.
- `initialize` negotiates the protocol version and declares server info
  (`name: nuxt-skills`, version from the package).
- Capabilities: tools and resources only (`tools.listChanged: false`,
  `resources.subscribe: false`, `resources.listChanged: false`). No
  prompts, no sampling, no elicitation, no logging capability beyond stderr
  and no experimental capability is ever declared.
- `ping` returns `{}`. `tools/list` returns the six tools of §5.2 and
  `tools/call` dispatches them; `resources/list` and `resources/read`
  serve the `nuxt-skills://` resources of §5.3. `notifications/initialized`
  is accepted and produces no response. Unknown methods return `-32601`;
  `resources/subscribe`, `prompts/list`, `sampling/createMessage` and
  `elicitation/create` are unknown (resources declare `subscribe: false`).
- The server is read-only and offline: it reads configuration, the session
  document and the pinned snapshot from disk, and it never writes a file,
  spawns a process or opens a socket. The session snapshot is pinned once
  when the server starts (M3-002) and is never updated while running.
- If no snapshot can be pinned (no session, missing or corrupt snapshot,
  mismatched `--snapshot` override), the server still speaks the protocol:
  every tool call returns the stable `SNAPSHOT_UNAVAILABLE` tool error with
  `details.cause` naming the core code (`SESSION_NOT_FOUND`,
  `SNAPSHOT_NOT_FOUND`, `SESSION_SNAPSHOT_MISMATCH`, ...). Activating
  another snapshot does not change a running server; restart it.
- Shutdown is deadline-driven: EOF drains accepted requests; SIGTERM or
  SIGINT stops reading and aborts the request in flight. Either starts one
  grace deadline (2 s). Work that settles before the deadline is written
  normally and the process exits 0; when the deadline wins, no further
  protocol output is produced and it exits 1. A second signal terminates
  immediately and a transport failure exits 1. A handler that ignores the
  abort and keeps its own referenced timers can delay the actual process
  exit even though the server has stopped; the server cannot preempt
  arbitrary handler code, so this remains a documented limitation (M3-005
  pins the guarantees it can make: zero in-flight requests and no late
  response).
- `notifications/cancelled` with `params.requestId` (string or number)
  aborts the matching in-flight request: its handler `AbortSignal` fires,
  its slot is released and no response is written for it, even when the
  handler ignores the signal. An unknown, malformed or already completed id
  is ignored, and the notification itself never gets a response. The stdio
  runner dispatches one frame at a time, so a cancellation sent over stdio is
  read only after the request it names has settled; it is effective where
  dispatch is concurrent (the `createMcpServer` API, up to four in flight).
  This is a documented limitation of the serial stdio loop.
- The request timeout (`REQUEST_TIMEOUT_MS`, 5 s) is a timer on the event
  loop, so it bounds asynchronous handlers. A synchronous handler that blocks
  the loop past the deadline cannot be interrupted: it completes and its
  result is returned (pinned by a test). A handler that ignores its
  `AbortSignal` may keep running after `TIMEOUT`, but the response is
  already sent, the in-flight count is back to zero and no late response is
  written.
- Lifecycle ordering (`initialize` first, `notifications/initialized`
  before normal operation) is not enforced: each valid method is answered
  independently. This remains a documented limitation.
- Known limitations: `JSON.parse` keeps the last value of a duplicated JSON
  member and the server never merges untrusted objects, so a duplicate can
  only select one bounded value; there is no idle read timeout (the host owns
  the pipe lifetime), so a client that never sends a newline keeps the
  process waiting with a bounded buffer.

### 5.2 Tools (M3-002, implemented)

The server registers exactly six read-only tools, in this order:
`search_docs`, `get_doc`, `list_skills`, `list_sources`, `get_source` and
`snapshot_info`. `tools/list` returns each one with `name`, `title`,
`description`, `inputSchema` (JSON Schema 2020-12 subset: `type: object`,
typed properties, `required` and `additionalProperties: false`) and
`annotations` (`readOnlyHint: true`, `destructiveHint: false`,
`idempotentHint: true`, `openWorldHint: false`).

A call is `tools/call` with `params: { name, arguments?, _meta? }`. `_meta`
is accepted as an object and ignored; any other member is rejected with
`-32602` and `TOOL_ARGUMENT_INVALID`. `arguments` is an object (absent means
`{}`) validated strictly: unknown fields, wrong types and out-of-bound values
are `-32602` with `data.code` `TOOL_ARGUMENT_INVALID`, `data.tool`,
`data.field` and `data.detail`. An unknown tool name is `-32602` with
`data.code` `TOOL_NOT_FOUND` and `data.tool`.

A successful call returns `{ content: [{ type: "text", text }],
structuredContent }`. `structuredContent` is the contract; the text is a
human summary and hosts must not parse it. A failed tool execution returns
`isError: true` with the same shape and
`structuredContent.error = { code, message, ...details }`. The stable tool
error codes are:

| Code | Meaning |
| --- | --- |
| `SNAPSHOT_UNAVAILABLE` | No verified snapshot could be pinned at startup; `details.cause` names the core code |
| `NOT_FOUND_DOCUMENT` | `get_doc`: the document ID is well formed but not in the snapshot; `details.id` |
| `NOT_FOUND_CHUNK` | `get_doc`: the chunk ID is well formed but not in the snapshot; `details.id` |
| `NOT_FOUND_SOURCE` | `get_source`: the source ID is well formed but not declared; `details.id` |
| `DOCUMENT_TOO_LARGE` | `get_doc`: the document does not fit `maxTokens` (`details.id`, `details.contentTokens`, `details.maxTokens`) or the 1 MiB response bound (`details.id`, `details.bytes`, `details.limit`); never truncated |
| `PROVENANCE_LICENCE_MISSING` | The document has no redistributed licence; `details.id` |
| `PROVENANCE_LICENCE_BLOCKED` | The document's licence is blocked by policy; `details.id` |
| `SNAPSHOT_UNIT_ENCODING`, `SNAPSHOT_UNIT_CHANGED`, `SNAPSHOT_REGISTRY_MISSING`, `SNAPSHOT_DOCUMENT_DUPLICATE` | Integrity of the pinned snapshot failed while serving; the unit path is snapshot-relative |
| `PROVENANCE_*` | A core provenance failure while resolving a citation or record |
| `SNAPSHOT_UNAVAILABLE` with `details.cause` | Any other core failure while reading the pinned snapshot: `cause` is the core code (`REGISTRY_*`, `CONTENT_*`, `JSON_*`, `FS_SAFE_*`, `SNAPSHOT_*`, `CONFIG_*`, `SESSION_*`, or `UNKNOWN`); no message or path is forwarded |

Every content response carries provenance: `sourceIds` (sorted, unique),
`licence` and `citations` (one canonical source citation per source ID). A
document with no upstream source has empty `sourceIds` and `citations`; its
provenance is its document ID and its own licence.

#### `search_docs`

| Input | Type | Bounds |
| --- | --- | --- |
| `query` | string, required | 0-512 code points; MVP grammar (`skill:`/`source:` filters allowed) |
| `limit` | integer | 1-50, default 10 |
| `maxTokens` | integer | 64-32000; packs the limited hits |
| `skill` | string | 1-512 printable characters without surrounding whitespace |
| `source` | string | 1-512 printable characters without surrounding whitespace |

Output: `{ snapshotId, query, filters: { skill, source }, rankingVersion,
limit, maxTokens, totalHits, hits, pack }`.

- `hits[] = { chunkId, documentId, ordinal, score, skill, source,
  sourcePriority, sourceIds, licence, citations }`, ordered by the core
  total order (score desc, source priority desc, document ID asc, ordinal
  asc) and limited to `limit`.
- `pack` is `null` without `maxTokens`; otherwise the core `pack-v1` result
  `{ packVersion, maxTokens, usedTokens, remainingTokens, totalHits,
  packedCount, reason, packed, skipped }`, where each packed chunk keeps its
  full text (never truncated), provenance and token breakdown plus
  `citations`.
- `skill`/`source` are ANDed with the query filters. Because ranking carries
  one source label per document, a required source selects documents that
  cite every required source, labelled with the first one. A filter that
  matches nothing returns an empty hit list, not an error. An empty query
  ranks nothing.
- Invalid query grammar (`QUERY_*`) is `TOOL_ARGUMENT_INVALID` with
  `field: "query"` and `detail` equal to the core code.
- One document is one chunk (ordinal 0) until heading-aware chunking exists,
  so packing operates on whole documents. The inverted index is built once
  per server over the pinned snapshot and reused by every call: the snapshot
  is immutable for the server's lifetime. Its unit hashes are checked on that
  first read only, so a unit changed on disk afterwards is not re-detected
  until the server restarts (the same assumption as the session pin,
  ADR-0003); the cached chunk map is readonly at the type level and no tool
  mutates it.

#### `get_doc`

| Input | Type | Bounds |
| --- | --- | --- |
| `id` | string, required | 1-529 characters: a document ID or `<document-id>#<ordinal>` |
| `maxTokens` | integer | 64-32000; maximum content tokens |

The document part is a relative POSIX snapshot path (at most 512
characters); the ordinal is canonical decimal without sign or leading zeros.
Output: `{ snapshotId, id, documentId, chunkId, ordinal, kind, skill,
sourceIds, licence, citations, contentSha256, bytes, content }` (`chunkId`
and `ordinal` are `null` when the input names a document).

A malformed ID is `TOOL_ARGUMENT_INVALID` (`field: "id"`). A well-formed ID
not in the snapshot is `NOT_FOUND_DOCUMENT` or `NOT_FOUND_CHUNK` and carries
`details.id`. Every document currently has exactly one chunk (ordinal 0), so
`#<n>` with `n > 0` is `NOT_FOUND_CHUNK`. `maxTokens` counts content tokens
with the versioned tokenizer in index mode (not the packing overhead); a
document over the budget is `DOCUMENT_TOO_LARGE`, never truncated.

The serialized result is also bounded by `MAX_RESPONSE_BYTES` (1 MiB, §5.4).
A document that would exceed the bound - with or without `maxTokens` - is
refused whole with `DOCUMENT_TOO_LARGE` and `details { id, bytes, limit }`,
never truncated. The content is returned exactly once, in
`structuredContent.content`; the text block is only a summary (document and
chunk ID, kind, licence, byte size and citations), so a document is never
serialized twice. The content is read from the verified snapshot with its
hash and size re-checked, and a missing or blocked licence is an error
instead of content.

#### `list_skills`

No arguments. Output: `{ snapshotId, total, skills }` with
`skills[] = { id, name, description, role, sourceIds, licence, citations }`
sorted by document ID (UTF-16 code unit order). Only authored skill units are
listed.

#### `list_sources`

No arguments. Output: `{ snapshotId, total, sources }` with
`sources[] = { id, title, url, version, commit, licence, retrievedAt,
contentSha256, units, citation }` sorted by source ID. `units` is the number
of source-kind manifest units attributed to the source. Each record is
resolved from the snapshot's own registry and manifest pins.

#### `get_source`

| Input | Type | Bounds |
| --- | --- | --- |
| `sourceId` | string, required | 1-64 characters, lowercase slug `[a-z0-9]+(-[a-z0-9]+)*` |

Output: `{ snapshotId, provenance, citation, units }` with `provenance =
{ id, title, url, version, commit, licence, retrievedAt, contentSha256 }`
(the canonical eight-field record) and `units[] = { path, kind, bytes,
sha256, text }` for every manifest unit attributed to the source, sorted by
snapshot-relative POSIX path. An unknown source is `NOT_FOUND_SOURCE` with
`details.id`; a malformed ID is `TOOL_ARGUMENT_INVALID`.

#### `snapshot_info`

No arguments. Output: `{ snapshotId, schema: { name, version }, sourceCount,
unitCount, byteCount, documentCount }`. It contains no filesystem path at
all - not even a snapshot-relative one - and `snapshotId` is the
content-addressed `sha256:<64 hex>` ID.

### 5.3 Resources (M3-003, implemented)

The pinned snapshot is exposed as `nuxt-skills://` resources. Both
`resources/list` and `resources/read` are derived only from the verified
manifest and document catalogue of the snapshot pinned at startup; no
resource reads a host path, writes anything, executes a command or opens a
socket.

| URI form | Resource | MIME type |
| --- | --- | --- |
| `nuxt-skills://skills/{name}` | Skill document with frontmatter: the manifest document `skills/{name}` of kind `skill` | `text/markdown` |
| `nuxt-skills://references/{path}` | Reference document: the manifest document `references/{path}` of kind `reference` | `text/markdown` |
| `nuxt-skills://sources/{id}` | Provenance record, citation and locked-unit index of one declared source | `application/json` |
| `nuxt-skills://snapshots/{id}` | Canonical manifest of the pinned snapshot (read-only); `{id}` must be the session snapshot ID | `application/json` |

`{name}` and `{path}` are the document ID after its `skills/` or
`references/` prefix, exactly as `list_skills` and `get_doc` return it:
`nuxt-skills://skills/SKILL.md` is the router skill,
`nuxt-skills://skills/nuxt-routing/SKILL.md` a domain skill and
`nuxt-skills://references/nuxt-routing/pages.md` a reference. A URI names a
whole document: there is no directory resource and no `#<ordinal>` chunk
form.

#### URI grammar

```text
uri       = "nuxt-skills://" authority "/" path
authority = "skills" / "references" / "sources" / "snapshots"
path      = segment *( "/" segment )
segment   = 1*( %x21-7E except "/" "%" "?" "#" "\" )
```

- The scheme and the authority are lowercase and case-sensitive:
  `Nuxt-Skills://` or `nuxt-skills://Skills` is rejected.
- No percent-decoding is ever performed: `%` is rejected everywhere, so
  `%2e%2e`, `%2f`, `%00` or a double-encoded `%252e` can never become a path
  segment. A `+` is literal, never a space.
- Query (`?`) and fragment (`#`) components are rejected.
- Only ASCII is addressable: any code point outside U+0021-U+007E (space,
  controls, NUL, non-ASCII) is rejected. No Unicode normalization (NFC, NFD,
  NFKC) is applied, so two spellings can never denote the same resource.
- Empty, `.` and `..` segments, a leading or trailing separator and a
  backslash are rejected. Skill and reference paths then go through the core
  POSIX-relative path rules: at most 512 characters, segments
  `[A-Za-z0-9][A-Za-z0-9._-]*`, no hidden segment.
- A source ID is a lowercase slug `[a-z0-9]+(-[a-z0-9]+)*` of at most 64
  characters; a snapshot ID is `sha256:` plus 64 lowercase hex digits.
- A URI is at most 1024 UTF-16 code units. Errors echo the URI up to 256 code
  units (`…` marks a truncation).

#### `resources/list`

Returns `{ resources: [ { uri, name, mimeType, description } ] }`, one entry
per skill document, reference document, manifest source and the snapshot
manifest, sorted by `uri` (UTF-16 code unit order) and deduplicated:

| Resource | `name` | `description` |
| --- | --- | --- |
| Skill | the document ID (`skills/...`) | `Skill document <frontmatter name>` |
| Reference | the document ID (`references/...`) | `Reference document <document ID>` |
| Source | `source:<id>` | `Provenance record and pinned units of source <id>` |
| Snapshot | `snapshot:<snapshot ID>` | `Read-only manifest of the pinned snapshot` |

The listing depends only on the pinned snapshot, so identical snapshots give
byte-identical lists. Without a pinned snapshot it is `{"resources": []}`.

#### `resources/read`

Params: `{ uri, _meta? }`. `_meta` is accepted as an object and ignored; any
other member is rejected with `-32602` and `INVALID_PARAMS` plus `field`.

Result: `{ contents: [ { uri, mimeType, text, _meta } ] }`. Content is always
text, never a binary `blob`, and `_meta` carries:

| Key | Value |
| --- | --- |
| `nuxt-skills/snapshotId` | The pinned snapshot ID |
| `nuxt-skills/size` | Byte length of `text` (equal to the manifest unit size for skills and references) |
| `nuxt-skills/sha256` | The manifest unit hash for skills and references; SHA-256 of `text` for the JSON resources |
| `nuxt-skills/provenance` | `{ kind, id, sourceIds, licence, citations }`: `kind` is `skill`, `reference`, `source` or `snapshot`; `id` is the document, source or snapshot ID; `sourceIds` is sorted and unique; `licence` is the redistributed licence (`null` for the manifest); `citations` has one canonical citation per source ID (empty for the manifest) |

A skill or reference is refused when its licence is missing or blocked, when
the unit changed after verification or when it is a symlink. The source
resource is the JSON `{ snapshotId, provenance, citation, units }` with the
canonical eight-field `provenance`, its one-line citation and every manifest
unit attributed to the source as `{ path, kind, bytes, sha256, text }` sorted
by path. The snapshot resource is the canonical manifest text (`schema`,
`sources`, `units`).

Errors:

| Condition | `code` | `message` | `data.code` |
| --- | --- | --- | --- |
| Params not an object, unknown member, missing/non-string `uri`, non-object `_meta` | -32602 | Invalid params | `INVALID_PARAMS` with `field` |
| URI outside the grammar (scheme, authority, traversal, encoding, query/fragment, case, length, non-ASCII) | -32602 | Invalid params | `RESOURCE_URI_INVALID` with `uri` and `detail` |
| Well-formed URI naming no available resource | -32002 | Resource not found | `RESOURCE_NOT_FOUND` with `uri` |
| Content over 256 KiB | -32603 | Internal error | `RESOURCE_TOO_LARGE` with `uri`, `limit` and `size` |
| No pinned snapshot | -32603 | Internal error | `SNAPSHOT_UNAVAILABLE` with `uri` and `cause` |
| Integrity or provenance failure while reading | -32603 | Internal error | `RESOURCE_READ_FAILED` with `uri` and `cause` |
| Missing or blocked licence | -32603 | Internal error | `PROVENANCE_LICENCE_MISSING` / `PROVENANCE_LICENCE_BLOCKED` with `uri` and `id` |

`-32002` is the resource-not-found code documented by the MCP revisions this
server implements (2025-06-18 and 2025-11-25); the same numeric code is also
used by the `BUSY` guard, and `data.code` disambiguates them. A resource is
never truncated: one over the limit is an error.

### 5.4 Limits

| Limit | Value | Error |
| --- | --- | --- |
| Query length | 512 code points | `QUERY_TOO_LONG` (tool `TOOL_ARGUMENT_INVALID`) |
| Results per request | 50 | `TOOL_ARGUMENT_INVALID` (`limit`) |
| Packing budget | 64-32000 tokens | `TOOL_ARGUMENT_INVALID` (`maxTokens`) |
| Filter label | 512 characters | `TOOL_ARGUMENT_INVALID` (`skill`/`source`) |
| Document or chunk ID | 529 characters | `TOOL_ARGUMENT_INVALID` (`id`) |
| Source ID | 64 characters | `TOOL_ARGUMENT_INVALID` (`sourceId`) |
| Resource bytes | 256 KiB | `RESOURCE_TOO_LARGE` (`-32603`, M3-003) |
| Resource URI length | 1024 code units | `RESOURCE_URI_INVALID` (`-32602`, M3-003) |
| Tool response bytes | 1 MiB | `DOCUMENT_TOO_LARGE` (`get_doc`; never truncated) |
| Request bytes / message bytes / line bytes | 1 MiB | `REQUEST_TOO_LARGE` (JSON-RPC `-32600`) |
| JSON nesting depth | 32 | `REQUEST_TOO_DEEP` (`-32600`) |
| JSON-RPC id length | 128 code units | `INVALID_ID` (`-32600`) |
| Method name length | 128 characters | `INVALID_METHOD` (`-32600`) |
| Protocol version length | 32 characters | `PROTOCOL_VERSION_INVALID` (`-32001`) |
| Concurrent requests | 4 | `BUSY` (`-32002`) |
| Request timeout | 5 s | `TIMEOUT` (`-32003`); asynchronous handlers only |
| Shutdown grace | 2 s | exit 1 if a request does not drain |
| Diagnostic line | 512 code units | truncated with `…` |

Limits are constants in one module (`packages/mcp/src/limits.ts`) and the
tool limits mirror the core contracts in
`packages/mcp/src/tools/context.ts`; they may only change with a documented
compatibility note.

Echoes are separately bounded, never verbatim: a resource URI in an error to
256 UTF-16 code units (`MAX_ECHOED_URI_LENGTH`), a request-controlled unknown
member name to 128 (`MAX_ECHOED_NAME_LENGTH`) - whether it is a member of
`params` or of a tool's `arguments` - and a stderr diagnostic line to 512.
Every truncation happens on a code-point boundary, so no echo ends in half of
a surrogate pair, and it is marked with `…`.

### 5.5 JSON-RPC error mapping (M3-001, implemented)

Every response has the fixed field order `jsonrpc`, `id`, then `result` or
`error`; an error object is `code`, `message`, optional `data`, and
`data.code` is the stable machine code. No response ever carries a stack
trace, a host path or a secret.

| Condition | `code` | `message` | `data.code` |
| --- | --- | --- | --- |
| Not valid JSON or UTF-8 | -32700 | Parse error | absent |
| Valid JSON, not a JSON-RPC message | -32600 | Invalid Request | `INVALID_REQUEST` |
| Top-level array (batch) | -32600 | Invalid Request | `BATCH_NOT_SUPPORTED` |
| Id null, object, boolean or too long | -32600 | Invalid Request | `INVALID_ID` |
| Method empty, non-ASCII or too long | -32600 | Invalid Request | `INVALID_METHOD` |
| Message over 1 MiB | -32600 | Invalid Request | `REQUEST_TOO_LARGE` |
| Nesting over 32 | -32600 | Invalid Request | `REQUEST_TOO_DEEP` |
| `params` present but not an object/array | -32602 | Invalid params | `INVALID_PARAMS` |
| `initialize` params invalid | -32602 | Invalid params | `INVALID_PARAMS` (with `field` when identifiable) |
| `tools/call` params not an object, unknown member, missing/invalid name or non-object arguments | -32602 | Invalid params | `TOOL_ARGUMENT_INVALID` with `field` and, once the tool is known, `tool` |
| Tool arguments invalid (type, unknown field, bounds, malformed ID) | -32602 | Invalid params | `TOOL_ARGUMENT_INVALID` with `tool`, `field` and `detail` |
| Unknown tool name | -32602 | Invalid params | `TOOL_NOT_FOUND` with `tool` |
| `resources/read` params not an object, unknown member, missing/non-string `uri` or non-object `_meta` | -32602 | Invalid params | `INVALID_PARAMS` with `field` |
| Resource URI outside the grammar | -32602 | Invalid params | `RESOURCE_URI_INVALID` with `uri` and `detail` |
| Resource not found | -32002 | Resource not found | `RESOURCE_NOT_FOUND` with `uri` |
| Resource over 256 KiB | -32603 | Internal error | `RESOURCE_TOO_LARGE` with `uri`, `limit` and `size` |
| Resource read failure (no pinned snapshot, integrity, provenance, licence) | -32603 | Internal error | `SNAPSHOT_UNAVAILABLE`, `RESOURCE_READ_FAILED`, `PROVENANCE_LICENCE_MISSING` or `PROVENANCE_LICENCE_BLOCKED` with `uri` and `cause`/`id` |
| Unknown method | -32601 | Method not found | `METHOD_NOT_FOUND` with `method` |
| Malformed `protocolVersion` (not a string, empty, over 32 characters, control/non-ASCII) | -32001 | Invalid protocol version | `PROTOCOL_VERSION_INVALID` with `field`, `detail` and `supported` |
| More than 4 concurrent requests | -32002 | Server busy | `BUSY` |
| Request over 5 s | -32003 | Request timeout | `TIMEOUT` |
| Handler failure | -32603 | Internal error | `INTERNAL_ERROR` |

`-32000..-32099` is the JSON-RPC server-error range; this server assigns
`-32001`, `-32002` and `-32003` and leaves the rest free. A request id is
echoed whenever it is a non-empty string of at most 128 code units or a
finite number; an error that cannot attribute the message uses `id: null`.
A request-derived name quoted by an error is bounded (see §5.4), so an error
never echoes a whole request line back. Notifications never receive a
response, not even an error response. A response sent by the client is
ignored because the server sends no requests of its own.

### 5.6 Contract, compatibility and deprecation (M3-006, implemented)

The host-facing MCP surface is frozen in `packages/mcp/contracts/v1/`:

- `protocol.schema.json` is a real JSON Schema (draft 2020-12) document for the
  `initialize` result (server name/version, negotiated revision and the exact
  capability surface), the `tools/list` inventory with every input schema
  property, bound and required list, the `structuredContent` of every tool, the
  `resources/list` descriptor and the `resources/read` content of every URI
  form (MIME type, size, hash and provenance), and the JSON-RPC error response.
- `errors.json` freezes the executed error table: one case per frozen failure
  with its exact JSON-RPC code and message (or the tool error code inside an
  `isError` result) and the exact `data` key set.
- `inventory.json` records the reviewed `apiVersion` and a SHA-256 over the
  schema and the error table.

`packages/mcp/test/contract.test.mjs` drives the built server over stdio - a
real client process, never a protocol mock - and validates every
`initialize`, `tools/list`, `tools/call` (all six tools with valid
arguments), `resources/list` and `resources/read` response against the
schema. Removing a tool, removing or renaming a field, adding an undocumented
field or changing an error code fails the contract.

`apiVersion` follows SemVer and is independent of the `@nuxt-skills/mcp`
package version and of the negotiated protocol revision: a patch is wording
only, a minor is an additive change (a new tool, optional field, resource
authority, error code or protocol revision), and a major removes or renames
anything, changes a type or requiredness, or changes a code or the capability
surface. The full policy, the deprecation process and the reviewed
`UPDATE_MCP_CONTRACT`/`ACCEPT_MCP_CONTRACT` change protocol are in
`packages/mcp/CONTRACT-CHANGELOG.md`: a deprecated tool, resource form, field
or error code is announced in a minor release with its replacement, keeps
working for at least one minor release, and is removed only in the next major
with a migration note. Error codes are never repurposed, and a deprecated tool
stays in `tools/list` until it is removed.

Both supported revisions (`2025-06-18` and `2025-11-25`) are promised the
same contract: `initialize` echoes a supported requested revision and
counter-offers `2025-11-25` for any other well-formed one; only a malformed
value is `-32001`. Under each revision the
contract suite executes `initialize`, `tools/list`, every `tools/call` (all
six tools), `resources/list` and `resources/read` of every URI form. The
schema's `x-revision-coverage` extension records that claim and the suite
asserts its executed coverage equals it, so the documented promise cannot
drift from the tests. Supporting a new revision is a minor change; dropping
one is major.

## 6. Determinism of API output

- JSON fields in fixed order; no timestamps, hostnames, absolute paths or
  process IDs.
- Scores rounded to six decimals before sorting and serialization.
- Ordering: score descending, source priority descending, document ID
  ascending, chunk ordinal ascending.
- Serialized paths are POSIX on every platform: every path in JSON data goes
  through `toPosixPath`, which replaces backslashes with `/`. Executed
  evidence is Linux-only, including a home directory whose name contains a
  literal backslash; the Windows branch is covered by unit cases built with
  `path.win32` and by a static check that no CLI serialization site uses
  `path.sep` or a native separator literal. The advisory macOS and Windows
  legs executed on PR #83 and are currently red (see TESTING.md §3); no
  support is claimed for either platform.
- `search` and `get` results include `snapshotId` and `rankingVersion`;
  identical inputs must produce identical output.
- The determinism suite (`packages/core/test/determinism.test.mjs`) runs the
  complete offline pipeline (content, registry/lockfile, snapshot build and
  verify, index, query/rank, pack, provenance citation) in separate child
  processes under different `TZ`/`LANG`/`LC_ALL` values and over a corpus
  copy written in shuffled order, then compares raw bytes and the snapshot and
  index IDs.
- Golden fixtures (`search-routing.json`, `pack-routing.json`,
  `determinism-routing.json`) are reviewed artifacts. `UPDATE_GOLDEN=1`
  writes a review diff under `reports/golden-review/` and fails;
  `UPDATE_GOLDEN=1 ACCEPT_GOLDEN=1` rewrites only after the diff is accepted,
  and `ACCEPT_GOLDEN=1` alone is a usage error.
- Limitations: runtime evidence is Linux-only (Windows is not claimed as
  tested); the file-order scenario proves independence from creation order on
  the host filesystem but cannot force every possible directory enumeration
  order (the core sorts directory listings by contract).

## 7. Versioning

- CLI output schema, MCP tool schemas and resource URIs follow SemVer.
- The CLI contract has its own `apiVersion` in
  `packages/cli/contracts/v1/inventory.json`, independent from the package
  version and from the envelope `schemaVersion`. Adding an optional field, a
  command or an error code inside an existing class is minor; removing or
  renaming a field, changing a type or the field order, making an optional
  field required, or changing an exit code or an existing error code is major
  with a migration note. A breaking envelope change also bumps
  `schemaVersion`.
- The documented change process is `packages/cli/CONTRACT-CHANGELOG.md`:
  implementation and schema/error table change together, `apiVersion` is
  bumped, a changelog entry is added and the inventory hash is regenerated
  through the reviewed `UPDATE_CLI_CONTRACT` protocol
  (`ACCEPT_CLI_CONTRACT=1` alone is a usage error). The contract test fails
  until the regenerated inventory is checked in. Because the hash is
  recomputed from the edited documents, a loosened schema is not detected
  mechanically after the update is accepted: the reviewed diff and the pull
  request are the control, and a minor version may only add.
- The MCP contract has its own `apiVersion` in
  `packages/mcp/contracts/v1/inventory.json`, independent from the MCP
  package version and from the negotiated protocol revision. Adding an
  optional field, a tool, a resource authority, an error code inside an
  existing class or a supported protocol revision is minor; removing or
  renaming a tool, resource form or field, changing a type or requiredness,
  or changing a JSON-RPC code, an existing error code or the capability
  surface is major with a migration note. The change process is
  `packages/mcp/CONTRACT-CHANGELOG.md` and the deprecation policy is in §5.6.
- Snapshot schema versions are independent from package versions and are
  recorded in every manifest.

Current contract versions in this build: core public API `apiVersion`
`1.2.0` (§16.2), CLI contract `apiVersion` `1.3.1` with envelope
`schemaVersion` 1, and MCP contract `apiVersion` `2.0.0` with protocol
revisions `2025-06-18` and `2025-11-25`. The package version of all four
workspaces is `0.1.0`, the ISS-M4-008 release candidate; the `v0.1.0` tag is
created on `main` after promotion.

## 8. Core content model (`@nuxt-skills/core`, implemented)

Status: **implemented in M1**. This section documents the content-model API
of `@nuxt-skills/core`. It is not a CLI or MCP surface; those are
documented in sections 4 and 5.

### 8.1 Documents and paths

Paths are POSIX, relative to the corpus root, and identical on every
platform.

| Kind | Path | Required frontmatter |
| --- | --- | --- |
| Router skill | `skills/SKILL.md` | `name`, `description`, `triggers`, `sources`, `license` |
| Domain skill | `skills/<name>/SKILL.md` | the same fields; the directory must equal `name` |
| Reference | `references/<domain>/<topic>.md` | `sources`, `license`, `last_verified` |

`role` is optional (`router` or `domain`, default `domain`) and must agree
with the path. `owns` is an optional topic list on skills. `title` is an
optional reference field. The `references/` directory itself is optional.

### 8.2 Frontmatter subset

The parser supports a deliberately small subset, not YAML:

```text
---
# full-line comment
key: plain scalar
quoted: "double quoted"
other: 'single quoted'
list:
  - first item
  - second item
---
```

Supported syntax:

- the opening `---` on the first line and a closing `---` on its own line;
- keys matching `[A-Za-z][A-Za-z0-9_-]*`, one per line;
- `key: value` scalars, either plain or wrapped in matching single or double
  quotes without escapes;
- block lists with exactly two spaces of indentation and `- ` before each
  item;
- full-line comments. A `#` anywhere else is literal text, not a comment;
- quoted scalars taken literally. The semantic fields `description`,
  `triggers`, `title` and `license` reject whitespace-only values and
  values with leading or trailing whitespace.

Rejected explicitly with `UNSUPPORTED_SYNTAX`, `FRONTMATTER_INVALID`,
`DUPLICATE_KEY` or `FORBIDDEN_KEY`: flow collections (`[...]`, `{...}`),
anchors (`&`), aliases (`*`), tags (`!`), block scalars (`|`, `>`), nested
mappings, tabs in frontmatter, duplicate keys, unterminated delimiters or
quotes, list items without a key, and the keys `__proto__`, `constructor`
and `prototype`.

### 8.3 Field rules

Skill fields:

| Field | Required | Rule |
| --- | --- | --- |
| `name` | yes | Lowercase slug, at most 64 characters |
| `description` | yes | Non-empty single line, at most 1024 characters |
| `role` | no | `router` or `domain`; must match the path |
| `triggers` | yes | Block list of 1–32 unique (case-insensitive) phrases, each at most 128 characters |
| `sources` | yes | Block list of 1–64 unique lowercase source IDs |
| `license` | yes | SPDX-shaped licence expression, at most 128 characters |
| `owns` | no | Block list of at most 64 unique `<domain>/<topic>` topics |

Reference fields:

| Field | Required | Rule |
| --- | --- | --- |
| `title` | no | Non-empty title, at most 200 characters |
| `sources` | yes | Non-empty block list of unique lowercase source IDs |
| `license` | yes | SPDX-shaped licence expression |
| `last_verified` | yes | Real ISO-8601 calendar date (`YYYY-MM-DD`) from 2000-01-01 through 9999-12-31 |

`sources` are registry IDs, not URLs or titles. Licence policy (which
expressions are allowed) and source resolution against a registry belong to
the registry and snapshot milestones; this content model validates shape and
redistribution metadata presence only.

### 8.4 Corpus invariants

`loadCorpus` reads the tree and enforces:

- exactly one router skill; the path convention allows at most one, and a
  corpus without it fails with `ROUTER_MISSING`;
- unique skill names (`DUPLICATE_SKILL_NAME`);
- the router owns no topic (`ROUTER_OWNS_TOPIC`);
- every topic has exactly one owning skill (`DUPLICATE_TOPIC_OWNER`).

Any invalid document fails the whole load with a `ContentError`; a partial
corpus is never returned or indexed. Skills and references are sorted by
path and ownership is sorted by topic, so the same files always produce the
same structure.

### 8.5 Limits

| Limit | Value |
| --- | --- |
| Document | 256 KiB |
| Frontmatter | 16 KiB and 128 content lines (the `---` delimiters are not counted) |
| Scalar | 4096 characters |
| List items per field | 64 |
| Skill name / description | 64 / 1024 characters |
| Triggers | 32 items of 128 characters |
| Sources per document | 64 |
| Topics per skill | 64 of 128 characters |
| Licence / title | 128 / 200 characters |

Limits are constants in `CONTENT_LIMITS`; a document over a limit is
rejected, never truncated or partially parsed.

### 8.6 API

| Export | Purpose |
| --- | --- |
| `parseSkill(text, path)` | Parse and validate one skill document |
| `parseReference(text, path)` | Parse and validate one reference document |
| `loadCorpus(root)` | Load, validate and assemble a corpus from a directory tree |
| `CONTENT_LIMITS` | Frozen limit constants |
| `CONTENT_ERROR_CODES` | Frozen tuple of stable error codes |
| `ContentError` | Typed error with `code`, `path`, `line`, `field` and `details` |
| `isContentError(value)` | Runtime narrowing helper |
| `Skill`, `Reference`, `Corpus`, `TopicOwner`, `SkillRole`, `ContentDocument`, `ContentLimits` | Parsed domain types |
| `ContentErrorCode`, `ContentErrorContext`, `ContentErrorDetails`, `ContentErrorDetailValue` | Error types |

The existing schema/version exports (`SCHEMA`, `SCHEMA_VERSION`,
`isSupportedSchemaVersion`, `assertSupportedSchemaVersion`,
`compareSchemaVersions`, `UnsupportedSchemaVersionError`) are unchanged.

### 8.7 Error codes

| Group | Codes |
| --- | --- |
| Input and encoding | `CORPUS_NOT_FOUND`, `CONTENT_READ_FAILED`, `CONTENT_TOO_LARGE`, `INVALID_ENCODING` |
| Paths and entries | `INVALID_PATH`, `SYMLINK_NOT_ALLOWED`, `UNEXPECTED_ENTRY`, `MISSING_ENTRY` |
| Frontmatter | `FRONTMATTER_MISSING`, `FRONTMATTER_UNTERMINATED`, `FRONTMATTER_TOO_LARGE`, `FRONTMATTER_INVALID`, `UNSUPPORTED_SYNTAX`, `FORBIDDEN_KEY`, `DUPLICATE_KEY` |
| Schema | `UNKNOWN_FIELD`, `MISSING_FIELD`, `INVALID_FIELD`, `EMPTY_BODY` |
| Corpus | `DUPLICATE_SKILL_NAME`, `ROUTER_MISSING`, `ROUTER_OWNS_TOPIC`, `DUPLICATE_TOPIC_OWNER` |

Codes are stable; consumers match on `code`, never on the message. Messages
are deterministic, contain only corpus-relative paths and never include the
corpus root, absolute paths or a stack trace.

### 8.8 Security rules

- Upstream frontmatter and body are data. The parser never evaluates,
  imports, spawns a process, executes a template or interprets directives.
  The body is preserved as inert text (after LF normalization) and the
  parser is tested against injected instructions, HTML, template syntax and
  `__proto__` text.
- Frontmatter is parsed into a `Map`, then copied field by field into frozen
  objects. Hostile keys are rejected before assignment, so prototype
  pollution is not possible.
- Filesystem loading is confined to the corpus root. Traversal, absolute
  paths, Windows separators, NUL bytes, control characters and symbolic
  links (file or directory) are rejected.
- Entries outside the documented layout are classified as `UNEXPECTED_ENTRY`
  before any path is resolved; a symlink that uses a valid layout name is
  classified as `SYMLINK_NOT_ALLOWED`.
- UTF-8 is decoded strictly; invalid sequences and NUL bytes are rejected.
  CRLF and CR are normalized to LF.
- Unpaired UTF-16 surrogates are rejected as `INVALID_ENCODING`: they are
  not valid UTF-8 and a snapshot write would silently replace them with
  U+FFFD, storing different bytes than were parsed.
- Frontmatter scalars reject C0 controls, DEL and C1 controls (U+0080-U+009F,
  which includes the terminal CSI introducer U+009B). The inert body keeps
  them as data.
- Corpus documents are re-opened with `O_NOFOLLOW|O_NONBLOCK` and `fstat`ed
  before reading, so a component swapped for a symbolic link or a FIFO after
  the directory walk can neither escape the root nor block the load.
- The package keeps zero production dependencies and uses only the Node
  standard library.

### 8.9 Verification and limits

`npm test -w @nuxt-skills/core` exercises the built JavaScript: the fixture
corpus, every required field, stable codes and details, unsupported YAML
syntax, duplicate ownership, path attacks, symlinks, encoding and size
limits, CRLF, determinism and inert hostile content.

Source-ID resolution against `sources/registry.toml` is implemented by the
registry API in section 9. Licence policy enforcement at snapshot time is
implemented in the snapshot store (section 10); indexing, ranking, the CLI
and the MCP server are implemented in sections 12, 13, 4 and 5.

## 9. Source registry and lockfile (`@nuxt-skills/core`, implemented)

Status: **implemented** for declarations, lockfile correspondence, SHA-256
hashing and verification of locked content (M1) and for the maintainer
ingestion workflow (M5-001, `scripts/ingest-sources.mjs`, §9.8). Upstream content is fetched
only by that maintainer tool with an explicit network opt-in; the runtime
registry is read-only data.

### 9.1 API

| Export | Purpose |
| --- | --- |
| `parseRegistry(text)` | Parse and validate one `registry.toml` document |
| `parseLockfile(text, registry)` | Parse and validate one `registry.lock.json` against a registry |
| `loadRegistryFile(path)` / `loadLockfileFile(path, registry)` | Read, decode and validate from disk |
| `loadSourceRegistry(registryPath, lockPath)` | Load the canonical registry and lockfile pair |
| `getSource(registry, id)` | Look up one declaration |
| `resolveCorpusSources(corpus, registry)` | Reject corpus source IDs missing from the registry |
| `verifyLockedContent(root, registry, lock)` | Recompute every locked file hash and fail closed |
| `aggregateContentSha256(files)` | Aggregate hash of a locked file list |
| `serializeLock(lock)` | Canonical lockfile text |
| `classifyLicense(expression)` | `allowed`, `review` or `blocked` licence policy |
| `sha256(value)`, `sha256Text(text)`, `normalizeText(text)`, `hashContent(bytes)`, `decodeTextBytes(bytes)`, `isTextBytes(bytes)`, `isSha256Hex(value)` | Hashing and normalization primitives |
| `RegistryError`, `isRegistryError(value)`, `REGISTRY_ERROR_CODES`, `REGISTRY_LIMITS` | Typed error, stable code tuple and hard limits |
| `SourceRegistry`, `SourceDeclaration`, `SourceLock`, `LockEntry`, `LockedFile`, `SourceKind`, `RefPolicy`, `TrustLevel`, `IngestMode`, `LicenseClassification`, `VerifiedSource`, `LockVerification` | Domain types |

### 9.2 Registry schema

`sources/registry.toml` declares sources. The parser supports a deliberately
small TOML subset and does not claim full TOML support: comments, blank
lines, `[[source]]` headers, `key = "string"` and single-line arrays of
strings. Numbers, booleans, dates, literal or multi-line strings, escapes,
dotted keys, inline tables and nested arrays are rejected with
`UNSUPPORTED_TOML_SYNTAX`; nothing is evaluated.

The error contract is: `UNSUPPORTED_TOML_SYNTAX` means the input is a
complete TOML construct outside the supported subset (a standard table, a
dotted key, a multi-line or literal string, an inline table, a number, a
boolean or a nested array); `REGISTRY_SYNTAX` means the input is malformed or
truncated for this line-oriented subset (unterminated string or array, a bare
value, an entry outside a table, an unknown table header).

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| `id` | string | yes | Lowercase slug, unique, at most 64 characters |
| `title` | string | yes | Non-empty human name, at most 200 characters |
| `package` | string | yes | Upstream product or package family, lowercase slug |
| `kind` | enum | yes | `official-docs`, `specification`, `source-code`, `article` or `internal` |
| `url` | string | yes | Canonical public HTTPS URL: exact canonical serialization, no credentials, no explicit port, and a public host (no single-label name, `localhost` or private/loopback/link-local/unspecified IP) |
| `repo` | string | no | Upstream repository HTTPS URL |
| `license` | string | yes | SPDX-shaped expression; blocked expressions are rejected |
| `paths` | string[] | yes | One to 32 allowed relative POSIX path prefixes inside the fetched source |
| `ref_policy` | enum | yes | `release-tag`, `pinned-commit` or `default-branch`; `pinned-commit` requires `repo` |
| `trust` | enum | yes | `official`, `maintainer` or `community` |
| `ingest` | enum | yes | `reviewed` or `automated` |

Declarations are sorted by `id`; document order never affects the result.

### 9.3 Lockfile schema

`sources/registry.lock.json` pins what was read. It is strict JSON: duplicate
object keys, unknown fields and values of the wrong type are rejected.

| Location | Field | Rule |
| --- | --- | --- |
| root | `schema_version` | Integer `1` |
| root | `sources` | Non-empty array, one entry per registry source, no extras |
| entry | `id` | Lowercase slug of at most 64 characters; must exist exactly once in the registry |
| entry | `version` | Non-empty upstream version or tag, at most 128 characters |
| entry | `commit` | Full 40-character lowercase commit SHA; required when the source declares `repo` or uses `pinned-commit` |
| entry | `retrieved_at` | Real ISO-8601 calendar date (`YYYY-MM-DD`, 2000–9999) |
| entry | `content_sha256` | Aggregate hash of `files` (see 9.4) |
| entry | `snapshot_path` | Safe relative POSIX path, unique across entries |
| entry | `files` | Non-empty array of locked files, at most 256 |
| file | `path` | Safe relative POSIX path inside one of the source's allowed `paths` |
| file | `sha256` | Lowercase 64-hex SHA-256 |
| file | `bytes` | Integer size of the hashed representation |
| file | `text` | Boolean: normalized-text hash vs exact binary hash |

The correspondence is exact in both directions: a lock entry without a
registry source fails with `LOCK_SOURCE_UNKNOWN`, and a registry source
without a lock entry fails with `LOCK_SOURCE_MISSING`. There is no silent
extra or missing entry.

### 9.4 Hash and normalization contract

Text normalization is exactly: remove one leading U+FEFF byte-order mark,
then replace every CRLF and every remaining lone CR with LF. There is no
Unicode normalization, no trimming and no implicit trailing newline.

- `sha256(bytes)` hashes exact bytes; binary content is always byte-stable.
- `sha256Text(text)` hashes UTF-8 after normalization, so LF, CRLF and CR
  checkouts of the same text agree.
- `hashContent(bytes)` classifies strict UTF-8 without NUL as text and hashes
  it normalized; anything else is binary and hashed exactly. `bytes` is the
  size of the hashed representation: stable across line endings for text and
  exact for binary.
- `content_sha256` is
  `SHA-256(UTF-8(concat(path + U+0000 + mode + U+0000 + bytes + U+0000 + file_sha256 + LF)))`
  over the entry's files sorted by POSIX path, where `mode` is `text` or
  `binary`. The aggregate therefore binds the path, hash mode, normalized
  size and digest; changing the `text` flag or `bytes` changes it.

Known SHA-256 vectors (empty input, `abc`, the million-`a` message) are part
of the test suite. A leading BOM is handled identically for string and
UTF-8-byte input: exactly one BOM is removed by normalization, never two.

**Consistency is not authenticity.** These hashes are unkeyed: a matching
lockfile proves that the content agrees with the recorded digests, not who
produced it. Anyone able to rewrite both the lockfile and the content can
produce a consistent pair. Snapshot identity is implemented in section 10;
signatures and trusted distribution are separate, later concerns (see
PROVENANCE.md).

### 9.5 Verification and resolution

`verifyLockedContent(root, registry, lock)` resolves every `snapshot_path`
inside `root`, rejects symlinks and escapes, requires the directory to contain
exactly the locked files, and recomputes size, hash and aggregate for each
one. It also revalidates the exact registry-to-lock correspondence, so a
hand-built `SourceLock` cannot verify a subset or duplicate entries: missing,
unknown or duplicate sources fail with `LOCK_SOURCE_MISSING`,
`LOCK_SOURCE_UNKNOWN` or `LOCK_DUPLICATE_SOURCE_ID`. A changed byte, missing
file, extra file or extra lock entry fails closed with
`INTEGRITY_MISMATCH`, `CONTENT_MISSING`, `UNEXPECTED_ENTRY`,
`SYMLINK_NOT_ALLOWED` or `INVALID_PATH`. It returns a frozen per-source
summary.

The returned `byteCount` is the sum of raw on-disk bytes read (a CRLF
checkout is larger), while `LockedFile.bytes` is the size of the normalized
hashed representation. `fileCount` counts verified locked files.

`resolveCorpusSources(corpus, registry)` checks every source ID declared by
skills and references. An unresolved ID fails with `UNKNOWN_SOURCE`, naming a
corpus-relative document path; no source can be silently untracked. It
returns the sorted unique resolved IDs.

### 9.6 Error codes

| Group | Codes |
| --- | --- |
| Registry input | `REGISTRY_NOT_FOUND`, `REGISTRY_READ_FAILED`, `REGISTRY_TOO_LARGE`, `REGISTRY_INVALID_ENCODING`, `REGISTRY_SYNTAX`, `UNSUPPORTED_TOML_SYNTAX` |
| Registry schema | `FORBIDDEN_KEY`, `DUPLICATE_KEY`, `UNKNOWN_FIELD`, `MISSING_FIELD`, `INVALID_FIELD`, `DUPLICATE_SOURCE_ID`, `UNKNOWN_SOURCE_KIND`, `UNKNOWN_REF_POLICY`, `UNKNOWN_TRUST_LEVEL`, `UNKNOWN_INGEST_MODE`, `LICENSE_NOT_ALLOWED`, `INSECURE_URL`, `INVALID_PATH` |
| Lock input | `LOCK_NOT_FOUND`, `LOCK_READ_FAILED`, `LOCK_TOO_LARGE`, `LOCK_INVALID_ENCODING`, `LOCK_MALFORMED_JSON` |
| Lock schema | `LOCK_UNKNOWN_FIELD`, `LOCK_MISSING_FIELD`, `LOCK_INVALID_FIELD`, `LOCK_DUPLICATE_SOURCE_ID`, `LOCK_SOURCE_UNKNOWN`, `LOCK_SOURCE_MISSING`, `LOCK_SNAPSHOT_MISSING` |
| Content verification | `SYMLINK_NOT_ALLOWED`, `UNEXPECTED_ENTRY`, `CONTENT_MISSING`, `CONTENT_TOO_LARGE`, `CONTENT_INVALID_ENCODING`, `INTEGRITY_MISMATCH` |
| Corpus resolution | `UNKNOWN_SOURCE` |

Codes are stable; consumers match on `code`, never on the message. Messages
never include an absolute host path.

### 9.7 Limits and security rules

| Limit | Value |
| --- | --- |
| Registry input | 256 KiB, 128 sources, 32 paths per source |
| Lockfile input | 1 MiB, 128 sources, 256 files per source |
| Strings / paths | 512 characters; titles 200; versions 128 |
| Locked file | 16 MiB |
| JSON nesting | 16 levels |

- Registry and lockfile input is untrusted data. It is parsed into maps and
  explicitly copied field by field into frozen objects; it is never
  evaluated as code or as TOML/JSON expressions.
- Hostile keys (`__proto__`, `constructor`, `prototype`) are rejected, and
  duplicate JSON keys are detected before validation, so prototype pollution
  is not possible.
- Paths are POSIX-relative and confined: absolute paths, drive letters,
  backslashes, NUL, control characters, `.`/`..` segments, snapshot escapes
  and symlinks are rejected.
- URLs must be canonical public HTTPS URLs without credentials or ports,
  with a multi-label host or a globally routable IP literal. DNS resolution,
  rebinding and reachability are intentionally not checked: they require the
  network and belong to the future updater, never to offline validation.
- The package keeps zero production dependencies and uses only the Node
  standard library.

### 9.8 Maintainer ingestion workflow (M5-001, implemented)

`scripts/ingest-sources.mjs` refreshes or extends the declared sources and produces a reviewable
diff over the locked state. It is a maintainer tool, not part of the CLI or
the MCP server, and it never touches the network unless network mode is
explicitly enabled.

| Command | Effect |
| --- | --- |
| `npm run ingest:check` | Compute the proposal and report drift. Writes nothing. Exit 0 without drift, 1 with drift. |
| `npm run ingest:update` | Write the review directory (`reports/ingest/` by default). |
| `npm run ingest:apply` | Install the reviewed directory after re-verifying it. |

Options: `--source <id>` scopes `--check`/`--update` to one declared source; `--bundle <dir>` reads
`<dir>/<id>/` instead of `sources/content/<id>/`; `--review <dir>` selects the review
directory; `--network` fetches each declared `url` over HTTPS and additionally requires
`NUXT_SKILLS_NETWORK=1`.

Safety rules:

- The current locked content is verified before any proposal is built.
- Content is filtered by the declaration's `paths`, normalized with
  `normalizeText`, hashed with `hashContent` and aggregated with
  `aggregateContentSha256`; the proposed registry/lockfile pair is re-parsed by the
  strict core validators.
- The licence is evaluated with the dependency allowlist
  (`scripts/check-licenses.mjs`). An unknown or disallowed licence blocks with the
  source ID and the licence in the message; nothing is written.
- `--update` writes only under the review directory: proposed registry and
  lockfile, normalized content, `ingest.diff`, `ingest-summary.md` (version, commit,
  licence, size and hash per changed source) and `ingest.json`.
- `--apply` requires that directory, re-verifies every locked file and refuses
  when the recorded diff no longer equals the diff between the repository and
  the proposed documents. It keeps a rollback copy and restores it on failure.
- Credentials for network mode come from
  `NUXT_SKILLS_HTTP_AUTHORIZATION`; they are never printed or written to a file.

Limitations: network mode fetches one document per source
(`<first directory path>/index.html`), follows no redirect and does not fetch repository
archives - use `--bundle` with a checkout at the pinned commit. It does not crawl,
convert HTML or discover licences from upstream files; the observed licence is
recorded in `bundle.json` by the maintainer. Adding a source that is absent from the
lockfile is supported; removing a source is a reviewed registry edit. After the
reviewed pair is installed, build the snapshot and publish it with
`scripts/publish-snapshot.mjs` (§10.11): publication re-verifies the pair and
keeps `sources/registry.lock.json` equal to the manifest.

Not part of this section: indexing, ranking, the CLI, the MCP server and
snapshot storage (sections 12, 13, 4, 5 and 10). The runtime never fetches
upstream content: only the maintainer tool of §9.8 can, with an explicit
network opt-in.

## 10. Snapshot store (`@nuxt-skills/core`, implemented)

Status: **implemented in M1** for canonical manifests, content-addressed IDs,
atomic staging and full verification. Authenticity (signatures and trusted
distribution) and garbage collection are later milestones; session pinning
and activation are implemented in section 11, the shared CLI/MCP context is
§10.10, and the maintainer publication workflow is §10.11 (M5-002).

### 10.1 API

| Export | Purpose |
| --- | --- |
| `canonicalJson(value, options?)` | Canonical JSON text: sorted object keys, explicit array order, no whitespace |
| `parseJsonStrict(text, options?)` | Strict JSON: duplicate keys, unsafe keys, non-finite numbers and depth/size limits rejected |
| `compareJsonKeys(left, right)` / `JSON_LIMITS` / `JsonError` / `isJsonError(value)` | Key order, limits and the typed JSON error |
| `assertPosixRelativePath(value, options?)` | Confined relative POSIX path or `UNSAFE_PATH` |
| `resolveConfined(root, path)` / `inspectConfinedPath(root, path, kind?)` | Lexical and component-wise confinement without following symlinks |
| `ensureDirectory(root, path, mode?)` / `readFileNoFollow(path, maxBytes?)` / `writeFileExclusive(path, data, mode?)` | Symlink-refusing directory creation, bounded reads and fsync'd exclusive writes |
| `fsyncDirectory(path)` / `renameDirectoryNoReplace(from, to)` / `removeTreeNoFollow(path)` / `createPrivateDirectory(parent, prefix)` / `listDirectorySorted(path)` / `realpathRoot(root)` | Durable publish primitives and safe cleanup |
| `createSnapshotManifest(input)` / `validateSnapshotManifest(value)` / `parseSnapshotManifest(text)` / `readSnapshotManifest(directory)` / `serializeSnapshotManifest(manifest)` | Normalize, validate, parse and serialize the canonical manifest |
| `snapshotId(manifest)` / `snapshotDirectoryName(id)` / `snapshotIdFromDirectoryName(name)` / `resolveSnapshotDirectory(store, id)` | Content-addressed identity and store layout |
| `stageSnapshot(options)` / `commitSnapshot(staged)` / `discardStagedSnapshot(staged)` | The two-phase atomic write primitive |
| `buildSnapshot(options)` / `verifySnapshot(options)` / `listSnapshots(store)` | High-level build, verification and store listing |
| `createSnapshotMeta(input?)` | Operational metadata (`meta.json`), never part of the ID |
| `SnapshotError`, `isSnapshotError(value)`, `SNAPSHOT_ERROR_CODES`, `SNAPSHOT_LIMITS`, `FS_SAFE_LIMITS`, `JSON_ERROR_CODES`, `FS_SAFE_ERROR_CODES` | Typed errors, stable code tuples and limits |
| `SnapshotManifest`, `SnapshotUnit`, `SnapshotSourcePin`, `SnapshotMeta`, `StagedSnapshot`, `SnapshotBuildResult`, `SnapshotVerification`, `StoredSnapshot`, `SnapshotUnitKind` | Domain types |

### 10.2 Store layout and identity

```text
<store>/
├── .staging/stage.<pid>.<random>/   temporary, never a snapshot
└── sha256-<64 hex>/                 one published snapshot
    ├── manifest.json               canonical JSON, part of the ID
    ├── meta.json                   operational metadata, NOT part of the ID
    ├── content/                    skills/ and references/ corpus
    └── sources/                    registry.toml, registry.lock.json,
                                    content/<source>/ locked sources
```

The ID is exactly `sha256:` + the lowercase hexadecimal SHA-256 of the
canonical manifest bytes. The store directory drops the colon
(`sha256-<64 hex>`) because it is not portable to every filesystem; the ID
string is unchanged. `manifest.json` is the canonical text with no trailing
newline, so the bytes that are hashed and the bytes on disk are identical.

`meta.json` records creation time and tool version. It is deliberately never
read when the ID is computed or verified: two builds of the same content have
the same ID at different times, and changing or deleting `meta.json` does not
change the identity.

### 10.3 Manifest schema

`manifest.json` is strict JSON with exactly these fields.

| Location | Field | Rule |
| --- | --- | --- |
| root | `schema` | `{ "name": "nuxt-skills-snapshot", "version": 1 }` |
| root | `sources` | Sorted by `id`, unique, 1–128 entries |
| root | `units` | Sorted by `path`, unique, 1–4096 entries |
| source | `id` | Lowercase slug |
| source | `version` / `commit` / `retrievedAt` | Upstream version; full 40-hex commit or `null`; real ISO date |
| source | `contentSha256` / `snapshotPath` | Locked aggregate hash; confined POSIX path |
| source | `url` / `license` | Canonical public HTTPS URL; allowed SPDX-shaped licence |
| unit | `path` | Confined POSIX path, unique |
| unit | `kind` | `skill`, `reference`, `source`, `registry` or `lock` |
| unit | `sha256` / `bytes` / `text` | SHA-256 of the exact stored bytes; exact byte length; whether the bytes are strict UTF-8 text without NUL |
| unit | `sourceIds` / `license` | Sorted unique pinned source IDs; redistributed licence (null only for `registry`/`lock`) |

Cross-field rules: a `source` unit belongs to exactly one source and its path
starts with that source's `snapshotPath`; `skill`/`reference` units live under
`content/`, declare sources and a licence; `registry`/`lock` units are exactly
`sources/registry.toml` and `sources/registry.lock.json` with no sources or
licence; every `sourceIds` entry resolves in `sources`.

### 10.4 Canonical JSON contract

- Object keys are sorted by UTF-16 code unit; no insignificant whitespace.
- Arrays are ordered sequences and are never reordered by the serializer. The
  manifest builder sorts `sources` by ID, `units` by path and each
  `sourceIds` list, so insertion order does not affect a normalized manifest.
  Reordering an array without normalizing is a different value and a
  different ID; chunk/document order is therefore explicit where meaningful.
- Strings use well-formed ECMAScript escaping (lone surrogates escaped).
- Numbers must be finite; `-0` serializes as `0`; NaN and infinities are
  rejected. Only plain objects (or null-prototype objects), arrays and JSON
  primitives are accepted; `undefined`, functions, symbols, bigints, class
  instances, accessors, sparse arrays and holes are rejected instead of being
  dropped or coerced.
- `__proto__`, `constructor` and `prototype` object keys are rejected, and
  duplicate keys in parsed text are rejected before they can collapse.

### 10.5 Atomic build and concurrency

`buildSnapshot({ corpusRoot, storeDir, meta? })` validates the registry,
lockfile, locked content and corpus, plans one unit per content file, pins
every source, normalizes the manifest, and stages it:

1. `<store>/.staging/` is created (mode 0700) on the same filesystem as the
   final directory.
2. Every unit is written with `O_CREAT|O_EXCL|O_NOFOLLOW`, mode 0600, and
   fsync'd; parent directories are created one segment at a time with symlink
   checks.
3. `manifest.json` and `meta.json` are written, then every directory is
   fsync'd bottom-up.
4. The staged tree is fully verified (ID, units, provenance).
5. Only then is it renamed to `<store>/sha256-<hex>/` and the store fsync'd.
   `commitSnapshot` re-verifies the staged tree against the expected ID
   immediately before the rename, so a caller-supplied `StagedSnapshot`
   cannot publish forged content.

A failure removes the staging tree. A killed process may leave an ignored
staging directory but never a partial snapshot under a final ID. An existing
final ID is verified and reused, never overwritten; an existing invalid
directory fails with `SNAPSHOT_EXISTS_INVALID`. Concurrent builders of the
same content converge on one directory: the atomic rename has one winner and
the losers verify the winner.

### 10.6 Verification

`verifySnapshot({ directory, expectedId? })` fails closed:

- `manifest.json` is read without following symlinks, decoded strictly and
  parsed with duplicate/depth/size limits; it must match the schema and be
  byte-for-byte canonical. The open is non-blocking (`O_NONBLOCK` where the
  platform defines it), so a FIFO or device is rejected by `fstat` instead
  of hanging the verifier.
- The ID is recomputed from the manifest; `expectedId` and a `sha256-<hex>`
  directory name must agree.
- The directory tree must contain exactly `manifest.json`, the units and,
  optionally, `meta.json`: no extras, no missing entries, no empty
  directories, no symlinks, no special files and no path escapes.
- Every unit is re-read with `O_NOFOLLOW`, bounded, and its exact byte length,
  SHA-256 and text flag are checked.
- `sources/registry.toml` and `sources/registry.lock.json` are parsed,
  `verifyLockedContent` revalidates every locked file and aggregate, the
  manifest source pins must equal the registry+lockfile projection, and the
  `content/` corpus is re-parsed and matched unit by unit (kind, licence,
  sources).

The returned summary has the ID, directory name, unit/source counts and the
sum of unit byte sizes. The `sources/registry` API (section 9) is reused for
locked content; snapshot rules do not contradict it.

### 10.7 Scripts

```bash
node scripts/build-snapshot.mjs  [--corpus <dir>] [--store <dir>] [--json] [--quiet]
node scripts/verify-snapshot.mjs [--store <dir>] [--id <sha256:...>] [--json] [--quiet]
node scripts/publish-snapshot.mjs [--check|--publish|--dry-run] --snapshot <dir> [--id <sha256:...>] [--store <dir>] [--json] [--quiet]
```

Defaults: corpus `packages/core/test/fixtures/corpus`, store `snapshots/`
(gitignored). Both are offline. `--json` prints one machine-readable object;
human output is suppressed with `--quiet`. Exit codes are shared with the CLI
contract: `0` success, `2` usage, `4` integrity or validation failure, `5`
store/snapshot unavailable and `1` unexpected I/O failure. Without `--id`,
`verify-snapshot.mjs` verifies every stored snapshot and exits `4` if any
fails.

### 10.8 Error codes

| Group | Codes |
| --- | --- |
| Store/layout | `SNAPSHOT_STORE_INVALID`, `SNAPSHOT_NOT_FOUND`, `SNAPSHOT_EXISTS_INVALID`, `SNAPSHOT_INPUT_INVALID` |
| Manifest | `SNAPSHOT_MANIFEST_MISSING`, `SNAPSHOT_MANIFEST_TOO_LARGE`, `SNAPSHOT_MANIFEST_INVALID_ENCODING`, `SNAPSHOT_MANIFEST_MALFORMED`, `SNAPSHOT_MANIFEST_INVALID`, `SNAPSHOT_MANIFEST_NOT_CANONICAL`, `SNAPSHOT_ID_INVALID`, `SNAPSHOT_ID_MISMATCH` |
| Units | `SNAPSHOT_UNIT_DUPLICATE`, `SNAPSHOT_UNIT_MISSING`, `SNAPSHOT_UNIT_EXTRA`, `SNAPSHOT_UNIT_NOT_REGULAR`, `SNAPSHOT_UNIT_TOO_LARGE`, `SNAPSHOT_UNIT_HASH_MISMATCH`, `SNAPSHOT_UNIT_SIZE_MISMATCH`, `SNAPSHOT_UNIT_READ_FAILED` |
| Provenance | `SNAPSHOT_SOURCE_MISMATCH`, `SNAPSHOT_CORPUS_MISMATCH` |
| Security/write | `SNAPSHOT_SYMLINK_NOT_ALLOWED`, `SNAPSHOT_UNSAFE_PATH`, `SNAPSHOT_META_INVALID`, `SNAPSHOT_WRITE_FAILED` |

Codes are stable; consumers match on `code`, never on the message. Messages
never include an absolute host path.

### 10.9 Limits and security rules

| Limit | Value |
| --- | --- |
| Manifest | 8 MiB, 32 levels, 4096 units, 128 sources |
| Unit | 16 MiB; path 512 characters; 64 source IDs |
| Store walk | 8208 entries |

- Snapshot content and manifests are untrusted. Paths are POSIX-relative and
  confined; absolute paths, drive letters, backslashes, NUL, control
  characters, `.`/`..`, symlinks and escapes are rejected.
- A filesystem root is still a root: every child of `/` (or of a Windows
  drive root) is confined normally instead of being rejected by a
  double-separator prefix check.
- `readFileNoFollow` opens with `O_NOFOLLOW|O_NONBLOCK`, `fstat`s the
  descriptor and rejects anything that is not a regular file. A Unix socket
  (`ENXIO`), a device (`ENODEV`) and a FIFO are `NOT_REGULAR_FILE`; a
  FIFO or socket named `manifest.json` is therefore `SNAPSHOT_MANIFEST_INVALID`
  and can never hang or be read.
- Manifest strings, `meta.json` fields and path segments reject C1 controls
  as well as C0 and DEL.
- Writes are exclusive and fsync'd; nothing is published before full
  verification.
- **Consistency is not authenticity.** The hashes are unkeyed: a verified
  snapshot proves it agrees with its manifest, not who produced it. Signatures,
  trusted distribution and garbage collection are later milestones; the CLI
  and MCP read pinned snapshots through §10.10. `meta.json` is untrusted
  operational data.

### 10.10 Shared pinned-snapshot context (M3-002)

`openPinnedSnapshot` and `openSnapshotContext` (group
`snapshot-context`) are the single implementation the CLI and the MCP
server use to read a snapshot. They resolve the configuration and the
project session, refuse a `--snapshot` override that disagrees with the
session pin, open exactly the pinned directory, verify it completely
(`verifySnapshot` with `expectedId`) and - for the context - build the
sorted catalogue of retrievable documents (`skill`, `reference` and
`source` text units; registry, lockfile and binary units excluded) with the
document ID derived by dropping the `content/` prefix. `readUnitText`
re-reads a unit confined to the snapshot root, without following symlinks,
and re-checks its byte length and SHA-256 against the verified manifest;
`loadSnapshotRegistry` does the same for the registry and lockfile units
before parsing them. `parseSnapshotDocumentId` validates a document or
chunk ID (`<relative POSIX document-id>[#<canonical ordinal>]`, at most 529
characters). Failures use `SnapshotContextError` with the stable codes
`SNAPSHOT_UNIT_ENCODING`, `SNAPSHOT_UNIT_CHANGED`,
`SNAPSHOT_REGISTRY_MISSING`, `SNAPSHOT_DOCUMENT_DUPLICATE` and
`SNAPSHOT_DOCUMENT_ID_INVALID`; filesystem, configuration, session and
snapshot errors keep their own core types. The context is read-only: it
opens files for reading and never writes, executes or connects.

### 10.11 Maintainer snapshot publication workflow (M5-002)

`scripts/publish-snapshot.mjs` publishes only a verified, immutable snapshot
with a coherent lockfile. It is a maintainer tool, not part of the CLI or the
MCP server, and it never touches the network.

| Command | Effect |
| --- | --- |
| `npm run publish:snapshot:check -- --snapshot <dir>` | Validate the candidate and the repository; write nothing. Exit 0 when the lockfile is current, 1 on drift, 4 invalid, 5 unavailable. |
| `npm run publish:snapshot -- --snapshot <dir>` | Publish the verified snapshot into `snapshots/` and refresh `sources/registry.lock.json`. |

Options: `--id <sha256:...>` requires an exact ID; `--store <dir>` selects the
distribution store (default `snapshots/`); `--dry-run` is the default mode and
prints the same review without writing; `--json` emits one object without host
paths; `--quiet` suppresses the summary. The candidate may be a store entry or
any copied bundle; when its directory name is `sha256-<hex>` that ID must
match the manifest. In `--check` mode, exit 1 (and JSON `ok: false`) means the
candidate is valid but the repository lockfile would change; an invalid
candidate is exit 4.

Validation happens before any write:

- `verifySnapshot` checks manifest identity, the exact unit set, every unit
  hash and size, and the registry/lockfile/corpus provenance.
- `verifyLockedContent` runs on the snapshot's own registry and lockfile and
  again on the repository with the candidate lockfile.
- Every manifest source pin must equal the projection of the repository
  registry plus the candidate lockfile (ID, version, commit, retrieval date,
  aggregate hash, snapshot path, URL and licence).
- The current repository registry/lockfile/content pair must itself verify. A
  stale or tampered base is refused instead of being silently overwritten.

Publication:

- The snapshot is staged with `stageSnapshot` and committed with
  `commitSnapshot`. An identical republish produces the same `sha256:` ID and
  reuses the single store entry; an existing invalid entry is never
  overwritten, and no other snapshot is removed, so the previous ID stays
  available for `snapshot activate` (rollback).
- The lockfile is replaced after the commit under an exclusive guard
  (`sources/registry.lock.json.publish-lock`, created with `O_EXCL`): a
  unique temporary name (`pid` plus random hex) is written, fsync'd and
  renamed. The target must still hold the exact bytes read and verified during
  planning (compare-and-swap): a concurrent edit fails with
  `PUBLISH_LOCK_CHANGED` instead of being overwritten, and a publisher that
  loses the guard fails with `PUBLISH_LOCK_BUSY` (both exit 4). A guard is
  never removed by another process; one left by a crashed publisher is
  removed by hand after confirming that PID is gone (as with
  `git index.lock`). A writer that ignores the guard (a plain editor) can
  still change the file between the check and the rename; the guard
  serializes publishers, not arbitrary editors. The written bytes are exactly
  the snapshot's `sources/registry.lock.json` unit, so a rebuild from the repository
  reproduces the same snapshot ID; the file is re-parsed and re-verified after
  the rename.
- The unified diff and a per-source summary (version, commit, retrieval date,
  content hash, snapshot path and file count) are printed for PR review, and
  are part of the `--json` object.

Limitations: the distribution store is local; the script does not upload,
download or publish to a remote registry (release artifacts are assembled by
`scripts/release-check.mjs`). Garbage collection does not exist, so snapshots
accumulate until a future explicit command removes them. The tool cannot
repair a stale repository pair: run the ingestion workflow first. Publication
is not transactional with the lockfile write, so a failure after the commit
leaves the immutable snapshot installed and the command can be repeated.

## 11. Configuration and session (`@nuxt-skills/core`, implemented)

Status: **implemented in M1** for deterministic configuration resolution and
project-local session pinning. The CLI and MCP consume it through §10.10;
signatures/trusted distribution and garbage collection are later milestones.

### 11.1 API

| Export | Purpose |
| --- | --- |
| `resolveConfig(options?)` / `ResolvedConfig` / `ConfigOverrides` / `ConfigOrigins` | Resolve precedence, paths and the storage hash |
| `parseConfigToml(text, source?)` / `serializeConfig(config)` / `toPosixPath(path)` / `ConfigFileValues` | Strict config subset and canonical serialization |
| `configHash(input)` / `ConfigHashInput` | SHA-256 of the canonical storage identity |
| `ConfigError`, `isConfigError(value)`, `CONFIG_ERROR_CODES`, `CONFIG_LIMITS`, `CONFIG_EXIT_CODE` | Typed config errors, limits and exit code |
| `createSession(options)` / `loadSession(config)` / `activateSession(options)` / `serializeSession(session)` | Verify, read, atomically pin and serialize a session |
| `SessionError`, `isSessionError(value)`, `SESSION_ERROR_CODES`, `SESSION_ERROR_EXIT_CODES`, `SESSION_EXIT_CODES`, `sessionExitCode(error)`, `SESSION_LIMITS`, `DEFAULT_TOOL_VERSION` | Typed session errors, limits and the exit-code mapping |
| `Session`, `CreateSessionOptions`, `ActivateSessionResult` | Domain types |

### 11.2 Precedence and paths

Per value, highest first:

1. explicit overrides (`--home`, `--config`, `--snapshot`; the core receives a
   plain record and never parses argv);
2. environment: `NUXT_SKILLS_HOME`, `NUXT_SKILLS_SNAPSHOT` (an empty value is
   treated as unset);
3. project config `<project>/nuxt-skills.toml`;
4. user config `<home>/config.toml`;
5. defaults.

An explicit `--config` file replaces the project and user files. Explicit
values beat the environment, which beats values read from any config file.

| Value | Default |
| --- | --- |
| home | `<OS user home>/.nuxt-skills` |
| user config | `<home>/config.toml` |
| project config | `<project>/nuxt-skills.toml` |
| session file | `<project>/.nuxt-skills/session.json` |
| snapshot store | `<home>/snapshots` |

All paths are absolute after resolution and serialized with `/` separators on
every OS. Config values are confined: `store` is a POSIX-relative directory
under the home root. `ResolvedConfig.origins` records which layer supplied
each value.

### 11.3 Config file subset

UTF-8 only, at most 64 KiB and 512 lines, LF/CRLF/CR, one optional leading
BOM. Supported TOML:

- blank lines and `#` comments (full-line or trailing, outside strings);
- `key = "value"` with a double-quoted basic string and no escapes;
- keys matching `[A-Za-z][A-Za-z0-9_-]*`.

| Field | Rule |
| --- | --- |
| `snapshot` | `sha256:` + 64 lowercase hex |
| `store` | POSIX-relative directory under home; no empty, `.` or `..` segments, backslash, NUL or control characters |

Tables, arrays, inline tables, dotted or quoted keys, booleans, numbers,
literal/multi-line strings and escapes are rejected as unsupported. Duplicate
keys, unknown fields, prototype keys (`__proto__`, `constructor`,
`prototype`) and unsafe paths are rejected with a stable code. A default
config file that is missing is not an error; an explicit one must exist.
Symlinked config files are rejected.

### 11.4 Session document

Canonical JSON with exactly five fields:

```json
{
  "configHash": "<64 hex>",
  "createdAt": "2026-12-15T00:00:00.000Z",
  "schemaVersion": 1,
  "snapshotId": "sha256:<64 hex>",
  "toolVersion": "0.1.0"
}
```

`configHash` is SHA-256 over the canonical JSON of
`{ schemaVersion, home, snapshotStore, sessionFile }` with POSIX paths. The
pinned snapshot is excluded from the hash (the session is the pin) and an
explicit snapshot override must agree with the document.

- `createSession` verifies the requested snapshot completely with
  `verifySnapshot` and returns a frozen object; it writes nothing.
- `loadSession` reads `<project>/.nuxt-skills/session.json` without following
  symlinks, parses strict JSON (duplicate and prototype keys rejected),
  validates every field, checks `configHash` and the explicit override, and
  requires the pinned snapshot to be installed. It checks availability, not
  the full content hashes: `activateSession` and `verifySnapshot` do that. It
  never falls back to another snapshot.
- `activateSession` verifies first, then writes an exclusive temporary file in
  the session directory, fsyncs, renames it over the target and fsyncs the
  directory. A failed verification leaves the previous session untouched.
  Rollback is `activateSession` with the previous ID. Concurrent activations
  converge on one complete document; no snapshot is ever edited.

### 11.5 Exit codes

| Code | Name | Session/config errors |
| --- | --- | --- |
| 0 | `OK` | Success |
| 1 | `INTERNAL` | `SESSION_WRITE_FAILED` (no partial state) |
| 2 | `USAGE` | Every `ConfigError`; `SESSION_INPUT_INVALID` |
| 4 | `INTEGRITY` | Malformed/tampered session, duplicate or prototype key, unsafe path, symlink, config or pin mismatch, snapshot verification failure |
| 5 | `UNAVAILABLE` | `SESSION_NOT_FOUND` (no pin), `SESSION_SNAPSHOT_UNAVAILABLE` (store or snapshot not installed) |

`sessionExitCode(error)` implements this table and `SESSION_ERROR_EXIT_CODES`
is the frozen per-code map. No code outside API section 2 is used.

### 11.6 Error codes

| Group | Codes |
| --- | --- |
| Config | `CONFIG_INVALID_VALUE`, `CONFIG_READ_FAILED`, `CONFIG_NOT_FOUND`, `CONFIG_TOO_LARGE`, `CONFIG_INVALID_ENCODING`, `CONFIG_SYMLINK_NOT_ALLOWED`, `CONFIG_NOT_REGULAR_FILE`, `CONFIG_MALFORMED`, `CONFIG_UNSUPPORTED_SYNTAX`, `CONFIG_DUPLICATE_KEY`, `CONFIG_UNKNOWN_FIELD`, `CONFIG_FORBIDDEN_KEY`, `CONFIG_UNSAFE_PATH` |
| Session document | `SESSION_MALFORMED`, `SESSION_DUPLICATE_KEY`, `SESSION_UNSAFE_KEY`, `SESSION_UNKNOWN_FIELD`, `SESSION_MISSING_FIELD`, `SESSION_INVALID_FIELD`, `SESSION_UNSUPPORTED_VERSION`, `SESSION_INVALID_ENCODING`, `SESSION_TOO_LARGE` |
| Session path | `SESSION_NOT_FOUND`, `SESSION_READ_FAILED`, `SESSION_NOT_REGULAR`, `SESSION_SYMLINK_NOT_ALLOWED`, `SESSION_UNSAFE_PATH` |
| Session pin | `SESSION_CONFIG_MISMATCH`, `SESSION_SNAPSHOT_MISMATCH`, `SESSION_SNAPSHOT_UNAVAILABLE`, `SESSION_SNAPSHOT_INVALID` |
| Session input/write | `SESSION_INPUT_INVALID`, `SESSION_WRITE_FAILED` |

Messages never include an absolute host path; errors carry a safe relative
label, a field and machine-readable details.

### 11.7 Limits and security rules

| Limit | Value |
| --- | --- |
| Config | 64 KiB, 512 lines, 4096-character string |
| Session | 64 KiB, 64-character tool version |

- Config files and session documents are untrusted input: strict parsers with
  explicit field sets, duplicate and prototype key rejection, and bounded
  reads.
- Paths are confined to the home and project roots; symlinked config, session
  and store entries are rejected. `fs-safe`'s hidden-segment option is used
  only for the documented `.nuxt-skills` directory and still rejects `.`,
  `..`, absolute paths, backslashes, NUL and control characters.
- Session writes are exclusive, fsync'd and atomically renamed; activation
  never edits a snapshot.
- No function performs network access.

### 11.8 Limitations

- Hashes are unkeyed: integrity relative to the manifest and the session file,
  not authenticity. Signatures and trusted distribution are later milestones.
- The core exposes the record-based API; argument parsing and JSON envelopes
  live in `@nuxt-skills/cli` (section 4).
- Garbage collection of old snapshots and of temporary files left by a crash
  is not implemented.
- Atomic rename semantics are verified on Linux; the M4 CI matrix ran the
  advisory macOS and Windows legs and they are red and untriaged (TESTING.md
  §3), so neither platform's runtime behavior is claimed.
- `loadSession` checks that the pinned snapshot is installed and confined, not
  every unit hash; use `verifySnapshot`/`verify` for full content verification.
- A symlinked entry under the pinned snapshot directory is reported as
  `SESSION_SYMLINK_NOT_ALLOWED` with `path` `.nuxt-skills/session.json`
  (exit 4), because the session layout is the thing that cannot be trusted;
  the message does not name the offending store entry.

## 12. Tokenizer and inverted index (`@nuxt-skills/core`, implemented)

Status: **implemented in M1** for code-aware tokenization and the
content-addressed inverted index built from chunks. Query parsing and BM25
ranking are implemented in section 13, token-budget packing in section 14,
and the CLI and MCP in sections 4 and 5; the index is not persisted inside
snapshots yet.

### 12.1 API

| Export | Purpose |
| --- | --- |
| `tokenize(text, options?)` | Tokenize text deterministically into frozen token records |
| `TOKENIZER_VERSION` / `TOKENIZER_LIMITS` / `ENGLISH_STOPWORDS` / `isStopword(term)` | Algorithm version, limits, frozen stopword list and lookup |
| `TokenizerError` / `isTokenizerError(value)` / `TOKENIZER_ERROR_CODES` | Typed tokenizer error, narrowing helper and stable code tuple |
| `Token` / `TokenKind` / `TokenizeMode` / `TokenizeOptions` | Token record, kinds, mode and options |
| `buildInvertedIndex({ chunks })` | Build a deterministic index from chunk records |
| `indexPayload(index)` / `indexId(index)` / `serializeIndex(index)` / `parseIndex(text)` | Payload, content-derived ID, canonical serialization and strict parsing |
| `verifyIndex(index)` / `reconstructIndex(index, chunks)` | Recompute ID and invariants / rebuild postings and require identical bytes |
| `lookupTerm(index, term)` / `lookupText(index, text, options?)` | Exact normalized term lookup / tokenize and look up in first-emission order |
| `IndexError` / `isIndexError(value)` / `INDEX_ERROR_CODES` / `INDEX_LIMITS` / `INDEX_SCHEMA` / `INDEX_SCHEMA_VERSION` | Typed index error, stable codes, limits and schema constants |
| `InvertedIndex`, `IndexPayload`, `IndexChunkInput`, `IndexPosting`, `IndexTerm`, `IndexedChunk`, `IndexedDocument`, `IndexStats`, `IndexVerification`, `TermLookup` | Domain types |

Both functions are pure: they read no environment variable, locale, clock or
global mutable state.

### 12.2 Normalization and case mapping

Each segment is normalized with **NFKC** (Unicode compatibility decomposition
followed by canonical composition), lowercased and normalized with NFKC
again.

NFKC is the documented choice because it folds the compatibility variants
that appear when documentation is copied: full-width forms (`Ａ` → `A`,
`ｕｓｅ` → `use`), ligatures (`ﬁ` → `fi`), circled or superscript digits
(`①` → `1`, `²` → `2`) and half-width CJK punctuation. NFC would leave them
distinct, so an API name pasted from rich text would not match its ASCII
spelling. NFKC is lossy by design: it is a retrieval normalization, not an
identity. NFD is rejected because it introduces combining marks and splits
words. The second NFKC pass recomposes sequences produced by case mapping.

Lowercasing uses only `String.prototype.toLowerCase`, never
`toLocaleLowerCase`; the Unicode default (root) mapping cannot be changed by
`LANG`, `LC_ALL` or a Turkish locale:

| Input | Term | Why |
| --- | --- | --- |
| `I` | `i` | Default mapping, not the Turkish dotless `ı` |
| `İ` (U+0130) | `i` + U+0307 | No locale-specific mapping; the combining dot is kept |
| `ı` (U+0131) | `ı` | Dotless i is a distinct letter |
| `café` / `cafe` | `café` / `cafe` | There is no accent folding |

There is no stemming (DEC-007) and no accent folding.

### 12.3 Segmentation and identifier splitting

Text is split into maximal letter/digit/mark segments. Two segments form one
compound only when exactly one `_` or `-` separates them; whitespace, `/`,
`.`, `:`, `@`, `$`, quotes and every other character end a compound. Each
segment is split on case and digit boundaries:

| Rule | Example |
| --- | --- |
| lower or letter → upper | `useFetch` → `use` + `fetch` |
| acronym before a capitalized word | `XMLHttpRequest` → `XML` + `Http` + `Request` |
| letter ↔ digit | `Node22` → `Node` + `22` |

Every part is emitted, and for a split or compound unit the concatenation of
the parts is emitted too:

| Input | Terms (in order) |
| --- | --- |
| `useFetch` | `use`, `fetch`, `usefetch` |
| `use-fetch` | `use`, `fetch`, `usefetch` |
| `use_fetch` | `use`, `fetch`, `usefetch` |
| `USE_FETCH` | `use`, `fetch`, `usefetch` |
| `XMLHttpRequest` | `xml`, `http`, `request`, `xmlhttprequest` |
| `packages/core/src/fs-safe.ts` | `packages`, `core`, `src`, `fs`, `safe`, `fssafe`, `ts` |
| `https://nuxt.com/docs/4.x/api/use-fetch` | `https`, `nuxt`, `com`, `docs`, `4`, `x`, `api`, `use`, `fetch`, `usefetch` |

`useFetch`, `use-fetch` and `use_fetch` share the identifier terms `use`,
`fetch` and `usefetch`. The original surface form is never lost: every token
records it in `original` with `start`/`end` UTF-16 offsets, so
`input.slice(start, end) === original`. It is not emitted as an extra term
unless it is itself a single normalized word.

Scripts without case or spaces (for example Han) are not word-segmented: a
run becomes one term. This is a documented limitation, not locale behavior.

### 12.4 Stopword policy

`ENGLISH_STOPWORDS` is a fixed, sorted, ASCII-only English list, frozen and
versioned with `TOKENIZER_VERSION`. It is applied only when `mode` is
`query`, and only to `word` tokens: standalone prose terms.

- Index mode (the default) keeps every token, so postings stay complete.
- Query mode drops `the` in `the fetch`, but never a part of an identifier:
  `the-fetch` and `theFetch` keep `the`, `fetch` and `thefetch`.
- Parts, compounds and single words inside a compound are never filtered.
- Ranking decides which remaining terms matter; a stopword that survives in
  an identifier is a real signal.

### 12.5 Token record and limits

| Field | Type | Meaning |
| --- | --- | --- |
| `term` | string | Normalized, lowercase searchable term |
| `kind` | `word`, `part` or `compound` | Standalone word, identifier part or joined form |
| `original` | string | Exact input substring before normalization |
| `start` / `end` | number | UTF-16 offsets into the input; `original` is `input.slice(start, end)` |

| Limit | Value | Behavior |
| --- | --- | --- |
| Term length | 128 code points | Longer terms are truncated at a code point boundary |
| Input length | 1 048 576 UTF-16 code units | `TOKENIZER_INPUT_TOO_LARGE`; never truncated |

The term limit is always measured in Unicode code points, never UTF-16 code
units: the tokenizer truncates by code point and the index parser applies the
same measure, so a 128-code-point astral term (256 UTF-16 units) is valid.

### 12.6 Inverted index schema

`buildInvertedIndex` accepts chunk records. The chunker itself is a later
issue: chunks are the unit inputs, and the text is tokenized but never stored
in the index.

| Field | Rule |
| --- | --- |
| `documentId` | Non-empty string of 1–512 characters, no surrounding whitespace or control characters |
| `chunkId` | Same rule; globally unique across the index |
| `ordinal` | Non-negative safe integer; unique within its document |
| `text` | String of at most 262 144 UTF-16 code units |

Unknown fields, missing fields, wrong types, duplicate chunk IDs and duplicate
document/ordinal pairs are rejected. Documents are sorted by ID and chunks by
ordinal, so input order never matters.

The payload is strict JSON with exactly these fields:

| Location | Field | Rule |
| --- | --- | --- |
| root | `schema` | The string `nuxt-skills-index` |
| root | `schemaVersion` | Integer `1` |
| root | `tokenizerVersion` | Non-empty printable string; `1` in this build |
| root | `documents` | Sorted by `documentId`, unique, each with at least one chunk |
| root | `terms` | Sorted by UTF-16 code unit, unique, each with at least one posting |
| root | `stats` | Exact aggregate counts |
| document | `documentId` / `chunkCount` / `tokenCount` / `chunks` | ID, chunk list length, sum of chunk tokens and the sorted chunk list |
| chunk | `chunkId` / `ordinal` / `tokenCount` | Global ID, per-document ordinal and emitted token count |
| term | `term` / `documentFrequency` / `collectionFrequency` / `postings` | Normalized term, distinct documents, total occurrences and sorted postings |
| posting | `documentId` / `chunkId` / `ordinal` / `termFrequency` / `positions` | Chunk identity, occurrences and strictly ascending token positions |
| stats | `documentCount` / `chunkCount` / `termCount` / `postingCount` / `tokenCount` | Exact aggregates of the arrays above |

Postings are sorted by `documentId`, then `ordinal`, then `chunkId`.
`documentFrequency` counts distinct documents, not postings. A document's
term frequency for a term is the sum of that term's posting frequencies in
the document. Positions are token emission indices inside the chunk (parts
and joined forms each occupy one), not character offsets.

Parsing verifies that positions partition each chunk's token stream exactly:
every position from `0` to `tokenCount - 1` is claimed once. A structurally
valid but impossible index is rejected with `INDEX_INCONSISTENT`.

### 12.7 Identity and serialization

```text
indexId = "sha256:" + SHA-256(canonicalJson(indexPayload))
```

`canonicalJson` sorts object keys and preserves explicit array order, so the
ID covers every term, posting, position and count. `serializeIndex` writes one
canonical JSON envelope without a trailing newline:

```json
{"index":{"documents":[],"schema":"nuxt-skills-index","schemaVersion":1,"stats":{"chunkCount":0,"documentCount":0,"postingCount":0,"termCount":0,"tokenCount":0},"terms":[],"tokenizerVersion":"1"},"indexId":"sha256:<64 hex>"}
```

`parseIndex` enforces strict JSON (duplicate and prototype keys rejected),
the exact schema, every cross-field invariant, the limits, byte-for-byte
canonical form and the content-derived ID. Rebuilding the same chunks yields
byte-identical output regardless of input order, `LANG`, `LC_ALL`, `TZ` or
process. The ID is an unkeyed hash: it proves integrity relative to the
content, not authenticity.

A `tokenizerVersion` different from `TOKENIZER_VERSION` is structurally
accepted and reported; a consumer must compare it before using the postings
for queries, because terms from another version may not match.

### 12.8 Verification, reconstruction and lookup

| Function | Contract |
| --- | --- |
| `verifyIndex(index)` | Recomputes the ID and revalidates every invariant through the canonical parser; returns `{ id, documentCount, chunkCount, termCount, postingCount, tokenCount }` |
| `reconstructIndex(index, chunks)` | Rebuilds the postings from the source chunks and requires byte-identical serialization and ID; `INDEX_REBUILD_MISMATCH` otherwise |
| `lookupTerm(index, term)` | Exact lookup of one normalized term; `null` when absent |
| `lookupText(index, text, options?)` | Tokenizes (query mode by default), deduplicates by term in first-emission order and returns `{ term, found, postings }` |

### 12.9 Error codes

| Group | Codes |
| --- | --- |
| Tokenizer input | `TOKENIZER_INPUT_INVALID`, `TOKENIZER_INPUT_TOO_LARGE` |
| Build input | `INDEX_INPUT_INVALID`, `INDEX_CHUNK_INVALID`, `INDEX_DUPLICATE_CHUNK`, `INDEX_LIMIT_EXCEEDED` |
| Parsed document | `INDEX_MALFORMED_JSON`, `INDEX_NOT_CANONICAL`, `INDEX_UNKNOWN_FIELD`, `INDEX_MISSING_FIELD`, `INDEX_INVALID_FIELD`, `INDEX_DUPLICATE`, `INDEX_UNSORTED`, `INDEX_INCONSISTENT`, `INDEX_ID_MISMATCH` |
| Reconstruction | `INDEX_REBUILD_MISMATCH` |

Codes are stable; consumers match on `code`, never on the message. Messages
never include a host path.

### 12.10 Limits and security rules

| Limit | Value |
| --- | --- |
| Chunks per index | 4 096 (per document and index-wide, on build and parse) |
| Documents per index | 2 048 |
| Terms per index | 65 536 |
| Postings per index | 131 072 |
| Emitted tokens per index | 1 000 000 |
| Chunk text | 262 144 UTF-16 code units |
| Document/chunk ID | 512 characters |
| Term | 128 code points (tokenizer limit) |
| Serialized index | 64 MiB |
| JSON nesting | 16 levels |

- Chunks and serialized indexes are untrusted input: strict JSON parsing,
  exact field sets, bounded sizes and no evaluation.
- Hostile keys (`__proto__`, `constructor`, `prototype`) are rejected by the
  JSON parser and by chunk validation, before any assignment.
- The index is in memory only; it performs no filesystem or network access.
- The package keeps zero production dependencies and uses only the Node
  standard library.

### 12.11 Limitations

- No stemming, accent folding, synonym expansion or word segmentation for
  scripts without spaces. Han runs become one term.
- Case mapping and NFKC use the Unicode data of the running Node.js.
  `TOKENIZER_VERSION` pins this algorithm and the test matrix covers Node 22
  and 24; a runtime that changes a mapping requires a version review.
- Segmentation classifies the original code points before normalization, so a
  compatibility symbol that NFKC would expand to letters (for example U+338F
  `㎏`) is a separator and contributes no term. `5 ㎏` indexes `5`; `5 kg`
  indexes `5` and `kg`. Recovering such symbols would need an offset-mapping
  layer that keeps `original` exact.
- `parseIndex` verifies that token positions partition each chunk, but two
  terms can exchange positions without changing the multiset. That semantic
  forgery is not detected by the parser; `reconstructIndex` against the
  source chunks catches it.
- Chunking and persistence of the index in snapshots are later issues;
  query syntax, BM25 ranking and filters are documented in section 13.
- Positions are token indices, not character offsets, and there is no snippet
  layer in this build.
- Hashes are unkeyed: integrity, not authenticity.
- The index is built and verified in memory; there is no on-disk layout.
## 13. Query parsing and BM25 ranking (`@nuxt-skills/core`, implemented)

Status: **implemented in M1** for the MVP query grammar and versioned BM25
ranking over the inverted index. Token-budget packing is implemented in
section 14 and the CLI and MCP server in sections 4 and 5; index persistence
remains a later issue.

### 13.1 API

| Export | Purpose |
| --- | --- |
| `parseQuery(text)` | Parse query text into terms and filters; pure and locale-independent |
| `ParsedQuery` / `QueryFilters` | `{ text, terms, filters: { skill, source } }` |
| `QueryError` / `isQueryError(value)` / `QUERY_ERROR_CODES` | Typed query error, narrowing helper and stable code tuple |
| `QUERY_ERROR_EXIT_CODES` / `queryExitCode(error)` | Frozen error-to-exit-code table and lookup (all query errors are 2) |
| `QUERY_LIMITS` | `{ maxCodePoints: 512 }` |
| `rankIndex(index, query, options?)` | Rank chunks of an index for a query string or a parsed query |
| `RANKING_VERSION` / `BM25_K1` / `BM25_B` / `RANKING_LIMITS` | Ranking version (`bm25-v1`), BM25 parameters and limits |
| `roundScore(score)` | Round to six decimals with the documented rule |
| `RankingError` / `isRankingError(value)` / `RANKING_ERROR_CODES` | Typed ranking error, narrowing helper and stable code tuple |
| `RankingDocument` / `RankOptions` / `QueryHit` / `QueryResult` | Metadata, options and result types |

`parseQuery` and `rankIndex` are pure: they read no environment variable,
locale, clock or global mutable state.

### 13.2 Query grammar (MVP)

```text
query        := piece*
piece        := field-filter | free-text
field-filter := ("skill" | "source") ":" value
value        := 1..N non-whitespace characters
```

- **Terms.** Free text is tokenized with the versioned tokenizer in `query`
  mode: NFKC normalization, Unicode default lowercasing, code-aware
  identifier splitting and the fixed English stopword list. `useFetch`,
  `use-fetch` and `use_fetch` all produce `use`, `fetch` and `usefetch`.
- **Deduplication.** Terms are deduplicated keeping the first occurrence.
  The grammar is a bag of terms, not a boolean expression; repeating a term
  does not double its weight.
- **Field filters.** `skill:<name>` and `source:<id>` mirror the
  `--skill` / `--source` CLI flags and the `skill` / `source` MCP inputs.
  Each field may appear at most once; a repeated field is
  `QUERY_DUPLICATE_FILTER`, never an implicit union or intersection.
  `rankIndex` carries one source label per document; the CLI resolves
  multi-source documents for both the flag and the query filter with the
  same exact semantics (API §4.3).
- **Empty query.** Empty or whitespace-only text is valid and parses to no
  terms and no filters.
- **Rejected operators.** Quoted phrases (`"`), negation or required-term
  prefixes (`-`, `+`, `!`) and unknown `name:` operators are rejected
  instead of silently degraded. Parentheses, commas and other punctuation
  are ordinary separators.
- **URLs and drive paths.** An operator-like prefix followed by `//`
  (`https://...`) or a single letter followed by `\\` or `/` (`C:\\...`)
  is free text, so pasted text still parses.
- **Prototype keys.** `__proto__`, `prototype` and `constructor` are
  rejected as field names and as filter values with `QUERY_FORBIDDEN_KEY`.

Examples:

```text
route middleware                  -> terms route, middleware
useFetch skill:nuxt-routing        -> terms use, fetch, usefetch; skill filter
source:nuxt-docs server route      -> terms server, route; source filter
"route middleware"                -> QUERY_UNSUPPORTED_OPERATOR
-fetch                            -> QUERY_UNSUPPORTED_OPERATOR
foo:bar                           -> QUERY_UNKNOWN_FIELD
```

### 13.3 Query limits and errors

The query is limited to **512 Unicode code points**, measured in code points
(not UTF-16 code units), so an astral query of 512 code points is accepted
even though it is 1024 code units long. Over the limit is
`QUERY_TOO_LONG` with `details.length` and `details.max`.

| Code | Meaning | Exit |
| --- | --- | --- |
| `QUERY_INPUT_INVALID` | Query is not a string | 2 |
| `QUERY_TOO_LONG` | More than 512 code points | 2 |
| `QUERY_SYNTAX` | Empty filter value, `:` inside a value, control characters | 2 |
| `QUERY_UNKNOWN_FIELD` | `name:` where `name` is not `skill` or `source` | 2 |
| `QUERY_DUPLICATE_FILTER` | The same filter field appears twice | 2 |
| `QUERY_FORBIDDEN_KEY` | Prototype key as a field name or filter value | 2 |
| `QUERY_UNSUPPORTED_OPERATOR` | Quotes, `-`, `+` or `!` operator prefixes | 2 |

Every query failure is a usage error: exit code 2 (API section 2).

### 13.4 BM25 scoring

The retrieval unit returned is the **chunk**, but BM25 scores the
**document** once, using the document token count and the average document
length from the index (`stats.tokenCount / stats.documentCount`). A chunk is
a candidate only when a posting of a query term names it, and it inherits its
document's score. Several matching chunks of one document therefore tie and
are ordered by chunk ordinal.

For one query term `t` and document `D`:

```text
idf(t) = ln(1 + (N - df(t) + 0.5) / (df(t) + 0.5))
score  = idf(t) * (tf * (k1 + 1)) / (tf + k1 * (1 - b + b * |D| / avgdl))
```

| Symbol | Value |
| --- | --- |
| `k1` (`BM25_K1`) | `1.2` |
| `b` (`BM25_B`) | `0.75` |
| `N` | Indexed documents (`stats.documentCount`) |
| `df(t)` | The index's document frequency for the term |
| `tf` | Sum of the term's posting frequencies in `D` |
| `|D|` | The document's token count |
| `avgdl` | Average document length |

Multi-term queries sum each distinct term's contribution. The `1 +` IDF
variant is always positive. When `avgdl` is zero the length ratio is defined
as zero. The scoring strategy is versioned: every result carries
`rankingVersion` (`bm25-v1`).

### 13.5 Rounding, ordering and source priority

Scores are rounded to six decimals **before** sorting and output:
`Math.round(score * 1e6) / 1e6` (IEEE-754, halves round up, no epsilon).

The total order is:

1. score descending;
2. source priority descending;
3. document ID ascending by UTF-16 code unit (never `localeCompare`);
4. chunk ordinal ascending.

Ordinals are unique within a document, so the last two keys identify a
chunk. `rankIndex` verifies that no two hits compare equal and fails with
`RANKING_NOT_TOTAL_ORDER` rather than relying on sort stability.

**Source priority is caller-assigned**, not guessed from an ID, URL or path:
`documents[].sourcePriority` is a non-negative safe integer, default `0`,
higher first. A snapshot builder can derive it from provenance (for example
authored skills above references above raw source excerpts); ranking only
consumes the number.

### 13.6 Filters

`RankOptions` accepts `skill` and `source` (the documented CLI/MCP flags)
in addition to the query's `skill:` / `source:` filters. All active filters
are combined with **AND**. Filtering is applied while candidates are
collected, before scoring, sorting and limiting, and collection statistics
always come from the complete index. A filter can therefore only remove
results: the relative order of the survivors is identical to their order in
the unfiltered ranking.

### 13.7 Result shape and empty results

```json
{
  "query": "route middleware",
  "rankingVersion": "bm25-v1",
  "totalHits": 12,
  "hits": [
    {
      "chunkId": "skills/nuxt-routing/SKILL.md#0",
      "documentId": "skills/nuxt-routing/SKILL.md",
      "ordinal": 0,
      "score": 2.516441,
      "skill": "nuxt-routing",
      "source": null,
      "sourcePriority": 200
    }
  ]
}
```

`totalHits` counts hits before `limit` (default 10, range 1–50).
An empty query, an unknown term and a filter that matches nothing produce a
deterministic empty `hits` list, never an error. A filter-only query lists
every matching chunk with score `0` in tie-break order.

### 13.8 Errors

| Code | Meaning |
| --- | --- |
| `RANKING_INPUT_INVALID` | Bad options, limit, filter or hand-built query AST |
| `RANKING_INDEX_INVALID` | Index violates an invariant ranking relies on |
| `RANKING_DOCUMENT_INVALID` | Bad document metadata record |
| `RANKING_DOCUMENT_DUPLICATE` | Duplicate document metadata |
| `RANKING_NOT_TOTAL_ORDER` | Two hits compare equal; fails closed |

`QueryError` from a string query propagates unchanged.

### 13.9 Limitations

- No phrase, boolean, wildcard, prefix or negation operators in the MVP; no
  field other than `skill` and `source`.
- No stemming, accent folding or synonym expansion (inherited from the
  tokenizer).
- Ranking is lexical BM25 only; no embeddings, no learned re-ranking.
- Snippets are not implemented; provenance records, the CLI and the MCP
  server are implemented in sections 15, 4 and 5. This module returns ranked
  records only; packing consumes them in section 14.
- Source priority is supplied by the caller; ranking does not read the
  registry.
- The golden fixture is a fixture corpus, not a quality claim about the final
  corpus.

## 14. Token-budget packing (`@nuxt-skills/core`, implemented)

Status: **implemented in M1** for packing ranked hits into a token budget
with complete provenance. Snippet extraction remains a later issue; citation
formatting is section 15, and the CLI and MCP server are sections 4 and 5.

### 14.1 API

| Export | Purpose |
| --- | --- |
| `packHits(hits, options)` | Pack ranked hits into a token budget; pure and locale-independent |
| `PACK_VERSION` / `PACK_POLICY` / `PACK_SEPARATOR_TOKENS` | Algorithm version (`pack-v1`), frozen policy and separator token count |
| `PACK_LIMITS` | Budget, hit, source-ID, field and text limits |
| `PackContent` / `PackOptions` | Content/provenance record and options |
| `PackResult` / `PackedChunk` / `PackSkipped` | Result, included chunk and excluded hit records |
| `PackReason` / `PackSkipReason` | Stable result and skip reason codes |
| `PackError` / `isPackError(value)` / `PACK_ERROR_CODES` | Typed packing error, narrowing helper and stable code tuple |

`packHits` is pure: it reads no environment variable, locale, clock or global
mutable state.

### 14.2 Input

```text
packHits(hits, { maxTokens, contents })
```

- `hits` is the ranked hit list. It must be the strict total order produced by
  `rankIndex` (score descending, source priority descending, document ID
  ascending by UTF-16 code unit, chunk ordinal ascending); an inverted or
  equal pair is `PACK_HIT_ORDER_INVALID` rather than silently repacked.
- `contents` supplies the text and provenance of each chunk ID:
  `{ chunkId, text, sourceIds, licence }`. `sourceIds` may be empty for
  authored content; a licence and the chunk ID are always required. Source
  IDs are sorted and deduplicated in the output, so their input order does
  not matter; duplicates are rejected.
- Every hit needs one content record (`PACK_CONTENT_MISSING`). Extra content
  records are validated and then ignored.
- A hit carries `chunkId` and `documentId` (required labels), `ordinal`
  (non-negative safe integer), `score` (finite number), `skill` and `source`
  (optional nullable labels) and `sourcePriority` (non-negative safe integer,
  default 0).

### 14.3 Token accounting

The cost of one included chunk is content plus a documented provenance
overhead, counted with the versioned tokenizer in `index` mode (all emitted
tokens count; `query` mode would drop stopwords and undercount):

```text
TOKEN(value) = tokenize(value, { mode: "index" }).length

content    = TOKEN(text)
chunkId    = TOKEN(chunkId)
licence    = TOKEN(licence)
sourceIds  = sum(TOKEN(sourceId) for sourceId in sorted unique sourceIds)
separators = PACK_SEPARATOR_TOKENS * (sourceIds.length + 1)
overhead   = chunkId + licence + sourceIds + separators
total      = content + overhead
```

The separators are one token per source ID (the delimiter before it in the
provenance prefix) plus one token separating the record from the next. The
other hit fields (document ID, ordinal, score, skill, source, source
priority) are metadata copied from the ranked hit and cost zero under this
formula. Every packed record exposes `contentTokens`, `overheadTokens`,
`totalTokens` and the `overhead` breakdown, so a consumer can recompute the
cost; no term is estimated.

This is an accounting contract, not a measurement of a concrete renderer:
the future CLI/MCP formatter must fit in it or bump `PACK_VERSION` with a new
formula.

### 14.4 Selection and budget invariant

Hits are visited once, in the given order. A chunk is included only when its
total cost is less than or equal to the tokens still remaining; otherwise it
is skipped and the walk continues. The packed list is therefore a
subsequence of the ranking: no reordering and no look-ahead. Greedy is not
optimal (a skipped large chunk can leave room for several smaller, lower
ranked ones), and that is the documented policy.

Invariant: let `remaining` start at `maxTokens >= 1` and `included` be empty.
A chunk is included only if `cost <= remaining`, and then
`remaining := remaining - cost`. By induction `remaining >= 0` after every
step and `remaining + sum(included) = maxTokens`, so `sum(included)` never
exceeds the budget for any input. Since `remaining` never exceeds
`maxTokens`, a chunk costing more than the whole budget is never included,
whatever its position. A chunk is emitted whole or not at all.

Each excluded hit is reported in `skipped` with its cost, the remaining
budget at that point and a reason: `CHUNK_TOO_LARGE` when the chunk costs more
than the whole budget (it can never fit) or `BUDGET_EXHAUSTED` when it would
fit the budget but not what is left.

### 14.5 Result shape and reason codes

```json
{
  "packVersion": "pack-v1",
  "maxTokens": 128,
  "usedTokens": 23,
  "remainingTokens": 105,
  "totalHits": 1,
  "packedCount": 1,
  "reason": "PACKED",
  "packed": [
    {
      "chunkId": "skills/nuxt-routing/SKILL.md#0",
      "documentId": "skills/nuxt-routing/SKILL.md",
      "ordinal": 0,
      "score": 2.516441,
      "skill": "nuxt-routing",
      "source": null,
      "sourcePriority": 200,
      "sourceIds": ["nuxt-docs", "vue-router-docs"],
      "licence": "MIT",
      "contentTokens": 5,
      "overheadTokens": 18,
      "totalTokens": 23,
      "overhead": { "chunkId": 7, "licence": 1, "sourceIds": 7, "separators": 3 },
      "text": "Pages map files to routes."
    }
  ],
  "skipped": []
}
```

| `reason` | Meaning |
| --- | --- |
| `PACKED` | At least one chunk was included |
| `NO_HITS` | The hit list was empty; nothing to pack |
| `BUDGET_INSUFFICIENT` | There were hits but none fit; `packed` is empty |

`BUDGET_INSUFFICIENT` is the zero-chunk outcome: the result never contains
partial content. `usedTokens` equals the sum of `packed[].totalTokens` and
`remainingTokens` equals `maxTokens - usedTokens`.

### 14.6 Determinism

The packer reads no locale, environment, clock or global mutable state.
Strings compare by UTF-16 code unit (never `localeCompare`), source IDs are
sorted before costing and output, records are built in a fixed field order,
and the order of the `contents` array does not matter. The same logical input
produces byte-identical output across processes, locales and time zones.

### 14.7 Limits

| Limit | Value |
| --- | --- |
| Budget (`maxTokens`) | 1–32000 (the CLI range is 64–32000) |
| Hits per call | 50 |
| Source IDs per chunk | 64 |
| Identifier, source ID or licence | 512 UTF-16 code units |
| Chunk text | 1048576 UTF-16 code units |

### 14.8 Errors

| Code | Meaning |
| --- | --- |
| `PACK_INPUT_INVALID` | Hits or contents not arrays, unknown option, too many hits |
| `PACK_BUDGET_INVALID` | Missing, zero, negative, non-integer, non-finite or too large budget |
| `PACK_HIT_INVALID` | Malformed hit record |
| `PACK_HIT_DUPLICATE` | The same chunk ID appears twice in `hits` |
| `PACK_HIT_ORDER_INVALID` | Hits are not in strict ranking order |
| `PACK_CONTENT_INVALID` | Malformed content record |
| `PACK_CONTENT_DUPLICATE` | Two content records for one chunk ID |
| `PACK_CONTENT_MISSING` | A hit has no content record |

### 14.9 Golden fixture

`packages/core/test/fixtures/golden/pack-routing.json` is generated from real
code over the same fixture corpus as the search golden. For six queries it
stores the pack result at budgets 128, 64, 32 and 1, plus one exact-boundary
case (the first packed chunk's cost of the first query). Provenance records
each corpus document's ID, origin, synthetic flag, SHA-256, parsed source IDs
and licence, the pack/ranking/tokenizer versions, the policy, the budgets and
the index ID. Regeneration uses the shared reviewed protocol from
section 6: `UPDATE_GOLDEN=1 npm test -w @nuxt-skills/core` writes a review diff
and fails; rerun with `UPDATE_GOLDEN=1 ACCEPT_GOLDEN=1` after reviewing it.
The normal test compares the whole file byte for byte.

### 14.10 Limitations

- The overhead formula is an accounting contract for the documented
  provenance prefix, not a byte-exact measurement of the renderer: the CLI
  and MCP consume it (sections 4.3 and 5.2) but do not prove it byte for byte.
- Costs depend on the tokenizer contract of the same build (API §12). The
  golden records `tokenizerVersion`; a tokenizer change changes costs even
  under the same `PACK_VERSION`.
- Packing validates hit shape and order but trusts the caller's metadata: it
  does not rebuild the index or resolve provenance from the registry.
- Greedy selection is not optimal and never reorders; a lower-ranked small
  chunk can be included after a higher-ranked one was skipped.
- Snippet extraction and index persistence remain later issues; citation
  formatting and provenance resolution are section 15, and CLI/MCP rendering
  is in sections 4 and 5.
## 15. Provenance resolution and citations (`@nuxt-skills/core`, implemented)

Status: **implemented in M1** for resolving one source ID against a
validated registry plus lockfile or snapshot pins, producing the canonical
record and a stable citation, and returning content only with its licence.
The CLI renders the record and lists the units derived from a source
(section 4.5), and the MCP server exposes it through `get_source` and the
source resource (§5.2–5.3).

### 15.1 API

| Export | Purpose |
| --- | --- |
| `resolveSource(id, { registry, pins })` | Resolve one source to its canonical record; `pins` is `lock.sources` or `snapshot.sources` |
| `serializeSourceProvenance(record)` | Compact JSON record in the fixed field order below |
| `formatSourceCitation(record)` | Canonical one-line citation |
| `parseSourceCitation(text)` | Strict parser that only accepts canonical citations |
| `formatCitedContent(record, content)` | Content plus its citation and licence, fail closed |
| `provenanceExitCode(error)` | Exit code for a known error (1 when unexpected) |
| `ProvenanceError`, `isProvenanceError(value)` | Typed error and narrowing helper |
| `PROVENANCE_ERROR_CODES`, `PROVENANCE_ERROR_EXIT_CODES`, `PROVENANCE_EXIT_CODES` | Frozen code tuple and documented exit-code tables |
| `PROVENANCE_LIMITS`, `PROVENANCE_CITATION_VERSION` | Hard limits and the citation version tag |
| `PROVENANCE_RECORD_FIELDS`, `PROVENANCE_CITATION_FIELDS` | Frozen field-order tuples |
| `SourceProvenance`, `CitedContent`, `ProvenancePin`, `ProvenanceInput` | Domain types |

### 15.2 Record

A record has exactly eight fields, always in this order:

```text
id · title · url · version · commit · licence · retrievedAt · contentSha256
```

| Field | Origin | Rule |
| --- | --- | --- |
| `id` | registry | Lowercase slug, at most 64 characters |
| `title` | registry | Non-empty trimmed text, at most 200 characters |
| `url` | registry | Canonical public HTTPS URL, as in section 9.2 |
| `version` | pin | Non-empty trimmed text, at most 128 characters |
| `commit` | pin | Full 40-hex commit, or `null` without a repository |
| `licence` | registry `license` | SPDX-shaped expression, at most 128 characters |
| `retrievedAt` | pin | Real ISO-8601 calendar date (`YYYY-MM-DD`) |
| `contentSha256` | pin | 64 lowercase hexadecimal characters |

`serializeSourceProvenance` emits exactly those fields as compact JSON in
that order, with no trailing newline:

```json
{"id":"nuxt-docs","title":"Nuxt documentation","url":"https://nuxt.com/docs","version":"4.2.0","commit":"4d3b1f0c9a8e7d6c5b4a39281706f5e4d3c2b1a0","licence":"CC-BY-4.0","retrievedAt":"2026-12-01","contentSha256":"842b9dd891e339712fe5fc9ac0db07293e026a922f5021a5aa383816ae72d21c"}
```

`resolveSource` revalidates every registry entry and pin in the context, not
only the requested one. It validates the registry fields a record exposes
(`id`, `title`, `url`, `license`), the registry identity coherence
(`sources` sorted and unique, `sourceIds` matching in order) and every pin
field it consumes. The registry parser (section 9) remains the owner of the
rest of the declaration schema. An unknown ID never falls back to another
source and a declared source without a pin never returns partial metadata.

### 15.3 Citation

The citation is one line with a fixed field order:

```text
nuxt-skills-source-v1 | id=<id> | title=<title> | url=<url> | version=<version> | commit=<commit|none> | licence=<licence> | retrieved=<YYYY-MM-DD> | content=sha256:<contentSha256>
```

A source without a repository renders `commit=none`. A literal backslash is
escaped as `\\` and a literal pipe as `\|`; every other character is emitted
verbatim. Example:

```text
nuxt-skills-source-v1 | id=nuxt-docs | title=Nuxt documentation | url=https://nuxt.com/docs | version=4.2.0 | commit=4d3b1f0c9a8e7d6c5b4a39281706f5e4d3c2b1a0 | licence=CC-BY-4.0 | retrieved=2026-12-01 | content=sha256:842b9dd891e339712fe5fc9ac0db07293e026a922f5021a5aa383816ae72d21c
```

`parseSourceCitation` rejects a wrong version tag, missing, extra,
duplicated or reordered fields, invalid escapes, invalid values and any text
that is not byte-identical to the canonical serialization of the record it
parses. `parseSourceCitation(formatSourceCitation(record))` round-trips to an
equal record and re-formats to the same bytes.

### 15.4 Content and licence fail-closed

`formatCitedContent(record, content)` returns a frozen
`{ citation, licence, content, text }` where `text` is the citation, one LF
and the content unchanged. Content is never returned without a usable
licence:

| Condition | Error | Exit |
| --- | --- | --- |
| Licence missing, `null`, empty or blank | `PROVENANCE_LICENCE_MISSING` | 4 |
| Licence classified as blocked (unknown, proprietary) | `PROVENANCE_LICENCE_BLOCKED` | 4 |
| Content is not a string or contains NUL | `PROVENANCE_CONTENT_INVALID` | 2 |
| Content exceeds 1 048 576 UTF-16 code units | `PROVENANCE_CONTENT_TOO_LARGE` | 2 |

### 15.5 Error codes and exit codes

| Code | Exit | Meaning |
| --- | --- | --- |
| `PROVENANCE_INPUT_INVALID` | 2 | Malformed source ID or resolution context |
| `PROVENANCE_SOURCE_UNKNOWN` | 4 | The ID is not declared; `sourceId` and the message carry the offending ID |
| `PROVENANCE_REGISTRY_INVALID` | 4 | Malformed registry, entry, URL or identity coherence |
| `PROVENANCE_PIN_INVALID` | 4 | Malformed pin, or a pin without a registry source |
| `PROVENANCE_PIN_MISSING` | 4 | A declared source has no pinned entry |
| `PROVENANCE_PIN_DUPLICATE` | 4 | The same source ID is pinned twice |
| `PROVENANCE_RECORD_INVALID` | 4 | Record shape, field, value or key is invalid |
| `PROVENANCE_CITATION_INVALID` | 4 | Citation is not canonical or not parseable |
| `PROVENANCE_LICENCE_MISSING` | 4 | Content requested without a licence |
| `PROVENANCE_LICENCE_BLOCKED` | 4 | Content requested under a blocked licence |
| `PROVENANCE_CONTENT_INVALID` | 2 | Content is not a valid text argument |
| `PROVENANCE_CONTENT_TOO_LARGE` | 2 | Content exceeds the documented limit |

Codes are stable; consumers match on `code`, never on the message. Messages
never include an absolute host path or environment data.

### 15.6 Limits and security rules

| Limit | Value |
| --- | --- |
| Source ID | 64 characters |
| Title | 200 characters |
| URL | 512 characters |
| Version / licence | 128 characters each |
| Registry sources / pins | 128 each |
| Citation | 4 096 characters |
| Content | 1 048 576 UTF-16 code units |

- Registry and pins are untrusted input. They are validated field by field
  into frozen values and never evaluated.
- Hostile keys (`__proto__`, `constructor`, `prototype`) are rejected in registry and pin IDs and in records; lookups use `Map`, never prototype chains.
- URLs must be canonical public HTTPS URLs without credentials or ports.
- The module reads no clock, locale, environment variable, current directory
  or home directory. Output contains only validated registry and pin values,
  and string comparison is UTF-16 code-unit order, never `localeCompare`.
- A record or citation with an extra, missing, non-enumerable or symbol key
  is rejected; a value over a limit is rejected whole, never truncated.

### 15.7 Limitations

- Provenance does not read files, verify locked content or list the units
  derived from a source. Callers pass a registry and pins they already
  loaded and verified; `verifyLockedContent` (section 9.5) remains the
  content-integrity check.
- The MCP server renders the record through `get_source` and the source
  resource (§5.2–5.3); the CLI renders it and the derived units in section
  4.5. This section fixes the core record, citation and fail-closed content
  contract they consume.
- Hashes are unkeyed. A consistent record proves integrity relative to the
  locked digests, not authenticity; signatures and trusted distribution are
  later milestones.
- The citation is a machine-stable one-line format, not a final
  human-prose bibliography.

## 16. Core public API surface and stability (`@nuxt-skills/core`, implemented)

Status: **implemented in M1**. This section freezes the public surface of
`@nuxt-skills/core` and documents how it may change. The exact,
machine-readable list is `packages/core/api/public-api.json`; the tables in
sections 8–15 summarize it.

### 16.1 One entry point

- `packages/core/src/index.ts` is the only public entry point. It contains
  explicit export lists grouped by domain; it never uses `export *` and
  never re-exports a module wholesale.
- The package `exports` map exposes exactly `.` (the built entry point) and
  `./public-api.json` (the frozen contract). Deep imports such as
  `@nuxt-skills/core/dist/registry.js` fail with
  `ERR_PACKAGE_PATH_NOT_EXPORTED`.
- Internal modules, test support and file-private helpers are implementation
  details. They are not importable and their names do not appear in the
  contract.

### 16.2 Frozen inventory (API version 1.3.0)

The contract has **410 exported names**: **232** have a runtime value
(216 value-only plus 16 classes, which are also types) and **178** are
type-only. The 20 documented groups are:

| Group | Exports | Domain |
| --- | --- | --- |
| `schema` | 9 | Knowledge schema descriptor and version helpers |
| `content-types` | 7 | Skills, references, corpus, ownership and limits |
| `content-errors` | 7 | Content error codes, typed error and narrowing helper |
| `content` | 4 | Frontmatter subset parsing and confined corpus loading |
| `hash` | 9 | SHA-256, text normalization and text/binary classification |
| `registry` | 37 | Source registry, lockfile, licence policy and locked content |
| `json` | 14 | Canonical JSON and strict JSON parsing |
| `fs-safe` | 24 | Confined paths, bounded no-follow reads and durable writes |
| `snapshot` | 53 | Immutable content-addressed snapshot store |
| `config` | 29 | Configuration precedence, paths and storage hash |
| `session` | 21 | Session document, pinning and atomic activation |
| `tokenizer` | 14 | Code-aware deterministic tokenization |
| `index` | 30 | Content-addressed inverted index |
| `query` | 13 | Strict MVP query parser and exit codes |
| `ranking` | 17 | Versioned BM25 ranking |
| `pack` | 20 | Token-budget packing with provenance |
| `provenance` | 24 | Source records, citations and cited content |
| `snapshot-context` | 23 | Session-pinned snapshot context shared by the CLI and MCP |
| `retrieval` | 8 | Shared chunking, document metadata and BM25 search for CLI, MCP, eval and benchmark |
| `observability` | 47 | Structured local logs, metrics, spans, catalogs, redaction and sinks |

### 16.3 Stability promise

The API version (`apiVersion`) follows SemVer and is independent of the npm
package version:

- **MAJOR**: an export is removed or renamed, or its signature, documented
  value or type changes incompatibly.
- **MINOR**: an export is added; existing exports keep their contract.
- **PATCH**: a compatible correction that changes no exported signature,
  documented value or type.

Within a major version no documented export is removed, renamed or changed
incompatibly. Error `code` values, frozen constant tuples, canonical
serialization formats and the frozen exit-code tables are part of the
contract, not implementation details.

### 16.4 Changing the public API

1. Change `src/index.ts` inside an existing `@public-api-group` block with an
   explicit export list.
2. Choose the next `apiVersion` with the SemVer rule above.
3. Run
   `UPDATE_PUBLIC_API=1 PUBLIC_API_VERSION=<next> npm test -w @nuxt-skills/core`.
   The run rewrites `api/public-api.json` and fails on purpose.
4. Add a `## <next>` section to `packages/core/API-CHANGELOG.md` naming every
   added, removed or changed export.
5. Update this section, run the full suite and include the contract diff in
   the pull request.

### 16.5 Packaging contract

`npm pack` ships only `dist/*.js`, `dist/*.d.ts`, `api/public-api.json`,
`package.json`, `README.md` and `LICENSE`. Tests, fixtures, TypeScript
sources, source maps and internal documentation are never packed.

### 16.6 Verification

`packages/core/test/public-api.test.mjs` asserts the exact export list in
both directions (missing and extra names are reported), each export kind,
group and signature fingerprint, the replayed version history and changelog,
and the absence of internal or test-support exports. It then runs a real
`npm pack`, extracts the tarball into a temporary consumer outside the
repository and, from that installed artifact only, imports every declared
export, type-checks every declared type and runs the full offline pipeline:
corpus load → registry/lockfile → snapshot build and verify → index →
query/ranking → packing → provenance citation. The consumer must resolve its
own `node_modules` copy, never the workspace source.

### 16.7 Limitations

- Fingerprints are structural: the TypeScript declaration text plus the
  runtime shape and value. They catch a changed signature or constant, not a
  behavior change hidden behind an unchanged signature; behavioral tests
  cover the latter.
- The contract proves the artifact's own consistency, not authenticity: the
  hashes are unkeyed, as in sections 9 and 10.
- Runtime evidence is Linux-only; the M4 CI matrix ran the advisory macOS and
  Windows legs and they are red and untriaged (TESTING.md §3), so neither
  platform is claimed.

## 17. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [REQUIREMENTS.md](REQUIREMENTS.md) (`REQ-F-003`, `REQ-F-004`, `REQ-F-005`, `REQ-F-011`, `REQ-F-013`, `REQ-F-017`, `REQ-F-018`)
- [TESTING.md](TESTING.md)
- [ADR-0002](adr/0002-shared-ts-core-for-cli-and-mcp.md), [ADR-0004](adr/0004-deterministic-lexical-retrieval.md), [ADR-0005](adr/0005-read-only-mcp-mvp.md)