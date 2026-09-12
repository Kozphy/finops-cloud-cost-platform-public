# Agentic Finance Decision Intelligence

This upgrade turns the repository from a linear FinOps workflow into a **governed multi-agent decision system** without pretending that dozens of LLMs are automatically useful.

The core design principle is:

```text
Evidence -> Specialist Agents -> Evaluators -> Policy Gate -> Human Boundary
         -> Dry-run / Approved Action -> Verification -> Audit -> Learning Loop
```

## Why this is different from a "50 agents" demo

The portfolio does not optimize for agent count. It optimizes for **decision quality, bounded autonomy, reproducibility, and evidence**.

Every specialist has:

- a named business domain;
- required evidence;
- a confidence threshold;
- a finite retry budget;
- a stopping condition;
- an escalation path;
- an audit event;
- an explicit human-approval boundary for consequential actions.

The executable control primitive is `finops_platform.agentic_finance.GovernedOrchestrator`.
The initial registry is `config/agent_registry.json`.

## Initial agent portfolio

### FinOps and planning

- `cost_anomaly_agent`
- `forecast_agent`
- `allocation_agent`
- `unit_economics_agent`
- `commitment_optimization_agent`
- `budget_risk_agent`
- `savings_verification_agent`

### Macro and financial stress

- `financial_stress_agent`
- `scenario_agent`

The financial-stress path is designed to accept sovereign-yield, credit-spread, liquidity, and bank-funding evidence. A future implementation can add private-credit evidence and map the combined signal into:

```text
NORMAL -> WARNING -> STRESS -> CRISIS
```

This state is an input to scenario analysis, not a license to trade automatically.

### Governance and assurance

- `policy_agent`
- `approval_agent`
- `audit_evidence_agent`

## Orchestration contract

Each handler returns an `AgentResult` containing:

- `status`: SUCCESS / RETRYABLE_FAILURE / BLOCKED / ESCALATE;
- `confidence`: 0 to 1;
- `evidence`: facts used by the specialist;
- `recommendation`: proposed decision or action;
- `reason`: machine- and reviewer-readable explanation.

The orchestrator then applies the following controls in order:

1. Verify required evidence exists.
2. Verify a handler is registered.
3. Execute within the configured retry budget.
4. Stop immediately on BLOCKED or ESCALATE.
5. Escalate if retries are exhausted.
6. Escalate if confidence is below threshold.
7. Stop at explicit human-approval boundaries.
8. Apply the final policy evaluator only after all preceding controls pass.

## Example decision flow

```text
Billing / Forecast / Market Evidence
        |
        v
Cost Anomaly Agent ------+
Forecast Agent -----------+
Budget Risk Agent --------+--> Scenario Agent
Financial Stress Agent ---+         |
                                    v
                              Policy Agent
                                    |
                   +----------------+----------------+
                   |                                 |
                 BLOCK                       REQUIRE_APPROVAL
                                                     |
                                                     v
                                               Human reviewer
                                                     |
                                                     v
                                             Dry-run / action
                                                     |
                                                     v
                                      Savings Verification Agent
                                                     |
                                                     v
                                          Audit Evidence Agent
```

## Bounded autonomy

Consequential actions must not be inferred from a high confidence score alone.

Examples that should normally require human approval include:

- purchasing cloud commitments;
- resizing or terminating production resources;
- changing budgets or financial ownership;
- posting journals;
- closing accounting periods;
- initiating trades;
- changing credit limits or capital allocation.

The existing repository already uses dry-run remediation and SoD controls. The agent layer is intended to sit **above** those controls, not bypass them.

## Evaluation requirements

The next implementation milestone should measure the agent system as a decision system, not as a chat demo.

Recommended metrics:

| Layer | Metrics |
|---|---|
| Forecast | MAE, RMSE, MAPE, bias |
| Detection | Precision, recall, F1, FPR |
| Recommendation | realized savings, regret, acceptance rate |
| Orchestration | retry rate, escalation rate, unnecessary escalation rate |
| Governance | policy violations blocked, approval bypass count |
| Reliability | completion rate, failure recovery rate, mean steps to resolution |
| Evidence | missing-evidence rate, stale-evidence rate, lineage completeness |

## Research-grade extension

A stronger experimental design compares:

```text
Baseline A: no agent; static rules
Baseline B: one monolithic decision model
Baseline C: specialist agents without evaluator
Baseline D: specialist agents + evaluator
Treatment: specialist agents + evaluator + policy + stop/retry/escalation
```

Then report:

- decision accuracy;
- cost / latency;
- failure taxonomy;
- calibration;
- policy-violation rate;
- ablation results;
- threats to validity.

This makes the project defensible as **Decision Intelligence / FinOps / AI Governance engineering**, rather than a collection of prompts.

## Next engineering milestones

The most valuable next upgrades are:

1. Bind registry entries to actual existing FinOps services and evaluation outputs.
2. Add a `DecisionEnvelope` with correlation ID, evidence hashes, timestamps, actor, and model/rule version.
3. Add an evaluator agent that independently scores recommendation quality before policy evaluation.
4. Persist orchestration runs in PostgreSQL.
5. Expose read-only `/api/v1/decisions` and `/api/v1/agents/runs` endpoints.
6. Add deterministic `finops agentic-demo` CLI output.
7. Add benchmark fixtures for missing evidence, conflicting agents, low confidence, retry exhaustion, and policy blocks.
8. Add a dashboard view showing Evidence -> Decision -> Approval -> Outcome.

## Portfolio positioning

The target story becomes:

> A governed agentic finance platform that combines FinOps, accounting controls, forecasting, macro-risk evidence, policy gates, human approval, verification, and auditability. Agent autonomy is bounded by evidence requirements, confidence thresholds, retry budgets, stop conditions, and explicit escalation.

That is materially stronger than claiming "50 finance agents" because every layer is designed to be testable and reviewable.
