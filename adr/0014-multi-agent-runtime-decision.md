# ADR-0014: No multi-agent runtime in the MVP line

- Status: Accepted
- Date: 2026-12-19
- Deciders: maintainers
- Related requirements: `REQ-NF-019`, `REQ-NF-004`, `REQ-NF-003`, `REQ-NF-007`, `REQ-F-019`
- Relates to [ADR-0005](0005-read-only-mcp-mvp.md), [ADR-0008](0008-two-agent-dev-eval-loop.md) and [ADR-0009](0009-node-stdlib-first-minimal-dependencies.md); supersedes nothing.

## Context

ISS-M5-007 asked for a spike on multi-agent orchestration **at runtime**:
compare the options, analyse security, determinism, cost and maintainability,
and produce an explicit go/no-go without implementing it by default.

"Multi-agent runtime" here means the product itself decomposing work among
several agent instances that exchange messages and may hold different tools or
contexts. It is not the development workflow of ADR-0008 (a developer agent
and an independent evaluator agent orchestrated outside the product), and it
is not a host running several agents on top of the product.

What exists today bounds the question:

- The core makes no model calls and does no prompt orchestration
  (ARCHITECTURE §11); the MCP server is a read-only documentary surface with no
  write, shell, network, sampling or elicitation tools (ADR-0005).
- One `createMcpServer` instance pins exactly one snapshot for its lifetime;
  different snapshots require different instances or processes, and the
  instance admits at most four concurrent requests before rejecting with
  `BUSY` (ARCHITECTURE §8.1).
- Determinism is contractual for retrieval and serialization, not for model
  output (ARCHITECTURE §8, `REQ-NF-004`).
- `REQ-NF-019` already requires session isolation: no hidden mutable global
  state across queries or clients.
- Zero runtime dependencies is a project policy (ADR-0009), and "no runtime
  multi-agent orchestration" is an explicit non-goal of the MVP.

This spike measures structural costs only. The harness cannot call an LLM, so
token spend and answer quality are reasoned, never measured.

## Options compared

| Option | Security | Determinism | Cost | Maintainability |
| --- | --- | --- | --- | --- |
| (a) No multi-agent runtime: single agent with skills | Smallest surface: one agent, one pinned snapshot, read-only tools | Strongest: the retrieval contract, no scheduler | Lowest: one process and one context | Simplest: no new subsystem |
| (b) External orchestration: the host or an external harness runs several agent processes | The product stays read-only; agent-to-agent risk lives in the host boundary | Per-call results are reproducible; the cross-agent schedule is the host's | Product cost unchanged; the operator pays N processes and N contexts | No new product dependency; debugging is split across host and product |
| (c) Own orchestration: the product embeds a multi-agent runtime | Largest: a new privilege boundary between agents and tool policy inside the product | Weakest: the product owns a scheduler and must make it replayable | Highest: N contexts plus scheduler, policy, replay and operations | Hardest: a new subsystem with its own failure and observability model |

### (a) No multi-agent runtime: single agent with skills

- **Security.** The only trust boundaries are the existing ones in
  `SECURITY.md`: untrusted upstream content, untrusted MCP input and the host
  that consumes the knowledge. There is no agent-to-agent channel, so prompt
  injection cannot propagate between agents inside the product; injected
  text is stored, delimited and returned as opaque data (ADR-0010,
  `REQ-F-019`). Tool access is the read-only documentary set, uniform for
  every caller (ADR-0005). Exfiltration between agents is impossible because
  there is only one agent and no network in the query path (`REQ-NF-003`).
- **Determinism.** Retrieval and serialization are byte-deterministic for the
  same snapshot, query and options (ARCHITECTURE §8). There is no schedule to
  reproduce and no interleaving to record.
- **Cost.** One process, one snapshot and one model context. The measured
  fixture snapshot store is 14,906 bytes, and a cold agent that pins a
  snapshot and answers one call costs p50 352 ms on this host.
