# 3. Directory structure

- Status: Accepted
- Date: 2026-12-20

## Context

I needed to define how the project's structure would be like.

## Decision

The project will be organized by layers:

- `docs/`: project documentation;
- `install/`: archinstall script and guide;
- `packages/`: things related to metapackages and list of packages used in the setup;
- `dotfiles/`: dotfiles of the used apps;
- `system/`: system settings;
- `packaging/`: things related to packaging the setup;
- `lib/`: common bash scripts.

## Alternatives considered

- Organizing by module: rejected because it would be less convenient to install only dotfiles in other distros

## Consequences

The project will be organized in a clean structure that is cohesive but a single module's files are located in separate directories.
