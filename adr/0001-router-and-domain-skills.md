# ADR-0001: Router skill and domain skills instead of a mega-skill

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-001`, `REQ-F-020`

## Context

A single skill containing all Nuxt fullstack knowledge would be simple to install but would grow without bound, load irrelevant context and create one ownership bottleneck. Agent hosts also reward short, trigger-rich skill descriptions: a router can decide which domain is relevant before any long reference is loaded.

## Decision

Ship one router skill (`skills/SKILL.md`) and one skill per Nuxt domain (routing, data, rendering, server, testing, deployment in the MVP). The router owns dispatch, trigger phrases and the ownership table. Domain skills own their references and are loaded only when selected.

## Alternatives considered

- **One mega-skill.** Rejected: context bloat, merge conflicts, no clear ownership, difficult evaluation.
- **No router, only independent skills.** Rejected: hosts pick skills by description alone; overlapping triggers would silently choose the wrong owner.
- **Router plus a single generic skill.** Rejected: does not isolate domains and recreates the mega-skill inside one file.

## Consequences

- Positive: bounded context per topic, clear ownership, parallel authoring, testable routing.
- Negative: routing quality becomes a first-class risk; overlapping triggers must be tested; installation must keep the router and selected domains consistent.
- Mitigation: a routing fixture with overlapping phrases, a single-owner table check and a manifest that ties every domain to the router.