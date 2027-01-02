# Protocol

All messages are JSON, defined as [zod](https://zod.dev) schemas in the host repository's `protocol/` package (`@huddle/protocol`). The schemas are the source of truth; this page explains the shape. The client and the hub depend on the package by path, so all three parts always share one definition.

## Versions
There is one version for everything: `PROTOCOL_VERSION` (currently **2.3**), sent in every `hello`.
- A **minor** change adds fields or message types that older apps can ignore. A 2.0 app works with a 2.3 hub.
- A **major** change breaks older apps. A connection with a different major version is refused, and the reply says which side must update. The desktop app then updates itself from the hub.

Every new message or field is defined in `protocol/` first.

## Connections
| Connection | Transport | Schemas |
|---|---|---|
| App ↔ hub | WebSocket `/ws` | `protocol/src/hub.ts` (`hello`, `join`, `hub.*`) |
| App ↔ project's host | WebSocket `/p/<id>/ws`, forwarded by the hub | `protocol/src/index.ts` |
| Hub ↔ host | Node IPC (the host is a child process) | `protocol/src/hub.ts` (`HubToHost`, `HostToHub`) |
| App ↔ host's git | git smart HTTP `/p/<id>/git/root`, read-only | — |

Requests carry an `id`, and their reply carries `replyTo`. Pushes from the server have no `replyTo`.

## App ↔ hub
1. **Joining**: `join` with the invite code signs the person in, and the reply carries their token, which the app keeps. A phone's first sign-in is `pair`, with a code the person's PC app asked for (`hub.pair.create` → `hub.pair`).
2. **Signing in**: `hello` with the token, the protocol version and the app's name and version. The reply is `hub.welcome`: the person, the device they signed in as, their devices, the newest app build, and for phones the push key and the HTTPS address.
3. **Opening a project**: `hub.open` wakes the project's host if it's asleep. `hub.ready` then gives the paths to connect to. The desktop app opens `/p/<id>/ws` with its token as a Bearer header. The phone, which can't set that header in a browser, adds a single-use `?ticket=` from `hub.ready` instead.
4. **Hub owner requests**: `hub.state` (→ `hub.view`), `hub.project.add|update|start|stop|remove`, `hub.invite.create`, `hub.access.set`, `hub.person.revoke|remove`, `hub.device.revoke`, `hub.activity`.
   Starting a project (2.3): `hub.setup.check` (the folder for a name, and whether it can be used), `hub.setup.start`, `hub.github` (whether `gh` is ready, and its accounts), `hub.setup.cancel|retry|open`, `hub.project.publish`. The steps are in `hub.view`. An app older than 2.3 is told to update when it opens a project that is being set up.
5. **Pushes**: `hub.projects` (the person's project cards: state, access, waiting counts, and whether the builder or the lead is at work), `hub.notice` (a build is ready to try, or the agents stopped: sent to a connected app instead of a phone push), `hub.devices` (their PC and phone), `app.available` (a new desktop build). A connection replaced by the person's other device is refused as a duplicate, so it doesn't reconnect by itself.

## App ↔ host
After the hub checks access, it forwards the connection with the **pass** header `x-huddle-pass`. The pass is HMAC-signed with a key the host got over IPC, and is valid for 60 seconds. It holds the person's hub id, name, role, device and whether they are on the hub machine. The host trusts nothing else for who is connecting.

- `hello` → `welcome`: the person, their role, the codebase, and whether to use the codebase directly (an app on the hub machine). Then `status` pushes keep the app's view current: online people, waiting counts, what is waiting for a PC, and what the lead and the builder are doing (`agents`: state, feature, last step in plain words).
- **Questions**: `batch.request` → `batch` (or `batch.none`); `batch.answers` with answers and skips; `question.clarify` → `clarification.reply`; `batch.updated`, `batch.withdrawn`; `collision` → `collision.choice` when two answers conflict.
- **Commands**: `command` (what to run, where, why) → `command.decision` → `command.output` (streamed) → `command.result` and `command.file`; `command.report` for test notes; `command.cancel`.
- **Recommended changes**: `recommendation` (a diff and a note) → `recommendation.outcome`.
- **Messages**: `lead.message`, `lead.reply`, `messages.history`.
- **Progress and planning**: `overview.get|refresh|changed`, `feature.questions`, `planning.topics|open|send|message|lead`, `proposal.apply|reject|changed`, `plan.reorder`, `plan.history`.
- **Setting up a new project** (2.3, its owner only): `setup.get` → `setup` (the state and the setup cards), `setup.show` (ask the lead for the card), `setup.confirm` (the card, renamed folders and the GitHub choice), and the push `setup.changed`. The messages are planning messages, with optional `quickReplies`.
- **Agents** (2.2): `agents.get` → `agents`: both agents' status and the builder's progress notes for everyone; for owners also the step log and each run's tokens and cost (last 7 days).
- **Owners**: `approval` → `approval.decision`; `queue.list`, `activity.list`, `jobs.list`, `job.cancel`, `developers.list`, `developer.revoke`, `invite.create`.
- `state.query` → `state.reply`: the host keeps no state about an app; it asks the app when it needs to know (e.g. its version and platform).

## Hub ↔ host (IPC)
- The hub sends `init` first: the pass key (never written to the host's disk), the project id, its settings (model, effort, builder), and for a project being set up where the setup stands. Then, as needed: `pause` and `resume` (another project's lead hit the usage limit), `disconnect` (a person's access changed, or they moved to their other device), `event` (something for the lead, e.g. commit the `huddle.json` the owner saved), and `stop` (finish the current work, then exit).
- The host sends `ready` (its port on `127.0.0.1`), `state` (who is connected, what waits for each person, whether it is busy; the hub uses it for badges, idle stops and notifications), `usage` and `limit` (usage-limit reached, and until when), `notify` (something to push to people's phones: work waiting for a PC, an approval, a planning reply), `setup.confirmed` and `setup.done` (a new project's card, and its docs written), and `stopping`.
