# Cursor directory

This directory holds the **Cursor-specific** AI Helper configuration: rules, skills, and agents. It is part of the broader [AI Helper](../README.md) repo, which is used to create and maintain AI helper content for Cursor and other tools.

Copy or link the `.cursor` folder into your project root so Cursor uses it.

## Structure

```
.cursor/
├── rules/      # When to apply which rules (core, backend, frontend)
├── skills/     # Reusable skills (e.g. PR review)
└── agents/     # Agent definitions (e.g. full-feature implementation)
```

## Rules (`.cursor/rules/`)

Rules tell the AI how to write and review code in your project.

| File | When it applies | What it covers |
|------|-----------------|----------------|
| **core.mdc** | Always | Naming (meaningful names, no single-letter vars), functions (≤2 params, no boolean "mode" flags), DRY, error handling, comments, testing, and principles (Scout Rule, KISS, YAGNI). |
| **backend.mdc** | Backend paths (`**/backend/**`, `**/*.server.ts`, `**/api/**`, etc.) | Clean/hexagonal architecture, config, error handling, security, integration testing, CLI and production practices. |
| **frontend.mdc** | Frontend paths (`**/*.tsx`, `**/*.jsx`, `**/frontend/**`, `**/src/components/**`) | React hooks, component design, state, performance, error boundaries, and anti-patterns. |

Rules use Cursor's globs so backend/frontend rules only apply in the right parts of the codebase.

## Skills (`.cursor/skills/`)

Skills are reusable workflows the AI can run for specific tasks.

| Skill | Use when | What it does |
|-------|----------|--------------|
| **pr-review** | You open a PR, share a diff, or ask for a code/PR review | Runs a structured review (core logic, clean code, readability, performance, edge cases, side effects, security, consistency, testing) and outputs findings with file/line and severity (Critical, Important, Suggestion, Note). |

Invoke by asking for a "PR review" or "review this diff" (and similar). The AI will follow the skill's checklist and feedback format.

## Agents (`.cursor/agents/`)

Agents define how the AI behaves for broader workflows.

| Agent | Use when | What it does |
|-------|----------|--------------|
| **full-feature** | You want a complete feature implemented end-to-end ("build a feature", "implement feature") | Clarifies scope, searches the codebase for reuse, plans in steps (data/API → logic → UI → tests), implements with small functions and clear naming, and verifies before finishing. Follows project rules and leaves the codebase in good shape. |

Use by describing the feature and asking for full-feature implementation; the AI will follow the agent's workflow.

## Using this in your project

1. **Copy**  
   From the repo root:
   ```bash
   cp -r cursor/.cursor /path/to/your/project/
   ```

2. **Or symlink** (so updates to ai-helper apply in the project):
   ```bash
   ln -s /path/to/ai-helper/cursor/.cursor /path/to/your/project/.cursor
   ```

3. **Customize**  
   Edit `.mdc` and `SKILL.md` files to match your stack and conventions. Add more rules, skills, or agents as needed.

Once `.cursor` is in your project root, Cursor will use these rules, skills, and agents automatically when you code or ask for reviews and feature implementation.
