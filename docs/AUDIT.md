# Audit

Every major closed-loop transition writes an audit event with:

```text
event_id
event_type
entity_type
entity_id
actor
timestamp
correlation_id
payload
```

## Event types used in the demo

| Event | When |
|---|---|
| `billing.ingested` | Pipeline loaded source rows |
| `allocation.completed` | Allocation + coverage recorded |
| `anomaly.detected` | Anomaly fact file is non-empty |
| `forecast.generated` | Forecast export present |
| `recommendation.created` | Engine emitted the canonical rec |
| `policy.evaluated` | Policy gate result |
| `recommendation.approved` | Human or policy-allow approval recorded |
| `recommendation.rejected` | Policy block or explicit reject |
| `remediation.planned` | Dry-run plan created |
| `remediation.started` | Execute begins |
| `remediation.completed` | Simulated success |
| `remediation.failed` | Simulated or recorded failure |
| `savings.verified` | Observation-based verification |
| `rollback.executed` | Dry-run rollback helper |

The closed-loop demo uses correlation ID **`demo-2026-001`** for finding → recommendation →
policy → approval → remediation → verification.

File exports: `data/processed/audit_events.csv`. PostgreSQL: `finops.audit_events` (append-only)
via `append_audit_event()`.

## Lineage / hash manifest

The existing `_manifest.json` SHA-256 lineage is preserved. After a closed-loop run the
manifest also records closed-loop control names and `closed_loop_correlation_id`.

Hashing detects change. It does not prove WORM storage or independent evidence retention.

## Structured logs

`finops_platform.observability.log_event` emits JSON fields including `run_id`,
`correlation_id`, `recommendation_id`, and `remediation_id` where known.
