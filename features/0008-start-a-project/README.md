# 0008 Start a project

**Status:** Done (2027-01-02: the owner started a real project with it, local only; creating repositories on GitHub is tested against a fake `gh` only, not yet with real ones) · **Projects:** host, hub, client

## Goal
Let the hub owner start a brand-new project from the Hub page: give its name, and Huddle sets it up with the right structure and adds it to the hub.

## Scope (as described by the owner, 2027-01-02)
- "In the hub page, there is the add project button and we need a new 'start project' button that gets a project name and does all the things that the 'new project' command does. Sets up a new project in the correct format with the correct structure and adds it to the hub."

## Where it starts (2027-01-02)
- **Add a project** (product 0004 decision 19) takes a name and an existing folder: a git repository with a remote. It offers a starter `huddle.json` when there is none.
- **The `new-project` command** is a Claude Code skill in the owner's own user folder, not part of Huddle. Claude follows it in a conversation:
  - it asks for the product's goal and users, its projects (folder, role, stack), the git hosting and the decisions already made;
  - it creates one repository per project and a root repository with them as submodules: `CLAUDE.md` with the development process, `README.md`, `features/README.md`, a VS Code workspace; no code;
  - it creates the GitHub repositories after a confirmation, pushes, and starts the discussion of the first product feature.
- So a name alone doesn't answer everything the command asks. Where the rest comes from is the main question here.
- The hub never talks to Claude itself; the hosts it starts do.

## Decisions
| # | Decision | Why | Date |
|---|---|---|---|
| 1 | **The form asks for the name; the rest comes from a discussion with the project's lead, by sending and receiving messages, ending in a final confirmation** when the lead thinks it has enough to start. Dropped: the lead asking through separate Huddle questions (the first recommendation); a full form filled in up front; a single repository without sub-projects | The owner's choice, changing the recommendation from questions to a conversation; further reason not recorded | 2027-01-02 |
| 2 | **Where the repositories are created is asked for each project**, perhaps with a simple checkbox before or after the discussion (which one is still open). Dropped: always GitHub; always local only | The owner's choice; reason not recorded | 2027-01-02 |
| 3 | **The folder is `<default place>\<name>`, shown in the form and editable**; the hub remembers the default place. Dropped: a fixed place never shown; asking for a folder every time | Recommended and chosen | 2027-01-02 |
| 4 | **The templates ship with the hub**, as a generic copy of the owner's. The owner's own command stays separate, so a change to the way of working must be made in both. Dropped: a copy with an override folder; reading the owner's skill folder | Recommended and chosen: works on anyone's installation | 2027-01-02 |
| 5 | **The discussion is a setup screen built on planning topics**: opening a project that is "Setting up" shows only this conversation; afterwards it stays in Planning as a record. Dropped: an ordinary Planning topic (easy to miss); a chat inside the Hub page (needs its own link to the lead) | Recommended and chosen | 2027-01-02 |
| 6 | **"Create on GitHub" is a checkbox on the final confirmation**, with the account, private or public, and the repository names. This settles the moment left open in decision 2. Dropped: on the first form | Recommended and chosen: the sub-projects are known by then, so the owner sees exactly what will be created | 2027-01-02 |
| 7 | **Huddle's own code creates the folders, repositories and submodules from the templates; the lead then fills in the docs.** Dropped: the lead running git and gh itself | Recommended and chosen: the same structure every time, failed steps can be retried, and the lead keeps to docs only | 2027-01-02 |
| 8 | **Cancelling the setup removes the project from the hub; its folder is deleted only if it holds nothing but what Huddle created.** Dropped: always keeping the folder; no cancel button | Recommended and chosen; nothing is on GitHub before the confirmation | 2027-01-02 |
| 9 | **A local-only project works fully, and can be published later**: the lead commits locally and never pushes, teammates clone through the hub as usual, and a "Publish to GitHub" button on the project's card creates the repositories later. The hub's rule that a project needs a remote is relaxed for these. Dropped: no publish button | Recommended and chosen | 2027-01-02 |
| 10 | **A failed creation is kept and can be retried**: the card lists each step as done or failed with the reason; the owner can fix a name and retry from the failed step, or continue local only. Nothing on GitHub is ever deleted automatically. Dropped: undoing the local steps | Recommended and chosen | 2027-01-02 |
| 11 | **Only the hub owner starts, discusses and confirms, from the PC or the phone.** Others get access when the setup is done. Dropped: PC only; invited people joining the discussion | Recommended and chosen | 2027-01-02 |
| 12 | **After the setup: the lead asks for the first product feature and starts its discussion; a starter huddle.json without commands is created with the structure; the app offers to invite people.** Not chosen: adding sub-projects later through the same card (see Future) | Chosen by the owner | 2027-01-02 |
| 13 | **The hub creates, the host discusses**: the hub holds the templates and the "Setting up" state and runs all git and GitHub steps; the host runs the conversation and the setup card. Dropped: the host doing both | Recommended and chosen: the GitHub steps stay away from the agents | 2027-01-02 |
| 14 | **On the setup card, the folder names, repository names, account and private/public are editable**; the goal, sub-projects and stacks change by telling the lead, which shows a new card. Dropped: everything editable; read-only | Recommended and chosen | 2027-01-02 |
| 15 | **Confirming with GitHub checked also approves the setup's own pushes** (the initial structure and the docs the lead then fills in). Later pushes need approval as usual. Dropped: asking again for the docs | Recommended and chosen | 2027-01-02 |
| 16 | **A product with one project: the lead asks**, recommending a root repository plus one submodule and offering a single repository. Needs a second, smaller set of templates. Dropped: always root plus submodule | Recommended and chosen | 2027-01-02 |
| 17 | **Breakdown: host 0010, hub 0004, client 0009**, built in that order since the protocol comes first. Dropped: moving "Publish to GitHub" to a later step | Recommended and chosen | 2027-01-02 |
| 18 | **Testing: automated, then one real project.** Tests use a scripted lead, temporary folders and a fake gh, so nothing reaches GitHub; then the owner starts one real project on the hub with private repositories, before Done. Dropped: a real try without GitHub | Recommended and chosen | 2027-01-02 |
| 19 | **The edge cases below** | Proposed and confirmed | 2027-01-02 |

