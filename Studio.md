The Studio is AI Transformation's own part of the VS Code window (tickets AT-004 and AT-005). It sits beside the
native editor, Source Control, Search and terminal, which stay as they are.

## What it has today

- **An activity bar entry, "AI Transformation"**, opening a side bar with two views:
  - **Studio** lists the sections. Overview and Living Wiki work. Backlog, Repositories, Pipelines, Quality &
    Evidence and Project Graph are greyed out and marked "Not available yet" until each has a data source.
  - **Living Wiki** is the Wiki Viewer's page tree, shared with the Explorer's Wiki view: the same pages in the
    same order. The current page is highlighted in whichever view is showing.
- **The Overview** (command **AI Transformation: Open Overview**) is a dashboard in the editor area. It shows only
  what the extension has read:
  - the wikis in the workspace and their page counts, each with a button that opens its first page;
  - where the figures came from, and when the wikis were last read from disk (not when the panel was drawn);
  - a card for each planned section, saying that no data source is connected;
  - a button, **Open the demo project**.

See [Design System](Design-System) for screenshots of the Overview.

## The demo project

**AI Transformation: Open Demo Project** opens Project Atlas: a made-up project, in its own tab, to show how the
Studio will look with a project connected. Made-up and real data never share a screen: the demo tab shows only
the demo, and the Overview only what it read from the workspace.

![The demo project, dark theme](images/demo-dark.png)

**Marked as a demo everywhere.** The tab is titled "Project Atlas (demo)". A banner that cannot be closed says
everything is made up and nothing is read from Azure DevOps or GitHub. Every card and every detail carries a
"Demo" label and a "Demo data, made up" footer, so a cropped screenshot still says it. The data carries the mark
too: both sides refuse a demo state in which any part is not marked as demo data. Its date is made up and fixed;
the demo never shows the time it was opened, because nothing was read.

| Card | What it shows | Where a click leads |
|---|---|---|
| Sprint | Done items out of the sprint's items | The items, then one item: its state, assignee, acceptance-criteria page and pull requests |
| Pull requests | Open, awaiting review, merged this sprint | All pull requests, then one: branches, review, work items, changed files and the run that checked it |
| Pipelines and tests | Each pipeline's latest run and last success | All runs, then one: stages, tests and the pipeline's definition file |
| Living Wiki | The demo wiki's pages | A page in the Markdown preview |

- **Counted, not scored.** Every number is counted from the list its click opens, by the definition printed
  beside it. Sprint progress is by item, not effort, and leaves removed items out. There is no health,
  security or "on track" score. Risks, Quality & Evidence and Project Graph say "Not available yet".
- **What opens.** A wiki page opens in the Markdown preview. A source or pipeline file opens read-only: a person
  cannot type into it or save it. Nothing opens a web address. Coming back to the demo tab finds the screen you
  left: the panel keeps it while hidden.
- **Never a workspace wiki.** Wiki discovery skips `examples/demo-atlas`, so a clone of the repository does not
  list the demo wiki in the Wiki view or on the Overview.
- **The data** is in the repository's `examples/demo-atlas/`: `project.json`, a six-page Azure DevOps-style wiki
  with an `.order` file, and two small repositories. All of it is invented, and people appear only by role
  ("Developer A"). The extension checks the file whole and refuses it if anything is wrong, such as an unknown
  reference or a path that leads out of the folder. The panel then says why and offers **Retry**.
- **Not in the demo yet:** offline, permission-denied, stale and partial data, which arrive with the real data
  sources (AT-009 to AT-011); a PM mode (AT-012); and jumping from a wiki page to a work item, because VS Code's
  preview does not run an extension's commands from links.

![A work item in the demo, light theme](images/demo-item-light.png)

## How it is built

```text
src/extension.js        the Wiki Viewer; loads the Studio inside a guard
src/studio/*.mts        the Studio: navigation, the Overview and demo panels, the demo data, message protocol
webview/overview/*.tsx  the Overview's React app, bundled by esbuild into dist/webview
webview/demo/*.tsx      the demo panel's React app, bundled the same way
examples/demo-atlas/    the made-up demo project
src/design/*.mts        tokens, contrast, CSS and colour themes
```

- **Isolation.** `src/extension.js` loads `dist/studio.js` inside a guard. If the bundle is missing or fails,
  the Wiki views work as before. The Studio view says it could not load, and Open Overview and Open Demo
  Project show the same warning. The host suite has been run with no bundle: every wiki check still passed.
- **The webviews.**
  - They load only `dist/webview`.
  - Their content security policy allows scripts by a fresh nonce only, and no inline styles.
  - They never receive a file path. Each wiki is an opaque id (`w0`, `w1`…), and each demo page or file one too
    (`g0`, `f6`…), resolved back to a file inside the extension. The demo serves its source files through a
    read-only document provider, and only the files the demo offers.
- **Messages** (`src/studio/protocol.mts`), all version 1:

| From | Type | Payload |
|---|---|---|
| Webview | `overview.ready` | none |
| Webview | `wiki.show` | none |
| Webview | `wiki.open` | `{ wikiId }` |
| Webview | `demo.show` | none |
| Extension | `overview.state` | `{ observedAt, workspace, wikis, sections }` |
| Demo | `demo.ready`, `demo.retry` | none |
| Demo | `demo.open` | `{ target }`, an opaque id the demo offered |
| Extension | `demo.state` | the demo project, every part marked `source: "demo"` |
| Extension | `demo.error` | `{ message }`, why the demo data could not be read |

Both sides parse every message and drop the rest: an unknown type, an extra or missing field, a wrong version, a
malformed id or a message over 64 KB. Neither panel accepts the other's state. No message can run a command, read a file or open an address.

## Checked

- **Unit tests** (`npm test`):
  - the sections and the Overview state, and both directions of the protocol, including the messages it must
    drop;
  - the demo data: it loads, every file it offers exists, 21 kinds of broken file are refused, each number
    equals the length of its list, and an empty project shows zeros;
  - both webviews rendered to HTML with React's server renderer: the demo marked on every card, its error and
    empty states, and no demo wording on the Overview.
- **Host tests** (`npm run test:host`), also run against the packed extension:
  - the Studio views and commands are registered, and Open Overview opens the panel;
  - Open Demo Project opens a tab titled "Project Atlas (demo)";
  - a demo wiki page opens in the preview, every link on every page leads to a page that exists, and the
    contents list works;
  - a demo file cannot be typed into or saved, while the same typing reaches an ordinary editor;
  - the demo opens nothing it did not offer;
  - a copy of the demo wiki in the workspace is not found as a wiki.
- **Looked at** in dark and light: each card, a pull request, a run, the items and an item, with focus moving to
  each new screen's heading.
- **Driven with real clicks** in the packed extension: the Overview's **Open the demo project**; a pull request's
  **Open read-only** and a work item's **Open the page**, each returning to the same demo screen; and, with
  `project.json` broken, the error card and its reason, then **Retry** once the file was repaired.
- **Still to check by hand:**
  - the Overview's **Open** and **Show all pages** buttons;
  - the demo with the keyboard alone;
  - both panels in a high-contrast theme and with a screen reader.
- **Known limit:** the Markdown preview's path bar shows where the extension is installed, which includes the
  home folder's name. That bar is VS Code's own.
