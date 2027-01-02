---
name: "apps-and-websites"
description: "Build and change a Firecloud full-stack app: initialize React/Worker, verify and publish; find browser modules/workers, dependencies, editing, structure, settings, Python and debugging guidance."
---

# Build a Firecloud App

Use this to build a new App or website, or to change one. For a small page this
is all you need; the table at the end says what to read for anything more.

## Build a new App

1. Decide what the person must be able to do. Build only that: a static page needs
   no API, database, AI, sign-in, MCP or events.
2. Follow the brief, including any brand, references and design choices.
3. Call `initialize_app`, without listing or reading `/app`. Give it the App's `title`,
   a one-sentence `description`, an `icon` you draw and a `component` that draws the
   main screen: the App's name, its layout and placeholder content.
4. Call `preview_app` at once. The person is watching and should see their App soon.
   Firecloud tells them it is still being built, so never write that into the App.
5. Build the rest: the real content, then data, server routes and sign-in where the
   request needs them. Load a capability's skill before you add it.
6. Exercise the requested actions and verify the results. Tests should allow
   a different layout unless the person required one.

### What `initialize_app` takes and makes

It creates the build files, the page, `src/App.tsx`, CSS types and a light/dark
theme bootstrap. There is no Worker until you add `src/server.ts`.

- `title`: the App's name, for the browser tab and the App's profile.
- `description`: one short sentence for the profile, on what a person can do with the App.
- `component`: optional, a complete default-export React module for `src/App.tsx`. It may
  import `react`, `react-dom` and `./styles.css`. Without it the page is empty.
- `uiComponents`: borrow any shadcn/ui parts that help. Import each from
  `./ui/<name>`. Scope Tailwind with `<div data-app-ui="">` and use literal classes.
- `designSystem`: optional. Enables `./design` controls. Keep App CSS in `styles`.
  To reuse a system, use `manage_app_design_system` when available. Preview before adoption.
- `styles`: optional CSS, added to the App's own.
- `icon`: an SVG you draw for every new App without being asked. The tool describes its
  shape; `app-icons` covers changing it later.

It also takes `appHandle`, and `workspaceFingerprint` from
`get_app_workspace_state` as `expectedWorkspaceFingerprint`.

If `/app` already has files, it says so and changes nothing: read and edit that work.
Imports, other frameworks and server-only Python do not need it.

## Change an App

Search first, read only the parts you will change, and keep everything else as it
is. Prefer focused replacements to rewriting a file. `references/editing.md` has the
recipes.

## Design for the people using the App

Preserve existing design and workflows outside the requested change. Apply
references to the aspects the person named. Custom UI, individual components
and design systems are all options. Respect a refusal. Use real content and
never invent endorsements or results.

- Adapt navigation and layout to the task and available space. Keep actions
  reachable on phones, tablets, desktops and in narrow panels. Check touch,
  keyboard focus, safe areas and long content. Preserve drafts when resizing.
- Check text contrast in light and dark (4.5:1 for normal text). Provide cues
  beyond colour, label controls, keep focus visible and respect reduced motion.
- Check relevant empty, loading, success and error states. Keep input on failure
  and give people a way to recover.

## Keep the App's Style editable

Where the App uses `src/theme.css`, picking a Style rewrites its light and dark
values. Use the variables for properties that should follow the Style:

| Variable                                                   | For                                                     |
| ---------------------------------------------------------- | ------------------------------------------------------- |
| `--app-background`, `--app-foreground`                     | the page and its text                                   |
| `--app-card`, `--app-shadow`, `--app-corner`               | cards, panels, dialogs                                  |
| `--app-accent`, `--app-on-accent`                          | main buttons, links, what is chosen; and text on it     |
| `--app-muted`, `--app-line`, `--app-field`                 | quiet text, thin lines, the inside of fields            |
| `--app-button-corner`                                      | corners of buttons and fields                           |
| `--app-space`                                              | the usual gap; others with `calc(var(--app-space) * 2)` |
| `--app-font`, `--app-heading-font`, `--app-heading-weight` | lettering                                               |

- **Another shade**: `color-mix(in srgb, var(--app-accent) 15%, var(--app-card))`.
- **Another look**: change the values in `src/theme.css`, for light and for dark. Keep
  their names and the `Style:` line.
- **An older App without `src/theme.css`**, when asked to give it a Style: create the
  file with these variables from its present look, import it before its other CSS, and
  use them in place of the fixed values throughout.

`src/client.tsx` owns `window.__firecloudSetTheme`, which switches light and dark.
There is no theme module or hook to import. For custom fonts, read "Keep text
stable while fonts load" in `references/app-structure.md`.

## Put each thing in its place

| What                                    | Where                                        |
| --------------------------------------- | -------------------------------------------- |
| The page, put together from its parts   | `src/App.tsx`, kept short                    |
| Large components, sections, routes      | own modules, such as in `src/components/`    |
| Data that grows                         | `src/data/`                                  |
| Business logic and calculations         | `src/lib/`                                   |
| Server routes                           | `src/server.ts`, under `/api/`               |
| Images, fonts, audio, other heavy files | `public/`, used by path: `/images/hero.webp` |
| What the App needs from Firecloud       | `firecloud.json`, not Wrangler configuration |

