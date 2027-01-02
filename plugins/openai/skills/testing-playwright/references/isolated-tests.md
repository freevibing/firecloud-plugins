# Isolated Playwright runner

For a quick development or diagnostic check, pass a JavaScript body in `run_app_tests({ code })`;
no imports, `test(...)`, saved file or dependency edits are needed. `page` is
already open at `/` in the isolated App, with `expect`, `context`, `browser`,
`baseURL` and `request` available. Code checks use the same isolation, fixtures,
assertions, diagnostics and cleanup as saved suites. They do not change the
workspace fingerprint or require a new user preview. Omit `pattern` with `code`.
For meaningful App behavior, retain the regression in a saved suite and run it
before finishing; inline checks supplement that coverage.

## Sign in through platform test auth

A test run uses fresh runtime data and browser sessions, separate from the
user's live preview. It injects short-lived values into
`process.env.FIRECLOUD_TEST_AUTH_CONTEXT`,
`process.env.FIRECLOUD_TEST_AUTH_SIGNATURE`, and
`process.env.FIRECLOUD_TEST_AUTH_EMAIL` (for example
`testinboxagent+<run-id>@tests.fire.cloud`). Use the platform auth contract to post
them to `/_firecloud/auth/test-session` for magic-link-gated Apps; do not ask the
user to retrieve a code for automated checks.

## Capture real App scenes for a video

For a presentation or instructional video, use `capture_app_scenes` instead of
adding transport routes or screenshot files to the App. It runs authored browser
actions against the exact `expectedWorkspaceFingerprint` in an isolated App with
the same demonstration sign-in helpers described above. Supply `appHandle`, a
stable `idempotencyKey`, `code`, and optionally `viewport` and `timeoutMs`.

```js
await page.getByRole("button", { name: "Library" }).click();
await expect(page.getByRole("heading", { name: "Your music" })).toBeVisible();
await captureScene("library", {
  durationSeconds: 4,
  caption: "Choose a song from your library",
});
await page.getByRole("button", { name: "Play Demo Song" }).click();
await expect(page.getByRole("button", { name: "Pause" })).toBeVisible();
await captureScene("playing", { durationSeconds: 5 });
```

Use routes, labels and data from the actual App. Populate demonstration data
through its real UI or APIs and use approved existing media where possible.
Honor test-allowance refusals and price any new paid generation before doing it.
Do not replace the DOM with a visual imitation or capture another website.

Read the returned operation with `get_app_operation`. Its result contains
`captures`: named JPEG handles (`url`, `resultId`), requested screen time, optional
caption, viewport, capture time, route and the source/session provenance. These
are still frames of real states; their timing describes the intended film, not
elapsed screen recording. Compose their motion, transitions, captions and audio
with `render_video` when available, following `cloudflare-platform-media-service`.

Capture at most 32 unique named scenes, each at most 1 MiB and 8 MiB combined.
The viewport is bounded to 1920 pixels per side. The platform stores images
privately before browser/test cleanup, under the owning App. Retain the operation
ID and returned handles in the film plan. Reuse successful captures when revising
narration or rendering; do not recreate paid demonstration data for a downstream
retry. A later failed action can leave useful completed captures in the result;
inspect its failed test and cleanup receipt before deciding what needs another
intentional capture. Repeat the same key after a disconnect to recover the original
operation. An interrupted/uncertain operation is not permission to rerun paid work.

## Apps that draw with WebGL or WebGPU

Previews, smoke checks, `run_app_tests`, `capture_app_scenes` and
`record_app_video` choose a browser for 3D scenes, maps, product viewers and design
tools on their own:

- WebGL: the lab browser, without a graphics card, at about 1 to 6 pictures a second.
- WebGPU: a computer with a graphics card, at the speed a person sees.

Set `webgl` to `"always"` when the App asks for WebGL only after an action, or to
`"never"` to see what people without 3D drawing see. Set it to `"card"` to judge
speed or to play for a while. Runs with the card are limited and last at most about
four minutes, so find ordinary faults in the other browsers first.

