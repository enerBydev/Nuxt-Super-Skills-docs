# Release

Status: process specified in M0; the manual packaging/provenance workflow is
implemented in M4 (ISS-M4-002). The current package version is `0.1.0`, the
ISS-M4-008 release candidate; no package has been published to the npm
registry yet and the `v0.1.0` tag is created on `main` after promotion (the
notes and pending remote steps are in §3.3), so `v0.1.0` is not a shipped
version yet.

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

### 3.1 Release workflow (`.github/workflows/release.yml`, M4-002)

The workflow is manual by design (`workflow_dispatch` only): a release is never
triggered by a push. It has three inputs:

| Input | Type | Default | Meaning |
| --- | --- | --- | --- |
| `version` | string | required | SemVer `MAJOR.MINOR.PATCH[-prerelease][+build]`; it must equal the root and every publishable `package.json` version, and every workspace dependency range |
| `dry_run` | boolean | `true` | Validate, build, pack, checksum and attest, but never publish |
| `publish` | boolean | `false` | Explicit publish request; it is ignored unless `dry_run` is `false`, the ref is `main` and the protected environment approves |

Two jobs with least privilege:

| Job | When | Permissions | What it does |
| --- | --- | --- | --- |
| `package` | always | `contents: read`, `id-token: write`, `attestations: write` | Refuses contradictory inputs and a dirty tree (`git status --porcelain` must be empty), runs `npm ci`, builds, runs the release check, attests provenance and uploads the artifact |
| `publish` | `!inputs.dry_run && inputs.publish` | `contents: read`, `id-token: write` | Refuses any ref but `main`, requires the annotated tag `v<version>` at the published commit, downloads the artifact, re-checks `SHA256SUMS`, the packed versions and `PUBLISH-ORDER`, verifies the attestation with `gh attestation verify`, requires npm >= 11.5.1 and publishes each tarball |

The packaging job runs the same code as the local check:

```bash
npm ci
npm run build
node scripts/release-check.mjs --version "$VERSION" --artifacts-dir "$RUNNER_TEMP/release-artifacts"
```

`scripts/release-check.mjs` validates the SemVer version and package metadata
(`files`, `exports`, `engines`, public access and internal dependency ranges),
refuses a dirty worktree, packs every publishable workspace package with
`npm pack` (offline, no install scripts), writes `SHA256SUMS` and
`PUBLISH-ORDER`, and proves the checksum file matches the tarballs byte for
byte. Its tests are `test/release-check.test.mjs` and
`test/release-policy.test.mjs`.

Artifact contents: one `.tgz` per publishable package, `SHA256SUMS` (over the
tarballs), `PUBLISH-ORDER` (dependency-first) and `provenance.intoto.jsonl`
(the attestation bundle). Build provenance uses
`actions/attest-build-provenance` pinned by commit SHA, with the tarballs and
`SHA256SUMS` as subjects; the bundle is kept with the artifact and the
attestation is also stored by GitHub. The publish job verifies every tarball
against that stored attestation. On a real publish, npm trusted publishing
generates registry provenance from the same OIDC identity.

Authentication is npm trusted publishing (GitHub Actions OIDC): the publish
job requests `id-token: write` and never reads `NODE_AUTH_TOKEN`, an npm token
or a repository secret. `gh attestation verify` uses the job's own
`GH_TOKEN` (the checkout persists no credentials) and the job grants
`attestations: read`. The npm trusted publisher must be configured for each
package on npmjs.com, and the `npm-release` environment must require reviewers
(and should restrict deployments to `main`); both are remote repository
settings, not files.

First-publish bootstrap: npm only lets a trusted publisher be configured for a
package that already exists. The `v0.1.0` release (ISS-M4-008) therefore
bootstraps each of the five packages once with a maintainer's npm credential,
run outside this workflow, and then configures the trusted publisher. After
that bootstrap this workflow is the only publish path; the dry-run/default
behavior is unchanged.

Exact limitations:

- The workflow has not run on GitHub Actions yet. The dry run is verified
  locally; the publish path is unexecuted until the first real release.
- The publish path requires the `v<version>` **annotated** tag (a
  lightweight tag is rejected) at `main`'s HEAD, as the release flow in
  section 3 requires. The job is gated on `main` at job level and repeats the
  check in its steps.
