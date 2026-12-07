# Contributing to v8-torque-viewer

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening an issue or
pull request.

## Setup

This is an Angular application managed with [Bun](https://bun.sh).

```sh
bun install
```

Start the development server and open `http://localhost:4200/`:

```sh
bun run start
```

## Checks

```sh
bun run test
bun run build
```

`bun run test` runs the unit tests with Vitest through `ng test`, and
`bun run build` runs `ng build`.

The repository configures oxlint in `.oxlintrc.json` and oxfmt in
`.oxfmtrc.json`. Keep changes consistent with those settings.

## Code style

Follow the Angular and TypeScript guidelines in
[`.claude/CLAUDE.md`](.claude/CLAUDE.md). It requires standalone components,
signals for state, native control flow in templates, `input()` and `output()`
functions, and `inject()` for services.

## Pull requests

Target `main` and fill in the pull request template.

## Security

Report vulnerabilities as described in [SECURITY.md](SECURITY.md). Do not open
a public issue for a security problem.
