# AegisRAG: How a Real-World RAG Engine Differs from Naive RAG

*Why tutorial RAG breaks on long, complex documents — and how AegisRAG fixes retrieval, cost, citation verification, and semantic caching in under 2 seconds.*

Most RAG demos take an afternoon to build: split a PDF into fixed chunks, embed them into a vector database, stuff the top five matches into a frontier LLM, and stream the answer.

That stack looks great in a slide deck. Put it in front of real users querying long, dense documents on a live workflow and it falls apart in five different ways at once.

I've been building **[AegisRAG](https://github.com/vigneshvicky07/aegisrag-notes)** — an open-source, sub-2-second RAG engine — to bridge the gap between *"it works on three sample PDFs"* and a RAG system that stays fast, accurate, cost-efficient, and trustworthy as it grows.

Here is the problem it solves, what we've built so far, how the architecture works, and the five differences that separate it from standard RAG.

![AegisRAG Architecture](../img/aegisrag-architecture.png)

---

## The Use Case: Why Real-World Documents Break Normal RAG

Organizations sit on millions of long, dense, high-stakes documents: 100-page policies, technical manuals, contracts, claim packets, reports, and internal knowledge bases.

The people querying these documents have zero tolerance for slow answers or subtle hallucinations:

- An **operator on a live call** needs an exact clause or deductible from a 112-page PDF in under two seconds.
- An **analyst** needs to compare wording across dozens of documents without missing an exact identifier or code like `CG 21 47` or `HO-3`.
- A **security or compliance team** needs verifiable citations on every claim, strict PII handling, tenant isolation, and a clear audit trail.

A typical *"chunk, embed, top-k, prompt"* pipeline fails here for predictable reasons:

1. **Fixed chunking shreds structure.** Key identifiers, context, and tables live in completely different sections of a 100-page document.
2. **Vector embeddings blur critical identifiers.** General-purpose embeddings barely distinguish `HO-3` from `HO-5`, `CLM-20931` from `CLM-20913`, or subtle domain codes.
3. **Citations are wishful thinking.** Telling an LLM *"please cite your sources"* does not guarantee the cited passage actually supports what the model wrote.
4. **Semantic caching is quietly dangerous.** Two questions with opposite meanings can have nearly identical embeddings.
5. **Sending every question to a frontier API doesn't scale.** Both latency and cost explode when most queries are straightforward lookups.

AegisRAG was designed from the ground up to fix each of these failure modes directly, without locking you into a single cloud or model vendor.

---

## Five Ways AegisRAG Differs from Normal RAG

### 1. Parent–Child Chunking + Hybrid Search + Smart Rerank Skipping

**Normal RAG:** Fixed-size chunks and vector search only.

**AegisRAG:** Every PDF or Word document (with OCR fallback for scanned files) is split into a **parent–child hierarchy**. Small child chunks are indexed for high-precision retrieval; at query time, matches expand back to their enclosing parent section (deduplicated so sibling chunks never waste prompt tokens).

For search, AegisRAG runs **dense vector search (Qdrant)** and **sparse keyword search (OpenSearch BM25)** in parallel, merges them with **Reciprocal Rank Fusion**, and scores candidates with a cross-encoder reranker. BM25 catches exact codes, IDs, and domain jargon that pure embeddings miss.

Two optimizations make retrieval both fast and accurate:

- **Agreement-based rerank skip:** Whenever vector search and BM25 already agree on the #1 result, AegisRAG skips the cross-encoder altogether. In our evaluations, that triggers on **19% of queries**, cutting retrieval latency on those queries to **30–60 ms** (and overall median retrieval latency to **0.54 s**).
- **Optional contextual retrieval:** At ingest time, an LLM can prepend a brief situating summary to each chunk before indexing — it can run against a hosted API like Claude Haiku (using prompt caching) or a self-hosted / local model like Ollama (using the enclosing parent section to keep prefill fast).

---

### 2. A Confidence-Gated Model Cascade (Instead of One LLM for Everything)

**Normal RAG:** Every question — easy, ambiguous, or completely out of scope — hits the same expensive LLM with the same fixed number of chunks.

**AegisRAG:** The retrieval layer already measures how confident the match is. Before spending a single generation token, AegisRAG's **confidence router** picks one of three paths:

- **High confidence (or top-1 agreement):** Route to a **fast, lightweight default model** — which can run locally via Ollama, self-hosted via vLLM, or on a low-cost hosted endpoint — with an adaptive number of chunks, keeping only passages close to the top score.
- **Low confidence:** Escalate to a stronger model like **Claude Haiku** with the full context ceiling (up to 6 parent chunks), where deeper reasoning across multiple sections actually pays off.
- **Out of corpus:** **Abstain immediately with zero LLM calls.** No wasted latency, and zero chance of inventing an answer from an unrelated passage.

