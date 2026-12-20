# Architecture

Status: specified in M0 and implemented across M1–M5; the `0.1.0`
release candidate is prepared and the `v0.1.0` tag is still pending the
remote steps of ISS-M4-008. This document describes the MVP architecture and
the invariants the implementation must preserve. The per-section notes record
what actually exists; anything still missing is marked as planned.

## 1. Context

AI agents working on Nuxt fullstack projects need accurate, versioned,
source-attributed knowledge that fits a context budget. They also need a
stable way to retrieve that knowledge offline and through the MCP protocol
without giving the model write access to the developer's machine.

Nuxt Super Skills provides:

- a router skill that decides which domain skill owns a question;
- domain skills with long-form references;
- a provenance registry for every consulted source;
- a deterministic lexical index over immutable snapshots;
- a CLI for humans and agents;
- a read-only MCP server for MCP-capable hosts.

Primary users are AI agents (through skills, AGENTS.md and MCP), Nuxt
developers (through the CLI) and maintainers of the knowledge pack.

## 2. Design principles

1. **Router first.** One entry point dispatches; domain skills own topics.
   There is no mega-skill that duplicates every domain.
2. **Content and mechanism are separate.** Knowledge lives in versioned
   content; retrieval, indexing and interfaces are generic mechanisms.
3. **Snapshot, don't mutate.** Installed knowledge is immutable and
   content-addressed. Sessions pin a snapshot.
4. **Provenance is part of the answer.** A retrieved unit without a source ID,
   licence and version is invalid.
5. **Offline by default.** Query, get and MCP requests never require the
   network. Only an explicit maintainer or update flow may fetch.
6. **Deterministic retrieval, honest LLM limits.** The same snapshot, query
   and options produce byte-identical output. Model responses are not claimed
   to be deterministic.
7. **Least authority.** The MCP server is read-only. Source content is data,
   never instructions.
8. **Verify before claim.** Adapters and hosts are declared supported only
   after the matrix in HARNESSES.md records evidence.

## 3. Layers

```text
┌──────────────────────────────────────────────────────────────────────┐
│ Distribution  npm packages · docs/public · docs/internal · releases  │
├──────────────────────────────────────────────────────────────────────┤
│ Adapters      skills dirs · AGENTS.md/CLAUDE.md/GEMINI.md · MCP config │
├──────────────────────────────────────────────────────────────────────┤
│ Interfaces    nuxt-skills CLI            read-only MCP server (stdio) │
├──────────────────────────────────────────────────────────────────────┤
│ Core          config · registry · snapshot · session · tokenizer      │
│               index · query · ranking · packing · provenance · fs-safe│
├──────────────────────────────────────────────────────────────────────┤
│ Content       skills/ · references/ · sources/registry.toml · snapshots│
└──────────────────────────────────────────────────────────────────────┘
```

Dependency rule: arrows point downward only. Content does not import code;
core does not import CLI or MCP; interfaces do not import adapters; adapters
may import core and interface entry points but not the reverse.

## 4. Components

### 4.1 Content layer

- `skills/SKILL.md` is the router. It lists domains, triggers, ownership
  boundaries and when to consult a reference.
- `skills/<domain>/SKILL.md` is a domain skill with frontmatter
  (`name`, `description`, trigger phrases in English and Spanish) and a short
  operating guide.
- `references/<domain>/<topic>.md` holds long-form knowledge. Every reference
  declares `sources:`, `license:` and `last_verified:` metadata.
- `sources/registry.toml` declares sources; `sources/registry.lock.json`
  pins version, commit, retrieval date and content hash. The locked files
  live under `sources/content/<source>/`.
- The package is canonical content in the main repository: the router,
  eight domain skills (`nuxt-routing`, `nuxt-data`, `nuxt-rendering`,
  `nuxt-server`, `nuxt-testing`, `nuxt-deployment`, `nuxt-modules`,
  `nuxt-content`), one reference per domain and an eight-source registry
  (Nuxt docs and source, Vue, Vue Router, Nitro, Vitest, Playwright, Nuxt
  Content). Because it was prepared offline, declarations omit
  `repo` and the lockfile records `version: "unpinned"` without a `commit`:
  the documented schema does not require one for a source without a
  repository and without `pinned-commit`. No upstream version, commit or
  hash is invented; locked hashes cover the local digest content under
  `sources/content/<source>/`.
