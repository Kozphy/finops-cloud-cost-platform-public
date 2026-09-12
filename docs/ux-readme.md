# Hybrid UX — how to run the full prototype UI

This is the README-oriented runbook for the multi-page dashboard. It is **not** a production application.

## Run the demo

```bash
python -m pip install -e ".[dev]"
python scripts/generate_sample_data.py
finops demo
finops closed-loop-demo
finops financial-close-demo
finops serve
```

Open:

| URL | What you get |
|---|---|
| http://127.0.0.1:8000/ | Overview KPIs |
| http://127.0.0.1:8000/app/finops | Closed-loop flow + savings island |
| http://127.0.0.1:8000/app/close | Checklist + close island |
| http://127.0.0.1:8000/app/journals | Journal lines (read-only) |
| http://127.0.0.1:8000/app/audit | Hash-chain sample |
| http://127.0.0.1:8000/app/limits | Honesty limits |
| http://127.0.0.1:8000/docs | Swagger (API) |
| http://127.0.0.1:8000/dashboard/summary | JSON for the shell + islands |

Without the three demo commands, pages still load; KPIs and widgets show empty states.

## Rebuild React islands (optional)

Runtime serve uses the committed file `src/finops_platform/web/static/widgets.js`. To regenerate it:

```bash
cd web
npm install
npm run build
```

Node is not required to run `finops serve`.

## Productization map

| Spec screen | Prototype | Smallest production step |
|---|---|---|
| Overview | `/app/overview` | SSO in front of FastAPI; still read-only |
| FinOps loop | `/app/finops` | Persist closed-loop in Postgres; keep dry-run default |
| Close | `/app/close` | Persist `ControlStore`; real identity for SoD |
| Journals | `/app/journals` | Maker-checker actions, not header spoofing |
| Audit | `/app/audit` | WORM / SIEM; keep hash chain as evidence format |
| Limits | `/app/limits` + banner | Same banner until authn/z ships |

Do not treat more pages as a substitute for identity, secrets, and tenant isolation.

See [ux-architecture.md](ux-architecture.md) and [ux-spec.md](ux-spec.md).
