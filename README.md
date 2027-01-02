# Huddle

**One Claude agent, several developers.**

![A developer answering the lead's questions in the desktop app](docs/images/questions.png)

## The idea
Working with an AI coding agent is usually a one-person conversation. When a team shares one codebase, each developer talks to their own agent. The agents don't know what the others decided, answers collide, the same questions get asked twice, and people work from docs that are already out of date.

Huddle turns this around: **one central agent per codebase, and the whole team talks to it.** The agent, called the *lead*, runs a discussion-first development process:
1. **Discuss**: before any code, the lead brings a feature's details to light by asking the team questions.
2. **Document**: the answers go into feature documents, with every decision and its reason.
3. **Build**: once a feature is agreed, a second agent, the *builder*, implements it. Developers try the result on their own machines.

The lead, not each developer, decides what to ask. Huddle decides **who** answers. Unrelated questions go to different people in parallel, even within one feature. A question that builds on an earlier answer goes to the person who gave it, or waits for it. Huddle keeps the record of who answered what, so nobody is asked twice and nobody answers from stale context.

Only the machine running Huddle talks to Claude. Developers need no Claude account.

The design discussion behind this is in [features/0001-core-design](features/0001-core-design/README.md).

## How it's done
**A central host per codebase.** A Node service, the *host*, runs next to the codebase and runs the lead and the builder with the Claude Agent SDK. The lead follows the codebase's own `CLAUDE.md` for the development process. Where it would normally ask one user, it asks through Huddle instead, with each question's options, its topic and the earlier questions it depends on. [Architecture: the host](docs/architecture.md#the-host-one-per-project)

**Routing questions.** The host's *desk* puts questions into small batches and sends each to the right person: whoever answered a question it depends on, then whoever works on that topic, then whoever is free. Work left unanswered is handed on after a set time, and conflicting answers are raised as collisions. [Answering questions](docs/user-guide.md#answering-questions) · [Timers in huddle.json](docs/huddle-json.md#handonminutes)

**Developers' machines do the trying.** Each developer's app keeps a copy of the codebase at the lead's latest commit. The lead can ask an app to run a command, such as starting the game or running the tests, and gets the output and files back. The app asks the developer before running anything. Developers send their own edits to the lead as *recommended changes* instead of pushing them. [Commands](docs/user-guide.md#commands) · [Recommending changes](docs/user-guide.md#recommending-changes) · [huddle.json](docs/huddle-json.md)

**Owners stay in control.** Pushes, releases and other outward steps that the codebase's `CLAUDE.md` doesn't hand over wait for an owner's approval in the app. Owners also see every open question and the plan. [For owners](docs/user-guide.md#for-owners) · [Progress and planning](docs/user-guide.md#progress-and-planning)

**One hub for several projects.** A *hub* on the same machine holds the accounts and who may open which project. It starts a project's host when someone opens it and stops it when it's idle. It is the single address the apps connect to, inside your Tailscale network. [Architecture: the hub](docs/architecture.md#the-hub-one-per-machine) · [Trust and network](docs/architecture.md#trust-and-network)

**Desktop and phone apps.** The desktop app (Electron, Windows) and the phone app (a PWA over HTTPS through Tailscale) share their screens and logic. On the phone you can answer questions, follow progress and approve steps. Work that needs a PC waits until you're on your PC. [On your phone](docs/user-guide.md#on-your-phone) · [Architecture: the client](docs/architecture.md#the-client-desktop-and-phone)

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
The messages between the parts are described in [docs/protocol.md](docs/protocol.md).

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
2. In **Hub > Projects**, start a new project by talking it through with its lead, or add an existing one: its folder and a starter `huddle.json`.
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
