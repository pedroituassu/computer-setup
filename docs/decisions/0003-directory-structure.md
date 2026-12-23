# 3. Directory structure

- Status: Accepted
- Date: 2026-12-20

## Context

Defining how the project's structure should be like helps in developing and keeping the project organized from the very start.
The project needs to separate installation, packages, user configs, system configs and packaging.
Dotfiles should be usable in other distros, not only Arch.

## Decision

The project will be organized following these rules:

1. First level directories are organized by layers: each one answers a different question.
2. A module has the same name in every layer: `packages/nvim.txt`, `dotfiles/nvim` etc.
3. A directory is created only when it's needed.

These will be the project's directories:

- `docs/`: project documentation.
- `scripts/`: project development scripts.
- `install/`: archinstall script and guide.
- `packages/`: source of truth of packages to install.
- `dotfiles/`: dotfiles for configs.
- `system/`: system settings outside of `$HOME`.
- `lib/`: common bash scripts.
- `packaging/`: PKGBUILDS, including metapackages generated from `packages/`.
- `setup`: setup provisioning script.

## Alternatives considered

- Organizing by module: rejected because it would be less convenient to install only dotfiles in other distros

## Consequences

The project will be organized in a clean structure that is cohesive but a single module's files are located in separate directories.
