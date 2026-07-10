# Agentic Actions Guard Wiki

`agentic-actions-guard` helps OSS maintainers review AI and agentic GitHub Actions before those workflows mix untrusted public input with secrets, write tokens, privileged events, or shell execution.

Use this wiki as the maintainer-oriented entry point. The repository README stays focused on installation and commands; this wiki explains adoption paths and review decisions.

## Start Here

- [Maintainer Quick Start](Maintainer-Quick-Start)
- [Rule Overview](Rule-Overview)
- [Request a Workflow Review](Request-a-Workflow-Review)
- [AI Workflow Risk Gallery](https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/ai-workflow-risk-gallery.md)

## What the Tool Looks For

The scanner focuses on risky combinations commonly found in AI triage, AI PR review, release-note, and auto-fix workflows:

- issue, pull request, comment, discussion, accepted answer, review, commit, branch text, serialized event objects, or event payload files sent to an AI agent
- secrets or provider API keys in jobs that process untrusted event text
- explicit `${{ github.token }}` contexts passed into AI tooling
- broad or write-capable `GITHUB_TOKEN` permissions
- `pull_request_target` combined with agent workflows
- shell execution near AI output or untrusted event context
- AI-generated patches that are committed, pushed, merged, released, or commented without maintainer approval
- privileged `workflow_run` handoffs that consume upstream AI artifacts or outputs
- checkout steps in AI jobs that keep persisted Git credentials

## Current Public Links

- Repository: https://github.com/sho-tado/agentic-actions-guard
- Latest release: https://github.com/sho-tado/agentic-actions-guard/releases/tag/v1.10.39
- Public review call: https://github.com/sho-tado/agentic-actions-guard/issues/4
- Review request form: https://github.com/sho-tado/agentic-actions-guard/issues/new?template=workflow_review_request.yml
- Rule reference: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/rule-reference.md
- Rule catalog CLI: `agentic-actions-guard rules --format json`
- Allowlist expiry/removal-condition check: `agentic-actions-guard validate-allowlist policy.json --max-expiry-days 30 --require-removal-condition`
- Allowlist matcher hardening: exact known rule IDs; Windows path separators normalized before matching
- Finding lifecycle and output contract: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/finding-lifecycle.md
- Output schema contract: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/output-schema.md
- Scanner precision notes: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/scanner-precision.md
- Quoted job ID scope precision: v1.10.25 recognizes quoted GitHub Actions job IDs before scoping AI findings
- Metadata-only AI hint precision: v1.10.26 avoids treating dependent jobs as agentic only because of `needs: ai-build`
- Reusable AI workflow jobs: v1.10.27 detects AI-like job-level `uses` calls without `steps`
- Inherited reusable-workflow secrets: v1.10.28 treats `secrets: inherit` as secret exposure in AI jobs
- Commented scalar security settings: v1.10.29 treats `secrets: inherit # ...` as inherited secret exposure and `permissions: write-all # ...` as a write token
- Commented named write permissions: v1.10.30 treats `contents: write # ...` and `issues: write # ...` as write tokens
- Inline permission maps: v1.10.31 treats `permissions: { contents: write }` as a write token and explicit permissions declaration
- Quoted permission write scopes: v1.10.32 treats `"contents": "write"` and `permissions: "write-all"` as write tokens
- Bracket-notation event inputs: v1.10.33 treats `github.event['issue']['body']` as untrusted AI input
- Bracket-notation workflow inputs: v1.10.34 treats `inputs['prompt']` as untrusted AI input
- Separator-style workflow inputs: v1.10.35 treats `inputs.issue_body` and `inputs['review_prompt']` as untrusted AI input while leaving operational names such as `inputs.release_ref` out of scope by name alone
- Bracket-notation AI step outputs: v1.10.36 treats `steps.ai_review.outputs['summary']` and `steps['ai-review'].outputs.summary` as AI output-to-shell when used in `run:`
- Top-level env indirection: v1.10.37 treats a top-level `ISSUE_BODY: ${{ github.event.issue.body }}` env entry as untrusted AI input when an AI job references `${{ env.ISSUE_BODY }}` or `$ISSUE_BODY`
- Public-safe risk gallery: v1.10.38 provides synthetic, shareable examples of normal-looking AI workflows crossing trust boundaries
- Composite action and scanner hardening: v1.10.39 passes action inputs through step-scoped environment variables, handles missing scan paths as errors, recognizes quoted action refs, ignores YAML comments without hiding block scalar expressions, scopes privileged events to top-level `on`, and limits fork-head checkout critical elevation to AI jobs
- Curated AI action checks: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/curated-ai-actions.md
- Threat model: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/ai-actions-threat-model.md
- AI patch handoff recipe: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/ai-patch-handoff.md
- Maintainer adoption decision report: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/adoption-decision-report.md
- OpenSSF Scorecard comparison: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/openssf-scorecard-comparison.md
- Reviewed allowlist examples: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/allowlist-policy.md#reviewed-examples
- Drop-in workflow templates: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/workflow-templates.md
- Step summary example with rule breakdowns and suggested next actions: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/step-summary-example.md
- Workflow run handoff hardening: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/workflow-run-handoff.md
- AI workflow risk gallery: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/ai-workflow-risk-gallery.md
- Fixture corpus, including comment-triggered and scheduled batch triage examples: https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/fixture-corpus.md
- Open contributor tasks: https://github.com/sho-tado/agentic-actions-guard/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22
