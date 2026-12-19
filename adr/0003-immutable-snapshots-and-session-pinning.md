# ADR-0003: Immutable snapshots and session pinning

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-006`, `REQ-F-007`, `REQ-F-014`

## Context

If an update edits installed knowledge in place, an in-flight agent session can see half-old, half-new content, and a retrieval result cannot be reproduced. Content also needs verifiable identity.

## Decision

Represent installed knowledge as immutable snapshots in a content-addressed store. A snapshot ID is the SHA-256 of its canonical manifest. Writes go to a temporary path, are verified, then atomically renamed. A session file pins one snapshot ID; query and get read only from it. Activation writes a new session file atomically. Running processes keep the snapshot they loaded.

## Alternatives considered

- **Mutable install directory.** Rejected: race conditions, irreproducible results, no integrity identity.
- **Git checkout as the store.** Rejected: heavyweight for users, mutable working tree, network assumptions.
- **Database.** Rejected for the MVP: unnecessary operational surface; filesystem snapshots are inspectable and offline.

## Consequences

- Positive: reproducible retrieval, safe concurrent update, trivial rollback, tamper detection.
- Negative: disk usage grows with retained snapshots; garbage collection is needed; index build may repeat per snapshot.
- Mitigation: the index is derived from the snapshot (persisting it inside the snapshot is planned); unreferenced snapshots will be collected only on an explicit command, never automatically while a session may reference them (garbage collection is not implemented yet).