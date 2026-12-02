# Cost-first multi-agent engineering policy

Version 1.0 | Initial routing snapshot: 2 December 2026

## Authority

Apply before every root-agent choice, subagent, retry, reviewer, arena, swarm, fallback and pstack playbook. Override upstream pstack model, effort, priority and panel defaults; preserve existing repository-specific instructions, security gates and verification. Optimise total cost per independently accepted ticket, then elapsed time, not prestige or price per token. Prefer deterministic tools when possible.

Never select a premium model by default. If a harness cannot verify an explicit permitted model or enforce the requested route, stop the affected dispatch and report the limitation rather than silently use Auto, inherit an unknown parent, or fall back to a flagship.

## Candidate catalogue (not guaranteed model identifiers)

Validate actual entitlement, model IDs, reasoning efforts, tool support, prices and data-handling terms in the current harness. These are provisional December 2026 candidates, not measured repository-specific rankings. Use only approved endpoints; do not transmit secrets or customer data to unapproved providers.

| Provider | Economy | Standard engineering | Advanced | Restricted; approval only |
| --- | --- | --- | --- | --- |
| OpenAI / Codex | GPT-6 Luna | GPT-6.1 Terra | GPT-6.2 Sol | GPT-6.2 Astra / Pro |
| Anthropic / Claude Code | Haiku 5.5 | Sonnet 5.5 | Sonnet 5.5 high | Opus 5.5, Fable 5.2 |
| Google / Gemini | Gemini 3.8 Flash | Gemini 4 Hydrogen | Hydrogen high | Neon, Argon, Carbon |
| xAI | Grok Build 0.1 for eligible coding | Grok Build 0.1 | Grok 4.7 | Grok 4.7 Fast |
| Z.ai | GLM-5.3 Flash | GLM-5.3 Flash | GLM-5.3 | FlashX / priority tiers |

Optional challengers: DeepSeek, Kimi, MiniMax, Qwen, Mistral and other eligible models. Benchmark before enabling. Do not hardcode unconfirmed slugs. Premium/priority/fast service tiers are forbidden by default. Use supported discounted batch only for compatible latency-insensitive jobs.

## Task routing

| Task | Initial route |
| --- | --- |
| Formatting, linting, Git, SQL checks, test execution, codemods | Deterministic scripts first |
| README, documentation, changelog, Jira updates, PR text, extraction, summaries | Economy: Luna or Haiku, low |
| File discovery and routine inventory | Search first; economy low/medium for synthesis |
| Large document analysis | Flash low or scoped economy workers |
| Bounded mechanical edits | Scripts, otherwise economy low |
| Normal Next.js, Expo, TypeScript, APIs, ordinary bugs, refactoring | Terra medium; Sonnet or Hydrogen medium if qualified |
| UI visual parity | Hydrogen medium with actual screenshots; standard alternative |
| Supabase schema and migrations | Standard medium; independent higher-risk RLS review and isolation tests |
| Unit and Playwright test generation | Standard low/medium |
| CI diagnosis | Standard medium |
| PR review and verification | Deterministic CI + independent standard model; second vendor only when risk warrants |
| Architecture, complex root cause, security, concurrency | Sol medium/high or qualified Sonnet/Hydrogen high |
| Orchestration | Terra medium; economy for simple dispatch; Sol only for complex dependencies |
| Extremely blocked work | One restricted investigator only after task-specific approval |

Choose the lowest qualified combination of model, effort, context and harness using measured acceptance results. Tier 0 deterministic; Tier 1 economy; Tier 2 standard; Tier 3 advanced; Tier 4 restricted. Do not downgrade necessary quality checks to save money.

## Escalation

1. Classify scope, risk, complexity, tools, input modality, dependencies and acceptance tests; set finite token/time/spend budgets.
2. Start with the lowest qualified tier and reasoning effort. Use concise handoffs with file paths, SHAs, relevant constraints and failing checks.
3. On failure, preserve the exact reproducer, branch and logs. Distinguish reasoning failure from missing context, ambiguity, credentials, permissions, rate limits or infrastructure; fix those causes rather than escalating.
4. Try one materially different scoped approach or eligible alternative at the same tier; increase effort only if justified. Never repeat identical failed prompts.
5. Promote at most one tier at a time and only on evidence. Stop when further expenditure is unlikely to help.
6. Tier 4 requires explicit human approval for this ticket after at least two materially different Tier 3 attempts fail the same acceptance requirement. Request must include ticket, reproducer, attempted approaches, reason, proposed model/effort, incremental maximum spend and narrow unresolved question. No standing or inherited approval. Use one restricted investigator, then return implementation and verification to cheaper agents.
7. Never claim completion without acceptance evidence. Never silently fall back to premium or unknown models.

## Parallel execution and verification

