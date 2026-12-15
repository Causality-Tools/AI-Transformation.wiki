The Studio is AI Transformation's own part of the VS Code window (tickets AT-004, AT-005 and AT-021). It sits beside the
native editor, Source Control, Search and terminal, which stay as they are.

## The look, Home and setup

![Home before setup, dark theme](images/home-dark.png)

**By default**, installing the extension changes how VS Code looks, through the manifest's `configurationDefaults`.
Any setting of the person's own beats them:

- the AI Transformation Dark colour theme;
- the project's name, then "Causality Tools", in the title bar;
- no VS Code start page, so Home can take its place.

**Home** shows the Causality Tools mark and the ways in: the Overview, the demo project, up to four wikis and, in a
window with no folder, **Open a folder**. VS Code has no setting for the logo it draws in an empty window, so Home
fills the window instead:

- It opens by itself when no other tab is open, without taking the focus, and closes when something else opens.
- If the person closes it, it stays closed until they next open a file or restart.
- Opened with **AI Transformation: Open Home**, it stays until it is closed.
- `aiTransformation.home.openAutomatically` turns the automatic opening off.

**Complete Setup** does in one click what a default must not do: it makes VS Code follow the computer's light or dark
setting, in our colours. It also replaces a theme, title or start page the person had set. As a default, following
light or dark would draw our theme over one they had chosen; that was seen in VS Code 1.150.

- **Where:** a card on Home, the top row of the Studio view until it is done, the Command Palette, and one
  notification, shown once ever and only if Home is not showing.
- **What it says first:** each change in words, naming the theme it replaces.
- **What it writes:** only settings that are not already right. On untouched settings that is one,
  `window.autoDetectColorScheme`.
- **High contrast:** the colours are left alone.
- **Light or dark afterwards:** the Overview has **Light**, **Dark** and **Match computer** at the top right, with the
  one in use marked. **AI Transformation: Switch Between Light and Dark** does the same from the Command Palette. Both
  say so when the folder's own settings win. The switch is hidden under a high-contrast theme. Someone who picked light
  or dark before setup is not offered the computer's choice instead.
- **Undo Setup** puts the earlier values back exactly, and takes back a choice made with the switch too. Any other
  setting changed since is left alone. The earlier values are kept before the first write. If VS Code cannot save a
  setting, setup puts back what it wrote and says why.

![Home after setup, light theme](images/home-light.png)

## What it has today

- **An activity bar entry, "AI Transformation"**, opening a side bar with two views:
  - **Studio** lists the sections. Overview and Living Wiki work. Backlog, Repositories, Pipelines, Quality &
    Evidence and Project Graph are greyed out and marked "Not available yet" until each has a data source.
  - **Living Wiki** is the Wiki Viewer's page tree, shared with the Explorer's Wiki view: the same pages in the
    same order. The current page is highlighted in whichever view is showing.
- **The Overview** (command **AI Transformation: Open Overview**) is a dashboard in the editor area. It shows only
  what the extension has read:
  - the wikis in the workspace and their page counts, each with a button that opens its first page;
  - the switch between light, dark and matching the computer;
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
src/studio/*.mts        the Studio: navigation, Home, setup, the Overview and demo panels, the demo data, message protocol
webview/                React apps for Home, the Overview and the demo, a folder each, bundled into dist/webview
examples/demo-atlas/    the made-up demo project
src/design/*.mts        tokens, contrast, CSS, colour themes and the mark
```

- **Isolation.** `src/extension.js` loads `dist/studio.js` inside a guard. If the bundle is missing or fails,
  the Wiki views work as before. The Studio view says it could not load, and every Studio command shows
  the same warning. The host suite has been run with no bundle: every wiki check still passed.
- **When it starts.** With every window (`onStartupFinished`), so that Home can open. It looks for wikis once in
  each window.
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
| Webview | `look.pick` | `{ look }`: `light`, `dark` or `auto` |
| Extension | `overview.state` | `{ observedAt, workspace, wikis, sections, look }` |
| Demo | `demo.ready`, `demo.retry` | none |
| Demo | `demo.open` | `{ target }`, an opaque id the demo offered |
| Extension | `demo.state` | the demo project, every part marked `source: "demo"` |
| Extension | `demo.error` | `{ message }`, why the demo data could not be read |
| Home | `home.ready`, `overview.show`, `demo.show`, `wiki.show`, `folder.open` | none |
| Home | `setup.complete`, `setup.undo` | none; what they change is fixed in `setup.mts` |
| Home | `wiki.open` | `{ wikiId }` |
| Extension | `home.state` | `{ workspace, wikis, setup }` |

Both sides parse every message and drop the rest: an unknown type, an extra or missing field, a wrong version, a
malformed id or a message over 64 KB. No panel accepts another's state. No message can name a command, a file, a setting or an address.

## Checked

- **Unit tests** (`npm test`):
  - the sections and the Overview state, and both directions of the protocol, including the messages it must
    drop;
  - the demo data: it loads, every file it offers exists, 21 kinds of broken file are refused, each number
    equals the length of its list, and an empty project shows zeros;
  - setup and undo on made-up settings: untouched, the person's own, high contrast, changed since, and run twice;
  - the light and dark switch: each look from any other, and Undo Setup after any run of picks;
  - the webviews rendered to HTML with React's server renderer: Home before, after and on a failed setup; the demo
    marked on every card, its error and empty states, and no demo wording on the Overview.
- **Host tests** (`npm run test:host`), also run against the packed extension:
  - Home opens in an empty window, makes way for a page, returns, and stays closed once closed by hand;
  - the look is there by default, and Complete Setup and Undo Setup change only the settings they should;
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
- **Installed in spare profiles and used with real clicks**, because VS Code always draws the theme of an extension
  under development, whatever the settings say:
  - on a Mac set to Light: our Dark at first, Light after Complete Setup, Dark again after Undo;
  - with Monokai chosen: Monokai stays until setup, the notification names it, and Undo brings it back;
  - a settings file VS Code cannot write, a window with no folder, and a high-contrast theme;
  - the update from 0.3.1, and a restart with Home as the only tab;
  - each choice on the Overview's light and dark switch, quick clicks, and the choice kept after a restart.
- **Still to check by hand:**
  - the Overview's **Open** and **Show all pages** buttons;
  - the demo with the keyboard alone;
  - the Overview and the demo in a high-contrast theme;
  - Home by keyboard alone, its **Open a folder** button, and setup on a Mac set to Dark;
  - every panel with a screen reader.
- **Known limits:**
  - The Markdown preview's path bar shows where the extension is installed, which includes the home folder's name.
    That bar is VS Code's own.
  - In a folder the person has not trusted, VS Code turns the extension off, so the look and Home are gone there.
  - What setup wrote is in the person's own settings, so it outlives the extension. Run Undo Setup before
    uninstalling.
