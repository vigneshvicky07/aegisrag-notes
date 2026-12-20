# Eval report: v0.1-as-reported

- Items: 52 (52 with gold labels)
- Golden set: `eval/golden_set.jsonl`
- Depth: top-1 · runs per query: 3 (latency = median)
- Overrides: `{"rerank_pool": 32, "enable_rerank_skip": false}`
- Rerank skipped (dense/BM25 top-1 agreement): 0% of queries

| Metric | mean | p50 | p95 |
|---|---|---|---|
| Recall@1 | 0.779 | 1.000 | 1.000 |
| Recall@5 | 0.779 | 1.000 | 1.000 |
| Recall@20 | 0.779 | 1.000 | 1.000 |
| MRR | 0.788 | 1.000 | 1.000 |
| nDCG@10 | 0.766 | 1.000 | 1.000 |
| Latency (s) | 0.892 | 0.895 | 1.217 |

## Per-query results

| # | Query | R@1 | R@5 | MRR | nDCG@10 | skip | latency |
|---|---|---|---|---|---|---|---|
| 1 | Explain the TCP three-way handshake. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.80s |
| 2 | How does TCP terminate a connection? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.61s |
| 3 | Describe TCP slow start and congestion avoidance. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.91s |
| 4 | What is the AIMD algorithm? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.81s |
| 5 | How does the sliding window protocol work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.73s |
| 6 | Compare stop-and-wait with sliding window protocols. | 1.00 | 1.00 | 1.00 | 0.61 |  | 0.87s |
| 7 | What is selective repeat ARQ? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.02s |
| 8 | How does Go-Back-N work? | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.73s |
| 9 | Explain the difference between TCP and UDP. | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.67s |
| 10 | What is the Nagle algorithm? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.05s |
| 11 | Describe the Karn algorithm for RTT estimation. | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.97s |
| 12 | What is silly window syndrome? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.96s |
| 13 | Explain the Dijkstra shortest path algorithm for routing. | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.95s |
| 14 | How does distance vector routing work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.02s |
| 15 | What is the count-to-infinity problem? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.91s |
| 16 | Describe the link state routing protocol. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.04s |
| 17 | What is OSPF? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.82s |
| 18 | Explain hierarchical routing. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.98s |
| 19 | What is CIDR notation? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.93s |
| 20 | How does Network Address Translation work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.67s |
| 21 | Describe the IPv4 header format. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.94s |
| 22 | What are the differences between IPv4 and IPv6? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.70s |
| 23 | How does ARP resolve IP addresses to MAC addresses? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.76s |
| 24 | Explain the DHCP protocol. | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.82s |
| 25 | What is ICMP used for? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.92s |
| 26 | Describe the CSMA/CD protocol used in Ethernet. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.79s |
| 27 | How does CSMA/CA differ from CSMA/CD? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.75s |
| 28 | What is the Ethernet frame format? | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.66s |
| 29 | Explain the ALOHA protocol. | 0.00 | 0.00 | 0.00 | 0.00 |  | 1.06s |
| 30 | What is slotted ALOHA? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.92s |
| 31 | How does a switch differ from a hub? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.64s |
| 32 | What is the spanning tree protocol? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.83s |
| 33 | Describe VLAN tagging. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.71s |
| 34 | Explain cyclic redundancy check for error detection. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.83s |
| 35 | How does Hamming code detect and correct errors? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.65s |
| 36 | What is the Nyquist theorem? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.75s |
| 37 | State Shannon's channel capacity theorem. | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.87s |
| 38 | Describe frequency division multiplexing. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.94s |
| 39 | What is time division multiplexing? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.99s |
| 40 | How do fiber optic cables transmit data? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.94s |
| 41 | What is the difference between single-mode and multi-mode fiber? | 0.50 | 0.50 | 1.00 | 0.61 |  | 0.83s |
| 42 | How does DNS resolve domain names? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.26s |
| 43 | What is a DNS recursive resolver? | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.85s |
| 44 | Describe the HTTP request-response cycle. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.89s |
| 45 | What are HTTP persistent connections? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.90s |
| 46 | Explain how SMTP transfers email. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.02s |
| 47 | What is the purpose of TLS? | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.73s |
| 48 | Describe public key cryptography. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.18s |
| 49 | What is a digital certificate? | 0.00 | 0.00 | 0.00 | 0.00 |  | 1.27s |
| 50 | Explain Diffie-Hellman key exchange. | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.13s |
| 51 | What is the OSI reference model? | 1.00 | 1.00 | 1.00 | 1.00 |  | 1.39s |
| 52 | Compare the OSI model to the TCP/IP model. | 1.00 | 1.00 | 1.00 | 0.61 |  | 1.02s |
