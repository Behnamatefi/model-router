# Model Router

![An amber signal reaches a glass switch and branches into three paths.](assets/model-router-cover.jpg)

Model Router is a single-file skill for Codex and Claude Code. It divides product, design, research, marketing, and engineering tasks among seven specialist agents and picks a model and reasoning effort for each assignment.

The seven roles are CDO, CPO, CMO, Visual Designer, UX Writer, UX Researcher, and CTO. The coordinator runs independent assignments in parallel, passes findings to the specialists who need them, and checks the combined result. See the [role definitions and routing workflow](SKILL.md#specialist-agents).

Model selection applies to delegated work when the host supports it. The current chat keeps its selected model and coordinates the work. The router respects your model, budget, and delegation preferences and falls back to models available in your environment.

## Install

Download [SKILL.md](SKILL.md) into one of the locations below. Keep the folder name `model-router` and replace any earlier installation so your host discovers a single copy. For a terminal install on macOS or Linux, run the block for your host.

**Codex**

```sh
router_dir="$HOME/.agents/skills/model-router"
mkdir -p "$router_dir" && curl -fsSL https://raw.githubusercontent.com/Behnamatefi/model-router/main/SKILL.md -o "$router_dir/SKILL.md"
```

**Claude Code**

```sh
router_dir="$HOME/.claude/skills/model-router"
mkdir -p "$router_dir" && curl -fsSL https://raw.githubusercontent.com/Behnamatefi/model-router/main/SKILL.md -o "$router_dir/SKILL.md"
```

## Use it

- In Codex, try `$model-router add CSV export and verify the tests`.
- In Claude Code, try `/model-router add CSV export and verify the tests`.

Use a fresh session if the skill is missing from the picker. For project-local installation paths, supported releases, and fallback rules, see [SKILL.md](SKILL.md). For repository maintenance, see [AGENTS.md](AGENTS.md).
