# UX specification — FinOps + continuous close

Prototype copy only. Not a shipped product UI. All figures below are the **synthetic demo** (`demo-2026-001`, `close-2026-001`).

## Users

| Persona | Job to be done | Prototype surface |
|---|---|---|
| FinOps analyst | See allocation, anomaly, recommendation, dry-run savings | `/app/finops` |
| Controller | See period close, TB equation, SoD, blockers | `/app/close`, `/app/journals` |
| Auditor / risk | Trace correlation IDs and hash chain | `/app/audit` |
| Recruiter / reviewer | Understand honesty limits in five minutes | Banner + `/app/limits` |

## Information architecture

| Built now | Still future |
|---|---|
| `/app/overview`, `/finops`, `/close`, `/journals`, `/audit`, `/limits` | Approvals / close transitions behind SSO |
| Read-only journal drill-down | Live recon workspace, reopen period with dual control |
| Two React islands | Richer charting library (optional) |

## Screens

### 1. Overview (`/`, `/app/overview`)

**Purpose:** Status of the two loops.

**Copy (H1):** Financial control + FinOps prototype  
**Copy (sub):** Synthetic billing. Decimal ledger. Dry-run remediation. Unauthenticated — not production-safe.

**KPIs**

| Label | Demo value | Empty state |
|---|---|---|
| Billing rows | 1,448 | Run `finops demo` |
| Allocation coverage | 100% | Run `finops demo` |
| Estimated monthly savings | $420.50 | Run `finops closed-loop-demo` |
| Period | 2026-06 CLOSED | Run `finops financial-close-demo` |

**Primary CTA:** Open API docs (`/docs`)  
**Secondary:** “How to generate data” → runbook

### 2. Closed-loop FinOps (`/app/finops`)

**Purpose:** Evidence → recommendation → policy → approval → dry-run → verification.

**Copy:** Policy required approval. Remediation did not change infrastructure.

**Flow (user)**

1. Land on `/app/finops`
2. Read decision flow steps and policy
3. See estimated vs verified savings (React island)

### 3. Continuous close (`/app/close`)

**Purpose:** One Decimal cloud accrual, SoD, recon, statements, period lock.

**Copy:** AI did not post this journal. Amount comes from config (`420.50`), not 1,448 pandas floats.

### 4. Journals (`/app/journals`)

**Purpose:** Read-only JE lines from the close export (maker ≠ checker visible).

### 5. Audit (`/app/audit`)

**Purpose:** Two logs, two correlation IDs + hash-chain sample table.

### 6. Limits (`/app/limits`)

**Copy block (verbatim for UI):**

- This API is unauthenticated and not production-safe.
- Billing data is synthetic. Remediation is dry-run.
- Tax output is not legal or tax advice.
- `X-Actor` is a demo header, not SSO.

## Interaction principles

- Prefer empty states that name the exact CLI command.
- Never hide `production_safe: false`.
- Mutating `/api/v1` stays out of this dashboard (read-only UX).
- Currency and posted amounts displayed as strings from JSON (Decimal-serialized), not JS floats computed in the browser when avoidable.

## Component map

| Element | Implementation |
|---|---|
| Honesty banner | HTML (sticky) |
| App nav | HTML rail |
| KPI tiles | Overview + `/dashboard/summary` |
| Savings bars | `#widget-savings` on FinOps |
| Close readiness | `#widget-close` on Close |
| Journal grid | `/app/journals` |

## Error copy

| Condition | Message |
|---|---|
| No exports | Exports not ready. Run `finops demo`, then the closed-loop and financial-close demos. |
| Widget failed | Interactive widget could not load. The HTML summary above is still valid. |
| 503 on JSON routes | Same as API: generate exports first. |
