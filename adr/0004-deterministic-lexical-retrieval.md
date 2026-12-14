# ADR-0004: Deterministic lexical retrieval, no embeddings in the MVP

- Status: Accepted
- Date: 2026-12-14
- Deciders: maintainers
- Related requirements: `REQ-F-005`, `REQ-F-018`, `REQ-NF-004`

## Context

Retrieval must work offline, be testable byte-for-byte and explain why a result matched. Embeddings add a model, numeric nondeterminism across hardware, a vector store and a much larger dependency surface. Nuxt technical queries are term-heavy (API names, file names, error codes), where lexical matching is strong.

## Decision

Use a deterministic lexical index: Unicode normalization, locale-independent lowercasing, code-aware token splitting, a fixed stopword list and a versioned BM25-style scorer. No stemming in the MVP. Sort postings and serialize in a fixed order. Round scores to six decimals before comparison and output. Tie-breakers: score, source priority, document ID, chunk ordinal.

## Alternatives considered

- **Embeddings plus vector search.** Deferred: nondeterminism, model distribution weight and opaque scores. Revisit only with an ADR and an evaluation showing a material recall gain.
- **Stemming with a language-specific stemmer.** Rejected for the MVP: locale and language assumptions; evaluate later against the golden set.
- **SQLite FTS.** Rejected for the MVP: a native dependency and platform matrix for a corpus that fits in memory.

## Consequences

- Positive: reproducible, inspectable, zero model dependency, fast tests.
- Negative: synonym and paraphrase recall is weaker.
- Mitigation: golden-set evaluation, synonym expansion as versioned data if evaluation justifies it, and a ranking interface that allows a future strategy without changing consumers.