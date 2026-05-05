# FormSurf — Förtroendemodellen

FormSurf is an AI-assisted forms framework. It pairs structured form
definitions (Zod + React Hook Form) with a streaming chat assistant, an
optional voice agent, and a RAG-backed knowledge layer so users can fill
out complex forms by typing, talking, or asking the form to explain
itself. Forms can also produce a structured analysis report — the
included AI Risk Assessment form, for example, runs a multi-phase
generation pipeline that returns a citable, source-referenced report.

## About Förtroendemodellen

[Nordisk förtroendemodell för AI-system](https://fortroendemodellen.dataportal.se/)
is a self-assessment service that supports organisations — primarily in
the public sector — in delivering AI-based services ethically,
responsibly, and transparently. It helps organisations assess their own
competence in developing and deploying AI systems, evaluate whether
specific AI applications meet ethical and responsible standards, and
ensure adequate transparency around those systems.

The service is developed jointly by **Digg** (Myndigheten för digital
förvaltning, Sweden), **Digdir** (Digitaliseringsdirektoratet, Norway),
and **DVV** (Myndigheten för digitalisering och befolkningsdata,
Finland). The beta version was funded by the Nordic Council of Ministers
(Nordiska ministerrådet). The live service is currently in beta.

FormSurf is the underlying framework that powers the service.

## Status

This is an early public release. The framework is in production
internally; the public extraction is still being stabilised. Expect
rough edges, especially around extension points, deployment outside
Upsun, and English-first defaults.

This repository is a public mirror of the internal Digitalist codebase.
It was seeded with a single squashed `Initial commit`, so the upstream
Git history is not preserved here; ongoing changes will be synchronised
periodically going forward. Pull requests from outside contributors are
welcome and will be reviewed and merged upstream, though release tempo
is governed by Digitalist's commitments to the partner agencies.

## Repository layout

```text
.
├── formsurf/             # Next.js 16 application — chat, forms, RAG
│   ├── src/              # App Router, components, Effect services
│   ├── docs/             # App-level architecture notes
│   └── scripts/          # Knowledge ingestion CLI
├── livekit-service/      # LiveKit Agents worker — voice mode (Node.js)
│   └── src/              # Agent entry, FormsurfLLM proxy, TTS transforms
├── docs/                 # Cross-cutting docs (PRD, architecture, deploy)
│   ├── ARCHITECTURE.md
│   ├── PRD.md
│   ├── VOICE-INTEGRATION.md
│   ├── ACCESSIBILITY.md
│   ├── LICENSE-EXCEPTIONS.md
│   └── deploy/
│       └── upsun.md
├── chroma/               # ChromaDB Upsun app definition (source root)
├── tests/                # Cross-service smoke tests
├── .github/              # Issue/PR templates, CODEOWNERS, workflows
├── .upsun/               # Upsun deployment configuration
├── docker-compose.yml    # Local backing services (Chroma, Valkey, …)
├── docker-compose.test.yml
├── CLAUDE.md             # Primer for AI-assisted development workflows (Claude Code)
├── CONTRIBUTING.md       # How to contribute, coding standards, PR process
├── SECURITY.md           # Security policy and vulnerability disclosure
├── LICENSE               # MIT
└── NOTICE                # Third-party attributions
```

## Quickstart

Prerequisites: **Node.js 24+**, **pnpm 10+**, **Docker** (for the local
ChromaDB / Valkey / LiveKit stack).

```bash
git clone <repo-url> formsurf
cd formsurf

# 1. Install workspace dependencies
pnpm install:all

# 2. Configure env files for each workspace
cp formsurf/.env.example formsurf/.env.local
cp livekit-service/.env.example livekit-service/.env.local
# Edit formsurf/.env.local — set AI_PROVIDER and the matching API key.
# Voice mode also needs OPENAI_API_KEY + ELEVEN_API_KEY in
# livekit-service/.env.local.

# 3. Start local backing services
docker compose up -d

# 4. Ingest the knowledge base into ChromaDB
#    Required — analysis fails with ANALYSIS_ERROR if collections are missing.
pnpm -C formsurf ingest

# 5. Run the dev stack (Next.js + AI SDK devtools + voice agent)
pnpm dev
```

Open <http://localhost:3000>. To run a single service, use
`pnpm dev:formsurf` or `pnpm dev:livekit`. For the full setup walk-through
(env vars, troubleshooting, model selection), see the per-workspace
READMEs.

## Common scripts

| Script                  | Purpose                                              |
| ----------------------- | ---------------------------------------------------- |
| `pnpm install:all`      | Install deps in `formsurf/` + `livekit-service/`     |
| `pnpm dev`              | Run formsurf, AI SDK devtools, and the voice agent   |
| `pnpm dev:formsurf`     | Just the Next.js app                                 |
| `pnpm dev:livekit`      | Just the voice agent                                 |
| `pnpm lint`             | Lint both workspaces (Biome)                         |
| `pnpm typecheck`        | Type-check both workspaces                           |
| `pnpm test:smoke`       | Bring up the test stack, run smoke tests, tear down  |

Per-workspace scripts (build, unit/integration/e2e tests, ingest, …)
live in [`formsurf/README.md`](./formsurf/README.md) and
[`livekit-service/README.md`](./livekit-service/README.md).

## Stack snapshot

- **Next.js 16** with the App Router, React 19, TypeScript, Tailwind, shadcn/ui
- **Effect-TS** for typed errors, dependency injection, and service composition on the server
- **Vercel AI SDK v6** for streaming chat, tool calls, and structured output
- **Mistral Large** as the default LLM, with Mistral embeddings and rerank (OpenAI also supported)
- **ChromaDB** for the RAG vector store
- **LiveKit Agents** (worker in `livekit-service/`) for voice mode
- **Valkey** (Redis-compatible) for analysis storage and rate limiting
- **Apache Tika** for document text extraction during ingestion
- **next-intl** for i18n (sv, en, da, no, is, fi)

## Localisation

FormSurf ships with translations for Swedish, English, Danish, Norwegian,
Icelandic, and Finnish via `next-intl`, reflecting the Nordic scope of
Förtroendemodellen. Locale message files live under
`formsurf/src/messages/` (one JSON file per locale). To adapt
terminology for a specific deployment, translate the relevant message
file rather than patching the source strings. New locales can be added
by dropping in a translated JSON file and registering it in the i18n
configuration.

## Documentation

Architecture and deployment:

- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — system-level architecture, service boundaries, data flows
- [`formsurf/docs/architecture.md`](./formsurf/docs/architecture.md) — Next.js app internals (App Router, Effect services, forms)
- [`docs/deploy/upsun.md`](./docs/deploy/upsun.md) — deploying to Upsun
- [`docs/VOICE-INTEGRATION.md`](./docs/VOICE-INTEGRATION.md) — LiveKit voice architecture

Product and policy:

- [`docs/PRD.md`](./docs/PRD.md) — product requirements
- [`docs/ACCESSIBILITY.md`](./docs/ACCESSIBILITY.md) — WCAG targets, screen-reader walkthroughs, testing
- [`docs/LICENSE-EXCEPTIONS.md`](./docs/LICENSE-EXCEPTIONS.md) — dependency license policy

## Roadmap

The product backlog and longer-term direction are tracked in
[`docs/PRD.md`](./docs/PRD.md). Larger upcoming workstreams include
editorial controls and registry/verification flows; contributions in
those areas are particularly welcome.

## Contributing

External contributions are welcome. See
[`CONTRIBUTING.md`](./CONTRIBUTING.md) for coding standards, the PR
process, and how to coordinate larger changes. In short: run `pnpm lint`
and `pnpm typecheck`, follow [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md),
and open an issue first for non-trivial changes.

## Security

Please do not file public issues for security vulnerabilities. See
[`SECURITY.md`](./SECURITY.md) for the disclosure policy and reporting
contact.

## Maintainers

FormSurf is maintained by Digitalist Open Tech AB on behalf of the
agencies behind Förtroendemodellen.

- David Holmlund — [@holmlund](https://github.com/holmlund)
- Vilgot Stjärnborg — [@LordSwoledemort](https://github.com/LordSwoledemort)
- Kevin Einarsson — [@kevineinarsson](https://github.com/kevineinarsson)
- Issues and feature requests: GitHub Issues on this repository

## Acknowledgments

Förtroendemodellen is a Nordic collaboration between Digg, Digdir, and
DVV, with beta funding from the Nordic Council of Ministers
(Nordiska ministerrådet). Thanks to everyone across the three agencies
and the wider Nordic public sector who has shaped the model.

## License

FormSurf is released under the [MIT License](./LICENSE). Third-party
attributions, including the Apache-2.0 portions in
`livekit-service/src/tts-transforms.ts`, are recorded in
[`NOTICE`](./NOTICE).

The name "Nordisk förtroendemodell för AI-system" (and the short form
"Förtroendemodellen") refers to the service operated jointly by Digg,
Digdir, and DVV. Forks and adaptations should use a distinct name to
avoid confusion with the canonical Nordic service.
