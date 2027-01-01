# Multi-project hub

**Status:** Discussing (started 2027-01-01)
**Projects:** host, client (to be confirmed: maybe a new `hub` project)

## Goal
One Huddle installation serves **several projects (codebases) at once**. A **hub** holds the list of projects, sets up and runs a host (lead and builder) for each, starts and stops them, and decides who may access which project. The owner sees everything from the hub; a developer sees only the projects they may open.

## What the user asked for (Puya, 2027-01-01)
- A **hub** that runs "on the root", where **all the projects are defined**.
- The hub **sets up hosts** (both lead and builder) for each application, **starts and stops** them, and **decides who can access what**.
- **Owner:** the client connects straight to the hub and sees all projects, the accesses and the users.
- **Developer:** the client opens a **project picker** filled by asking the hub which projects this user may access; picking one tells the hub to start that project's host (if needed) and connects to it.

## Today (before this feature)
- One host per codebase (`huddle-host start --codebase <dir>`), its own data folder (`%LOCALAPPDATA%\Huddle\host\<name>-<hash>`), its own port (7420), its own invites, developers, tokens and owner.
- The desktop app joins one host with an invite and keeps a token and a folder per host.
- The host serves the app's installer and updates (`/download`, `/app/`), the read-only git clone (`/git/root`) and the WebSocket.

## Decisions
| # | Decision | Why |
|---|---|---|

## Open questions
- What "runs on the root" means: where the hub and the list of projects live.
- Where the hub's code lives, and whether hosts run as child processes or inside the hub.
- Identity: one account per person at the hub, or per project.
- How a client reaches a project's host (through the hub's address, or the host's own).
- When hosts start and stop; what a running lead costs while idle.
- The access model: roles per project, who grants them.
- Moving the existing PuyaCraft host (its developers, tokens, questions) under the hub.
- The client: the project picker, switching projects, one folder per project, several projects open at once.
- Protocol and version compatibility with apps already installed.

## Database
To be decided (hub-level users, projects and access; each host's own store today).

## Commits
| Commit | Date | Release | What |
|---|---|---|---|
