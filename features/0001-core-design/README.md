# 0001 Core design

**Status:** Done (2026-12-29; agreed 2026-12-29) · **Projects:** host, client

## Goal
Decide how Huddle works as a whole: how one central Claude agent (the host) runs a discussion-first development process for several developers at once, how developers connect and take part (clients), and how the host keeps answers from colliding.

## Scope (as described by the user, 2026-12-29)
- "There will be an agent running on top of the codebase (on my local machine for example) and then there will be clients that connect to this agent and send answers and ask for next batch of questions, or if needed ask for commands and send results, basically the agent controls this clients."
- "The agent knows which client answered which question and the connection between questions so there will be no collisions or wtf moments."
- "Multiple people can work on the same feature as long as their decisions do not collide, so the questions that are unrelated to each other can be answered by different people."
- Only the host needs a Claude subscription; "clients are only UIs and command executers."
- Collisions to prevent: two people discussing the same feature; shared docs changed from two sides; a session working from stale docs; the same question asked twice.

## Non-goals (for now)
- **Offline work:** when the host is off, work stops (decision 15).
- **Clients changing the codebase:** clients never edit, commit, build for release or push (decision 18).
- **A viewer role** (decision 17).
- **Web or VS Code clients:** the terminal client comes first (decision 10).
- **Being public:** private for now; publishing needs the billing question settled (decision 26) and a license.

