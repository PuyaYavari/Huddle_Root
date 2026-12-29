# Huddle product features

The product-level history of Huddle. Each feature here is an overall capability; the details live in the projects' own feature logs, which this level only points to.

Folders are numbered in the order the features were started, like a git history: `NNNN-<feature>/`. A feature takes the next number when its folder is created, i.e. when its discussion starts (see "Development process" in the root `CLAUDE.md`); numbers never change. Each `README.md` has the goal, what the feature covers, the key product decisions, its sub-features per project (with links), and its future.

Project feature logs: `../host/features/` (the central agent), `../client/features/` (the developer client).

## Features
| # | Feature | Status | Started | Projects |
|---|---|---|---|---|
| 0001 | [Core design](0001-core-design/README.md) | In progress | 2026-12-29 | host, client |

## Plan
What comes next. When work on an item starts, it either becomes a sub-feature of an existing feature or gets the next feature number here; then it leaves this list.

### Agreed, in this order
1. host 0003 Lead and workers (replaces the stand-in lead console).
2. host 0004 Git, builds and commands, with client 0003 Command runner.

(host 0001 + client 0001 and host 0002 + client 0002 are Done, 2026-12-29.)

### Not scheduled yet (no order decided)
| Item | Belongs to | Notes |
|---|---|---|
| Try joining from a second computer over Tailscale | host 0001, client 0001 | The live try on 2026-12-29 ran both clients on the host PC. Do it when someone installs the client on another machine (needs Node 24+, Tailscale on the same network, both repos built). |