## Non-goals (for now)
- Application code: only structure, docs and git, like the command.
- Adding another sub-project after the setup (decision 12).

## Flow
1. Hub > Projects > **Start a project**: the name, and the folder (default place + name, editable).
2. The hub makes the folder as a local git repository with a minimal `CLAUDE.md`, and adds the project as **Setting up**.
3. The setup screen opens. The lead asks in messages about the goal, the users, the sub-projects, their stacks and the decisions already made.
4. When it has enough, the lead shows the setup card: the goal, the sub-projects, the folder, the repository names, and the GitHub checkbox. The owner confirms, or keeps talking.
5. Huddle creates the structure; the lead fills in the docs; the project becomes an ordinary one.

## Open questions
None at the product level; each project feature has its own.

## Edge cases
- **The folder exists and isn't empty:** refused before anything is made, pointing to "Add an existing project".
- **The name can't be a folder or repository name:** the form suggests a safe version; the display name stays as typed.
- **gh is missing or not logged in on the hub's computer:** the GitHub checkbox is disabled with the reason; local only still works.
- **git has no user name or email:** said on the form, before anything is made.
- **The hub or host restarts during the discussion:** the conversation and the card are stored and continue.
- **The hub restarts during the creation:** the finished steps are stored; the card offers Retry.
- **Confirmed twice** (PC and phone): the second confirmation is ignored.
- **The usage limit is reached during the discussion:** it pauses like any other lead work and resumes.

## Database
- **hub:** a new migration: a setup state on projects (setting up, creating, failed, ready; existing rows become ready), the confirmed setup with its steps and their results, and the default place for new projects. Additive; existing rows keep working.
- **host:** a new migration for the setup card, linked to its planning topic. Additive.

## Sub-features
| Project | Sub-feature | What |
|---|---|---|
| host | [0010 Project setup discussion](../../host/features/0010-project-setup-discussion/README.md) | The setup topic, the lead's instructions and setup card tool, passing the confirmed card to the hub, filling in the docs afterwards, no pulls or pushes without a remote; the protocol messages (a minor version) |
| hub | [0004 Starting projects](../../hub/features/0004-starting-projects/README.md) | Start, cancel, the templates, the creation steps with retry, gh checks, publishing a local project later, projects without a remote |
| client | [0009 Start a project](../../client/features/0009-start-a-project/README.md) | The form, the setup screen and card on the PC and the phone, the steps with Retry, Publish to GitHub, the offer to invite people |

## Future
- Adding a sub-project to an existing project through the same card and creation steps.