- `snapshots/` is generated and never edited by hand. Each snapshot is an
  immutable directory `sha256-<64 hex>/` keyed by `sha256:<64 hex>`, the
  SHA-256 of its canonical manifest. `manifest.json` pins the schema, every
  source (version, commit, retrieval date, content hash, path, URL, licence)
  and every unit (path, kind, exact-byte hash, size, text flag, source IDs,
  licence). `meta.json` (creation time, tool version) is operational and
  excluded from the ID. Builds stage in `.staging/` on the same filesystem,
  fsync, verify, then rename atomically; an existing ID is never overwritten.
  Verification recomputes the ID, every unit hash and size, and the
  registry/lockfile/corpus provenance. The CLI and MCP read pinned snapshots
  through the shared context (API.md §10.10); signatures, trusted distribution
  and garbage collection are later milestones. The exact contract is in
  [API.md](API.md) §10.

### 4.2 Core layer (`@nuxt-skills/core`)

| Module | Responsibility |
| --- | --- |
| `config` | Resolve configuration precedence, paths and storage hash (implemented) |
| `registry` | Load and validate source declarations and lock entries (implemented) |
| `content` | Parse skills/references metadata and build knowledge units (implemented) |
| `snapshot` | Build, verify and read immutable snapshots (implemented; garbage collection is planned) |
| `session` | Verify, pin and atomically activate a project session (implemented) |
| `tokenizer` | Deterministic Unicode-aware tokens, identifier splitting and stopwords (implemented) |
| `index-builder` | Content-addressed inverted index from chunks (implemented) |
| `query` | Parse a query, retrieve candidates and apply filters (implemented) |
| `ranking` | Versioned BM25-style scoring with stable tie-breakers (implemented) |
| `pack` | Fit ranked chunks into a token budget with provenance overhead (implemented) |
| `provenance` | Resolve source records into canonical citations and licence-bearing content (implemented) |
| `observability` | Structured local logs, metrics and spans with redaction (implemented) |
| `fs-safe` | Confined path resolution, size limits and symlink policy (implemented) |
| `json` | Canonical JSON serialization for hashes and output (implemented) |

Every module in this table is implemented and tested in the main repository
as of M4 (the core in M1, observability in M4-004).

The public boundary of the core is exactly `packages/core/src/index.ts`: it
re-exports an explicit, grouped list of names and the package `exports` map
exposes only the entry point and `./public-api.json`. Internal modules and
test support are not importable. The frozen contract
(`packages/core/api/public-api.json`) carries a SemVer `apiVersion`
independent of the npm package version, and the stability promise and change
process are documented in [API.md](API.md) §16. A change to an export without
a matching contract version and changelog entry fails
`packages/core/test/public-api.test.mjs`, which also packs and consumes the
real tarball outside the repository.
Paths: home `<OS home>/.nuxt-skills`, user config `<home>/config.toml`,
project config `<project>/nuxt-skills.toml`, session
`<project>/.nuxt-skills/session.json` and snapshot store
`<home>/snapshots`. Precedence is explicit overrides > environment
(`NUXT_SKILLS_HOME`, `NUXT_SKILLS_SNAPSHOT`) > project config > user config >
defaults. The session document is canonical JSON with `schemaVersion`,
`snapshotId`, `createdAt`, `toolVersion` and `configHash`; activation verifies
the target snapshot and atomically renames an exclusive temporary file.

Tokenization is NFKC-normalized, lowercased with the Unicode default mapping
(never a locale one), split on case and digit boundaries, and preserves the
original surface form with offsets. The inverted index is built from chunks,
sorts documents, terms and postings by content, and carries a content-derived
`sha256:` ID over its canonical JSON payload; rebuilding the same input is
byte-identical. Query parsing, versioned BM25 ranking and token-budget
packing are implemented in M1. The exact contracts are in [API.md](API.md)
§11, §12, §13 and §14.

