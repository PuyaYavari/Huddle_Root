# Huddle

**One Claude agent, several developers.** Huddle runs a central Claude agent next to a codebase and lets a whole team work with it. The agent (the *lead*) runs a discussion-first development process. It asks the team questions in small batches, writes the answers into feature documents, and then builds the agreed features with a second agent (the *builder*). Developers use a desktop app or their phone to answer its questions, run the commands it asks for and try its changes.

Huddle tracks who answered what and how the questions depend on each other. Unrelated questions go to different people in parallel. Related ones wait, or go to whoever answered the earlier one. Nobody is asked the same question twice, and nobody answers from stale docs.

![A developer answering the lead's questions in the desktop app](docs/images/questions.png)

## What you get
- **Questions in batches**: the lead's recommended option comes first, and "Other" lets you write your own answer. You can also skip a question, hand it to someone else, or ask the lead about it.
- **Commands on your machine**: the lead asks your app to run a command, usually a named one from `huddle.json` (start the game, run the tests). The output and the files you pick go back to the lead. The app asks before running anything, unless you chose to always allow that named command.
- **Recommended changes**: you edit your copy of the codebase and send the change to the lead instead of pushing it yourself.
- **Progress and planning**: the features the lead keeps track of and their status, the plan order, and planning topics to discuss with the lead.
- **Owner controls**: approving the lead's outward steps (pushes, releases), invites, who may open which project, usage.
- **Several projects on one machine**: a hub starts a lead for a project when someone opens it, and stops it when it's idle.
- **A phone app** (a PWA over HTTPS inside your Tailscale network) for answering questions and following along. Work that needs a PC waits until you're on your PC.

Only the machine running Huddle talks to Claude. Developers need no Claude account.

## How it works
```
 developer apps                                  the hub machine
 ┌─────────────┐                        ┌────────────────────────────────┐
 │ desktop app │──┐    Tailscale        │ hub (port 7420)                │
 └─────────────┘  ├──────────────────▶  │  accounts, access, forwarding  │
 ┌─────────────┐  │                     │   ├─ host: project A ── Claude │
 │ phone (PWA) │──┘  (HTTPS through     │   └─ host: project B ── Claude │
 └─────────────┘     tailscale serve)   │      lead, builder, codebase   │
                                        └────────────────────────────────┘
```
More in [docs/architecture.md](docs/architecture.md).

## Requirements
- **The hub machine**:
  - **Windows.** The desktop app is built for Windows. The hub and the hosts are plain Node and may run elsewhere, but only Windows is tested.
  - **Node.js 24 or newer**, and **git**.
  - **Claude access for the agents**: a Claude subscription logged in on that machine (`claude login`), or an Anthropic API key.
- **[Tailscale](https://tailscale.com)** on every computer and phone that uses Huddle. The hub can be reached only inside your tailnet.
- **Developers**: Windows for the desktop app, or an Android phone for the phone app. They also need whatever the project needs to build and run; the app checks the versions listed in `huddle.json`.

## Quick start
On the hub machine:
```powershell
git clone --recurse-submodules https://github.com/PuyaYavari/Huddle_Root.git Huddle
cd Huddle\host;  npm install; npm run build
cd ..\hub;       npm install; npx tsc -p .
cd ..\client;    npm install; npm run dist; npm run build:mobile
cd ..\hub;       node dist/cli.js publish-app
node dist/cli.js start --owner <your name>
```
The first start prints an invite code for you, the hub owner. Then:
1. Open `http://<the hub's Tailscale address>:7420/download`, install Huddle, and enter the hub's address and the code.
2. In **Hub > Projects**, add a project: its folder and a starter `huddle.json`.
3. In **Hub > Users**, invite your teammates and give them access to the project.

The full walk-through is in [docs/setup.md](docs/setup.md).

## Documentation
| Guide | What it covers |
|---|---|
| [Setup](docs/setup.md) | Installing a hub, adding projects, inviting people, phones, billing |
| [User guide](docs/user-guide.md) | Using the app as a developer or an owner |
| [huddle.json](docs/huddle-json.md) | A project's shared settings: commands, timers, required tools |
| [Architecture](docs/architecture.md) | The hub, the host and the client, and how they fit together |
| [Protocol](docs/protocol.md) | The messages between the apps, the hub and the hosts |
| [Contributing](CONTRIBUTING.md) | How to propose a feature or send a fix |
| [Security](SECURITY.md) | Reporting a vulnerability |

## Repositories
This is the root repository. It holds the product docs and the product-level feature logs (`features/`). The code lives in three repositories, included here as git submodules:

| Folder | Repository | What |
|---|---|---|
| `host/` | [huddle_host](https://github.com/PuyaYavari/huddle_host) | The agent service of one project: Claude, questions and their routing, commands, git |
| `hub/` | [huddle_hub](https://github.com/PuyaYavari/huddle_hub) | One installation for several projects: accounts, access, a host per project, the one address the apps connect to |
| `client/` | [huddle_client](https://github.com/PuyaYavari/huddle_client) | The desktop app (Electron) and the phone app (PWA) |

Clone with `git clone --recurse-submodules`. After pulling, run `git submodule update --init`.

Every feature was discussed before it was built. The decisions and their reasons are in the `features/` folder of each repository.

## Licence
[MIT](LICENSE). Huddle is an independent project. It is not affiliated with or endorsed by Anthropic.
