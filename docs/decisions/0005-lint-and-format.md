# 5. Lint and format

- Status: Accepted
- Date: 2026-12-21

## Context

Use of linting and formatting for the bash scripts because bash has many silent pitfalls and consistent formatting eases review.

## Decision

Use a script that calls `shellcheck` and `shfmt`.

## Alternatives considered

- Native git hook: would be inside `.git/hook`, which is not versioned;
- `pre-commit` framework: would add Python as a dependecy;

## Consequences

`shellcheck` will be used to lint and `shfmt` to formatting. However, it's manual and can be forgotten. A hook or CI may be added later.