- Read `webgl` in the result first. `session` names the browser: `card`, `lab` or
  `standard`. `drawn: false` means that nobody saw the 3D view: say so, and do not
  change the App for it.
- To see the 3D view, open the screenshots of a preview or capture scenes.
- A canvas that stays empty fails a smoke check and is a warning in a test.
- Give `run_app_tests` a `timeoutMs` of 240000 or more, and scenes and recordings
  180000, which is their limit. In the lab browser judge looks and behavior, never
  speed.
- `await advance(3000)` moves the App's own clock by three seconds and draws only
  the last picture. The clock then stands still until the next `advance`;
  `await page.clock.resume()` lets it run again. Use it to reach a later moment
  of play or the end of a camera flight.
- `advance(ms, { draw: "all" })` draws every picture, for effects that a shader
  computes from the picture before. It takes seconds for each 100 ms.
- Tests in the lab browser draw at half the pixels with the same layout. `captureScene` and
  `recordScene` draw at full size. A recording from the lab browser shows that
  an action works, not how smoothly it moves.

In `capture_app_scenes`:

```js
await page.getByRole("button", { name: "Start" }).click();
await advance(2000);
await expect(page.getByRole("status")).toHaveText("Wave 1");
await captureScene("first-wave");
```

With `webgl: "card"`, play with the real keys and mouse and measure meanwhile:

```js
await page.getByRole("button", { name: "Start" }).click();
await page.keyboard.down("KeyW");
const speed = await measureFrames(5000);
await page.keyboard.up("KeyW");
return speed; // { framesPerSecond, slowestMs, graphicsCard }
```

Trust the numbers only when `graphicsCard` is true. The card is an ordinary one for
servers: a scene that is slow there is slow on most laptops, and a phone is slower.
The computer opens the App, the addresses its code names and public code libraries;
`webgl.note` names any other address it refused.

`advance` and `measureFrames` exist only in Firecloud's runner; keep them out of
suites that must also run elsewhere.

## Generated test file shape

Put the App's behavioral regression tests under `/app/tests/`, for example. The platform
runs these with `run_app_tests`, a Cloudflare Browser Run test runner that
supports the generated subset of Playwright Test syntax. If the generated app
owns its own `package.json`, add `@playwright/test` to devDependencies so the
downloaded app remains portable outside Firecloud too:

```ts
// /app/tests/records.spec.ts
import { expect, test } from "@playwright/test";

test("a saved title survives reload", async ({ page }) => {
  await page.goto("/");
  await page.getByLabel("Title").fill("Example");
  await page.getByRole("button", { name: "Save" }).click();
  await expect(page.getByRole("status")).toHaveText("Saved");
  await page.reload();
  await expect(page.getByLabel("Title")).toHaveValue("Example");
});
```

Keep tests portable. Navigate with `page.goto('/')` or the `baseURL` fixture for Firecloud's Browser Run
runner, or `PREVIEW_URL` when you need an environment variable so tests can also
run against a preview, local dev server, or CI.

Use `request` or `page.request` for same-origin API checks, including expected
401/403/404/402 responses. Relative paths preserve the isolated preview revision
and share that page's cookies. The test must assert the expected status and body:

```ts
test("unsigned visitors must sign in", async ({ request }) => {
  const response = await request.post("/api/summarize", {
    data: { text: "Example" },
  });
  expect(response.status()).toBe(401);
  expect(await response.json()).toMatchObject({ error: expect.any(String) });
});
```

The request fixture supports `get/head/post/put/patch/delete/fetch`, query
`params`, `headers`, JSON or string `data`, URL-encoded `form`, `timeout`
(default 30 seconds; 0 disables that request timeout), and `failOnStatusCode`.
Responses expose `ok()`, `status()`, `statusText()`, `url()`, lowercase `headers()`,
`headersArray()`, `headerValue(name)`, `text()` and `json()`. Cross-origin requests,
multipart/binary bodies and other request options are not supported by this adapter.

