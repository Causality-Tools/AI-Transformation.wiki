From a few pasted addresses to one folder where the person and Claude both find everything (tickets AT-007, AT-027 and
AT-028). There are three steps, each also a command of its own: **New Project**, **Clone What Is Missing** and
**Set Up Claude**. Each says what it will do and waits for a yes. Why they are as they are:
[ADR 0005](Decisions#adr-0005-the-project-file-sets-up-the-folder-and-claude).

## New Project

![The list to choose from, with made-up names](images/new-project-choose.png)

On Home, on an Overview with no project, and in the Command Palette.

| Step | What is asked |
|---|---|
| 1. Folder | The open one, or another. One that has a project file already is not given a second |
| 2. Addresses | Any number of Azure DevOps and GitHub addresses, as a browser or Git shows them. Clones at the top of the folder are found and filled in |
| 3. What belongs | After a Microsoft sign-in, one list per Azure DevOps project: wikis, repositories and pipelines. What was pasted is ticked |
| 4. Backlog | Whose: the project's default team first, or none |
| 5. Name | What people will see |
| 6. Confidentiality | Internal, client confidential or restricted |

It then says what it will write and, after a yes, writes one [project file](Studio#the-project-file). The file passes the same
check as one written by hand, or it is not written.

- **Without a sign-in** it goes on with only what was pasted, and contacts nothing.
- **Signed in, it only reads** names: projects, teams, wikis, repositories and pipelines.
- **What was pasted but not found** with that account is left out, and named. So is a name a project file cannot hold.
- **An address with a password or token before an `@`** is refused, and the message does not repeat it.
- **GitHub is not signed in to.** A repository's branch is taken to be `main`, and a wiki's `master`, until the clone says otherwise.
- **Another folder** opens in a new window, or in this one if it is empty, and the next steps go on there.

## Clone What Is Missing

The Overview says how many of the project's wikis and repositories are not on this computer. The person ticks which to clone. A
project manager can take the wikis alone.

- **VS Code's own Git support clones**, with the sign-in Git already has. The extension runs no Git and sees no password.
- **What is there is never touched.** Each clone is made in a temporary folder inside the project and moved to its place when it
  is whole. A folder that exists is left alone, as is a place behind a link that leads out of the project.
- **A branch that does not exist** is named, and the project file can be put right with one click. Nothing else in the file changes.
- **A clone kept elsewhere** that VS Code offers instead is not used: Claude would not find it in the folder.
- **If one fails,** the rest go on, and the reason is shown with a way to Git's log.

`assumption`: nobody needs one clone shared between two projects.

## Set Up Claude

![What will be written, with made-up names](images/set-up-claude.png)

[Claude Code](https://code.claude.com/docs) works in one folder. These four files at its top tell it what the project is and let it
reach Azure DevOps:

| File | What it holds | If it is there already |
|---|---|---|
| `.claude/ai-project.md` | The map: each wiki and repository with its folder, the backlog, the pipelines, and a few working rules | Replaced, because it is made from the project file |
| `.mcp.json` | One connection for each Azure DevOps organisation, through [Microsoft's connector](https://github.com/microsoft/azure-devops-mcp), at a fixed version | Gains what is missing |
| `.claude/settings.json` | Claude Code must ask before anything that can change Azure DevOps, and before a push | Gains what is missing |
| `CLAUDE.md` | A start for the team's own rules, and one line that brings in the map | Gains that one line |

- **The person sees the changes first**, as a list or side by side.
- **A file that cannot be read, is a link, or repeats a field is left alone**, and named.
- **Claude Code asks once to approve the connection.** At its first use a browser opens for the Microsoft sign-in. No token is
  made. It needs Node.js.
- **Claude can change Azure DevOps, with a yes each time.** The list of what to ask about was compared with what the connector itself
  marks as able to change something, and matched. An ask rule holds in every mode, auto mode included.
- **The Claude card on the Overview** (pictured below) says what Claude can and cannot see, and what is still to set up. It cannot tell whether the
  connection has been approved, and says so.
- **GitHub:** code, wikis and history come from the clones. Claude has no connection to its pull requests and issues, because GitHub's
  own connector needs a token pasted into Claude Code.
- **A team folder**, named once in each person's settings, can hold the team's `ORG_BRIEFING.md` and its skills. They are copied into each
  project. A skills library, with each skill in a top-level `skills` folder, can be named there too: its skills are offered in
  [Agent Skills](Agent-Skills#where-skills-come-from) and copied one at a time, when switched on.
- **Off for `restricted` projects.** Claude Code sends what it reads to Anthropic, through the person's own account.

![What Claude can see, in a made-up project](images/claude-card.png)

## For the rest of a team

One person makes the project and shares the project file. Everyone else puts it in an empty folder, opens that folder, and presses
**Clone what is missing**, then **Set Up Claude**. The file names an organisation and its projects, so it is kept where the team keeps
such things and not in a public repository.

## Checked

| What | How |
|---|---|
| Addresses, the project file made from them, the files for Claude, and where a clone may go | Unit tests, with made-up names |
| The whole path from Home to Claude's files | By machine on 0.10.1, packed, in a spare VS Code 1.150 on macOS, with made-up Azure DevOps answers and local stand-ins for the remotes |
| Another folder, without a sign-in | The same way |
| The connection file | Read by Claude Code 2.1.289, which showed it as waiting for approval |
| Not yet | A real organisation from start to finish, a real clone that needs a sign-in, Claude's first use of the connection, and Windows |
