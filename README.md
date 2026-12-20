# aegisrag-notes

Public writeups, architecture diagram, evaluation reports, and architecture decision records from **AegisRAG** — a sub-2-second, hybrid-retrieval RAG engine that can run locally, on-premise, or in the cloud.

---

## Architecture

![AegisRAG Architecture](docs/img/aegisrag-architecture.png)

---

## How AegisRAG Differs from Standard RAG

| Capability | Standard / Naive RAG | AegisRAG |
|---|---|---|
| **Chunking** | Fixed token windows | **Parent–child hierarchy** (search small child chunks, return deduplicated parent context) + optional contextual blurbs |
| **Retrieval** | Vector search only | **Hybrid Qdrant (dense) + OpenSearch (BM25)** fused via Reciprocal Rank Fusion + cross-encoder reranking with **19% top-1 agreement skip** |
| **Model Routing** | Every query hits one LLM | **Confidence-gated cascade**: fast default/local model (**85.5%** of queries), Claude Haiku on low confidence, **zero-LLM abstention** on out-of-corpus queries |
| **Citations** | Prompted, unverified | **Zero-cost cross-encoder verification** (~50 ms async on CPU); regenerates unverified answers and never caches them |
| **Semantic Cache** | Raw cosine similarity | **Surface-form cache guard** vetoing negation, number, date, contrast, and entity mismatches (**0% false hits** at 0.90 threshold) + index-versioned keys |
| **Privacy & Ops** | Bolted on later | **Ingest-time Presidio PII redaction** (100% recall, 50% fewer false positives), per-tenant isolation, WORM audit logs, SSE tracing, Prometheus/OpenTelemetry, K8s Helm deployment |

---

## What We've Measured So Far

- **Retrieval ([`eval/report_v0.2.md`](eval/report_v0.2.md)):** Recall@5 **90.4%** · Recall@20 **94.2%** · nDCG@10 **0.852** · Median retrieval latency **0.54 s** (30–60 ms on the 19% of queries where rerank is skipped)
- **Answers & routing ([`eval/answer_eval.md`](eval/answer_eval.md)):** Faithfulness **87.2%** · Unanswerable abstention **80%** (up from 40%) · Median TTFT **0.80 s** · Median full answer **1.92 s** · **85.5%** served by default tier (~80% projected cost reduction with live escalation)
- **Semantic cache safety ([`eval/cache_eval.md`](eval/cache_eval.md)):** At threshold `0.90`, **86%** paraphrase hit rate with **0% false hits** (down from **38% false hits** without the guard)
- **PII redaction ([`eval/pii_eval.md`](eval/pii_eval.md)):** **100%** PII recall on synthetic snippets while cutting false-positive detections in half (**8.9 → 4.4** per chunk)

---

## What's in Here

```text
docs/
  img/
    aegisrag-architecture.png              — end-to-end architecture diagram
  blog/
    aegisrag-vs-naive-rag.md               — overview post: how AegisRAG differs from naive RAG
    contextual-retrieval-local-model.md    — reproducing contextual retrieval on a local model
  adr/
    0001-hybrid-retrieval-with-rrf.md      — Qdrant dense + OpenSearch BM25 fused with RRF (k=60)
    0002-parent-child-chunking.md          — small-to-big retrieval with parent/child chunks
    0003-qdrant-as-default-vector-db.md    — Qdrant vector store choice
    0004-sse-streaming-over-websocket.md   — SSE streaming API
    0005-presidio-for-pii-redaction.md     — Presidio PII redaction + shape filter
    0006-llm-provider-adapters.md          — switchable Anthropic / OpenAI / vLLM / Ollama adapters
    0007-audit-log-fallback-policy.md      — audit log fallback policy
    0008-contextual-retrieval.md           — contextual retrieval for Anthropic & Ollama
    0009-confidence-gated-cascade.md       — confidence routing: default / escalate / abstain
    0010-verified-citations.md             — zero-cost sentence citation verification
    0011-safe-semantic-cache.md            — surface-form semantic cache guard + epoch keys
eval/
  golden_set.jsonl                         — 52 selector-based gold labels
  unanswerable.jsonl                       — 10 out-of-corpus refusal queries
  cache_adversarial.jsonl                  — 14 paraphrase + 16 meaning-flipping cache pairs
  pii_fixtures.jsonl                       — synthetic PII recall fixtures
  report_v0.2.md                           — latest retrieval eval (3-run medians)
  answer_eval.md                           — answer-level regime comparison
  cache_eval.md                            — semantic cache hit vs false-hit curves
  pii_eval.md                              — Presidio recall & false-positive comparison
  comparison.md                            — baseline vs contextual retrieval delta
  e2e_latency.md                           — live /query SSE timings
```

---

## Contact

`vkrishnasamy5@gmail.com` — happy to talk about anything in here.
