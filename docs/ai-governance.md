# AI governance

AI in this prototype is **advisory**.

- `DisabledAdvisor` is first-class (`control_policy.json` `ai_enabled: false`).
- `RuleAdvisor` returns deterministic explanations. It is not an LLM and does not post.
- `assert_not_mutating` rejects `journal.post`, `period.closed`, `remediation.execute_live`,
  `ledger.mutate`.
- `decide_journal_approval(..., ai_actor=True)` raises `PolicyBypassError`.
- High-risk reconciliation cannot be finalized by AI.

Existing FinOps recommendations remain a separate advisory engine behind the FinOps policy
gate. This module does not replace them.

There is no production model registry, prompt log, or GPU serving.
