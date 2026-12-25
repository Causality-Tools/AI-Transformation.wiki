A backlog kept in the project's own wiki, beside the pages it is built from. People and Claude read and change it as text, Git
keeps its history, and AI Transformation shows it on the Backlog page (ticket AT-056). This page is the format. The
`wiki-backlog` skill teaches it to Claude ([below](#the-skill)).

## A story

A heading with the story's number, one line of facts in italics, then the story and its checks.

```markdown
### T-0103 Book a visit
*M1 · Must · S · Needs: T-0102 · REQ-008*

As a visitor I need to pick a time, so that somebody expects me.

* Given a free time, when I pick it, then it is mine and nobody else can.
* Given no free time, then I am told when to look again.

*Read:* [Visits](Visits).
```

- **The number** is capital letters, a dash and digits, such as `T-0103` or `AT-012`. It is never used twice.
- **The line of facts** comes first under the heading, inside one pair of `*`, with ` · ` between the facts.
- **Checks** are the list entries. A story ends at the next heading of its own depth or higher.

| Fact | What it says |
|---|---|
| `M1` | Its milestone |
| `Must`, `Should` or `Could` | Its priority |
| `S`, `M` or `L` | Its size, beside other stories |
| `Needs: T-0102, T-0104` | The stories that come first; `–` for none |
| `Waits for: P-03` | There is nothing to build until this person or thing is ready |
| `Then: P-12` | Build it now. A person, or the real thing, tries it afterwards |
| `Doing: Claude` | Who is on it |
| `Done: 1a2b3c4` | The commits that built it, with its tests passing |
| `Checked: Developer A` | Who tried it, for a story with a `Then` |

Any other fact, such as `REQ-008`, is shown as it is written.

## Where a story stands

Nobody types a status, so it cannot disagree with the facts. The first row that fits is the one shown.

| Shown | When |
|---|---|
| To put right | The line cannot be read, a number is used twice, `Done` names no commit, `Checked` has no `Done`, its epic is not in the table of epics, or it is not done and needs a story that does not exist |
| In test | `Done`, with a `Then` and no `Checked` |
| Done | `Done` |
| In progress | `Doing` |
| Not started: waits for … | `Waits for` |
| Not started: needs … | A story it needs is not built. One in test counts as built |
| Not started: ready | Everything else |

**A milestone is built** when no story in it can still be built, even if some are in test, wait for somebody, or need one that
does. A story in progress or to put right still has to be built. It is **tried** when none is in test or waiting either.

## The pages

- **`Backlog.md`** comes first. Stories go there, on pages named `Backlog-…`, or in a `Backlog` folder.
- **Milestones** get their names from a table whose rows start with the number: `| **M1** | A first visit |`.
- **Epics**, if there are any, are named in a table on `Backlog.md`: `| **T-E01** | Visits |`. The first figures of a story's
  number are its epic, so `T-0103` is in `T-E01`. Letters with no epics in the table, such as `GH-214`, need none.
- **Build order** is the list or table between `<!-- order -->` and `<!-- /order -->`, by the first story number on each
  line. With none, stories follow the order they are written in, `Backlog.md` first and then each page by name.
- **Examples** in a code block, a quotation or a comment are not stories.

## The skill

`wiki-backlog`, in the skills library (tickets AT-057 and AT-059), starts a backlog in this form, turns another list into it, and keeps it true
while Claude builds. Switch it on in **Agent Skills** for each project that keeps its backlog this way. It brings a checker:

- **Problems:** it finds what stops a story's place being worked out, a misspelt fact such as `Depends on:`, a story done before what
  it needs, and stories that need each other in a ring.
- **Questions:** `--next` and `--story` answer without reading every page. `--gate M1` says whether a milestone is built, and with
  `--tried`, whether it is tried too. `--free T-E01 BUG` gives the next free number in an epic or in any list the wiki keeps.
- **Conversion:** `--against` counts every number and commit of the old backlog in the new one.
- **Build order:** `--write-order` writes a table for each milestone between the marks, each story linked to its heading. A table with
  other columns is a project's own, and is left alone unless the owner wants it taken over: `--take-over` replaces it and keeps its order.

The checker and the extension work out where a story stands by the same rules. A change to one is a change to both.

## What the Backlog page shows

The first milestone with something left to build. A milestone where every story left only waits for somebody is passed over, and
what waits is still listed. So is anything in progress or to put right, in any milestone. Each milestone that is built, with
stories left to try or waiting for somebody, is named with how many of each.

- **To choose it:** **Choose a backlog**, then **A wiki**. In the [project file](Studio#the-project-file) it is
  `"backlog": { "provider": "gh", "wiki": "wiki" }`, with the wiki's own provider and `id`.
- **It is read from this computer**, with no sign-in, and again whenever one of its pages is saved. What a teammate has pushed
  shows once it is pulled.
- **It is only read.** **Open its page** goes to the story in the editor, where it can be changed.
- **Limits:** 400 stories shown at once, 300 pages, and 2 MB a page. A link inside the wiki is not followed.
