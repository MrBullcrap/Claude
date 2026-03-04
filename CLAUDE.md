# CLAUDE.md — AI Assistant Guide for MrBullcrap/Claude

This file provides context and instructions for AI assistants (Claude Code and others) working in this repository. Keep this file up to date as the project evolves.

---

## Repository Overview

**Repository**: `MrBullcrap/Claude`
**Default branch**: `main`
**Purpose**: Currently in early initialization stage. Only a root `README.md` exists.

This repository is managed via Claude Code on the web, hosted through a local Git proxy at `127.0.0.1:65096`.

---

## Repository Structure

```
Claude/
└── README.md        # Project root README (stub: "# Claude")
```

> As the project grows, update this section to reflect new directories and files.

---

## Git Workflow

### Branch Naming

Claude Code feature branches follow a strict naming convention:

```
claude/<short-description>-<SESSION_ID>
```

Examples:
- `claude/add-claude-documentation-CKQ1O`
- `claude/fix-auth-bug-XYZ12`

**Rules:**
- Always develop on the designated `claude/` branch for the current session.
- Never push to `main` directly.
- Branch names must start with `claude/` and end with the matching session ID — the remote will reject pushes that don't conform (HTTP 403).

### Commit Messages

Use clear, descriptive commit messages in imperative mood:

```
Add CLAUDE.md with codebase documentation
Fix null pointer in user auth flow
Refactor data pipeline to use streaming
```

Avoid vague messages like `fix`, `update`, or `wip`.

### Push Protocol

```bash
# Always use -u to set upstream tracking
git push -u origin claude/<description>-<SESSION_ID>
```

On network failure, retry with exponential backoff: 2s → 4s → 8s → 16s (up to 4 retries).

### Pull / Fetch

```bash
# Prefer fetching specific branches
git fetch origin <branch-name>
git pull origin <branch-name>
```

---

## Development Conventions

### General Principles

- **Minimal changes**: Only modify what is directly requested or clearly necessary.
- **No over-engineering**: Don't add abstractions, helpers, or utilities for one-time use.
- **No speculative features**: Don't add error handling, fallbacks, or configurations for hypothetical future scenarios.
- **No unnecessary files**: Prefer editing existing files over creating new ones.
- **No backwards-compatibility shims**: If something is unused, delete it completely.

### Code Style

Until a language/framework is established in this repository, follow these general defaults:

- Use consistent indentation (prefer spaces, 2 or 4 depending on language conventions).
- Keep functions small and focused on a single responsibility.
- Avoid inline comments except where logic is non-obvious.
- Do not add docstrings or type annotations to code you didn't change.

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities.
- Only validate at system boundaries (user input, external APIs) — trust internal code guarantees.
- Never commit secrets, credentials, `.env` files, or API keys.

---

## AI Assistant Instructions

### When Implementing Changes

1. Read existing files before modifying them.
2. Understand the existing code before suggesting changes.
3. Commit changes with descriptive messages.
4. Push to the designated `claude/` branch for the session.
5. Do not push to `main` or any other branch without explicit permission.

### When Answering Questions

- Research the codebase thoroughly before responding.
- Reference specific file paths and line numbers when pointing to code.
- Keep responses concise and focused.

### Risky Actions — Always Confirm First

The following require explicit user confirmation before proceeding:

- Deleting files or branches
- Force-pushing (`--force`)
- `git reset --hard`
- Dropping or modifying shared infrastructure
- Pushing to `main`
- Sending messages or creating PRs/issues on behalf of the user

A user approving an action once does **not** authorize it in all future contexts.

### Out of Scope

- Do not generate or guess URLs unless clearly related to programming tasks.
- Do not use emojis unless the user explicitly requests them.
- Do not create documentation files (like README, CHANGELOG) unless explicitly asked.

---

## Updating This File

Whenever the repository gains new structure — new directories, languages, frameworks, tooling, CI/CD pipelines, or conventions — update the relevant sections of this file. Keep the "Repository Structure" tree and "Development Conventions" sections accurate.

---

*Last updated: 2026-03-04*
