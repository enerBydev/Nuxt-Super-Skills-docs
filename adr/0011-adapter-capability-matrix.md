# ADR-0011: Adapters only claim what the host matrix verifies

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-012`

## Context

Agent hosts differ in instruction files, skill directories and MCP configuration, and they change frequently. A generic "supports all agents" claim is unverifiable and becomes false quickly.

## Decision

Define capability levels L0–L3 (documented, skills installed, MCP registered, end-to-end verified). The host matrix records each host's level, version and evidence. Adapters are idempotent, merge instead of overwrite, mark managed blocks and support uninstall. A host is never described as supported above its recorded level.

## Alternatives considered

- **One generic installer that copies files and hopes.** Rejected: collisions and false claims.
- **Only support one host.** Rejected: portability is the product's purpose.
- **Document hosts without testing.** Rejected: the matrix would be marketing, not engineering.

## Consequences

- Positive: honest claims, reversible installs, clear test targets.
- Negative: matrix maintenance and host-upgrade churn.
- Mitigation: a host-upgrade risk entry and a demotion rule when an adapter breaks.