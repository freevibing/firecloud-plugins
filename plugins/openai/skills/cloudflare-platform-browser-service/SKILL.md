---
name: "cloudflare-platform-browser-service"
description: "Generated-app browser_service contract for bounded rendering, screenshots, PDFs, scraping, and accessibility output."
---

# Managed Browser Service

Use this for public-page rendering and declared Browser Quick Actions. Load `cloudflare-platform-managed-service-auth`; every facade call takes the incoming server `Request` as its final argument.

## Binding

```json
{
  "type": "browser_service",
  "name": "BROWSER",
  "actions": ["markdown", "screenshot", "links"],
  "maxBrowserMs": 30000,
  "maxOutputBytes": 524288
}
```

## Contract

Use `browser_service`, not raw `browser_rendering`, for new apps. Declare only
the Quick Actions needed. The facade exposes `run`, `content`, `markdown`,
`screenshot`, `pdf`, `links`, `scrape`, `snapshot`, and
`accessibilityTree`; policy rejects undeclared actions.

```ts
const page = await env.BROWSER.markdown(
  { url: "https://example.com", waitUntil: "networkidle2" },
  request,
);
const shot = await env.BROWSER.screenshot(
  { url: "https://example.com", screenshotOptions: { fullPage: true } },
  request,
);

// Firecloud owns the operation envelope. Cloudflare's action result stays
// nested so provider status and metadata are preserved without ambiguity.
const markdown =
  typeof page.result?.result === "string" ? page.result.result : "";
const title =
  typeof page.result?.meta?.title === "string" ? page.result.meta.title : "";
if (!page.operationId || !page.traceId || (!markdown && !title)) {
  throw new Error("Browser markdown did not return a usable result.");
}
```

Each `browser_service` binding is a paid use, at 0.4 credits per minute of browser time.
Firecloud holds the cost of `maxBrowserMs` before the browser starts and then
charges only the time the run took, so set `maxBrowserMs` to what the page
needs. A run that never opened a browser costs nothing. With an empty balance no
browser starts. A refused or failed call throws an `Error` with a numeric
`status` and a string `code`: pass both on to the page, show the App's sign-in
for `401` `runtime_actor_required`, the credits link for `402`
`insufficient_runtime_credits`, and the plain message for any other `402`.

Only public HTTPS navigation is accepted. Firecloud withholds raw CDP,
cookies, HTTP credentials, arbitrary request headers, injected scripts, and
unbounded results. Text/JSON is size-bounded. Screenshot/PDF output is returned
as a bounded artifact (`contentBase64`, `contentType`, `byteSize`) that can be
saved to an Image Library if it must become durable. Every run records
invocations, browser milliseconds, result size, operation ID, and trace ID.
Successful calls return `{ action, browserMs, operationId, traceId, result }`.
Do not synthesize operation or trace IDs, and do not mark an action successful
when its action-specific output is empty.
