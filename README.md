# Nuxt Super Skills · Public documentation

Public architecture, requirements, API, testing and operations documentation
for [Nuxt Super Skills](https://github.com/enerBydev/Nuxt-Super-Skills): a
portable, versioned Nuxt fullstack knowledge pack for AI agents, exposed
through a CLI and a read-only MCP server.

**Status: M5 complete; v0.1.0 release candidate; v1.0 readiness review NO-GO.** M0 documentation and governance are
complete; the offline knowledge core (M1), the `nuxt-skills` CLI with every
command implemented and a frozen output contract (M2–M3), the read-only MCP server and the host
adapters with an evidence-backed host matrix (M3), and the release, staging,
observability, benchmark and security work (M4) are implemented. The current
package version is `0.1.0`, the ISS-M4-008 release candidate, and nothing is
published to npm yet: the `v0.1.0` tag is created on `main` after promotion,
so it is not a shipped version. M5 adds the ingestion pipeline, snapshot publication, the retrieval evaluation harness, the reproducible quality dashboard and the first domain-expansion wave, and records two no-go decisions: ADR-0013 (cloud mirror) and ADR-0014 (multi-agent runtime). The v1.0 readiness review concludes NO-GO with owner-assigned blockers, so v1.0 is not declared. The release content is the canonical pack snapshot
`sha256:00803f06510ca7bc439da3c3031ca73d3235ca3e2728e40064d2ab175e7f0322`,
shipped by `@nuxt-skills/content` and installed by `nuxt-skills init` from a
clean `npm install`. The fixture-corpus snapshot
`sha256:5fe2ea3927b5c7563a9aa03800bbaceb9551356b46ac97f6ee423c25eb8e9578`
is test-only. Only Linux is a supported platform today, and only Claude Code
reaches capability level L2 in the host matrix. Documents state what is
specified, what is planned, and what has been verified.

## Index

| Document | Contents |
| --- | --- |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Layers, data model, flows, invariants, profiles and boundaries |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional and non-functional requirements with verifiable criteria |
| [PROVENANCE.md](PROVENANCE.md) | Source records, hashing, licensing and untrusted-content model |
| [HARNESSES.md](HARNESSES.md) | Agent Skills, AGENTS.md, adapter strategy and host matrix |
| [API.md](API.md) | Implemented core contracts (content, registry, snapshot, config, session, tokenizer/index, query/ranking, packing, provenance, snapshot context and observability), the CLI global surface and every command with its frozen output contract (§3, §7), and the MCP tools, resources and frozen wire contract (compatibility and deprecation policy in §5.6), with schemas, limits and exit codes |
| [TESTING.md](TESTING.md) | Test pyramid, contract suites (CLI and MCP), determinism, security, host and fixture strategy |
| [OBSERVABILITY.md](OBSERVABILITY.md) | What is monitored, measured, traced, observed and tested |
| [RELEASE.md](RELEASE.md) | Branch topology, staging, snapshots, promotion and rollback |
| [FILE-MANIFEST.md](FILE-MANIFEST.md) | Every file in this repository with purpose and verification |

## Architecture decisions

| ADR | Decision |
| --- | --- |
| [ADR-0001](adr/0001-router-and-domain-skills.md) | Router skill plus domain skills instead of one mega-skill |
| [ADR-0002](adr/0002-shared-ts-core-for-cli-and-mcp.md) | One TypeScript core shared by CLI and MCP |
| [ADR-0003](adr/0003-immutable-snapshots-and-session-pinning.md) | Immutable content-addressed snapshots and session pinning |
| [ADR-0004](adr/0004-deterministic-lexical-retrieval.md) | Deterministic lexical retrieval; no embeddings in the MVP |
| [ADR-0005](adr/0005-read-only-mcp-mvp.md) | Read-only MCP surface in the MVP |
| [ADR-0006](adr/0006-docs-federation-with-submodules.md) | Public/private documentation federation with submodules |
| [ADR-0007](adr/0007-branch-model-main-develop-staging.md) | `main`, `develop` and temporary on-demand `staging` |
| [ADR-0008](adr/0008-two-agent-dev-eval-loop.md) | Developer/evaluator loop with one branch, worktree and PR per issue |
| [ADR-0009](adr/0009-node-stdlib-first-minimal-dependencies.md) | Node standard library first; dependencies need justification |
| [ADR-0010](adr/0010-provenance-and-untrusted-content.md) | Versioned provenance and untrusted source content |
| [ADR-0011](adr/0011-adapter-capability-matrix.md) | Adapters only claim what the host matrix verifies |
| [ADR-0012](adr/0012-offline-first-profiles.md) | Offline-first profiles with an optional future cloud mirror |
| [ADR-0013](adr/0013-cloud-profile-decision.md) | No cloud mirror in the MVP line (spike decision and reopening conditions) |
| [ADR-0014](adr/0014-multi-agent-runtime-decision.md) | No multi-agent runtime in the MVP line (options compared, structural measurement, decision and missing evidence) |

## Scope of the MVP

- A router skill that owns dispatch and one skill per Nuxt domain.
- A shared TypeScript/Node core used by the `nuxt-skills` CLI and by a
  read-only documentary MCP server.
- Immutable snapshots: an update never changes the content of an active
  session.
- Official sources recorded with version, commit, SHA-256 hash, licence and
  public URL.
- Deterministic retrieval for identical snapshot, query and options. LLM
  answers are explicitly outside that guarantee.
- No embeddings, no action-taking MCP tools and no runtime multi-agent
  orchestration in the MVP.

## Related repositories

- Main repository: <https://github.com/enerBydev/Nuxt-Super-Skills>
- This documentation repository: <https://github.com/enerBydev/Nuxt-Super-Skills-docs>
- Internal engineering documentation: private repository, submodule
  `docs/internal` of the main repository. It is never required to build or
  test public code.

## Licence

Documentation in this repository is licensed under CC-BY-4.0; see
[LICENSE](LICENSE).