In evaluations across answerable and unanswerable questions:

- **85.5%** of queries were handled by the fast default tier.
- **14.5%** abstained without touching an LLM, doubling out-of-scope refusal accuracy from **40% to 80%**.
- Projected cost with live escalation dropped to **$0.0005 per query** — roughly an **80% cost reduction** compared to sending every request to the escalation model ($0.0024/query) — while raising faithfulness to **87.2%**.

A clear refusal (*"the documents don't cover this"*) is always better than a confident hallucination.

---

### 3. Verified Citations — Without Paying for a Second LLM

**Normal RAG:** Ask the model to add `[source 1]` and hope for the best.

**AegisRAG:** Smaller models will happily attach a citation to a claim that the cited paragraph never made. Running a second LLM as a judge doubles both cost and latency.

Instead, AegisRAG reuses the **cross-encoder reranker already sitting in memory**:

1. As soon as the answer finishes streaming, AegisRAG splits it into sentences and checks each citation against short windows from the cited source.
2. All sentence-source pairs are scored in one batched CPU call (~50 ms).
3. A follow-up streaming event delivers a **"Verified k/n claims"** badge to the UI and underlines any unsupported sentence.

Because verification runs right after the answer finishes streaming, it adds **zero delay** to time-to-answer. If too many claims fail verification, AegisRAG automatically regenerates once on the escalation model — and **refuses to cache any unverified answer**.

---

### 4. A Semantic Cache That Won't Flip Meaning

**Normal RAG:** Either no semantic cache, or a naive vector-similarity threshold (*"if cosine similarity is above 0.95, return the cached answer"*).

**AegisRAG:** Embeddings are shockingly blind to the exact words that invert a question's meaning. In our adversarial cache benchmark:

- *"Is flood damage covered under the policy?"* vs. *"Is flood damage **not** covered under the policy?"* — **0.967 cosine similarity**
- *"Does the policy cover theft of jewelry?"* vs. *"Does the policy cover theft **except** jewelry?"* — **0.967 cosine similarity**
- *"Can I cancel within **30** days?"* vs. *"Can I cancel within **60** days?"* — **0.904 cosine similarity**
- *"What is the **maximum** payout?"* vs. *"What is the **minimum** payout?"* — **0.877 cosine similarity**
- *"What is the copay for Plan **A**?"* vs. *"What is the copay for Plan **B**?"* — **0.855 cosine similarity**

Without protection, a semantic cache at a `0.90` threshold produced a **38% false-hit rate** — instantly returning confidently wrong answers with no retrieval step for anyone to catch it.

AegisRAG puts a lightweight **surface-form cache guard** in front of every semantic cache hit. In a few microseconds, it vetoes any match that differs in negations, numbers or dollar amounts, dates, contrast terms (min/max, before/after, in/out), or named identifiers (`HO-3`, `Plan A`, `CLM-20931`).

At threshold `0.90`:

- **Without the guard:** 93% paraphrase hit rate, **38% false hits**.
- **With the guard:** **86% paraphrase hit rate, 0% false hits.**

Every cache key is also **index-versioned** per tenant — re-ingesting updated documents automatically bumps the tenant's epoch and invalidates stale cached answers immediately.

---

### 5. Privacy, Observability, and Swap-Anywhere Infrastructure Built In

**Normal RAG:** Privacy, observability, and scaling are left for "phase two."

**AegisRAG:** Built to run flexibly anywhere from day one:

- **Ingest-time PII redaction:** Powered by Microsoft Presidio with a custom shape filter that keeps **100% PII recall** while cutting false-positive redactions in half — and because it runs once at ingest, it adds zero per-query latency.
- **Strict per-tenant isolation:** Enforced at both the retrieval filter layer and cache key layer.
- **Full observability and audit logs:** Every request records token counts, USD cost, routing decision, citations, and per-stage latency traces (streamed to the UI and exported to Prometheus and OpenTelemetry).
- **Can run locally, on-prem, or in the cloud:** Clean provider interfaces let you swap LLMs, embedders, vector databases, and rerankers without rewriting retrieval logic — whether you want to run everything on a laptop, self-host on-premise, or deploy managed services on Kubernetes.

---

## What We've Built and Measured So Far

Everything we've built till now is backed by a reproducible evaluation suite using content-based selectors rather than brittle chunk IDs, so every architectural change can be compared honestly across re-ingests:

- **Retrieval quality:** Recall@5 of **90.4%**, Recall@20 of **94.2%**, median retrieval latency of **0.54 seconds**.
- **End-to-end speed:** Median time-to-first-token of **0.80 seconds** and median full answer in **1.92 seconds**.
- **Faithfulness & safety:** **87.2%** verified claim faithfulness, **80%** out-of-corpus abstention, and **0%** semantic cache false hits.
