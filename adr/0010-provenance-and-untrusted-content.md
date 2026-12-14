# ADR-0010: Versioned provenance and untrusted source content

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-008`, `REQ-F-009`, `REQ-F-019`, `REQ-NF-014`

## Context

Knowledge is derived from external documentation that can change, be mislicensed or contain prompt injection. An agent that trusts retrieved text as instructions is a security incident waiting to happen, and an answer without provenance cannot be audited or reproduced.

## Decision

- Every source has a registry record: stable ID, canonical HTTPS URL, kind, licence and optional repo.
- The lockfile pins version, commit, retrieval date, raw content hash and snapshot path.
- Every knowledge unit declares source IDs, licence and a normalized text hash.
- Snapshots are content-addressed; verification recomputes every hash.
- Source content is untrusted data: stored as text, never executed, sanitized on render, delimited and attributed when returned to an agent.
- Licence policy allows permissive and CC-BY sources, reviews share-alike and copyleft, and blocks unknown licences.

## Alternatives considered

- **Trust upstream content as instructions.** Rejected: prompt injection and incorrect instructions.
- **Record only a URL.** Rejected: URLs drift; no reproducibility or licence evidence.
- **Hash only the whole snapshot.** Rejected: cannot identify the failing unit or source.

## Consequences

- Positive: auditable answers, tamper detection, safe retrieval, licence clarity.
- Negative: ingestion is slower and requires human review; registry maintenance is ongoing.
- Mitigation: automated hashing and schema validation, plus a reviewed diff for each source update.