### 4.3 Interface layer

- `@nuxt-skills/cli` installs the `nuxt-skills` binary. Commands are listed
  in API.md. The CLI owns argument parsing, human rendering, JSON output and
  exit codes; business logic stays in core. M2-001 implements the skeleton
  (API.md §4.0): strict parsing of the global options with input bounds, the
  versioned JSON envelope and its structural validator, human help/version/
  error rendering and the single frozen 0–6 exit-code table with a total
  mapping from the error classes. A static policy test proves the skeleton
  imports only Node builtins, its own modules and the public core entry
  point, so no retrieval logic can live in it. M2-002 adds `init` and
  M2-003 adds `list`, `get` and `search` (API.md §4.2–4.4): they resolve the
  session pin, verify exactly the pinned snapshot, read its units through
  the core filesystem helpers, build the index and run the core query,
  ranking, packing and provenance pipeline, then render human or JSON output.
  M2-004 adds `source` (the pinned provenance record plus its derived units)
  and `snapshot` (list, show, verify and activate; API.md §4.5–4.6):
  activation fully verifies the target before atomically replacing the
  session file, never writes to a snapshot and never rewrites the project
  configuration. M2-005 adds `update` (install a verified local bundle,
  optionally activate it; API.md §4.7) and M2-006 adds `verify` (the pinned
  snapshot or every installed one, with a bounded failure report) and
  `doctor` (read-only environment diagnosis with exact remediation
  commands; API.md §4.8–4.9). M2-007 freezes the output contract: a JSON
  Schema for the envelope and every command data shape, the executed
  error-class table and a reviewed inventory hash (API.md §3 and §7, change
  process in `packages/cli/CONTRACT-CHANGELOG.md`). M3-007 adds `adapter`
  and M3-001 `mcp`, so every command in API.md §4 is implemented.
- `@nuxt-skills/mcp` exposes read-only tools and resources over stdio. It
  validates requests, enforces limits, calls core and serializes responses.
  It has no write tool, no shell tool and no sampling/elicitation. M3-001
  implements the skeleton: newline-delimited JSON-RPC framing with bounded
  parsing (1 MiB per message, depth 32), protocol-version negotiation for the
  documented MCP revisions, tools and resources capabilities only and a
  clean EOF/signal shutdown (API §5). M3-002 pins the session snapshot once
  at startup - through the same core context the CLI uses - and registers the
  six read-only tools `search_docs`, `get_doc`, `list_skills`,
  `list_sources`, `get_source` and `snapshot_info`; every content response
  carries source IDs, licence and canonical citations, and no tool writes,
  executes or connects. M3-003 serves the pinned snapshot as
  `nuxt-skills://` resources (`resources/list` and `resources/read`): skill
  and reference documents, source provenance records and the snapshot
  manifest, each with MIME type, size and provenance, strictly parsed and
  confined to the manifest. M3-004 fixes the isolation model: one server
  instance pins one snapshot, clients on that instance share it, and
  separate instances or processes are isolated; the stdio loop dispatches
  one message at a time and responses correlate by JSON-RPC id. M3-006
  freezes the wire contract (initialize, tools, resources and error codes)
  in `packages/mcp/contracts/v1/` with a reviewed `apiVersion` and the
  change process of `packages/mcp/CONTRACT-CHANGELOG.md`. The CLI reaches it
  through `nuxt-skills mcp`. M3-005 hardens the protocol against adversarial
  input (pre-parse depth scanning, bounded echoes and the limits of API.md
  §5.4).

### 4.4 Adapter layer (`@nuxt-skills/adapters`)

Adapters detect a host and can install up to three integration surfaces:
skills (when the caller provides a skill source), instruction files and MCP
configuration. Installs are idempotent, merge instead of overwrite, and are
reversible. The host matrix
and claimed capabilities live in HARNESSES.md; unverified combinations are
reported as experimental, not supported.

M3-007 implements the layer in `@nuxt-skills/adapters`:

