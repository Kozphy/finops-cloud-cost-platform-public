# Option D — Full prototype UX architecture

> Honesty: this is a **portfolio prototype** multi-page dashboard, not a production
> control plane. The API remains unauthenticated.

## Goal

Serve a **routed HTML app shell** from FastAPI (Overview, FinOps, Close, Journals,
Audit, Limits), hydrate **React islands** for savings and close readiness, and keep
mutating `/api/v1` out of the UI.

```text
Browser
  ├─ GET / · /app/*         HTML app shell (Jinja2) + CSS
  ├─ GET /dashboard/summary JSON DTO from demo exports
  └─ GET /ui/static/*       CSS + widgets.js (Vite IIFE or stand-in)
        ↓
FastAPI (create_app → register_dashboard)
        ↓
data/processed/*.json     (file demo; no SSO)
```

## Screens (built)

| Route | Purpose |
|---|---|
| `/`, `/app/overview` | KPIs for both loops + runbook empty states |
| `/app/finops` | Decision flow + savings island |
| `/app/close` | Checklist + close island |
| `/app/journals` | Read-only JE + lines |
| `/app/audit` | FinOps correlation + control hash-chain table |
| `/app/limits` | Honesty copy |

## Design rules

| Rule | Why |
|---|---|
| HTML works without JavaScript for titles, honesty banner, and empty states | Recruiter can still read the story if the widget bundle fails |
| React only mounts `#widget-savings` and `#widget-close` | Islands, not an SPA takeover |
| Dashboard JSON does **not** use `X-Actor` | Avoid implying demo RBAC is identity |
| Copy always says prototype / synthetic / not production-safe | Honesty matrix |
| AI cannot post; tax is not advice | Control-plane invariants |
| Journals are read-only | No maker-checker from header spoofing |

## Runtime vs future product

| Now (prototype) | Later (productization) |
|---|---|
| Multi-page HTML under `/app/*` | Same IA behind SSO |
| File exports + in-memory control store | Postgres-backed `/api/v1` + real identity |
| Vite IIFE / committed stand-in | Separate UI service, hashed assets, CSP |
| Unauthenticated | OIDC, tenant isolation, CSRF |

## Repository structure

```text
web/                                  # Vite + React source (dev/build)
src/finops_platform/web/
  dashboard.py                        # routes + DTO
  templates/base.html + screen templates
  static/dashboard.css
  static/widgets.js
docs/ux-architecture.md
docs/ux-spec.md
docs/ux-readme.md
```

## Related docs

- [UX spec](ux-spec.md)
- [UX runbook](ux-readme.md)
- [API](api.md)
