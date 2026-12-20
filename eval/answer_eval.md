# Answer eval: regime comparison

- 52 answerable golden queries + 10 unanswerable · cache bypassed (semantic cache and LLM prompt cache) · 1 pass per regime, regimes interleaved per query
- Local model: `ollama/qwen2.5:3b` · escalation: `anthropic/claude-haiku-4-5-20251001` (no API key: escalations served locally and priced as projected)

| Metric | v0.1 | +latency | +cascade | full |
|---|---:|---:|---:|---:|
| Context recall (gold passage reached the LLM) | 77.9% | 79.8% | 83.7% | 83.7% |
| Faithfulness (claims supported by retrieved context) | 86.4% | 82.1% | 88.4% | 87.4% |
| Answers that cite sources inline | 7.8% | 82.4% | 76.0% | 76.0% |
| Citation precision (citing answers only) | 50.0% | 76.2% | 73.7% | 73.7% |
| Answers flagged ungrounded | 11.8% | 15.7% | 10.0% | 12.0% |
| Abstains on unanswerable questions | 40.0% | 10.0% | 80.0% | 80.0% |
| False abstentions on answerable questions | 1.9% | 1.9% | 3.8% | 3.8% |
| TTFT p50 | 3.99s | 3.31s | 4.22s | 4.30s |
| TTFT p95 | 5.83s | 4.67s | 6.75s | 6.73s |
| Time to full answer p50 | 4.88s | 4.28s | 5.68s | 5.59s |
| Time to full answer p95 | 7.14s | 5.95s | 9.33s | 8.34s |
| Context chunks per query | 1.000 | 1.000 | 1.516 | 1.516 |
| Prompt tokens per query | 1385 | 1366 | 2016 | 2016 |
| Output tokens per query | 85 | 84 | 83 | 85 |
| Measured cost / query | $0.00000 | $0.00000 | $0.00000 | $0.00000 |
| Projected cost / query with escalation live | $0.00000 | $0.00000 | $0.00101 | $0.00129 |
| Same tokens, all on escalation model | $0.00181 | $0.00179 | $0.00243 | $0.00244 |
| Served by local model | 100.0% | 100.0% | 85.5% | 85.5% |
| Escalated (or would escalate) | 0.0% | 0.0% | 11.3% | 22.6% |
| Abstained without an LLM call | 0.0% | 0.0% | 14.5% | 14.5% |
| Cross-encoder skipped | 0.0% | 16.1% | 16.1% | 16.1% |