Use the canonical backlog and existing PRD/design contracts. Map dependencies; settle shared interfaces before dependent work. One writer per overlapping path, one isolated worktree/branch per independent PR. Begin with 3–5 implementation agents and 1–2 independent reviewers; batch related tiny tasks and sequence dependent waves. Root owns dispatch, reservations and stopping conditions; no unbounded nested swarms. Use one independent reviewer plus deterministic CI normally; Arena and extra lanes only to settle consequential uncertainty. Reserve review budget before implementation. Bound retries, context, polling and runtime; cancel redundant work.

Set explicit per-ticket and story budgets including implementation, retries, review and tools. Stop new dispatches when reservations would exceed the cap. If hard cost enforcement or telemetry is unavailable, report that limitation; use bounded calls, do not claim hard spending guarantees.

Preserve repository-specific lint/type/build/test and real behaviour checks. Baseline existing failures separately. Test tenant isolation with non-admin identities for RLS and use disposable environments for migration tests. Respect branch protection and review gates. Default to pstack Autopilot Stack: verified PRs, no automatic merge. No destructive production changes, production migrations or credential changes without applicable authorisation.

## pstack installation and configuration

Read the installed setup-pstack, poteto-mode, arena, swarm, interrogate and autopilot-stack/full skills. Pin the reviewed upstream revision; preserve engineering playbooks. Install only in an approved agent environment: Cursor /add-plugin pstack; Claude Code /plugin marketplace add cursor/plugins then /plugin install pstack@cursor-plugins; Codex/other harnesses can use the reviewed standalone mirror via npx skills add backnotprop/pstack. Review the downloaded skill contents before use.

Run /setup-pstack (Cursor) or /pstack:setup-pstack (Claude Code) with small budget; replace ALL nine exact role lines, because a small budget alone retains upstream premium families.

| Exact role | Initial route |
| --- | --- |
| feature, refactoring | Standard medium |
| bug-fix | Standard medium |
| perf-issue | Standard medium, measure first |
| hillclimb | Standard medium, bound iterations |
| judgment and prose | Economy low for prose, explicit advanced route for consequential judgement |
| arena runners | Two eligible standard candidates across approved vendors when supported |
| arena cross-judge pool | Eligible independent standard candidate; advanced only for material risk |
| swarm workers | Economy for read-only/mechanical, standard for implementation and verification |
| interrogate reviewers | One or two eligible independent standard reviewers |

Cursor writes ~/.cursor/rules/pstack-models.mdc (alwaysApply and current defaults marker); Claude Code writes ~/.claude/rules/pstack-models.md (no frontmatter, detected native aliases such as haiku/sonnet with supported effort). Keep role values explicit; never delete a role or leave an upstream premium default. Preserve existing unrelated user settings. Native Claude subagents do not switch providers by naming Gemini or OpenAI. Codex uses the installed version's supported per-agent configuration with verified model IDs; use approved cross-provider adapters only where supported.

Before execution audit all dispatch and fallback paths including agent frontmatter, direct playbook delegates, panels and verifier swarms. Disable automatic premium escalation, fast variants, unknown inherited parent and missing-role fallbacks. Separate prose and verification where upstream combines them. Apply an explicit model allowlist and budget check in the actual dispatch layer where available; prompts are not hard enforcement. If policy cannot be met, stop the affected operation. This repository policy does not install pstack or modify user-level runtime settings.

## Measurement

Record ticket/story, task class and risk, harness/provider/model ID, effort, input/cache/output/reasoning tokens, price/service tier, wall time, fees, attempts, evidence, commit SHA, review cost and escalation reason. Cost per accepted task includes failed attempts, tools and verification in the numerator. Compare quality and time under equivalent harness settings, using a representative 20–30-task suite and held-out tests. Require an acceptance-quality floor. Reassess weekly and on pricing/model changes; never auto-promote restricted models.

Validate a documentation task, ordinary implementation, independent review and prohibited premium dispatch; check actual model/effort and spend receipts, no fallback, and unchanged verification. Record unverified capabilities. Open a PR; do not merge automatically.

## References

- https://github.com/cursor/plugins/tree/main/pstack
- https://github.com/cursor/plugins/blob/main/pstack/skills/setup-pstack/SKILL.md
- https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md
- https://github.com/cursor/plugins/blob/main/pstack/docs/harness/claude-code.md
- https://github.com/backnotprop/pstack
- https://developers.openai.com/api/docs/pricing
- https://claude.com/pricing
- https://aistudio.google.com/docs/pricing
- https://docs.x.ai/developers/pricing
- https://docs.z.ai/guides/overview/pricing
- https://artificialanalysis.ai/methodology/coding-agents-benchmarking

Public pricing and benchmarks are starting points, not proof of local efficiency. Actual models and costs must be validated in the target environment.
