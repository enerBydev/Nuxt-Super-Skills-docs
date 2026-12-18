# Release

Status: process specified in M0; first release planned for M4.

## 1. Versioning

- Packages and the CLI follow SemVer (`MAJOR.MINOR.PATCH`).
- The skill content has a package version and an independent snapshot ID
  (`sha256:<hex>`). Both are recorded in release notes and in the installed
  session.
- Snapshot schema versions are independent from package versions.
- A breaking change to CLI output, MCP schemas or snapshot layout requires a
  major version and a migration note.

## 2. Branch model

```text
main        production, protected, tagged releases only
  ▲
  │ PR from staging or develop (release PR)
develop     integration, protected, PR only
  ▲
  ├── issue-001-docs-foundation     one issue, one worktree, one PR
  ├── issue-042-cli-search
  └── ...
staging     temporary branch or environment, created on demand, deleted after promotion
```

Rules:

- No direct push, force-push or deletion of `main` or `develop`. Both
  branches require a pull request and the `docs` check, with the branch
  updated to its base, conversations resolved and linear history. Linear
  history means squash or rebase merges; merge commits are rejected.
- Administrators do not bypass these rules. The settings are repository
  configuration, not a file: the maintainer applies them and records the
  evidence, so this document describes the required settings rather than
  claiming they are already active.
- `CODEOWNERS` declares the default owner. With a single GitHub identity,
  GitHub cannot enforce an independent approval, so the developer/evaluator
  review remains procedural and its evidence is kept in the internal
  evaluation log. No required approval count is configured because it would
  make every self-authored PR unmergeable.
- Each issue has its own branch, worktree and PR.
- `staging` is never long-lived and never a second integration branch. It
  exists only to validate a release candidate and is deleted after promotion
  or rejection.
- The documentation repositories are `main`-only: an issue branch opens a PR
  directly against `main`. They have no `develop` or `staging`; that topology
  belongs to the principal repository. Their PRs merge before the main
  repository updates the submodule gitlinks.

## 3. Release flow

1. Issue PR is approved and merged into `develop`.
2. `docs/public` and `docs/internal` changes are merged in their own repos.
3. The orchestrator updates the main repository gitlinks to the merged docs
   commits (never to an unmerged branch tip).
4. A release candidate is cut from `develop`; CI runs the full matrix: the
   blocking Linux legs of `ci` (Node 22 and 24) and `docs`, plus the advisory
   macOS and Windows legs, whose status is recorded in the release notes.
5. Optional `staging` branch/environment is created on demand from the
   candidate; QA and host smoke tests run there.
6. A release PR from `staging` (or `develop` for a trivial release) targets
   `main`.
7. `main` is tagged, artifacts are published, and `develop` is synced back.
8. `staging` is deleted.

## 4. Release checklist

| Step | Owner | Evidence |
| --- | --- | --- |
| All issue PRs merged, no open release blockers | Orchestrator | Milestone view |
| Docs submodule PRs merged and gitlinks updated | Orchestrator | `git submodule status` shows merged commits |
| `npm test` green on the candidate | CI | CI run link |
| Docs audit green | CI | CI run link |
| Determinism and security suites green | CI | CI run link |
| Host matrix smoke tests at the claimed level | Developer | Internal evaluation log |
| Changelog updated | Developer | `CHANGELOG.md` diff |
| Version bumped in every package | Developer | `package.json` diff |
| Snapshot built and verified | Developer | Snapshot ID and `verify` output |
| Release notes include snapshot ID, limitations and rollback command | Developer | PR description |
| Artifacts checksummed and provenance attached | CI | Release page |
| Staging deleted | Orchestrator | Branch list |

## 5. Artifacts

- npm tarballs for `core`, `cli`, `mcp`, `adapters` and content.
- `SHA256SUMS` for every artifact.
- Build provenance (npm provenance or an equivalent attestation).
- `CHANGELOG.md` entry and public docs at the released version.
- Recorded snapshot ID and source registry lock hash.

## 6. Snapshots in releases

A release always names exactly one primary snapshot. Installing the release pins it. Updating content without a package release is allowed only through a verified snapshot bundle, and the session then records both package and snapshot versions.

## 7. Rollback

```bash
nuxt-skills snapshot list
nuxt-skills snapshot activate <previous-id>
# or reinstall the previous package version
npm install -g @nuxt-skills/cli@<previous>
```

Rollback rules:

- Old snapshots remain readable until an explicit garbage-collection command
  removes unreferenced ones.
- A rollback never deletes the failed snapshot; it is kept for diagnosis.
- The release notes record the rollback procedure and the previous snapshot ID.
- A rollback is followed by an internal post-mortem and a risk-register update.

## 8. Hotfixes

A hotfix branches from `main`, gets its own issue and PR, and is merged to
`main` first, then back-merged to `develop`. The same evidence rules apply; an
emergency does not waive tests or the two-agent loop.

## 9. Release hygiene

- Annotated tags with the version and snapshot ID in the message.
- No release from a dirty worktree.
- No artifact rebuilt from a different commit than the tag.
- No secret in any artifact; the packaging step scans for it.

## 10. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [TESTING.md](TESTING.md)
- [OBSERVABILITY.md](OBSERVABILITY.md)
- [ADR-0007](adr/0007-branch-model-main-develop-staging.md)