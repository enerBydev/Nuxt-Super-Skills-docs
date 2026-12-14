# ADR-0012: Offline-first profiles with an optional future cloud mirror

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-010`, `REQ-NF-003`, `REQ-NF-018`

## Context

Developers may work air-gapped, behind a proxy, or on machines where sending source context to a service is unacceptable. At the same time, teams may eventually want shared knowledge without local installs. The MVP must be useful without any service.

## Decision

Define three profiles:

- `local`: working tree content, no network during query/get.
- `offline`: installed immutable snapshot, no network at all.
- `cloud` (planned, post-MVP): opt-in read-only remote MCP mirror with the same contracts; never in the MVP.

Network access is limited to explicit maintainer ingestion and update-from-bundle flows. No telemetry by default.

## Alternatives considered

- **Cloud-first service.** Rejected: privacy, availability and complexity before product-market evidence.
- **Offline-only forever.** Rejected as a dogma: a future read-only mirror may add value, but only behind an ADR and a flag.
- **Hybrid with implicit sync.** Rejected: hidden network behavior breaks determinism and trust.

## Consequences

- Positive: works anywhere, privacy by default, deterministic tests.
- Negative: content distribution is heavier (snapshots in packages/bundles).
- Mitigation: content-addressed snapshots, compression at packaging time and explicit update commands.