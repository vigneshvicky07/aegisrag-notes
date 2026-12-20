# LinkedIn post: AegisRAG v0.2

Attach `docs/img/v02_results.png`. Every number below is from `eval/results_v0.2.md`;
re-check them there before posting if the evals are re-run.

---

## Main post

My RAG benchmark was lying to me. I wrote it.

AegisRAG's README said Recall@5 = 0.78. While building v0.2, I found the eval only ever
scored the single chunk the retriever handed to the LLM. That "Recall@5" was Recall@1.
Measured properly, the same system scored 0.92.

So before optimising anything, I rebuilt the eval: answer-level metrics, 10 questions the
corpus can't answer, ablation regimes interleaved per query, the LLM's prompt cache
defeated. That harness caught three more bugs, including a cache effect that made the
new version look far faster than it really was.

Then v0.2, measured on a 962-page textbook with a local 3B model on a laptop:

🔹 Retrieval latency halved: 1.07 s → 0.54 s p50, quality unchanged (nDCG@10 0.85).
The trick: when dense search and BM25 independently pick the same top chunk, skip the
cross-encoder entirely.

🔹 The model knows when to say "I don't know": refusals on out-of-corpus questions went
from 4/10 to 8/10, with no LLM call at all, in ~0.7 s. The router uses the reranker
score the pipeline already computes.

🔹 Answers cite their sources 76% of the time (was 8%), and every cited sentence is
checked against its source by the same reranker. No second LLM, no extra cost.

🔹 A free local model serves 85% of queries; Claude only sees the hard ones. Projected
LLM cost: $1.81 → $1.29 per 1,000 queries vs sending everything to Claude Haiku.

🔹 Semantic cache: plain cosine similarity at 0.90 served a wrong answer on 38% of
look-alike questions ("Is flood damage covered?" vs "…not covered?" have 0.97 cosine).
A guard for negations, numbers, dates and entities: 0%, still 86% paraphrase hits.

What didn't improve, also measured: end-to-end first-token latency. On a laptop, prompt
prefill dominates, and v0.2 spends the retrieval savings on more context (gold passage
reaches the LLM 84% of the time, up from 78%).

The lesson I keep relearning: the first feature of any AI system is an eval you trust.

Code, eval harness and every number: https://github.com/vigneshvicky07/aegisrag-notes

#RAG #LLM #GenAI #MachineLearning #AIEngineering #InsurTech #OpenSource

---

## Short variant

I found a bug in my own RAG benchmark: "Recall@5" was really Recall@1 (0.78; the real
R@5 was 0.92).

After fixing the eval, AegisRAG v0.2, measured on a 962-page book with a local 3B model:

• Retrieval latency 1.07 s → 0.54 s (skip the reranker when dense + BM25 agree)
• Refuses 8/10 unanswerable questions without calling an LLM (was 4/10)
• 76% of answers cite sources, each citation verified (was 8%)
• Semantic cache: 38% → 0% wrong answers on look-alike questions
• Projected LLM cost −29% vs all-Claude (85% of queries stay on a free local model)

Not improved: end-to-end latency. Retrieval savings went into more context.

https://github.com/vigneshvicky07/aegisrag-notes

#RAG #LLM #AIEngineering #OpenSource

---

## Notes for posting

- "Far faster than it really was": an early answer-eval draft showed a 0.80 s first token
  for the full pipeline because Ollama reused prompts from an identical earlier regime;
  cold, it measures 4.30 s. See `eval/results_v0.2.md` §6. If asked for a multiplier,
  note that those come from different runs.
- Cost is **projected** (no Claude key was live): measured token counts × Claude Haiku 4.5
  list price, escalations priced with their full wider context. Say "projected" if asked.
- Faithfulness is deliberately absent: it was 86–88% in every regime, within noise.
- Good first comment: the chart, plus "What's the eval bug you found too late?"
