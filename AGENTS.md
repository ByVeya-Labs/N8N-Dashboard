<!-- byveya-cost-first:v1 -->
## Mandatory cost-first AI engineering

Before selecting a model, launching or retrying a subagent, running a pstack playbook, review or fallback, read [the cost-first model routing policy](docs/engineering/model-routing-policy.md). Prefer deterministic tools, then the cheapest qualified model and lowest adequate effort; preserve all existing engineering and security gates. No premium model, priority/fast variant, or unknown Auto/inherited fallback without the policy's evidence-based, ticket-specific authorisation. Apply the same policy to every delegate. If model selection cannot be verified, stop the affected dispatch and report the blocker. Default to independently verified PRs without auto-merge.

