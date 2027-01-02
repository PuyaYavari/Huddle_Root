# Architecture

Huddle has three parts, each in its own repository: the **host**, the **hub** and the **client**. This page is the map. The `CLAUDE.md` of each repository has the code structure, and its `features/` folder has the decisions and their reasons.

```
                                       hub machine
 ┌──────────────┐  ws /ws          ┌───────────────────────────────────────────────┐
 │ desktop app  │─────────────────▶│ hub :7420                                     │
 │ (Electron)   │  ws /p/<id>/ws   │  accounts, devices, invites, access (SQLite)  │
 │              │  git /p/<id>/git │  serves /download, /app/, /m/                 │
 └──────────────┘                  │  forwards /p/<id>/* with a signed pass        │
 ┌──────────────┐  HTTPS           │         │ IPC                  │ IPC          │
 │ phone (PWA)  │─ tailscale serve▶│  ┌──────▼──────────┐   ┌───────▼─────────┐    │
 └──────────────┘                  │  │ host: project A │   │ host: project B │    │
                                   │  │ lead, builder   │   │  (stopped when  │    │
                                   │  │ desk, commands  │   │   idle)         │    │
                                   │  │ store (SQLite)  │   └─────────────────┘    │
                                   │  └──────┬──────────┘                          │
                                   │         │ Claude Agent SDK                    │
                                   └─────────┼─────────────────────────────────────┘
                                             ▼
                                          Claude
```

## The host (one per project)
The host is the only part that talks to Claude. It runs next to the project's codebase, and the hub starts it as a child process. It listens on `127.0.0.1` only and trusts the hub for who is connecting.

- **The lead** is a Claude Agent SDK session with Claude Code's tools plus Huddle's own tools (an in-process MCP server). It reads the codebase's `CLAUDE.md` and follows its development process. Instead of asking one user, it calls `ask` with questions, options, groups and dependencies. It writes the docs and commits them.
- **The builder** is a second agent session that implements agreed features, one at a time, following the same `CLAUDE.md`. The lead edits docs and the builder edits code. Git writes go only through Huddle's commit tools.
- **The desk** holds the questions. It puts them into batches, routes each to the right person (whoever answered a question it depends on, or whoever works on the topic, or whoever is free), hands unanswered work on after a time, handles clarifications, skips and collisions between answers, and keeps questions that need a PC away from phones.
- **Commands** go to a developer's app and come back with output and files. A command for the host's own computer waits for the build queue, and a command for someone on their phone waits for their PC.
- **Approvals**: outward steps that the `CLAUDE.md` doesn't hand over (pushes, releases) wait for an owner's decision.
- **Activity** turns the agents' tool calls into a status line and a step log in plain words (never file contents or command output), and keeps the builder's progress notes and each run's usage. Steps and runs are kept for 7 days.
- **Planning** keeps the feature overview, the plan order, planning topics and proposals.
- **The store** is a SQLite database (`node:sqlite`) with numbered migrations. It is the record of questions, answers, batches, commands, approvals and planning.
- **The git server** serves the codebase read-only over git smart HTTP, so developers' apps can clone and fetch it.

## The hub (one per machine)
- **People and devices**: each person has at most one PC and one phone sign-in, and is connected from one device at a time. Invites and phone pairing codes are single-use.
- **Projects and access**: a role per person per project (owner or developer). The hub owner manages everything in the app's **Hub** section.
- **Processes**: the hub starts a project's host when someone opens it, stops it after the idle time, and passes it settings over IPC. It also pauses all agents together when the usage limit is reached.
- **Starting projects**: the hub creates a new project's folders and repositories from its own templates, with `git` and `gh`, in stored steps that can be retried. The project's host runs the discussion before that, and a fresh lead fills in the documents after it.
- **Forwarding**: `/p/<id>/ws` and `/p/<id>/git/root` are checked against the person's access, then forwarded to the host with a short-lived signed **pass** (HMAC; name, role, device, whether the person is on the hub machine).
- **Serving the apps**: the Windows installer and its update files (`/download`, `/app/`) and the phone app (`/m/`). Phones use HTTPS through `tailscale serve`, and the hub sends them notifications with Web Push.

## The client (desktop and phone)
The client never talks to Claude, and never commits or pushes.

- **The core** (`src/core/`, no Electron) holds the hub and project connections, the session state, drafts, the git workspace (clone, fetch at an exact commit, run commands, build diffs), the command allowlist and the required-tools checks.
- **The desktop app** is Electron. The main process owns the core, and the window (React) reaches it only through a fixed list of calls (`window.huddle`). It has a tray and updates itself from the hub.
- **The phone app** is a PWA built from the same React screens and core. It runs in the browser, with browser versions of the few Node modules the core uses. It has a WebAuthn lock and Web Push. Calls that need a PC do nothing there.

## Trust and network
- The hub can be reached only inside your Tailscale network. Only the hub faces the network; hosts listen on `127.0.0.1`.
- People sign in to the hub with a token from their invite, stored per device. Hosts accept connections only with the hub's pass.
- Text from the lead is shown as text (markdown rendered to React elements), never as HTML.
- A developer's app asks before running each command, unless they chose to always allow that exact named command.
- No tokens or invite codes are written to logs.

## Where the data lives (Windows)
| What | Where |
|---|---|
| The hub's database, the apps it serves, push keys, `hub.log` | `%LOCALAPPDATA%\Huddle\hub` |
| A project's record, the lead's sessions, `host.json` | `%LOCALAPPDATA%\Huddle\host\<project>-<hash>` |
| The desktop app's settings and sign-in | `%APPDATA%\Huddle\client` |
| A developer's copy of a codebase | the folder they picked |
