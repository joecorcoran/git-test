# DOC.md

## What this repo is used for

This repository (`git-test`) is a lightweight sandbox for experimenting with
and testing Git (and Git-compatible tooling, such as Jujutsu/`jj`) workflows.
It intentionally contains minimal, mostly empty content — the value of the
repo lies in exercising version-control operations rather than in any
application code or documentation it holds.

Typical uses include:

- Trying out Git commands (branching, merging, rebasing, history rewriting,
  etc.) without risk to a real project.
- Verifying that tooling, scripts, or automation correctly interact with a
  Git repository (cloning, committing, pushing/pulling, diffing, etc.).
- Testing integrations between Git and other version-control systems, such
  as Jujutsu (`jj`), which is also initialized in this repository.
- Reproducing and debugging version-control edge cases in an isolated,
  disposable environment.

Because this is a test repository, its contents (e.g. `file.txt`,
`file2.txt`) are placeholders and are not meant to represent real project
files.
