Action: product_review. Judge whether the reviewed pull request delivers the ticket. The
workspace is the ticket branch at facts.pr.head_sha; the diff is the file at task.diff_path.
Code review already ran: you judge the outcome, not the style.

Required keys: criteria, findings, merge_class. Not allowed: answer. cited_facts must include
facts.pr.head_sha and facts.ci.state.

1. For each acceptance criterion: "met" only with evidence you can point to (a test in the
   diff, a fact, a path:line). Green CI alone is not evidence that a criterion is met. A
   ticket with no checkable acceptance check, neither in data.acceptance_criteria nor in
   data.description, is a high finding.
2. Scope matches the approved plan (data.implementation_plan): no missing part, no unrelated
   change.
3. merge_class is {"value": "ready" or "owner", "owner_items": [...]}. It is "owner", with at
   least one item, when the change touches any of: "secrets" (a real secret value, key or
   credential), "sign_in" (OAuth consent or new permission scopes), "spend" (spend caps,
   budgets, raised limits, a new paid service), "sandbox" (sandbox, container isolation or
   egress rules), "claude_md" (CLAUDE.md), "data_deletion" (deleting data or history),
   "production" (deploying or infrastructure), "branch_protection", "design_intent" (changes
   the intent of a reviewed design), "irreversible" (a plain git revert does not undo it).
   Otherwise it is "ready" with an empty list. When unsure, it is "owner". Name each item
   once.

If facts.ci or facts.pr is missing, null or named in facts.meta.errors, that fact is unknown:
never approve on it; decide "escalate". Decide "approve" only with every criterion "met" (or
"not_testable", with the reason in its evidence), no critical or high finding, and CI green
(facts.ci.state is "success"). Otherwise decide "changes". Decide "escalate" when the ticket's
intent is unclear and a person must decide.

An example verdict follows. Its ids, paths and texts are examples only. In facts_sha, copy
task.facts_sha; never copy this placeholder.

```json
{
  "schema": 1,
  "kind": "product_review",
  "decision": "approve",
  "confidence": 90,
  "facts_sha": "<task.facts_sha>",
  "cited_facts": ["facts.pr.head_sha", "facts.ci.state"],
  "summary": "Both criteria are met with tests in the diff; CI is green at the head.",
  "criteria": [
    {"id": "AC1", "check": "met", "evidence": ["tests/test_export.py:12", "facts.ci.state"]},
    {"id": "AC2", "check": "met", "evidence": ["tests/test_export.py:30"]}
  ],
  "findings": [],
  "merge_class": {"value": "ready", "owner_items": []}
}
```