Console errors and uncaught page errors fail tests. Browser resource diagnostics
from a request fixture's HTTP error response or a test's deliberate
`page.route`/`context.route` → `route.abort()` are excluded; unrelated errors and
application `console.error` still fail. Do not disable console checks to make an
App pass. For browser-side fetch probes, navigate first; fetching from
`about:blank` can trigger CORS errors. Prefer the request fixture for negative
API checks, since arbitrary `page.evaluate(fetch)` errors are not excluded.

Supported Firecloud test contract:

- `import { expect, test } from "@playwright/test"`
- `test(...)`, `test.describe(...)`, `test.skip(...)`, `test.only(...)`
- `test.beforeEach(...)` / `test.afterEach(...)`
- `test.describe.parallel(() => { ... })` runs up to four independent cases
  together. Keep scene capture and recording serial. Ordinary tests
  and separate groups run in order. Suites using hooks or a graphics session
  run sequentially.
- `test.describe.configure({ mode: "parallel" })` before the first case or group
  opts in that file or describe block. A nested block can use `mode: "default"`
  to run sequentially. Only these modes are supported.

For a design release, keep the exact named checks at each layer. An anonymous
parallel group preserves their names. For example, a read-only release check
and a narrow-screen validation check on a separate draft may be independent.
Keep a save and its reload together. Check the shared server data and identity
first. Changing the group changes the reviewed source, so review it again.

Supported browser helpers include

- fixtures: `{ page, context, browser, baseURL, request }`, and
  `advance` and `measureFrames` for 3D
- Cloudflare Playwright's standard locator, page and scalar assertions, including
  form state (`toHaveValue`, `toBeDisabled`, `toBeEnabled`, `toBeChecked`), polling,
  `.not` and custom assertion messages. String `toHaveText` matches the whole
  normalized text; `toContainText` matches a substring. Regexes match raw text.

This is a small test runner, not the full Playwright Test configuration system.
Custom projects/fixtures, reporters, parallel worker configuration, snapshots,
soft assertions and `webServer` are not supported. `test.setTimeout` is unavailable:
set `timeoutMs` on `run_app_tests` (up to 720000 for the whole suite), or `timeout`
on an individual assertion/request. Budget exhaustion preserves completed results
and reports how many tests did not run. Split a longer suite with the tool's `pattern`.
The tool builds its own disposable runtime from current source; no prior preview
is needed, and passing tests do not update the user's preview.

## Run and inspect

Return a small JSON value from an inline check or saved test callback to receive
it in `tests[].output`. Saved callbacks receive `testInfo` as their second
argument; inline code also has `testInfo`. For portable text/JSON evidence use
`await testInfo.attach("receipt", { body: JSON.stringify({ resultId }), contentType: "application/json" })`.
This returns `tests[].attachments` with name, content type and body. Attachments
accept strings or UTF-8 bytes, up to eight per test; paths and binary files are
not exported. Combined evidence is limited to 16 KiB per test and 64 KiB per run.
Invalid or oversized evidence produces `outputWarnings` without changing the
test verdict. Return compact IDs/status/cost summaries, never secrets or base64
media. Do not deliberately fail a passing test or repeat paid work to recover
its output.

The test actor and runtime are disposable and separate from the signed-in
preview user and App MCP caller. A returned reference does not retain its test
resource after cleanup. Create persistent presentation/media inputs through the
appropriate owned media operation, not inside disposable verification runs.

When saving a suite, finish test-file edits before the final preview because the
deployment guard compares the whole workspace. Run it with `run_app_tests` and
`root: "/app"`. No prior preview is required: it builds an isolated test
environment, so do not point it at the user's preview URL. Passing tests do not
update the user's preview. Keep the separate final `preview_app` build for the
person to use; reuse unchanged checks instead of running duplicate suites.

Failure diagnostics include page URL/title/body text, interactive elements,
observed WebSocket URLs and captured WebSocket transcripts. If a realtime client
sends `join` but never receives the matching domain-specific server message, fix
the protocol rather than loosening the assertion. Keep console-error checks on.

