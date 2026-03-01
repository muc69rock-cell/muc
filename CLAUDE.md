# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is currently **empty** — no source files, language, or framework have been established yet. This CLAUDE.md will be updated as the project is built out.

## Git Conventions

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-assisted work: `claude/<task-description>-<session-id>`

### Commit Messages

Write concise, imperative-mood commit messages:

```
Add user authentication module
Fix null pointer in order processing
Refactor database connection pooling
```

- First line: 50 characters or fewer, imperative mood
- Leave a blank line before any extended description
- Reference issue numbers where applicable: `Fix #42: ...`

### Push Protocol

Always push with tracking:

```bash
git push -u origin <branch-name>
```

If the push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

## AI Assistant Instructions

### Before Making Changes

1. Read relevant files before editing them — never assume file contents
2. Understand the existing code structure before proposing modifications
3. Prefer editing existing files over creating new ones
4. Keep changes minimal and focused on the stated task

### Code Quality

- Avoid over-engineering: only add what the task requires
- Do not add docstrings, comments, or type annotations to code you did not change
- Do not add error handling for scenarios that cannot happen
- Do not create helpers or abstractions for one-time operations
- Do not introduce backwards-compatibility shims for removed code

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities
- Validate input only at system boundaries (user input, external APIs)
- Do not hard-code secrets, credentials, or API keys

### Risky Actions — Always Confirm First

Pause and confirm with the user before:

- Deleting files, branches, or data
- Force-pushing or resetting git history
- Modifying CI/CD pipelines or shared infrastructure
- Sending messages, creating issues/PRs, or taking any action visible to others

## Development Workflow

> This section will be populated once the project stack is established.

### Running Tests

```bash
# To be defined
```

### Linting and Formatting

```bash
# To be defined
```

### Building

```bash
# To be defined
```

## Project Structure

> This section will be populated once source files exist.

```
muc/
└── CLAUDE.md   # This file
```

## Environment Variables

> Document required environment variables here as they are introduced.

| Variable | Description | Required |
|----------|-------------|----------|
| —        | —           | —        |

## Key Dependencies

> List core dependencies and their purposes here as they are added.

---

*Last updated: 2026-03-01. Update this file whenever the project structure, tooling, or conventions change.*
