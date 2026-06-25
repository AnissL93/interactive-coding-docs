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

## Using the app

**The canvas** (top of the window):

- **Add a node** — click **Add node** in the toolbar. A "New Node" appears at a random spot.
- **Connect nodes** — drag from the handle on one node to another to draw an edge.
- **Move a node** — drag it; the new position is saved when you drop it.
- **Delete** — select a node or edge and press <kbd>Backspace</kbd> / <kbd>Delete</kbd>.
- **Undo / redo** — <kbd>Ctrl/⌘</kbd>+<kbd>Z</kbd> and <kbd>Ctrl/⌘</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd>.
- **Pan / zoom / fit** — use the on-canvas controls (bottom-left) or scroll to zoom.

**The AI co-pilot** (chat bar at the bottom — needs `ANTHROPIC_API_KEY`):

Type a request in plain English and press **Send**. Claude reads the current graph and
replies with changes that apply to the canvas live. It can add nodes, connect them with
edges, and rename existing nodes. Examples:

- `Add a node called "Database" and connect Backend to it`
- `Rename the "API" node to "Gateway"`
- `Add three nodes: Auth, Cache, Queue`

The AI's text reply shows above the chat bar. Your changes — whether made by hand or by
the AI — persist to the session automatically and reload when you reopen the page.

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
scripts/    build.sh / test.sh / deploy.sh
```

## Testing

```bash
npm test                 # runs frontend (vitest) + backend (vitest) suites
```

Backend chat tests mock the Anthropic SDK, so no API key is needed for CI.
