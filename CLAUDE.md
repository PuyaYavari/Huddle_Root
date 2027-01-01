# Huddle: one Claude agent, several developers

Workspace root. This repo (`https://github.com/PuyaYavari/Huddle_Root`) holds the product-wide docs and points to the project repos as **git submodules**. Each project has its own CLAUDE.md with the details; this file is the shared context.

## Goal
Huddle lets several developers work with **one central Claude agent** on the same codebase without stepping on each other. The agent (the **host**) runs next to the codebase, e.g. on Puya's PC, and runs a discussion-first development process for everyone. Developers connect with a **client**: it shows them the agent's questions, sends their answers back, and runs commands the agent asks for. The host knows which developer answered which question and how questions depend on each other, so unrelated questions (even about the same feature) can be answered by different people in parallel, while related ones wait or go to whoever answered the earlier one. Goal: no colliding answers, no question asked twice, no one working from stale docs (described by the user, 2026-12-29).

Built to be reusable, and maybe shared publicly later. **First user: PuyaCraft** (`D:\Proj\PuyaCraft`), where Puya and Adrian develop together; that need is why Huddle exists.

**Start here for the state of the product:** `features/README.md` (product features in implementation order, and the **Plan**: what's agreed next and what's unscheduled). Details per project: `<project>/features/`.

## Projects
| Folder | What | Stack | Details |
|---|---|---|---|
| `host/` | The central agent: Claude, question tracking and dependencies, the record, commands to clients | TypeScript / Node, Claude Agent SDK (intended) | `host/CLAUDE.md` |
| `client/` | What each developer runs: questions and answers, runs the host's commands | Electron desktop app (TypeScript, React), Windows installer served by the host | `client/CLAUDE.md` |
| `hub/` | One installation for several projects: accounts, projects and access, a host per project started on demand, one address that forwards to them (product 0004; being discussed, no code yet) | TypeScript / Node (intended) | `hub/CLAUDE.md` |

## Architecture
One host per codebase; any number of clients connect to it. Coming with product 0004: a **hub** per machine runs the hosts of several projects as child processes, holds the accounts and access, and is the one address clients connect to. Only the host talks to Claude. Everything else is decided feature by feature, starting with feature 0001.

VS Code: open `huddle.code-workspace` (multi-root: the root plus one folder per project).

## Settled decisions
- **Its own product**, separate from PuyaCraft, so it can be reused and maybe published (user, 2026-12-29).
- **Name: Huddle** (user, 2026-12-29).
- **A central agent with clients**, chosen over a lighter git-only scheme (discussion claims and question ids in the docs) (user, 2026-12-29; reason not recorded beyond wanting the agent to know who answered what and how questions connect).
- **Only the host uses Claude.** Clients are UIs and command runners and need no Claude subscription or credentials (user, 2026-12-29).
- **Parallel work within a feature:** several people can work on one feature as long as their decisions don't collide; unrelated questions can go to different people (user, 2026-12-29).
- **Public GitHub repos** (Huddle_Root, huddle_host, huddle_client, huddle_hub): private at first (2026-12-29), made public by Puya; huddle_hub created public on 2027-01-01. License not picked yet.
- **Projects host + client; stack TypeScript / Node** (confirmed in feature 0001). **hub** added on 2027-01-01 as its own repo (product 0004 decision 8).

## Development process (important: the user's chosen way of working)
Every feature goes through two phases. **No code before the feature's documents are agreed.**

1. **Discuss → feature documents.** The user and Claude talk the feature through in full detail, and the conversation produces complete feature documents. Claude's role here is to brainstorm, ask as many questions as possible, and bring every detail to light, not to rush to a solution. Ask in small batches (a few related questions at a time), propose options with a recommendation where a choice matters, and **always ask decisions interactively with the AskUserQuestion tool, never as a plain-text list of questions**: each question gets its options with Claude's recommended option(s) listed first and marked "(Recommended)" so they are pre-selected and the user can accept them with one submit; "Other" (always added by the tool) lets the user give a custom answer; use multi-select where several options can apply; brief context (trade-offs, a comparison table) goes in the message before the questions. Then challenge assumptions, and point out what hasn't been considered. Write the answers into the feature document as the discussion goes, and keep a `## Open questions` section until it's empty. Cover at least:
   - goal, users, scope and **non-goals**
   - functional and non-functional requirements
   - use cases and scenarios; flows (happy path, errors, cancellations), as diagrams where useful
   - domain: concepts, rules, states and transitions, invariants
   - UI/UX design per app
   - API contract (endpoints, requests, responses, errors, versioning with installed apps)
   - **database impact** (see below)
   - security, privacy; authentication and authorization
   - edge cases; failure modes (backend down, external API errors, quotas, concurrency)
   - scalability and performance; running cost
   - migration and rollout (existing data, backwards compatibility, rollback, order of backend vs app releases)
   - testing approach; observability (logs)
   - risks, alternatives considered and why they were rejected, future extensions

   The user decides when there are enough details to move on.
