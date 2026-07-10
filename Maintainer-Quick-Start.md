# Maintainer Quick Start

This page is for maintainers who want a quick safety pass before enabling AI triage, AI PR review, release-note, or auto-fix workflows in a public repository.

## Local Review

```powershell
python -m pip install git+https://github.com/sho-tado/agentic-actions-guard.git@v1.10.39
agentic-actions-guard scan . --format review --review-target owner/repo --fail-on critical
```

Start with `--fail-on critical` so the first rollout catches the highest-risk combinations without blocking on every hardening recommendation.

## GitHub Actions

```yaml
- uses: sho-tado/agentic-actions-guard@v1.10.39
  with:
    path: .
    format: sarif
    fail-on: critical
    output: agentic-actions-guard.sarif
    allowlist-max-expiry-days: "30"
    allowlist-require-removal-condition: "true"
    step-summary: "true"
```

For a softer rollout, use `format: annotations` first so maintainers can see findings in logs before enforcing a stricter gate.

The v1.10.39 composite action passes configured inputs through step-scoped environment variables instead of inserting them directly into generated Bash source.

The scanner treats issue/PR/comment/discussion text, discussion accepted answers, branch names, commit messages, dispatch payloads, event payload files such as `${{ github.event_path }}` or `$GITHUB_EVENT_PATH`, selected serialized `github.event.*` objects, and prompt-like `inputs.*` values from manual or reusable workflows as untrusted when they reach AI automation.

Risk rules are scoped to AI-like job blocks, including quoted job IDs such as `"ai-review":` and reusable workflow jobs that call AI-like job-level `uses:` targets. Workflow titles, comments, or metadata-only references such as `needs: ai-build` do not make every normal job agentic by themselves:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/scanner-precision.md

YAML comments are excluded from AI hints and risk matching, while expressions inside literal or folded block scalars remain visible. `pull_request_target` and `workflow_run` findings are derived from the top-level `on` declaration, not same-named action inputs or nested keys.

For reusable AI workflow jobs, avoid combining caller-controlled event text in `with:` with `secrets: inherit`; inherited caller secrets are treated as secret exposure.

Trailing comments do not change the security meaning of scalar settings. `secrets: inherit # ...` is treated as inherited secret exposure, and `permissions: write-all # ...`, `contents: write # ...`, and `issues: write # ...` are treated as write tokens.

Inline permission maps keep the same meaning as block-style permissions. `permissions: { contents: write }` and AI job-level `permissions: { issues: write }` are treated as write tokens.

Quoted permission keys and values keep the same meaning as unquoted YAML. `"contents": "write"`, `permissions: { "issues": "write" }`, and `permissions: "write-all"` are treated as write tokens.

Bracket notation keeps the same trust boundary as dotted GitHub event paths. `github.event['issue']['body']`, `github['event']['pull_request']['body']`, `github.event.commits[0]['message']`, and `github.event['client_payload']['prompt']` are treated as untrusted AI inputs.

Top-level workflow input bracket notation is also treated as untrusted for prompt-like fields, including `inputs['prompt']` and `inputs["instructions"]`. Separator-style prompt-like input names are covered too, such as `inputs.issue_body`, `inputs['review_prompt']`, and `inputs['comment-body']`; operational names such as `inputs.release_ref` stay out of scope by name alone.

AI step outputs keep the same shell boundary whether they use dotted or bracket notation. `steps.ai_review.outputs.summary`, `steps.ai_review.outputs['summary']`, `steps['ai-review'].outputs.summary`, and `steps['ai-review'].outputs['summary']` are treated as AI output-to-shell when they appear in `run:` and the referenced step is AI-related.

Top-level `env` indirection keeps the same trust boundary when an AI job references the variable. A top-level `ISSUE_BODY: ${{ github.event.issue.body }}` env entry is treated as untrusted AI input when an AI action uses `${{ env.ISSUE_BODY }}` or an AI-related shell step reads `$ISSUE_BODY`.

The default step summary includes severity counts, recommended gate guidance, top findings, a rule breakdown, suggested next actions, and an expiry-sorted accepted-risk review queue when allowlisted findings are present. SARIF artifacts also keep accepted-risk audit metadata under `runs[0].properties.suppressions`, including reason, owner, expires, rationale, and removal condition, without re-opening suppressed findings as active alerts:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/step-summary-example.md

Copy-paste workflow templates are available here:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/workflow-templates.md

After a first scan, use the adoption decision report to choose report-only, annotations, SARIF, or a stricter gate:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/adoption-decision-report.md

If you already run OpenSSF Scorecard, use this comparison to decide what each tool should cover:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/openssf-scorecard-comparison.md

Before adding an accepted-risk policy to CI, validate it locally. You can also print the current rule catalog for docs, CI setup, or review automation:

```powershell
agentic-actions-guard validate-allowlist agentic-actions-guard.allowlist.json
agentic-actions-guard validate-allowlist agentic-actions-guard.allowlist.json --max-expiry-days 30 --require-removal-condition
agentic-actions-guard scan . --allowlist agentic-actions-guard.allowlist.json --allowlist-max-expiry-days 30 --allowlist-require-removal-condition --fail-on high
agentic-actions-guard rules --format json
```

Allowlist `rule` matchers must use exact known rule IDs. Windows-style workflow paths are normalized before matching, so local policies can use either `\` or `/` separators.

For how findings, accepted risks, CI gates, output formats, and public-review boundaries are handled, see:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/finding-lifecycle.md

For quick public-safe examples of normal-looking AI workflows that cross trust boundaries, see:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/ai-workflow-risk-gallery.md

For stable JSON and SARIF fields used by downstream automation, see:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/output-schema.md

For temporary accepted risks, use reviewed allowlist examples with a non-empty reason, owner, expiry date, rationale, and removal condition:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/allowlist-policy.md#reviewed-examples

## Suggested Adoption Path

1. Run a local review report.
2. Fix or document critical findings.
3. Add CI in report-only or critical-gate mode.
4. Move AI analysis jobs toward read-only `permissions`.
5. Split write actions into a separate trusted job or workflow.
6. Use allowlist entries only for reviewed, temporary accepted risks.

For AI auto-fix workflows, keep generated patches as artifacts until a maintainer approves the write stage:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/ai-patch-handoff.md

## Safe Baseline

For AI analysis jobs, prefer:

```yaml
permissions:
  contents: read
```

If the job uses `actions/checkout`, prefer:

```yaml
with:
  persist-credentials: false
```

Only grant write permissions or persisted Git credentials to jobs that are intentionally trusted to mutate the repository.
