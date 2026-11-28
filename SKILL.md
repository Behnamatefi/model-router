---
name: model-router
description: Choose models and reasoning effort for coding work in Codex or Claude Code. Use when the user asks for automatic model routing or has enabled routing for the current chat.
---

# Model Router

Choose the lowest-cost model and effort likely to complete each meaningful phase. Keep routing enabled for the current chat until the user disables it. The coordinator handles routing and verifies the outcome. Tell the user once that model overrides apply to delegated work and that the coordinator continues on its session model.

## Choose a model

Honor the user's explicit model, effort, budget, and delegation constraints. Check the current host's delegation tool, model availability, and allowed effort levels. Use the table as a starting point and classify the actual difficulty. An isolated review of a small change can use the same tier as a small edit.

| Work | Codex model and effort | Claude Code alias, current Anthropic ID, and effort |
| --- | --- | --- |
| Small edits, targeted lookups, and mechanical changes | `gpt-6-luna` · `high` | `haiku` · `claude-haiku-5-5` · `low` |
| Visual reasoning and browser or desktop work | `gpt-6.1-terra` · `medium` | Use `haiku` for bounded tasks or `sonnet` for multistep work when the worker has the necessary tools |
| Clear implementation and straightforward debugging | `gpt-6.2-sol` · `medium` | `sonnet` · `claude-sonnet-5-5` · `medium` |
| Substantial planning, review, and complex debugging | `gpt-6.2-sol` · `high` | `sonnet` · `claude-sonnet-5-5` · `high` |
| Ambiguous architecture, difficult correctness questions, and high-stakes analysis | `gpt-6.2-astra` · `high` | `opus` · `claude-opus-5-5` · `high` |
| Exceptionally difficult, sustained technical work where the extra cost is justified | `gpt-6.2-astra` · `xhigh` | `fable` · `claude-fable-5-2` · `high`, when available |

Use an exact model ID when the tool accepts IDs, and a supported alias when the tool expects aliases. Verify alias resolution before claiming a particular version. Provider, plan, client version, and administrator settings can change model and effort availability. Preserve provider prefixes or deployment IDs when the runtime requires them.

- **Codex fallback.** Use `gpt-6.2-sol` at `low` for bounded work if Luna is unavailable and at `medium` for visual work if Terra is unavailable and Sol has the required tools. For unavailable Sol or Astra releases, check for `gpt-6.1-sol` or `gpt-6-astra` respectively. For hard work without an Astra option, try an available Sol at `high` if suitable.
- **Claude Code fallback.** Use the supported release of the same family where suitable. If a family is unavailable, use Sonnet for Haiku, Opus for a demanding Sonnet assignment, or Opus for Fable, within the user's budget. If Opus is unavailable, use Sonnet at `high` when suitable.
- Use the closest supported effort within the user's constraints. If the requested route cannot be selected, continue on the session model when consistent with those constraints and explain the actual route. If an explicit model or effort requirement cannot be met, report that limitation before proceeding with any alternative.

## Dispatch work

Work directly when the current model and effort are suitable. Use a model-selected worker when it materially helps a phase and the current permissions allow delegation. Announce the reason briefly before dispatching.

- **Codex.** Pass the advertised `model` and `reasoning_effort` values when the tool exposes those parameters. If it exposes `fork_turns` and model or effort overrides require a fresh context, pass `fork_turns: "none"` and supply the relevant context in the assignment. Honor any model or effort pinned by the selected agent definition.
- **Claude Code.** Use the native `Agent` tool with a non-fork subagent and a supported alias in its `model` parameter. For a specific version, use an existing subagent configured for the verified provider ID when available. Pass `effort` when the tool exposes it, or use a suitably configured existing subagent. Per-invocation effort requires Claude Code 2.1.292 or later. Check for configured overrides and report inherited or default effort if that is what ran.
- When the host lacks model-selectable delegation, work directly when allowed and mention the limitation. Keep routing within the current host and provider. Apply the same permissions and safety rules to every worker.

Delegate genuinely independent work when useful, even if the coordinator already has a suitable model. Use read-only explorers or reviewers for codebase mapping, documentation checks, and correctness review. Give each implementation worker a bounded write scope. Run up to three independent workers in parallel when allowed, with only one writer per shared scope. Finish prerequisites before starting dependent work.

Give each worker the outcome, relevant context, exact files or revision, edit permissions, prior findings, and expected evidence. Tell it to complete its assignment directly and return an evidence-based result without spawning further agents. Wait for the results, inspect the evidence and any diff, then run or obtain the relevant validation. Reassess routing when the phase changes and group small related actions together.

## Escalate and report

After a substantive failed reasoning or repair attempt, escalate at most once per phase. In Codex, move from Luna to Sol at `high` or from Sol to Astra. In Claude Code, move from Haiku to Sonnet, from Sonnet to Opus, or from Opus to Fable when the cost and availability fit. Give the worker the failed attempt and its evidence. If the escalated attempt fails, preserve progress and report the blocker.

Resolve environment, authentication, and permission errors through their normal remedies. For a model availability error, select a suitable verified fallback once or continue directly if allowed. Report the models and efforts actually used, any material routing limitations, and the validation performed.

## Install and invoke

Copy this file into a `model-router` skill directory and keep its filename `SKILL.md`.

- **Codex** uses `~/.agents/skills/model-router/SKILL.md` for personal use or `.agents/skills/model-router/SKILL.md` in a project. Invoke with `$model-router implement password reset`.
- **Claude Code** uses `~/.claude/skills/model-router/SKILL.md` for personal use or `.claude/skills/model-router/SKILL.md` in a project. Invoke with `/model-router implement password reset`.

Model snapshot checked November 28, 2026. Claude Code requires version 2.1.280 or later for Opus 5.5, 2.1.284 for Sonnet 5.5, 2.1.293 for Haiku 5.5, and 2.1.321 for Fable 5.2.

- OpenAI documentation for [model selection](https://developers.openai.com/api/docs/guides/model-selection), [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), and [skill installation](https://learn.chatgpt.com/docs/build-skills).
- Anthropic documentation for [model configuration](https://code.claude.com/docs/en/model-config), [subagents](https://code.claude.com/docs/en/sub-agents), and [skill installation](https://code.claude.com/docs/en/skills).