2. **Then, depending on the level:**
   - **Product (root) feature** → Claude breaks it down into project features (one or more per app/backend), creates their folders with as much detail as possible carried over from the discussion, links them from the product feature, and tells the user which ones to go to next. Each project feature then gets its own discussion (phase 1) before it's built.
   - **Project feature** → Claude implements it end to end from the agreed documents (code, tests, migrations, docs), runs the tests, and tries it on a device when possible. If the implementation needs to differ from the document, stop and discuss it with the user, then update the document. When done, the document reflects what was actually built and lists its commits.

A smaller piece of work inside an existing product feature can be discussed in its own document in that feature's folder (e.g. `features/0005-parental-control/add-channel.md`), then broken down the same way.

Feature status values: `Discussing` → `Agreed` (ready to build / to break down) → `In progress` → `Done`; also `Postponed` or `Dropped` (keep the folder and record why).

## How we work
- **Roles**: the user decides what to build, one feature/step at a time, following the development process above. Claude brainstorms and asks during discussion, then implements end to end (all projects involved + tests + docs), runs the tests, and tries things on a device when possible. **Claude asks before every release and every outward step** (pushing release tags, deploying, creating repos, cloud consoles, anything with the user's accounts or secrets) unless the user has explicitly handed a step over; record such hand-overs here.
- **Docs are part of every change**: update the CLAUDE.md of each project touched (and this file for product-wide changes) in the same step.
- **Feature logs**: each project keeps `features/NNNN-<feature>/README.md`, numbered per project in the order the features were started, like a git history (a feature takes the next number when its folder is created, i.e. when its discussion starts; numbers never change, even for postponed or dropped features). The index `features/README.md` lists them in that order; other docs about a feature go in its folder. Each records what the feature does, requirements, every decision with its reason, dropped alternatives, scenarios, flows, risks, future plans, and a table of the commits that changed it (short hash linked to `https://github.com/PuyaYavari/<repo>/commit/<full hash>`, date, release tag if any, a few words). Update the log in the same step as the change, and start a new folder for a new feature. A commit can't contain its own hash, so add its row right after committing, in a small follow-up commit that isn't listed itself. If a reason wasn't given, write that it wasn't recorded instead of guessing.
- **Product features** (`features/` in this root repo): the overall capabilities, numbered the same way (the next number when the feature's discussion starts). Each has the goal, what it covers, key product decisions, its sub-features per project (links to the project feature logs) and its future. Product-level discussion results (requirements, use cases, flows, domain rules, risks, open questions) go here too; app-specific details go into the project features after the breakdown. Every project feature belongs to exactly one product feature and links back to it (`**Product feature:**` line). `features/README.md` also holds the **Plan**: agreed next steps in order, and unscheduled items. When work on an item starts, it becomes a sub-feature of an existing product feature or a new numbered one, and leaves the plan. Keep the plan current whenever the user decides something about future work.
- **Database impact of every feature**: each feature log has a `## Database` section that says exactly how the database changes: tables, columns, constraints, indexes and sequences added, changed or dropped; the migration file(s); data migrations or backfills and what happens to existing rows; whether the migration is backwards-compatible / rollback-safe (if not: back up before deploying); or plainly "No database changes". App features name the backend feature that makes the change. Write it while planning, and correct it after implementing. Once a database exists, keep a schema document (e.g. `<backend>/DATABASE.md`: diagram + table details + migration history) and update it with every migration.
- **Git (submodules)**: commit inside the project repo first; then commit in this root repo to move the submodule pointer, so the root records which versions belong together. Clone everything with `git clone --recurse-submodules`; after pulling the root, `git submodule update --init`.
- **Releases**: not set up yet.

## Developers
**Puya** (GitHub: PuyaYavari)
- Computer engineering background. Writes in English or Turkish; reply in the language of the message.

**Adrian** develops PuyaCraft with Puya; whether he works on Huddle itself isn't recorded.

## Environment
- Puya's Windows 11 machine; GitHub CLI (`gh`) logged in as PuyaYavari. C: is nearly full: keep caches and tools on D:.
- Node.js 26 LTS (installed 2026-12-29 with winget, replacing Node 18; Huddle needs Node 24+ for `node:sqlite`). Shells opened before the install may still find Node 18: put `C:\Program Files\nodejs` first on the PATH or open a new one.
- Tailscale is installed; this machine's Tailscale IPv4 address was 100.82.74.117 on 2026-12-29 (`tailscale ip -4`).
