# FinOps Decision and Control Platform — Public Portfolio

> **Public showcase only.** The full implementation lives in a **private** repository.
> This page describes what the system does, what is intentionally *not* claimed, and how
> to request a walkthrough.

**Private source:** [Kozphy/finops-cloud-cost-platform](https://github.com/Kozphy/finops-cloud-cost-platform) (access by invitation)  
**License:** Proprietary — All Rights Reserved. Viewing this public page does **not** grant rights to copy or reuse the private software.

---

## What it is

A portfolio prototype at the intersection of **FinOps**, **financial control / continuous close**,
**Python data engineering**, and **governed decision systems**.

It turns **synthetic** AWS and Azure billing into:

1. Allocation-aware showback / chargeback (FOCUS-aligned normalize)
2. Budget, forecast, unit economics, and anomaly signals
3. Policy-gated recommendations (`ALLOW` / `REQUIRE_APPROVAL` / `BLOCK`)
4. Dry-run remediation + savings verification (realization rate)
5. Decimal GL accrual, SoD approval, period close blockers, hash-chained audit
6. Multi-page read-only dashboard (Overview · FinOps · Close · Journals · Audit · Limits)
7. Governed multi-agent orchestration (evidence → specialists → policy → human boundary)

## Honesty (read this first)

| Claim | Status |
|---|---|
| Production SaaS / live customer data | **No** — synthetic billing |
| Live cloud mutation | **No** — dry-run remediation by default |
| Authenticated multi-tenant API | **No** — unauthenticated prototype; demo `X-Actor` ≠ SSO |
| AI posts journals / closes periods | **No** — advisory only |
| Full FOCUS conformance certificate | **No** — scoped FOCUS-aligned subset |
| Legal / tax advice | **No** — tax path is labeled stub |

Transparency is part of the product story: a controller should see what is demo vs control-grade.

## Recruiter five-minute story

With private access + local env, a reviewer can run:

```text
finops demo
finops closed-loop-demo
finops financial-close-demo
pytest
finops serve   → http://127.0.0.1:8000/
```

Deterministic demo highlights (synthetic):

| Loop | Signal |
|---|---|
| Billing / allocation | ~1,448 source rows → ~1,810 allocated; coverage 100% in demo |
| Closed-loop | Policy `REQUIRE_APPROVAL`; dry-run; est. $420.50 → verified $386.20 (~91.8% realization) |
| Continuous close | Period `2026-06` CLOSED; journal `je-cloud-001` POSTED; Decimal amount from config |

Correlation IDs: `demo-2026-001` (FinOps) · `close-2026-001` (control).

## Architecture (public view)

```text
Synthetic AWS/Azure CSVs
        │
        ▼
  FOCUS-aligned normalize → allocation → analytics signals
        │
        ├─► recommendations → policy gate → approval artifact → dry-run → verify savings
        │
        └─► Decimal journal / SoD / recon / exceptions → statements → period close
                    │
                    ▼
              audit events + SHA-256 control chain
                    │
                    ▼
         HTML /app/* dashboard + /dashboard/summary JSON
```

Governed agents (registry-driven) optimize for **decision quality and bounded autonomy**, not agent count:
required evidence, confidence thresholds, retries, stop/escalate, human approval for consequential actions.

## Why two repositories?

| Repo | Visibility | Contents |
|---|---|---|
| `finops-cloud-cost-platform` | **Private** | Full source, tests, configs, CI, demos |
| `finops-cloud-cost-platform-public` | **Public** | This portfolio narrative + high-level docs |

Private protects proprietary IP. Public lets LinkedIn / recruiters see the story without an open clone of the implementation.

## Request access / walkthrough

If you are hiring for FinOps engineering, cloud cost governance, FP&A systems, or control-minded platform roles:

1. Message the [repository owner](https://github.com/Kozphy) on GitHub or LinkedIn
2. Request **read-only** access to the private repo **or** a live screen-share demo
3. Expect a five-minute path: CLI demos → dashboard → honesty matrix → one control story (e.g. AI cannot post)

Do **not** treat a public star/fork as a license to reuse the private code.

## Docs in this public repo

- [Architecture overview](docs/ARCHITECTURE.md)
- [Demo narrative](docs/DEMO.md)
- [Agentic finance (governed decisions)](docs/AGENTIC_FINANCE.md)
- [UX architecture](docs/ux-architecture.md)
- [UX specification](docs/ux-spec.md)
- [Control architecture](docs/control-architecture.md)
- [AI governance](docs/ai-governance.md)

## Contact

Licensing, walkthroughs, and private access: contact the copyright holder (see [LICENSE](LICENSE)).
