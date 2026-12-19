# mdts contributor instructions

## Repository structure

- `packages/cli/`: Node + Effect CLI (`mdts`) and diagnostic formatting tests
- `packages/core/`: config loading, programmatic compile/build/lint/preview, Comark exports, and integration tests
- `packages/vite/`: authoring API, TypeScript compiler-API extraction, and Vite plugin
- `examples/mdts-example/`: workspace consumer exercising public packages only
- `specs/`: FSL 5 formal specifications (`specs/workflow-lifecycle.fsl`)

## Development commands

Run from the repository root in `nix develop` (or `eval "$(nix print-dev-env .#ci)"` for non-interactive runs).
Use Vite+ (`vp`); do not use `npx` or `bunx`. Define tasks in `vite.config.ts` with `dependsOn`.

- Install: `vp install --frozen-lockfile`
- Format and fix: `vp run fix`
- Static check (format, lint, types): `vp run check`
- Tests: `vp run test`
- Build packages & example: `vp run w:pack`, `vp run --filter mdts-example build`
- Full validation: `vp run ci` (use `vp run --no-cache ci` for an uncached run) and `vp run npm:check`

Keep temporary artifacts in ignored `tmp/` and remove temporary TypeScript consumers before whole-project checks.

## Architecture

- Keep dependencies one-way: `@mdts/cli -> @mdts/core -> @mdts/vite`. Core must not depend on CLI.
- `@mdts/cli` is executable-only and owns argv, cwd, stderr formatting, exit codes, and preview server lifetime; `@mdts/core` returns structured values/errors.
- Keep `compileMarkdownDocuments` and `lintMarkdown` non-destructive in memory; `compileResolvedMarkdownDocuments` borrows a supplied Vite server without closing it; only `buildMarkdown` replaces the output directory.
- Core workflows own Vite root, input, output, and internal plugins (`configFile: false`) and ignore external `vite.config.ts`.
- Keep Effect pinned to `4.0.0-beta.65`, bundle its platform runtime in core/CLI with `THIRD_PARTY_NOTICES.md`, and keep shared versions in the workspace catalog.
- Publish `@mdts/vite`, `@mdts/core`, and `@mdts/cli` as public npm packages with built `dist/` artifacts via `.github/workflows/publish.yml` (shared `@main` actions, Trusted Publishing, no manual tarball staging). Keep root and example private.

## Task-specific documentation

- CLI usage and options: [packages/cli/README.md](packages/cli/README.md)
- Core programmatic API and authoring: [packages/core/README.md](packages/core/README.md)
- Vite plugin integration: [packages/vite/README.md](packages/vite/README.md)
- Shared template configuration baseline: [docs/template-configuration.md](docs/template-configuration.md)
- Formal workflow contract: [specs/workflow-lifecycle.fsl](specs/workflow-lifecycle.fsl)
