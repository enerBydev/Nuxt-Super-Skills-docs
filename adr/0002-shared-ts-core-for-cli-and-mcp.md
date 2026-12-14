# ADR-0002: One TypeScript core shared by the CLI and the MCP server

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-003`, `REQ-F-004`, `REQ-NF-002`

## Context

The CLI and the documentary MCP server need the same registry, snapshot, session, index, query, packing and provenance behavior. Implementing them twice would drift: a ranking fix in one surface would not reach the other, and tests would double.

## Decision

Implement all domain logic in `@nuxt-skills/core` as a library with no process or transport concerns. `@nuxt-skills/cli` and `@nuxt-skills/mcp` are thin interfaces: argument/protocol parsing, rendering and error mapping. Core exposes typed functions and stable result objects; it never writes to stdout or reads `process.argv`.

## Alternatives considered

- **Duplicate logic per surface.** Rejected: drift and double maintenance.
- **CLI as the only implementation, MCP shells out to CLI.** Rejected: fragile parsing, slower, harder to keep read-only guarantees.
- **MCP as the only implementation, CLI wraps MCP.** Rejected: unnecessary protocol overhead for local commands and awkward error mapping.

## Consequences

- Positive: one determinism contract, one test suite for behavior, thin interfaces.
- Negative: core API design must be disciplined; leaking CLI concerns into core would compromise the MCP's read-only boundary.
- Enforcement: dependency direction is checked; core cannot import CLI, MCP or adapter packages.