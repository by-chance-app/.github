# Commit conventions

All `by-chance-app` repositories follow [Conventional Commits 1.0](https://www.conventionalcommits.org/en/v1.0.0/).

## Format

```
<type>(<scope>): <subject>

[body]

[footer]
```

## Types

| Type | Use for |
|---|---|
| `feat` | A new capability or behavior |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `refactor` | A code change that neither fixes a bug nor adds behavior |
| `test` | Adding or correcting tests, with no production change |
| `perf` | A change whose purpose is performance |
| `ci` | CI/CD pipelines (`.github/workflows/`) |
| `chore` | Build, dependencies, tooling, and repository housekeeping |

## Scope

The scope is optional. When present, it names the area the change touches in lower-case kebab-case. There is no fixed
list: reuse the scopes the repository already uses.

```bash
git log --format=%s | grep -oE '^[a-z]+\([^)]+\)' | sort | uniq -c | sort -rn
```

## Rules

1. Subject line at most 72 characters, imperative mood ("add", not "added" or "adds"), no trailing period.
2. The body is optional. When present, its bullets explain *why*, not what — the diff shows the what.
3. Wrap the body at 72 columns.
4. Never add a `Co-Authored-By:` trailer for an AI agent; remove it if a tool inserts one.
5. Reference an issue in the footer: `Closes #42` in the same repository, `Closes by-chance-app/<repo>#42` in another.
6. Breaking changes: add `!` after the type or scope, and a `BREAKING CHANGE:` footer that says how to migrate.
7. Pull requests are merged with a merge commit whose subject is the pull request title, and every commit in the pull
   request lands on `main` unchanged: the title and each commit must be valid. Clean up work-in-progress commits
   before merging.

## Examples

```
feat(profile): let users pick an avatar from the starter set
fix(auth): keep the session after the token refresh
docs: add the local setup guide
```

With a body:

```
ci: check links on every pull request

- Broken relative links went unnoticed until someone clicked them
```