- **Capability matrix.** One frozen record per host (OpenCode, Claude Code,
  Codex CLI, Gemini CLI) declares its skills directory, instruction file, MCP
  file/format/key path, supported surfaces and detection paths. The level is
  the highest one with evidence and is never raised by code alone.
- **Read-only detection.** `lstat` evidence plus bounded, no-follow UTF-8
  reads; a symlinked component is reported, never followed, and detection
  writes nothing. `installed` is reported only for managed content: an
  instruction block whose marker, body hash and host are valid, or the exact
  declared MCP entry (never a skills directory or a foreign entry).
- **Merge, not rewrite.** The instruction block is delimited by versioned
  markers carrying the tool version, host and body hash; the MCP entry is
  spliced into the original JSONC/TOML text so unrelated content, comments
  and formatting survive. Merges are pure functions and return collisions
  instead of guessing; an unmanaged collision needs an explicit `force`.
- **Atomic and reversible.** Writes use a temporary file, fsync and rename
  after re-verifying the planned bytes; the original bytes are stored
  content-addressed under `<home>/adapters/<host>/` before the first write,
  an install journal allows crash recovery, a failure rolls back, and
  uninstall restores the original file byte for byte. Manifest paths are
  portable POSIX paths (drive-letter and UNC paths are accepted on read). A
  directory fsync failure is reported, not ignored. After a forced install
  over drifted content the recorded original is refreshed, so uninstall
  restores the bytes that existed before the force, user edits included.
- **No secrets, no network.** Generated entries contain the command and its
  arguments only; no environment value is ever written, and the layer never
  opens a socket.

M3-008 adds the evidence ledger behind those levels (`HOST_VERIFICATION` in
`packages/adapters/src/verification.ts`) and the host matrix suite
(`packages/adapters/test/hosts.test.mjs`): an L2 or higher claim is rejected
without a host version, exact command, transcript, date and environment, and a
host upgrade that breaks the recorded handshake demotes the row to L1 and
returns the `RISK-009` incident to open. Claude Code is the only host with L2
evidence (the real host loaded the installed MCP entry and completed
`initialize` + `tools/list`); the rest stay L0/L1 and L3 is not claimed.

### 4.5 Distribution layer

- npm packages: `@nuxt-skills/core`, `@nuxt-skills/content`,
  `@nuxt-skills/cli`, `@nuxt-skills/mcp` and `@nuxt-skills/adapters`.
  The content package carries the verified canonical snapshot (manifest,
  meta, units, sources registry/lock/content) built from this repository's
  `skills/`, `references/` and `sources/`; the CLI depends on it, so
  `init` and `update` install and pin that snapshot offline. The snapshot
  store under `snapshots/` stays a local generated artifact.
- Public documentation in this repository.
- Private engineering documentation in `docs/internal`.
- Release artifacts with checksums and provenance; see RELEASE.md.

## 5. Data model

```text
SnapshotSourcePin                 one pinned source in a manifest
  id            stable source slug, unique in the snapshot
  version       upstream version or "unpinned"
  commit        upstream commit, or null
  retrievedAt   ISO-8601 retrieval date
  contentSha256 aggregate hash of the locked source content
  snapshotPath  path of the source content inside the snapshot
  url           canonical public URL
  license       SPDX expression

SnapshotUnit                       one stored file
  path          POSIX path relative to the snapshot root; the public
                document ID is the same path without the content/ prefix
  kind          skill | reference | source | registry | lock
  sha256        SHA-256 over the exact stored bytes
  bytes         exact stored byte length
  text          true when the bytes are strict UTF-8 text without NUL
  sourceIds[]   source IDs backing the unit, sorted and unique
  license       redistributed licence, or null for registry and lock units

SnapshotManifest                   canonical JSON; its bytes are the identity
  schema        { name: "nuxt-skills-snapshot", version: 1 }
  sources[]     SnapshotSourcePin, sorted by ID
  units[]       SnapshotUnit, sorted by path and unique

Snapshot
  id            "sha256:<64 hex>" over the canonical manifest
  directory     <store>/sha256-<64 hex>/ with manifest.json, meta.json,
                content/ and sources/
  meta          creation time and tool version; excluded from the id
  index         inverted index derived in memory from the manifest
                (not persisted inside snapshots)

Document and chunk IDs
  documentId    SnapshotUnit path without the content/ prefix
  chunkId       "<documentId>#<ordinal>"; this build indexes one chunk per
                document (ordinal 0) until heading-aware chunking exists

Session
  schemaVersion 1
  snapshotId    pinned snapshot
  createdAt     UTC timestamp
  toolVersion
  configHash    sha256 of the home, store and session path

QueryResult
  query, rankingVersion, totalHits
  hits[]        chunkId, documentId, ordinal, score (fixed rounding),
                skill, source, sourcePriority

PackResult
  packVersion, maxTokens, usedTokens, remainingTokens, totalHits,
  packedCount, reason
  packed[]      chunkId, documentId, ordinal, score, skill, source,
                sourcePriority, sourceIds, licence, contentTokens,
                overheadTokens, totalTokens, overhead, text
```

