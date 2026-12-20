# AegisRAG v0.2 results

Everything here is measured on one machine (M4 Pro laptop), one corpus (Tanenbaum,
*Computer Networks* 5e, 962 pages, non-contextual index), the 52-query golden set plus
10 questions the book cannot answer, and a local `qwen2.5:3b` via Ollama. No Anthropic
key was configured, so escalations were served locally and their cost is **projected**
from measured token counts at Claude Haiku 4.5 list prices. Raw outputs sit next to
this file; commands are in the README.

![v0.2 results](../docs/img/v02_results.png)

## 1. The v0.1 eval was measuring the wrong thing

`retrieve()` returned `reranker_top_n` chunks (=1), and the eval scored exactly those,
so the "Recall@5" and "Recall@20" columns in the v0.1 README were Recall@1. v0.2 makes
eval depth an explicit argument.

| Same v0.1 config | Recall@1 | Recall@5 | Recall@20 | MRR | nDCG@10 |
|---|---:|---:|---:|---:|---:|
| As v0.1 reported it (`--top-k 1`) | 0.779 | "0.779" | "0.779" | — | — |
| Measured properly | 0.779 | **0.923** | **0.942** | 0.842 | 0.850 |

Sources: `report_v0.1-as-reported.json`, `report_v0.1-config.json`.

## 2. Retrieval: half the latency, same quality

3 runs per query, median latency per query.

| | Recall@1 | Recall@5 | Recall@20 | MRR | nDCG@10 | Latency p50 | p95 |
|---|---:|---:|---:|---:|---:|---:|---:|
| v0.1 config | 0.779 | 0.923 | 0.942 | 0.842 | 0.850 | 1.07 s | 1.27 s |
| v0.2 | **0.798** | 0.904 | 0.942 | **0.852** | **0.852** | **0.54 s** | **0.75 s** |

- Where the time went: cross-encoder off the event loop, rerank pool 32 → 20, the
  query embedded once (shared by cache and retrieval), and the cross-encoder skipped
  when dense and BM25 agree on the top chunk (19% of queries; on 8 of those 10 the
  agreed chunk was the gold one).
- The Recall@5 drop is one query whose gold chunk sat at fused rank 21–32. Pool 20
  without the skip gives the same 0.904, so the skip costs nothing here
  (`report_v0.2-no-skip.json`).

## 3. Answers: four regimes, interleaved

`eval/run_answer_eval.py` runs the production pipeline in-process. Regimes are
cumulative and interleaved per query; each prompt carries a unique tag after the system
prompt so no regime reuses another's LLM prompt cache.

| | v0.1 | +latency | +cascade | full v0.2 |
|---|---:|---:|---:|---:|
| Context recall (gold passage reached the LLM) | 77.9% | 79.8% | **83.7%** | **83.7%** |
| Answers citing their sources | 7.8% | 82.4% | 76.0% | **76.0%** |
| Citation precision (citing answers) | 50.0% (n=4) | 76.2% | 73.7% | 73.7% |
| Faithfulness (claims supported by retrieved context) | 86.4% | 82.1% | 88.4% | 87.4% |
| Refuses unanswerable questions | 4/10 | 1/10 | **8/10** | **8/10** |
| Refuses answerable questions | 1/52 | 1/52 | 2/52 | 2/52 |
| First token p50 (cold) | 3.99 s | **3.31 s** | 4.22 s | 4.30 s |
| Full answer p50 | 4.88 s | **4.28 s** | 5.68 s | 5.59 s |
| Prompt tokens / query | 1,385 | 1,366 | 2,016 | 2,016 |
| Served by the local model ($0) | 100% | 100% | 85.5% | 85.5% |
| Refused with no LLM call (~0.7 s) | 0% | 0% | 14.5% | 14.5% |
| LLM cost / 1k queries, every query on Haiku | $1.81 | | | |
| LLM cost / 1k queries, cascade (projected) | | | $1.01 | **$1.29** |

How to read this honestly:

- **Context recall (+5.8 pts) and refusals (4/10 → 8/10) are deterministic**: they come
  from retrieval and the router, not from LLM sampling.
- **Faithfulness is within run-to-run noise.** Three full runs of the same configs moved
  it by 1–4 points. No claim is made on it.
- **Citations went from 8% to 76% of answers** after restating the citation rule at the
  end of the prompt; the 3B model ignored it in the system prompt.
- **End-to-end latency is a trade, not a win.** On this laptop Ollama prefills ~750
  tokens/s, so time-to-first-token is dominated by prompt size. The latency pass alone
  cuts first-token p50 by 17%; the cascade then spends that on ~46% more context for
  the recall and abstention gains, ending 8% above v0.1. Refusals return in ~0.7 s.
- **Cost is projected, and the projection is conservative.** Escalated queries are priced
  with the wider escalation context (up to 6 parent chunks), not the trimmed local
  prompt. "Full" adds verifier-triggered escalations (22.6% of queries would reach Claude).
  The baseline is v0.1's default deployment, which sent every query to Haiku.

## 4. Semantic cache: 0% wrong answers served

30 query pairs: 14 paraphrases (should hit), 16 that look alike but mean something else
(negation, numbers, dates, entities, before/after). `cache_eval.md` has every pair.

| Cosine threshold | Paraphrase hits, cosine only | Wrong-answer hits, cosine only | Paraphrase hits, guarded | Wrong-answer hits, guarded |
|---:|---:|---:|---:|---:|
| 0.97 (v0.1) | 50% | 0% | 50% | 0% |
| **0.90 (v0.2)** | 93% | **38%** | **86%** | **0%** |
| 0.85 | 100% | 94% | 86% | 0% |

"Is flood damage covered?" vs "…not covered?" embed at cosine 0.967, so no threshold
below 0.97 is safe on cosine alone. The guard misses two paraphrases (an "after"
contrast word, and "NAT" vs "Network Address Translation").

## 5. PII redaction: half the false positives, same recall

`pii_eval.md`. Presidio's defaults flagged 8.9 spans per chunk of a networking textbook
("Fig" as a person, "86400" as a date, IPv4 addresses as phone numbers), and answers came
back reading "described in <PERSON>. 6-25". A shape filter now rejects spans that can't be
PII.

| | Presidio defaults | + shape filter |
|---|---:|---:|
| PII recall, 32 labelled spans in insurance snippets | 100% | 100% |
| Detections per textbook chunk | 8.9 | 4.4 |

Most of the remaining detections are real names (Alice and Bob, cited authors).

## 6. Bugs found by measuring

- **Eval depth bug**: §1.
- **Apple GPU memory leak**: the Metal driver keeps memory for every distinct input shape
  and `torch.mps.empty_cache()` doesn't return it. Cross-encoder inputs of varying length
  grew the process ~300 MB/query until it ran out of memory ~70 queries into the eval.
  Padding inputs to multiples of 128 tokens keeps memory flat with identical scores.
- **LLM prompt cache inflating latency**: an early answer-eval draft showed "full" with
  a 0.8 s first token because Ollama reused prompts from an identical earlier regime.
- **Verifier misattributed citations**: "…closed. [source 1] Next sentence" attached the
  citation to the next sentence.

## Not yet measured

- Escalations with a live Claude key (quality and real cost).
- The contextual-retrieval index (ingest takes 2+ hours on a local model).
- Cache-hit latency and hit rate on real traffic.
