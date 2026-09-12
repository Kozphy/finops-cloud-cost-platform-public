# Combined architecture

This repository is a **portfolio prototype** for two adjacent loops that share evidence,
not a rewrite of FinOps into an ERP.

```text
Evidence → Deterministic Control → AI Recommendation → Policy Gate
        → Human Approval → Execution → Verification → Audit Evidence
```

```text
Cloud Billing (synthetic AWS/Azure CSVs)
        ↓
Normalization / FOCUS-aligned validation     ← existing
        ↓
Cost Allocation + coverage reconciliation    ← existing
        ↓
Detection + Forecast + Recommendations       ← existing
        ↓
FinOps policy / approval / dry-run / savings ← existing
        ↓
GL Mapping (JSON rules, Decimal amounts)
        ↓
Journal Engine (DRAFT → … → POSTED | REVERSED)
        ↓
Reconciliation + unified exceptions
        ↓
SoD human approval (AI cannot approve or post)
        ↓
Period close checklist + blockers
        ↓
Statements + AP/AR + tax support labels
        ↓
Hash-chained control audit
```

| Plane | Package | Persistence in the default demo |
|---|---|---|
| FinOps analytics | `finops_platform` (pipeline, recommendations, policy, remediation) | CSV/JSON under `data/processed/` |
| Financial control | `finops_platform.control` | In-memory `ControlStore`; same export directory |
| Operational schema | `sql/migrations/001`–`023` | PostgreSQL when you run `finops migrate` |

## Honesty labels

| Label | Meaning |
|---|---|
| Implemented and executable | Unit-tested; `finops demo`, `closed-loop-demo`, `financial-close-demo` |
| Implemented using synthetic data | Fixtures only |
| Dry-run simulation | Cloud remediation never mutates infrastructure |
| Schema/interface | SQL tables exist; the file demo does not require Postgres |
| Not legal/tax advice | Tax module is a calculation stub |
| Not production-safe | API is unauthenticated; `X-Actor` is not SSO |

## What must not regress

- `finops demo`: 1,448 source rows, $56,473.48 effective cost, 100% coverage, 1 anomaly.
- `finops closed-loop-demo`: $420.50 estimated / $386.20 verified, dry-run, correlation `demo-2026-001`.
- Recommendation `approve()` remains `proposed` → `accepted`.
- Posted accounting amounts are `Decimal`. Pandas `float` remains isolated to FinOps analytics.

See [target-architecture.md](target-architecture.md), [gap-analysis.md](gap-analysis.md),
and the FinOps-oriented [ARCHITECTURE.md](ARCHITECTURE.md).
