# Requirements

Status: canonical specification, authored in M0 and still current. Each
requirement has a stable ID, a verifiable criterion and the milestone in
which it is expected to be satisfied. A
requirement is not "done" because it is written here; it is done when the
stated verification is recorded as evidence.

ID scheme: `REQ-F-NNN` for functional behavior, `REQ-NF-NNN` for
non-functional constraints. IDs are never reused. Verification names the
command or test class that must demonstrate the requirement; exact test
files are tracked in the internal file plan and issue catalog.

## Functional requirements

| ID | Requirement | Verification | Phase |
| --- | --- | --- | --- |
| REQ-F-001 | A router skill dispatches to domain skills, and each topic has exactly one owning skill. | Router fixture with overlapping trigger phrases resolves to one owner; ownership table has no duplicate topic. | M1 |
| REQ-F-002 | Skill content is versioned and shipped as an immutable release artifact. | Release tarball contains a version and snapshot ID; reinstalling the same version yields the same snapshot hash. | M4 |
| REQ-F-003 | The CLI exposes `init`, `list`, `search`, `get`, `source`, `snapshot`, `update`, `verify`, `doctor`, `mcp` and `adapter`. | CLI contract test runs every command with `--help` and at least one functional path. | M3 |
| REQ-F-004 | The MCP server exposes documentary read-only tools and resources over stdio. | MCP protocol test performs initialize, tools/list, tools/call and resources/read; no write-capable tool is listed. | M3 |
| REQ-F-005 | Retrieval is deterministic lexical search with stable ordering and explicit tie-breakers. | Same snapshot and query repeated across TZ, LANG and directory order produce byte-identical JSON. | M1 |
| REQ-F-006 | A session pins a snapshot, and an update never changes the content of an active session. | Long-running reader keeps returning old content while `update --activate` installs a new snapshot; new process sees the new one. | M2 |
| REQ-F-007 | Snapshot writes are atomic and content-addressed; partial writes are never visible. | Kill during write leaves no snapshot directory; a complete snapshot ID equals the hash of its canonical manifest. | M1 |
| REQ-F-008 | Every knowledge unit declares source IDs that resolve in the registry. | Build fails on an unknown source ID; every shipped unit resolves in the lockfile. | M1 |
| REQ-F-009 | The source registry records canonical URL, version, commit, licence, retrieval date and content hash. | Registry schema test rejects a record missing any required field; lockfile entries match snapshot metadata. | M1 |
| REQ-F-010 | Query, get and MCP calls work offline after installation. | Network is blocked in the test sandbox; query/get/MCP tests still pass. | M2 |
| REQ-F-011 | The CLI provides human-readable output and a versioned JSON output with a documented schema. | JSON schema contract test validates every command's `--json` output; human output snapshot test. | M2 |
| REQ-F-012 | Adapters install skills, instructions and MCP configuration into supported hosts idempotently and reversibly. | Install twice produces no duplicate entries; uninstall restores the original files byte-for-byte. | M3 |
| REQ-F-013 | Exit codes distinguish success, usage, not found, integrity, unavailable and protocol errors. | Contract test forces each class and asserts the documented code and a message without a stack trace. | M2 |
| REQ-F-014 | An update activates a new snapshot only after full verification. | Corrupted candidate snapshot is rejected and the previous session remains pinned. | M2 |
| REQ-F-015 | `verify` recomputes manifest hashes and detects tampering. | Test flips one byte in a snapshot unit and expects exit code 4 with the offending path. | M2 |
| REQ-F-016 | Documentation is federated: public docs and private internal docs, each with a single home and no duplicated content. | Submodule mapping audit plus editorial ownership rule; public build passes with internal docs absent. | M0 |
| REQ-F-017 | MCP resources expose skills, references and sources with provenance metadata. | Resource contract test reads every URI shape and validates metadata fields. | M3 |
| REQ-F-018 | Search results respect a token budget and always include provenance for packed content. | Packing test with shrinking budgets never exceeds the budget and never drops source metadata from an included chunk. | M1 |
| REQ-F-019 | Upstream source content is treated as untrusted data and never executed or followed as instructions. | Malicious fixture containing injected instructions and HTML is stored as text, sanitized on render and never causes a tool call. | M1 |
| REQ-F-020 | New Nuxt domains can be added without changing the core contract. | Add a fixture domain skill and reference, update the router, run the suite without core source changes. | M5 |

