# App structure, routing and browser UI

Read this to lay out the project, add routes, declare what the App needs, load
starting data, or make a public page people can find. For packages and build limits
read `references/dependencies.md`; for a server-only Python API read
`references/python.md`.

## Project layout and entrypoints

Use a full-stack Cloudflare app rooted at `/app`:

```txt
/app/package.json          # dependencies for the generated app
/app/src/server.ts         # Worker/server entry point
/app/src/client.tsx        # browser/client entry point for visible UI
/app/src/App.tsx           # page composition, importing focused components
/app/src/components/...    # React components for visible UI
/app/src/data/...          # authored catalogues, content and other growing data
/app/src/lib/...           # browser/server helpers
/app/tests/...             # saved behavioral tests for meaningful App behavior
/app/public/index.html     # public home page or client shell
/app/public/icon.svg       # the App's icon, named in firecloud.json "icon"
/app/public/images/...     # images, robots.txt, fonts, etc.
```

The initializer accepts one complete `src/App.tsx`. Choosing a design system also
supplies `src/design.tsx` and `src/design.css` with versions in `design-system.json`. After initialization, extract substantial UI sections, routes and
features into focused files. Keep calculations and data transformations separate
from markup when they have their own responsibility. For a tour site, for example,
`components/TourCatalog.tsx`, `components/QuoteCalculator.tsx`, `data/tours.ts`
and `lib/pricing.ts` let each concern change without rewriting the whole page.
Small cohesive components and helpers may stay together; do not create one-line
wrapper files or split by line count. Make related module edits before verification.

### Where browser code and page markup go

- Put the browser code you write in `/app/src/**`, never in `/app/public/**`: no
  `/app/public/*.js`, and no App logic in an inline `<script>`.
- Write what people see as TSX components, rendered from `/app/src/client.tsx`. Do not
  build it from HTML strings, on the server or in the browser: no
  `root.innerHTML = ...`, no function returning markup, no large `Response("<html>")`.
  A string is fine for a tiny answer meant for a machine.
- Keep `/app/public/index.html` of a client-rendered App a minimal shell: metadata,
  linked CSS if used, `<div id="root"></div>` and the one script
  `<script type="module" src="/client.js"></script>`, the bundle of `/app/src/client.tsx`.
- Put global styles in `/app/src/styles.css`, imported by the client, or in
  `/app/public/styles.css`, linked from the shell.
- Leave out the client only when nothing is visible or interactive: an API, a redirect or
  short link, a webhook or callback, RSS, XML or JSON, or a simple status page the person
  asked for.

The initializer writes this client, with the light and dark command added:

```tsx
// /app/src/client.tsx
import { createRoot } from "react-dom/client";
import App from "./App";
import "./theme.css";
import "./styles.css";

createRoot(document.getElementById("root")!).render(<App />);
```

## Public pages, search and link previews

For a public site with known pages, put complete documents in
`public/index.html`, `public/visit.html` (served at `/visit`) and, for a
directory URL, `public/hours/index.html` (served at `/hours/`). Choose one
spelling per page. Set these two asset options together in `firecloud.json`.
Keep existing Worker-first routes, including API, sign-in and agent endpoints.

```json
{
  "assets": {
    "html_handling": "auto-trailing-slash",
    "not_found_handling": "none",
    "run_worker_first": ["/api/*", "/_firecloud/agents/*"]
  }
}
```

Use the site's language, a distinct title and description, a meaningful
heading, real body copy and ordinary links like `<a href="/visit">Visit</a>`.
Link CSS from the head. Mount interactive TSX in a separate element. Keep the
main content readable with scripts disabled. Check the initialized client
still has its mount point on every page that loads it.

For changing public data, reserve the route in `assets.run_worker_first`
and return HTML from the Worker using server-rendered components. Return
404 for missing records and unknown URLs, including from the server fallback.
Keep private areas behind authentication. Send `Cache-Control: private, no-store`
and `X-Robots-Tag: noindex` on account, receipt and other personal HTML.
Never put those pages, access tokens or preview URLs in static files, social
cards or sitemaps. Only include public canonical URLs in a sitemap.

On a published host Firecloud fills missing canonical and social tags. For a
specific cover, include a public `og:image` with alternative text. Use a
stable, token-free canonical for public query-driven resources. Check the
initial HTML and status with both `Accept: text/html` and `Accept: */*`,
then follow links and test a missing URL. Report what was checked in preview
separately from publication. Never publish merely to perform this check.

