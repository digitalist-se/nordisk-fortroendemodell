# Contributing to FormSurf

Thanks for your interest in contributing. FormSurf is the framework
behind [Nordisk förtroendemodell för AI-system](https://fortroendemodellen.dataportal.se/),
a self-assessment service developed jointly by Digg, Digdir, and DVV.
This repository is a public mirror of the internal Digitalist codebase;
external contributions are welcome and will be reviewed and merged
upstream.

## Before you start

- **Small fixes** (typos, obvious bugs, documentation): open a pull
  request directly.
- **Anything larger** (new features, refactors, dependency changes,
  changes to forms or analysis pipelines): please open an issue first
  describing the proposed change. This avoids wasted work if the change
  doesn't fit the upstream roadmap.
- **Security issues**: do not open a public issue. See
  [SECURITY.md](./SECURITY.md).

## Development setup

See the [Quickstart](./README.md#quickstart) in the main README for
prerequisites and the local stack. In short:

```bash
pnpm install:all
docker compose up -d
pnpm -C formsurf ingest
pnpm dev
```

Per-workspace details live in [`formsurf/README.md`](./formsurf/README.md)
and [`livekit-service/README.md`](./livekit-service/README.md).

## Coding standards

- **Formatting and linting** are handled by [Biome](https://biomejs.dev/).
  Run `pnpm lint` before committing; do not hand-format around the
  linter.
- **TypeScript** is strict. Do not silence errors with `@ts-ignore`; use
  `@ts-expect-error` with a comment if a suppression is unavoidable.
- **Server-side error handling** uses [Effect-TS](https://effect.website/).
  See `.claude/skills/effect-ts/` for the patterns we follow.
- **No barrel files** (index re-exports) — import from the source.
- **No dark-mode classes** until the design system provides dark-mode
  colours.
- **AI providers**: embedding and rerank must use a European provider
  (Mistral). Do not introduce Cohere, Jina, or OpenAI for those paths.

For the full list of project conventions, see [`CLAUDE.md`](./CLAUDE.md).

## Tests

Run the relevant test suites for the area you touched:

```bash
pnpm lint
pnpm typecheck
pnpm -C formsurf test           # unit
pnpm -C formsurf test:integration   # integration (real ChromaDB + Valkey)
pnpm -C formsurf test:e2e       # Playwright end-to-end
pnpm -C livekit-service test
pnpm test:smoke                 # cross-service smoke tests
```

PRs that change behaviour without adding or updating a test will
typically be asked to add one.

## Commit messages

Keep commit messages descriptive and scoped. We don't enforce a strict
convention, but the following form works well:

```
area: short imperative summary (under 72 chars)

Optional body explaining the why, with hard wrapping at ~72 chars.
Reference issues with `Refs #123` or `Closes #123`.
```

Examples of `area`: `formsurf`, `livekit`, `docs`, `ci`, `analysis`,
`rag`, `i18n`.

## Pull requests

- Use the [PR template](./.github/PULL_REQUEST_TEMPLATE.md). Fill in the
  summary, changes, and testing sections.
- Keep PRs focused — one logical change per PR. Refactors, formatting,
  and feature work should be separate PRs where practical.
- Link the related issue.
- Make sure CI is green before requesting review.
- Be patient: review tempo is governed by Digitalist's commitments to
  the partner agencies behind Förtroendemodellen.

## Licensing of contributions

By submitting a contribution you agree that your work is licensed under
the [MIT License](./LICENSE), the same licence as the rest of the
project. Third-party code added to the repository must use a licence
compatible with our policy in
[`docs/LICENSE-EXCEPTIONS.md`](./docs/LICENSE-EXCEPTIONS.md). Run
`pnpm licenses list` before adding new dependencies.

## Translations

FormSurf supports Swedish, English, Danish, Norwegian, Icelandic, and
Finnish via `next-intl`. Locale files live under
`formsurf/src/messages/`. When changing user-facing strings, update at
least the Swedish and English files; other locales can follow as
translators are available.

## Questions

Open a GitHub Discussion or an issue tagged `question`. For
coordination on larger workstreams, mention the maintainers listed in
the [README](./README.md#maintainers).
