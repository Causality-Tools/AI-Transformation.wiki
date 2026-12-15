The architecture decisions, newest last. Each is in force until a later one replaces it.

## ADR 0001: An extension of official VS Code, growing from the Wiki Viewer

**Status:** accepted, 14 December 2026 (ticket AT-002).

**Context.** AI Transformation is a delivery workbench: a project's living wiki, backlog, repositories and
pipelines together in VS Code. It is for developers and project managers. Microsoft must keep shipping the editor's
security and feature updates, and people's own extensions and habits must keep working. The repository already
ships the Wiki Viewer, which has users; [Baseline](Baseline) records what it contributes.

**Decision.**

1. **No fork.** AI Transformation is an extension of the official VS Code distribution and uses only the
   public extension API. That means contribution points, tree views, webviews, commands, colour and icon themes,
   settings and profiles. It does not patch VS Code's files, inject CSS, call internal commands, or write
   VS Code's own settings stores.
2. **Identity is kept.** The extension stays `causality-tools.wiki-viewer`. Every `wikiViewer.*` id, the
   `extendMarkdownIt` hook and the value Refresh returns stay as they are; new commands and views are named
   `aiTransformation.*`. The display name is "AI Transformation" since 0.4.1; it was "Wiki Viewer". It changes only
   with a migration note in the README. A second extension would need its own decision, so that two copies of the
   Markdown plugin never load.
3. **New code is TypeScript, beside the old.**
   - The three JavaScript files stay as they are.
   - New extension code goes in `src/studio/` and `src/design/`, in TypeScript; webviews go in `webview/`, in
     React.
   - `tsc` only type-checks. esbuild bundles into `dist/`, which is built and not committed.
   - `src/extension.js` loads the Studio bundle inside a guard. If the bundle is missing or fails, the Wiki
     Viewer still works and the error is logged.
4. **Few dependencies, locked.** The only ones are `typescript`, `esbuild`, `react`, `react-dom` and their type
   packages.
   - They are locked in `package-lock.json` and installed with install scripts turned off (`.npmrc`).
   - Webviews load only bundled files, under a strict content security policy with a per-load nonce.
   - Any further dependency needs a stated reason and the product owner's yes.
5. **Tests.**
   - `npm test` runs every unit test, JavaScript and TypeScript, with Node's own test runner, and needs no
     build. Node strips the types itself, so tested logic lives in `.mts` files with erasable syntax only; the
     `.mts` extension makes them ES modules without changing how the JavaScript files load. Webview components
     are `.tsx`, bundled by esbuild.
   - `npm run test:host` runs the extension in the real editor.
   - `npm run check` type-checks.
6. **Nothing private in this public repository.**
   - Fixtures and demo data are made up.
   - No client names, deployment brand, tenant addresses, identities, keys or signing material.
   - The product's own brand is public: the working name "AI Transformation", and the Causality Tools name and mark
     (amended 15 December 2026, ticket AT-021). The Apache-2.0 licence does not cover the name and mark, and the
     README says so. Any other deployment's brand will be configuration, kept elsewhere.
7. **Grow the layout only when needed.** The proposed split into `apps/` and `packages/` waits until a second
   deliverable, such as a launcher, needs it.

**Consequences.**
- Studio features need `npm run build` before they run, and packaging must build first.
- The Wiki Viewer keeps running from source with no build.
- Existing installs update in place under the same id.
- The look reaches only as far as the public API does. The logo VS Code draws in an empty window is part of the
  application and has no setting, so Home fills the window instead.

## ADR 0002: A project is described by one plain file

**Status:** accepted, 15 December 2026 (ticket AT-006).

**Context.** Setting up a workspace and fetching live data both need to know what a project is made of. That
description will be passed between people, so it has to be safe to open when someone else wrote it.

**Decision.**

1. **One JSON file, ending `.ai-project.json`**, with a version number. An unknown field or version is refused, so a
   mistake is never passed over in silence.
2. **It says what, never how.** No command, hook, environment variable or secret has a field. Signing in is each
   person's own.
3. **Two hosts over `https://`**: Azure DevOps in the cloud and GitHub, and only the organisation the file names. SSH and
   Azure DevOps Server wait until someone needs them.
4. **The rules are written once** and serve both VS Code and the extension. No schema library was added: the extension
   reads the few keywords it uses, and the host tests compare it with VS Code's own checker.
5. **Every file has a confidentiality label** from the start, because a field made compulsory later would break files.
   Nothing acts on it yet.
6. **Nothing is included before something uses it.** Role profiles and AI settings wait for their tickets.
7. **Real project files stay out of the public repository**, which ignores them. Only made-up ones are committed.

**Consequences.**
- A good file is well formed and safe to plan from. It does not show that a repository exists or that a person may
  read it.
- A field added later must be optional, or come with a new version number.
- An older extension refuses a file that uses a newer field. A newer version number also gets the advice to update.
