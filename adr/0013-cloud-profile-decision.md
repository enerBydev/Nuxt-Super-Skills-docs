# ADR-0013: No cloud mirror in the MVP line

- Status: Accepted
- Date: 2026-12-19
- Deciders: maintainers
- Related requirements: `REQ-F-010`, `REQ-NF-003`, `REQ-NF-018`
- Refines [ADR-0012](0012-offline-first-profiles.md); supersedes nothing.

## Context

ADR-0012 defined three profiles and left the `cloud` profile as a planned,
post-MVP read-only remote MCP mirror with the same contracts. ISS-M5-006 asked
for a spike: prototype a remote-style transport, measure it, analyse privacy,
authentication and failure modes, and decide go/no-go **without implementing
it by default**.

There is no cloud service, operator or funded endpoint in this project. The
product pillars are offline-first (ADR-0012, INV-007) and zero runtime
dependencies (ADR-0009). A remote mirror would add a trust boundary to the
model in `SECURITY.md`: query text and metadata leave the machine, and the
operator terminates TLS and may log requests.

### The experiment is a local approximation, not a cloud measurement

Environment: Linux x86_64, 4 CPUs (AMD Ryzen 3 3200G), Node v24.22.3, shared
host with **load average 9.07-9.61** during the run (2.27-2.40 per CPU); the
absolute milliseconds are inflated by that load. Workload: `tools/call
search_docs` with `{query: "route middleware", maxTokens: 128, limit: 10}`,
the pinned fixture snapshot
`sha256:5fe2ea3927b5c7563a9aa03800bbaceb9551356b46ac97f6ee423c25eb8e9578`,
300 interleaved iterations per lane after 30 warmup iterations, R-7
quantiles. Four lanes:

1. `inprocess`: `createMcpServer().handleLine` - protocol and tool path, no
   framing, no process (the floor).
2. `stdio`: one child MCP server over pipes - the shipped transport.
3. `tcp`: a TCP proxy in front of one stdio child per connection - a
   remote-style hop.
4. `http`: an HTTP `POST /mcp` gateway in front of one shared stdio child -
   the shape of a Streamable HTTP MCP endpoint.

The harness is `docs/internal/evidence/ISS-M5-006/cloud-spike.mjs` and the raw
result is `cloud-spike-results.json` in the same directory.

## Evidence

| Transport | p50 (ms) | p95 (ms) | p99 (ms) | p50 vs in-process |
| --- | --- | --- | --- | --- |
| in-process | 29.123 | 47.514 | 55.633 | - |
| stdio child | 30.430 | 52.742 | 68.077 | +1.307 |
| TCP proxy | 32.813 | 55.234 | 68.925 | +3.690 |
| HTTP gateway | 34.673 | 57.184 | 73.794 | +5.550 |

- Cold start (spawn + snapshot pin + first call): p50 **519 ms**, max 604 ms
  (n=5). TCP connect alone: p50 **21.9 ms** (n=10).
- Search response: **~3.05 KiB**, so a remote hop moves kilobytes, not
  megabytes, per call.
- Reference point: the registered benchmark baseline for the same
  in-process path on this host, recorded at load 0.51-4.18, is p50 11.56 ms
  / p95 13.36 ms. The 29 ms above is the same path under load 9+, which is
  why only the transport deltas are used, never the absolute values.
- Failure modes, exercised for real: a closed port surfaces
  `ECONNREFUSED`; a server that accepts but never answers surfaces a client
  timeout; a half-written line followed by a close is discarded at EOF
  (28 buffered bytes) and **no partial message is delivered**.
- Hostile server, reusing the shipped bounded framing and parser: a 2 MiB
  line is rejected (`too-large`); a 900 KiB line is accepted, so the 1 MiB
  line cap is the only response-size bound; 100k-deep JSON is
  `REQUEST_TOO_DEEP`; invalid JSON is `-32700`; a response with a foreign id
  parses and **the client must correlate and discard it**; prompt-injection
  text inside tool output is accepted as opaque data (`INV-005`).

What the numbers mean: on loopback the transport adds 1-6 ms at p50 over the
in-process path, small next to the retrieval work itself (~29 ms p50 under
load). They do not price a real remote hop - loopback RTT is microseconds
where a WAN is tens of milliseconds - and they say nothing about TLS,
authentication, availability, multi-tenancy or an edge that can be hostile or
down.

