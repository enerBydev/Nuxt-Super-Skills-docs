# Testing

Status: M1 adds the npm workspace toolchain (strict TypeScript, ESLint) and
the behavioral tests of `@nuxt-skills/core`: the schema/version contract, the
content model for skills and references, the source registry and lockfile
with SHA-256 hashing and locked-content verification, the immutable
snapshot store with canonical JSON, atomic staging and full verification,
configuration resolution with project-local session pinning, the
deterministic tokenizer and inverted index, the strict query parser with
versioned BM25 ranking, token-budget packing and provenance resolution with
stable citations.
M2-001 adds the CLI skeleton tests: the argument grammar and bounds, the
versioned JSON envelope and its drift mutations, the complete 0–6 exit-code
mapping, a static import policy and the built binary executed as a real
subprocess. M2-007 adds the frozen CLI contract suite: every command's success
and error envelope against checked-in JSON Schema documents, the executed
error-class table, no-stack assertions and byte-identical repeated runs.
M3-004 adds the MCP determinism and isolation suite: byte-identical repeats
within and across processes, one pinned snapshot per server, four concurrent
requests and JSON-RPC correlation by id.
The M0 documentation
audit and its tests remain in the main repository. M3-005 adds the adversarial
MCP suite, M3-006 the frozen MCP contract, M4-001 the quality matrix, M4-002
and M4-003 the release and staging policy suites, M4-004 the observability
suites, M4-005 the benchmark policy and its ratio gate, M4-006 the licence
policy and secret checks, and M5-003 the retrieval evaluation harness with
its golden and holdout sets and the baseline decision gate. Three GitHub Actions
workflows run the suite: `docs` (the public documentation audit and the
toolchain on Node 22), `host-evidence` (scheduled L2 host handshake against
the evidence ledger) and `ci` (a Linux, macOS and Windows matrix on Node 22,
plus Node 24 on Linux, that runs typecheck, lint, the unit/integration suites,
the contract, determinism and security suites, the public audit and a coverage
artifact). Only the Linux legs are green and a support claim today; the
advisory macOS and Windows legs are currently red; see §3. The Linux-only
`eval` and `benchmark` jobs gate retrieval quality and hot-path ratios and
upload their reports.

## 1. Principles

1. **Evidence over assertion.** A requirement is covered by a test that can
   fail, not by a document claiming it works.
2. **Determinism is tested, not assumed.** Every nondeterministic input is
   controlled or excluded.
3. **Offline by default.** The suite never needs the network; network access
   is an explicit, separately marked integration test.
4. **Fixtures are lawful.** Synthetic content or short licensed excerpts with
   provenance; never a full copyrighted documentation dump.
5. **Failures are diagnosable.** Every assertion reports input, expected,
   actual and the snapshot or fixture ID.
6. **No silent skips.** A skipped test prints why and is tracked.

## 2. Test pyramid

| Layer | What it proves | Speed | Runs |
| --- | --- | --- | --- |
| Documentation audit | Manifests, links, IDs, placeholders, submodule mapping | Fast | Every change |
| Unit | Pure core functions: tokenizer, ranking, packing, provenance, hashing, path safety | Fast | Every change |
| Integration | CLI/MCP with a real temporary snapshot store | Medium | Every change |
| Contract | CLI JSON schemas, MCP tool/resource schemas, registry schema | Medium | Every change |
| Determinism | Byte-identical output across environments and repetitions | Medium | Every change |
| Security | Traversal, symlinks, malicious content, oversized input, secrets | Medium | Every change |
| Dependency and licence policy | Lockfile SPDX allowlist (development dependencies included); an unknown or disallowed licence blocks | Fast | Every change |
| Host end-to-end | Adapter installs and MCP handshake in a real or faithfully simulated host | Slow | Release candidate |
| Performance | p50/p95 latency, index build, noise floor | Slow | Every change (ratio gate; inconclusive when noisy) |

## 3. Documentation audit (M0, implemented)

Command: `npm run docs:audit` from the main worktree. Tests:
`npm test`.

The audit validates:

- every file in each repository appears in its `FILE-MANIFEST.md`, and every
  manifest entry exists;
- every relative Markdown link resolves, including its `#anchor`: anchors are
  checked against the target document's heading slugs (GitHub slugification:
  lowercase, punctuation dropped, spaces to hyphens, duplicates suffixed
  `-1`, `-2`, ...), explicit HTML `id`/`name` values and generated footnote
  anchors; a broken anchor is `LINK_ANCHOR_BROKEN`;
- every document in each docs repository is reachable from its README;
- requirement IDs are unique and every reference resolves;
- ADR IDs are unique and match their filenames;
- issue IDs are unique, every issue has the required fields and dependencies
  resolve;
- no pending-work markers appear in documentation prose;
- `.gitmodules` maps `docs/public` and `docs/internal` to the expected URLs
  and the main repository records both gitlinks;
- high-confidence secret patterns do not appear in tracked files.

Inputs larger than the audit's bounded size limit fail with `FILE_TOO_LARGE`;
they are never silently skipped.

Known limits, deliberately not covered: external URLs are not fetched, and
gitlink checks are local (they do not confirm that the remote commit is
reachable). The link parser is not a full
CommonMark implementation: nested brackets in link text and links inside
four-space-indented list continuations are not guaranteed to be recognised.
Escaped links and code spans of any backtick length are covered by tests.

The test suite builds a valid fixture in a temporary directory, mutates it
one defect at a time, and asserts the specific error code. A test that only
checks "exit 0" is not enough.

### CI execution (M0–M1)

`.github/workflows/docs.yml` runs the audit on every pull request and push to
`main` and `develop`, and on demand. The workflow and its required check are
both named `docs`.

- Runner: Ubuntu with Node.js 22 from `actions/setup-node`, pinned by commit
  SHA.
- Submodules: only `docs/public` is initialized, over HTTPS. `docs/internal`
  is never cloned, and the workflow asserts that its `README.md` is absent.
- Commands: `npm ci`, `npm run build`, `npm test`, `npm run typecheck`,
  `npm run lint` and `npm run docs:audit:public`. The workspace has pinned
  development dependencies (TypeScript, ESLint) and zero runtime dependencies;
  `npm ci` installs only from the committed lockfile.
- Permissions: `contents: read` only; checkout does not persist credentials.

In a public-only environment `npm test` skips the integration test that
requires `docs/internal`; host tests also skip when their host binary is
absent. Every skip prints its reason, so it is intentional and reported, never
silent.

### Quality matrix (`ci.yml`, M4-001)

`.github/workflows/ci.yml` runs on every pull request and push to `main` and
`develop`, and on demand. It uses the same public-only checkout: the
`actions/checkout` step fetches no submodule, only `docs/public` is
initialized (over HTTPS) and the workflow asserts that `docs/internal` is
absent.

| Leg | OS | Node | Status |
| --- | --- | --- | --- |
| 1 | Ubuntu | 22 | Blocking; collects the coverage artifact |
| 2 | Ubuntu | 24 | Blocking |
| 3 | macOS | 22 | Advisory |
| 4 | Windows | 22 | Advisory |

Each leg runs `npm ci`, the engine contract, build, typecheck, lint,
`npm test` (unit and integration), the contract suites
(`packages/cli/test/contract.test.mjs`,
`packages/mcp/test/contract.test.mjs`), the determinism suites
(`packages/core/test/determinism.test.mjs`,
`packages/mcp/test/determinism.test.mjs`), the security suites
(`packages/core/test/security.test.mjs`, `packages/mcp/test/security.test.mjs`)
and `npm run docs:audit:public` against the checked-out public documentation.

Platform claims, stated exactly:

