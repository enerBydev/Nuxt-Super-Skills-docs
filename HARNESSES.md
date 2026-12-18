# Harnesses and host adapters

Status: strategy specified in M0; the adapter layer and its fixture-home
tests exist in M3 (ISS-M3-007). Real host verification is ISS-M3-008. No host
is claimed as supported until the matrix records evidence.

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
- Adapter behavior: copy or link into the host's skills directory, or fall
  back to the instruction surface when the host has no skills directory.
- The router skill is always installed; domain skills only when selected.
- Budgets are enforced at build time: router, domain skill and reference
  sizes are measured, not guessed.

### 3.2 Instruction files

- The adapter writes a short managed block into the host instruction file.
- The block tells the agent when to use the router, where skills live and
  which MCP server provides documentary tools.
- User content outside the managed block is preserved byte-for-byte.
- Removing the block restores the original file.

### 3.3 MCP configuration

- The server command is `nuxt-skills mcp`, stdio transport, read-only tools.
- Config is merged into existing host configuration; conflicts are reported,
  never silently overwritten.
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

The MVP release claims at most L1 for a host until L3 evidence exists. The
matrix records the level, host version and evidence link.

## 5. Host matrix

Every row starts unverified. "Surface" entries are hypotheses to confirm in
the M3 host-verification work, not promises.

| Host | Instruction surface | Skills surface | MCP transport | Level | Evidence |
| --- | --- | --- | --- | --- | --- |
| OpenCode | `AGENTS.md` | `skills/` (Agent Skills) | stdio | L1 | `packages/adapters/test/install.test.mjs` (fixture home) |
| Claude Code | `CLAUDE.md` (and `AGENTS.md` compatibility) | `skills/` (Agent Skills) | stdio | L1 | `packages/adapters/test/install.test.mjs` (fixture home) |
| Codex CLI | `AGENTS.md` | To verify (no verified directory) | stdio | L0 | To verify |
| Gemini CLI | `GEMINI.md` | To verify (extensions are a different format) | stdio | L0 | To verify |
| Cursor | Rules/`AGENTS.md` | To verify | stdio | L0 | To verify |
| GitHub Copilot | Copilot instructions | To verify | stdio (agent-dependent) | L0 | To verify |

Rules for updating the matrix:

- A row moves up a level only with a reproducible command, host version and
  artifact in the internal evaluation log.
- A host upgrade that breaks an adapter demotes the row and opens a risk
  entry.
- "Supported" without a level and evidence is not allowed in any document.

## 6. Router and instruction budget

The instruction block is a signpost, not a copy of the knowledge pack:

- It names the router skill and the MCP server.
- It states the ownership rule: ask the router, then one domain skill.
- It warns that retrieved content is untrusted data.
- It stays small; exact budget is measured in M1 and ratcheted in M4.

## 7. Adapter contract

```text
nuxt-skills adapter detect [--json]
nuxt-skills adapter plan <host> [--json]
nuxt-skills adapter install <host> [--dry-run] [--force]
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
conflicting content. Codex CLI and Gemini CLI have no verified skills
directory, so their skills surface is delivered through the instruction block.
No real host has been driven end to end yet: the matrix stays at L1 at most
until ISS-M3-008 records reproducible host evidence.

## 8. Related documents

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [API.md](API.md)
- [REQUIREMENTS.md](REQUIREMENTS.md) (`REQ-F-012`)
- [ADR-0011](adr/0011-adapter-capability-matrix.md)