- `/api/*` reaches the Worker first. Everything else is served as files, and browser
  navigation falls back to `public/index.html`, the shell of a client-rendered App.
- Split by responsibility, not by line count. Small cohesive parts may share a file.
- Never put a file's bytes or base64 in code or JSON: Firecloud serves files apart
  from code. `assets-and-media` covers attaching files, uploads and large files.
- A public website, landing page or article needs its words, links and metadata in the
  first HTML, and private pages kept out of search. Read "Public pages, search and link
  previews" in `references/app-structure.md` before you start one.

## Name and describe the App

The call that creates the App saves the title and description you give it in
`firecloud.json`:

```json
{
  "firecloudTemplate": {
    "title": "Trip planner",
    "description": "Compare tours and estimate what your trip costs."
  }
}
```

- Write there yourself only when one is missing, as in an imported project, or when the
  App's purpose changed.
- Keep wording the owner wrote, and never leave placeholders.
- The preview carries both to the App's profile and keeps a name or description someone
  chose there. No other tool or publication is needed.

## Check that it works

1. For interactions or server behavior, load `testing-playwright`. Test what people
   can do and the result they get. Leave layout and DOM structure free to change
   unless explicitly required. Save tests for meaningful behavior in
   `/app/tests` and run them with `run_app_tests`. Check trivial controls in the
   preview. Static pages need only smoke and visual checks.
2. Finish editing tests, then call `preview_app`. It type-checks, builds and opens the
   page, and returns `typecheck`, `smokeTest`, `assetReport` and `assetSummary`.
3. Fix type errors, failed smoke checks and hard Asset findings, then preview again. A
   preview can appear despite type errors, so read `ok`, which needs both checks to
   pass. Keep warnings; they are not failures. `typecheck.error` means the check did
   not run.
4. When you can view images, inspect the affected sizes and themes after visible
   changes. Check phone and computer, light and dark for new Apps, layout or
   design changes and smoke findings. Fix problems you see.
5. Call the App's own server routes before reading their logs. Empty logs prove nothing.

Finished when the preview does what was asked. Say what you checked and what remains
unproved. Publish only when the person asked for it.

Both `preview_app` and `run_app_typecheck`, for a check without a preview, take the
App's `appHandle`. When the preview asks for sign-in, open it as a test person with
`create_app_preview_test_session`, as `testing-playwright` explains. Do not ask
the person for a code.

## Make a video of the App

When the person asks for a film, use `video-production`: `references/app-campaign.md`
for an ad, vertical cut, press kit or revision, `references/app-video.md` for a
presentation or tutorial. Confirm the goal, show the plan and quote the media before
making it. A preview that works never authorizes spending.

## Read more when the task needs it

Read a page with `read_skill` and
`skill://firecloud/platform/apps-and-websites/references/…`. In a filesystem
installation, open that path inside this skill's directory.

| When you need to                                                                        | Read                                   |
| --------------------------------------------------------------------------------------- | -------------------------------------- |
| Lay out the project, add routes, declare resources, load starting data                  | `references/app-structure.md`          |
| Edit several files together, or settle a workspace conflict                             | `references/editing.md`                |
| Read type and Asset results, or publish the exact verified preview                      | `references/build-and-verify.md`       |
| Find out why an App fails, or look up outside documentation                             | `references/debug-and-browse.md`       |
| Add npm packages, or fix bundling, build timeouts and Worker types                      | `references/dependencies.md`           |
| Load a PDF or other library on demand, process a large CSV in a browser worker          | `references/browser-builds.md`         |
| Set feature switches, emails, install, notifications or the public profile              | `references/app-settings.md`           |
| Change a D1 or Durable Object schema that already holds data                            | `references/storage-and-migrations.md` |
| Let other Apps, Flows or assistants use the App: operations, events, inputs, App skills | `references/app-integration.md`        |
| Write a server-only API in Python                                                       | `references/python.md`                 |

| When the App needs                                | Load the skill                                                       |
| ------------------------------------------------- | -------------------------------------------------------------------- |
| Working examples of a similar interaction         | `app-recipes`                                                        |
| Any capability beyond a page                      | `cloudflare-platform-native`, which names the right one              |
| An icon, favicon, install icon or logo            | `app-icons`                                                          |
| Files, uploads and where they are kept            | `assets-and-media`                                                   |
| Sign-in                                           | `cloudflare-platform-managed-service-auth`                           |
| Something that costs credits, and who pays for it | `cloudflare-platform-managed-services`, with the service's own skill |
| An AI assistant, or Apps that make child Apps     | `cloudflare-platform-runtime-agents`                                 |

## App handles

Pass `app.appHandle` from `create_app`, or `appHandle` from `list_apps`, to the App
workspace tools. It names the workspace and may differ from the title, the published
address and the runtime App ID. For `copy_app`, use `sourceAppHandle` for an App you own.
`agentName` is the older name for the same value; if you send both, they must match.
Runtime-agent bindings and profiles keep their own agent names.