- **Linux: executed and green.** The full suite runs locally and on the
  Ubuntu runner; both Linux legs are blocking and passed in the first matrix
  run (PR #83). The coverage leg runs `node --test --experimental-test-coverage`
  after probing that the runner supports it, and uploads
  `coverage/coverage.txt` with a SHA-pinned `actions/upload-artifact`. The
  probe makes the artifact optional; it never hides a failing test.
- **macOS: executed, advisory and currently red.** The first matrix run
  (PR #83) executed the leg and reported 65 failures. The documented classes
  are pre-existing product debt, not pipeline defects: POSIX path and file-mode
  assumptions, `/var` versus `/private/var` realpath differences, FIFO error
  codes and an empty MCP resource registry. No support is claimed until they
  are triaged.
- **Windows: executed, advisory and currently red.** The first matrix run
  (PR #83) executed the leg and reported 82 failures. Path serialization is
  POSIX-normalized and covered by `path.win32` unit tests; the documented
  classes are pre-existing product debt, not pipeline defects: POSIX path and
  file-mode assumptions, FIFO error codes and an empty MCP resource registry.
  FIFO cases are skipped with a reason (Windows has no FIFOs) where the feature
  is genuinely absent. No support is claimed until they are triaged.

Advisory means `continue-on-error: ${{ matrix.advisory }}`: the leg runs the
same commands and its log is evidence, but it is not a support claim and does
not block the pull request. It becomes blocking only after the first run
(PR #83, red on both platforms) is triaged and every remaining skip has a
documented reason. `fail-fast: false`
keeps one red leg from hiding the others, and the concurrency group
`ci-<workflow>-<ref>` with `cancel-in-progress: true` cancels a superseded run
instead of letting it compete for runners.

### Performance benchmark and ratio gate (M4-005, implemented)

Command: `npm run bench` (or `node scripts/benchmark.mjs`); the CI job is
`benchmark` in `.github/workflows/ci.yml`. The registered baseline is
`benchmark/baseline.json` in the main repository, not in `docs/internal`,
because the public `ci` workflow never checks out the private documentation.

The benchmark is offline and deterministic: every input comes from
`packages/core/test/fixtures/corpus` and the fixed pipeline queries. It
measures the real hot paths of `@nuxt-skills/core` plus one in-process MCP
round-trip:

| Benchmark | Workload |
| --- | --- |
| `corpus-load` | `loadCorpus` + `loadSourceRegistry` + `resolveCorpusSources` |
| `snapshot-build` | `buildSnapshot` into a fresh store per iteration |
| `snapshot-verify` | `verifySnapshot` of one prebuilt snapshot |
| `index-build` | `buildInvertedIndex` over the manifest units' chunks |
| `query-rank` | `parseQuery` + `rankIndex` for the six pipeline queries |
| `pack` | `packHits` for every ranking and budgets 128/64/32/1 |
| `mcp-roundtrip` | `createMcpServer` + `handleLine(tools/call search_docs)` |

Methodology:

- Warmup, then two identical lanes interleaved (the order flips every pair)
  so both lanes see the same load. Iterations are adaptive: a minimum count,
  a time target and a maximum per benchmark.
- p50, p95, p99, min, max and mean use linear-interpolation quantiles (R-7,
  the numpy default) over the pooled samples of both lanes.
- The noise floor is the worst lane-to-lane p50 spread. A run is valid only
  when it is within the noise ceiling (10%, half of the 20% regression
  budget). The load average, per-CPU load and a memory point sample are
  recorded with every run; high load is reported as a warning because
  absolute times are not comparable across runs, while the interleaved lane
  ratio still estimates within-run noise.
- A baseline is registered only from runs that are valid, and only after
  three of them (`--register` runs three attempts by default, refuses to write
  without three valid runs unless `--allow-provisional` is passed, and marks a
  baseline with fewer than three as `provisional`). Registration also marks
  the baseline `provisional` when any row's between-run p50 spread exceeds the
  noise ceiling: a clean label over a row that can never gate would be a false
  green. The baseline stores the median p50/p95/p99, the per-run p50/p95/p99,
  the worst lane ratio, the p50 and p95 spreads between its own runs and the
  environment fingerprint (Node major, platform, architecture, CPU count and
  model). A non-provisional baseline must carry the per-run p50s and no row
  above the ceiling, and an empty `benchmarks` object is rejected; every
  schema rule is enforced by the policy test. A provisional baseline is
  always inconclusive: it can inform, never gate.
- The gate compares p50 ratios, never absolute milliseconds. A ratio at or
  above 1.20 fails (`--fail-on-regression`): the 20% budget is consumed at the
  boundary, so 1.19 passes and 1.20 fails. REQ-NF-006 asks the regression test
  to compare p95, so the gate also computes a p95 ratio with the same budget
  (DEC-018): a p95 regression fails only when that row's baseline p95 spread is
  measured and within the ceiling, and a p95 that cannot be gated is reported
  as such, never as a pass. A run outside its noise ceiling, a different
  environment fingerprint, a changed workload definition, a baseline row
  missing from the run or a baseline row that itself varies more than the
  ceiling makes the gate inconclusive, never a false pass or a false failure;
  when no row is gateable for either statistic the gate says "no gateable
  rows" explicitly. A missing baseline file is a policy error (exit 2), not a
  crash. `--simulate-regression` bypasses run validity and row reliability on
  purpose: it proves the threshold arithmetic, not the measurement.

Registered baseline (2026-12-18, Linux x64, 4 CPUs, Node 24, AMD Ryzen 3
3200G; 5 valid runs out of 5): p50/p95 in milliseconds were `corpus-load`
0.624/0.792, `snapshot-build` 23.682/32.502, `snapshot-verify` 2.650/3.172,
`index-build` 10.258/11.901, `query-rank` 0.517/0.571, `pack`
11.607/12.739 and `mcp-roundtrip` 11.563/13.359. It is now marked
**provisional**: the p50 between-run spread exceeds the 10% ceiling for six of
the seven benchmarks (17-52%; only `snapshot-build` is 5.6%) and the recorded
workload predates the shared one-chunk-per-document retrieval pipeline (45
chunks then, 9 now), so its rows are history rather than a gate. The same code
measured 38.8 ms and 25.6 ms for `snapshot-build` in two consecutive valid
runs earlier, so disk-bound rows can drift beyond the baseline's own spread.
On GitHub runners the environment fingerprint differs, so the job is a
recorded, inconclusive run until a runner baseline is registered. That is the
documented bootstrap, not a pass.

Limitations: the baseline is scoped to one environment class; CPU frequency
scaling, other tenants and disk caches are outside the measurement, and they
can move a ratio by more than 20% without any code change. A provisional or
noisy baseline cannot gate; re-register it on a quiet host. The benchmark
measures the runtime primitives, not a host model's answer.

### Retrieval evaluation harness (M5-003, implemented)

Command: `npm run eval` (or `node scripts/eval.mjs`); the golden and
holdout sets and both registered baselines live in `eval/`. The `eval` job in
`.github/workflows/ci.yml` runs on Ubuntu with Node 22, is bounded to 20
minutes, gates both sets and uploads `eval-report.json` and
`eval-holdout-report.json`.

The harness is offline and deterministic: it builds the real repository
corpus into a snapshot with fixed metadata and indexes it through the same
shared retrieval pipeline as the CLI and the MCP server (`catalogueSnapshot`
→ one chunk per document → `indexDocuments` → `searchDocuments`, `limit` 50,
the documented maximum). The harness therefore measures the shipped product,
not a paragraph-chunked variant; a cross-check test compares its index units
with the MCP server's for the same snapshot. No query, document or result
leaves the machine.

Query sets:

- `eval/golden.json`: 37 reviewed queries covering routing, data, rendering,
  server, testing, deployment, identifiers (`useFetch`, `definePageMeta`,
  `defineEventHandler`), `skill:`/`source:` filters and edge cases (empty
  query, stopwords only, an unknown filter, case folding, identifier
  separator equivalence). Every entry declares its category, the corpus paths
  it was derived from (its provenance) and its expected relevant document
  IDs; a chunk ID is also accepted. Relevance means "answers the query": the
  owning domain skill and/or its long-form reference, never the dispatch-only
  router.
- `eval/holdout.json`: a separate reviewed set with its own baseline
  (`eval/baseline-holdout.json`, gated by `--holdout --check`), never used to
  choose queries, weights or tie-breakers. The harness scans core, CLI, MCP,
  adapter source, scripts and tests for a reference to it (only the harness
  and its policy test may name it), rejects any query duplicated from the
  golden set and reports its metrics separately, never combined.

Metrics, per query and aggregated as a plain mean over the queries with at
least one expected relevant ID:

- recall@k (k = 1, 3, 5, 10): expected relevant IDs matched by the first k
  hits divided by the number of expected IDs;
- precision@k (k = 1, 3, 5, 10): the same matched IDs divided by k;
- nDCG@10: binary gains (one per newly matched expected ID) discounted by
  `log2(rank + 1)`, divided by the ideal ordering of the expected IDs;
- reciprocal rank: 1/rank of the first relevant hit (0 when none);
- MRR: mean reciprocal rank.

Expected-empty queries (the empty query, stopwords only, a filter that matches
nothing) assert zero hits, are reported as `empty:ok`/`empty:FAIL` and are
excluded from the means. Values are rounded to six decimals. A relevant ID
that no longer exists in the corpus is a hard error, never a silent zero.

Determinism: three independent executions (fresh snapshot, index and
ranking) must produce identical per-query metrics and index ID. The report
carries the three digests and a difference fails the run.

Baseline and decision: `eval/baseline.json` (golden) and
`eval/baseline-holdout.json` (holdout) record `RANKING_VERSION` (`bm25-v1`),
the query-set digest, the index ID, the aggregate metrics and every per-query
metric. `--check` (the default) compares the selected set against its own
baseline and exits 1 on any change (a metric, the ranking version, the query
set or the corpus) with a delta table and a `DECISION REQUIRED` message. A
reviewer accepts the new numbers with
`npm run eval:accept -- --note "<why>"`, which rewrites the baseline with the
note; `--baseline` prints the current metrics without comparing, `--json`
emits the machine-readable report and `--holdout` selects the holdout set.
`--accept` refuses to record a metric below the previous baseline, at the
aggregate and per-query level, and refuses any failing expected-empty query
(including a newly added one); an unreadable previous baseline is refused
too. A note is not enough to bless a regression: an intentional exception
needs `--override`, and the note then lands in the baseline as the override
reason together with the regressed metric names.

Registered baseline (2026-12-19, Linux x64, 4 CPUs, Node 24.22.3, ranking
`bm25-v1`, 25 documents, 25 chunks, index
`sha256:41ad56543fdcafea8b1f73867e3ec19e1e33b98942b842ca5ee84e69fd0a2367`):
recall@1 = 0.455882, recall@3 = 0.990196, recall@5 = recall@10 = 1.000000,
precision@10 = 0.197059, nDCG@10 = 0.964220, MRR = 0.950980 over 34 scored
queries (3 expected-empty). The golden baseline carries a recorded
`override`: recall@1 and MRR decreased against the previous paragraph-chunked
baseline because that harness inflated them (many chunks of one document
filled the list), while recall@3/5/10 rose to 0.990/1.000/1.000; it is a
measurement correction, not a ranking change. Holdout baseline: recall@1 =
0.483333, recall@3 = 0.950000, recall@5 = recall@10 = 1.000000, precision@10 =
0.210000, nDCG@10 = 0.987721, MRR = 1.000000 over 10 queries.

Limitations: the corpus is small and the judgments are document-level.
Recall judges a document as relevant as a whole; it does not prove that the
correct answer text was retrieved, and with one chunk per document recall@1 is
capped at 1/|expected| when a query has several relevant documents. The source
digests are short provenance stubs, and `source:` metadata follows the
benchmark's first-source attribution for multi-source documents. The set is
maintained by hand: a corpus change that removes an expected ID fails the
harness and requires a reviewed query-set update plus a new baseline.

### Quality dashboard (M5-004, implemented)

Command: `npm run quality:report` (or `node scripts/coverage-report.mjs`).

The dashboard measures nothing itself. It aggregates artifacts that other
commands produced into one Markdown report and one JSON report, and it fails
instead of inventing a value when an artifact is missing.

| Section | Artifact | Default path | Accepted documents |
| --- | --- | --- | --- |
| Coverage | The CI coverage step | `coverage/lcov.info` | lcov, or the Node.js coverage text table (`coverage/coverage.txt`) |
| Retrieval | `npm run eval -- --json` or the registered baseline | `eval/baseline.json` | `nuxt-skills-eval-report`, `nuxt-skills-eval-baseline` |
| Performance | `npm run bench -- --json-out <file>` or the registered baseline | `benchmark/baseline.json` | `nuxt-skills-benchmark`, `nuxt-skills-benchmark-baseline` |
| Errors by class | The frozen CLI and MCP error tables and the adapter taxonomy | `packages/cli/contracts/v1/errors.json`, `packages/mcp/contracts/v1/errors.json`, `packages/adapters/contracts/v1/errors.json` | Contract tables and the adapter taxonomy |

Methodology:

- Coverage comes from the same run as the CI coverage artifact. `ci.yml`
  runs the suite once with the Node coverage flag, always writes the text
  table and, when the runner's Node.js exposes the `lcov` test reporter, also
  writes `coverage/lcov.info`. The dashboard reads line, branch and function
  coverage from lcov; the text table has no absolute counts, so it reports
  percentages only (`-` for covered/total).
- The report records each artifact's SHA-256 and, only when the artifact is
  inside the repository, its POSIX-relative path. It never records an external
  path, a timestamp, a host name, a CPU, a load average or an environment
  value: benchmark and evaluation baselines carry those fields and the
  dashboard deliberately drops them.
- The same artifact bytes always produce byte-identical Markdown and JSON.
  Every list is sorted in code-unit order and the JSON keys are built in a
  fixed order, so neither locale nor insertion order can change the output.
- Errors by class come from the frozen inventories, never typed by hand: CLI
  exit classes from the table the CLI contract suite executes, MCP JSON-RPC
  and tool-error classes from the MCP contract table, and adapter class
  families from the taxonomy compared with the package's
  `ADAPTER_ERROR_CODES` export.
- `--check` regenerates both reports and diffs them against the committed
  evidence: exit 1 on drift, 3 when an artifact or the committed report is
  missing and 4 when an artifact is malformed. Without `--check` it writes
  the Markdown (`--out`) and JSON (`--json-out`) reports.
- The committed report is internal evidence in `docs/internal`: it records
  every input digest, but it is not part of the public documentation. A
  public-only checkout has no committed copy to check.

Limitations: the coverage artifact instruments the test-runner process, so
spawned CLI and MCP subprocesses are not counted; the benchmark artifact is
the registered baseline from one host class, so its p50/p95 describe that
baseline rather than a fresh measurement; the adapter taxonomy is a list of
documented codes, not a count of occurrences; and `--check` needs the same
artifact bytes (including the CI coverage artifact) that produced the
committed report.

## 4. Unit tests

Per package:

- `core`: the schema/version contract, the content model (parsing,
  stable errors, single-owner validation and path-confined corpus loading)
  the source registry (documented TOML subset, lockfile correspondence,
  SHA-256 known vectors, BOM-consistent text normalization, canonical public
  URL policy, path confinement and locked content verification) and the
  snapshot store (canonical JSON, content-addressed manifest identity,
  insertion-order invariance, `meta.json` independence, atomic staging,
  concurrent builders, unit and provenance verification, path attacks) and
  configuration/session pinning (precedence layers and overrides, environment
  isolation, strict TOML subset, unsafe paths, symlinked config/session/store,
  verified pinning, corrupt-session fail-closed, unavailable snapshots,
  immutable loaded objects, rollback, interleaved isolation, concurrent
  activation convergence and real exit codes) and the tokenizer and inverted
  index (cross-process locale/time-zone determinism, identifier-separator
  equivalence with preserved originals, acronym/digit/Unicode/path/URL cases,
  stopword policy, empty/huge/hostile inputs, stable posting order,
  byte-identical rebuilds, file-order independence, canonical serialization,
  duplicate documents, malformed payloads, limits (including astral term
  lengths measured in code points and the index-wide chunk count), ID
  verification, reconstruction and lookups) and query parsing and ranking
  (grammar and rejected operators, the 512-code-point limit, filters,
  total ordering with crafted ties, BM25 monotonicity and exact scores,
  filter-order invariance, empty results, locale independence and the
  byte-identical golden fixture) and token-budget packing (shrinking-budget
  sweeps that never exceed the budget, exact-boundary and oversized chunks,
  greedy ranking-order subsequence, preserved chunk ID/source IDs/licence,
  no truncation, zero-chunk reason codes, duplicate and malformed
  budgets/hits/contents, empty inputs, insertion-order and locale
  independence with child processes and the byte-identical golden fixture)
  and provenance resolution (every record field from the real fixture
  registry/lockfile, snapshot-shaped pins, unknown ID with the offending ID
  and no fallback, missing/duplicate/orphan pins, malformed registry entries,
  prototype keys without pollution, oversized inputs, exact citation bytes,
  escaping and round-trip, malformed citations, `localeCompare` independence,
  cross-process byte stability under different LANG/LC_ALL/TZ,
  absolute-path/environment leakage, licence fail-closed content,
  multi-source citations and content validation) are implemented in M1.
- local observability (`packages/core/test/observability.test.mjs`, M4-004):
  schema validation of logs, metrics and spans; the metric, span and event
  catalogs; span parent/child rules; redaction of fake secrets in all three
  signals (including nested attributes and label values); no-network canaries
  over `fetch` and TCP connect; bounded sizes; file-sink artifacts;
  deterministic ordering and rejection of invalid input. The CLI and MCP
  wiring suites (`packages/cli/test/observability.test.mjs`,
  `packages/mcp/test/observability.test.mjs`) exercise the injected recorder.
- `core` public API contract (`packages/core/test/public-api.test.mjs`):
  the exact export list in both directions, each export kind, group and
  signature fingerprint against `packages/core/api/public-api.json`; the
  replayed version history and the `API-CHANGELOG.md` note; the absence of
  internal modules and test-support helpers; a real `npm pack` whose tarball
  contains only the intended files; and a temporary consumer outside the
  repository that imports every declared export and type from the installed
  tarball and runs the full offline pipeline (corpus, registry/lockfile,
  snapshot build/verify, index, query/ranking, packing, provenance citation)
  twice with byte-identical output. Regenerate the contract only with
  `UPDATE_PUBLIC_API=1 PUBLIC_API_VERSION=<next>` after a documented
  version bump.
- `cli` (M2-001 skeleton, implemented): the parser table (defaults, every
  global option, `--`, duplicate/missing/empty values, unknown options,
  bounds, non-string argv, prototype names, immutability, JSON intent and
  terminal-safe quoting), the frozen 0–6 table and total mapping from every
  error class, envelope field order and schema drift mutations, a static
  import policy that rejects retrieval/core imports, zero runtime
  dependencies, and the built binary as a subprocess (`--help`,
  `--version`, unknown command/option, streams, quiet, no-color,
  determinism, no host values in JSON). Every command in `CLI_COMMANDS` is
  registered; M2-002 adds `init` subprocess tests: config and session created
  with exact config bytes and a verified pin, existing config/session refused
  with unchanged bytes and mtime, `--force` merging that preserves comments,
  unmanaged keys, BOM and CRLF, invalid documents left byte-identical, the
  JSON envelope paths, missing snapshot (5), corrupt snapshot (4), invalid
  `--config` (2), `--home` isolation, idempotence, and a network guard that
  aborts `fetch` and `net.connect` and is proven active by a failing probe.
  M2-003 adds real subprocess tests of `list`, `get` and `search` against a
  temporary home with a fixture snapshot built through the public core API
  and an `init` session: every kind and option with its invalid values,
  unknown document/chunk (3), missing session or snapshot (5), corrupt
  session/snapshot and a different valid snapshot swapped under the pin (4),
  filter combinations applied before limiting, the `--max-tokens`
  one-token-short boundary, byte-identical repeats, envelope validation, no
  host paths and human/JSON agreement. Boundary-length IDs (80/81/510/511/512
  characters as document, `#0`, large ordinal and malformed chunk) assert a
  valid envelope on every error form; `source:` query filters are pinned equal
  to `--source` flags for multi-source documents and two different sources are
  pinned as an AND; a symlinked pinned snapshot directory is pinned as
  `SESSION_SYMLINK_NOT_ALLOWED` (exit 4, session path in the message); and a
  real snapshot with locked units at 80/81/494/495/510/511/512-character paths,
  corrupted after `init`, keeps `validateEnvelope(envelope) === []` for list,
  get and search at exit 4. The envelope constructor is also unit-tested with a
  core-style registry/lock message carrying a long path, control characters,
  bidi overrides and astral text. M2-004 adds real subprocess tests of
  `source` and `snapshot`: `source` resolves a pinned source's canonical
  record and every attributed unit (sorted, binary included), agrees with
  `list --kind source`, and returns 3 for an unknown well-formed ID
  (including the 64-character boundary), 2 for malformed IDs and wrong arity,
  5 without a session and 4 for a corrupt snapshot. `snapshot list` reports
  each installed snapshot in ID order as verified or broken, refuses an
  unexpected store entry with 5 and is empty on an empty store; `show`
  prints the manifest summary and distinguishes unknown (3), malformed (2),
  swapped identity (4) and an unparseable manifest (4); `verify` covers one
  ID, the session pin and `--all`, reports an altered snapshot as 4 with the
  unit path (also when several are broken), and distinguishes missing (3),
  malformed (2), no-session (5) and `--all` misuse (2); `activate` writes a
  canonical session whose only changed fields are the pin and `createdAt`,
  keeps the previous session byte- and mtime-identical on a missing (5) or
  corrupt (4) target, creates the session when none exists, never touches
  the configuration or the snapshot, leaves an in-memory loaded session
  unchanged and documents the stale-config-pin interaction (later reads are
  refused with 4). M2-006 adds real subprocess tests of `verify` and
  `doctor`: `verify` of the pin and of `--all` (with and without a
  session), altered snapshots with the offending unit path in the single and
  the bounded aggregate message, missing session/store/snapshot, an empty
  store and an invalid store (5) and misplaced options (2); `doctor` on a
  healthy environment and every broken shape (missing config, missing
  session, stale pin (4), missing snapshot (5), unreadable session/store
  permissions with the exact chmod remediation, absent docs submodules as
  warnings only in a product-checkout fixture (a foreign project reports
  none), altered snapshot (4) with an invalid index, invalid config (5)),
  plus a full-tree before/after comparison including nanosecond mtimes and
  content hashes that proves it never writes, byte-identical repeats,
  envelope validity, human/JSON agreement and exit codes 0/4/5. Round 2
  adds six remediation regressions that execute the exact printed commands
  through a `nuxt-skills` shim: missing and corrupted snapshots with a
  configuration pin must suggest `init --force` and end in doctor/verify
  exit 0, the same states without a pin must suggest `snapshot activate`
  and also end in 0, an invalid configuration must be moved aside before
  `init` and end in 0, an unpinned environment must name the verified
  snapshot, and a symlinked session directory must be named a directory in
  the remediation. Round 3 adds a table-driven problem matrix:
  `DOCTOR_PROBLEM_IDS` is enumerated, each broken environment is constructed
  in a fresh sandbox and the exact printed remediation is executed from
  outside the project through the shim; doctor must then exit 0 and stop
  reporting the ID. Non-executable remediations (a bundle path doctor cannot
  know, and `NODE_UNSUPPORTED`) are asserted false and documented. It also
  covers dangling session-file and session-directory symlinks (exit 4, the
  same as `verify`), a stale pin whose session target is missing
  (remediation names the verified configuration pin), and an invalid config
  whose custom store is declared in the user config.
- `mcp`: framing and strict parsing, version negotiation, capabilities,
  request validation, tool handlers, resource lookup, limits and shutdown.
- `adapters`: the capability matrix is complete and honest (a host never
  claims a level above its evidence); detection is fingerprinted before and
  after with modes and nanosecond mtimes to prove it never writes; the plan
  lists every path and its diff is applied by the test to prove it is exact;
  a second install changes no byte and duplicates no marker or MCP entry;
  uninstall restores BOM/CRLF/JSONC/no-final-newline originals byte for byte;
  unmanaged instruction-marker, JSON and TOML collisions are refused and only
  replaced with `force`, after which uninstall still restores the original
  backup; dotted TOML declarations are refused even with force; skill files
  are installed per host directory and empty directories are pruned;
  environment secrets never reach a written file; a real write failure
  (read-only directory) rolls back every written file and its state;
  symlinked files, directories, skills roots, FIFOs, non-UTF-8 and oversized
  files are refused with the target untouched; a tampered manifest cannot
  escape the host paths; install drift is reported; and plan/detection data is
  JSON-safe, POSIX-normalized and byte-deterministic. Every host is also
  installed and uninstalled back to an identical home. Round 1 of the
  independent review adds: every foreign TOML declaration of the server
  (trailing comment, extra spaces, quoted segments, dotted keys, inline
  tables, child tables, arrays of tables) is refused with and without
  `--force` and the file stays untouched, while the canonical table stays
  idempotent; a tampered pending journal cannot delete a path outside the host
  configuration; the original mode (0o600/0o640/0o664/0o755) survives a
  restrictive umask; a comma inside a JSONC comment does not confuse the
  merge; a BOM-prefixed MCP document is merged and restored exactly; and the
  diff of text without a final newline is valid and applicable. The CLI
  contract suite executes each adapter subcommand's envelope and error class
  with `XDG_CONFIG_HOME` pinned to the fixture home. Round 2 adds: escaped
  TOML key segments (`\u002D`, `\u005F`, `\U0000002D`) are attributed to the
  real path and refused, multi-line arrays, inline tables and `"""`/`'''`
  strings are preserved while the managed table is still merged once and
  uninstalled byte-exactly, and a new file follows the umask while a replaced
  file keeps its exact mode. Round 3 adds: an unclosed multi-line array,
  inline table, `"""` or `'''` value is refused on install and on a second
  install with the file untouched, and a force replacement keeps a leading
  UTF-8 BOM. Hardening (ISS-H1-005, #107) adds: a manifest built from
  `path.win32` entries is parsed and normalized (drive letter and UNC) and a
  written manifest is portable POSIX; a CRLF JSONC document gains no lone LF
  and a one-segment key path merges; repeated `[[profiles.work]]` elements
  merge while a real TOML duplicate is refused; detection ignores a foreign
  skills directory, a lookalike marker and a same-named foreign MCP entry; an
  empty skills source is skipped rather than "installed" with zero files; a
  forced install over drift refreshes the backup so uninstall restores the
  user's edits byte-exactly; and a directory fsync failure is reported.
  ISS-H2-001 (#113) adds: the instruction block names the installed skills or
  states that none were installed (it never asks for a router it did not
  install, and install passes the real skills status); the canonical pack maps
  the router to `nuxt-super-skills/SKILL.md` and each domain to its
  directory, and uninstall removes every copied file; every host configuration
  variable is exercised in a table (the override is written and the default is
  not), `OPENCODE_CONFIG` is the managed MCP document,
  `GEMINI_CLI_HOME` wins over `GEMINI_CONFIG_DIR`, the OpenCode V2
  `mcp.servers` shape is written, a pre-V2 or `opencode.jsonc` entry is
  reported and never duplicated, and a relative override blocks the install.
- `hosts.test.mjs` adds the host verification matrix: per host, read-only
  detection, the exact installed file set, an idempotent second install and a
  byte-exact uninstall in a fixture home; a verification ledger that refuses an
  L2 claim without a transcript, host version, command, date and environment;
  the demotion rule (a broken host upgrade returns L1 plus the `RISK-009`
  entry); and, when the Claude Code binary is installed, a real host handshake.
  The host runs only against an isolated `HOME`/`XDG_CONFIG_HOME` fixture in the
  sandbox, the real host configuration is fingerprinted before and after to
  prove it is never written, and a shim records the JSON-RPC transcript so the
  test asserts `initialize` + `tools/list` against the real MCP server
  (`protocolVersion` pinned to the negotiated 2025-11-25). Inherited host
  configuration variables (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `GEMINI_*`,
  `OPENCODE_CONFIG*`) are stripped from the host environment and the guard
  rejects any that would point outside the fixture; a regression sets
  `CLAUDE_CONFIG_DIR` to a temporary directory and proves the host never writes
  there. When the binary exists, the observed `<binary> --version` is compared
  with the ledger version: a mismatch (or a failed handshake) demotes the row to
  L1 and fails the test with the `RISK-009` entry, never a silent green. The
  test skips explicitly when the binary is absent.

Properties worth testing with generated cases:

- packing never exceeds the budget;
- ranking order is a total order (ties resolved);
- canonical JSON of equal objects is identical regardless of insertion order;
- a path that escapes the root is always rejected;
- hashing is stable across line-ending inputs after normalization.

## 5. Integration tests

Each test creates an isolated temporary home and project:

```text
tmp/
├── home/            NUXT_SKILLS_HOME
├── project/         config + .nuxt-skills session
└── fixture-snapshot/ immutable snapshot built from fixture content
```

The suite runs the real CLI entry point and a real MCP client over stdio,
not mocks of the protocol. File system effects are asserted (no writes outside
the temp tree, atomic rename, idempotent install). The `init` tests build the
snapshot with the public core API, run the built binary in the temporary
project, and assert exact bytes, mtimes, exit codes and that the home keeps
only its snapshot store. The `list`/`get`/`search` tests reuse that
temporary home and snapshot, run every command through the real binary in
both output modes and assert exit codes, envelope validity, deterministic
repeats and that a swapped or corrupt snapshot is refused.

The MCP protocol suite (`packages/mcp/test/protocol.test.mjs`) spawns the
built server and speaks newline-delimited JSON-RPC over stdin/stdout, never a
mock: both supported protocol revisions; an unknown revision (old, future and
far future) counter-offered with `2025-11-25` in a normal result, a malformed
version returning `-32001` `PROTOCOL_VERSION_INVALID` and a later valid
`initialize` succeeding; invalid JSON and invalid UTF-8 (`-32700`);
non-message JSON and JSON-RPC batches (`-32600`); unknown methods (`resources/subscribe`, `prompts/list`,
`sampling/createMessage`, `elicitation/create`; `-32601`); invalid `initialize`,
`tools/list` and `ping` params (`-32602`); null ids rejected while an absent
id is a notification; notifications and client responses producing no
response; CRLF, blank lines and an unterminated final line; oversized
(> 1 MiB) and too-deep (> 32) messages rejected and followed by a successful
`ping` (stream resynchronization); EOF and SIGTERM shutdown with exit 0; and
stdout purity. Capability assertions require exactly `tools` and
`resources` and forbid `prompts`, `sampling`, `elicitation`, `logging`
and `experimental`. Unit cases cover the frozen limits, exact depth
boundaries, message classification and the busy, timeout and internal-error
dispatch guards. The shutdown regressions spawn a helper with an injected
hanging, slow, delayed or fast handler and require: SIGTERM or EOF with a
hanging or 3 s handler exits 1 at the 2 s deadline with no protocol output; a
request that settles within the grace exits 0 with its response; a fast
request under EOF still gets its response; and an idle SIGTERM exits 0.
Round 3 adds: a destroyed stdout with enough requests to surface EPIPE must
exit 1 within 3 s while stdin stays open, and a cooperative 500 ms handler
must drain normally under EOF (no abort, no `-32603`).

The MCP resources suite (`packages/mcp/test/resources.test.mjs`) spawns the
same built server against the real fixture snapshot and exercises
`resources/list` and `resources/read` over stdio. It asserts: the listing is
exactly the manifest-derived set (one entry per skill document, reference
document, declared source and the snapshot manifest), sorted by URI,
deduplicated, with `uri`/`name`/`mimeType`/`description`, and stable across
calls; every documented URI form reads back with its MIME type, byte size and
provenance (`sourceIds`, `licence`, canonical citations), exact unit text for
skills and references, the eight-field provenance record plus citation and
sorted locked units for a source, and the canonical manifest for the snapshot;
strict rejection of traversal, absolute, backslash, NUL, percent-encoded
(single and double), query/fragment, empty-segment, case-variant, overlong and
non-ASCII URIs as `RESOURCE_URI_INVALID`; unknown resources as `-32002`
`RESOURCE_NOT_FOUND` with the URI echoed; an oversized resource refused whole
at the exact byte boundary (`RESOURCE_TOO_LARGE`, never truncated); a unit
replaced by a symlink after startup refused without reading the target; byte-
identical repeats of every request; a full-tree fingerprint with nanosecond
mtimes, modes and content hashes unchanged after reading every resource; the
`subscribe: false` capability; strict `resources/read` params; and an unpinned
project listing nothing while reads report `SNAPSHOT_UNAVAILABLE`.

The MCP tools suite (`packages/mcp/test/tools.test.mjs`) spawns the same
built server against a real snapshot store and a project whose session pins a
snapshot built from the core fixture corpus, then exercises every tool over
stdio. It asserts: the exact six-tool registration with descriptions, input
schemas and read-only annotations; each tool's valid path (sorted listings,
provenance and citations on every content response, packing within budget,
chunk lookup, provenance record and derived units); every invalid type,
unknown field and boundary (limit 0/51, maxTokens 63/32001, filter labels,
over-long query, malformed document/chunk/source IDs); unknown document,
chunk and source IDs as stable tool errors carrying the ID; empty search
results without error; `get_doc` refusing an over-budget document instead of
truncating at the exact token boundary; `tools/call` parameter errors
(unknown tool, non-object params/arguments, unknown members, accepted
`_meta`); `snapshot_info` containing no path of any kind; the snapshot
pinned at startup surviving a later session activation until restart; and
byte-identical repeated responses for every tool. Canaries prove the
read-only claim: a sandbox tree fingerprint is unchanged after a full tool
session and a preloaded runtime canary marks any TCP connect, DNS lookup or
fetch, plus a PATH of trap executables; a static check rejects write, exec or
network imports in the built tool modules. The MCP determinism and isolation
suite (`packages/mcp/test/determinism.test.mjs`) is described in §8.

The `update` tests build real bundles by copying fixture snapshots produced
through the public core API and run the binary as a subprocess:

- default install without activation: the session keeps its exact bytes and
  mtime, the snapshot verifies in the store, its `meta.json` is preserved and
  a second run reports the snapshot as already installed;
- `--activate`: the session pin changes only after a valid install, the
  previous pin is reported and the command is idempotent;
- corrupt bundles, one per shape: missing, malformed and non-canonical
  manifest, traversal path in the manifest, altered, missing, symlinked,
  FIFO and oversized unit, extra file and extra directory, invalid
  `meta.json`. Each is exit 4 and leaves the session byte- and
  mtime-identical, the store unchanged and `.staging` empty;
- no overwrite: an invalid directory already in the store under the bundle ID
  is exit 4 and is not modified;
- argument classes: missing bundle path (3), non-directory bundle and
  `--snapshot` conflict (2), missing `--bundle` and misplaced command
  options (2);
- rollback: after `update --activate`, `snapshot activate <previous-id>`
  restores the old content and activating the new ID returns to it;
- process isolation: a long-running child loads the session, waits while
  another process runs `update --activate`, then reads its unit and still
  gets the old snapshot and content, while a new process reads the new one;
- `--json` envelopes validate and repeated runs in the same state are
  byte-identical.

Packaging smoke test (M2-008, implemented): `packages/cli/test/packaging.test.mjs`
runs a real `npm pack` of `@nuxt-skills/cli`, `@nuxt-skills/core`,
`@nuxt-skills/mcp` and `@nuxt-skills/adapters`, asserts
the CLI tarball's exact file list (compiled `dist/` JavaScript and
declarations without maps, `README.md`, `LICENSE`, `package.json`) and rejects
test files, fixtures, sources, `tsconfig.json`, contracts and internal docs.
It checks the packed metadata (publishable, bin, exports, types, engines, files
and the four workspace dependencies), then installs the five tarballs into
a temporary prefix with `npm install --prefix` and runs `--help`,
`--version`, `init` (against a fixture snapshot), `list` and the MCP
`initialize`+`ping` handshake through the installed `nuxt-skills` bin, never
the workspace binary; envelopes are validated with the installed package's
own `validateEnvelope`.

Platform matrix for this test:

| Platform | Evidence |
| --- | --- |
| Linux | Executed: the full packaging test, including the installed bin and a home directory whose name contains a literal backslash. |
| Windows | Reasoned for this test, not isolated: `toPosixPath` is unit-tested with `path.win32` inputs (drive letters, UNC, mixed separators) and a static scan proves no CLI serialization site uses `path.sep` or a native separator literal. The install and bin shim code paths are written for Windows (`.cmd` + shell); the advisory Windows leg executed the suite on PR #83 and is red with 82 failures, not yet triaged per test (see §3). |
| macOS | Reasoned for this test, not isolated: POSIX paths and the same code paths as Linux; the advisory macOS leg executed the suite on PR #83 and is red with 65 failures, not yet triaged per test (see §3). |

The executed evidence for this test is Linux-only (Node 22 and 24).
REQ-NF-005's serialized path normalization is covered on Linux and by the
Windows-branch unit checks. The `ci` matrix executed the macOS and Windows legs
on PR #83; both are advisory and red (65 and 82 failures, see §3), so full
three-OS runtime support is still unclaimed.

Release packaging check (M4-002, implemented): `scripts/release-check.mjs`
is the offline release gate shared by local evidence and
`.github/workflows/release.yml`:

```bash
npm run build
node scripts/release-check.mjs --version 0.1.0 --artifacts-dir /tmp/release
```

It validates the requested SemVer version against the root and every
publishable `package.json` (version, `files`, `exports`, `engines.node`,
`publishConfig.access` and workspace dependency ranges), refuses a dirty
worktree (`git status --porcelain` must be empty; `--allow-dirty` exists only
for tests and sandboxes), packs every publishable package with a real
`npm pack` into the destination, writes `SHA256SUMS` and a dependency-first
`PUBLISH-ORDER`, and re-reads the checksum file to prove every digest matches
the tarball bytes and that the file is the canonical byte-for-byte
serialization. It also asserts that each tarball contains every declared
`exports`, `main`, `types` and `bin` entry and at least one compiled
`dist/*.js`, so a package.json-only tarball fails even though `dist/` is
gitignored. It runs `npm pack` through `npm` (or the `npm.cmd` shim on
Windows) with `--offline` and install scripts disabled; it never fetches,
installs or publishes.

`test/release-check.test.mjs` covers the SemVer grammar, version and metadata
violations, the dirty-tree refusal, publish order, known SHA-256 vector, a real
four-package pack with checksum verification and the tamper cases (altered
tarball, tampered checksum file, missing tarball). `test/release-policy.test.mjs`
statically checks the release workflow (manual trigger, dry-run default,
SHA-pinned actions, least-privilege permissions, OIDC scoping, protected
environment, no stored token, attestation and artifact steps), the changelog
contract and the `.npmrc` credential policy. The workflow YAML is also parsed
with PyYAML as a syntax check.

Source ingestion (M5-001, implemented): `test/ingestion-policy.test.mjs`
exercises `scripts/ingest-sources.mjs` on fixture repositories:

- a fixture bundle (CRLF input, metadata for version, commit, licence and
  retrieval date) produces the exact golden file hash and aggregate, checked
  independently with `node:crypto` and the documented aggregate formula,
  and the reviewed directory applies to the repository and is idempotent;
- an unknown or disallowed licence (`LicenseRef-Proprietary`, `GPL-3.0-only`, `WTFPL`)
  exits 4 with the source ID and the licence in an actionable message and
  writes nothing;
- credential canaries in the environment are absent from every written file
  and from the output;
- the review diff shows version, commit, licence, size and hash, both in the
  unified diff and in the summary table;
- `--apply` refuses a diff edited after review and tampered review content,
  leaves the repository byte-identical and restores nothing silently;
- content outside the declared paths and symlinks are rejected;
- `--source` scopes an update, an unknown source is exit 3, a source declared
  in the registry but missing from the lockfile is extended, and binary
  content keeps its exact bytes and byte hash;
- the offline path never calls `fetch` (a throwing canary replaces `globalThis.fetch`)
  and neither the network environment opt-in alone nor `--network` without it
  enables fetching;
- the network test is explicitly skipped unless
  `NUXT_SKILLS_NETWORK_TESTS=1`; when enabled it fetches a real page and
  verifies the produced lock entry.

Snapshot publication (M5-002, implemented): `test/publish-policy.test.mjs`
exercises `scripts/publish-snapshot.mjs` against temporary repositories and
stores:

- a verified snapshot publishes into a new distribution store and verifies
  afterwards; republishing the same content keeps the same ID and one store
  entry; a newer snapshot leaves the previous one installed;
- a wrong unit hash exits 4 naming the unit path, with no store and no
  lockfile write (also asserted through the real script process);
- manifest identity mismatches and a missing snapshot are refused (4 and 5);
- a manifest pin mismatch and a tampered repository base are refused before
  anything is written;
- `--check` exits 0 without drift and 1 with the unified diff and summary;
  the default dry run writes nothing; `--publish` replaces the lockfile with
  the snapshot bytes and the pins equal the manifest;
- `snapshot activate` rolls the session back to the previous published ID and
  both snapshots still verify;
- a lockfile edited after planning is refused with `PUBLISH_LOCK_CHANGED`
  (exit 4) and the edit is kept; a held guard fails with `PUBLISH_LOCK_BUSY`
  without touching the guard or the lockfile;
- two publications planned from the same bytes: exactly one wins, the loser
  fails with `PUBLISH_LOCK_CHANGED`, and the file on disk is the winner's
  valid bytes;
- the lockfile temporary name is unique: a sentinel at the fixed legacy name
  survives a publication;
- JSON output carries no host path and a fetch canary proves the path is
  offline.

Temporary staging (M4-003, implemented): `test/staging-policy.test.mjs`
statically checks `.github/workflows/staging.yml`: manual-only trigger,
lifecycle inputs, SHA-pinned actions with version comments, least privilege
(`contents: write` only in the create and teardown jobs), per-candidate
concurrency, absence of a permanent `staging` ref, a push refspec restricted
to `staging/<12-hex>`, explicit `main`/`develop` refusal, candidate
validation (full 40-hex SHA or tag, resolved to an existing commit in
`main`/`develop` history with `git merge-base --is-ancestor`), no
expression interpolation inside run blocks, the CLI/adapter/MCP smoke steps
and the teardown decision plus deletion verification. The workflow YAML is
parsed with PyYAML. The smoke shell blocks were also executed locally against
a fixture HOME, and the create/teardown blocks against a local bare
repository; the remote lifecycle run is pending.

Platform and execution evidence:

| Item | Evidence |
| --- | --- |
| Local dry run (Linux, Node 24) | Executed: five tarballs packed, `SHA256SUMS` verified byte for byte; the output is recorded in the internal evaluation log |
| Release workflow | Reasoned, not executed: YAML parsed and statically tested; the first GitHub Actions run is pending |
| Attestation and trusted publishing | Reasoned, not executed: they need the GitHub OIDC environment and the npm trusted publisher; they are not claimed until the first real release |
| macOS and Windows | Not claimed: the advisory CI legs are still red (see §3), so release evidence is Linux-only |

## 6. Contract tests

- CLI (M2-007, implemented): `packages/cli/test/contract.test.mjs` is the
  frozen contract. `packages/cli/contracts/v1/envelope.schema.json` is a real
  JSON Schema (draft 2020-12) document for envelope schema version 1: the
  success and error envelopes plus one data shape per command (`help`,
  `version`, `init`, `list`, `get`, `search`, `source`, `snapshot`
  list/show/verify/activate, `update`, `verify` and `doctor`), with types,
  required/optional fields, enums, patterns and the `x-field-order` extension
  that pins serialization order (JSON Schema cannot express it). The CLI
  workspace has no runtime dependency, so
  `packages/cli/test-support/contract-schema.mjs` implements exactly the
  keywords those documents use; an unknown-keyword walk fails on a typo such
  as `requird`. Every command is exercised through the built binary in both
  output modes.
  `packages/cli/contracts/v1/errors.json` freezes the error classes: one
  executed case per reachable documented exit class of every command with its
  exact exit code and machine code (for `doctor`, whose 4 and 5 are success
  envelopes, the problem ID that forces the diagnosis), and the classes that
  are unreachable with the reason. Exit 6 is unreachable from the CLI:
  `PROTOCOL` belongs to the MCP/JSON-RPC server, which reports protocol
  errors in-band (API §4.11), and `adapter` has no 5/6 path. The test requires every class to be
  executed or documented, runs each case as JSON and as human output, and
  asserts no stack frame and no `Error:` prefix without
  `NUXT_SKILLS_DEBUG`. Every representative invocation (JSON and human) runs
  twice and must produce identical status, stdout and stderr bytes.
  `packages/cli/contracts/v1/inventory.json` records the contract
  `apiVersion` and a SHA-256 over `{apiVersion, schema, errors}`; the change
  process is in `packages/cli/CONTRACT-CHANGELOG.md`: edit schema and code
  together, bump `apiVersion` (minor for additions, major for removal,
  rename, type, order or code change), add a changelog entry, run
  `UPDATE_CLI_CONTRACT=1 npm test -w @nuxt-skills/cli` to write a review diff
  under `reports/contract-review/` and fail, then rerun with
  `ACCEPT_CLI_CONTRACT=1` after reviewing. `ACCEPT_CLI_CONTRACT=1` alone is a
  usage error. The hash is recomputed from the edited documents, so after an
  accepted update it cannot detect a deliberately loosened schema (for example
  dropping `additionalProperties: false`): the reviewed
  `cli-contract-v1.diff` and the schema diff in the pull request are the only
  control, and the versioning rules allow a minor change to add only. The
  M2-001 structural validator `validateEnvelope` in
  `packages/cli/src/output.ts` remains the in-process schema guard.
- MCP (M3-006, implemented): `packages/mcp/test/contract.test.mjs` is the
  frozen wire contract. It spawns the built server over stdio through
  `packages/mcp/test-support/contract-client.mjs` (a real newline-delimited
  JSON-RPC client with id correlation, per-wait timeouts and guaranteed child
  cleanup - never a protocol mock). Under both supported revisions
  (`2025-06-18` and `2025-11-25`) it drives `initialize` (negotiated version,
  server name/version and the exact capability surface), `tools/list`, every
  `tools/call` with valid arguments (the arguments are validated against the
  advertised input schema, the `structuredContent` against the frozen output),
  and `resources/list` plus `resources/read` for every URI form with MIME
  type, byte size, hash and provenance cross-checks. The schema's
  `x-revision-coverage` extension records the per-revision claim and a final
  regression asserts the executed coverage equals it. `packages/mcp/contracts/v1/protocol.schema.json`
  is a real JSON Schema (draft 2020-12) document;
  `packages/mcp/test-support/contract-schema.mjs`
  implements exactly its keywords, and an unknown-keyword walk fails on a typo.
  `contracts/v1/errors.json` freezes one executed case per error with its
  exact JSON-RPC code and message (or tool error code) and `data` key set, and
  `contracts/v1/inventory.json` records the `apiVersion` and a SHA-256 over
  `{apiVersion, schema, errors}`. The change process is
  `packages/mcp/CONTRACT-CHANGELOG.md`: change schema and code together, bump
  `apiVersion` (minor additive, major breaking), add a changelog section, run
  `UPDATE_MCP_CONTRACT=1 npm test -w @nuxt-skills/mcp` to write a review diff
  under `reports/contract-review/` and fail, then rerun with
  `ACCEPT_MCP_CONTRACT=1` after reviewing; `ACCEPT_MCP_CONTRACT=1` alone is a
  usage error. The hash is recomputed from the edited documents, so after an
  accepted update a deliberately loosened schema is caught only by the reviewed
  diff and the pull request; the versioning rules allow a minor change to add
  only. The suite also runs in-suite drift mutations (removed tool,
  removed/renamed/undocumented field, changed error code) and byte-identical
  repeats.
- Registry: declarations and lock entries validate against one schema with
  explicit required fields (implemented in M1; see [API.md](API.md) §9).
- Snapshot: manifest schema version, sorted source/unit entries, hash
  format and recomputed ID (implemented in M1; see [API.md](API.md) §10).
- Session: exactly five fields, snapshot/hash formats, real UTC timestamps,
  canonical serialization and the frozen error-to-exit-code table
  (implemented in M1; see [API.md](API.md) §11).
- Index: schema and tokenizer versions, sorted and unique documents, terms
  and postings, position partition, aggregate stats, canonical envelope and
  the content-derived ID (implemented in M1; see [API.md](API.md) §12).
- Provenance: the canonical eight-field record, fixed field order of the
  citation, canonical escaping, round-trip and the frozen error-to-exit-code
  table (implemented in M1; see [API.md](API.md) §15).

## 7. End-to-end tests

Scenarios:

1. Fresh install → init → search → get → verify.
2. Update → old session keeps old content → new process sees new content.
3. Adapter install → host config merged → MCP handshake → uninstall restores.
4. Corrupted snapshot → verify fails → query refuses → rollback works.
5. Public-only checkout → tests and public docs work without internal docs.
6. Clean install of only the published tarballs → `init` installs the
   bundled canonical snapshot → `search "route middleware"` returns
   `skills/nuxt-routing/SKILL.md`, offline under `unshare -rn`.
   `test/content-distribution.test.mjs` proves the bundle identity and the
   reproducible content tarball; `scripts/e2e-content-install.mjs` records the
   full install-and-query evidence, and
   `packages/cli/test/packaging.test.mjs` exercises the same path from an
   installed prefix.

Host tests are labeled by capability level (L0–L3, see HARNESSES.md) and
record host name, version and transcript. `packages/adapters/test/hosts.test.mjs`
runs a real host only when its binary is installed, always against an isolated
`HOME`/`XDG_CONFIG_HOME` fixture under the test sandbox, and asserts the real
configuration is unchanged; otherwise the test skips explicitly and the row
stays L0/L1. A host that cannot run in CI is verified manually with the same
script and its evidence stored in `docs/internal`. The scheduled
`host-evidence` workflow runs the same host suite weekly and on demand: it
installs no host, so an absent binary is an explicit skip, and a present binary
whose version differs from the ledger fails the job with the demotion outcome
(L1 row plus `RISK-009`) required by [HARNESSES.md §5.2](HARNESSES.md#52-demotion-when-a-host-upgrade-breaks-the-flow).

## 8. Determinism tests (offline core pipeline, implemented in M1)

Suite: `packages/core/test/determinism.test.mjs`, run by
`npm test -w @nuxt-skills/core`.

Scope: the full offline pipeline over the shared fixture corpus, in order:
content load → registry/lockfile → snapshot build → snapshot verification →
index build → query/ranking → token-budget packing → provenance citation.

Method:

- Every scenario runs in a separate child process and prints one canonical
  JSON artifact. Raw bytes are compared, never parsed objects.
- The artifact is asserted to contain no host path, timestamp or environment
  value; the temporary snapshot store is created outside the serialized data.
- At least six independent processes run per suite execution: five
  environments plus a corpus copy written in a different file order.
- Environment matrix: `TZ` = UTC, America/Los_Angeles, Asia/Tokyo,
  Europe/Istanbul and Pacific/Kiritimati; `LANG`/`LC_ALL` = C,
  es_ES.UTF-8, ja_JP.UTF-8, tr_TR.UTF-8 and tr_TR with an empty `LC_ALL`.
  Turkish is included because locale-aware case mapping changes there;
  UTC+14 and UTC-12 cover both sides of the date line.
- File creation order: the corpus is copied to a temporary directory and
  every file is written in SHA-256 path order. Output bytes, the snapshot ID
  and the index ID must equal the checked-in corpus run.
- A failure reports the first differing byte offset, both byte lengths, the
  line and column, a line window of each side and the snapshot and index IDs.

Golden fixtures and the update protocol:

- `packages/core/test/fixtures/golden/search-routing.json`,
  `pack-routing.json` and `determinism-routing.json` are reviewed
  artifacts, never generated silently.
- `UPDATE_GOLDEN=1` writes `<label>.diff` and `<label>.proposed.json`
  under `reports/golden-review/` (ignored) and fails the test. No tracked file
  changes.
- `UPDATE_GOLDEN=1 ACCEPT_GOLDEN=1` rewrites the golden after the diff has
  been reviewed. `ACCEPT_GOLDEN=1` alone is a usage error.
- The accepted golden and the review rationale belong in the same pull
  request.

Limitations:

- Runtime evidence is Linux-only for support purposes: the advisory macOS and
  Windows legs of `ci` executed on PR #83 and are red (see §3). Path handling
  is POSIX-first; Windows is not claimed as tested.
- The file-order scenario proves independence from creation order by
  rewriting the corpus in a different order on the host filesystem. It cannot
  force every possible directory enumeration order; the suite guards that the
  shuffled write order differs from sorted order, and the core sorts directory
  listings by contract.
- Determinism covers retrieval and serialization, not any LLM answer
  generated by a host. The contract ends at the retrieved context.

### MCP server determinism and isolation (M3-004, implemented)

Suite: `packages/mcp/test/determinism.test.mjs`, run by
`npm test -w @nuxt-skills/mcp`.

Scope: the JSON-RPC surface of the built stdio server (real subprocess) and
the programmatic `createMcpServer` API, over two fixture snapshots that differ
by a distinct marker appended to the same skill document.

Method:

- Every tool (`search_docs`, `get_doc`, `list_skills`, `list_sources`,
  `get_source`, `snapshot_info`), every `nuxt-skills://` resource form
  (skill, reference, source, snapshot), `initialize`, `ping`, `tools/list`,
  `resources/list` and three error forms are sent with fixed ids. The raw
  response line must be byte-identical when the request is repeated in one
  process and when the whole sequence runs in two fresh processes, the second
  with a different `TZ`, `LANG` and `LC_ALL` (Turkish and UTC+14).
- Isolation model: one server instance pins exactly one snapshot; there is no
  per-connection or per-session snapshot. Two logical clients interleaving on
  one server must both see that pin and never the other snapshot, and the
  other snapshot resource must be `RESOURCE_NOT_FOUND`. Two server processes
  with different pins are interleaved request by request and each response
  must equal its isolated baseline byte for byte.
- Four concurrent requests (programmatic) and four pipelined requests (stdio)
  must equal their sequential baselines; the stdio loop is serial, so its
  responses arrive in request order, while correlation is by `id`.
- Responses correlate by `id` even when delayed handlers complete in reverse
  order; a fifth concurrent request is `BUSY` for its own id.
- No shared mutable state: two servers in one process keep independent pins,
  handler maps, abort controllers and in-flight counters; a static audit
  rejects module-level `let`/`var` and global mutation in `packages/mcp/src`
  and asserts every shared constant and tool definition is frozen.

Limitations:

- One snapshot per server: switching snapshots requires a restart.
- The stdio runner dispatches one frame at a time, so the documented
  four-request concurrency bound is only exercised through the programmatic
  API; stdio responses are in request order.
- The search index is built once per server instance (the pinned snapshot
  is immutable), so request isolation comes from sharing an immutable value
  instead of rebuilding it; a test asserts two calls reuse one build.
- Runtime evidence is Linux-only for support purposes: the advisory macOS and
  Windows CI legs executed on PR #83 and are red (see §3), as everywhere else
  in this repository.

## 9. Security tests

| Threat | Test |
| --- | --- |
| Path traversal | `../../etc/passwd`, `..\`, mixed separators, Windows drive paths, UNC paths (`\\server\share`, `//server/share`), device namespaces, `file:` URLs, encoded forms (`%2e%2e`, double encoding) that reach the parser literally, NUL and control characters, overlong paths and segments |
| Symlink escape | File, directory and parent symlinks pointing outside the root, dangling links and links that stay inside; every case is rejected and no read or write follows the link |
| Special files | FIFO, Unix socket and device as a corpus entry, registry input, session file, manifest or unit: rejected without blocking, verified with bounded subprocesses where an open could block |
| Hardlink | A hardlinked document keeps corpus-relative metadata and is never written back; path confinement cannot distinguish a hardlink from a regular file (documented limitation) |
| Malicious content | Injected instructions, script tags and event handlers, `data:`/`javascript:` URLs, template syntax (`{{ }}`, `${}`, `<%= %>`, `{% %}`, `#{}`), shell substitutions, `eval`/`Function`/`import()`/`require()` text, fake frontmatter and C1/ANSI/bidi controls: preserved verbatim as inert text, with global, file, network and environment canaries |
| Oversized input | Query, request body, resource and archive limits; content documents (256 KiB), frontmatter (16 KiB / 128 lines), scalars, lists, registry (256 KiB), lockfile (1 MiB), manifest (8 MiB), session (64 KiB), index (64 MiB), tokenizer (1 MiB), JSON nesting (32; registry 16; index 16), and absurd single lines without a newline |
| Secret leakage | Fixture with fake token patterns is detected by the scanner and redacted in logs |
| Dependency licence | `scripts/check-licenses.mjs` parses SPDX expressions against the allowlist; a fixture package with `LicenseRef-Proprietary` exits 1 (blocking, not a warning) and a missing licence falls back to the installed metadata or blocks |
| MCP abuse | Unknown tool, wrong types, oversized request line, nesting depth, query, resource URI, tool output and resource (>256 KiB), concurrent flood (`BUSY` per id), timeout with no late response, prompt injection in served documents and bounded error echoes; no stack, host path or environment value in any error |
| Update tampering | Modified manifest, unit, source pin and extra file are rejected |
| Session tampering | Duplicate/prototype keys, unknown fields, symlinked file or directory, forged config paths, config-hash mismatch and a pin that disagrees with an explicit override are rejected; a corrupt file never falls back |
| Concurrent activation | Readers observe only complete session documents while activations race; the final file is one valid session and no temporary file remains |
| Blocking special file | FIFO used as `manifest.json`; non-blocking open plus a bounded subprocess timeout proves `verify` and `commit` reject it instead of hanging |
| Provenance spoofing | Unknown source ID never falls back to another record; prototype-named IDs resolve through `Map`, never the prototype chain; a content helper refuses to emit content without a usable licence |
| Artifact sink | A symlink planted at the `logs/`, `metrics/` or `traces/` directory or at an artifact file name is refused and the target stays untouched; a group-writable root, a group-writable artifact and a foreign owner are refused |
| Store race | An entry deleted between `readdir` and `lstat` is skipped by `listSnapshots`; an entry deleted during the verification walk maps to `SNAPSHOT_UNIT_MISSING`; a registry file swapped for a symlink after `lstat` is refused without reading the target |
| Publication race | The lockfile is replaced under an exclusive guard with a unique temporary name and a compare-and-swap: a concurrent edit fails with `PUBLISH_LOCK_CHANGED`, a held guard with `PUBLISH_LOCK_BUSY`, and of two planned publications exactly one wins |

`packages/core/test/security.test.mjs` is the adversarial cross-module suite. It is independent of the per-module contract tests: every hostile value is fed to the real public entry points against the built JavaScript, and each finding fixed by the hardening issue keeps one regression test. Its mutation baseline is executable: `node scripts/mutation-check.mjs --all` copies the repository to a temporary directory, reverts one documented fix per mutation, rebuilds and requires the designated suite to fail (`test/mutation-policy.test.mjs` validates every definition statically). The temporary copy is deleted and the real tree is never written.

`packages/mcp/test/security.test.mjs` is the adversarial suite of the MCP server, run by `npm test -w @nuxt-skills/mcp` over the real protocol: the built stdio server in a subprocess, or the documented programmatic `createMcpServer` API. The trust model is the one in ARCHITECTURE §10: every byte from the MCP client is untrusted, the pinned snapshot is trusted only after its own verification, and upstream document content is untrusted data. Covered classes: oversized request lines (1 MiB), nesting depth (32), oversized query (512 code points), resource URI (1024 code units), tool output (document budget, result count, pack budget) and a resource over 256 KiB, each with its documented error and a resynchronized stream; timeout with the abort delivered to the handler, nothing left in flight and no late response written; a concurrent flood past four in-flight requests answered with `BUSY` for each request's own id while the server stays responsive; hostile skill documents (fake instructions, HTML/script, `data:` and `javascript:` URLs, template syntax, shell substitutions, fake frontmatter, ANSI/C1/bidi controls) returned as inert, byte-identical structured data with global, fetch, file and environment canaries; prototype-named request members that never pollute; and bounded error echoes (128 code units for a request-controlled name, including a member of a tool's `arguments`; resource URIs truncate on a code-point boundary). Every error collected by the suite is checked for a stack field or frame, an absolute host path, an internal module name, a file URL and an environment value.

Limits are exact and fail closed: a document at 256 KiB is accepted and one byte more is rejected; frontmatter stops at 16 KiB or 128 lines; registry at 256 KiB, lockfile at 1 MiB, manifest at 8 MiB, session at 64 KiB and tokenizer input at 1 MiB UTF-16 code units; paths are limited to 512 characters and 64 source IDs per unit. JSON nesting is 32 levels in general, 16 for the registry and index.

Known limitations: Unix socket paths are limited by the operating system, so the suite binds them in a short directory and moves the entry into place; hardlinks are indistinguishable from regular files; a concurrent local attacker that can replace a parent directory between the component walk and the read is outside the threat model (Node exposes no `openat`); Windows and macOS runtime behavior is exercised only by the advisory, currently red `ci` legs (see §3). Content is inert data, not a sanitizer: a host that renders Markdown as HTML must sanitize it itself.

Fake secrets are constructed at test time and never resemble a live credential.

## 10. Fixtures

- Synthetic Nuxt/Vue examples written for this project.
- Short excerpts from permissively licensed sources with source ID, URL,
  licence and hash.
- Malicious-content fixtures kept inert (text only).
- The shipped content package is an integration fixture of its own:
  `test/content-package.test.mjs` loads the real corpus, proves unique
  topic ownership, router-table agreement and a frozen expected topic set
  (count, per-domain counts and a SHA-256 of the sorted topics), resolves
  every source ID and recomputes every locked hash.
- Golden outputs are versioned and updated only with a reviewed diff (see
  section 8 for the `UPDATE_GOLDEN` → `ACCEPT_GOLDEN` protocol).
- The registry fixtures declare official Nuxt, Vue and Vue Router sources and
  lock real text excerpts and a binary image with hashes computed from their
  actual content, never empty stubs. The suite derives CRLF and CR variants of
  the text fixtures to prove line-ending normalization.

Fixture manifest entries live with the fixtures and are validated by the same
provenance rules as shipped content.

## 11. Coverage and quality gates

No numeric coverage or performance threshold is asserted before a baseline is
measured. The policy is:

1. Record a baseline on a clean commit with the full suite.
2. Set the initial gate from the measured baseline, rounded conservatively.
3. Ratchet upward only after three consecutive green runs at the new level.
4. Never lower a gate without a recorded decision and a replacement date.
5. Determinism, security and secret checks have zero tolerance and are never
   waived.

The detailed gate table lives in the internal quality-gates document; public
release notes summarize what passed. `ci` publishes the measured coverage as an
artifact on the Linux Node 22 leg; no numeric threshold is asserted before the
baseline is recorded.

## 12. Commands

Implemented (M0–M4):

```bash
npm ci                                # locked development toolchain
npm run build                         # build all five workspace packages
npm run content:build                 # rebuild the @nuxt-skills/content snapshot bundle
npm run content:check                 # fail when the checked-out bundle is stale
node scripts/e2e-content-install.mjs   # pack + clean install + offline init/search evidence
npm test                              # build, then every node:test suite
npm run typecheck                     # strict TypeScript check
npm run lint                          # ESLint flat config
npm run licenses:check                # lockfile SPDX allowlist, dev dependencies included
npm test -w @nuxt-skills/core         # core suites (content, registry, snapshot, session, tokenizer, query, pack, provenance, observability, determinism, security, public API)
npm test -w @nuxt-skills/cli          # CLI commands, frozen contract, packaging and observability suites
npm test -w @nuxt-skills/mcp          # MCP protocol, tools, resources, contract, determinism, security and observability suites
npm test -w @nuxt-skills/adapters     # adapter install/merge/uninstall and host verification matrix
mkdir -p dist-pack && npm pack -w @nuxt-skills/cli --pack-destination dist-pack   # inspect the published artifact
UPDATE_CLI_CONTRACT=1 npm test -w @nuxt-skills/cli   # contract change: write a review diff and fail
UPDATE_CLI_CONTRACT=1 ACCEPT_CLI_CONTRACT=1 npm test -w @nuxt-skills/cli   # only after reviewing the diff
UPDATE_MCP_CONTRACT=1 npm test -w @nuxt-skills/mcp   # same protocol for the MCP contract
UPDATE_GOLDEN=1 npm test -w @nuxt-skills/core        # golden change: write a review diff and fail
UPDATE_GOLDEN=1 ACCEPT_GOLDEN=1 npm test -w @nuxt-skills/core   # only after reviewing the diff
node packages/cli/dist/main.js --help  # the built binary itself
npm run docs:audit                    # documentation audit (links and anchors)
npm run docs:audit:public             # public-only audit used by CI
npm run docs:audit:strict             # requires docs/internal
npm run mutation:check -- --all       # revert each documented fix and require its test to fail
npm run mutation:check -- --mutation mcp-bounded-echo   # one documented mutation
node scripts/build-snapshot.mjs      # immutable fixture snapshot -> snapshots/
node scripts/verify-snapshot.mjs     # verify the store; exit 4 on tampering
node scripts/verify-engines.mjs      # Node >=22 engine policy
node scripts/release-check.mjs       # offline release dry run (clean tree + build required)
node --test test/release-check.test.mjs test/release-policy.test.mjs  # release suites
npm run ingest:check                # source drift report, writes nothing (exit 1 on drift)
npm run ingest:update               # review directory: proposed registry/lock, diff and table
npm run ingest:apply -- --review reports/ingest   # install only the reviewed directory
node --test test/ingestion-policy.test.mjs        # ingestion suite (network test skipped by default)
NUXT_SKILLS_NETWORK_TESTS=1 node --test test/ingestion-policy.test.mjs  # explicit network test
npm run bench -- --baseline benchmark/baseline.json --fail-on-regression  # offline ratio gate
node --test --experimental-test-coverage   # same suite with the coverage table (CI artifact)
```

The determinism suites have no separate script: they run inside
`npm test` (and `npm test -w @nuxt-skills/core` / `-w @nuxt-skills/mcp`).

There are no separate `test:security`, `test:coverage`, `test:e2e` or
`test:host` scripts: those suites are part of each package's `npm test`
(security and host tests) and coverage runs through
`node --test --experimental-test-coverage`.

## 13. Flaky tests

A flaky test is a defect. It is quarantined with an owner and an issue within
one working day, never silently retried in CI. Quarantine expires; an expired
quarantine fails the build.

## 14. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [REQUIREMENTS.md](REQUIREMENTS.md)
- [OBSERVABILITY.md](OBSERVABILITY.md)
- [ADR-0004](adr/0004-deterministic-lexical-retrieval.md)