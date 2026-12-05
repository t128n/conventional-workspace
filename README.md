# Conventional workspace

A conventional workspace is a fixed directory layout under the user's home directory. It gives every tool one place to find repositories, durable reference material, and disposable files, so setup scripts and application defaults stop guessing.

This document defines version 1.1.0 for macOS, Linux, and Windows.

## Why this exists

Editors, repository managers, backup tools, and setup scripts each choose their own path. A fixed layout makes those choices explicit: a repository manager can use `Repos` as its root, a backup can skip `Scratch`, and setup can verify conformance.

## Directory layout

Version 1 defines three directories under `~/Workspace` and one binary directory outside it:

```text
~/Workspace/
├── Repos/
├── Resources/
└── Scratch/
~/.local/bin/
```

| Path | Purpose | Lifecycle |
|---|---|---|
| `~/Workspace/Repos` | Git checkouts in `host/owner/repository` order | Durable; never removed automatically |
| `~/Workspace/Resources` | Reference material: documents, decks, assets, fonts, wallpapers | Durable |
| `~/Workspace/Scratch` | Disposable work: experiments, traces, temporary exports | Safe to delete at any time |
| `~/.local/bin` | User executables | Durable; on PATH |

On Windows, home is `%USERPROFILE%`, so `~/.local/bin` is `%USERPROFILE%\.local\bin`.

## Rules for each directory

The rules keep the layout predictable across machines:

- A directory has one purpose. A Git checkout belongs in `Repos`, not `Resources`.
- `Scratch` never holds the only copy of anything. Never back it up and never depend on it.
- `Repos` keeps the `host/owner/repository` layout, so a repository manager maps remote URLs to paths without a database.
- `~/.local/bin` appears once on PATH. Do not add workspace subdirectories to PATH.
- Setup creates missing directories. It never deletes a non-empty directory.
- Removal is explicit. A migration moves or reports; it does not guess.

## What conformance means

A machine conforms to version 1.1.0 when:

- `~/Workspace/Repos`, `~/Workspace/Resources`, and `~/Workspace/Scratch` exist.
- `~/.local/bin` exists and appears on PATH.
- Setup is idempotent: a second run changes nothing.

## Versioning this spec

Version 1.1.0 is the current version. A change to directory names or purposes requires a new version. Implementations state the version they implement.

## Implementations of this spec

[t128n/mise-config](https://github.com/t128n/mise-config) creates the layout and checks conformance during machine setup.

## Using this spec with an agent

The repository ships an agent skill in [SKILL.md](SKILL.md) that maps common artifacts to their directory and lists the rules an agent must follow.
