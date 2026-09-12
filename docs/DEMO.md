# Demo runbook

## Local demo

```bash
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install -e ".[dev]"
python scripts/generate_sample_data.py
finops validate
finops demo
finops closed-loop-demo
finops financial-close-demo
pytest
finops serve
```

Open `http://127.0.0.1:8000/` for the HTML dashboard and
`http://127.0.0.1:8000/docs` for the interactive API.

`finops demo` builds the accounting/BI exports. `finops closed-loop-demo` runs that pipeline
and then the decision loop (recommendation → policy → approval record → dry-run → savings).
`finops financial-close-demo` runs the same billing pipeline, then books a Decimal journal,
SoD-approves it, reconciles, closes period `2026-06`, and writes control audit exports.

## Five-minute walkthrough

1. Show `config/allocation_rules.csv`: accounting ownership is externalized from code.
2. Show `config/recommendation_policy.json`: thresholds are configuration, not magic numbers.
3. Run `finops demo`: point out source/allocated row counts and cost reconciliation.
4. Run `finops closed-loop-demo`: show policy `REQUIRE_APPROVAL`, dry-run mode, and realization.
5. Open `showback_summary.csv` and `recommendations.csv`.
6. Open `_manifest.json` and `audit_events.csv`: hashes plus correlation ID `demo-2026-001`.
7. Open Swagger: existing cost endpoints plus `/recommendations`, `/audit/{correlation_id}`,
   `/analytics/savings-realization`.
8. Run tests, including recommendation, policy, remediation, and savings cases.

## Expected results — accounting pipeline

With the committed generator seed:

| Metric | Expected |
|---|---:|
| Source rows | 1,448 |
| Allocated rows | 1,810 |
| Effective cost | $56,473.48 |
| Allocation coverage | 100.0% |
| Flagged anomalies | 1 |
| Planted spike | Amazon EC2, 2026-05-17 |

## Expected results — closed-loop demo

```text
Closed-loop FinOps Demo

Billing records:             1,448
Allocation coverage:         100.0%
Anomalies detected:          1
Recommendations generated:   1
Policy decision:             REQUIRE_APPROVAL
Recommendation approved:     yes
Remediation mode:             dry-run
Estimated monthly savings:   $420.50
Verified monthly savings:    $386.20
Savings realization:         91.84%
```

Correlation ID: `demo-2026-001`. Audit event count is the number actually written (more than
the illustrative “9” if start/forecast events are included). Remediation is **simulated**.

Canonical resource `i-demo-001` is catalog-driven (not a live EC2 instance and not a billing
CSV resource id).

## Expected results — financial-close demo

```text
Financial Control + Continuous Close Demo

FinOps billing rows:         1,448
Allocation coverage:         100.0%
Period:                      2026-06 CLOSED
Cloud accrual journal:       je-cloud-001 POSTED
```

Correlation ID: `close-2026-001`. One Decimal cloud accrual (`420.50`) plus settlement;
pandas billing rows are not posted line-by-line. Tax output is labeled not legal/tax advice.

## Docker demo

```bash
docker compose up --build
```

The image generates fixtures, runs `finops demo`, `finops closed-loop-demo`, and
`finops financial-close-demo`, then serves the unauthenticated prototype API.

## Reset generated files

```bash
finops clean
finops demo
finops closed-loop-demo
```

`clean` only removes CSV and JSON files inside the selected export directory.
