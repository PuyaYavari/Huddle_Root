# 0002 Graphical UI

**Status:** Done (2026-12-30; confirmed by the owner after using the app on the first project and updating it over the host; agreed 2026-12-29) · **Projects:** client, host (serving the installer and updates)

## Goal
A graphical user interface for Huddle, next to or instead of the terminal client (requested by the owner on 2026-12-29: "let's also make a UI for it"). What it covers, who uses it and in what form is being discussed.

## Background
- The core design (0001) made the terminal client first and put "web or VS Code clients" in its non-goals for now (decision 10); this feature lifts that.
- Today's setup with the developer (2026-12-29) showed the cost of a source-built terminal client: Node on PATH, building host and client from the repos, GitHub access to private repos.

## Decisions
| # | Decision | Why |
|---|---|---|
| 1 | **For developers and the owner, in one app:** everyone answers questions and runs commands; the owner also gets the owner screens (approvals, queue, invites, log), as in the terminal client today. Dropped: developers only; an owner-only host dashboard | Recommended and chosen (2026-12-29) |
| 2 | **A desktop app built with Electron:** reuses the client's TypeScript code (connection, session, workspace); one installer with Node inside, so no npm, no building from source and no GitHub access for developers. Dropped: VS Code extension (only for VS Code users), local web page (still needs Node), Tauri (Rust back end, client logic rewritten or run separately) | Recommended and chosen (2026-12-29); also answers the setup snags of the developer's first try |
| 3 | **It replaces the terminal client; the host stays a terminal program.** Developers and the owner use the app; the host keeps its CLI and logs (and `--lead-console`). Dropped: keeping the terminal client next to the app | The user's choice (2026-12-29) |
| 4 | **The first version covers everything the terminal client does, plus setup and joining in the app:** question batches, clarifications, messages to the lead, collisions, commands with approval and Report, recommended changes, owner screens; entering the host address and invite code, picking the project folder, checking what's needed, with clear errors. Not in the first version: a live view of the lead and builder, desktop notifications | Recommended and chosen (2026-12-29) |
| 5 | **The host serves the installer over Tailscale:** a download page on the host's own port (e.g. `http://<host>:7420/download`) that the owner sends with the invite. No GitHub access for developers; only people on the Tailscale network reach it. Dropped: GitHub Releases on the private repo (each developer would need GitHub access, which on a personal account means push rights); the owner sending the file by hand | Recommended and chosen (2026-12-29) |
| 6 | **The app updates itself from the host it's connected to:** when the host has a newer app, the app offers to update and restart, so app and host stay in step (they share the protocol). Dropped: updating by hand | Recommended and chosen (2026-12-29) |
| 7 | **Windows only for now, built so other platforms can follow:** no platform-specific code beyond the installer. Dropped: Windows, macOS and Linux from the start (a Mac is needed for macOS builds) | Recommended and chosen (2026-12-29): both developers use Windows |
| 8 | **The installer isn't signed for now:** Windows SmartScreen warns the first time (More info → Run anyway). Dropped: buying a code-signing certificate (yearly cost, identity check) | Recommended and chosen (2026-12-29): fine for a private tool |
| 9 | **The code stays in the client repo:** the core (connection, session, workspace, allow-list, config, with their tests) is kept; the Ink screens are replaced by the Electron app. Dropped: a new repo for the app (two projects to keep in step) | Recommended and chosen (2026-12-29) |
| 10 | **Inside the app:** the client core runs in Electron's main process (Node: git, running commands, the connection); the window is React, isolated from Node, talking to the core over a narrow IPC bridge; **electron-builder** makes the Windows installer and updates from a plain URL (the host). Dropped: Electron Forge (its updates expect a release server) | Recommended and chosen (2026-12-29) |
| 11 | **Closing the window keeps the app connected in the tray:** an icon by the clock shows the state and how many questions wait; questions and commands still arrive; quit from the tray menu; optional start with Windows. Dropped: closing quits (the host would see the developer offline) | Recommended and chosen (2026-12-29) |
| 12 | **Layout: a sidebar with sections and a status bar.** Sections: Questions (with a count), Commands, Changes, Messages, Owner (owner only); the status bar shows the host's state and who's online; a waiting command or approval comes to the front with a banner. Dropped: one home screen of cards | Recommended and chosen (2026-12-29) |
| 13 | **The app bundles a small git (MinGit, Git for Windows' minimal build, about 50 MB)** for its copy of the codebase, so it never depends on what's installed. Dropped: requiring git installed, with a setup check | Recommended and chosen (2026-12-29) |
| 14 | **The codebase's `huddle.json` declares what its commands need** (e.g. `"requires": {"java": ">=17"}`); setup shows what's missing with a hint, and a command that needs something missing says so before it runs. Dropped: no checks (the command's output shows the error, as with Java 8 in the developer's first try) | Recommended and chosen (2026-12-29) |
| 15 | **The installer is built on the host machine from the client repo** (e.g. `npm run dist` in `client/`) into a folder the host serves; the host offers the newest one and apps update to it; the owner builds when the client changes. Dropped: GitHub Actions builds downloaded by the host | Recommended and chosen (2026-12-29) |
| 16 | **The look follows Windows' light/dark setting;** plain, clean, readable. Dropped: always dark; always light. *Changed 2026-12-30:* still the default, but switchable to Light or Dark in Settings (client 0004 decision 15) | Recommended and chosen (2026-12-29); the switch was the owner's request after the first real try |
| 17 | **Versions:** when the host has a newer app, a compatible app connects and offers "Update and restart" at once; an app whose protocol major version differs shows only the update button (builds on host 0001 decision 7, no updating by hand any more). Dropped: always updating before connecting | Recommended and chosen (2026-12-29) |
| 18 | **No new join when moving from the terminal client:** the app uses the same config folder (`%APPDATA%\Huddle\client`: token, host, project folder, allow-list) and connects as before. The terminal client is removed from the repo once the app does everything. Dropped: joining fresh with a new invite | Recommended and chosen (2026-12-29) |
| 19 | **Anyone on the Tailscale network may download the installer, without login:** it holds no secrets; the invite code is what grants access. A running app's update check uses its token anyway. Dropped: asking for an invite code or token on the download page | Recommended and chosen (2026-12-29) |
| 20 | **Testing:** the core's existing tests stay; screen tests with React Testing Library against a fake session; end-to-end tests with Playwright for Electron (the real app against a real host on localhost: join, answer a batch, run a command, update); a real try by the owner and the developer (install from the host's page on the developer's PC, join, a real question batch and a `run-game`) | Recommended and chosen (2026-12-29) |

## Risks
- **Size:** Electron plus MinGit makes an installer of roughly 150 MB; updates download it whole (electron-builder can do differential updates later).
- **Unsigned installer:** SmartScreen warns the first time, and antivirus programs sometimes flag unsigned Electron apps.
- **Electron's own security:** the window must stay isolated from Node (context isolation, no Node integration, a narrow IPC bridge), since it shows text written by the lead and other developers.
- **The host serves code that runs on developers' machines:** an update is trusted because it comes from the host over Tailscale; anyone who controls the host controls the apps (the same trust as the host's commands today).

## Database
No new tables. The host keeps the built installers and electron-builder's `latest.yml` in a folder of its data directory; the client keeps using its config folder unchanged (decision 18).

## Open questions
None.

## Sub-features
| Project | Sub-feature | Covers |
|---|---|---|
| client | [0004 Desktop app](../../client/features/0004-desktop-app/README.md) | The Electron app: core in the main process, React screens (sidebar, status bar, banners), tray, setup and joining, `requires` checks, bundled MinGit, installer with electron-builder, self-update from the host; the Ink client removed at the end |
| host | [0005 Serving the app](../../host/features/0005-serving-the-app/README.md) | Download page and update files on the host's port (`/download`, `latest.yml`, the installer), the app folder in the data directory, the newest-version offer at sign-in, `requires` in `huddle.json` |
