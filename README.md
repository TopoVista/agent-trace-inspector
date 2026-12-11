# Agent Trace Inspector

> Make multi-agent runs inspectable, comparable, and accountable.

Agent Trace Inspector is a browser-based observability console for structured agent-execution traces. It turns a run export into a readable timeline of tasks, tool calls, limits, costs, outcomes, and compliance signals—then lets reviewers compare runs against the same evidence set.

## What it answers

- What did each agent attempt, in what order, and for how long?
- Which tools, prompts, and task results led to the final outcome?
- Did the run stay within token, cost, task, and execution limits?
- Where did an execution fail, cap out, or violate an expected output contract?
- How does one run compare with another run from the same batch?

## Core experience

Agent Trace Inspector loads a compatible ARGUS JSON export or its bundled fixture data. It provides execution playback, event-level evidence, per-task results, run-limit checks, cost and latency summaries, compliance indicators, and side-by-side comparison reports.

```text
ARGUS JSON export → validation adapter → normalized execution trace → review and comparison UI
```

## Project layout

- `apps/argus-trace/` — Vite + React application.
- `apps/argus-trace/src/data-sources/` — import adapters for fixtures, Tauri, and squad-observability data.
- `apps/argus-trace/src/components/` — trace playback, event evidence, and comparison views.
- `tests/` and `apps/argus-trace/src/**/*.test.ts` — contract and derivation coverage.

## Run locally

```bash
npm ci
npm run dev
```

Useful checks:

```bash
npm test
npm run build
npm run validate
```

## Deployment

Agent Trace Inspector is a static frontend: it has no application backend. Deploy the project root to Vercel using the included `vercel.json`; Vercel runs `npm run build` and publishes `dist/argus-trace`.

## Input contract

The importer expects compatible ARGUS run JSON. Invalid or incomplete input is rejected before it reaches the review UI, preserving the distinction between source evidence and derived presentation.

## Positioning

Agent Trace Inspector is designed for review and audit, not for executing agents. It reports what a trace says happened; it does not infer unrecorded behavior or repair a malformed source run.
