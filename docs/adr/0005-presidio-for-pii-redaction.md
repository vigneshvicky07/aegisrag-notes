# ADR-0005: Microsoft Presidio for PII detection and redaction

**Status:** accepted
**Date:** 2026-04-19

## Context

Insurance corpora contain PII (SSNs, DOBs, driver's license numbers, policy
numbers tied to names), sometimes PHI, and PCI-adjacent data. We must
redact PII from context before sending it to an external LLM to limit
exposure (OWASP LLM02: Sensitive Information Disclosure).

## Decision

Use **Microsoft Presidio** (`presidio-analyzer` + `presidio-anonymizer`)
with our own entity allow-list and a custom recognizer for insurance
policy numbers. Wrap it in `aegisrag/pii.py` behind a `PIIProvider`
interface so it can be swapped (e.g., for a commercial DLP product in
regulated deployments).

PII redaction runs on **retrieved context** before prompt assembly. It
does not run on user input (would destroy legitimate queries containing
claim numbers).

## Consequences

+ Open-source, MIT-licensed, well-maintained by Microsoft.
+ Extensible with custom recognizers (we ship one for endorsement codes).
+ Entity counts (not values) are logged in the audit record, supporting
  compliance without creating a secondary PII store.
- Presidio has false positives (especially on policy numbers and legal
  citations). Custom recognizers mitigate but do not eliminate this.
- Adds ~15–30 ms to the context-assembly stage per query.

## Alternatives considered

- **Commercial DLP** (BigID, Nightfall, Symantec): better detection in
  some verticals, costs real money, not open-source.
- **Regex-only redaction**: cheap, but misses context-sensitive entities
  (PERSON, LOCATION).
- **No redaction, rely on LLM provider's processing agreement**:
  acceptable for some tenants; not a sane default for regulated
  industries.

## References

- Microsoft Presidio: https://microsoft.github.io/presidio/
- OWASP LLM Top 10 (2025): LLM02 Sensitive Information Disclosure.
