# Bun tooling

Development and CI use Bun 1.4.4. Run `bun install --frozen-lockfile` to install the pinned dependencies.

`bun run format` and `bun run format:check` use the built-in `bun fmt` formatter. It reads the existing `.oxfmtrc.json`; Oxfmt is no longer a development dependency.

`bun run typecheck` uses `bun check --no-script`. TypeScript remains installed for declaration generation and editor support. The package's supported runtime versions remain unchanged.

See the [Bun 1.4.4 release notes](https://bun.com/blog/bun-v1.4.4) and [formatter documentation](https://bun.com/docs/format).
