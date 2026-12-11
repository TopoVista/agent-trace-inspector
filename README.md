# Agent Trace Inspector

**[Open the live application](https://agent-trace-inspector.vercel.app)**

Agent Trace Inspector is a static observability console for reviewing and comparing multi-step agent runs. It converts a structured execution export into a timeline of tasks, tool calls, limits, costs, outcomes, and compliance signals without claiming to know anything absent from the source trace.

![Run detail view](assets/readme/run-detail.png)

## Review questions it answers

- What did each agent attempt, in what order, and for how long?
- Which tool calls and task outputs led to the final outcome?
- Did the run exceed token, cost, task, or execution limits?
- Where did a task fail, cap out, or violate an expected output contract?
- How do two runs over the same work compare?

```mermaid
flowchart LR
  E[ARGUS JSON export] --> V[Validation adapter]
  V --> N[Normalized trace]
  N --> T[Timeline and playback]
  N --> C[Cost, limit, and compliance checks]
  N --> D[Run comparison]
```

## Features

- Import compatible ARGUS JSON or start with bundled fixtures.
- Replay execution events and inspect task-level evidence.
- Summarize latency, token/cost accounting, result contracts, and limit checks.
- Compare runs side by side while preserving the distinction between recorded facts and derived presentation.

## Stack and layout

| Area | Technology | Location |
| --- | --- | --- |
| Application | Vite, React, TypeScript | `apps/argus-trace/` |
| Data adapters | fixture, Tauri, and squad-observability adapters | `apps/argus-trace/src/data-sources/` |
| UI | playback, evidence, and comparison components | `apps/argus-trace/src/components/` |
| Validation | tests and contract/derivation checks | `tests/`, app tests |
| Hosting | Vercel static deployment | `vercel.json` |

## Run locally

```bash
npm ci
npm run dev
```

Useful checks:

```bash
npm test
npm run validate
npm run build
```

## Deployment

The production site is a Vercel static deployment. `vercel.json` runs `npm ci`, builds with the app’s Vite configuration, publishes `dist/argus-trace`, and includes a single-page-app rewrite. There is deliberately no Render backend: traces are reviewed in the browser and are not uploaded by this deployment.

## Input and privacy

The importer expects compatible ARGUS run JSON. Invalid or incomplete exports are rejected before entering the review surface. Treat a trace as potentially sensitive operational data: this static deployment has no application server, but sharing an exported trace with another person still shares its contents with that person.

## Limitations

Agent Trace Inspector audits recorded behavior; it does not execute agents, recover missing events, or prove an unrecorded step occurred. Cost and compliance summaries are only as complete as the source export.
