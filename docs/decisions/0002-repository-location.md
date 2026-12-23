# 2. Repository location

- Status: Accepted
- Date: 2026-12-20

## Context

Dotfiles will be links to the files in this repository, so moving the directory would break all the links.

## Decision

The repository will be cloned inside `$HOME/.local/src/computer-setup` to keep the home directory clean.

## Alternatives considered

- Cloning in the home directory: rejected in order to keep the home directory cleaner.

## Consequences

The repository will be in a fixed location which solves the link breaking problem, but it's hidden since it's inside `.local`.
