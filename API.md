# API

Status: **mixed**. The `@nuxt-skills/core` content model (section 8) and the
source registry and lockfile (section 9) are implemented and tested. The CLI
and MCP surfaces remain planned: this file is the M0 contract proposal for
them and they are not implemented yet. When M2 and M3 land, those sections
are updated with verified behavior.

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

## 8. Core content model (`@nuxt-skills/core`, implemented)

Status: **implemented in M1**. This section documents the content-model API
of `@nuxt-skills/core`. It is not a CLI or MCP surface; those remain planned
as described above.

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
- The package keeps zero production dependencies and uses only the Node
  standard library.

### 8.9 Verification and limits

`npm test -w @nuxt-skills/core` exercises the built JavaScript: the fixture
corpus, every required field, stable codes and details, unsupported YAML
syntax, duplicate ownership, path attacks, symlinks, encoding and size
limits, CRLF, determinism and inert hostile content.

Source-ID resolution against `sources/registry.toml` is implemented by the
registry API in section 9. Licence policy enforcement at snapshot time,
snapshots, indexing, ranking, the CLI and MCP remain tracked by their own
milestone issues.

## 9. Source registry and lockfile (`@nuxt-skills/core`, implemented)

Status: **implemented in M1** for declarations, lockfile correspondence,
SHA-256 hashing and verification of locked content. Fetching upstream content
and the maintainer ingestion workflow are not implemented; the registry is
read-only data.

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
produce a consistent pair. Signatures, trusted distribution and snapshot
identity are separate, later concerns (see PROVENANCE.md and the snapshot
milestone).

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

Not implemented here: network fetching, the maintainer ingestion workflow,
snapshot storage, indexing, ranking, the CLI and MCP. They are tracked by
their own milestone issues.

## 10. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [REQUIREMENTS.md](REQUIREMENTS.md) (`REQ-F-003`, `REQ-F-004`, `REQ-F-011`, `REQ-F-013`, `REQ-F-017`)
- [TESTING.md](TESTING.md)
- [ADR-0002](adr/0002-shared-ts-core-for-cli-and-mcp.md), [ADR-0005](adr/0005-read-only-mcp-mvp.md)