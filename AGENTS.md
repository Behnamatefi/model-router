# Model Router repository guide

- `SKILL.md` is the installable artifact and the source of truth for routing behavior. It must work when copied on its own into `model-router/SKILL.md`.
- `README.md` is the user-facing entry point. Keep its install paths and invocation examples aligned with `SKILL.md`. `assets/model-router-cover.jpg` is the README cover.
- For model updates, verify IDs, aliases, effort levels, availability, and tool fields against the official sources linked from `SKILL.md`. Prefer the live host catalog and tool schema when deciding what a session can actually run. Update the model snapshot date when you recheck the routing table.
- Preserve the user's model and budget constraints, the host's delegation permissions, and the coordinator's responsibility for validation when editing routing instructions.
- This is a Markdown-only skill with no build or runtime dependencies. Run `git diff --check` and verify the frontmatter still identifies `model-router`. For changes to installation, test discovery from a temporary project skill directory. For changes to routing, check the affected model and effort pairs against their host and describe what you verified.
