# AI Helper

This repo is for **creating and maintaining AI helper** configs for [Cursor](https://cursor.com) and other AI-powered tools. It provides rules, skills, and agents so assistants behave consistently and follow clean-code and engineering best practices.

**Currently included:**

- **Cursor** — rules, skills, and agents in the `cursor/` directory (see [cursor/README.md](cursor/README.md)).

Other tools can be added in their own top-level directories (e.g. `vscode/`, CLI configs, etc.) as the repo grows.

Use this repo to:

- **Create and edit** AI helper content for Cursor (and later other tools).
- **Standardize** how the AI writes and reviews code (naming, functions, style, error handling).
- **Guide** full-feature implementation and PR reviews with structured workflows.
- **Apply** context-aware rules for backend, frontend, and core concerns.

## What's inside

| Path | Purpose |
|------|--------|
| `cursor/` | Cursor-specific AI helper: rules, skills, and agents. Copy or link into your Cursor project. |
| `cursor/.cursor/rules/` | Project rules (core, backend, frontend) that the AI follows when editing code. |
| `cursor/.cursor/skills/` | Reusable skills (e.g. PR review) the AI can invoke for specific tasks. |
| `cursor/.cursor/agents/` | Agent definitions (e.g. full-feature) for end-to-end workflows. |

See **[cursor/README.md](cursor/README.md)** for a detailed description of the Cursor directory and how to use it.

## Quick start (Cursor)

1. **Copy the Cursor config** into your project:
   ```bash
   cp -r cursor/.cursor /path/to/your/project/
   ```
   Or symlink if you prefer:
   ```bash
   ln -s /path/to/ai-helper/cursor/.cursor /path/to/your/project/.cursor
   ```

2. **Use Cursor as usual.** Rules apply when the AI edits files; invoke skills/agents when you want PR review or full-feature implementation (e.g. "review this PR" or "implement this feature end-to-end").

## License

This project is open source under the [MIT License](LICENSE). You may use, copy, modify, and distribute it under the terms of that license.
