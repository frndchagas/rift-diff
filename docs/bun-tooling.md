# Bun tooling

Development and CI use Bun 1.5.0. Run `bun install --frozen-lockfile` to install the pinned dependencies.

`bun run lint` uses the built-in `bun lint` linter with the existing `.oxlintrc.json`; `oxlint` is no longer a development dependency.

`bun run format` and `bun run format:check` use the built-in `bun fmt` formatter. It reads the existing `.oxfmtrc.json`; Oxfmt is no longer a development dependency.

`bun run typecheck` uses `bun check --no-script`. TypeScript remains installed for declaration generation and editor support.

`bun run test` and `bun run test:extended` use `bun test --parallel` via Bun 1.5's native Vitest compatibility. Vitest remains installed for `test:coverage` and Stryker mutation testing (`test:mutation`).

The package's supported runtime versions remain unchanged.

See the [Bun 1.5 release notes](https://bun.com/blog/bun-v1.5) and [linter documentation](https://bun.com/docs/lint).
