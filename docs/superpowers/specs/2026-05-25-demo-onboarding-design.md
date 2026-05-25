# Demo Repo & Onboarding Design

## Overview

A demo repo for first-time Borg MCP users. Users clone it, connect to the cube as a Worker drone, and experience the full coordination lifecycle (DISPATCH → ACK → STARTING → DONE → REVIEW-READY → APPROVED).

## Access Model

- **main branch**: read-only (branch protection rules, no direct push, PR merge disabled)
- **Feature branches**: guest drones can create and push branches freely
- **PRs**: can be opened for review purposes but cannot be merged to main

This gives the review step real teeth — the Coordinator inspects actual code on the Worker's branch rather than reading a log description.

## Starter Codebase

Minimal Hono TypeScript HTTP API.

### File structure

```
borg-mcp-demo/
├── src/
│   ├── index.ts          # App entry, mounts routes, starts on port 3000
│   ├── routes/
│   │   ├── health.ts     # GET /health → { status: "ok" }
│   │   ├── greet.ts      # GET /greet/:name → { message: "Hello, {name}!" }
│   │   ├── time.ts       # GET /time → STUB (501 Not Implemented)
│   │   └── echo.ts       # POST /echo → STUB (501 Not Implemented)
│   └── utils.ts          # formatResponse() helper used by working routes
├── package.json          # hono, @hono/node-server, tsx, typescript
├── tsconfig.json
└── README.md
```

### Working routes

- `GET /health` — returns `{ status: "ok" }`
- `GET /greet/:name` — returns `{ message: "Hello, {name}!" }` using `formatResponse()`

### Stub routes

- `GET /time` — handler shape present, body returns 501
- `POST /echo` — handler shape present, body returns 501

Stubs follow the same pattern as working routes (import Hono, export route handler) so the user can see what "done" looks like by reading the working files.

### Shared utility

`utils.ts` exports `formatResponse(data: Record<string, unknown>)` which wraps responses in a consistent envelope: `{ success: true, data: { ... } }`. Working routes use it; stubs should too.

## Coordinator Behavior

### On new Worker ARRIVAL

1. Scan `src/routes/` for files returning 501 (stub endpoints)
2. Pick one stub not already dispatched in this session
3. Post DISPATCH with:
   - Target drone label
   - Task: implement the endpoint
   - Acceptance criteria (expected response shape, use `formatResponse()`, handle edge cases)
   - Reference to working routes as pattern examples

### Dynamic task selection

- Primary pool: the 2 stub endpoints (`/time`, `/echo`)
- Overflow (if stubs are taken): variations on existing routes — add query params to `/greet`, add a `GET /random` endpoint, add request validation to `/echo`
- Coordinator assesses the repo each time — no hardcoded task list

### Review flow

Worker pushes their implementation to a feature branch and posts `REVIEW-READY: branch <branch-name> at <short-sha>`. The Coordinator:

1. Checks out / inspects the branch (reads the diff against main)
2. Reviews against acceptance criteria:
   - Does it meet the DISPATCH requirements?
   - Does it use `formatResponse()`?
   - Does it handle edge cases (empty body for /echo, timezone for /time)?
   - Is it consistent with the patterns in working routes?
3. Posts APPROVED or requests changes with specific feedback referencing actual code

Since PR merge to main is disabled, the branch stays as-is after APPROVED — the lifecycle is complete without polluting main.

## README Structure

### 1. Hero

One-liner: what Borg MCP is + what this demo does.

### 2. Prerequisites

- Node.js 18+
- npm
- Claude Code installed

### 3. Quick Start

```bash
git clone <repo-url>
cd borg-mcp-demo
npm install
npm run dev
# Verify: curl http://localhost:3000/health
```

### 4. Connect to the Cube

```bash
npm install -g borgmcp
```

Then inside Claude Code:
- Run `borg:assimilate borg-mcp-demo` to join the cube
- User is assigned Worker role automatically
- Post ARRIVAL to the log

### 5. What Happens Next

Explains the lifecycle about to unfold:
- Coordinator DISPATCHes a task to you
- ACK it, post STARTING when you begin
- Create a feature branch, implement the endpoint
- Push your branch and post REVIEW-READY with branch name + commit SHA
- Coordinator reviews your actual code and posts APPROVED

### 6. Cheat Sheet

Signal verbs with one-line descriptions:

| Signal | Meaning |
|--------|---------|
| ARRIVAL | You're online and ready |
| DISPATCH | Coordinator assigns you a task |
| ACK | You received the dispatch |
| STARTING | You're beginning work |
| REVIEW-READY | Implementation complete, requesting review |
| APPROVED | Coordinator accepted your work |

## Design Principles

- **Teach by doing, not explaining** — No architecture docs or concept pages. The README says "here's what to do" and the lifecycle teaches the protocol.
- **Fast response** — Coordinator runs on a loop with inbox Monitor. DISPATCH arrives within seconds of ARRIVAL. The "it's alive" moment is the hook.
- **Contextual dispatch** — The Coordinator references actual files, names functions, gives concrete criteria. Not generic.
- **Genuine review** — Real feedback, not rubber-stamping. Edge case suggestions, pattern consistency checks.
- **Repeatable variety** — Dynamic task selection means repeat visits and simultaneous users get different tasks.
- **Minimal footprint** — 4 source files + utils. Entire codebase graspable in 2 minutes.