## Non-functional requirements

| ID | Requirement | Verification | Phase |
| --- | --- | --- | --- |
| REQ-NF-001 | The runtime targets Node.js 22 or newer, ESM only. | `engines` is enforced in CI; a Node 22 job runs the full suite. | M1 |
| REQ-NF-002 | TypeScript runs in strict mode with no implicit any and no unchecked indexed access. | `tsc --noEmit` with the shared strict config passes in CI. | M1 |
| REQ-NF-003 | The offline profile performs no network access during query, get or MCP handling. | Sandboxed test with DNS and sockets unavailable passes the offline suite. | M2 |
| REQ-NF-004 | Retrieval and serialization are byte-deterministic for identical inputs and options. | Repeated-run byte comparison across environments, including packed output. | M1 |
| REQ-NF-005 | The CLI and core work on Linux, macOS and Windows with normalized serialized paths. | CI matrix on three operating systems; path fixtures use both separators. | M2 |
| REQ-NF-006 | Performance budgets are measured before they are enforced; no threshold is invented. | Baseline report is committed internally before a budget gate is enabled; regression test compares p95. | M4 |
| REQ-NF-007 | Dependencies are minimal: the documentation audit uses only the Node standard library, and any runtime dependency requires an ADR. | `package.json` audit in CI; dependency policy check; docs audit has zero dependencies. | M0 |
| REQ-NF-008 | Tests use `node:test` and coverage never decreases after a baseline exists. | CI runs `node --test`; coverage artifact is compared with the recorded baseline and fails on regression. | M1 |
| REQ-NF-009 | Security controls cover path traversal, symlink escape, oversized input, malicious content and secret leakage. | Security test suite exercises each control; no high or critical finding remains open. | M1 |
| REQ-NF-010 | No telemetry is sent by default; local logs redact secrets and minimize query content. | Default run makes no outbound request; log schema test asserts redaction. | M4 |
| REQ-NF-011 | Release artifacts are reproducible and published with checksums and provenance. | Rebuilding from the tagged commit yields the recorded checksum; publish attaches provenance. | M4 |
| REQ-NF-012 | A fresh clone can build, test and read public docs without access to the private docs repository. | Fresh clone, `git submodule update --init docs/public`, `npm test` and public audit pass with no SSH key for the private repository. | M0 |
| REQ-NF-013 | A documentation audit validates manifests, local links, unique requirement/ADR/issue IDs, placeholder absence and submodule mapping. | `npm run docs:audit` plus tests that mutate a valid fixture and assert each error code. | M0 |
| REQ-NF-014 | Every redistributed source has a recorded licence and required attribution. | Licence policy check over the registry; unknown licences block the snapshot; attribution appears in output. | M1 |
| REQ-NF-015 | Observability is specified and tested: structured logs, metrics, traces and artifacts have schemas. | Schema tests for each signal; a CLI/MCP run writes valid local artifacts. | M4 |
| REQ-NF-016 | Work follows one issue, one branch, one worktree and one PR, with an independent developer/evaluator loop. | Maintainer-side branch and PR evidence (non-public); no direct commit to `main` or `develop`. | M0 |
| REQ-NF-017 | Public APIs and output schemas follow SemVer; breaking changes require a major version and a migration note. | API schema diff check in CI; changelog entry required for every public change. | M4 |
| REQ-NF-018 | The system degrades gracefully when optional internal documentation is absent. | Public-only audit passes with a warning; no test requires `docs/internal`. | M0 |
| REQ-NF-019 | Sessions are isolated: no hidden mutable global state leaks across queries or clients. | Concurrency test runs interleaved queries with different pinned snapshots and compares each result to its isolated baseline. | M3 |
| REQ-NF-020 | Documentation is navigable: every document is reachable from the repository README and local links resolve. | Documentation audit performs reachability from README and validates every relative link. | M0 |

## Traceability rules

- Every ADR names the requirements it addresses.
- Every internal catalog issue names the requirements it closes.
- A requirement changes only by editing this table and recording the change
  in the internal decision log; IDs are never renumbered.
- Verification evidence is kept by maintainers in non-public evaluation
  records and in CI artifacts; it is not part of the public documentation
  build.