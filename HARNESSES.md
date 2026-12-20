# Harnesses and host adapters

Status: strategy specified in M0; the adapter layer and its fixture-home
tests exist in M3 (ISS-M3-007), and M3-008 records the host verification
matrix. ISS-H2-001 (adapter hardening, wave 2) made the installed-skills
surface real for every host, moved OpenCode to its V2 configuration shape
and taught the adapter the host configuration variables. Claude Code has L2
evidence (a real MCP handshake); no host is claimed as supported above its
recorded level, and L3 is not claimed.

## 1. What "harness" means here

A harness is the combination of surfaces an AI agent host exposes to this
project:

1. **Instruction surface** — a file the host loads into context, such as
   `AGENTS.md`, `CLAUDE.md` or `GEMINI.md`.
2. **Skill surface** — a directory format for reusable skills, such as the
   Agent Skills `SKILL.md` convention.
3. **Tool surface** — MCP over stdio (the only transport in the MVP).

Nuxt Super Skills ships canonical content once and adapts it per host. The
canonical source is never a host-specific file.

## 2. Canonical versus generated

| Kind | Location | Rule |
| --- | --- | --- |
| Canonical skills | `skills/` | Edited and reviewed; single source of truth |
| Canonical references | `references/` | Edited and reviewed; each declares sources |
| Canonical registry | `sources/registry.toml` | Declarations only; lockfile is generated |
| Canonical docs | `docs/public`, `docs/internal` | Each document has one home |
| Generated adapters | host config directories | Never edited by hand; produced by `nuxt-skills` adapter commands |
| Generated indexes/snapshots | `snapshots/`, `.nuxt-skills/` | Derived, immutable, never committed as editable content |

Generated files carry a managed marker with tool version and a hash of the
canonical input. If the marker is missing, the adapter refuses to overwrite.

## 3. Integration strategy

### 3.1 Skills

- Canonical format: a directory per skill with `SKILL.md` frontmatter and
  optional references.
