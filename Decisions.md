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

## ADR 0003: Live data is read-only, dated and fetched as the person

**Status:** accepted, 15 December 2026 (tickets AT-022, AT-009 and AT-010); points 3,
4 and 7 extended 16 December 2026 (AT-011, AT-025 and AT-026).

**Context.** The Overview showed only wikis on disk. A project's repositories and backlog are live, belong to an
organisation, and can be out of date, refused or unreachable. Showing them wrongly is worse than not showing them.

**Decision.**

1. **One shape for every source.** A provider gives plain facts or one of six named failures. The card adds where the
   figures came from and when they were read. One card can read from more than one
   place.
2. **Old is shown as old; lost access shows nothing.** After a failed refresh the last reading stays, marked out of date.
   When the person signs out, loses access, or changes project or account, what was read is dropped at once.
3. **The person's own sign-in, held by VS Code.** The extension asks VS Code's Microsoft or GitHub sign-in for access at each
   call. It never asks for a token to be pasted, never stores or logs one, and needs no other tool. Nothing is contacted
   until the person presses **Connect** for that Azure DevOps organisation, or for GitHub. One sign-in serves every card that
   reads from it.
4. **Read-only by construction.** Each reader can call one host and follows no redirect. Azure DevOps' only `POST`s are
   the two it uses to ask for lists. GitHub's are two questions whose text is fixed in the code: only the repository's name
   and a pull request's number are filled in, and a test refuses anything that could change something.
5. **Git through VS Code.** Repositories come from the built-in Git extension's public API. The extension runs no Git,
   fetches nothing and changes nothing.
6. **The webview gets text.** No address, folder, token or HTML reaches it. Items are asked for by number, and only one in
   the list can be opened.
7. **A part that fails is named, and the rest shown.** A repository or pipeline that cannot be read is listed with the reason.
   A figure never quietly leaves something out.

**Consequences.**

- The access asked for is the usual Azure DevOps access, wider than reading. `assumption`: a narrower one would need an
  app registration of our own or a scope not yet tried.
- GitHub's is wider still: `repo`, which can read and change every repository the person can. GitHub's sign-in has no read-only
  choice for private ones. What keeps it to reading is point 4, and the card says so before the person connects. `assumption`:
  an app of our own could ask for reading alone, which each organisation would then have to install.
- An organisation, on either, may have to approve VS Code's sign-in, and the extension cannot do that for it.
- Each reading asks again: nothing is kept on disk, so the Overview cannot show a backlog offline after a restart.

## ADR 0004: Claude Code writes team reports, and the person sends the request

**Status:** accepted, 15 December 2026 (tickets AT-023 and AT-024).

**Context.** A team wants to see who built what and how well. That takes reading the work itself, which a model can do and a
count cannot. It also means rating named people on partial evidence, and giving repositories' content to a model.

**Decision.**

1. **Use the Claude Code the person already has**, through its documented link, `vscode://anthropic.claude-code/open`. No API
   key, package or model call of our own. The link fills in the prompt box and cannot send it, so a person reads every request.
2. **Instructions in a file.** The whole brief is a Markdown file beside the report, so the person can read what was asked, and
   Claude Code can be sent back to it.
3. **Two outputs.** A page for people, opened in the browser and never inside VS Code, and data in a fixed form. The Studio
   shows only the data, checked like any untrusted file and drawn as text.
4. **Rate the work, with evidence.** Ratings without evidence are left out, not guessed. No rating comes from a count.
5. **Private by default.** Reports stay in a folder Git ignores. The Overview shows no names. A `restricted` project is never
   offered to Claude Code.
6. **Unchecked until a person says otherwise**, and not for pay, hiring or performance decisions. Every screen says so.

**Consequences.**

- The model can still be wrong or unfair, and the form cannot catch that. The evidence is there so that a person can check.
- The safeguards are advice and defaults, not enforcement: anyone with the files can use them otherwise.
- The same pattern (a brief, a link, a checked file) can serve other reports later.