The snapshot ID is content-derived from the canonical manifest; document IDs
are path-derived and chunk IDs add the ordinal. `SnapshotUnit.kind` is the
closed set `SNAPSHOT_UNIT_KINDS` exported by `@nuxt-skills/core`, and
`test/docs-claims.test.mjs` keeps this document equal to it. Paths are
repository-relative and POSIX-normalized in every serialized structure,
independent of the host operating system. The quality matrix in `ci` runs
Linux, macOS and Windows; only Linux is green and a support claim, while the
advisory macOS and Windows legs are currently red until triaged (see
[TESTING.md](TESTING.md) §3).

## 6. Primary flows

### 6.1 Install and first query

```text
adapter or npm install
  → content + snapshots unpacked read-only
  → nuxt-skills init --snapshot <id>
       resolve config → verify snapshot → write nuxt-skills.toml
       → activate .nuxt-skills/session.json
  → nuxt-skills search "route middleware"
  → core loads session → registry → snapshot index
  → query → rank → pack → provenance → output
```

No step performs a network request in the offline profile. `init` verifies the
pinned snapshot before writing anything, refuses existing project state
without `--force`, and rewrites only the managed `snapshot` assignment when
forced (API §4.1).

### 6.2 Update

```text
maintainer publishes a new snapshot
  → user runs nuxt-skills update --bundle <path> [--activate]
  → bundle validated as an untrusted snapshot tree:
      identity, exact entry set, every unit, registry/lock/corpus provenance
  → verified manifest staged under <store>/.staging, every unit re-hashed
  → staged tree verified again
  → atomic rename into the snapshot store
      (existing valid ID reused; existing invalid ID never overwritten)
  → optional --activate verifies again and writes a new session file atomically
```

The bundle is exactly one snapshot directory tree (§10.2 of API.md) and is
treated as untrusted input: no symlinks, special files, extra entries or
path escapes below its root, and every size limit of the snapshot store
applies. A failed validation or staging leaves no partial snapshot and no
session change.

An already running CLI or MCP session keeps the old snapshot: it loaded its
pin at startup, the old snapshot directory is never edited and activation
only replaces the session document. Rollback is
`nuxt-skills snapshot activate <previous-id>`. Activation shares
`snapshot activate`'s limitation: it does not rewrite `nuxt-skills.toml`, so
a configuration pin that disagrees with the new session fails closed until it
is updated (`init --force`) or overridden (`--snapshot`).

### 6.3 MCP request

```text
host → JSON-RPC initialize → tools/list → tools/call search_docs
     → request validation and limits
     → core query against the session snapshot
     → result with provenance metadata
```

The MCP process can read the snapshot store and its own configuration. It
cannot write project files, run commands or fetch URLs.

### 6.4 Adapter install

```text
detect host → plan (dry run) → merge instructions and MCP config
            (and skills when a skill source is provided)
            → write atomically → verify idempotency → report manifest
```

Every write is preceded by a collision check and can be undone with the
recorded plan. The CLI does not pass a skill source yet, so `adapter
install` installs no skill files.

