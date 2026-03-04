# CLAUDE.md

This file provides guidance for AI assistants (like Claude) working in this repository.

## Project Overview

**Personal-Project** is a newly initialized repository by thisisRiley. It currently contains only a README placeholder and has no source code, dependencies, or framework setup yet.

- **Repository:** thisisRiley/Personal-Project
- **Remote:** configured via local proxy at `127.0.0.1:19343`
- **Status:** Initial state — no language, framework, or tooling has been chosen yet

## Repository Structure

```
Personal-Project/
└── README.md       # Project title only
```

As the project grows, this file should be updated to reflect new directories, entry points, and conventions.

## Git Workflow

### Branches

- `master` — stable base branch
- `claude/<description>-<session-id>` — branches used by Claude for AI-assisted changes

### Commit Conventions

Use clear, imperative commit messages:

```
Add user authentication module
Fix null pointer in data parser
Update README with setup instructions
```

Avoid vague messages like `fix stuff` or `changes`.

### Push Instructions

Always push with upstream tracking:

```bash
git push -u origin <branch-name>
```

Branch names for Claude sessions must follow the pattern `claude/<description>-<session-id>` to avoid 403 errors on push.

## Development Guidelines

Since no stack has been chosen yet, these are general conventions to follow as the project evolves:

### When Adding a New Language/Framework

1. Create an appropriate `.gitignore` before committing any generated files.
2. Add a dependency manifest (`package.json`, `requirements.txt`, `Cargo.toml`, etc.).
3. Document setup steps in `README.md`.
4. Update this `CLAUDE.md` with language-specific conventions, build commands, and test instructions.

### Code Style

Until a linter/formatter is configured:

- Prefer consistency with whatever style is already present in the file being edited.
- Do not reformat code outside the scope of a change.
- Avoid adding unnecessary comments, docstrings, or type annotations to untouched code.

### Testing

No test framework is configured yet. When one is added:

- Document the test command here (e.g., `npm test`, `pytest`, `cargo test`).
- Always run tests before committing.
- Do not commit code that breaks existing tests.

### Environment Variables

No `.env` or secrets are present. When environment config is needed:

- Add a `.env.example` with placeholder values (never real secrets).
- Ensure `.env` is listed in `.gitignore`.

## Working with Claude

### What Claude Should Do

- Read existing code before modifying it.
- Keep changes minimal and focused on what was requested.
- Prefer editing existing files over creating new ones.
- Update this `CLAUDE.md` when new conventions, tools, or structures are established.
- Commit and push work on the designated `claude/` branch, not `master`.

### What Claude Should Avoid

- Pushing directly to `master` without explicit permission.
- Adding unrequested features, refactors, or abstractions.
- Deleting or overwriting files without confirming intent.
- Using `--no-verify`, `--force`, or other safety-bypassing git flags unless explicitly asked.

## Updating This File

This file should be updated whenever:

- A language or framework is chosen and added.
- A build, test, or lint workflow is configured.
- New directory structure or architectural patterns are established.
- New team conventions are agreed upon.
