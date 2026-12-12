# AGENTS.md

Independent n8n-style workflow runtime written from scratch in LMScript, LMCode and a small Go host (`cmd/lmflow-host`). It is not an n8n fork and contains no n8n code. The upstream n8n source lives in testfoss/n8n.

## Relationships

```repo-map
repo: lmctl-ai/n8n
depends_on: lmctl-ai/lmcode-go, lmctl-ai/lmctl, lmctl-ai/lmmock, url:api.telegram.org
```

## Start here

Read `durable-memory/index.md` first, then the chapter that matches your task. Do not change behaviour without reading `durable-memory/architecture.md`.

## Layout

- `src/` LMScript validation and run entry points.
- `cmd/`, `internal/` Go host (bounded JSON HTTP transport).
- `schema/`, `connectors/`, `examples/` JSON schemas, connector specs, sample workflows.
- `tests/`, `test.lms` LMScript integration tests driven through lmmock.

## Build and test

- `npm install`, then `npm test` (runs `check`, `test:unit` with `go test ./...`, and `test:integration`).
- Node >= 24.15 and Go are required.
- After editing `durable-memory/`: `npm run build:memory-index` and `npm run check:memory`.

## Rules

- Never put credential values in workflows, fixtures or docs.
- Keep the MVP scope (linear workflows, Telegram subset); add features through reviewed contracts.
- Docs: Markdown only, no emoji, no secrets, no transcripts.
- Do not change CI without being asked.