## Decisions
| # | Decision | Why | Date |
|---|---|---|---|
| 1 | A central agent with clients, not a git-only scheme (discussion claims and question ids in the docs) | The user's choice; the agent should know who answered what and how questions connect | 2026-12-29 |
| 2 | Only the host talks to Claude; clients need no Claude account | The user doesn't want clients to need a subscription | 2026-12-29 |
| 3 | Unrelated questions of one feature can go to different people in parallel | The user: people can share a feature as long as their decisions don't collide | 2026-12-29 |
| 4 | **A lead Claude session plus worker sessions.** The lead coordinates (who to ask, what next) and starts workers, e.g. for building. Dropped: one long session (serial, gets compacted); separate sessions coordinated only by host code | The user's choice; reason not recorded | 2026-12-29 |
| 5 | **Client commands cover:** trying things on the developer's machine (start the game, logs, screenshots) and testing there, on the version the host has made sure the client fetched. *Changed by decision 18:* no editing, committing or building of the codebase on clients | The user's choice | 2026-12-29 |
| 6 | **The developer approves every command on their client, with an allow-list** of kinds of command marked always allowed. Dropped: always asking with no allow-list (too many clicks); running automatically (risky if the host goes wrong) | The user's choice | 2026-12-29 |
| 7 | **Clients reach the host over Tailscale** (a private network; the host is never on the public internet). Every developer installs Tailscale and joins the network. Dropped: a Cloudflare tunnel (public address, only Huddle's login protects it); same local network only; a relay server | The user's choice; most private | 2026-12-29 |
| 8 | **The host keeps a store** of every question, answer, who gave it and the links between questions; the lead and workers read and write it through tools. Dropped: the lead remembering it in its conversation (lost on compaction or restart) | Recommended and chosen by the user | 2026-12-29 |
| 9 | **Collisions:** the lead shows each person the other's answer and asks them to agree; if they don't, the project **owner** (a role on the host) decides. Recorded either way. Dropped: the owner always deciding; first answer wins | Recommended and chosen by the user | 2026-12-29 |
| 10 | **The first client is a terminal app** (Node CLI): question menus like AskUserQuestion (options, recommended first, Other), command approval prompts, output. A web or VS Code client can come later on the same protocol | Recommended and chosen by the user; fastest to build | 2026-12-29 |
| 11 | **Identity: a Huddle invite token per developer.** The owner creates an invite on the host; the client stores the token; tokens can be revoked. Tailscale is the gate, the token says who it is. Dropped: Tailscale identity alone (fails if people share an account or device) | Recommended and chosen by the user | 2026-12-29 |
| 12 | **The codebase's docs stay the official record** (decisions with reasons and who answered, in git); the host's store is the working state (open questions, assignments, dependencies, answer history). The lead writes decisions into the docs as they're made. Dropped: the store as the truth with generated docs | Recommended and chosen by the user | 2026-12-29 |
| 13 | **Routing:** a question that depends on an earlier answer goes to whoever gave it; then to whoever works on that feature (claimer first); unrelated questions go to whoever is online with nothing waiting. Dropped: a shared list anyone pulls from | Recommended and chosen by the user | 2026-12-29 |
| 14 | **The process comes from the codebase's CLAUDE.md;** Huddle provides the mechanics (questions, routing, commands, record). Dropped: one built-in process | Recommended and chosen by the user; keeps Huddle reusable | 2026-12-29 |
| 15 | **When the host is off, work stops.** No offline mode on clients. Dropped: queueing answers offline; working by hand meanwhile | The user's choice | 2026-12-29 |
| 16 | **A question whose person is away is handed to someone else after a while, with its context:** the related earlier questions and answers, who gave them, and the relevant doc parts, so the new person can answer well. Dropped: waiting; always waiting. **Changed 2027-01-02:** running out of time offers the question to everyone again, including the person who had it, so it can't get stuck when nobody else is around (host 0002 decision 19) | The user's choice | 2026-12-29 |
| 17 | **Two roles: owner and developer.** Owner: runs the host, invites and removes people, settles collisions, decides releases and outward steps. Developer: answers questions, starts features, approves commands on their own machine. Dropped: a viewer role | The user's choice | 2026-12-29 |
| 18 | **Everything happens on the host machine:** all code and docs are written and built there, in the host's clone. **Only the host pushes; clients can only read** the codebase. For a test on a client, the host makes sure the client has fetched the right version first. **Builds are queued on the host and run one at a time.** Dropped: developers' clones for their builds (decision 5's "working on the developer's own copy") | The user's choice | 2026-12-29 |
| 19 | **A client tests by fetching the exact commit and running the project's run command** (e.g. `gradlew runClient`), as the host tells it. Compiling for that run stays on the client and is never pushed; the host's build queue is for real builds and tests. Dropped: the host building and sending an artifact (every codebase would need a recipe for running artifacts) | Recommended and chosen by the user | 2026-12-29 |
| 20 | **Clients fetch the code from the host only:** the host serves its clone read-only over Tailscale; clients need no GitHub write access; the client app has no push command. Dropped: relying only on the client app lacking a push command | Recommended and chosen by the user | 2026-12-29 |
| 21 | **Batches are pulled, and the hand-on timer is set per codebase, default 1 hour.** After answering a batch the developer has two buttons: **Submit** and **Submit and get next batch**. After a plain Submit they get only a **Get next question batch** button. A batch is delivered only when asked for, so someone who asked is expected to answer; a delivered batch left unanswered past the timer means they're away, and its questions are handed on with context (decision 16) | The user's design | 2026-12-29 |
| 22 | **The host doesn't store client state** such as which commit a client has checked out; it asks the client every time it needs to know | The user's choice; no stale copies on the host | 2026-12-29 |
| 23 | **A batch is a few related questions from one topic** (up to about 4, one feature); the next batch can come from another feature. Dropped: everything waiting at once; one question at a time | Recommended and chosen by the user | 2026-12-29 |
| 24 | **The owner uses a client like everyone else,** also on the host machine; owner-only actions (invites, settling ties, releases) show up there | Recommended and chosen by the user; one way in, recorded the same way | 2026-12-29 |
| 25 | **When the host's Claude usage runs out or hits a limit, it pauses and tells everyone:** clients show "host paused: usage limit", the owner gets the reason, nothing half-done is pushed | Recommended and chosen by the user | 2026-12-29 |
| 26 | **The host uses a claude.ai subscription login for now.** Anthropic's docs (checked 2026-12-29) say third-party developers may not offer claude.ai login or rate limits in products built on the Agent SDK without approval, and point to Console API keys. The user chose the subscription anyway, as the team is two people and Huddle isn't public, **to be confirmed with Anthropic later**. Billing stays a host setting so an API key can replace it. Dropped for now: API key only; waiting for Anthropic first | The user's choice; small private team | 2026-12-29 |
| 27 | **The host logs:** every question, answer, hand-on and collision (who, when, which feature; a readable activity log for the owner); every client command (what, on whose machine, who approved it, exit code, trimmed output); Claude usage per session (tokens, cost). Dropped: full Claude transcripts | Recommended and chosen by the user | 2026-12-29 |
| 28 | **Clients may change their local copy to try things out,** but never commit or push; they can send a change to the host as a **recommended code change**, which the host's builder reviews (host 0003 decision 6). Refines decision 18 | The user's design | 2026-12-30 |
| 29 | **On the host, the lead owns the docs and the builder owns the code;** the builder asks the lead, the lead answers from the docs or routes the question to a client (host 0003 decisions 3, 5). Refines decision 4 | The user's design | 2026-12-30 |

## Use cases and flows
*Drafted from the decisions on 2026-12-29, for review.*

**Joining.** The owner creates an invite on the host (in their client) → the developer installs Tailscale and joins the network, installs the client, and enters the invite → the client stores its token → the developer is listed with the developer role.

**Answering a batch (happy path).** A developer clicks *Get next question batch* → the host picks a batch for them (routing, decision 13): up to about 4 related questions from one topic, each with options, the recommended one first, and Other → the developer answers → *Submit* or *Submit and get next batch* → the host stores the answers (who, when) → the lead writes the decisions into the codebase's docs in the host's clone and pushes them → questions that waited on these answers become available.

**Away.** A delivered batch isn't answered within the codebase's timer (default 1 hour) → its questions go back to routing and to someone else, together with their context: related earlier questions and answers, who gave them, the relevant doc parts (decision 16).

**Collision.** An answer contradicts an earlier one → the lead shows each person the other's answer and asks them to agree → agreed: recorded; not agreed: the owner decides; recorded either way (decision 9).

**Building.** The lead (or a worker it started) writes code on the host, in the host's clone → builds and tests go into the host's queue and run one at a time → the result goes back to the lead.

**Trying it on a client.** The lead asks a developer's client which commit it has → if needed, the client fetches the right commit from the host (read-only) → the lead sends a command, e.g. `gradlew runClient` → the client shows it, and the developer approves it (or it's on their allow-list) or declines it → the client runs it and sends back the exit code, trimmed output, logs or screenshots → the developer answers the lead's follow-up questions ("did it work?").

**Errors and stops.**
- The host is off → clients show "host offline"; work stops (decision 15).
- Claude usage limit → the host pauses; clients show "host paused: usage limit"; the owner gets the reason; nothing half-done is pushed (decision 25).
- A command is declined → the lead is told and asks why, or chooses another way.
- A client disconnects mid-command → the lead is told; when the client is back, the host asks it what state it's in (decision 22).

## Domain (draft)
- **Host:** one per codebase; the owner's machine; runs the lead, the workers, the store, the build queue and a read-only git server; the only one that pushes and the only one that talks to Claude.
- **Client:** a terminal app on a developer's machine; identified by its invite token; shows batches, approves and runs commands, fetches code read-only.
- **Developer:** a person with a role, **owner** or **developer**. One owner per host.
- **Lead:** the coordinating Claude session; decides what to ask whom and starts workers. **Worker:** a Claude session the lead starts for a task (e.g. building a feature).
- **Question:** belongs to one topic (feature); options with a recommendation; may **depend on** earlier answers. States: *open → assigned (delivered in a batch) → answered*, or *assigned → handed on → assigned* when the timer runs out; *answered → in collision → settled*.
- **Batch:** up to about 4 related questions from one topic, delivered only when a developer asks for one.
- **Answer:** who, when, the chosen option or text; written into the docs as a decision by the lead.
- **Command:** a request to run something on one client. States: *sent → approved / declined → running → done (exit code, output)*, or *lost* if the client disconnects.
- **Build job:** waits in the host's queue and runs one at a time.
- **Invariants:** only the host pushes; clients never change the codebase; nothing runs on a client without its developer's approval or allow-list; every answer records who gave it; the host never relies on stored client state.

## Domain
To be discussed. First concepts: host, client, developer, question, answer, question dependency, batch, command and result.

## Risks
- **Running commands on developers' machines** for the host is powerful: needs a clear permission model.
- **Exposing the host** (e.g. The owner's PC) to other developers over the internet: needs authentication and a safe way to connect.
- **All Claude usage is billed to the host's account.** A claude.ai subscription login may not be allowed for this use (Agent SDK, serving several developers, maybe published); API key billing is the documented path.
- **The host machine must be on** for anyone to work (accepted, decision 15).
- **Using a subscription login against Anthropic's terms** (decision 26): confirm with Anthropic before more people use it or it goes public; switching to an API key is a setting.
- **Answers are text that the lead acts on:** a developer's answer can steer the lead; developers are trusted, and commands still need approval on the machine they run on.

## Open questions
None.

## Database
To be decided (the host will need to store questions, answers, dependencies and clients).

## Sub-features
| Project | Sub-feature | Status |
|---|---|---|
| host | [0001 Connection and protocol](../../host/features/0001-connection-and-protocol/README.md) | Done |
| host | [0002 Store and routing](../../host/features/0002-store-and-routing/README.md) | Done |
| host | [0003 Lead and workers](../../host/features/0003-lead-and-workers/README.md) | Done |
| host | [0004 Git, builds and commands](../../host/features/0004-git-builds-and-commands/README.md) | Done |
| client | [0001 Connection and identity](../../client/features/0001-connection-and-identity/README.md) | Done |
| client | [0002 Question UI](../../client/features/0002-question-ui/README.md) | Done |
| client | [0003 Command runner](../../client/features/0003-command-runner/README.md) | Done |

## Future
- The first project as the first user; maybe public later.
