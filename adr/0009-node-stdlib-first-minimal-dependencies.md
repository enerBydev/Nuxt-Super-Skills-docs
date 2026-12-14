# ADR-0009: Node standard library first, minimal dependencies

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-NF-007`, `REQ-NF-008`

## Context

The documentation audit runs on every change and must be installable in a fresh clone without a dependency tree. The future runtime needs very little beyond filesystem, hashing, JSON and an MCP transport. Every dependency adds supply-chain risk, platform surface and upgrade work.

## Decision

- M0 audit: Node standard library only (`node:fs`, `node:path`, `node:url`, `node:crypto`, `node:test`, `node:assert`).
- Runtime: zero runtime dependencies unless an ADR justifies one. Dev dependencies are limited to TypeScript, Node types and a linter.
- Use npm workspaces (built into npm) rather than adding a package-manager dependency.
- MCP transport is implemented over stdio with the standard library in the MVP; a protocol SDK may replace it only with an ADR and a contract test suite.

## Alternatives considered

- **Full framework and test-runner stack.** Rejected for now: weight without demonstrated value.
- **Bun or Deno runtime.** Rejected: the product targets Node and npm distribution.
- **Native SQLite index.** Deferred: a native dependency for a corpus that fits in memory.

## Consequences

- Positive: fast install, small attack surface, portable tests.
- Negative: more code to own (tokenizer, JSON-RPC framing) and fewer conveniences.
- Mitigation: keep modules small, test contracts, and revisit with evidence when a dependency saves substantial risk or code.