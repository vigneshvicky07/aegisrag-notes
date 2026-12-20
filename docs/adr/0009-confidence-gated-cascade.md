# ADR-0009: Confidence-gated model cascade

**Status:** accepted
**Date:** 2026-12-20

## Context

v0.1 sent every query to one model with a fixed number of context chunks
(`reranker_top_n=1`). That configuration is wrong in both directions:

- Easy queries (one chunk clearly answers them) pay for a model and prompt
  size they don't need. On a paid API that's wasted money; locally it's
  wasted prefill latency.
- Hard queries (evidence spread across chunks, or weakly matched) get a
  single chunk and a 3B model, which is where hallucination happens.
- Out-of-corpus queries still get an LLM call, which then either refuses
  (wasted latency) or invents an answer from an irrelevant chunk.

The retrieval stage already measures difficulty: the cross-encoder's
sigmoid score for the best chunk, and the gap to the runners-up.

## Decision

`aegisrag/router.py` turns retrieval signals into a route before any LLM
token is generated:

| Signal | Route | Context |
|---|---|---|
| Dense and BM25 agree on top-1 (rerank skipped) | local model | agreed chunk + 1 |
| top score ≥ `confidence_high` | local model | adaptive top-N |
| `confidence_abstain` ≤ top < `confidence_high` | escalation model (Claude Haiku) | ceiling (6) |
| top < `confidence_abstain` | abstain, no LLM call | none |

Adaptive top-N keeps chunks scoring within `adaptive_top_n_delta` of the
best (floor 1, ceiling `reranker_top_n`). Local prompts are also trimmed
to `local_context_budget_tokens` to fit Ollama's `num_ctx`.

A second escalation path is driven by the citation verifier (ADR-0010):
if a local answer has fewer than `verify_min_ratio` of its claims
supported, it's regenerated once on the escalation model.

Every request records tokens and USD (`aegisrag/cost.py`) in the audit log,
the `trace` SSE event, and Prometheus (`aegisrag_cost_usd_total{model}`).

## Consequences

- The default path costs $0 (local model). Spend scales with the share of
  hard queries, not with traffic.
- Without an API key the router degrades to local-only and marks
  `would_escalate`, so the eval can report what escalation *would* cost.
  The decision also carries `escalation_input_tokens`, the estimated size
  of the wider escalation prompt. Pricing the trimmed local prompt instead
  understated projected spend (a first draft of the results made exactly
  that mistake).
- Thresholds are corpus- and reranker-specific. They were calibrated on the
  Tanenbaum golden set + 10 unanswerable queries (`eval/unanswerable.jsonl`)
  and should be re-calibrated on a new corpus with `eval/run_answer_eval.py`.
- A wrong abstention is a visible failure (user sees a refusal) rather than
  an invisible one (a plausible wrong answer), which is the right trade for
  insurance.
