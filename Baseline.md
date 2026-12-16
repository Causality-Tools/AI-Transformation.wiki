The starting point the product builds on (ticket AT-001): the Wiki Viewer extension as it stood when the
repository became AI-Transformation, and what must keep working while it grows.

## Recorded

| What | Value |
|---|---|
| Baseline commit | `caefb8a` (branch `main`), clean working tree |
| Unit tests | `npm test`: 21 of 21 pass on Node 24.22.1 |
| Host tests | `npm run test:host`: 8 of 8 pass in VS Code 1.149.0 on macOS (arm64), added in `747c4e9` |

`npm run test:host` starts the installed VS Code as an Extension Development Host. It uses its own empty
profile and a temporary workspace holding one made-up Azure DevOps wiki and one made-up GitHub wiki. It checks:

- that the extension activates and returns `extendMarkdownIt`;
- that the commands and the Explorer view are registered;
- that both wikis are found;
- that `wikiViewer.roots` is honoured;
- the Markdown preview's real HTML: root-relative links, `%2D` file names, attachments and `[[_TOC_]]` anchors;
- that a page opens in the Markdown preview.

A script cannot click, so three things are still checked by hand: links clicked in the preview, the tree
following the current page, and the tree refreshing after an edit.

## What the extension contributes

| Kind | Contribution |
|---|---|
| Identity | `causality-tools.wiki-viewer`, version 0.1.0, VS Code `^1.90.0`, Apache-2.0 |
| Entry point | `src/extension.js`, using `src/wikiModel.js` (finding wikis, page trees) and `src/markdownIt.js` (the preview plugin) |
| Activation | `workspaceContains:**/.order`, `workspaceContains:**/_Sidebar.md` |
| View | `wikiViewer.pages`, "Wiki", in the Explorer |
| Commands | `wikiViewer.refresh` (returns `[{kind, dir, label}]`), `wikiViewer.revealCurrent`, `wikiViewer.openSource`, `wikiViewer.openPage` (hidden from the palette) |
| Setting | `wikiViewer.roots` |
| Markdown preview | `markdown.markdownItPlugins`, with `extendMarkdownIt` returned from `activate`; style `media/toc.css` |

## What must keep working

- **Identity:** every view, command and setting id above (the extension's own ID changed once, in 0.10.0:
  [ADR 0001](Decisions)), the `extendMarkdownIt` hook and the value Refresh returns.
- **Behaviour:**
  - `_Sidebar.md` and `.order` page order, including missing and unlisted pages;
  - nested pages, README folders and copied wikis without a root `.order`;
  - root-relative links and attachments, `%2D` file names, `[[_TOC_]]`;
  - exclusions and highlighting the current page.
- **Tests:** `npm test` stays a single command with no build.

See [Decisions](Decisions) for how new work is added without breaking these.
