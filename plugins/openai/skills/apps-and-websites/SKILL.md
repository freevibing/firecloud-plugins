---
name: "apps-and-websites"
description: "Build and change a Firecloud full-stack app: initialize React/Worker, verify and publish; find browser modules/workers, dependencies, editing, structure, settings, Python and debugging guidance."
---

# Build a Firecloud App

This foundation is already loaded in an App chat and is enough for a small page.
Read specialized guidance only when the task needs it.

## Phone first

The person sees the preview at a phone's size (390 × 844) before anything else,
and many people open Apps on a phone. Design every screen for a phone first, then
let it grow for tablet and computer, with no exceptions: dashboards, tables,
editors and games get a phone layout too. One column; controls a thumb can hit
(44px or more); navigation within thumb reach; tables that become cards or scroll
inside their own box; no sideways page scroll; safe areas respected.

## Show a first look early

The person watches the preview and expects to see their App soon. For a new App,
as soon as its purpose is clear and before data, APIs, sign-in or tests, call
`initialize_app` with a `component` that draws the main screen (the App's name,
its layout and placeholder content), then call `preview_app`. Firecloud tells the
person the App is still being built while you work, so never write such a note
into the App. Then build the rest and preview again.

## Start or change the App

For a new React/Worker App, call `initialize_app` first, without listing or
reading `/app`. It creates build files, the page, an empty `src/App.tsx`, CSS types and a
light/dark theme bootstrap; no Worker until you add `src/server.ts`. Supply `title` for the browser title;
optional `component` is a complete default-export React module for `src/App.tsx`
importing only `react`, `react-dom` or `./styles.css` (no other module exists yet).
Optional `styles` appends CSS; omitting `component` gives an empty page. Use the
structured input, not an `execute` script. External Platform MCP also takes
`appHandle` and `expectedWorkspaceFingerprint` from `get_app_workspace_state`.

The initializer reports a nonempty `/app` without changing it; read and edit that
work. It is optional for existing imports, other frameworks and server-only
Python. Search before editing, preserve unrelated work and prefer focused
replacements; use `references/editing.md` for detailed tool/helper recipes.

The single `src/App.tsx` from initialization is a starting point. Before finishing,
keep it focused on composing the page: put substantial components, sections and
routes in their own modules, and separate growing data and business logic into
`src/data` and `src/lib`. Small cohesive components or helpers may share a file;
split by responsibility, not an arbitrary line count. See `references/app-structure.md`.
For a public website, landing page or shareable article, first read the
public pages section of `references/app-structure.md`. Serve the page's words,
links and metadata in the initial HTML. Keep private and transactional URLs
out of search and previews. For a client-rendered App, `public/index.html` is the shell. `src/client.tsx` owns
`window.__firecloudSetTheme`; there is no theme module or hook to import. Keep
both themes readable, phone first.

### The App's Style

`src/theme.css` holds the App's Style: a few variables, with light and dark
values. The person changes the look of the whole App by picking another Style,
which rewrites those values, so take every colour, font, corner, shadow and gap
from them, in every file and in inline styles too:

| Variable                                                   | For                                                     |
| ---------------------------------------------------------- | ------------------------------------------------------- |
| `--app-background`, `--app-foreground`                     | the page and its text                                   |
| `--app-card`, `--app-shadow`, `--app-corner`               | cards, panels, dialogs                                  |
| `--app-accent`, `--app-on-accent`                          | main buttons, links, what is chosen; and text on it     |
| `--app-muted`, `--app-line`, `--app-field`                 | quiet text, thin lines, the inside of fields            |
| `--app-button-corner`                                      | corners of buttons and fields                           |
| `--app-space`                                              | the usual gap; others with `calc(var(--app-space) * 2)` |
| `--app-font`, `--app-heading-font`, `--app-heading-weight` | lettering                                               |

Make another shade with `color-mix(in srgb, var(--app-accent) 15%, var(--app-card))`.
Write a fixed colour only where its meaning is fixed, such as an error or a chart.
Asked for another look, change the values in `src/theme.css`, for light and for
dark, and keep their names and the `Style:` line. Fit the first values to the App.

An older App has no `src/theme.css`. When asked to give it a Style, create the
file with these variables from its present look, import it before its other CSS,
and use them in place of the fixed values throughout.

`firecloud.json` declares intent, not Wrangler configuration. The platform serves
static assets and SPA fallback; `/api/*` defaults to Worker-first. A static page
needs no API, database, AI, sign-in, MCP or events. Before adding a capability,
load its skill from the already-loaded `cloudflare-platform-native` router.
Stateful/actionable Apps use `references/app-integration.md`; that reference also
scaffolds private skill packages shared by selected assistants and MCP consumers.
Managed assistants and child-App creators use `cloudflare-platform-runtime-agents`.

