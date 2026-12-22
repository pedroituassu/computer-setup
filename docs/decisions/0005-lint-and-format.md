# 0005. Lint and format

- Status: Accepted
- Date: 2026-12-21

## Context

I wanted to use linting and formatting for the bash scripts.

## Decision

Use a script that calls `shellcheck` and `shfmt`.

## Alternatives considered

- Native git hook: would be more complex;
- `pre-commit` framework: would be more complex;

## Consequences

`shellcheck` will be used to lint and `shfmt` to formatting.
