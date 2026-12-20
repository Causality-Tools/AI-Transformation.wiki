The Claude Code skills a workspace has, and those it could be given, in tables with a switch on every row (tickets AT-032 to
AT-046). Why the switches and requests work as they do: [ADR 0007](Decisions#adr-0007-skills-are-switched-per-person-and-claude-writes-them-on-request). A skill teaches Claude Code
one kind of task: a folder holding a `SKILL.md`, whose description Claude reads to know when to use it, and which a person can
also run by typing `/` and its name ([Claude Code's own page](https://code.claude.com/docs/en/skills)).

## The card and the page

**Agent Skills** is a page of the Studio and a card on the Overview. The card counts the skills Claude Code finds for the
workspace and how many are switched on, and says how many more could be. The Agent Skills row, or the card's **Show all
skills**, switches the Studio editor to the page:

![The Agent Skills page of a made-up project](images/agent-skills-dark.png)

- **Directly installed** comes first: the skills in the workspace's own `.claude/skills` that were not copied from a source,
  and the person's own, marked "Yours, in every workspace".
- **Then a table for each category** of the rest, alphabetically, with "Uncategorised" last, each titled with how many it
  shows. A skill copied from a source stands in its category's table, switched on.
- **Find** narrows every table by a name or a word once there are more than eight skills; a table with no match is left out.

Every table has the same columns, at the same widths, skills in alphabetical order:

| Column | What it says |
|---|---|
| Skill | Its name and description. A long description shows its first sentence, with **More** for the rest |
| Use | A switch: on or off. **Limited** when a settings file gives Claude Code another of its choices, such as "name-only" |
| Buttons | **Edit** or **Read** its `SKILL.md`; **Improve with Claude**; **Update** or **Compare with Claude** for a copy that is behind |

## Where skills come from

| From | Where | Shown as |
|---|---|---|
| This workspace | `.claude/skills` in the project's folder, the one holding the project file | Found: on unless switched off |
| Your own | `.claude/skills` in the person's home folder, or under the folder `CLAUDE_CONFIG_DIR` names | Found: on unless switched off |
| Skills library | The `skills` folder of the GitHub repository `Causality-Tools/Agentic-Skills-Library` ([below](#the-skills-library-on-github)) | Offered: off |
| AI Transformation | Skills that come with the extension | Offered: off |

- **The person's own wins.** Claude Code uses the person's own skill when the project has one of the same name; the project's row
  says so.
- **An offered skill is listed once**, and not at all once the project has a skill of that folder or name.
- **No team level.** Everything is the workspace's own: a team folder, whose skills Set Up Claude used to copy into each
  project, is parked (ticket AT-046), in the code and switched off. A setting that names one is ignored, never deleted.
- **Offered skills start off** because Claude Code reads the description of every skill that is on at the start of each session,
  within a small share of what it can hold; past that it leaves descriptions out, and those skills are used less.
- **It keeps itself up to date.** The table changes as the folders and settings files change, without a refresh.

## The skills library on GitHub

The skills library is the GitHub repository `Causality-Tools/Agentic-Skills-Library`: every skill in its `skills` folder on
`main` (tickets AT-045 and AT-047).

- **Read with no sign-in**, because it is public. Two questions of GitHub's API, the commit at the tip of `main` and Git's list
  of the skills' files, then each `SKILL.md` from where GitHub serves files. GitHub answers 60 such questions an hour from a
  computer with no sign-in. Each file is checked against Git's name for it and kept, so reading again fetches only what changed.
- **Through the person's own GitHub sign-in only as a way round**: when GitHub will not answer without one (too many
  questions from this computer, or the library no longer public) and they have connected to GitHub for pull requests.
  Connecting then reads again a library that could not be read.
- **Read when it is needed**: when the Studio first shows a project, and on **Read it again**. The page says when it was read,
  or when and why it could not be; what was read before stays shown.
- **Switching one on fetches it** at the commit that was read, so a push meanwhile cannot mix two versions, then copies it in
  as from any folder. Only text files are taken: a picture, a link or another repository inside it is left out and named.
  A name that could lead out of the skill's folder refuses the whole skill.
- **A copy's note** names the repository, the commit and Git's name for the skill's folder, which changes whenever anything
  in it does: that is how the table knows the library has a newer one. **Compare with Claude** fetches the library's
  version into the extension's own folder, for Claude Code to read.
- **Public**: everyone sees all its skills, with no GitHub account. A new skill appears once it is on `main` and the library
  is read again.

## One switch for every skill

Every row has the same switch. It is the person's own, for this project only.

- **Off and on are kept as `skillOverrides` in `.claude/settings.local.json`**, in the project's folder: the file and setting
  Claude Code's own `/skills` menu writes. Claude Code takes a change up at once.
- **Off** writes `"off"` for the skill's name. **On** removes it again, or writes `"on"` when the project's shared
  `.claude/settings.json` would otherwise keep the skill off. Everything else in the file is kept as it was.
- **Switching on an offered skill copies it in first**: its folder goes into the project's `.claude/skills`, plain files only, no
  links followed, nothing replaced. Everyone who opens the project's folder then has it. The person is asked the first time in
  a project, and not again.
- **A whole category has no switch of its own**: that switch is parked, in the code and switched off (ticket AT-044).
- A settings file that is not plain JSON, or a link, is left alone, and the table says why.
- Nothing is deleted: a skill switched off is still there, and still listed.

## A copy remembers where it came from

A skill copied in has `.skill-origin.json` beside its `SKILL.md`: which source, the skill's folder name there, and a fingerprint
of its files when copied. It names no folder on anyone's computer, since it goes wherever the project's folder goes.

| The table says | When | What can be done |
|---|---|---|
| Nothing | The copy and its source are the same | Nothing to do |
| Newer in the skills library | The source changed; the copy has not | **Update** makes the copy the same as the source, after a yes |
| Changed here since it was copied | The copy changed; the source has not | Nothing: it is the project's own now |
| Changed here, and newer in the skills library | Both changed | **Compare with Claude** asks Claude to show the differences |

- **A changed copy is never written over.** Update checks the copy again after the yes, and stops if it has changed.
- Update writes plain files only; a link inside the copy stops it before anything is written.
- Text counts the same whichever way its lines end, so a clone on another system does not read as changed.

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
Skills format keeps extra fields, or a plain `category` field. A skill that gives none is "Uncategorised": none is guessed. Ours
are all **Delivery**.

## Improving and writing skills with Claude

**Improve with Claude**, on a skill of the project's or the person's own, **Compare with Claude**, on a copy changed in both
places, and **New skill with Claude**, under the table, open Claude Code with a request filled in. The link cannot send it: the
person reads it and sends it, or not.

- **Improve** asks Claude to read the skill, say in a few lines what it does well and what could be better, and ask what the person
  wants changed before changing anything, inside that skill's folder only.
- **Compare** names the copy and the folder it came from, asks what differs and which changes are the person's, and changes
  nothing until told, never the source.
- **New** asks Claude to ask what the task is, what a good result looks like and how the person would ask for it, then to propose a
  name and description before writing anything, in a new folder under `.claude/skills`.
- Improve and New carry Claude Code's own advice on a good skill: a description that says what it does and when, a short
  `SKILL.md` with long material beside it, what it must never do and where to stop and ask, and nothing private.
- They need the Claude Code extension; without it, they offer to show it. Claude Code sends what it reads to Anthropic, through the
  person's own Claude account.

## Limits

- **Off for `restricted` projects**, like [Set Up Claude](Project-Setup#set-up-claude): the card says why and lists nothing.
- At most 200 skills from each place. A `SKILL.md` over 256 KB is listed without its description.
- The webview is given each skill's place and folder name, or a category, never a path. A request from it names a skill shown
  in the table, or is ignored.
- Skills inside plugins, and those an organisation sets for everyone, are not listed: Claude Code's switch does not reach a
  skill inside a plugin.
- A copied skill is in the shared project folder, so a teammate has it switched on until they switch it off.
- If the project's folder is itself a Git repository, keep `.claude/settings.local.json` out of it: the switches are one person's.
