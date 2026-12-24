# App structure, routing and browser UI

Read this when changing entrypoints, framework/API routing, or browser UI
conventions. For package imports/build limits use `references/dependencies.md`;
for an explicitly server-only Python API use `references/python.md`.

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

The initializer accepts one complete `src/App.tsx` because no other local module
exists yet. After initialization, extract substantial UI sections, routes and
features into focused files. Keep calculations and data transformations separate
from markup when they have their own responsibility. For a tour site, for example,
`components/TourCatalog.tsx`, `components/QuoteCalculator.tsx`, `data/tours.ts`
and `lib/pricing.ts` let each concern change without rewriting the whole page.
Small cohesive components and helpers may stay together; do not create one-line
wrapper files or split by line count. Make related module edits before verification.

The preview build pipeline uses `createApp` from `@cloudflare/worker-bundler`.
It bundles the server Worker and client entry, sends `assets.run_worker_first`
routes to the Worker before asset resolution, serves remaining
`/app/public/**` static assets, and then falls through to the server Worker.

- Put authored browser code in `/app/src/**`, not `/app/public/**`.
- Do not create `/app/public/*.js`, inline `<script>` app logic, or standalone
  JavaScript files in `public`. The only script in `public/index.html` should
  normally be `<script type="module" src="/client.js"></script>`, which points
  to the generated bundle from `/app/src/client.tsx`.
- For interactive UI, create `/app/src/client.tsx` and render
  real JSX/TSX components. Use `.tsx` for UI components.
- Do not build user-facing UI as HTML strings/template literals in `.ts` files
  (`root.innerHTML = ...`, `renderApp()` returning HTML markup, large
  `Response("<html>")`, etc.). String-built HTML is allowed only for tiny
  machine/status responses that are explicitly not the app UI.
- For a client-rendered App keep `/app/public/index.html` as a minimal shell with metadata, linked CSS if used,
  `<div id="root"></div>`, and the `/client.js` module script.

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

## Server routes and asset fallback

Write the server as a normal Cloudflare Worker module. Keep API routes on the
server and static/browser code in client files. Use `/api/*` for backend/fetch
endpoints by default because the generated manifest routes `/api/*` to the
Worker before SPA asset fallback. If you intentionally use another backend route
prefix such as `/rpc/*`, `/webhooks/*`, or full-stack framework routes, add it to
`assets.run_worker_first` in `/app/firecloud.json`.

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

Do not hand-roll static asset serving in `server.ts` unless the user explicitly
asks for unusual behavior. Preview and publication send configured
`assets.run_worker_first` paths to the Worker before exact static assets, serve
remaining exact assets, serve SPA fallbacks for browser navigations, and finally
fall through to the Worker for non-navigation requests.

## React client and HTML shell

For client-rendered Apps, create a TSX client entry by default. Do not
build interactive or visual UIs by concatenating HTML strings anywhere (`server.ts`,
`client.ts`, `app.ts`, helpers, or public JS). Put the UI in small React
components and keep server code focused on API/routes.

```tsx
// /app/src/client.tsx
import { createRoot } from "react-dom/client";
import { App } from "./components/App";
import "./theme.css";
import "./styles.css";

createRoot(document.getElementById("root")!).render(<App />);
```

```tsx
// /app/src/components/App.tsx
export function App() {
  return <main>Hello</main>;
}
```

```html
<!-- /app/public/index.html -->
<div id="root"></div>
<script type="module" src="/client.js"></script>
```

Global styles may live in `/app/src/styles.css` imported by the TSX client or in
`/app/public/styles.css` linked from `/app/public/index.html`. Do not put browser
application JavaScript in `public`; public is for the HTML shell and static
assets.

Server-only apps are allowed only when the app is clearly API-only,
redirect/shortlink-only, webhook/callback-only, a machine endpoint such as
RSS/XML/JSON, or an explicitly requested simple server-rendered/status page. If
there is visible/interactable UI, create `/app/src/client.tsx` and JSX/TSX
components.

## Browser conventions

- Every user-facing app must support both light and dark mode. Add an obvious in-app toggle when appropriate, and always expose a test-friendly global command so Browser Rendering / Playwright can switch modes without knowing the app's UI: `window.__firecloudSetTheme("light" | "dark")`. The command should update the same theme state/classes/data attributes that the real UI uses. A common pattern is to put `data-theme="light|dark"` on `<html>`, update `color-scheme`, and persist the choice only if the app intentionally remembers user preferences.
- Do not use native blocking browser dialogs such as `prompt()`, `alert()`,
  `confirm()`, `onbeforeunload`, or prompt-style router helpers. Build in-app
  forms, modal components, confirmation panels, and toasts instead.
- Firecloud previews and published Apps use HTTPS, so their chat must use
  encrypted WebSockets. For an SDK client that also runs on an installed HTTP
  runtime, use `protocol: window.location.protocol === "http:" ? "ws" : "wss"`.
  This follows the page's protocol even on IPv6 loopback and keeps HTTPS chat
  encrypted. Hard-coded insecure URLs and other protocol switches are refused.

Use browser storage only for intentionally disposable UI state. Load
`cloudflare-platform-data-storage` for saved/shared data and its migration
references when schemas change. For sign-in, sessions and logout load
`cloudflare-platform-managed-service-auth` before implementing the UI. Paid
services and their recovery follow `cloudflare-platform-managed-services` and
its selected service skill.

The initializer places `window.__firecloudSetTheme` in `src/client.tsx`; there
is no theme module or hook to import. Keep it connected to the UI's theme state.
For feature switches, public profile and template metadata, read
`references/app-settings.md`. Assets and upload/storage lifecycles belong to
`assets-and-media`; optional browser bundles/workers to `references/browser-builds.md`.
