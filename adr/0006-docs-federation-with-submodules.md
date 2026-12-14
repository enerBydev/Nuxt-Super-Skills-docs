# ADR-0006: Public and private documentation federation with submodules

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-016`, `REQ-NF-012`, `REQ-NF-018`

## Context

Architecture and API docs are public and should be reviewed openly. Operational evidence, evaluation logs, risk registers and baseline metrics may contain internal context and belong in a private repository. Keeping both in the main repository would force a choice between over-sharing and hiding public docs.

## Decision

Use two git submodules:

- `docs/public` → `https://github.com/enerBydev/Nuxt-Super-Skills-docs.git` (public, HTTPS)
- `docs/internal` → `git@github.com:enerBydev/Nuxt-Super-Skills-docs-internal.git` (private, SSH)

Each document has exactly one home. The main repository pins commits. Public builds, tests and docs work with only `docs/public` checked out. The private submodule is optional for public work and required only for internal governance tasks.

## Alternatives considered

- **One public repo for everything.** Rejected: cannot hold private evidence.
- **One private repo for everything.** Rejected: public docs would be inaccessible.
- **Separate docs not linked as submodules.** Rejected: version drift; the main repository would not pin the documentation it describes.
- **HTTPS for the private repo with a token.** Rejected: tokens leak into configs and CI logs; SSH keys are scoped and standard for maintainers.

## Consequences

- Positive: clear ownership, least privilege, public work unblocked.
- Negative: submodule workflow has sharp edges (detached HEAD, forgotten init, gitlink drift).
- Mitigation: `docs/README.md` documents init and update commands; release protocol updates gitlinks only to merged commits; the docs audit validates the mapping.