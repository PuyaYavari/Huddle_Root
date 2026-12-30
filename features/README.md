# Huddle product features

The product-level history of Huddle. Each feature here is an overall capability; the details live in the projects' own feature logs, which this level only points to.

Folders are numbered in the order the features were started, like a git history: `NNNN-<feature>/`. A feature takes the next number when its folder is created, i.e. when its discussion starts (see "Development process" in the root `CLAUDE.md`); numbers never change. Each `README.md` has the goal, what the feature covers, the key product decisions, its sub-features per project (with links), and its future.

Project feature logs: `../host/features/` (the central agent), `../client/features/` (the developer client).

## Features
| # | Feature | Status | Started | Projects |
|---|---|---|---|---|
| 0001 | [Core design](0001-core-design/README.md) | Done | 2026-12-29 | host, client |
| 0002 | [Graphical UI](0002-graphical-ui/README.md) | In progress | 2026-12-29 | host, client |
| 0003 | [Progress and planning](0003-progress-and-planning/README.md) | Discussing | 2026-12-30 | host, client |

## Plan
What comes next. When work on an item starts, it either becomes a sub-feature of an existing feature or gets the next feature number here; then it leaves this list.

### Agreed, in this order
1. First real use on PuyaCraft with the Claude lead (`--lead`).
2. Build host 0005 Serving the app, then client 0004 Desktop app (product 0002 Graphical UI; both agreed 2026-12-29).

(All of product feature 0001 is Done, 2026-12-29: host 0001–0004, client 0001–0003. Adrian ran `run-game` from his own PC, also the first join from a second computer.)

### Not scheduled yet (no order decided)
| Item | Belongs to | Notes |
|---|---|---|
