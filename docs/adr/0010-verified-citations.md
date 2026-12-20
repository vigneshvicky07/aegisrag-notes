# ADR-0010: Verified citations with the existing cross-encoder

**Status:** accepted
**Date:** 2026-12-20

## Context

The system prompt tells the LLM to cite `[source N]` for every claim, but
nothing checked that it did, or that source N actually says what the
sentence claims. A small local model will cite confidently and wrongly.
In insurance, an answer citing the wrong endorsement is worse than no
answer.

Options considered:

1. **LLM-as-judge** (ask a second model whether each claim is supported).
   Accurate, but a second LLM call per answer doubles cost and latency.
2. **NLI model** (e.g. DeBERTa-MNLI). Purpose-built for entailment, but
   a new 400M+ model to load and serve.
3. **Reuse the reranker cross-encoder.** It's already in memory and
   already scores (text, passage) relevance. Zero new models, zero cost.

## Decision

Option 3, in `aegisrag/verifier.py`:

1. Split the answer into sentences and parse each sentence's `[source N]`.
2. Cut each cited source into 3-sentence windows; shortlist the 3 windows
   with the most word overlap with the sentence (keeps cross-encoder pairs
   at roughly 3 × cited sources per sentence).
3. Score (sentence, window) pairs in one batched cross-encoder call; a
   sentence is supported if any cited source has a window ≥
   `verify_threshold`.
4. Citations to sources that don't exist count as unsupported.
5. Refusal sentences ("the context does not contain…") aren't scored.

The `verification` SSE event carries per-sentence results; the UI
underlines unsupported sentences and shows a "Verified k/n claims" badge.
If the supported ratio is below `verify_min_ratio`, the answer is
regenerated once on the escalation model (ADR-0009) and not cached.

## Consequences

- Runs after the `done` event, so it adds nothing to time-to-answer; the
  badge appears a moment later.
- Runs on a separate CPU copy of the cross-encoder (`VERIFIER_DEVICE=cpu`,
  ~50 ms per answer), keeping the GPU for retrieval and the local LLM.
- Found while building this: Apple's Metal driver retains memory for every
  distinct input shape, and `torch.mps.empty_cache()` doesn't release it.
  With per-query padding lengths the process grew ~300 MB/query and hit
  out-of-memory after ~70 queries. Cross-encoder inputs are now padded to a
  multiple of 128 tokens (4 possible shapes); memory is flat and scores are
  unchanged (padding is masked).
- A verifier failure is logged and the answer is still delivered, but it is
  not cached, since it was never checked.
- A relevance cross-encoder is not an entailment model: it catches answers
  that drift away from their sources, but it can't distinguish "X causes Y"
  from "Y causes X" when both appear in the same window. Swapping in an
  NLI model is a one-function change (`Scorer`).
- The same verifier provides the faithfulness and citation-precision
  metrics in `eval/run_answer_eval.py`, so eval and production measure the
  same thing.