- **Maintainability.** No dependency, no new code path, one place to debug.
  The host remains responsible for whatever orchestration it performs around
  the server.

### (b) External orchestration: the host or an external harness orchestrates several agent processes

- **Security.** The product keeps the read-only surface and stays one server
  per agent (or a shared server that returns `BUSY` beyond four concurrent
  requests). Prompt injection *can* propagate between agents through the
  host's shared context or messages, and per-agent tool access is decided by
  the host configuration, not by the product. Cross-agent data exfiltration is
  the host's boundary. The product can support this shape because it is
  already stateless per instance and pins one snapshot; it cannot make the
  host's policy safe for it.
- **Determinism.** Each request is reproducible by id, but the schedule is
  not. In the experiment, three repetitions of the same 48-request workload
  across four agents produced **three distinct completion orders** while all
  144 responses (48 logical ids, three repeats) kept a stable payload digest
  per id. Reproducing a
  run needs a recorded transcript (ids and payloads), not only the inputs.
- **Cost.** The operator pays N processes and N model contexts. Measured on
  this host: a live agent process is ≈65.3 MiB RSS (68,487,168 B) against
  ≈44.0 MiB for bare Node, so four agents are ≈261 MiB; writing a request
  line costs 9.6-95.8 µs per message in the recorded run (48 writes in
  0.5-4.6 ms), noisy under host load. The dominant real cost,
  model tokens per agent, is not measurable here.
- **Maintainability.** The product does not change: no dependency, no
  scheduler, no policy engine. Debugging is split between host and product,
  and the existing local observability signals still describe the product
  side. This is the shape already used by the project's own development loop
  (ADR-0008), where the orchestration lives outside the product.

### (c) Own orchestration: the product embeds a multi-agent runtime

- **Security.** The product would become a dispatcher that decides which agent
  gets which tools and which messages. That creates a new privilege boundary
  *inside* the product: an agent that reads untrusted content can send a
  message to an agent with broader tools, so prompt injection gains a
  propagation path that must be contained by construction. Per-agent tool
  allowlists, message routing and cross-agent data-flow rules would all be
  security-critical code, reviewed against a new `SECURITY.md` trust
  boundary. The existing isolation guarantee (one snapshot per instance,
  `REQ-NF-019`) would have to be extended from clients to agents.
- **Determinism.** The product owns the scheduler. The experiment shows the
  interleaving is nondeterministic even at this scale (three orders in three
  repeats), so a replayable runtime would need a recorded schedule and a new
  determinism contract, comparable to §8 but covering agent messages,
  retries and tool decisions. That machinery does not exist.
- **Cost.** Everything in (b) plus the scheduler, routing, persistence,
  retry and cancellation semantics, per-agent observability and their tests.
  Model tokens multiply per agent, and the operations burden lands on this
  project.
- **Maintainability.** A new subsystem to own: dependencies (against
  ADR-0009), debugging across agents, and an observability model for agent
  state. It contradicts the ARCHITECTURE §11 non-goal, which would have to be
  revisited by a superseding ADR, not by this one.

## Evidence

The experiment is a bounded structural measurement, not an LLM evaluation:
`docs/internal/evidence/ISS-M5-007/multi-agent-spike.mjs`, raw output in
`multi-agent-spike-results.json` in the same directory. Run on Linux x86_64,
4 CPUs (AMD Ryzen 3 3200G), Node v24.22.3; load average was 3.31-5.27
(0.83-1.19 per CPU) between the start and the end of the run, recorded in the
results JSON; absolute milliseconds are inflated by that load and only deltas
and counts are used.

Workload: fixture snapshot A (`sha256:5fe2…9578`) and snapshot B (the same
corpus plus one reference that only B contains), four live MCP server
processes (two pinned to each), 12 spawn samples, 48 in-flight requests per
repeat across the four workers, three repeats.

