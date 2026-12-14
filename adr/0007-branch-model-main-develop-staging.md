# ADR-0007: `main`, `develop` and temporary on-demand `staging`

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-NF-016`

## Context

The project needs a stable production line, an integration line and a place to validate a release candidate without making staging a permanent second trunk.

## Decision

- `main`: production, protected, tagged releases.
- `develop`: integration, protected, PR only.
- `staging`: created on demand from a release candidate, used for QA and host smoke tests, deleted after promotion or rejection.
- Every issue has its own branch, worktree and PR against `develop`.
- Documentation repositories are `main`-only (issue branch → PR → `main`); they do not use `develop` or `staging`. Their changes merge before main-repo gitlinks are updated.

## Alternatives considered

- **Trunk-based development directly on `main`.** Rejected for now: the project needs a stabilization line during M1–M4.
- **Permanent `staging` branch.** Rejected: becomes a second integration branch and drifts.
- **Git Flow with `release/*` and `hotfix/*` long-lived branches.** Partially adopted for hotfixes; `staging` is intentionally ephemeral.

## Consequences

- Positive: clear promotion path, reversible staging, protected production.
- Negative: more branch ceremony; submodule ordering must be respected.
- Mitigation: documented operations protocol and a release checklist.