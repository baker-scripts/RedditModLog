# Contributing

## Development

Run `pre-commit install` once per clone to install the commit and push hooks.

- Commit hooks run lint, format, and type checks, matching CI.
- Push hooks run the tests, matching CI.
- Run everything with `pre-commit run --all-files --hook-stage pre-push`.
