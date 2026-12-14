# ADR-0008: Developer/evaluator loop with one branch, worktree and PR per issue

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-NF-016`

## Context

Parallel agent work on one repository can overwrite itself, and self-review is weak evidence. The project needs isolation and an adversarial check before integration.

## Decision

For every issue:

1. Create one branch from `develop` and one worktree for it.
2. A developer agent implements, runs real commands and records evidence.
3. An independent evaluator agent, with a fresh context, tries to break the result against the issue contract.
4. The loop repeats until no blocking finding remains.
5. The developer opens a PR with evidence, limitations and exact commands.
6. The orchestrator reviews the evidence, updates submodule gitlinks to merged commits and integrates.

The evaluator does not edit the implementation. The developer does not approve their own work.

## Alternatives considered

- **Single agent self-review.** Rejected: misses its own assumptions.
- **Human-only review.** Not scalable for the intended cadence; humans still approve releases.
- **Multiple agents on the same worktree.** Rejected: conflicting writes and unclear ownership.

## Consequences

- Positive: reproducible isolation, adversarial evidence, clear handoff.
- Negative: more worktrees and coordination overhead.
- Mitigation: an operations protocol with a fixed handoff template and an evaluation log with severity rules.