The Claude Code skills a project has, and those it could be given, in one table (tickets AT-032 to AT-034). Why the switches
and requests work as they do: [ADR 0007](Decisions#adr-0007-skills-are-switched-per-person-and-claude-writes-them-on-request). A skill teaches Claude Code
one kind of task: a folder holding a `SKILL.md`, whose description Claude reads to know when to use it, and which a person can
also run by typing `/` and its name ([Claude Code's own page](https://code.claude.com/docs/en/skills)).

## The card and the table

**Agent Skills** is a section of the Studio and a card on the Overview. The card counts the skills Claude Code finds for the project
and how many are switched on, and says how many more could be added. **Show all skills** opens the table:

![The Agent Skills table of a made-up project](images/agent-skills-dark.png)

| Column | What it says |
|---|---|
| Skill | Its name, and the description from the top of its `SKILL.md` |
| From | Where it is (below) |
| State | On, off, limited (a settings file gives Claude Code another of its choices, such as "name-only"), or not added |
| Buttons | **Edit** or **Read** its `SKILL.md`, and **Add** for one the project does not have |

Two groups: **Skills Claude Code finds here**, then **Skills you can add**.

## Where skills come from

| From | Where | Shown as |
|---|---|---|
| This project | `.claude/skills` in the project's folder, the one holding the project file | Found, to edit |
| Your own | `.claude/skills` in the person's home folder | Found, to edit |
| Your team's folder | The [team folder](Project-Setup#set-up-claude) named for Set Up Claude, if any | To add |
| AI Transformation | Skills that come with the extension | To add |

- **The person's own wins.** Claude Code uses the person's own skill when the project has one of the same name; the project's row
  says so.
- **One to add is listed once**, and not at all once the project has a skill of that folder or name.
- **Adding** copies the skill's folder into the project's `.claude/skills` after a yes, as Set Up Claude does: plain files only, no
  links followed, nothing replaced. Everyone who opens the project's folder then has it.
- **It keeps itself up to date.** The table changes as the folders and settings files change, without a refresh.

## The skills AI Transformation offers

Five, written for projects set up here (ticket AT-035). Each starts from the map Set Up Claude writes, reads first, and asks
before it changes anything; each is under 4 KB.

| Skill | For |
|---|---|
| `project-map` | Where everything in the project is, before any task that spans more than one repository or wiki |
| `wiki-page` | Writing or tidying a page in a GitHub or Azure DevOps wiki, in that wiki's own conventions |
| `backlog` | The sprint and work items, read through the Azure DevOps connection; drafting stories and criteria |
| `pull-request-review` | Whether a change is ready to merge, with findings by file and line |
| `pipeline-failure` | Why a run failed: the first failing step, the likely change, and the smallest fix |

They are in the code repository's `skills/` folder, and in the packed extension.

## Categories

A skill's category comes from the top of its `SKILL.md` (ticket AT-037): `category` under `metadata`, the place the open Agent
Skills format keeps extra fields, or a plain `category` field. The table shows it in its own column, and, when there is more
than one, buttons show one category at a time. A skill that gives none is "Uncategorised": none is guessed. Ours are all
**Delivery**.

## Switching a skill off

**Switch off** and **Switch on**, on each skill Claude Code finds, are the person's own, for this project only.

- They are kept as `skillOverrides` in `.claude/settings.local.json`, in the project's folder: the file and setting Claude Code's
  own `/skills` menu writes. Claude Code takes a change up at once.
- **Off** writes `"off"` for the skill's name. **On** removes it again, or writes `"on"` when the project's shared
  `.claude/settings.json` would otherwise keep the skill off. Everything else in the file is kept as it was.
- A settings file that is not plain JSON, or a link, is left alone, and the table says why.
- Another of Claude Code's values, such as `"name-only"`, shows as **Limited**, with the value.
- Nothing is deleted: a skill switched off is still there, and still listed.

## Improving and writing skills with Claude

**Improve with Claude**, on a skill of the project's or the person's own, and **New skill with Claude**, above the table, open
Claude Code with a request filled in. The link cannot send it: the person reads it and sends it, or not.

- **Improve** asks Claude to read the skill, say in a few lines what it does well and what could be better, and ask what the person
  wants changed before changing anything, inside that skill's folder only.
- **New** asks Claude to ask what the task is, what a good result looks like and how the person would ask for it, then to propose a
  name and description before writing anything, in a new folder under `.claude/skills`.
- Both carry Claude Code's own advice on a good skill: a description that says what it does and when, a short `SKILL.md` with
  long material beside it, what it must never do and where to stop and ask, and nothing private.
- A skill from the team's folder or AI Transformation is added first, then improved as the project's own.
- They need the Claude Code extension; without it, they offer to show it. Claude Code sends what it reads to Anthropic, through the
  person's own Claude account.

## Limits

- **Off for `restricted` projects**, like [Set Up Claude](Project-Setup#set-up-claude): the card says why and lists nothing.
- At most 50 skills from each place. A `SKILL.md` over 256 KB is listed without its description.
- The webview is given each skill's place and folder name, never a path. A request from it names a skill shown in the table, or
  is ignored.
- Skills inside plugins, and those an organisation sets for everyone, are not listed.
- If the project's folder is itself a Git repository, keep `.claude/settings.local.json` out of it: the switches are one person's.
