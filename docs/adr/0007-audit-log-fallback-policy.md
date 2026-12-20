# ADR-0007: Audit log write failures do not block user responses

**Status:** accepted
**Date:** 2026-04-20

## Context

Every query must produce an audit record (NYDFS Part 500 § 500.06).
If the audit writer (S3 Object Lock, or the WORM sidecar) is
unavailable, we have two bad options:

A. Block the user response until the audit record is safely persisted.
B. Return the user response and queue the audit record for retry.

Option A is maximally conservative on compliance but kills availability
on any audit-infrastructure incident. Option B is maximally conservative
on availability but risks a missing audit record.

## Decision

Choose **Option B**, with mitigations:

1. Failed audit writes are persisted to a local disk queue on the pod
   (a sidecar container fsyncs per write).
2. A separate retry loop flushes the queue to the primary audit sink
   (S3 Object Lock) as soon as it is reachable.
3. `aegisrag_audit_writes_total{outcome="failure"}` emits a high-severity
   alert on any non-zero rate.
4. The incident response runbook treats sustained audit failure as P1.

## Consequences

+ User-visible availability is not coupled to audit infrastructure.
+ No audit records are lost in steady state; they are delayed at worst.
- There is a window (retry queue drain time) during which audit records
  are on pod-local storage, not in WORM storage. Documented and alerted.
- Requires a sidecar and disk allocation on every API pod.

## Alternatives considered

- **Option A**: compliance-pure, availability-poor. Rejected; a down
  audit pipeline should not be a customer-facing incident.
- **In-memory queue with async flush**: rejected; a pod restart would
  lose records. The local-disk queue is required.

## References

- 23 NYCRR Part 500 § 500.06 (audit trail retention ≥ 5 years).
- Internal postmortem PM-2026-03-14 (earlier synthetic failure drill).
