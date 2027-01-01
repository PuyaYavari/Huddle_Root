# Multi-project hub

**Status:** Done (2027-01-01, confirmed by the owner; agreed and started 2027-01-01) · broken down into the project features below
**Projects:** hub (new), host, client

## Goal
One Huddle installation serves **several projects (codebases) at once**. A **hub** holds the list of projects, sets up and runs a host (lead and builder) for each, starts and stops them, and decides who may access which project. The owner sees everything from the hub; a developer sees only the projects they may open.

## What the user asked for (the owner, 2027-01-01)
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
| 1 | **The hub has its own data folder and a list of projects, each pointing at its project's root folder** (e.g. `D:\Proj\the first project`). Projects can live anywhere on the disk; the hub is told where each one is. Dropped: a root folder whose subfolders are the projects | The owner (2027-01-01) first thought of the root-folder scheme, then: "it is not important since we will tell it where each of the projects are (the roots of the projects that we are creating)" |
| 2 | **One child process per project's host.** The hub starts and stops `huddle-host` for a project as its own process; each keeps its own data folder and store. A crash, a stuck lead or an update in one project doesn't touch the others. Dropped: all hosts inside the hub's process (one failure takes every project down) | Recommended and chosen (2027-01-01) |
| 3 | **One account per person at the hub; access granted per project.** One invite joins the hub and the app keeps one token for it; the owner grants projects (with a role each); hosts trust the hub on who someone is. Dropped: separate accounts per project with the hub only as a directory | Recommended and chosen (2027-01-01) |
| 4 | **Everything goes through the hub's one address and port.** The hub forwards `/p/<project>/…` (WebSocket, git, files) to that project's host, which listens only on 127.0.0.1. Dropped: the app connecting to each host's own port | Recommended and chosen (2027-01-01): one address in Tailscale, hosts not exposed |
| 5 | **Hosts start on demand and stop when idle.** Picking a project starts its host if it isn't running; after the last person leaves and the lead has nothing queued, it stops after an idle time the owner sets per project (default 2 hours). The hub owner can also start and stop by hand and mark a project "always on". Dropped: every host always on (each hub restart costs every lead a start-up turn); only the owner starts hosts | Recommended and chosen (2027-01-01) |
| 6 | **Roles: the hub owner (projects, users, all access) and, per project, owner or developer.** A project's owner has that project's Owner screen and Planning as today; someone can own one project without seeing the others. Dropped: only the hub owner ever owns | Recommended and chosen (2027-01-01) |
| 7 | **The running host of the first project is adopted as the hub's first project, with its data.** Its questions, topics and overview stay; its owner and developers become hub accounts with access to the first project; their apps move to the hub with an update, no new invite. Dropped: starting fresh | Recommended and chosen (2027-01-01) |
| 8 | **The hub is a new project, `hub/`, with its own repo and submodule.** Code both need (protocol, store helpers, auth) is shared as a package. Dropped: a `huddle-hub` command in the host repo | The owner (2027-01-01), reason not recorded beyond the choice; creating the repo on GitHub is asked before it happens |
| 9 | **One project open at a time in the app, switched from the top of the sidebar.** Switching disconnects from one host and connects to the other; the switcher shows badges for what waits in the other projects (from the hub). Dropped: several projects open in tabs (keeps their hosts running, more to show) | Recommended and chosen (2027-01-01) |
| 10 | **The project picker shows cards:** name, your role, running or asleep ("opens in a few seconds"), questions and commands waiting for you. The last-used project opens straight away next time; the picker is one click away. Dropped: a plain list of names | Recommended and chosen (2027-01-01) |
| 11 | **The hub owner's view has Projects, Users, Access and an Activity log.** Projects: add/remove (the folder is checked: a git repo, huddle.json optional; its host, lead and builder, is set up), root folder, start/stop, idle time, always on, running/asleep, uptime, the lead's usage. Users: invite (an invite can already grant projects and roles), revoke devices, remove. Access: a users × projects grid, none / developer / owner per cell, applied at once (losing access disconnects from that project). Activity: hosts started/stopped, access changes, sign-ins | Recommended options chosen, plus the activity log (2027-01-01) |
| 12 | **One place on each developer's machine for all projects; each project in `<place>\<project>`**, cloned the first time it's opened; Settings can move one project's folder. On the hub's own computer every project uses its real root folder. Dropped: asking for a folder per project | Recommended and chosen (2027-01-01) |
| 13 | **The hub signs people in and forwards them to a host with a signed pass.** The app signs in once at the hub with its token; opening a project, the hub forwards the connection to that host with a short-lived pass (person, role on this project) signed with a key only the hub and its hosts share. Hosts keep no tokens of their own; revoking at the hub cuts every project at once. Dropped: hosts asking the hub about each token | Recommended and chosen (2027-01-01) |
| 14 | **Only people connected to a project get its questions;** what waits for someone elsewhere (a question kept for them, a command) shows as a badge on their project switcher, through the hub. Hand-on timers count "away" as today. Dropped: counting people online in other projects and popping "switch project?" notices | Recommended and chosen (2027-01-01) |
| 15 | **The hub takes port 7420; installed 0.3.x apps get one last update through the old update path.** The 0.4 app signs in to the hub with the token carried over from the first project's host (decision 7); the first project's host moves to a local port behind the hub. No new invites, no reinstall. Dropped: a new port and reinstalling | Recommended and chosen (2027-01-01) |
| 16 | **The hub serves the app's installer and updates** (`huddle-hub publish-app`): one download page and update feed whatever project people use; hosts stop serving the app. Dropped: each host serving them | Recommended and chosen (2027-01-01) |
| 17 | **All leads use the hub computer's one `claude login`;** the hub collects each lead's usage (tokens, ~cost) per project and day and shows it; when one lead hits the usage limit the hub pauses the others too until it resets. Dropped: per-project Claude credentials | Recommended and chosen (2027-01-01) |
| 18 | **A crashed host is restarted up to 3 times in 10 minutes, then marked failed** with its last log lines and a Start button for the owner; connected people see "restarted" and reconnect; other projects are unaffected. Dropped: never restarting | Recommended and chosen (2027-01-01) |
| 19 | **Adding a project:** the hub checks the folder (a git repo with a remote the lead can pull from and push to), creates the host's data folder and gives it a local port; **offers a starter huddle.json** when there is none (named commands and requires guessed from the stack: gradlew, package.json, …; the owner edits it first; the lead commits it); **per-project settings** for the lead's model and effort and the builder on/off, defaulting to the hub's | Recommended options chosen (2027-01-01) |
| 20 | **The hub runs in a console window** (`huddle-hub start`), as hosts do today. Dropped: a tray app started with Windows; a Windows service (Claude's login is per Windows user) | The owner (2027-01-01), reason not recorded |
| 21 | **`@huddle/protocol` stays in `host/`; the hub depends on it by path, like the client,** and it gains the hub messages (sign-in, projects, access, badges, the pass format). The hub has its own store and HTTP/WebSocket code, and **reuses the host's build (`@huddle/host`, by path) for what they share**: the SQLite helpers, version checks, app publishing and data paths (changed during the build from "small copies"; confirmed by the owner 2027-01-01). **The host still runs on its own** (`huddle-host start` without a hub, for tests and single projects). Dropped: a new `common` package now; copies of the shared code | Recommended and chosen (2027-01-01); the reuse because the hub already needs the host's build to start hosts, and one source keeps them in step |
| 22 | **The protocol goes to major 2.0:** the hub answers a 0.3.x app's hello with "update required" and the update (the existing major-version path), so old apps update themselves (decision 15); hosts behind the hub speak 2.0 with the hub's pass. Dropped: the hub also speaking 1.x | Recommended and chosen (2027-01-01) |
| 23 | **Testing:** hub tests with real child hosts on localhost (start/stop/idle, crash restarts, the pass, access changes disconnecting, forwarding WebSocket and git, the usage pause across projects, adopting a host's data); app e2e with a real in-process hub and two projects (picker, switching, badges, the owner's hub view); **a dry run of the first project's migration on a copy** (adopt a copy of its data into a test hub, connect a 0.3.3 app, watch it update and sign in) before the real move | Recommended options chosen (2027-01-01) |

## Concepts
- **Hub:** one per machine; its data folder holds the accounts, devices and tokens, the projects, access, the pass key, usage and the activity log. Listens on the Tailscale address and 127.0.0.1, port 7420.
- **Project:** a name and a root folder (a git repo); its host's data folder, local port, settings (idle time, always on, lead model/effort, builder on/off) and state.
- **Host state:** asleep → starting → running → stopping → asleep; running → crashed → starting (up to 3 times in 10 min) → failed (until the owner starts it).
- **Access:** (person, project) → none | developer | owner. The hub owner has every project as owner and manages the hub.
- **Pass:** what the hub hands a host with a forwarded connection: person, role, expiry, signed with the hub's key.

## Flows
**Developer opens a project.** App signs in at the hub (token) → hub replies with the projects this person may open (cards: role, state, waiting counts) → the person picks one (or the last used opens) → hub starts the host if asleep ("opens in a few seconds") → hub forwards the connection to the host with a pass → the host welcomes them as today; the app clones the project into `<place>\<project>` on first open.

**Switching.** The app closes the project's connection and opens another through the hub; the old host counts them away; if nobody's left and its lead is idle, it sleeps after the idle time.

**Access removed.** Hub owner changes a cell to none → the hub closes that person's connection to the project → their app shows the picker without it.

**Old app (0.3.x).** Connects to 7420 → the hub answers "update required" → the app updates from the hub → 0.4 signs in to the hub with the token adopted from the first project's host.

**Usage limit.** One lead reports the limit → hub pauses every lead until the reset, shows it in the owner's view.

## Risks
- **The migration** (decision 7, 15): a mistake locks the owner and the developer out of the first project. Mitigated by the dry run on a copy (decision 23) and by keeping the old host's data untouched until the hub runs.
- **Forwarding git and WebSockets** through the hub adds a hop; large clones go through it. Kept local (127.0.0.1) so the cost is small.
- **The pass key** on disk: anyone with it can impersonate users to hosts; it stays in the hub's data folder, hosts listen only on 127.0.0.1.
- **Several leads at once** use the subscription faster; the usage view and the shared pause (decision 17) make it visible.
- **A console window** (decision 20): closing it stops every project.

## Project features
- [hub 0001 Hub](../../hub/features/0001-hub/README.md): Done
- [host 0007 Behind the hub](../../host/features/0007-behind-the-hub/README.md): Done
- [client 0006 Projects](../../client/features/0006-projects/README.md): Done

## Breakdown (what each covers)
- **hub 0001 Hub** (new repo `huddle_hub`, submodule `hub/`): accounts, invites, projects, access, pass, forwarding, host processes (start/stop/idle/restart), usage, activity, serving the app, adopting an existing host, the starter huddle.json.
- **host 0007 Behind the hub:** runs as a hub child on a local port, trusts the pass instead of its own tokens, reports state/usage/waiting counts and the usage limit to the hub, takes its settings from the hub; still runs alone without a hub.
- **client 0006 Projects:** sign-in to the hub, the picker, the switcher with badges, the owner's hub view (Projects, Users, Access, Activity), folders per project, protocol 2.0, the update from 0.3.x.

## Open questions
None.

## Database
- **New hub store** (SQLite, numbered migrations): people, devices/tokens, invites (with granted projects and roles), projects (name, root, data folder, port, settings), access (person, project, role), usage (project, day, tokens, cost), activity log.
- **Each host's store** keeps its questions, topics, overview and history; its developers and tokens tables stop being used behind a hub (kept for running alone). People are identified by the hub's id in passes; adopting the first project maps its developers to hub people (decision 7).

## Commits
| Commit | Date | Release | What |
|---|---|---|---|
