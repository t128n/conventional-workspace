---
name: conventional-workspace
description: "Places files under the conventional workspace layout: repositories in Repos, durable material in Resources, disposable work in Scratch, and executables in ~/.local/bin. Use when deciding where a repository, resource, or temporary artifact belongs, setting up a machine, or checking workspace conformance."
---

# Conventional workspace

Apply version 1.1.0 of the conventional workspace layout. The full specification lives in `README.md`.

## Place an artifact

| Artifact | Location | Example |
|---|---|---|
| Git checkout | `~/Workspace/Repos/<host>/<owner>/<repo>` | `~/Workspace/Repos/github.com/t128n/mise-config` |
| Durable reference material | `~/Workspace/Resources/<topic>/` | `~/Workspace/Resources/talks/` |
| Disposable work | `~/Workspace/Scratch/<task>/` | `~/Workspace/Scratch/debug-issue-42/` |
| User executable | `~/.local/bin/<name>` | `~/.local/bin/link` |

## Create the layout

On macOS and Linux:

```sh
mkdir -p ~/Workspace/{Repos,Resources,Scratch} ~/.local/bin
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\Workspace\Repos","$HOME\Workspace\Resources","$HOME\Workspace\Scratch","$HOME\.local\bin" | Out-Null
```

Adding `~/.local/bin` to PATH is a shell or user environment change, separate from creating the directory.

## Workflow

Follow these steps:

1. Classify the artifact by lifecycle: durable, disposable, or executable.
2. Choose the directory from the table.
3. Create the directory only when it is missing.
4. Place the artifact, keeping repository paths in `host/owner/repository` order.
5. Report the final path.

## Rules

Apply these rules:

- One purpose per directory. Do not put a checkout in `Resources` or `Scratch`.
- `Scratch` never holds the only copy. Do not back it up and do not depend on it.
- Do not add workspace subdirectories to PATH. Only `~/.local/bin` belongs there.
- Do not delete a non-empty directory. Report it instead.
- Keep setup idempotent: a second run changes nothing.

## Check conformance

A machine conforms when the three workspace directories exist, `~/.local/bin` exists on PATH, and a second setup run changes nothing.

## Reference

The specification is [README.md](README.md).
