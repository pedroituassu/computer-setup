# 3. Directory structure

- Status: Accepted
- Date: 2026-12-20

## Context

Defining how the project's structure should be like helps in developing and keeping the project organized from the very start.

## Decision

The project will be organized by layers:

- `docs/`: project documentation;
- `scripts/`: project development scripts;
- `install/`: archinstall script and guide;
- `packages/`: source of truth of packages to install
- `dotfiles/`: dotfiles for configs;
- `system/`: system settings outside of `$HOME`;
- `lib/`: common bash scripts.
- `packaging/`: things related to packaging the setup;

## Alternatives considered

- Organizing by module: rejected because it would be less convenient to install only dotfiles in other distros

## Consequences

The project will be organized in a clean structure that is cohesive but a single module's files are located in separate directories.
