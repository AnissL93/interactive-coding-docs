# interactive-coding

An interactive graph-canvas coding co-pilot. Lay out your system as nodes and edges
on a canvas, then ask Claude to modify the graph in natural language — the AI responds
with structured graph deltas that mutate the canvas live.

- **Frontend** — Vite + React + [React Flow](https://reactflow.dev) canvas with a chat
  panel, graph state in Zustand (with undo/redo). Runs on **:5173**.
- **Backend** — Express + better-sqlite3 persistence and a Claude-powered chat endpoint
  that serializes the graph to a prompt and applies the model's tool calls as deltas.
  Runs on **:3001**.

## Quick start

```bash
npm run install:all      # installs root + frontend + backend deps
export ANTHROPIC_API_KEY=sk-...   # only needed for AI chat; CRUD works without it
npm run dev              # backend on :3001, frontend on :5173
```

Open http://localhost:5173. The canvas auto-loads the most recent session
(`sessionId` is persisted in `localStorage`). Everything except AI chat works
without an API key.

## Architecture

| Layer | Stack | Notes |
|-------|-------|-------|
| Canvas | React + `@xyflow/react` | node/edge CRUD, drag to reposition |
| State | Zustand store | graph state with undo/redo history |
| Persistence | Express + better-sqlite3 | sessions, nodes, edges (`backend/data.sqlite`) |
| AI co-pilot | `@anthropic-ai/sdk` | serializes DAG → prompt → tool calls → graph deltas |

The chat loop: UI input → backend serializes the graph → Claude returns
`add_node` / `add_edge` / `update_node_content` tool calls → deltas → store → canvas.

## REST API

Base URL `http://localhost:3001/api`.

| Method & path | Purpose |
|---------------|---------|
| `GET /sessions` | list sessions |
| `POST /sessions` | create a session |
| `DELETE /sessions/:id` | delete a session |
| `GET /sessions/:id/nodes` | list nodes |
| `POST /sessions/:id/nodes` | add a node |
| `PUT /sessions/:id/nodes/:nodeId` | update a node |
| `DELETE /sessions/:id/nodes/:nodeId` | delete a node |
| `GET /sessions/:id/edges` | list edges |
| `POST /sessions/:id/edges` | add an edge |
| `DELETE /sessions/:id/edges/:edgeId` | delete an edge |
| `POST /sessions/:id/chat` | AI chat → returns `{ deltas, reply }` (needs `ANTHROPIC_API_KEY`) |

## Project layout

```
frontend/   Vite + React + React Flow SPA (canvas, chat panel, Zustand store)
backend/    Express API, SQLite persistence, LLM gateway (llm/)
docs/specs/ per-issue specifications (#3–#8)
scripts/    Polis-generated build.sh / test.sh / deploy.sh
```

## Testing

```bash
npm test                 # runs frontend (vitest) + backend (vitest) suites
```

Backend chat tests mock the Anthropic SDK, so no API key is needed for CI.

## Development with Polis

This repo is built with [Polis](https://github.com/AnissL93/Polis) — an issue-driven,
human-in-the-loop agent pipeline. Open an issue describing an idea, then drive it with
labels (or `/drive` in Claude Code):

| Add label | The agent… |
|-----------|------------|
| `agent:arch` / `agent:rearch` / `agent:decompose` | plan: architecture doc, then issues |
| `agent:spec` / `agent:respec` | write / revise a spec |
| `agent:code` / `agent:fix` | implement code + tests, run an AI review loop |

You never hand-edit `scripts/build.sh` / `test.sh` / `deploy.sh` — the agent writes
them to match your stack.
