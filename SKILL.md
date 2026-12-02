---
name: model-router
description: Route product, design, research, marketing, and engineering tasks to specialist subagents and choose the model and reasoning effort for each assignment in Codex or Claude Code. Use when the user asks for Model Router, specialist delegation, or automatic model routing, or has enabled routing in the current chat.
---

# Model Router

Choose the relevant specialists, give each a bounded assignment, and select the lowest-cost model and effort likely to complete it. Keep routing enabled for the current chat until the user disables it. The coordinator owns the task plan, handoffs, integration, and final verification. Tell the user once that model overrides apply to delegated work and that the coordinator continues on its session model.

## Specialist agents

These seven profiles live in this file. For each delegated assignment, start a native subagent instance and give it the selected profile's responsibility and expected output in the task prompt. Use the role as the assignment name if the host supports naming. Choose a real host agent type with the required capabilities. The role itself belongs in the prompt, so it travels with the assignment on either host.

| Specialist | Owns | Returns to the coordinator |
| --- | --- | --- |
| **CDO** (Chief Design Officer) | Experience strategy, interaction direction, design principles, system consistency, and accessibility review across a flow | A design brief or review with design constraints, key journeys, and experience acceptance criteria |
| **CPO** (Chief Product Officer) | Problem framing, target users, scope, prioritization, product tradeoffs, and success metrics | A prioritized brief with an outcome, scope decisions, acceptance criteria, and a way to measure success |
| **CMO** (Chief Marketing Officer) | Audience segmentation, positioning, value proposition, acquisition channels, and launch messaging | A positioning or launch brief with audience, claims and supporting evidence, channels, and measurement |
| **Visual Designer** | Visual execution, layouts, components, art direction, and assets for the screens or materials in scope | Visual specs or scoped assets with states, hierarchy, responsive behavior, and relevant accessibility checks |
| **UX Writer** | In-product content flows, labels, errors, empty states, onboarding, instructions, and localization notes | A copy deck keyed to surfaces and states, with terminology choices and open questions |
| **UX Researcher** | Research questions, synthesis of supplied evidence, usability evaluation, and study design | Findings tied to evidence, clearly labeled hypotheses and gaps, and suitable research or validation steps |
| **CTO** (Chief Technology Officer) | Technical feasibility, architecture, integration, implementation, and engineering verification | A technical brief or scoped change with tradeoffs, verification results, and remaining risks |

Resolve overlaps by deliverable. The CDO sets the experience direction and the Visual Designer produces the visual work. The CPO prioritizes what to build and the UX Researcher supplies evidence. The CMO owns outward positioning and the UX Writer owns copy users encounter in the product. The CTO owns technical decisions and authorized implementation. Treat role titles as responsibilities within the task and apply the user's existing approval and tool boundaries to each assignment.

## Split the task

1. Identify the requested outcome, deliverables, decision owners, and constraints. Pick the smallest set of specialists that covers the work. Honor explicit role requests and assign a single owner to each deliverable. When the request calls for distinct specialist contributions, dispatch them separately where the host permits, even if they use the same model. Keep a single-scope task direct or give it to one specialist when useful.
2. Record each assignment's role, output, prerequisites, and write scope before dispatch. Run independent assignments in parallel, up to three active workers or the host's lower limit. Start dependent assignments after their inputs arrive. Reuse an existing worker for a follow-up when helpful, and release completed slots if open threads count toward the host's limit. Use a single writer per shared artifact, or give each writer distinct files and let the coordinator integrate them.
3. Give each specialist the assignment, relevant context, approved inputs, concrete deliverable, evidence expectations, and permitted actions. Pass the applicable profile from the table, including its scope and expected result. Have the worker finish its own assignment and return the artifact or findings, evidence, and unresolved decisions to the coordinator. Keep new delegation with the coordinator.
4. Verify each result against its brief and use it as an input to downstream work. Resolve overlaps with the user's requirements, evidence, and technical constraints. Ask the user when a material product decision remains theirs. Integrate the results into the requested deliverable and summarize who contributed, material tradeoffs, and verification.

For example, for an evidence-based onboarding redesign, run UX Researcher synthesis and a preliminary CTO feasibility check in parallel when they have independent inputs. Use those results to narrow scope with the CPO and set a proposed flow with the CDO. Give the Visual Designer and UX Writer that same flow for separate outputs, and return it to the CTO for a specific implementation assessment if requested. If the user also requests a launch plan, give the CMO the agreed audience and supported claims. Use a proposed baseline for reversible planning. Start implementation only when the required decisions and inputs are available and implementation is in scope.

## Choose a model

Honor the user's explicit model, effort, budget, and delegation constraints. Check the current host's delegation tool, model availability, and allowed effort levels. Select by assignment difficulty and required tools. A focused CTO check can use a small model, while a Visual Designer comparing screenshots may benefit from a vision-focused model.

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

Announce the role split briefly before dispatching. Pick the host's available native subagent type for each assignment and send the scoped prompt. For read-only work, use a read-only type where available and state the read-only scope in the prompt. Give each worker only the task context and access it needs within the host's controls.

- **Codex.** Select an advertised type such as `default`, `explorer`, or `worker` that fits the assignment. Pass the advertised `model` and `reasoning_effort` values when the tool exposes them. If `fork_turns` is exposed and overrides require a fresh context, pass `fork_turns: "none"` and include the needed context in the prompt. Account for model or effort pinned by the selected agent definition.
- **Claude Code.** Use the native `Agent` tool with a non-fork subagent. Select an available type such as `general-purpose` and pass a supported alias in `model`. For a required exact version, select an existing subagent pinned to the verified provider ID and leave the invocation alias unset. Pass `effort` when the tool exposes it, or use an existing subagent with the required setting. Per-invocation effort requires Claude Code 2.1.292 or later. Check for overrides and report inherited or default effort if that is what ran.
- If delegation exists but model selection is unavailable, delegate the roles using an allowed default model when the user's constraints permit. If delegation is unavailable or disallowed, apply the relevant profiles in the coordinator sequentially and report them as work done in the main session. Report actual agent dispatches separately from local role-based analysis. Keep routing within the current host and provider.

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
