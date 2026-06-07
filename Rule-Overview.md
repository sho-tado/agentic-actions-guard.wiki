# Rule Overview

The canonical rule reference lives in the repository docs:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/rule-reference.md

This wiki page gives maintainers a shorter decision-oriented view. The same catalog can be inspected from the CLI:

```bash
agentic-actions-guard rules --format json
```

| Rule | Severity | Maintainer question |
|---|---:|---|
| `UNTRUSTED_INPUT_WITH_SECRETS` | critical | Can issue, PR, comment, review, commit, or branch text influence a job with secrets or privileged tokens? |
| `UNTRUSTED_INPUT_TO_AGENT` | high | Is attacker-controlled GitHub event text sent to an AI or agent workflow? |
| `AGENT_WITH_WRITE_TOKEN` | high | Can the AI-related job write to issues, PRs, contents, checks, statuses, packages, or deployments? |
| `PULL_REQUEST_TARGET_AGENT` | high or critical | Does an agent workflow run on `pull_request_target`, especially with fork-controlled checkout? |
| `WORKFLOW_RUN_AGENT_HANDOFF` | high | Can a privileged `workflow_run` follow-up trust upstream AI artifacts or outputs? |
| `AI_OUTPUT_TO_SHELL` | high | Can AI step output become shell arguments or commands? |
| `AI_GENERATED_CHANGES_PUSHED` | high | Can an AI-related job commit, push, merge, publish, or comment generated changes with repository permissions? |
| `AGENT_JOB_RUNS_SHELL` | medium | Does the AI-related job run shell commands close to model output or untrusted context? |
| `CHECKOUT_CREDENTIALS_IN_AGENT_JOB` | medium | Does an AI-related job use `actions/checkout` without `persist-credentials: false`? |
| `MISSING_EXPLICIT_PERMISSIONS` | medium | Are workflow or job permissions implicit rather than declared? |
| `CURATED_AI_ACTION_DETECTED` | info | Was a known AI maintainer action found and reviewed with action-specific guidance? |
| `AI_ACTION_DETECTED` | info | Was a generic AI or agent-like action found? |

Curated action profile details:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/curated-ai-actions.md

## How to Triage Findings

- Fix critical findings first.
- Treat high findings as design-review items before public rollout.
- Use medium findings to harden workflow boundaries and reduce accidental mutation paths.
- Use info findings as inventory: they show where AI automation exists.

## Common Fix Pattern

Split the workflow into two stages:

1. Read-only AI analysis that can inspect untrusted text.
2. A separate trusted job or workflow that applies labels, comments, commits, releases, or other writes after maintainer-controlled checks.

For AI-generated patches, use the patch handoff recipe:

https://github.com/sho-tado/agentic-actions-guard/blob/main/docs/ai-patch-handoff.md
