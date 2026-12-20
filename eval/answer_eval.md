# Answer eval: regime comparison

- 52 answerable golden queries + 10 unanswerable · cache bypassed (semantic cache and LLM prompt cache) · 1 pass per regime, regimes interleaved per query
- Local model: `ollama/qwen2.5:3b` · escalation: `anthropic/claude-haiku-4-5-20251001` (no API key: escalations served locally and priced as projected)

| Metric | v0.1 | +latency | +cascade | full |
|---|---:|---:|---:|---:|
| Context recall (gold passage reached the LLM) | 77.9% | 79.8% | 83.7% | 83.7% |
| Faithfulness (claims supported by retrieved context) | 83.4% | 81.5% | 87.3% | 87.0% |
| Answers that cite sources inline | 9.8% | 84.3% | 74.0% | 70.0% |
| Citation precision (citing answers only) | 40.0% | 76.7% | 70.3% | 74.3% |
| Answers flagged ungrounded | 15.7% | 15.7% | 12.0% | 12.0% |
| Abstains on unanswerable questions | 30.0% | 30.0% | 80.0% | 80.0% |
| False abstentions on answerable questions | 1.9% | 1.9% | 3.8% | 3.8% |
| TTFT p50 | 4.14s | 3.35s | 4.34s | 4.20s |
| TTFT p95 | 5.38s | 4.10s | 6.66s | 6.62s |
| Time to full answer p50 | 5.13s | 4.39s | 5.68s | 5.44s |
| Time to full answer p95 | 7.41s | 6.41s | 9.27s | 7.98s |
| Context chunks per query | 1.000 | 1.000 | 1.516 | 1.516 |
| Prompt tokens per query | 1385 | 1366 | 2016 | 2016 |
| Output tokens per query | 84 | 85 | 83 | 83 |
| Measured cost / query | $0.00000 | $0.00000 | $0.00000 | $0.00000 |
| Projected cost / query with escalation live | $0.00000 | $0.00000 | $0.00023 | $0.00051 |
| Same tokens, all on escalation model | $0.00180 | $0.00179 | $0.00243 | $0.00243 |
| Served by local model | 100.0% | 100.0% | 85.5% | 85.5% |
| Escalated (or would escalate) | 0.0% | 0.0% | 11.3% | 22.6% |
| Abstained without an LLM call | 0.0% | 0.0% | 14.5% | 14.5% |
| Cross-encoder skipped | 0.0% | 16.1% | 16.1% | 16.1% |
