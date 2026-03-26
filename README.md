# claude-configs

A collection of Claude configuration files for different development environments. These files are designed to be copied into project roots (or symlinked) to give Claude consistent, project-appropriate behaviour.

## Structure

| File | Scope |
|------|-------|
| `CLAUDE.md` | Universal rules — applies everywhere |
| `web-dev.md` | React, TypeScript, Tailwind projects |
| `backend.md` | Python backend / API projects |
| `data-science.md` | Python data science, notebooks, ML |

## Usage

All environment-specific files **extend** `CLAUDE.md` — they do not replace it. When using an environment-specific config, Claude should be directed to read both files.

### Option 1: Single project, one environment
Copy `CLAUDE.md` and the relevant environment file into your project root and rename the environment file to a second read target, or merge them:

```
cp claude-configs/CLAUDE.md my-project/CLAUDE.md
cp claude-configs/web-dev.md my-project/  # reference in CLAUDE.md or read separately
```

### Option 2: Reference from a project CLAUDE.md
In your project's `CLAUDE.md`, reference this repo's files:

```markdown
# Project CLAUDE.md
See ~/claude-configs/CLAUDE.md for general rules.
See ~/claude-configs/web-dev.md for frontend rules.

## Project-specific additions
...
```

## Philosophy

These configs are built around two core principles:

- **TDD** — tests are written before implementation; they define behaviour, not verify it after the fact.
- **YAGNI** — only build what is needed now; speculative code is a liability.

Formatting is entirely delegated to tools: **Prettier** for JS/TS/JSON/Markdown/CSS, **Ruff** for Python. Style is not a discussion.
