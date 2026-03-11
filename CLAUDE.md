# CLAUDE.md — AI Assistant Guide for Main-Repository

This file provides context and conventions for AI assistants (such as Claude Code) working in this repository. Keep this file updated as the project evolves.

---

## Repository Overview

- **Owner**: fitzysai-tennis
- **Repository**: Main-Repository
- **Status**: Initial setup — no source code committed yet
- **Primary branch**: `main` (or `master`)
- **Remote**: `http://local_proxy@127.0.0.1:33473/git/fitzysai-tennis/Main-Repository`

> **Note for AI assistants**: This repository was empty at the time this file was created (2026-03-11). Update this section once the project has a defined purpose, language, and structure.

---

## Git Workflow

### Branch Naming Conventions

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Documentation: `docs/<short-description>`
- Claude-initiated branches: `claude/<task-description>-<session-id>`

### Commit Guidelines

- Use clear, imperative commit messages (e.g., `Add authentication module`, not `added auth`)
- Reference issue numbers when applicable: `Fix login timeout (#42)`
- Keep commits focused — one logical change per commit
- Never commit secrets, credentials, `.env` files, or large binaries

### Push Protocol

- Always push with: `git push -u origin <branch-name>`
- Branch names starting with `claude/` are reserved for AI assistant branches
- Never force-push to `main`/`master` without explicit permission
- If push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

---

## Development Workflow

### Getting Started

> These commands will be defined once the project technology stack is chosen.

```bash
# Example for a Node.js project:
npm install          # Install dependencies
npm run dev          # Start development server
npm test             # Run tests
npm run build        # Build for production

# Example for a Python project:
pip install -r requirements.txt
python -m pytest
python main.py
```

### Environment Variables

- Never commit `.env` files — add them to `.gitignore`
- Document all required environment variables in a `.env.example` file
- Load secrets from environment, not from code

---

## Code Conventions

### General Principles

- Prefer simple, readable code over clever one-liners
- Avoid over-engineering — implement only what is needed now
- Do not add extra comments, docstrings, or type annotations to code you didn't change
- Do not add error handling for scenarios that cannot realistically occur
- Delete unused code rather than commenting it out

### Security

- Validate all user input at system boundaries
- Sanitize data before rendering to prevent XSS
- Use parameterized queries to prevent SQL injection
- Avoid exposing internal stack traces to end users
- Follow OWASP Top 10 guidelines

### File Organization

> Update this section when the project structure is established.

```
Main-Repository/
├── CLAUDE.md          # This file — AI assistant guide
├── README.md          # Human-facing project documentation
├── .gitignore         # Files to exclude from version control
├── .env.example       # Template for environment variables
└── src/               # Source code (to be defined)
```

---

## Testing

> Define test framework and commands once the stack is chosen.

- Write tests for all new functionality
- Do not delete or bypass existing tests without understanding why they exist
- Ensure all tests pass before pushing to a shared branch

---

## CI/CD

> Document CI/CD pipeline details here once configured (e.g., GitHub Actions, GitLab CI).

- All pushes should pass automated checks
- PRs require passing CI before merge (once configured)

---

## Working with AI Assistants (Claude Code)

### What AI Assistants Should Do

- Read existing files before making changes
- Make minimal, focused changes — avoid refactoring code that wasn't asked about
- Confirm before taking irreversible or high-blast-radius actions (deleting files, force-pushing, dropping data)
- Use the `claude/<description>-<session-id>` branch format for all AI-initiated development
- Keep this `CLAUDE.md` file updated as the project evolves

### What AI Assistants Should Avoid

- Guessing or fabricating URLs, credentials, or configuration values
- Committing `.env` files or secrets
- Adding unnecessary abstractions, helpers, or future-proofing
- Using `--no-verify` to skip hooks without explicit user permission
- Amending published commits (create new commits instead)

### Updating This File

When significant changes occur — new dependencies, new architecture decisions, new test frameworks, new conventions — update this file to reflect the current state. This keeps it accurate and useful for future AI sessions.

---

## Contact & Resources

- **GitHub Issues**: Use the repository's issue tracker for bug reports and feature requests
- **Feedback on Claude Code**: https://github.com/anthropics/claude-code/issues

---

*Last updated: 2026-03-11*