| Measurement | Value |
| --- | --- |
| Bare Node spawn-to-exit | p50 88.6 ms, p95 100.7 ms |
| Cold agent: spawn + pin + first tool response | p50 352.0 ms, p95 376.4 ms |
| Live agent RSS | mean 65.3 MiB (68,487,168 B); bare Node 44.0 MiB |
| Four live agents | ≈261 MiB total |
| Interleaved requests answered from their own pin | 12/12 |
| Isolation probe (marker only in B) | A: 0 hits; B: 1 hit |
| Correlation across four agents | 48/48 matched per repeat, 0 duplicates, 0 missing |
| Request-write cost | 9.6-95.8 µs per message (48 writes: 0.5-4.6 ms) |
| Request / response size | 156 B mean / 3,058 B mean |
| Distinct completion orders in three repeats | 3 |
| IDs whose payload changed across repeats | 0 of 48 (three observations per ID) |
| Six concurrent requests to one server instance | 4 admitted, 2 `BUSY` |

What is measured: spawn and cold-start time, RSS, isolation by content,
correlation correctness and write cost, schedule variance and the concurrency
bound. A self-check (also exposed as `--self-check`) proves the two
determinism metrics can fail: a repeated order hashes equal, a mutated result
is counted unstable and an identical result stays stable. What is reasoned: token cost, security consequences and maintenance.
The four-request `BUSY` bound is the documented limit, not a bug, and it means
a shared server instance is not a multi-agent scheduler.

## Decision

**NO-GO for the product embedding a multi-agent runtime (option c) in the MVP
line.** The MVP stays option (a): a single agent with skills, a read-only MCP
server and no orchestration code. Option (b) is recognised as the supported
way to run several agents: the host or an external harness orchestrates them
and the product remains a per-instance, read-only knowledge server. No
dependency and no multi-agent code is added to the MVP.

Reopening requires a new ADR that supersedes this one and satisfies all of:

1. A concrete user workflow that single-agent-with-skills cannot solve, with
   a success metric and not only a hypothesis.
2. A threat model of agent-to-agent trust: who may talk to whom, which tools
   each agent holds, how prompt injection is contained between agents and how
   cross-agent data exfiltration is prevented. It must be accepted into
   `SECURITY.md` as a new trust boundary before any code.
3. A determinism and replay design: what is scheduled, what is recorded and
   how a run is reproduced, with tests comparable to the §8 contract.
4. A measured token and compute budget on real workloads: cost per task for
   one agent against N agents, including the model calls this spike cannot
   make.
5. Evidence that the host cannot already provide the orchestration, or a
   portability requirement across hosts that host-side orchestration cannot
   meet.
6. An isolation proof: per-agent memory isolation, per-agent tool allowlists
   enforced and adversarially tested, and no shared mutable state across
   agents (`REQ-NF-019` extended).
7. An operational plan: per-agent observability, failure and retry semantics,
   and a maintenance owner.
8. A superseding ADR that also revisits the ARCHITECTURE §11 non-goal and the
   zero-runtime-dependency policy.

## Alternatives considered

- **Own orchestration now (c).** Rejected: a new privilege boundary, a
  scheduler without a determinism contract, multiplied token cost and a
  subsystem to maintain, with no user workflow that pays for it.
- **External orchestration as the only multi-agent shape (b).** Accepted as
  the boundary, not implemented here: hosts already orchestrate agents, and
  the product composes with them by staying per-instance and read-only.
- **Single agent with skills for the MVP (a).** Chosen: it is what exists, it
  keeps the security and determinism proofs, and no evidence shows it is
  insufficient.
- **Multi-agent only for maintainer tooling.** Already the case outside the
  product (ADR-0008); it says nothing about the runtime.

## Consequences

- Positive: no new trust boundary, no dependency, no scheduler and the
  offline determinism guarantee keeps its proof.
- Negative: users who want product-level multi-agent workflows must
  orchestrate them in the host; the product will not provide agent-to-agent
  behaviour.
- Mitigation: keep the per-instance isolation, the stable JSON-RPC contract
  and the documented `BUSY` bound so external orchestrators can compose the
  server predictably.