Keep SPA fallback for client-only routes. A wildcard fetch there may reach
the Worker while an HTML navigation gets the shell. Avoid using that shell
as a public page's only content.

## Server routes and how a request is answered

Write the server as a normal Cloudflare Worker module and put its routes under
`/api/*`. A request is answered in this order:

1. The Worker, for a path listed in `assets.run_worker_first`. `/api/*` is there by default.
2. A file in `/app/public/**` with that exact path.
3. The shell, `public/index.html`, when a browser navigates to a page.
4. The Worker, for anything else.

For another prefix, such as `/rpc/*`, `/webhooks/*` or a framework's own routes, add it to
`assets.run_worker_first` in `/app/firecloud.json`. Do not write code in `server.ts` that
serves static files, unless the person asks for unusual behavior.

```ts
// /app/src/server.ts
export default {
  async fetch(request: Request) {
    const url = new URL(request.url);

    if (url.pathname === "/api/health") {
      return Response.json({ ok: true });
    }

    return new Response("Not found", { status: 404 });
  },
};
```

## Declare what the App needs

Every resource goes in the top-level `bindings` array of `firecloud.json`. A
database names the folder its `.sql` files are in:

```json
{ "bindings": [{ "type": "d1", "name": "DB", "migrations": ["migrations"] }] }
```

Wrangler's own keys (`d1_databases`, `kv_namespaces`, `r2_buckets`) and
`migrationsPath` or `migrations_dir` create nothing: `env.DB` stays undefined.

## Load starting data once

When the App carries data over from a file or spreadsheet, load it in the Worker,
on the first request that needs it. Loading it from the page leaves the App empty
for every other caller.

1. Read a marker that says the load finished. If it is there, stop.
2. Write all the rows with one awaited `env.DB.batch([...])`. Awaiting statements
   one by one can be cut off halfway; statements not awaited can be lost.
3. Write the marker in the same batch, last.

Decide from the marker, never from whether a table has rows: a load that was cut
off also leaves rows.

## Keep text stable while fonts load

For a custom text face use a licensed local WOFF2 in `public/`. In the CSS imported
by the client, declare `@font-face` with a URL like `/fonts/reading.woff2`. Name it
first in the text stack with a close system fallback. Use `font-display: optional`
so a slow download cannot change text someone has started reading. The builder
also applies this default to matching local and direct HTTPS text faces in
compiled CSS. If the owner wants to keep a hosted stylesheet, use the provider's
optional display setting where available. Firecloud can't change the provider's
CSS or a custom loader. Check a delayed response before relying on either.

Keep first-view assets small. Load other scripts, weights and display faces
where needed. Check a
cold visit on a phone, including a slow or failed download. Keep text readable
and buttons in place. Never hide the page while waiting for fonts.

## What the browser side must do

- **Light and dark**: support both. Keep the global
  command `window.__firecloudSetTheme("light" | "dark")` working, so that a test can switch
  without knowing the App's screens. The initializer puts it in `src/client.tsx`; there is
  no theme module or hook to import. If the App has a toggle, both must change the
  same state, commonly `data-theme` on `<html>`, plus `color-scheme`. Save the choice only if the
  App means to remember it.
- **Questions and messages**: build forms, dialogs, confirmations and toasts in the App.
  Never use `prompt()`, `alert()`, `confirm()` or `onbeforeunload`, which block the page.
- **WebSockets**: previews and published Apps use HTTPS, so sockets must be encrypted. For
  an SDK client that also runs on an installed HTTP runtime, use
  `protocol: window.location.protocol === "http:" ? "ws" : "wss"`. It follows the page's
  protocol even on IPv6 loopback. Hard-coded insecure addresses and other ways of switching
  the protocol are refused.
- **Browser storage**: only for interface state that may be lost.

## Where to go next

| For                                                | Read                                                                      |
| -------------------------------------------------- | ------------------------------------------------------------------------- |
| Saved or shared data, and changes to its schema    | `cloudflare-platform-data-storage`                                        |
| Sign-in, sessions and logout                       | `cloudflare-platform-managed-service-auth`, before building their screens |
| Paid services, and what to do when credits run out | `cloudflare-platform-managed-services`, with the service's own skill      |
| Files, uploads and their storage                   | `assets-and-media`                                                        |
| Feature switches, title and description            | `references/app-settings.md`                                              |
| Optional browser bundles and workers               | `references/browser-builds.md`                                            |