- The first publish cannot use OIDC for a package that does not exist yet; the
  `v0.1.0` bootstrap is a maintainer action outside this workflow (see
  above and ISS-M4-008).
- Attestations require the repository attestation setting and a public
  repository; the permission can fail closed without it.
- npm has no transactional multi-package publish. If one package fails, the
  already-published ones stay; recovery is a fixed version (or the documented
  npm unpublish window), never a silent rebuild.
- The macOS and Windows legs remain advisory; a release is cut from Linux
  evidence only.
- The environment protection, trusted publisher and repository attestation
  settings are maintained outside this repository.

### 3.2 Staging workflow (`.github/workflows/staging.yml`, M4-003)

Staging is a temporary branch, not a permanent environment:
`staging/<12-hex-candidate-sha>` is created on demand from a release
candidate, smoked, and deleted after the promotion decision. The workflow is
manual (`workflow_dispatch` only) and every write is guarded.

| Input | Type | Default | Meaning |
| --- | --- | --- | --- |
| `candidate` | string | required | Full 40-hex lowercase commit SHA or an existing release tag. It must resolve to an existing commit in `main`/`develop` history (or be an exact `v*` tag commit). Abbreviated SHAs and branch names, including issue-work branches, are refused. |
| `action` | choice | `create` | `create`, `smoke` or `teardown`. |
| `promotion` | choice | `none` | Teardown decision: `promote` or `reject`. |
| `decision_notes` | string | empty | Reason recorded in the run summary; required when `promotion=reject`. |

Lifecycle:

1. `create` resolves the candidate, computes `staging/<12-hex>` and pushes
   exactly `refs/heads/staging/<12-hex>` from that commit. It refuses when the
   branch already exists.