Once the App's purpose is clear, write and maintain `firecloudTemplate.title` and
`firecloudTemplate.description` in `firecloud.json` before the final preview.
Describe what the person can actually do in one short, specific sentence; preserve
owner-written wording and never use starter placeholders. For example:

```json
{
  "firecloudTemplate": {
    "title": "Trip planner",
    "description": "Explore La Guajira tours, compare itineraries and estimate your trip cost."
  }
}
```

Preview syncs default or manifest-managed profile fields for template sharing,
preserving custom names and descriptions. No separate profile tool or publication
is needed. See `references/app-settings.md` for details.

Keep images, fonts, audio and other heavy static content as files under
`/app/public`, referenced by paths such as `/images/hero.webp`. Never embed
their bytes or base64 in Worker code, browser code or JSON. The platform serves
deployment assets separately from executable modules; the same relative paths
and files travel with an App installed on celld. Follow `assets-and-media` for
binary attachment, runtime uploads and large hosted files.

## Verify the requested behavior

After the complete change, call `preview_app({ path: "/app" })`. It type-checks,
builds and runs generic browser smoke, returning `typecheck` (`ok`,
`diagnosticCount`, `diagnostics`), `smokeTest` (findings, console/page errors,
screenshots) and `assetReport`/`assetSummary`. Its `ok` needs both checks to pass;
type errors can still leave a visible preview. Fix diagnostics and hard Asset
findings, then preview again. Preserve warnings without treating them as failures;
`typecheck.error` is an unverified check. Inspect screenshots for visible changes,
the phone ones first.

For a check without preview, use `check_typescript({ root: "/app" })` (external
Platform MCP: `run_app_typecheck`). Inside App-chat `execute`, host calls use
`tools.*`, not MCP names or shell commands.

A static page needs no duplicate heading-only suite; trivial presentation controls
can use preview actions with outcome assertions. For meaningful behavior such as
filtering, calculations, forms, saved data, APIs, AI, auth or realtime, load
`testing-playwright`, save focused tests under `/app/tests` and run them with
`run_app_tests`. Include reload/second-browser behavior where relevant. Inline
checks help during development but do not replace these reusable regressions.
Finish test edits before the final preview: the deployment guard compares the
whole workspace.
Reuse passing checks while inputs are unchanged. Exercise server routes before
reading their logs; empty logs prove nothing. Finish with the usable result,
checks actually passed and material limitations. Publish only when authorized.

## A video of the App is offered by the page

Once an App's build passes its checks, the page offers a short film of it beside
your reply. Do not offer one yourself and do not mention it in your closing
message. When the person asks for one, by pressing that offer or in their own
words, use `video-production`. For an ad, vertical cut, press kit or revision,
read `references/app-campaign.md`. For a standard presentation or tutorial,
read `references/app-video.md`. Confirm the goal, show the plan and quote
the media before making it. Preview success never authorizes spending.

## Read details only when needed

Use `read_skill_resource({ name: "apps-and-websites", path: "references/…" })`.
In a filesystem installation, open that path inside this skill's directory.

- `references/browser-builds.md`: lazy-load a PDF/library module, process a large
  CSV in a browser worker, or configure a library worker and preview revision URL.
- `references/dependencies.md`: add npm imports, resolve bundling/build timeouts,
  or configure TypeScript/Worker types.
- `references/app-structure.md`: project layout, entrypoints, API/framework
  routing, React and browser UI conventions.
- `references/editing.md`: coordinated source edits, Code Mode/state helpers,
  external MCP writes and workspace conflicts.
- `references/build-and-verify.md`: type/Asset results, verification sequence,
  screenshots and publishing the exact verified preview.
- `references/app-settings.md`: feature switches, public profile and template
  metadata; routes to sign-in and paid-service contracts.
- `references/python.md`: explicitly server-only Python APIs and dependencies.
- `references/debug-and-browse.md`: investigate a broken App in isolation,
  inspect browser/runtime evidence, or look up external library/API documentation.
- `references/storage-and-migrations.md`: reversible D1/DO schema changes and
  the migration verification gate (shared with Data Storage).
- `references/app-integration.md`: expose App MCP operations, events and inputs,
  or connect to another App.

The App's icon, favicon and install icons, or a logo → `app-icons`.
Assets/uploads and their storage lifecycle → `assets-and-media`. Sign-in →
`cloudflare-platform-managed-service-auth`. Paid services and who pays →
`cloudflare-platform-managed-services`, then its selected service/recovery skill.

## Platform MCP App handles

Carry `app.appHandle` from `create_app` (or `appHandle` from `list_apps`) into
App workspace tools. This is the existing workspace handle, which may differ
from the title, published address and runtime App ID. `agentName` remains a
compatibility alias in App inputs and responses. Both inputs must match if
supplied together. For `copy_app`, use `sourceAppHandle` for an owned source.
Actual runtime-agent bindings and profiles keep their agent names.
