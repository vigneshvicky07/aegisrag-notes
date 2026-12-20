# ADR-0011: Safe semantic cache

**Status:** accepted
**Date:** 2026-12-20

## Context

The L2 semantic cache serves a stored answer when a new query embeds
within cosine `semantic_cache_threshold` of a previous one. Embeddings are
nearly blind to the words that flip an insurance answer:

- "Is flood damage covered?" vs "Is flood damage **not** covered?"
- "Can I cancel within **30** days?" vs "…within **60** days?"
- "Copay for Plan **A**?" vs "Copay for Plan **B**?"
- "**Maximum** payout?" vs "**minimum** payout?"

These pairs embed at cosine ≈ 0.95–0.99, above any threshold that still
catches real paraphrases. A cache that serves the wrong one returns a
confidently wrong answer with no retrieval step for anyone to doubt.

Separately, cache keys didn't include the index state, so a re-ingest left
an hour of answers built on the old documents.

## Decision

1. **Guard** (`aegisrag/cache_guard.py`): before serving an L2 hit, compare
   the two queries' surface forms and veto on any mismatch in negation
   words, numbers/amounts, month names, contrast words (min/max,
   before/after, in/out-of-network…), or entities (acronyms, IDs like
   `HO-3`/`CLM-20931`, capitalised names, designators like "Plan A").
   Entities are matched case-insensitively against the other query so
   "TCP"/"tcp" still hits. Cost: a few regexes, microseconds.
2. **Index-versioned keys**: L1 and L2 keys include
   `hash(embedding_model, contextual flag, tenant, epoch)`, where the epoch
   is a Redis counter that `ingest` increments. Re-ingest invalidates a
   tenant's cache without a scan.
3. **Don't cache bad answers**: abstentions and answers the verifier flags
   (ADR-0010) are never written to the cache.

`eval/run_cache_eval.py` measures hit rate and false-hit rate against
`eval/cache_adversarial.jsonl` across thresholds, with and without the guard.

## Consequences

- The guard is deliberately conservative: it rejects some true paraphrases
  (e.g. one query spells out "Network Address Translation", the other says
  "NAT"). Those become cache misses, which cost latency, never correctness.
- Because the guard removes the meaning-flip false hits, the threshold can
  be set by paraphrase recall instead of fear; see the eval for the curve.
