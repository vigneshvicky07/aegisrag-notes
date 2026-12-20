# Eval report: v0.1-config

- Items: 52 (52 with gold labels)
- Golden set: `eval/golden_set.jsonl`
- Depth: top-20 · runs per query: 3 (latency = median)
- Overrides: `{"rerank_pool": 32, "enable_rerank_skip": false}`
- Rerank skipped (dense/BM25 top-1 agreement): 0% of queries

| Metric | mean | p50 | p95 |
|---|---|---|---|
| Recall@1 | 0.779 | 1.000 | 1.000 |
| Recall@5 | 0.923 | 1.000 | 1.000 |
| Recall@20 | 0.942 | 1.000 | 1.000 |
| MRR | 0.842 | 1.000 | 1.000 |
| nDCG@10 | 0.850 | 1.000 | 1.000 |
| Latency (s) | 1.045 | 1.065 | 1.275 |

## Per-query results

| # | Query | R@1 | R@5 | MRR | nDCG@10 | skip | latency |
|---|---|---|---|---|---|---|---|
| 1 | Explain the TCP three-way handshake. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.90s |
| 2 | How does TCP terminate a connection? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.68s |
| 3 | Describe TCP slow start and congestion avoidance. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.14s |
| 4 | What is the AIMD algorithm? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.07s |
| 5 | How does the sliding window protocol work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.01s |
| 6 | Compare stop-and-wait with sliding window protocols. | 1.00 | 1.00 | 1.00 | 0.61 |  | 1.14s |
| 7 | What is selective repeat ARQ? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.28s |
| 8 | How does Go-Back-N work? | 0.00 | 1.00 | 0.50 | 0.63 |  | 1.00s |
| 9 | Explain the difference between TCP and UDP. | 0.00 | 1.00 | 0.50 | 0.63 |  | 0.87s |
| 10 | What is the Nagle algorithm? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.27s |
| 11 | Describe the Karn algorithm for RTT estimation. | 0.00 | 0.00 | 0.11 | 0.30 |  | 1.17s |
| 12 | What is silly window syndrome? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.21s |
| 13 | Explain the Dijkstra shortest path algorithm for routing. | 0.00 | 0.00 | 0.00 | 0.00 |  | 1.12s |
| 14 | How does distance vector routing work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.29s |
| 15 | What is the count-to-infinity problem? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.10s |
| 16 | Describe the link state routing protocol. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.23s |
| 17 | What is OSPF? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.20s |
| 18 | Explain hierarchical routing. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.24s |
| 19 | What is CIDR notation? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.11s |
| 20 | How does Network Address Translation work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.81s |
| 21 | Describe the IPv4 header format. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.09s |
| 22 | What are the differences between IPv4 and IPv6? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.93s |
| 23 | How does ARP resolve IP addresses to MAC addresses? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.98s |
| 24 | Explain the DHCP protocol. | 0.00 | 1.00 | 0.25 | 0.43 |  | 1.09s |
| 25 | What is ICMP used for? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.10s |
| 26 | Describe the CSMA/CD protocol used in Ethernet. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.10s |
| 27 | How does CSMA/CA differ from CSMA/CD? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.86s |
| 28 | What is the Ethernet frame format? | 0.00 | 1.00 | 0.33 | 0.50 |  | 0.85s |
| 29 | Explain the ALOHA protocol. | 0.00 | 1.00 | 0.33 | 0.50 |  | 1.19s |
| 30 | What is slotted ALOHA? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.25s |
| 31 | How does a switch differ from a hub? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.74s |
| 32 | What is the spanning tree protocol? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.24s |
| 33 | Describe VLAN tagging. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.80s |
| 34 | Explain cyclic redundancy check for error detection. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.98s |
| 35 | How does Hamming code detect and correct errors? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.81s |
| 36 | What is the Nyquist theorem? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.06s |
| 37 | State Shannon's channel capacity theorem. | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.98s |
| 38 | Describe frequency division multiplexing. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.97s |
| 39 | What is time division multiplexing? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.13s |
| 40 | How do fiber optic cables transmit data? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.01s |
| 41 | What is the difference between single-mode and multi-mode fiber? | 0.50 | 1.00 | 1.00 | 0.92 |  | 0.93s |
| 42 | How does DNS resolve domain names? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.34s |
| 43 | What is a DNS recursive resolver? | 0.00 | 1.00 | 0.25 | 0.43 |  | 1.01s |
| 44 | Describe the HTTP request-response cycle. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.02s |
| 45 | What are HTTP persistent connections? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.99s |
| 46 | Explain how SMTP transfers email. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.14s |
| 47 | What is the purpose of TLS? | 0.00 | 1.00 | 0.50 | 0.63 |  | 0.68s |
| 48 | Describe public key cryptography. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.15s |
| 49 | What is a digital certificate? | 0.00 | 0.00 | 0.00 | 0.00 |  | 1.08s |
| 50 | Explain Diffie-Hellman key exchange. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.01s |
| 51 | What is the OSI reference model? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.06s |
| 52 | Compare the OSI model to the TCP/IP model. | 1.00 | 1.00 | 1.00 | 0.61 |  | 0.95s |
