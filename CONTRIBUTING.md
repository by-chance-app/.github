# Contributing

This guide is the default workflow for every repository in the `by-chance-app` organization. A repository may add its
own rules in its `README.md` or `CLAUDE.md`.

## Who can contribute

The repositories are private. Contributions come from authorized collaborators only.

## Issues

Each repository tracks its own issues. File an issue in the repository where the change lands.

- Search existing issues before opening a new one.
- When the work also needs a change in another repository, open an issue there too and link the two in full form
  (`by-chance-app/<repo>#42`).
- For larger changes, agree on the approach in the issue before writing code.

## Workflow

1. Branch off `main` in the repository itself.
2. Name the branch `<type>/<short-description>`, with a type from [`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md):
   `feat/profile-avatar`, `fix/login-redirect`, `docs/onboarding-guide`.
3. Make one focused change. Add or update tests when behavior changes.
4. Run the repository's documented checks locally (see its `README.md` or `CLAUDE.md`).
5. Open a pull request in the same repository and link its issue: `Closes #<number>` in the same repository,
   `Closes by-chance-app/<repo>#<number>` across repositories.

## Commits

Follow [`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md): Conventional Commits, an imperative subject of at most
72 characters, and a body that explains *why*.

## Pull requests

Keep pull requests small enough to review comfortably. The title is itself a valid commit subject, and the description
includes:

- A summary of what changed and why.
- How the change was tested.
- Screenshots or recordings for user-facing UI changes.
- Any follow-up work or known limitations.

Every CI check must be green before merging. On the free plan, private repositories have no branch protection, so this
is enforced by convention.

## Merging

Every repository merges pull requests with a **merge commit**; squash and rebase merging are turned off. The merge
commit takes the pull request title as its subject and the pull request description as its body, so the title must be
a valid commit subject. Every commit in the pull request also lands on `main` unchanged, so each one must follow
[`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md).

## Coding conventions

- Follow the style, architecture, and tooling already present in the repository.
- Use the project's domain terms, as defined in its glossary, for names in code, issues, and documents.
- Keep unrelated refactors out of feature and bug-fix pull requests.
- Never commit secrets, private keys, credentials, or generated local configuration.