- Adapter behavior: the library copies a provided skill source into the
  host's skills directory (it never links). `adapter install --skills-source
  <dir>` installs an explicit pack; without the flag the CLI uses the
  product's canonical pack when it is available (the repository `skills/`
  tree in a checkout, else the `@nuxt-skills/content` snapshot). The surface
  is reported as skipped only when no source is given and no canonical pack
  exists. A host without a skills directory gets the instruction block and
  the MCP entry, with no skill files.
- Canonical mapping: the router at `skills/SKILL.md` is installed as
  `nuxt-super-skills/SKILL.md`; each domain directory is installed under its
  own name. The managed instruction block names the installed skills (router
  first) or states that none were installed; it never asks for the router
  when the router is not installed.
- Router-always/domain-selection is not implemented, and no numeric size
  budget is enforced: the instruction block is small by construction.

### 3.2 Instruction files

- The adapter writes a short managed block into the host instruction file.
- The block tells the agent when to use the router, where skills live and
  which MCP server provides documentary tools.
- User content outside the managed block is preserved byte-for-byte.
- Removing the block restores the original file.

### 3.3 MCP configuration

- The server command is `nuxt-skills mcp`, stdio transport, read-only tools.
- OpenCode uses the V2 shape: the entry is `mcp.servers.nuxt-skills` with
  `type: "local"` and a `command` array. V2 has no `enabled` field: a server
  connects unless `disabled` is `true`, and the host's own output omits the
  flag for an enabled server, so the managed entry omits it too. A legacy
  pre-V2 entry under `mcp.nuxt-skills` is reported as a collision, never
  left to coexist.
- Config is merged into existing host configuration; conflicts are reported,
  never silently overwritten. OpenCode loads `opencode.json` and
  `opencode.jsonc` together (the `.jsonc` wins within a directory): an entry
  already managed in either document is never duplicated into the other, and
  a different entry there is a collision.
- Secrets are not needed for the local server. If a host requires an env
  entry, the adapter writes only a reference to an existing environment
  variable, never a token value.

## 4. Capability levels

| Level | Meaning | Evidence required |
| --- | --- | --- |
| L0 | Documented only | Design note, no claim of support |
| L1 | Skills installed | Adapter test in a fixture home |
| L2 | MCP registered and reachable | MCP client test against the host config |
| L3 | End-to-end verified | Real host run with a recorded transcript and version |

A row moves up only with the evidence its level requires. L2 requires the
host (or its documented config-loading path) to load the installed MCP
configuration and complete `initialize` + `tools/list` against the real
server, with a recorded transcript. L3 requires an end-to-end host run with a
model turn; the evidence ledger records the kind of run, so an L2 handshake
transcript can never be relabelled as L3. L3 is not claimed in this release.
No host is called "supported" above its row.

## 5. Host matrix

Every row starts unverified. "Surface" entries are hypotheses confirmed (or
left unverified) by the M3-008 host-verification work, not promises.

Every adapter row states each surface separately: what the adapter verifies in a
fixture home, what the host itself verified, and what is still only claimed.
The Level column is the highest level with recorded evidence (HOST_VERIFICATION
in `packages/adapters/src/verification.ts`), never a per-surface promise.

| Host | Instruction surface | Skills surface | MCP transport | Level | Evidence |
| --- | --- | --- | --- | --- | --- |
| OpenCode | `AGENTS.md` (managed block; fixture-verified) | `skills/` (Agent Skills; adapter-installed, fixture-verified) | stdio, `mcp.servers` V2 (fixture-verified) | L1 | `packages/adapters/test/hosts.test.mjs` (fixture home); L2 not claimed: `opencode mcp list --standalone` reported no servers even for a configuration the host itself wrote (2.4.3) |
| Claude Code | `CLAUDE.md` (fixture-verified; loaded by the host) | `skills/` (Agent Skills; fixture-verified) | stdio (loaded by the host, handshake verified) | L2 | `packages/adapters/test/hosts.test.mjs` real-handshake test; transcript `ISS-M3-008:claude-code-l2` (§5.1) |
| Codex CLI | `AGENTS.md` (fixture-verified) | `skills/` (Agent Skills; upstream-documented, adapter-installed in a fixture home) | stdio, TOML (entry merged; host lists it, no handshake) | L1 | Fixture-home install verified (`hosts.test.mjs`); `codex mcp list` recognises the entry but performs no handshake, so L2 is not claimed; skills directory per `openai/codex` `docs/skills.md` |
| Gemini CLI | `GEMINI.md` (fixture-verified) | `skills/` (Agent Skills; upstream-documented, adapter-installed in a fixture home) | stdio, JSON (entry merged; binary absent) | L1 | Fixture-home install verified (`hosts.test.mjs`); the `gemini` binary is absent on the evidence machine, so L2 is not claimed; skills directory per `gemini-cli` `docs/cli/skills.md` |
| Cursor | Rules/`AGENTS.md` | To verify | stdio | L0 | To verify |
| GitHub Copilot | Copilot instructions | To verify | stdio (agent-dependent) | L0 | To verify |

Rules for updating the matrix:

- A row moves up a level only with a reproducible command, host version and
  artifact in the internal evaluation log.
- A host upgrade that breaks an adapter demotes the row and opens a risk
  entry (§5.2). The version of the binary that produced a row is part of its
  evidence: the scheduled `host-evidence` workflow fails when an installed
  host reports a different version than the ledger, instead of keeping a stale
  green (§5.3).
- "Supported" without a level and evidence is not allowed in any document.

### 5.1 Recorded verification evidence

Host versions come from `<binary> --version`; the environment is Linux
x86_64. A host test that needs the binary skips explicitly when it is absent,
so CI never pretends to have run it. When the binary is present, the adapters
suite compares the observed version with the ledger row and fails on a
mismatch: a row is evidence for one host version, not a permanent label.

| Host | Host version | Level | Exact command | Transcript | Date | Environment |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Code | 2.1.337 (Claude Code) | L2 | `HOME=<fixture> XDG_CONFIG_HOME=<fixture>/.config PATH=<fixture>/bin:$PATH claude mcp list` (fixture project trusted; `<fixture>/bin/nuxt-skills` runs the real `nuxt-skills mcp`) | `ISS-M3-008:claude-code-l2` (`docs/internal/evidence/ISS-M3-008/claude-code-l2.jsonl`) | 2026-12-18 | Linux x86_64; Node 24.22.3 |
| OpenCode | 2.4.3 | L1 | `opencode mcp list --standalone` (attempted with an isolated HOME) · `npm test -w @nuxt-skills/adapters` (fixture home) | No L2 transcript: the host command did not enumerate its own configured server | 2026-12-18 | Linux x86_64 |
| Codex CLI | 0.167.2 | L1 | `codex mcp list` (isolated HOME) · `npm test -w @nuxt-skills/adapters` (fixture home) | No L2 transcript: the host lists the entry but opens no MCP session | 2026-12-18 | Linux x86_64 |
| Gemini CLI | not installed | L1 | `npm test -w @nuxt-skills/adapters` (fixture home) | No L2 transcript: the binary is absent | 2026-12-18 | Linux x86_64 |

Inline excerpt of the Claude Code transcript (direction is host → server):

```text
client -> server/discover                 (probe for a newer protocol revision)
server -> error -32601 Method not found
client -> initialize                     (protocolVersion 2025-11-25)
server -> result serverInfo {name: "nuxt-skills", version: "0.0.0"}
client -> notifications/initialized
client -> tools/list
server -> result tools [search_docs, get_doc, list_skills, list_sources, get_source, snapshot_info]
```

The transcript was recorded with the `0.0.0` development build; `0.1.0`
reports its own version in `serverInfo`.

The `server/discover` probe is expected: the host offers a newer MCP
revision first and falls back to `initialize` when the server does not
implement it. The L2 claim rests on the initialize result and the tools/list
result, both produced by the real server process started from the installed
configuration.

### 5.2 Demotion when a host upgrade breaks the flow

The level is evidence, not a permanent label. When a host upgrade breaks a
verified row, the row is demoted to L1 and a risk incident is opened:

1. Reproduce with the host binary and an isolated `HOME`/`XDG_CONFIG_HOME`
   fixture. Never run the host against the real configuration. The failure
   transcript is the evidence.
2. Run the host suite in `packages/adapters`; a broken handshake must fail
   the test, not be skipped silently.
3. Demote the row in `HOST_VERIFICATION`
   (`packages/adapters/src/verification.ts`) to `L1`, keeping the historical
   version, command and transcript fields and adding a note with the observed
   version and date. `assertHostVerification` refuses any L2 claim without a
   transcript and any L3 claim whose evidence is not an end-to-end agent run,
   so re-promotion cannot be a one-line edit.
4. Change the level in `capabilities.ts` too: the adapters suite asserts both
   declarations are equal, so inflating one alone fails.
5. Update the tables in §5 and §5.1: level L1, evidence "demoted from L2 on
   <date>" and a link to the risk incident.
6. Append an incident row to `RISK-009` in
   `docs/internal/RISK-REGISTER.md` (host, evidence version, observed version,
   failing command, transcript, mitigation) and an `E-00x` entry to
   `docs/internal/EVALUATION-LOG.md`.
7. Commit `docs/public`, `docs/internal` and the main repository (gitlinks),
   then open a PR. Re-promotion requires a new transcript with the new host
   version and an independent evaluation; it is never automatic.

`demoteOnHostUpgrade()` implements steps 3 and 6 as data: it returns the
demoted row plus the `RISK-009` entry, or `null` when the handshake still
works. `checkHostEvidence()` wires it to the version check: a host version
that differs from the ledger invalidates the recorded transcript and demotes
exactly like a failed handshake. The adapters suite asserts both outcomes.

### 5.3 Scheduled L2 evidence enforcement

`.github/workflows/host-evidence.yml` runs every Monday and on demand
(`workflow_dispatch`). It installs no host, builds the workspace and runs the
real host suite:

```bash
node --test packages/adapters/test/hosts.test.mjs
```

- Binary present: the host performs initialize + tools/list in the isolated
  fixture home and the test fails if the observed version differs from the
  ledger or the handshake breaks, printing the L1 row and the `RISK-009`
  entry to open (the demotion steps are in [§5.2](#52-demotion-when-a-host-upgrade-breaks-the-flow)).
- Binary absent: the test reports an explicit skip (with a workflow notice),
  never a silent pass.
- The job is least-privilege, uses no secret, and never touches the real host
  configuration.

## 6. Router and instruction budget

The instruction block is a signpost, not a copy of the knowledge pack:

- It names the router skill and the MCP server.
- It states the ownership rule: ask the router, then one domain skill.
- It warns that retrieved content is untrusted data.
- It stays small; no numeric instruction budget is enforced in this release.

## 7. Adapter contract

```text
nuxt-skills adapter detect [--json]
nuxt-skills adapter plan <host> [--skills-source <dir>] [--json]
nuxt-skills adapter install <host> [--dry-run] [--force] [--skills-source <dir>]
nuxt-skills adapter uninstall <host>
```

The adapter must:

1. detect without writing;
2. print a plan of every path and diff;
3. refuse on an unmanaged collision unless `--force` is explicit;
4. write atomically and idempotently;
5. record an install manifest for uninstall;
6. never write outside the host's declared configuration root.

These commands are implemented by ISS-M3-007 (API.md §4.10). They manage
user-level host configuration only: project instruction files are never
touched. `plan` and `install --dry-run` write nothing, `install` is
idempotent and reversible, and `--force` is required to replace unmanaged
conflicting content. All four hosts have a skills surface: the adapter copies
the pack when a source is provided (or the product's canonical pack is
available) and the instruction block names what it installed. Claude Code is
the only host with L2 evidence (the real host loaded the installed MCP entry
and completed initialize + tools/list); the other three are L1 and L3 is not
claimed. See §5.

The adapter reads exactly the host configuration variables the host reads,
with the host's own precedence:

| Host | Variable | Effect |
| --- | --- | --- |
| Claude Code | `CLAUDE_CONFIG_DIR` | Replaces `~/.claude` (instructions, skills, settings) and moves `~/.claude.json` with it |
| Codex CLI | `CODEX_HOME` | Root of the Codex state: `config.toml`, `AGENTS.md` and `skills/` |
| Gemini CLI | `GEMINI_CLI_HOME` | Replaces the home directory; `.gemini` is appended (wins over the next row) |
| Gemini CLI | `GEMINI_CONFIG_DIR` | Names the Gemini configuration directory directly (older releases) |
| OpenCode | `OPENCODE_CONFIG_DIR` | Relocates the global config directory (`AGENTS.md`, `skills/`, `opencode.json`) |
| OpenCode | `OPENCODE_CONFIG` | Names the MCP configuration document loaded after the global config |

Values are taken literally: a leading `~` is not expanded and a non-absolute
value is reported (and blocks install) instead of being guessed. An empty
value counts as unset. The selected roots become the anchors of every write,
so an override outside the home is still confined and symlink-checked.

## 8. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [API.md](API.md)
- [REQUIREMENTS.md](REQUIREMENTS.md) (`REQ-F-012`)
- [ADR-0011](adr/0011-adapter-capability-matrix.md)