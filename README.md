# FleetGraph

[![FleetGraph CI](https://github.com/thisisyoussef/ship-personal/actions/workflows/fleetgraph-ci.yml/badge.svg?branch=master)](https://github.com/thisisyoussef/ship-personal/actions/workflows/fleetgraph-ci.yml)

FleetGraph is Youssef Ahmed's addition to [Ship](https://github.com/US-Department-of-the-Treasury/ship), the upstream open-source project management application. A week can sit in planning past its start date, or a sprint can have work with no owner. FleetGraph checks for those conditions in the background and surfaces the finding in Ship with the supporting evidence. It also answers questions about the page a user is viewing. When it proposes starting a week, the user can preview the change and decide whether to apply it.

**Demo.** No public live demo is available. See the [FleetGraph design and walkthrough](docs/assignments/fleetgraph/FLEETGRAPH.md) and the recorded [worker finding](docs/evidence/screenshots/fleetgraph-worker-generated-live.png) and [approval preview](docs/evidence/screenshots/fleetgraph-approval-preview-live.png).

## Architecture

```mermaid
flowchart TD
  Page["Ship document page"] --> Entry["FleetGraph API using the Ship session"]
  Sweep["Scheduled sweep"] --> Queue["PostgreSQL queue"]
  Queue --> Worker["FleetGraph worker"]
  Entry --> Graph
  Worker --> Graph
  Graph["LangGraph: resolve context, run scenarios, rank candidates"] <-->|Read project state| REST["Ship REST API"]
  Graph -->|No actionable signal| Quiet["Quiet exit"]
  Graph -->|Advisory or on-demand| Answer["Finding or page answer"]
  Graph -->|Proposed write| Review["Preview and pause"]
  Review <-->|Save and resume| State["PostgreSQL checkpoints and FleetGraph state"]
  Answer -->|Persist findings| State
  Review -->|Explicit approval| Action["Execute with current Ship session"]
  Review -->|Dismissal| Dismiss["Record outcome"]
  Action -->|Start week| REST
  Graph -->|Cannot continue safely| Fallback["Fallback"]
```

The [graph runtime](api/src/services/fleetgraph/graph/runtime.ts) runs the same workflow for background checks and page requests. Background scenarios cover week-start drift, ownerless sprints, and unassigned sprint issues. The worker reads Ship through a dedicated API token. The approval path resumes with the current user's Ship request context. [Worker](api/src/services/fleetgraph/worker/) · [Ship REST client](api/src/services/fleetgraph/proactive/ship-client.ts) · [Checkpointer](api/src/services/fleetgraph/graph/checkpointer.ts)

## Evaluation and results

| Check | Observed result | Evidence |
| --- | --- | --- |
| Proactive week-start drift | A scheduled sweep produced a finding in Ship. | [Worker trace](https://smith.langchain.com/public/d5f1a274-6f81-4c42-b8be-924791429323/r) · [Screenshot](docs/evidence/screenshots/fleetgraph-worker-generated-live.png) |
| Start-week approval | The preview paused for approval. Unit tests check that preview leaves Ship unchanged and explicit approval resumes with the current request context. | [Preview trace](https://smith.langchain.com/public/e969f90a-ef5a-45e5-bded-9d6de7233311/r) · [Approval tests](api/src/services/fleetgraph/actions/service.test.ts#L41) · [Graph tests](api/src/services/fleetgraph/graph/runtime.test.ts) |
| March 2026 demo capture | Authenticated readiness returned HTTP 200. In the recorded trace window, 13 graph runs produced 9 model calls and 6,310 recorded tokens. | [Capture notes](docs/evidence/fleetgraph-mvp-evidence.md) · [JSON artifact](docs/evidence/fleetgraph-mvp-evidence.json) |

The capture documents two exercised paths on a demo deployment. FleetGraph has yet to publish an accuracy benchmark or a measured detection latency.

## Run locally

Use Node.js 22, pnpm 10.27.0, Docker Compose, and `lsof` for the port selection in `pnpm dev`.

```bash
git clone https://github.com/thisisyoussef/ship-personal.git
cd ship-personal
pnpm install --frozen-lockfile
cp api/.env.example api/.env.local
cp web/.env.example web/.env
docker compose -f docker-compose.local.yml up -d --wait postgres
pnpm build:shared
pnpm db:migrate
pnpm db:seed
pnpm dev
```

Open the web URL printed by `pnpm dev` and sign in with the local account defined by the [seed script](api/src/db/seed.ts). Open **FleetGraph Demo Week - Review and Apply** to inspect the seeded finding. For model-backed page answers and worker summaries, add your own `OPENAI_API_KEY` to the ignored `api/.env.local` before starting the app. To run proactive checks locally, set `APP_BASE_URL` to the API URL and supply your own `FLEETGRAPH_API_TOKEN` in that file before seeding. With the API running, start the worker in another terminal with `pnpm --filter @ship/api fleetgraph:worker`. [Environment template](api/.env.example) · [Deployment settings](docs/guides/fleetgraph-deployment-readiness.md)

For graph inspection, run `pnpm fleetgraph:studio:dev` after installing dependencies and building shared types. The default Studio checkpointer runs in memory, so graph preview can start without PostgreSQL. [Studio guide](docs/guides/fleetgraph-studio-inspection.md)

## Tests and CI

```bash
pnpm build:shared
pnpm --filter @ship/api test --config vitest.fleetgraph.config.ts
pnpm --filter @ship/web test FleetGraph
pnpm lint:fleetgraph
```

The workflow checks the FleetGraph graph, worker, API routes, approval path, and UI components. It lints the FleetGraph TypeScript code. Testcontainers starts disposable PostgreSQL instances for database-backed tests, and model calls use test doubles. The full Ship API suite expects a separately provisioned database, and browser end-to-end tests use Playwright and an isolated app stack. [CI workflow](.github/workflows/fleetgraph-ci.yml) · [GitHub Actions runs](https://github.com/thisisyoussef/ship-personal/actions/workflows/fleetgraph-ci.yml)

## Design decisions

- **Scheduled sweeps.** The worker checks for drift even when nobody edits a document. The four-minute default interval trades periodic API reads for coverage of those cases. The worker also has enqueue helpers for a future write-triggered path. [Worker settings](api/src/services/fleetgraph/worker/config.ts) · [Enqueue helpers](api/src/services/fleetgraph/worker/hooks.ts)
- **Rules before model summaries.** Deterministic checks decide whether project state merits a finding. The model can summarize evidence for a candidate. Findings stay limited to the scenarios encoded in the graph. [Proactive scenarios](api/src/services/fleetgraph/graph/)
- **REST for Ship data, PostgreSQL for FleetGraph state.** REST reads and writes go through Ship's API. PostgreSQL holds the worker queue, findings, and checkpoints, so FleetGraph needs its own migrations and cleanup policies. [FleetGraph migrations](api/src/db/migrations/)
- **Pause before a write.** A preview adds a confirmation step and allows the approval to resume with fresh request context. The action store tracks execution so a repeated confirmation can be handled safely. [Action service](api/src/services/fleetgraph/actions/service.ts) · [Action store](api/src/services/fleetgraph/actions/store.ts)

## What's next

- Build a labeled set of drift and no-drift cases. Report precision, recall, and latency from the triggering change to a visible finding.
- Rank proactive findings alongside on-demand suggestions so users can review the most urgent issue first. [Post-MVP backlog](docs/assignments/fleetgraph/README.md#post-mvp-backlog)

## License and upstream

Ship is the upstream application. This copy retains its original [MIT license](LICENSE).
