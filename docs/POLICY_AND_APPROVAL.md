# Policy and approval

## Policy gate

`src/finops_platform/policy/gate.py` sits between recommendation and approval.

```text
Recommendation
      ↓
Policy Evaluation
      ↓
ALLOW / REQUIRE_APPROVAL / BLOCK
```

| Policy | Decision | Config / evidence |
|---|---|---|
| Database idle-delete or stop/terminate | `BLOCK` | `database_services`, `is_database` |
| Risk score ≥ `high_risk_score_threshold` | `REQUIRE_APPROVAL` | dual SRE + owner intent |
| Production environment | `REQUIRE_APPROVAL` | `production_environments` |
| Monthly savings below `min_auto_remediate_monthly_savings_usd` | `BLOCK` | default $20 |
| Low-risk non-production | `ALLOW` | eligible for dry-run automation |
| Default | `REQUIRE_APPROVAL` | human control |

Each result records `policy_id`, `recommendation_id`, `decision`, `reason`, `risk_level`,
`evaluated_at`, and `correlation_id`. File demo writes `policy_evaluations.csv`. PostgreSQL
persists `finops.policy_evaluations` with uniqueness on `(policy_id, recommendation_id)`.

## Approval workflow

Existing transactional service: `RecommendationApprovalService`.

| Method | From | To | Notes |
|---|---|---|---|
| `approve()` | `proposed` | `accepted` | Original contract; concurrency tests depend on it |
| `reject()` | `proposed` | `rejected` | Negative path + audit `recommendation.rejected` |

Both methods:

- `SELECT … FOR UPDATE`
- validate status
- insert `finops.approvals`
- optimistic `row_version` update
- append audit event
- run in one transaction

The file-based closed-loop demo records human approval after `REQUIRE_APPROVAL` and sets
status `approved` so the dry-run adapter can plan. That path does **not** require PostgreSQL.

Allowed transitions for the broader lifecycle live in `finops_platform.workflow.lifecycle`
(`proposed` → `policy_checked` → `pending_approval` → `approved` / `accepted` → `executing` →
`implemented` → `verified`, plus reject/fail/rollback terminals).

Invalid transitions raise `InvalidStateError`. Duplicate approval of an already-accepted
recommendation is rejected. Concurrent approvers: one commit wins; the loser sees
`InvalidStateError`.

## Authentication note

There is no identity provider. Demo actors are strings in `config/closed_loop_demo.json`.
The read-only API does not mutate approvals. Unauthenticated mutation APIs are intentionally
absent.
