# File manifest

Every tracked file in this repository, with its purpose and how it is verified.
The documentation audit (`node scripts/audit-docs.mjs` from the main worktree)
fails if a file is missing here or an entry does not exist.

| Path | Purpose | Verification |
| --- | --- | --- |
| `LICENSE` | CC-BY-4.0 licence for the documentation | Reviewed by maintainers; referenced from README.md |
| `README.md` | Entry point and index for every public document and ADR | Documentation audit: link and reachability check |
| `ARCHITECTURE.md` | System layers, data model, flows, invariants, profiles and boundaries, plus the MCP state and isolation model (§8.1) | Reviewed against ADRs; audit link check |
| `REQUIREMENTS.md` | Functional and non-functional requirements with verification and phase | Audit: unique `REQ-*` IDs and resolvable references |
| `PROVENANCE.md` | Source records, hashing, licence policy and untrusted-content model | Reviewed against ADR-0010; audit link check |
| `HARNESSES.md` | Skills/AGENTS.md/adapter strategy, host capability matrix and the scheduled L2 evidence enforcement (§5.3) | Reviewed against ADR-0011; matrix evidence rule checked in evaluation and by `packages/adapters/test/hosts.test.mjs`; `test/host-evidence-policy.test.mjs` checks the workflow |
| `API.md` | Implemented core contracts (content, registry, snapshot, config, session, tokenizer, index, query/ranking, packing, provenance, snapshot context and observability), implemented CLI contracts (skeleton, init, read commands, source, snapshot, update, verify, doctor, adapter; frozen schema and change process in §3, §4.0 and §7; package artifact in §4.0 and POSIX path serialization in §6) and the MCP tools, resources and frozen wire contract (compatibility in §5.6), with schemas, limits and exit codes | Core, CLI and MCP tests in the main repository, including the frozen CLI/MCP contract, packaging and determinism suites; audit link check |
| `TESTING.md` | Test pyramid, determinism (core pipeline and MCP server), security, host and fixture methodology, the frozen CLI and MCP contract suites with their change processes, the CLI packaging smoke test with its platform matrix (executed vs reasoned), the benchmark methodology and ratio gate, the retrieval evaluation harness, the reproducible quality dashboard with its artifact sources and exit codes, the release/staging policy suites, the `ci` quality matrix with its exact platform claims, the documentation anchor validation, the executable mutation baseline and the scheduled L2 host-evidence workflow | Reviewed against the internal quality gates; audit link check |
| `OBSERVABILITY.md` | Signals, schemas, metric and span catalogs, privacy rules | `packages/core/test/observability.test.mjs`, the CLI and MCP wiring suites; audit link check |
| `RELEASE.md` | Branch topology, staging, promotion, artifacts and rollback | Reviewed against ADR-0007; the release checklist is prepared in M4 and the first real release is ISS-M4-008 |
| `FILE-MANIFEST.md` | This inventory | Documentation audit: every file listed exactly once |
| `adr/0001-router-and-domain-skills.md` | ADR: router plus domain skills | Audit: unique ADR ID, filename match, linked from README |
| `adr/0002-shared-ts-core-for-cli-and-mcp.md` | ADR: shared TypeScript core | Audit: unique ADR ID, filename match, linked from README |
| `adr/0003-immutable-snapshots-and-session-pinning.md` | ADR: immutable snapshots and session pinning | Audit: unique ADR ID, filename match, linked from README |
| `adr/0004-deterministic-lexical-retrieval.md` | ADR: deterministic lexical retrieval | Audit: unique ADR ID, filename match, linked from README |
| `adr/0005-read-only-mcp-mvp.md` | ADR: read-only MCP in the MVP | Audit: unique ADR ID, filename match, linked from README |
| `adr/0006-docs-federation-with-submodules.md` | ADR: public/private docs federation | Audit: unique ADR ID, filename match, linked from README |
| `adr/0007-branch-model-main-develop-staging.md` | ADR: branch model and ephemeral staging | Audit: unique ADR ID, filename match, linked from README |
| `adr/0008-two-agent-dev-eval-loop.md` | ADR: developer/evaluator loop | Audit: unique ADR ID, filename match, linked from README |
| `adr/0009-node-stdlib-first-minimal-dependencies.md` | ADR: standard library first | Audit: unique ADR ID, filename match, linked from README |
| `adr/0010-provenance-and-untrusted-content.md` | ADR: provenance and untrusted content | Audit: unique ADR ID, filename match, linked from README |
| `adr/0011-adapter-capability-matrix.md` | ADR: adapter capability claims | Audit: unique ADR ID, filename match, linked from README |
| `adr/0012-offline-first-profiles.md` | ADR: offline-first profiles | Audit: unique ADR ID, filename match, linked from README |
| `adr/0013-cloud-profile-decision.md` | ADR: no cloud mirror in the MVP line, with the measured local approximation, privacy, authentication, cost and reopening conditions | Audit: unique ADR ID, filename match, linked from README |
| `adr/0014-multi-agent-runtime-decision.md` | ADR: no multi-agent runtime in the MVP line, with the three options compared on security, determinism, cost and maintainability, the structural measurement and the missing evidence for a future go | Audit: unique ADR ID, filename match, linked from README |