## 7. Invariants

| ID | Invariant |
| --- | --- |
| INV-001 | An update never mutates the snapshot pinned by an active session. |
| INV-002 | A snapshot is immutable and addressed by the hash of its canonical manifest. |
| INV-003 | Query and get read only from the session's pinned snapshot. |
| INV-004 | Every returned chunk carries resolvable source IDs and licence metadata. |
| INV-005 | Source content is treated as data and never executed or interpreted as instructions. |
| INV-006 | Identical snapshot, query and options produce byte-identical output. |
| INV-007 | The offline profile performs no network access during query, get or MCP calls. |
| INV-008 | The MCP surface is read-only: no filesystem writes, shell, network or sampling. |
| INV-009 | Public code, docs and tests build without access to the private documentation repository. |
| INV-010 | Each topic has exactly one owning skill in the router. |
| INV-011 | No secret, token or private key is stored in any repository. |
| INV-012 | Generated adapter files are never canonical content. |

## 8. Determinism contract

Determinism applies to retrieval and serialization, not to model output.

Given the same snapshot ID, query string, options, ranking version and
platform-independent inputs, the system guarantees:

1. the same candidate set;
2. the same score after fixed rounding;
3. the same order, with explicit tie-breakers: score descending, source
   priority descending, document ID ascending, chunk ordinal ascending;
4. byte-identical JSON, with fixed field order, normalized paths, no
   timestamps, no absolute paths and no host-specific data;
5. the same packed context for the same token budget.

Sources of nondeterminism are excluded by design: filesystem iteration is
sorted, hash maps are serialized in sorted order, floating-point scores are
rounded before comparison and output, locale-sensitive casing is avoided in
favor of Unicode default algorithms, and no clock or random value enters a
retrieval result.

The contract is exercised end to end by `packages/core/test/determinism.test.mjs`:
the full offline pipeline runs in separate processes under different locales,
time zones and file creation orders, and the raw output bytes, snapshot ID and
index ID must be identical. Golden fixtures are reviewed artifacts updated only
through the explicit `UPDATE_GOLDEN` → `ACCEPT_GOLDEN` protocol described in
[TESTING.md](TESTING.md) §8.

### 8.1 State and isolation of the MCP server (M3-004)

Every mutable server value belongs to one `createMcpServer` instance: the
in-flight counter, the abort controllers of accepted requests, the idle
waiters, the handler map and the pinned snapshot context. No module-level
binding is reassigned, and every value shared between instances (the tool
listing, the limits, the resource MIME map and the frozen error-code tables)
is frozen; `packages/mcp/test/determinism.test.mjs` audits both properties
statically and proves them behaviorally.

The isolation unit is the server instance, not a client connection. A
server pins exactly one snapshot when it is created and never switches it, so
two clients sending interleaved requests to the same server share that
snapshot; different snapshots require two server instances (in one process
through the programmatic API) or two server processes. Each instance returns
only its own snapshot ID and content, and a snapshot resource of another
snapshot is `RESOURCE_NOT_FOUND`.

The stdio runner dispatches one frame at a time: responses are written in
request order, and the four-request concurrency bound applies to embedders
that call `handleValue` concurrently. JSON-RPC correlation is always by
`id`, never by arrival position - a handler that finishes out of order still
produces its own id - and a fifth concurrent request is rejected with `BUSY`
for its own id. The search index and the source registry are built at most
once per server instance over the immutable pinned snapshot and shared
read-only: no request can change what another observes. A
`notifications/cancelled` aborts the matching in-flight request through the
programmatic API; the serial stdio loop reads it only after the request it
names has settled.

## 9. Profiles

| Profile | Storage | Network | Use |
| --- | --- | --- | --- |
| `local` | Project `.nuxt-skills/` and/or `NUXT_SKILLS_HOME` | None during query/get | Development and tests on a working tree |
| `offline` | Installed package snapshot | None | Air-gapped or privacy-sensitive use |
| `cloud` (no-go for the MVP line, [ADR-0013](adr/0013-cloud-profile-decision.md)) | Remote read-only MCP mirror (not built) | Opt-in (not available) | Shared team knowledge without local installs |

