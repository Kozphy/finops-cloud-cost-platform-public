# Architecture and control design

## Design goal

Build a **closed-loop FinOps decision and control platform** that is still small enough to
reproduce locally: normalize billing, allocate with reconciliation, detect and forecast,
recommend, apply policy, record approval, simulate remediation, verify savings, and keep
audit evidence.

The prototype favors inspectable functions, configuration-driven thresholds, and CSV/JSON
exports over infrastructure that would make a portfolio demo harder to run.

This is a **portfolio prototype**, not a production control plane.

Financial-control / continuous-close design lives in
[docs/control-architecture.md](control-architecture.md). The executable path is
`finops financial-close-demo` plus `/api/v1`.

## Honesty labels

| Label | Meaning |
|---|---|
| Implemented and executable | Runs in `finops demo` / `finops closed-loop-demo` and tests |
| Implemented using synthetic data | Deterministic fixtures, not live cloud billing |
| Implemented as dry-run simulation | Produces execution evidence; does not change infrastructure |
| Schema/interface only | PostgreSQL tables or adapter stubs without live provider calls |
| Future production extension | Documented gap, not claimed as shipped |

## Closed-loop architecture

```text
Cloud Billing
    ↓
Normalization
    ↓
Allocation
    ↓
Reconciliation
    ↓
Detection + Forecast
    ↓
Recommendation
    ↓
Policy Gate
    ↓
Approval
    ↓
Dry-run Remediation
    ↓
Savings Verification
    ↓
Audit
    ↓
Learning Loop
```

The default path is file-based so anyone can reproduce it without PostgreSQL or cloud
credentials. Optional migrations persist the same lifecycle in PostgreSQL.

## Component boundaries

| Component | Responsibility | Failure behavior | Honesty |
|---|---|---|---|
| `focus.py` | Map provider samples into common terminology | Rejects invalid contract rows | Executable + synthetic |
| `allocation.py` | Direct rules and weighted shared costs | Rejects weights ≠ 1.0 or broken reconciliation | Executable + synthetic |
| `analytics.py` | Budget, forecast, unit economics, anomalies | Rejects nonpositive unit drivers | Executable + synthetic |
| `recommendations/` | Interpretable recommendation engine | Emits no rec when signals are healthy | Executable + synthetic |
| `policy/gate.py` | Allow / require approval / block | Always records a reason | Executable |
| `db/services/approval.py` | Transactional approve/reject | Invalid state and optimistic lock errors | Executable against Postgres |
| `remediation/` | Adapter contract; default dry-run | Provider stubs refuse to execute | Dry-run default; stubs only |
| `savings/verification.py` | Baseline vs post-remediation savings | Insufficient window / no savings statuses | Executable + synthetic |
| `learning/outcomes.py` | Offline outcome summaries | No online model | Executable |
| `api.py` | Read-only export façade | `503` until exports exist | Unauthenticated, not production-safe |
| `lineage.py` | Hash inputs/config/outputs | Content-addressed run ID | Executable |

## Accounting control flow

```mermaid
sequenceDiagram
    participant Source as Provider samples
    participant ETL as Normalizer
    participant Rules as Allocation rules
    participant Control as Reconciliation
    participant Detect as Detection and forecast
    participant Rec as Recommendation engine
    participant Policy as Policy gate
    participant Human as Approval record
    participant Action as Dry-run adapter
    participant Verify as Savings verification
    participant Audit as Manifest and audit events
    Source->>ETL: AWS + Azure rows
    ETL->>Rules: Validated FOCUS-aligned rows
    Rules->>Control: Allocated rows
    alt totals agree
        Control->>Detect: Budget, forecast, anomalies
        Detect->>Rec: Findings, catalog, ownership
        Rec->>Policy: Structured recommendation
        Policy->>Human: ALLOW / REQUIRE_APPROVAL / BLOCK
        Human->>Action: Approved recommendation only
        Action->>Verify: Simulated execution evidence
        Verify->>Audit: Realization + correlation ID
    else difference exceeds tolerance
        Control-->>Source: Stop pipeline with error
    end
```

The three reconciled bases remain:

- `BilledCost`: invoice-oriented amount in this demo.
- `EffectiveCost`: amortized/discount-aware amount used for operational reporting.
- `ListCost`: comparison amount before the sample discounts.

## Allocation hierarchy

Rules are evaluated by ascending `priority`:

1. direct tag attribution (`cost_center`),
2. sub-account fallback,
3. explicit `UNALLOCATED` exception queue.

Configured shared services are split after identification. Each service's weights must total
exactly 1.0.

## Decision loop controls

- Recommendation thresholds live in `config/recommendation_policy.json`.
- Policy evaluation is mandatory before approval.
- Remediation planning requires `approved` or `accepted` status.
- Default adapter is `DryRunRemediationAdapter`. AWS/Azure/Kubernetes adapters raise
  `InvalidStateError` and are not invoked by the demo.
- One correlation ID (`demo-2026-001` in the closed-loop demo) spans finding → recommendation →
  policy → approval → remediation → verification.
- Structured logs include `run_id`, `correlation_id`, `recommendation_id`, and `remediation_id`.

## Determinism and lineage

- The generator uses a fixed seed.
- Recommendation timestamps in the demo are frozen (`utc_now()`).
- `run_id` is derived from input and configuration hashes, not the wall clock.
- Output hashes support change detection.

This provides audit evidence, not cryptographic immutability of an external system of record.

## Future production metrics (not deployed)

Useful counters if this were operated as a service:

- `recommendations_generated_total`
- `recommendations_approved_total`
- `remediations_failed_total`
- `verified_savings_total`
- `allocation_reconciliation_failures_total`

Prometheus is **not** installed in this repository.

## Security and production gap

The API reads local synthetic outputs and has no authentication. It must not be exposed as a
real multi-tenant service. A production version needs SSO, RBAC, tenant isolation, secrets
management, encrypted storage, private networking, rate limits, durable audit storage, and a
documented retention policy.

Provider remediation adapters would need least-privilege identities, change tickets, blast-radius
limits, and a break-glass rollback path. Those are future extensions, not current capabilities.

## Optional PostgreSQL path

Versioned migrations in `sql/migrations/` (001–023) persist operational tables including
policy evaluations, remediation plans/executions, savings verification fields, and recommendation
outcomes. See [database schema design](database/schema-design.md) and
[transaction model](database/transaction-model.md).

`sql/postgres_schema.sql` remains the optional BI star-schema target and is separate from the
operational `finops` schema.
