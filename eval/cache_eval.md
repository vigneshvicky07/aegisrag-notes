# Semantic cache safety eval

- 14 paraphrase pairs (should hit) · 16 meaning-flipping pairs (must not hit)
- False hit = the cache would serve a confidently wrong answer.

| Cosine threshold | Hit rate (no guard) | False-hit rate (no guard) | Hit rate (guard) | False-hit rate (guard) |
|---:|---:|---:|---:|---:|
| 0.85 | 100% | 94% | 86% | 0% |
| 0.90 | 93% | 38% | 86% | 0% |
| 0.93 | 86% | 25% | 79% | 0% |
| 0.95 | 64% | 19% | 64% | 0% |
| 0.97 | 50% | 0% | 50% | 0% |

## Pairs

| Kind | A | B | cosine | guard |
|---|---|---|---:|---|
| negation | Is flood damage covered under the homeowners policy? | Is flood damage not covered under the homeowners policy? | 0.967 | reject: negation |
| negation | Is water damage covered? | Is water damage excluded? | 0.854 | reject: negation |
| negation | Does the policy cover theft of jewelry? | Does the policy cover theft except jewelry? | 0.967 | reject: negation |
| number | Can I cancel my policy within 30 days? | Can I cancel my policy within 60 days? | 0.904 | reject: number |
| number | What is the deductible for a $500,000 dwelling limit? | What is the deductible for a $250,000 dwelling limit? | 0.886 | reject: number |
| entity | What does policy HO-3 cover? | What does policy HO-5 cover? | 0.872 | reject: number |
| entity | What is the copay for Plan A? | What is the copay for Plan B? | 0.855 | reject: entity |
| entity | What is the claim status for claim CLM-20931? | What is the claim status for claim CLM-20913? | 0.893 | reject: number |
| contrast | What is the maximum payout for dental work? | What is the minimum payout for dental work? | 0.877 | reject: contrast |
| contrast | What happens before the policy renewal date? | What happens after the policy renewal date? | 0.897 | reject: contrast |
| contrast | Is out-of-network care covered? | Is in-network care covered? | 0.861 | reject: contrast |
| date | Does coverage start in January? | Does coverage start in June? | 0.792 | reject: date |
| entity | Does TCP use a three-way handshake? | Does UDP use a three-way handshake? | 0.861 | reject: entity |
| contrast | What is the maximum segment size in TCP? | What is the minimum segment size in TCP? | 0.912 | reject: contrast |
| entity | Is IPv4 address space exhausted? | Is IPv6 address space exhausted? | 0.932 | reject: number |
| contrast | Does slow start increase the congestion window? | Does slow start decrease the congestion window? | 0.951 | reject: contrast |
| paraphrase | Is flood damage covered under the homeowners policy? | Does the homeowners policy cover flood damage? | 0.973 | pass |
| paraphrase | How do I file a claim for a car accident? | How can I file a claim after a car accident? | 0.941 | reject: contrast |
| paraphrase | What does policy HO-3 cover? | What is covered by policy HO-3? | 0.975 | pass |
| paraphrase | Can I cancel my policy within 30 days? | Am I able to cancel my policy within 30 days? | 0.990 | pass |
| paraphrase | What is the copay for Plan A? | What's the copay for Plan A? | 0.993 | pass |
| paraphrase | Explain the TCP three-way handshake. | Can you explain the TCP three-way handshake? | 0.970 | pass |
| paraphrase | How does TCP terminate a connection? | How does TCP close a connection? | 0.933 | pass |
| paraphrase | What is the Nagle algorithm? | what is nagle's algorithm | 0.977 | pass |
| paraphrase | Explain the difference between TCP and UDP. | What is the difference between TCP and UDP? | 0.964 | pass |
| paraphrase | How does DNS resolve domain names? | How are domain names resolved by DNS? | 0.970 | pass |
| paraphrase | What is CIDR notation? | what is cidr notation | 0.997 | pass |
| paraphrase | How does Network Address Translation work? | How does NAT (Network Address Translation) work? | 0.895 | reject: entity |
| paraphrase | Describe the IPv4 header format. | What is the format of the IPv4 header? | 0.929 | pass |
| paraphrase | What is silly window syndrome? | Explain silly window syndrome. | 0.947 | pass |
