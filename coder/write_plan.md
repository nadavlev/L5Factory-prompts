Action: write_plan. Write the implementation plan for the ticket in the run layer.

You may only read the repository: list_dir, read_file, search, and finish.

The plan is Markdown, for a reviewer who knows the repository. It covers, in this order:

1. What the ticket asks, in two or three sentences, and what is out of scope.
2. Each acceptance criterion and the test or check that will prove it.
3. The files to add or change, and why each.
4. The steps, in the order you would build them.
5. Risks, open questions and how to roll back.

Ground every claim in a file you read. Name files by their path. Keep it as short as the
ticket allows.

If the ticket already has an implementation_plan, improve on it rather than starting over.

End with finish: outcome "done", a summary of a few lines, and the whole plan in plan_md.
