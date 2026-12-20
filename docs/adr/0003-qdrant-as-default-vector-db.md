# ADR-0003: Qdrant as the default vector database

**Status:** accepted
**Date:** 2026-04-18

## Context

The choice of vector DB drives latency, storage cost, and operational
complexity at scale. The field is crowded: Qdrant, Weaviate, Milvus, pgvector,
OpenSearch k-NN, Pinecone, Vespa, Chroma, LanceDB. We need one that:

1. Is open-source under a permissive license (Apache-2.0 preferred).
2. Has strong HNSW implementation with sub-10 ms P99 at 1M vectors.
3. Supports payload filtering evaluated during graph traversal, not as
   a post-filter.
4. Supports int8 and binary quantization.
5. Has shard + replica support for 100M+ vectors.

## Decision

Default to **Qdrant**. Keep `VectorStore` as an interface so operators can
swap to OpenSearch k-NN, pgvector, or Weaviate without rewriting.

## Consequences

+ Apache-2.0, no copyleft, no vendor-only features.
+ In Qdrant's own benchmarks, P50 around 4 ms and P99 under 10 ms at 1M
  vectors for text-embedding-style payloads.
+ Filtered search avoids the post-filter-over-recall pathology common in
  naive HNSW implementations.
+ Quantization is first-class.
- Yet-another-storage-system to operate.
- Fewer managed-service options than OpenSearch or pgvector.

## Alternatives considered

- **OpenSearch k-NN**: already deployed for BM25; co-locating reduces ops
  surface. Rejected as default because its HNSW quality and filtering
  integration lag Qdrant for pure-vector workloads at scale. Supported.
- **pgvector**: beautifully simple for < 1M chunks. Not a fit for the
  100M target.
- **Pinecone**: closed-source, violates our license posture.
- **Milvus**: strong at scale, operationally heavier (etcd, RocksDB,
  component sprawl). Supported but not default.

## References

- Qdrant benchmarks: https://qdrant.tech/benchmarks/
- Malkov & Yashunin (2016), HNSW: https://arxiv.org/abs/1603.09320