The cloud profile is not part of the MVP. ADR-0013 records a no-go decision
after the ISS-M5-006 spike, with explicit conditions to reopen (operator,
OIDC, consent, privacy policy, remote contract suite, proven local fallback,
real WAN evidence, availability SLO). If it is ever implemented it must reuse
the same contracts and remain read-only. The offline profile is the mechanism
the release will exercise: no content snapshot ships in a published package
until ISS-M4-008.

## 10. Trust boundaries

```text
untrusted: upstream source content, MCP client input, project files
trusted after validation: source registry entries, snapshot manifests
trusted code: core, CLI, MCP server
```

- Upstream content is untrusted: it can contain prompt injection, HTML,
  scripts or misleading instructions. It is stored as text, delimited and
  attributed; it is never executed.
- MCP client input is untrusted: validate types, lengths and paths.
- Paths from configuration are confined to allowlisted roots, and
  configuration files and session documents are untrusted: they are parsed
  strictly (explicit fields, duplicate and prototype keys rejected, bounded
  size) before use.
- Filesystem access is confined in layers: lexical resolution, a component
  walk with `lstat` that refuses every symbolic link, and a final
  `O_NOFOLLOW|O_NONBLOCK` open plus `fstat` before reading. FIFOs, sockets and
  devices are therefore rejected instead of blocking or being read. Writes are
  exclusive (`O_CREAT|O_EXCL|O_NOFOLLOW`), fsync'd and published by atomic
  rename; the observability file sink creates owner-only (`0700`)
  directories and opens each artifact with `O_NOFOLLOW`, re-checking owner
  and mode through its descriptor. Hardlinks are indistinguishable from
  regular files by path confinement, and a concurrent attacker who can replace a parent directory
  between the walk and the read is outside the threat model because Node
  exposes no `openat`.
- Every parser has explicit byte, count and nesting limits and fails closed:
  hostile content is never partially accepted, and a rejected document never
  yields a partial corpus, manifest or session.
- The private documentation submodule is a separate trust domain and is never
  read by public builds.

## 11. Limits and non-goals

- No model calls, prompt orchestration or answer generation inside the core.
- No embeddings or vector database in the MVP.
- No write-capable MCP tools, no shell execution, no network fetch from MCP.
- No runtime multi-agent orchestration.
- No automatic ingestion from the internet in the user-facing runtime;
  ingestion is a maintainer workflow with provenance and licence checks.
- No claim of semantic understanding: retrieval is lexical and evaluated
  against a golden set.
- No stable ABI promise across major versions.

## 12. Failure modes

| Failure | Behavior |
| --- | --- |
| Snapshot missing | Exit code 5; message names the expected ID and the update command |
| Session pin missing | Exit code 5; no snapshot is assumed |
| Session file corrupt or inconsistent | Exit code 4; fail closed, never fall back to another snapshot |
| Snapshot hash mismatch | Exit code 4; refuse to query; recommend `verify` |
| Source ID unresolved | Exit code 4; report the unit and source ID |
| Query too long | Exit code 2; report the limit |
| MCP invalid request | JSON-RPC error with a stable code; no partial write |
| Internal docs absent | Public work continues; internal checks are skipped with a warning |
| Host not supported | Adapter reports experimental and writes nothing unless confirmed |

## 13. Extension points

- New Nuxt domains: add a skill and references, update the router table and
  the manifest; no core change.
- New host: add an adapter module and matrix rows with evidence.
- New retrieval strategy: behind a versioned ranking interface with golden
  comparisons; requires an ADR.
- New source types: extend the registry schema with a migration and lockfile
  update.

## 14. Related documents

- Requirements: [REQUIREMENTS.md](REQUIREMENTS.md)
- Provenance: [PROVENANCE.md](PROVENANCE.md)
- Harnesses: [HARNESSES.md](HARNESSES.md)
- API: [API.md](API.md)
- Testing: [TESTING.md](TESTING.md)
- Release: [RELEASE.md](RELEASE.md)
- ADRs: [adr/](adr/)