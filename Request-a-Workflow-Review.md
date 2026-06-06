# Request a Workflow Review

Maintainers of public repositories can request a best-effort review of AI or agentic GitHub Actions workflows.

Open a request here:

https://github.com/sho-tado/agentic-actions-guard/issues/new?template=workflow_review_request.yml

## What to Include

- repository URL
- workflow path or relevant pull request
- AI action, agent, or model provider involved
- whether the workflow runs on public events such as `issues`, `issue_comment`, `pull_request`, or `pull_request_target`
- whether the workflow is allowed to write comments, labels, commits, statuses, releases, or packages
- whether secrets or provider API keys are present in the same job

## Review Boundary

Reviews are best-effort and based on public workflow text. They do not prove exploitability, inspect private secrets, or replace a full security review.

The goal is to help maintainers identify risky automation boundaries before AI workflows become default repository infrastructure.

## After Opt-In

After a maintainer opts in, the report should include only public workflow evidence, severity counts, rule IDs, short recommendations, and reproduction steps. Do not share secrets, private prompts, private workflow files, exploit payloads, or non-public repository content.

The full response flow is documented here:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/review-response-flow.md
