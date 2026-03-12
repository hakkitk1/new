# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working with
this repository.

---

## Repository Overview

This is a **new, empty repository** (`hakkitk1/new`). No application code has
been committed yet. This CLAUDE.md serves as the foundational document for
development conventions, workflows, and standards that should be followed as the
project grows.

---

## Repository Structure

```
/
├── CLAUDE.md          # This file – AI assistant guidance
└── (project files to be added)
```

As the project evolves, update this section to reflect the actual layout (e.g.
`src/`, `tests/`, `docs/`, config files, etc.).

---

## Development Workflow

### Branching Strategy

- **`main`** – stable, production-ready code. Never commit directly.
- **`dev`** (or `develop`) – integration branch for in-progress work.
- **Feature branches** – `feature/<short-description>`
- **Bug-fix branches** – `fix/<short-description>`
- **Claude AI branches** – must follow the pattern `claude/<descriptor>-<session-id>`

### Creating & Pushing a Branch

```bash
git checkout -b feature/my-feature
# ... make changes ...
git add <files>
git commit -m "feat: describe the change"
git push -u origin feature/my-feature
```

### Commit Message Convention (Conventional Commits)

Use the [Conventional Commits](https://www.conventionalcommits.org/) format:

```
<type>(<optional scope>): <short summary>

[optional body]

[optional footer(s)]
```

Common types:

| Type       | When to use                              |
|------------|------------------------------------------|
| `feat`     | New feature                              |
| `fix`      | Bug fix                                  |
| `docs`     | Documentation only                       |
| `style`    | Formatting, no logic change              |
| `refactor` | Code restructure without behavior change |
| `test`     | Adding or updating tests                 |
| `chore`    | Tooling, deps, config                    |
| `ci`       | CI/CD pipeline changes                   |

**Examples:**
```
feat(auth): add JWT refresh token support
fix(api): handle null response from payment gateway
docs: update CLAUDE.md with project structure
```

---

## Key Conventions

### General Coding Standards

- Prefer **clarity over cleverness** – write code that is easy to read and
  review.
- Keep functions and modules **small and single-purpose**.
- Avoid unnecessary abstractions – only create helpers when they are used in
  more than one place.
- Do not add error handling for scenarios that cannot happen; trust framework
  guarantees.
- Validate inputs only at **system boundaries** (user input, external APIs).
- Do not add docstrings, comments, or type annotations to code you did not
  change.

### Security

- Never commit secrets, credentials, API keys, or `.env` files.
- Sanitize all user-supplied input before using it in queries, shell commands,
  or rendered output (prevent SQL injection, XSS, command injection).
- Follow OWASP Top 10 guidelines.

### Dependencies

- Pin dependency versions in lock files (`package-lock.json`, `poetry.lock`,
  `requirements.txt`, etc.).
- Review new dependencies for maintenance status, license compatibility, and
  security advisories before adding them.

---

## Testing

- Write tests alongside new features, not as an afterthought.
- Tests should be **isolated** – no shared mutable state between test cases.
- Follow the Arrange–Act–Assert (AAA) pattern.
- Aim for meaningful coverage of business logic; avoid testing implementation
  details.

Run tests before pushing:
```bash
# Replace with the actual test command for the chosen stack
npm test          # Node.js / JavaScript
pytest            # Python
go test ./...     # Go
```

---

## CI/CD

No CI pipeline has been configured yet. When one is added:

- Document the pipeline here (e.g. GitHub Actions, GitLab CI).
- List the required environment variables and secrets.
- Describe how deployments are triggered (manual, on merge to `main`, etc.).

---

## Environment Setup

No language or framework has been chosen yet. When the stack is decided, update
this section with:

1. Prerequisites (runtime version, package manager, etc.)
2. Installation steps (`npm install`, `pip install -r requirements.txt`, etc.)
3. Environment variable configuration (`.env.example` pattern).
4. How to start a local development server.

---

## AI Assistant Instructions

When working in this repository, Claude (or any other AI assistant) should:

1. **Read this file first** before making any changes.
2. **Develop on the designated branch** – never push directly to `main`.
3. **Follow Conventional Commits** for all commit messages.
4. **Keep changes minimal and focused** – do not refactor unrelated code,
   add unsolicited features, or over-engineer solutions.
5. **Do not commit secrets** – check diffs carefully before staging.
6. **Update this file** when significant structural or convention changes are
   made to the project.
7. **Ask before destructive actions** – `git reset --hard`, force-push,
   dropping data, deleting branches.
8. **Prefer dedicated tools** over raw shell commands where available (e.g. use
   the Read/Edit/Write tools rather than `cat`/`sed`/`awk`).

---

## Useful Commands

```bash
# Check current status
git status

# View recent history
git log --oneline -10

# Create and switch to a new branch
git checkout -b feature/my-feature

# Push a branch for the first time
git push -u origin feature/my-feature

# Pull latest changes from a branch
git pull origin main
```

---

## Updating This File

This document should evolve with the project. Update it whenever:

- The project structure changes significantly.
- A new language, framework, or major library is adopted.
- New tooling (linters, formatters, CI steps) is introduced.
- Team conventions are established or revised.