2. `smoke` checks out that branch, binds `HEAD` to the candidate, builds, and
   runs the CLI `--version`/`--help`, `adapter detect` in a fixture `HOME`
   (never the user's configuration), the MCP `initialize` + `tools/list`
   handshake over stdio and the fast policy tests.
3. `teardown` requires `promotion=promote` or `promotion=reject`, records the
   decision in the run summary, deletes only the matching branch and verifies
   with `git ls-remote` that it is gone. Promotion to `main` is out of scope:
   the release PR/orchestrator performs it. Rejection requires the reason in
   `decision_notes`.

Jobs and permissions: the resolution and smoke jobs have `contents: read`;
`create` and `teardown` have `contents: write` because they push or delete
the staging branch. That is the only write permission in the workflow. Both
write jobs repeat the same guard: the destination refspec must match
`refs/heads/staging/<12-hex>`, and a `main`/`develop` target (or a bare
`staging`) is refused before `git push`. Concurrency is grouped per candidate
and never cancels an in-flight staging run.

Limitations:

- No staging branch exists remotely today and the workflow has not run on
  GitHub. Its first real create → smoke → teardown run happens after it lands;
  the static policy test, the parsed YAML and the local shell self-test are the
  evidence so far.
- A tag and the SHA it points to are different concurrency keys even though
  they resolve to the same staging branch. The branch-exists check in
  `create` and the branch-tip check in `teardown` fail closed instead of
  clobbering a concurrent run.
- Staging is a branch, not a deployed environment: it runs CI and host smoke
  tests; it does not serve the release.

### 3.3 v0.1.0 release notes (release candidate)

Status: release candidate prepared in ISS-M4-008. The package version is
`0.1.0` in the root and in all five publishable packages, and every internal
dependency range is `0.1.0`. The `v0.1.0` annotated tag, the npm publication
and the npm trusted-publisher configuration are **not** done yet: they are
remote steps that happen on `main` after promotion.

- Release snapshot:
  `sha256:00803f06510ca7bc439da3c3031ca73d3235ca3e2728e40064d2ab175e7f0322`
  (the canonical pack snapshot built from this repository and shipped by
  `@nuxt-skills/content`; the installed session records it independently of
  the package version). The fixture-corpus snapshot
  `sha256:5fe2ea3927b5c7563a9aa03800bbaceb9551356b46ac97f6ee423c25eb8e9578`
  is test-only and is never the release content.
- Public contracts are unchanged by this release: core public API
  `apiVersion` 1.2.0, CLI contract `apiVersion` 1.3.1 with envelope
  `schemaVersion` 1, and MCP contract `apiVersion` 1.0.1 with protocol
  revisions `2025-06-18` and `2025-11-25`. The package versions they report
  move to `0.1.0`; no export, schema field, error code or exit code changes.
- Rollback: `nuxt-skills snapshot activate <previous-id>` (or reinstall the
  previous CLI package version). `activate` never rewrites
  `nuxt-skills.toml`: realign the managed `snapshot` assignment, for example
  with `nuxt-skills init --force --snapshot <previous-id>`, before querying.
  `0.1.0` is the first release, so no published previous snapshot exists; the
  ISS-M4-008 drill (`scripts/rollback-drill.mjs`) builds a previous fixture,
  records both IDs, the before/after query output and the session bytes, and
  proves the rolled-back query is byte-identical to the query before the
  upgrade.

Known limitations:

- The release workflow has not run on GitHub Actions and the publish path is
  unexecuted until the first real release.
- npm only lets a trusted publisher be configured for a package that already
  exists, so the first publish needs a one-time maintainer credential; after
  that, OIDC trusted publishing is the only publish path.
- The packaged content is the initial six-domain skill pack plus the fixture
  snapshot, not a complete upstream Nuxt corpus.
- Host support is L2 only for Claude Code; OpenCode is L1, Codex and Gemini
  are L0, and no host reaches L3.
- Only Linux is a support claim: the advisory macOS and Windows CI legs are
  red and untriaged.
- `docs/internal` is private and needs SSH for the strict documentation
  audit.
- npm has no transactional multi-package publish: a partial publish is
  recovered with a fixed version, never a silent rebuild.

Exact pending remote steps, in order, after the promotion decision:

1. Merge the release PR from `develop` (or `staging`) into `main`; no direct
   push and no force-push.
2. Create the annotated tag `v0.1.0` on the release commit of `main` and
   push it. The publish job rejects a lightweight tag or a tag that does not
   point at the published commit.
3. Configure the `npm-release` environment (required reviewers, deployments
   restricted to `main`) and the repository attestation setting.
4. Run the `release` workflow from `main` with `version=0.1.0`,
   `dry_run=true` and `publish=false` to produce the attested artifact set
   (`*.tgz`, `SHA256SUMS`, `PUBLISH-ORDER`, `provenance.intoto.jsonl`).
5. Bootstrap each of the five packages once with a maintainer npm credential,
   outside the workflow, using the verified tarballs of step 4: a trusted
   publisher cannot be configured for a package that does not exist yet.
6. Configure the npm trusted publisher for each package: repository
   `enerBydev/Nuxt-Super-Skills`, workflow `release.yml`, environment
   `npm-release`.
7. From the next version on, run the `release` workflow with
   `dry_run=false` and `publish=true`; verify every tarball with
   `gh attestation verify` and the registry provenance. The 0.1.0 publish is
   the one-time bootstrap of step 5, because npm refuses to publish an
   existing version twice.
8. Confirm that no `staging` branch remains (`git ls-remote --heads origin`)
   and sync `develop` back to `main`.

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
| Snapshot published and lockfile aligned (`publish:snapshot:check`, then `publish:snapshot`) | Developer | Distribution store ID and the reviewed lockfile diff |
| Source registry refreshed and reviewed (`npm run ingest:check`, then a reviewed `ingest:update`/`ingest:apply`) | Developer | Registry/lockfile diff with version, commit, licence, size and hash |
| Release notes include snapshot ID, limitations and rollback command | Developer | PR description |
| Artifacts checksummed and provenance attached | CI | Release page |
| Staging deleted | Orchestrator | Branch list |

## 5. Artifacts

- npm tarballs for `core`, `content`, `cli`, `mcp` and `adapters`. All
  five packages are publishable: the CLI depends on the other four, so
  publishing it alone would leave an uninstallable package. The skill content
  travels in `@nuxt-skills/content` as one verified snapshot bundle, so a
  consumer installs the published tarballs and `nuxt-skills init` answers
  queries offline without any extra artifact.
- `SHA256SUMS` for every tarball, verified byte for byte before publishing.
- `PUBLISH-ORDER` (dependency-first) used by the publish job.
- Build provenance: an attestation bundle (`provenance.intoto.jsonl`)
  generated by `actions/attest-build-provenance`, plus registry provenance
  from npm trusted publishing on a real publish.
- `CHANGELOG.md` entry and public docs at the released version.
- Recorded snapshot ID and source registry lock hash.

## 6. Snapshots in releases

A release always names exactly one primary snapshot. Installing the release pins it. Updating content without a package release is allowed only through a verified snapshot bundle, and the session then records both package and snapshot versions.

Upstream sources are refreshed before building that snapshot with the
maintainer tool of API.md §9.8:

```bash
npm run build
npm run ingest:check                  # drift report, writes nothing (exit 1 on drift)
npm run ingest:update                 # writes reports/ingest/ for review
npm run ingest:apply                  # installs the reviewed directory
```

Review `reports/ingest/ingest.diff` and `ingest-summary.md` before applying:
the table shows version, commit, licence, size and SHA-256 per changed source,
and `ingest:apply` refuses a directory whose diff no longer matches the proposed
files. Network access needs `--network` plus `NUXT_SKILLS_NETWORK=1`; the normal suite
never enables it. Credentials come from the environment
(`NUXT_SKILLS_HTTP_AUTHORIZATION`) and are never written to the repository or to
the review directory.

Then build and publish the snapshot with the maintainer tool of API.md §10.11:

```bash
npm run build
node scripts/build-snapshot.mjs --corpus . --store snapshots
npm run publish:snapshot:check -- --snapshot snapshots/sha256-<hex>   # writes nothing
npm run publish:snapshot -- --snapshot snapshots/sha256-<hex>         # store + lockfile
```

`--publish` refuses a snapshot whose manifest identity, unit hashes,
registry/lockfile or manifest source pins do not verify; it installs the
snapshot into the content-addressed distribution store (an identical
republish reuses the same ID and entry) and leaves every previous snapshot in
place, so `snapshot activate <previous-id>` remains the rollback. It prints the
unified lockfile diff and the per-source summary that the release PR must
review, and when the committed `sources/registry.lock.json` already matches
the snapshot nothing is rewritten. The store is local: the script never
uploads or publishes to a registry.

The release content is then assembled into `@nuxt-skills/content` from the
same corpus:

```bash
npm run content:build   # verified snapshot bundle + generated entry point
npm run content:check   # fails when the checked-out bundle is stale
```

The package carries the manifest, deterministic metadata, every unit and the
sources registry/lock/content; `SNAPSHOT_ID` is the ID above. It has no
runtime dependency. The content tarball is reproducible for one package
version (two builds give the same SHA-256), which the content-distribution
suite proves.

## 7. Rollback

```bash
nuxt-skills snapshot list
nuxt-skills snapshot activate <previous-id>
# or reinstall the previous package version
npm install -g @nuxt-skills/cli@<previous>
```

`0.1.0` is the first release, so there is no published previous snapshot ID
to activate; the release snapshot is
`sha256:00803f06510ca7bc439da3c3031ca73d3235ca3e2728e40064d2ab175e7f0322`.
The ISS-M4-008 drill (`scripts/rollback-drill.mjs`) uses the test-only
fixture snapshot
`sha256:5fe2ea3927b5c7563a9aa03800bbaceb9551356b46ac97f6ee423c25eb8e9578`,
activates it, upgrades to the candidate, rolls back with
`snapshot activate <previous-id>` and records the session bytes at every
step. `activate` writes the session pin but not the project configuration:
realign the managed `snapshot` assignment in `nuxt-skills.toml` before
querying again, or the CLI fails closed with `SESSION_SNAPSHOT_MISMATCH`.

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
- No secret in any artifact: only allowlisted build output is packed, and
  the documentation audit scans the repository text for high-confidence
  secret patterns.
- No unreviewed licence in the dependency tree: `npm run licenses:check`
  blocks an unknown or disallowed SPDX licence in the lockfile (development
  dependencies included) before a release is cut. The policy is in
  `SECURITY.md`.
- No stored registry token: publishing authenticates with OIDC trusted
  publishing only. `.npmrc` carries reproducibility settings, never a
  credential.

## 10. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [TESTING.md](TESTING.md)
- [OBSERVABILITY.md](OBSERVABILITY.md)
- [ADR-0007](adr/0007-branch-model-main-develop-staging.md)