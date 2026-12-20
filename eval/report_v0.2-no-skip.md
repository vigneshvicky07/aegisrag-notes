# Eval report: v0.2-no-skip

- Items: 52 (52 with gold labels)
- Golden set: `eval/golden_set.jsonl`
- Depth: top-20 · runs per query: 3 (latency = median)
- Overrides: `{"enable_rerank_skip": false}`
- Rerank skipped (dense/BM25 top-1 agreement): 0% of queries

| Metric | mean | p50 | p95 |
|---|---|---|---|
| Recall@1 | 0.779 | 1.000 | 1.000 |
| Recall@5 | 0.904 | 1.000 | 1.000 |
| Recall@20 | 0.942 | 1.000 | 1.000 |
| MRR | 0.839 | 1.000 | 1.000 |
| nDCG@10 | 0.842 | 1.000 | 1.000 |
| Latency (s) | 0.547 | 0.546 | 0.673 |

## Per-query results

| # | Query | R@1 | R@5 | MRR | nDCG@10 | skip | latency |
|---|---|---|---|---|---|---|---|
| 1 | Explain the TCP three-way handshake. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.46s |
| 2 | How does TCP terminate a connection? | 0.00 | 1.00 | 0.33 | 0.50 |  | 0.44s |
| 3 | Describe TCP slow start and congestion avoidance. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.45s |
| 4 | What is the AIMD algorithm? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.59s |
| 5 | How does the sliding window protocol work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.55s |
| 6 | Compare stop-and-wait with sliding window protocols. | 1.00 | 1.00 | 1.00 | 0.61 |  | 0.47s |
| 7 | What is selective repeat ARQ? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.56s |
| 8 | How does Go-Back-N work? | 0.00 | 1.00 | 0.50 | 0.63 |  | 0.49s |
| 9 | Explain the difference between TCP and UDP. | 0.00 | 1.00 | 0.50 | 0.63 |  | 0.45s |
| 10 | What is the Nagle algorithm? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.64s |
| 11 | Describe the Karn algorithm for RTT estimation. | 0.00 | 0.00 | 0.09 | 0.00 |  | 0.47s |
| 12 | What is silly window syndrome? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.67s |
| 13 | Explain the Dijkstra shortest path algorithm for routing. | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.61s |
| 14 | How does distance vector routing work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.44s |
| 15 | What is the count-to-infinity problem? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.58s |
| 16 | Describe the link state routing protocol. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.68s |
| 17 | What is OSPF? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.55s |
| 18 | Explain hierarchical routing. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.47s |
| 19 | What is CIDR notation? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.62s |
| 20 | How does Network Address Translation work? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.46s |
| 21 | Describe the IPv4 header format. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.45s |
| 22 | What are the differences between IPv4 and IPv6? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.49s |
| 23 | How does ARP resolve IP addresses to MAC addresses? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.51s |
| 24 | Explain the DHCP protocol. | 0.00 | 1.00 | 0.33 | 0.50 |  | 0.53s |
| 25 | What is ICMP used for? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.46s |
| 26 | Describe the CSMA/CD protocol used in Ethernet. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.52s |
| 27 | How does CSMA/CA differ from CSMA/CD? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.52s |
| 28 | What is the Ethernet frame format? | 0.00 | 0.00 | 0.14 | 0.33 |  | 0.44s |
| 29 | Explain the ALOHA protocol. | 0.00 | 1.00 | 0.50 | 0.63 |  | 0.67s |
| 30 | What is slotted ALOHA? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.59s |
| 31 | How does a switch differ from a hub? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.44s |
| 32 | What is the spanning tree protocol? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.58s |
| 33 | Describe VLAN tagging. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.46s |
| 34 | Explain cyclic redundancy check for error detection. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.60s |
| 35 | How does Hamming code detect and correct errors? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.48s |
| 36 | What is the Nyquist theorem? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.65s |
| 37 | State Shannon's channel capacity theorem. | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.63s |
| 38 | Describe frequency division multiplexing. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.65s |
| 39 | What is time division multiplexing? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.58s |
| 40 | How do fiber optic cables transmit data? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.54s |
| 41 | What is the difference between single-mode and multi-mode fiber? | 0.50 | 1.00 | 1.00 | 0.92 |  | 0.54s |
| 42 | How does DNS resolve domain names? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.57s |
| 43 | What is a DNS recursive resolver? | 0.00 | 1.00 | 0.25 | 0.43 |  | 0.57s |
| 44 | Describe the HTTP request-response cycle. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.42s |
| 45 | What are HTTP persistent connections? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.57s |
| 46 | Explain how SMTP transfers email. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.66s |
| 47 | What is the purpose of TLS? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.47s |
| 48 | Describe public key cryptography. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.72s |
| 49 | What is a digital certificate? | 0.00 | 0.00 | 0.00 | 0.00 |  | 0.52s |
| 50 | Explain Diffie-Hellman key exchange. | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.69s |
| 51 | What is the OSI reference model? | 1.00 | 1.00 | 1.00 | 1.00 |  | 0.64s |
| 52 | Compare the OSI model to the TCP/IP model. | 1.00 | 1.00 | 1.00 | 0.61 |  | 0.65s |