## Privacy analysis

What would leave the machine through a remote mirror:

- the **query text** and the `skill`/`source` filters - user-authored, and
  potentially containing code, file paths, identifiers or pasted secrets;
- tool names and arguments, document and source IDs, request timing and
  volume;
- the client IP address and the authentication identity.

Responses carry snapshot content that is already redistributable public
material, so the outbound request is the sensitive side, not the answer.
Redaction cannot fix this: the query *is* the payload, and hashing it would
break ranking.

Before any mirror exists, it would need: explicit per-install consent (never
a default), TLS, a documented retention and log policy with query logging off
by default, an operator data-processing commitment, an opt-out, and a clear
statement that the operator can see queries and identities. The current local
product logs no query text (OBSERVABILITY.md §3) and needs none of this.

## Authentication options (analysis, not implemented)

| Option | Strength | Cost / risk |
| --- | --- | --- |
| None | Simple | Acceptable only on loopback; a public endpoint would be open |
| Bearer token | Simple, scoped | Static secret to store, rotate and revoke; per-user identity is weak |
| OIDC (JWT) | Short-lived, audience-scoped, team identity | Issuer/JWKS discovery and rotation, clock skew, a security-critical verifier - hand-written under the zero-dependency rule |
| mTLS | Strong mutual identity | Certificate issuance, distribution and rotation burden |

OIDC is the only option that fits a team mirror, and it is exactly the option
that adds the most security-critical code to a project whose dependency
policy is zero runtime dependencies.

## Cost analysis

| Area | Cost of a remote mirror |
| --- | --- |
| Operations | Hosting, TLS certificates, deployment pipeline, monitoring, on-call, backups, DDoS protection and an owner for all of it |
| Authentication | OIDC integration, JWKS rotation, token storage in hosts, revocation and incident response; a hand-written verifier |
| Privacy | Consent design, retention and logging policy, legal review of query content, breach response; a new trust boundary in SECURITY.md |
| Maintenance | Two deployments to keep on the same frozen MCP contract, version skew, protocol revisions, deprecation policy, security response for a public endpoint |

The current product has none of these costs and no revenue to fund them.

## Decision

**NO-GO for the cloud profile in the MVP line.** The `cloud` profile stays
unimplemented: no remote mirror, no network in the query or MCP path, no
authentication code and no new dependency. The `local` and `offline`
profiles are unchanged and remain the only supported profiles.

Reopening requires a new ADR that supersedes this one and satisfies all of:

1. a named operator and a funded service;
2. OIDC (or stronger) with audience and scope validation, short-lived tokens
   and revocation - no anonymous endpoint;
3. explicit per-install consent plus a documented privacy policy: what is
   sent, retention, logging off by default and an opt-out;
4. TLS everywhere, and the same frozen MCP contract suite executed against
   the remote endpoint;
5. a proven local fallback when the service is unreachable, with bounded
   retries that never duplicate a non-idempotent call (every current tool is
   read-only and idempotent);
6. real WAN measurements (p50/p95, loss, timeout, hostile edge) replacing this
   loopback approximation;
7. an availability SLO and an incident process.

## Alternatives considered

- **Remote read-only MCP mirror now.** Rejected: no service or operator, a
  new privacy boundary over user queries, authentication cost, and a failure
  domain added to a product whose value is working air-gapped.
- **Local-only with optional export.** Accepted as the only near-term
  capability: snapshots already travel as verified bundles
  (`nuxt-skills update --bundle`) and results export as JSON, with no network
  in the query path. No new code is needed.
- **Hybrid with explicit consent.** Deferred, not rejected: it needs the
  seven conditions above and a consent design that does not exist.
- **Leave the MCP host to provide remote transport.** Out of scope: the host
  may connect to any MCP server it wants; this project does not operate one.

## Consequences

- Positive: no new trust boundary, no dependency, no operational cost, and
  the offline guarantee keeps its proof (INV-007).
- Negative: shared team knowledge without local installs stays unavailable
  until the conditions above are met.
- Mitigation: distribute verified snapshot bundles; revisit with real WAN
  evidence and a funded operator, not with a loopback approximation.
