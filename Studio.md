The Studio is AI Transformation's own part of the VS Code window (ticket AT-004). It sits beside the native
editor, Source Control, Search and terminal, which stay as they are.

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
  - a card for each planned section, saying that no data source is connected.

See [Design System](Design-System) for screenshots.

## How it is built

```text
src/extension.js        the Wiki Viewer; loads the Studio inside a guard
src/studio/*.mts        the Studio: navigation, Overview panel, message protocol
webview/overview/*.tsx  the Overview's React app, bundled by esbuild into dist/webview
src/design/*.mts        tokens, contrast, CSS and colour themes
```

- **Isolation.** `src/extension.js` loads `dist/studio.js` inside a guard. If the bundle is missing or fails,
  the Wiki views work as before. The Studio view says it could not load, and Open Overview shows the same
  warning. The host suite has been run with no bundle: every wiki check still passed.
- **The webview.**
  - It loads only `dist/webview`.
  - Its content security policy allows scripts by a fresh nonce only, and no inline styles.
  - It never receives a file path. Each wiki is an opaque id (`w0`, `w1`…), resolved back to a folder inside
    the extension.
- **Messages** (`src/studio/protocol.mts`), all version 1:

| From | Type | Payload |
|---|---|---|
| Webview | `overview.ready` | none |
| Webview | `wiki.show` | none |
| Webview | `wiki.open` | `{ wikiId }` |
| Extension | `overview.state` | `{ observedAt, workspace, wikis, sections }` |

Both sides parse every message and drop the rest: an unknown type, an extra or missing field, a wrong version, a
malformed id or a message over 64 KB. No message can run a command, read a file or open an address.

## Checked

- **Unit tests** (`npm test`): the sections and the Overview state, and both directions of the protocol,
  including 16 messages it must drop.
- **Host tests** (`npm run test:host`): the Studio views and the command are registered, and Open Overview opens
  the panel.
- **Still to check by hand:**
  - the Overview's **Open** and **Show all pages** buttons;
  - the Overview in a high-contrast theme;
  - keyboard use with a screen reader.
