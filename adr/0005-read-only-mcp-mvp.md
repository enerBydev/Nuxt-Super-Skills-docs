# ADR-0005: Read-only MCP surface in the MVP

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-004`, `REQ-F-019`, `REQ-NF-009`

## Context

MCP servers can expose tools that execute actions. The product need is documentary: retrieve skills, references, sources and snapshot metadata. Write or shell tools would create a large attack surface, require sandboxing and permissions, and are not needed to prove the value.

## Decision

The MVP MCP server exposes only read-only tools (`search_docs`, `get_doc`, `list_skills`, `list_sources`, `get_source`, `snapshot_info`) and read-only resources. No filesystem writes, shell, network fetch, sampling or elicitation. The server reads the pinned snapshot and its own configuration only.

## Alternatives considered

- **Action tools (install, update, run commands).** Rejected for the MVP: security and permission complexity; the CLI already covers them.
- **Sampling/LLM calls from the server.** Rejected: the server is a knowledge provider, not a model orchestrator.
- **No MCP, only skills.** Rejected: MCP is the interoperable documentary surface for hosts and gives structured provenance.

## Consequences

- Positive: small trust boundary, simple review, no sandbox requirement, easy to test.
- Negative: MCP cannot install or update content; users use the CLI or an adapter.
- Future: any action tool requires a new ADR, explicit user consent and a sandbox design.