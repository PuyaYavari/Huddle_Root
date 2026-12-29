# 0001 Core design

**Status:** Discussing (started 2026-12-29) · **Projects:** host, client

## Goal
Decide how Huddle works as a whole: how one central Claude agent (the host) runs a discussion-first development process for several developers at once, how developers connect and take part (clients), and how the host keeps answers from colliding.

## Scope (as described by the user, 2026-12-29)
- "There will be an agent running on top of the codebase (on my local machine for example) and then there will be clients that connect to this agent and send answers and ask for next batch of questions, or if needed ask for commands and send results, basically the agent controls this clients."
- "The agent knows which client answered which question and the connection between questions so there will be no collisions or wtf moments."
- "Multiple people can work on the same feature as long as their decisions do not collide, so the questions that are unrelated to each other can be answered by different people."
- Only the host needs a Claude subscription; "clients are only UIs and command executers."
- Collisions to prevent: two people discussing the same feature; shared docs changed from two sides; a session working from stale docs; the same question asked twice.

## Non-goals (for now)
- To be discussed.

## Decisions
| # | Decision | Why | Date |
|---|---|---|---|
| 1 | A central agent with clients, not a git-only scheme (discussion claims and question ids in the docs) | The user's choice; the agent should know who answered what and how questions connect | 2026-12-29 |
| 2 | Only the host talks to Claude; clients need no Claude account | The user doesn't want clients to need a subscription | 2026-12-29 |
| 3 | Unrelated questions of one feature can go to different people in parallel | The user: people can share a feature as long as their decisions don't collide | 2026-12-29 |

## Use cases and flows
To be discussed.

## Domain
To be discussed. First concepts: host, client, developer, question, answer, question dependency, batch, command and result.

## Risks
- **Running commands on developers' machines** for the host is powerful: needs a clear permission model.
- **Exposing the host** (e.g. Puya's PC) to other developers over the internet: needs authentication and a safe way to connect.
- **All Claude usage is billed to the host's account.**
- **The host machine must be on** for anyone to work.

## Open questions
1. How the host runs Claude: one long session, or one session per feature or topic.
2. How clients reach the host (same network, a tunnel, a relay), and how they authenticate.
3. What commands are for, and who approves them on the client.
4. Who decides when answers collide.
5. Client UI: terminal, web, VS Code.
6. Where the record lives (the codebase's own docs, the host's store, both).
7. Offline: what happens when the host or a client is away.

## Database
To be decided (the host will need to store questions, answers, dependencies and clients).

## Sub-features
| Project | Sub-feature | Status |
|---|---|---|

## Future
- PuyaCraft as the first user; maybe public later.
