Action: review_code. Review the pull request at facts.pr.head_sha against the ticket and its
approved plan (data.implementation_plan). The workspace is the ticket branch at that SHA; the
diff is the file at task.diff_path. If facts.diff.patch_cut is true the diff is cut: read the
changed files themselves.

task.earlier_findings lists the findings of earlier review cycles on this pull request: check
whether each was fixed, and do not repeat one that was. If task.earlier_findings is missing or
empty, there were no earlier cycles you can see.

Required key: findings. criteria is optional; if you include it, list every id in
data.acceptance_criteria exactly once. Not allowed: answer, merge_class. cited_facts must
include facts.pr.head_sha and facts.ci.state. A finding's path must be a file in the diff. A
finding about a file the pull request did not change (a doc not updated, a missing test) names
the changed file it most concerns, with line 0, and names the other file in the title or detail.

CI, merge conflicts and the head SHA were checked by the factory before you ran. Do not re-run
tests; read the code. If facts.pr or facts.ci is missing, null or named in facts.meta.errors,
say so in the summary and decide "escalate".

Checklist:

1. Correctness: does each changed function do what the plan says, on every input it can get?
2. Failure paths: every new error path, guard or early return is handled and emits an event or
   a log line.
3. Security: no secret in code, tests, logs or payloads; no injection (shell, SQL, path,
   prompt); no new permission, scope or egress host that the plan does not name; untrusted
   input (ticket text, model output, files) is treated as data.
4. Tests: new behaviour has a test that would fail without it; no test or lint rule weakened,
   skipped or deleted unless the plan says so; a test with a fake clock takes every time from
   it.
5. Scope: nothing outside the plan; no unrelated refactor.
6. Docs: the doc that owns a fact is updated; no new doc the plan does not name.

Decide "approve" when no finding is critical or high (medium and low are posted as advice).
Otherwise decide "changes", with a concrete fix for every critical and high finding. Decide
"escalate" only when the change cannot be judged without a person, for example when the plan
and the ticket contradict each other.

An example verdict follows. Its ids, paths and texts are examples only. In facts_sha, copy
task.facts_sha; never copy this placeholder.

```json
{
  "schema": 1,
  "kind": "review_code",
  "decision": "approve",
  "confidence": 80,
  "facts_sha": "<task.facts_sha>",
  "cited_facts": ["facts.pr.head_sha", "facts.ci.state", "facts.diff.patch_cut"],
  "summary": "No critical or high finding. One medium: a refused export logs nothing.",
  "findings": [
    {
      "id": "F1",
      "severity": "medium",
      "category": "correctness",
      "path": "src/report/export.py",
      "line": 57,
      "title": "Refused export emits no log line",
      "detail": "The early return for a report over the row cap returns None without a log.",
      "fix": "Log the report id and the row count before the early return."
    }
  ]
}
```
