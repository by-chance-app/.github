# CLAUDE.md — by-chance-app/.github

Conventions of this repository, for people and agents.

## What it is

The organization's default community health files (see [`README.md`](README.md)). GitHub applies them to every
repository that lacks its own copy, which only works while this repository is public.

## Rules

- **This repository is public; every other repository in the organization is private.** Nothing here may describe the
  product, its features, its decisions, or its roadmap, nor cite a private document, issue, or decision by ID, link,
  or path. Keep every file generic to how work is done.
- **The profile is brand only.** [`profile/`](profile/) shows the name, the wordmark, and links to the files here.
  Its artwork is abstract and original: no characters, scenes, screens, or other art taken from private materials,
  no copy that hints at what the product is or does, and no design values (colors, type, spacing) listed as such.
- **Language:** US English (en-US).
- A rule that applies to one repository only belongs in that repository's `README.md` or `CLAUDE.md`, not here.
- **Markdown:** CommonMark, sentence-case headings, lines under 120 characters where practical.

## Tests

No pull request runs the unit tests. They run once a day, on `main`, in the daily build.

## Commits

Follow [`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md).
